# Redis 학습 저장소

Redis 자료구조와 동시성 제어를 직접 구현하며 공부한 저장소입니다. (2024.12 ~ 2025.03)

- 기술: Java 17, Spring Boot 3.4, Spring Data Redis(Lettuce), Redisson 3.39, PostgreSQL, Kafka

## 다룬 내용

### 1. 자료구조별 API

String, List, Hash, Sorted Set을 다루는 API 구현. 공통 접근은 `RedisCommon`으로 모으고, 값은 Gson으로 JSON 직렬화.

| 자료구조 | 위치 | 사용 명령 |
|---|---|---|
| String | `domain/string`, `service/RedisString` | SET(만료 포함), MSET, GET |
| List | `domain/list`, `service/RedisList` | LPUSH, RPUSH, LRANGE, LREM |
| Hash | `domain/hashes`, `service/RedisHash` | HSET, HGET, HDEL |
| Sorted Set | `domain/sortedSet`, `service/RedisSortedSet` | ZADD, ZRANGEBYSCORE, ZREVRANGE(상위 N개) |

### 2. 분산락으로 재고 차감

재고 100개에 차감 요청 100개를 동시에 보내 최종 재고가 0인지 검증.

| 구현 | 위치 | 방식 |
|---|---|---|
| Lettuce | `service/lock/LettuceLockStockFacade` | `SET NX PX 3000`으로 선점, 실패 시 100ms 대기 후 재시도(스핀락) |
| Redisson | `service/lock/RedissonLockStockFacade` | `RLock.tryLock(대기 10초, 임대 1초)`, pub/sub으로 해제 알림을 받아 재시도 |

- 락 획득 후 `REQUIRES_NEW` 트랜잭션으로 차감 — 커밋 이후에 락이 풀려야 다음 요청이 바뀐 재고를 읽기 때문
- 테스트: `LettuceLockStockFacadeTest`, `RedissonLockStockFacadeTest`

### 3. 선착순 쿠폰 발급

사용자 1000명이 동시에 응모할 때 쿠폰이 정확히 100장만, 1인 1장으로 발급되는지 검증.

```
응모 ─▶ SADD applied_user {userId}   이미 있으면 종료 (1인 1장)
      ─▶ INCR coupon_count           100 초과면 종료 (수량 제한)
      ─▶ Kafka coupon_create 발행
           └▶ consumer가 DB에 쿠폰 저장, 실패 시 failed_event에 기록
```

- 락 없이 Redis 단일 명령(SADD, INCR)의 원자성만으로 수량·중복 제어
- DB 저장을 Kafka 뒤로 미뤄 응모 시점의 DB 부하 감소
- 테스트: `ApplyServiceTest`
