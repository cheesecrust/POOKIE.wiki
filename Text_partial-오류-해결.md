# MessageSenderManager 발전 과정

## 개요
POOKIE 게임 서버에서 WebSocket 메시지 전송의 안정성과 성능을 개선하기 위한 MessageSenderManager의 발전 과정을 기록합니다.

## 1단계: 초기 문제점 인식

### 문제 상황

#### 발생하는 문제들
1. **메시지 순서 꼬임**: 동시 전송 시 다른 메시지의 프레임들이 섞임
   ```
   Thread A: [TEXT] {"type":"MOVE"...
   Thread B: [TEXT] {"type":"CHAT"...  <- 문제 발생!
   Thread A: [CONT] ...fin=true}
   Thread B: [CONT] ...fin=true}
   ```

2. **text_partial 에러**: WebSocket 클라이언트에서 발생하는 실제 에러
   ```javascript
   // 클라이언트에서 발생하는 에러
   WebSocket connection error: text_partial
   // 또는
   JSON.parse() error: Unexpected token at position X
   // 불완전한 JSON: {"type":"GAME_START","payload":{"room":"12345","play
   ```

3. **메시지 유실 및 중복**
   - 클라이언트가 불완전한 메시지를 받고 연결 재시도
   - 서버가 같은 메시지를 다시 전송하여 중복 처리
   - 게임 상태 동기화 실패


4. **WSS 암호화 추가 분할**: TLS 레이어에서의 추가적인 패킷 분할로 문제 악화

#### 실제 발생 상황
- **게임 상태 브로드캐스트**: 6명 플레이어 정보 + 타이머
- **그림 데이터 전송**: Canvas 좌표 배열 데이터 (500B-2KB)  
- **채팅 + 게임 이벤트 동시 발생**: 여러 메시지가 겹치면서 분할 충돌

### 추가 문제점
- **동시성 문제**: 여러 스레드가 동시에 같은 WebSocket 세션으로 메시지 전송 시 메시지 꼬임 현상
- **WSS 암호화 오버헤드**: HTTPS/WSS 환경에서 TLS 레이어에서의 추가적인 메시지 분할

### 해결 방안 검토

**방안 1: 직접 동기화 방식**
```java
synchronized(session) {
    session.sendMessage(new TextMessage(payload));
}
```
- ✅ 구현 단순
- ❌ 전송 실패 시 재시도 불가
- ❌ 메시지 순서 보장 어려움
- ❌ 네트워크 지연 시 전체 스레드 블로킹
- ❌ text_partial 문제 근본 해결 불가
- ❌ read와 write가 동시에 발생하면 같은 err 발생

**방안 2: 메시지 큐 방식 (채택)**
```java
// 각 방별 독립 큐 + 전용 송신 스레드
Map<String, ArrayDeque<SendMessageDto>> sendMessage;
Thread senderThread;
```
- ✅ 비동기 처리로 성능 향상
- ✅ 메시지 순서 보장 가능
- ✅ 재시도 메커니즘 구현 가능
- ✅ text_partial 문제 효과적 해결
- ❌ 구현 복잡도 증가
- ❌ read와 write가 동시에 발생하면 같은 err 발생

## 2단계: 메시지 큐 도입

### 최종 선택: 메시지 큐 방식
동기화 vs 메시지 큐 검토 결과, **메시지 큐 방식을 선택**한 이유:

1. **text_partial 근본 해결**: WSS 암호화 환경에서 순서 보장이 핵심
2. **확장성**: 향후 재시도, 우선순위 등 고급 기능 추가 가능
3. **성능**: 네트워크 I/O와 비즈니스 로직 분리로 전체적인 성능 향상

### 구현 방안
- 각 방(Room)별로 독립적인 메시지 큐 도입
- 전용 송신 스레드를 통한 비동기 메시지 처리

### 초기 구현
```java
@Component
public class MessageSenderManager {
    private Map<String, ArrayDeque<SendMessageDto>> sendMessage = new ConcurrentHashMap<>();
    private Thread senderThread;
    
    private void sendMessageLoop() {
        while (running) {
            // 모든 방의 큐를 라운드로빈 방식으로 처리
            for (Map.Entry<String, ArrayDeque<SendMessageDto>> messageSet : sendMessage.entrySet()) {
                // synchronized로 큐 안전성 보장
                synchronized (queue) {
                    message = queue.pollFirst();
                }
                // 메시지 전송 처리
            }
        }
    }
}
```

