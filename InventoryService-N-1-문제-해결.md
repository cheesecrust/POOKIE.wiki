# InventoryService N+1 문제 해결

## 문제 상황

### 발생 위치
- **파일**: `InventoryService.java:32`
- **메서드**: `getAllInventoryItems(Long userAccountsId)`

### 문제 분석
```java
// 문제가 있던 코드
return inventoryItemRepository.findAllByUserAccountIdx(userAccounts.getId()).stream()
        .map(InventoryItemResponseDto::fromEntity)  // 여기서 N+1 발생
        .collect(Collectors.toList());
```

`InventoryItemResponseDto.fromEntity()` 메서드에서 각 InventoryItem의 `storeItem` 필드에 접근할 때마다 개별 쿼리가 실행되어 N+1 문제가 발생했습니다.

### 실행 쿼리 분석
**기존 방식 (N+1 문제 발생)**:
```sql
-- 1번째 쿼리: 인벤토리 아이템 목록 조회
SELECT * FROM inventory WHERE user_account_idx = ?

-- N번의 추가 쿼리: 각 아이템의 StoreItem 정보 개별 조회
SELECT * FROM store_items WHERE idx = ? -- 첫 번째 아이템
SELECT * FROM store_items WHERE idx = ? -- 두 번째 아이템
SELECT * FROM store_items WHERE idx = ? -- 세 번째 아이템
-- ... (아이템 개수만큼 반복)
```

**결과**: 10개 인벤토리 아이템 → 1 + 10 = **11번의 쿼리 실행**

## 해결 방안

### 수정된 Repository
```java
@Repository
public interface InventoryItemRepository extends JpaRepository<InventoryItem, Long> {
    @Query("SELECT i FROM InventoryItem i JOIN FETCH i.storeItem WHERE i.userAccountIdx = :userAccountIdx")
    List<InventoryItem> findAllByUserAccountIdx(@Param("userAccountIdx") Long userAccountIdx);
}
```

### 핵심 개선 사항
1. **JOIN FETCH 사용**: `InventoryItem`과 `StoreItem`을 한 번의 쿼리로 함께 조회
2. **LAZY Loading 최적화**: 연관된 엔티티를 미리 로딩하여 추가 쿼리 방지

### 개선 후 쿼리
```sql
-- 단일 쿼리로 모든 데이터 조회
SELECT i.*, s.* 
FROM inventory i 
INNER JOIN store_items s ON i.item_idx = s.idx 
WHERE i.user_account_idx = ?
```

**결과**: 10개 인벤토리 아이템 → **1번의 쿼리 실행**

## 성능 개선 효과

### 쿼리 횟수 비교
| 아이템 개수 | 기존 (N+1) | 개선 후 | 개선율 |
|------------|------------|---------|--------|
| 3개        | 4번        | 1번     | 75% ↓  |
| 10개       | 11번       | 1번     | 91% ↓  |
| 100개      | 101번      | 1번     | 99% ↓  |

### 예상 성능 개선
- **DB 부하 감소**: 쿼리 횟수 대폭 감소로 데이터베이스 부하 최소화
- **응답 시간 단축**: 네트워크 라운드트립 감소로 API 응답 시간 개선
- **확장성 향상**: 사용자 인벤토리 아이템 증가에도 안정적인 성능 유지

## 테스트 검증

### 테스트 코드
`InventoryServiceTest.java`에서 Hibernate Statistics를 활용하여 실제 쿼리 횟수를 측정하고 검증합니다.

```java
@Test
void testGetAllInventoryItems_NoN1Problem() {
    Statistics statistics = sessionFactory.getStatistics();
    statistics.setStatisticsEnabled(true);
    statistics.clear();

    List<InventoryItemResponseDto> result = inventoryService.getAllInventoryItems(testUser.getId());

    long queryCount = statistics.getQueryExecutionCount();
    
    // 쿼리 횟수가 2개 이하인지 확인 (user lookup + inventory with JOIN FETCH)
    assertTrue(queryCount <= 2);
}
```

### 테스트 실행 방법
```bash
./gradlew test --tests InventoryServiceTest
```

## 주의 사항

### JOIN FETCH 사용 시 고려사항
1. **메모리 사용량**: 연관된 데이터를 미리 로딩하므로 메모리 사용량 증가 가능
2. **카테시안 곱**: 일대다 관계에서 중복 데이터 발생 가능성
3. **Pagination**: `JOIN FETCH`와 `LIMIT` 조합 시 주의 필요

### 다른 N+1 해결 방법
1. **@EntityGraph**: 어노테이션 기반 페치 전략
2. **Batch Size**: `@BatchSize`로 배치 로딩 설정
3. **DTO Projection**: 필요한 필드만 조회하는 DTO 기반 쿼리

## 결론

JOIN FETCH를 통해 InventoryService의 N+1 문제를 성공적으로 해결했습니다. 이로 인해:

- ✅ **쿼리 횟수 최소화**: 아이템 개수와 무관하게 일정한 쿼리 수 유지
- ✅ **성능 향상**: 데이터베이스 부하 감소 및 응답 시간 개선
- ✅ **확장성**: 사용자 인벤토리 증가에도 안정적인 성능 보장
- ✅ **테스트 커버리지**: 자동화된 테스트로 성능 regression 방지

앞으로 유사한 N+1 문제 발생을 방지하기 위해 연관 관계 쿼리 작성 시 항상 JOIN FETCH 사용을 검토해야 합니다.