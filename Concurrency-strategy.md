# 동시성 전략
 
예약 슬롯을 동시에 여러 명이 요청할 때 1건만 성립하도록 보호하는 기준을 정리합니다(SA `docs/architecture/DoctorPet-SA.md` §9-3, 필수 과제). Entity의 `version` 컬럼은 [[ERD]]·[[ERD Spec Decisions]]에서, 예약 API는 [[API Contracts]]에서 확인합니다.
 
## 목표
 
동일 슬롯에 동시에 여러 예약 요청이 들어와도 1건만 성립하고 나머지는 명확한 실패 응답을 받도록 합니다.
 
## 비즈니스 규칙
 
- 슬롯(`reservation_slots`) 1개는 동시에 활성 예약 1건만 점유할 수 있습니다(`OPEN → RESERVED`).
- 100개 스레드가 동시에 같은 슬롯을 요청해도 성공은 1건, 나머지 99건은 실패로 처리되는 것을 통합 테스트로 검증합니다(스레드 수·슬롯 수는 테스트마다 다를 수 있으며, 규칙은 "슬롯 1개당 성립 예약 1건"입니다).
- 실패한 요청에는 "다른 이용자가 방금 예약했습니다"로 안내합니다.
## 비교 대상 3가지 방식
 
| 방식 | 개요 | 장점 | 단점 | 채택 |
| --- | --- | --- | --- | --- |
| 조건부 UPDATE | `UPDATE slot SET status='RESERVED' WHERE id=? AND status='OPEN'`, 반환값(갱신 행 수) 검사 | 단순·락 불필요·원자적 | 슬롯 단일 자원에 한정 | 베이스라인 |
| 낙관적 락(`@Version`) | version 컬럼, 충돌 시 예외 | JPA 표준, 구현 단순 | 충돌이 잦으면 재시도 비용 | **실채택** |
| Redis 분산 락 | SETNX+TTL 또는 Redisson 등 | 다중 인스턴스 확장에 유리 | 인프라 의존·복잡도 큼 | 미채택 |
 
Redis 분산 락을 채택하지 않은 이유는 다중 인스턴스 확장이 당장 필요하지 않은데 인프라 의존과 복잡도만 커지기 때문입니다. Redis는 검색 캐시·Refresh Token 용도로만 씁니다([[Caching Strategy]] 참고).
 
## 실채택: 낙관적 락
 
- `reservation_slots.version`(BIGINT) 컬럼에 `@Version`을 붙여 JPA가 자동으로 버전을 증가시키고 충돌을 감지합니다.
- 충돌 시 `OptimisticLockException`을 잡아 `SlotErrorCode.ALREADY_RESERVED`로 변환합니다.
- 예약 확정 로직은 `ReservationLockStrategy` 인터페이스로 추상화해, 비즈니스 코드가 특정 구현체(낙관적 락 vs 조건부 UPDATE)에 직접 의존하지 않게 합니다. 두 구현체를 이 인터페이스로 만들어 비교 테스트에서 서로 교체합니다.
## 베이스라인: 조건부 UPDATE
 
- `UPDATE slot SET status='RESERVED' WHERE id=? AND status='OPEN'` 실행 후 반환값(갱신 행 수)을 검사합니다.
- 갱신 행 수가 0이면 다른 요청이 먼저 점유한 것이므로, 낙관적 락과 동일하게 `ALREADY_RESERVED`로 처리합니다.
- 성능·정합성 비교를 위한 베이스라인으로만 함께 구현하고, 실제 채택은 낙관적 락입니다.
## 슬롯 점유와는 별개: 예약 상태 전이의 동시성 보호
 
슬롯 점유(`OPEN → RESERVED`)와 예약 상태 전이(승인·취소·노쇼 판정 등)는 서로 다른 동시성 문제입니다.
 
- 예약 상태 전이는 조건부 UPDATE(`WHERE status = 기대 상태`)로 보호합니다.
- 갱신 행 수가 0이면 다른 전이가 먼저 일어난 것이므로 덮어쓰지 않습니다.
- 특히 스케줄러의 자동 전이(노쇼 자동 판정·승인 타임아웃)는 갱신 0행이면 조용히 건너뜁니다 — 이것이 "수동 판정이 자동 판정보다 우선한다" 정책의 실제 구현 방식입니다.
- 이 보호 장치는 §9-3의 슬롯 점유 낙관적 락과는 별개이며, 락 컬럼(`version`)을 쓰지 않습니다.
## 테스트 목표
 
- `ExecutorService` + `CountDownLatch`로 다중 스레드 동시 요청을 재현합니다.
- 검증 항목: 동일 슬롯 동시 요청 시 성공 1건 / 실패는 나머지 전부, 낙관적 락 적용 전(순차 처리 가정 시 발생 가능한 중복 예약) 대비 적용 후 중복 예약 0건.
- k6로 캐싱·락 적용 전후 검색·예약 처리량 및 응답시간을 비교합니다(§12 성과지표, [[Caching Strategy]]와 공통).
## 관련 문서
 
- 슬롯 Entity의 `version` 컬럼과 관계: [[ERD]], [[ERD Spec Decisions]]
- 예약 API 목록: [[API Contracts]]
- 예약 도메인 구현 인수인계: [[C 도메인 - 예약·스케줄러]]
- 상태 enum·정책 전반: [[Policies]]
- 검색 캐시(Redis 용도 구분): [[Caching Strategy]]