### 개선 효과
✅ **순서 보장**: FIFO 큐를 통한 메시지 순서 보장  
✅ **동시성 해결**: 단일 스레드에서 순차 처리  
✅ **비동기 처리**: 메인 스레드 블로킹 방지

## 3단계: 고급 메시지 큐 최적화

### 성능 최적화
- CPU 사용량 최적화를 위한 대기 로직 개선
- 메모리 사용량 최적화
- 대용량 트래픽 대응 강화

### 핵심 개선사항
```java
// 처리할 메시지가 없으면 잠시 대기 (CPU 사용량 절약)
if (!hasMessage) {
    Thread.sleep(1);  // 1ms 대기로 CPU 효율성 향상
}
```

## 4단계: 재시도 메커니즘 구현

### 문제점 발견
기존 재시도 로직의 문제
```java
// 잘못된 로직
if (!onlinePlayerManager.isInvalid(message.getSession())) {
    // isInvalid()가 session.isOpen()을 반환하는데 !를 붙여서 반대 동작
    log.error("Invalid Message");
    continue; // 유효한 세션의 메시지를 버림
}
// 무한 재시도 발생
queue.offerFirst(message);
```

### 해결 방안

#### 4.1. SendMessageDto 확장
```java
@Data
@Builder
public class SendMessageDto {
    // 기존 필드들...
    @Builder.Default
    private int retryCount = 0;
    private static final int MAX_RETRY_COUNT = 3;
    
    public boolean canRetry() {
        return retryCount < MAX_RETRY_COUNT;
    }
    
    public void incrementRetry() {
        this.retryCount++;
    }
}
```

#### 4.2. 지능형 재시도 로직
```java
} catch (Exception e) {
    if (onlinePlayerManager.isInvalid(message.getSession())) {
        log.error("Invalid session, dropping message: {}", message.getPayload());
        continue; // 유효하지 않은 세션은 즉시 포기
    }
    
    if (message.canRetry()) {
        message.incrementRetry();
        log.warn("Message 전송 실패, 재시도 {}/{}: {}", 
                message.getRetryCount(), 3, e.getMessage());
        synchronized (queue) {
            queue.offerFirst(message); // 큐 맨 앞에 재배치
        }
        Thread.sleep(100 * message.getRetryCount()); // 점진적 지연
    } else {
        log.error("Message 최대 재시도 횟수 초과, 포기: {}", message.getPayload());
    }
}
```

#### 4.3. 세션 유효성 검증 수정
```java
// OnlinePlayerManager.java
public boolean isInvalid(WebSocketSession session) {
    return !session.isOpen(); // 로직 수정: 닫힌 세션이 invalid
}
```

### 최종 개선 효과
✅ **안정성**: 일시적 네트워크 오류 복구 가능  
✅ **성능**: 무한 재시도 방지로 시스템 보호  
✅ **관찰성**: 상세한 로그로 문제 추적 용이  
✅ **튜닝 가능성**: 재시도 횟수/간격 동적 조정

## 향후 개선 방안

### 1. 동적 재시도 정책
```java
// 메시지 유형별 다른 재시도 정책
if (message.getMsgType() == BROADCAST) {
    maxRetry = 5; // 브로드캐스트는 더 많은 재시도
} else {
    maxRetry = 3; // 개별 메시지는 기본 3회
}
```

### 2. 백프레셔 제어
```java
// 큐 크기 제한으로 메모리 보호
private static final int MAX_QUEUE_SIZE = 1000;
if (queue.size() > MAX_QUEUE_SIZE) {
    queue.pollLast(); // 오래된 메시지 제거
}
```

## 결론

1. **text_partial 문제 해결**: 메시지 큐를 통한 순서 보장 및 안전한 전송
2. **동시성 문제 해결**: 단일 스레드 처리로 메시지 꼬임 방지
3. **안정성 향상**: 지능형 재시도 메커니즘으로 네트워크 오류 대응
4. **성능 최적화**: 비동기 처리와 효율적인 자원 사용

이러한 단계적 개선을 통해 POOKIE 게임 서버의 WebSocket 통신이 안정적으로 할 수 있었습니다.
