# C 도메인 - 예약·배포 (박송이)

예약과 배포(인프라) 인수인계 문서입니다. 정본은 `docs/architecture/DoctorPet-SA.md` §5-1·§5-3·§8-5·§8-6·§9-3·§9-7·§9-9, 배포는 `docs/architecture/DoctorPet-무중단배포.md`·`DoctorPet-ALB-수평확장.md`, 최신 근거는 `docs/enhancement/예약.md`입니다.

## 한 줄 설명

"보호자의 예약 요청을 병원 승인형 상태 머신으로 관리하고, 동시 예약을 1건만 성립시키며, 노쇼·타임아웃을 스케줄러로 판정하고, 무중단으로 배포하는 영역"입니다.

## 왜 중요한가?

슬롯 이중 점유·상태 머신 위반이 곧 데이터 사고입니다. 낙관적 락과 조건부 UPDATE로 동시성을 못박고, "병원 수동 판정이 자동보다 우선"을 조건부 UPDATE 갱신 행 수로 구현합니다. 배포는 서비스 중단 없이 나가야 합니다.

## 주요 책임

- 예약 요청·취소, 병원 운영(승인/거절/도착 확인/진료 시작·완료/노쇼 확정·정정/병원 확정 취소)
- 슬롯 동시성(낙관적 락 `@Version`, `ReservationLockStrategy` 추상화)
- 노쇼 자동 판정·승인 타임아웃·대기열 만료 스케줄러
- 예약 대기열 등록·자동 승급(FIFO)
- 배포: docker-compose, GitHub Actions CI/CD, blue/green 무중단·nginx 컷오버, ALB 수평확장, Prometheus+Grafana

## 예약 상태 (ReservationStatus)

```
REQUESTED → CONFIRMED → CHECKED_IN → IN_TREATMENT → TREATMENT_COMPLETED
   ↘ REJECTED  ↘ CANCELED  ↘ HOSPITAL_CANCELED  ↘ NO_SHOW_PENDING → NO_SHOW
```

전체 다이어그램·매트릭스·대기열 상태는 [[State Transitions]].

## 주요 API

- 보호자: `POST|GET /api/reservations`, `GET|PATCH .../{id}`, `.../{id}/cancel`
- 대기열: `POST|GET /api/reservation-waitlists`, `GET|DELETE .../{id}`, `.../{id}/accept`, `.../{id}/reject`
- 병원: `.../approve` `/reject` `/check-in` `/start` `/complete` `/no-show` `/restore` `/cancel`
- `GET /api/hospital/reservations/{reservationId}/member-history` (대상 보호자의 자병원 진료·결제 이력)

병원 운영 웹은 결제 관리·미수금 대시보드를 상시 제공하며, 개별 슬롯 관리 화면은 일 단위 임시휴진 운영으로 대체합니다.

## 구현 규칙

- **슬롯 점유는 낙관적 락**(실채택), 조건부 UPDATE는 비교 기준선. 예약 요청은 병원 행 `FOR UPDATE`(영업상태 OPEN 확인) 아래 `reservation_slots.version`으로 `OPEN → RESERVED`와 `REQUESTED` 저장을 원자화.
- **슬롯–예약 1:N**: 거절·취소·타임아웃 시 `OPEN` 반환·재사용. NO_SHOW 시 슬롯 반환하지 않음.
- **상태 전이는 조건부 UPDATE**(`WHERE status = 기대값`). 0행이면 이미 처리된 것으로 조용히 건너뛴다 — 이것이 "수동 우선"의 구현.
- **REQUESTED 전제**: 프로필 + 빌링키 + 예약 4시간 전. 승인 데드라인 `min(요청+1h, 슬롯-2h)`, 경과 시 자동 REJECTED.
- **노쇼**: +10분 초과 `NO_SHOW_PENDING`(추가 5분 유예) → +15분 초과 자동 `NO_SHOW`. 수동은 예약 시작부터, 자동보다 우선. 정정 시 CHECKED_IN. 집계는 현재 상태 NO_SHOW만.
- **병원 확정 예약 취소**: `CONFIRMED`만, 사유 필수, 슬롯 반환·보호자 알림. 휴·폐업 시 진료 시작 전 `CONFIRMED` 자동 취소(`processed_by` NULL).
- **대기열**: `OFFERED` 중 슬롯 `RESERVED` 유지(가로채기 금지), 거절·만료 시 FIFO 다음 승급, `WAITING` 없을 때만 `OPEN` 반환. 등록·승급·수락 모두 4시간 전까지.
- **알림 발행은 `NotificationService.create()` 경유**(SSE 자동 전송). 예약 채팅(WebSocket)은 예약 도메인 소속.
- **스케줄러**는 다중 인스턴스 대비(MySQL named lock), 실패 시 재구동.

## 예외 상황

- 동일 슬롯 동시 예약(1건만 성립, 나머지 `ALREADY_RESERVED` 409)
- 승인 타임아웃 자동 거절, 취소 시한(2시간 전) 경과
- 노쇼 자동/수동 경합, 대기열 승급/수락/만료 경합, 병원 취소와 슬롯 반환 경합
- 배포 중 구버전/신버전 혼재(마이그레이션 러너·트리거로 흡수)

## 검증 기준 (STRICT — 동시성·통합 필수)

- 100 스레드 동일 슬롯 요청 시 성공 1건·중복 예약 0건(`ExecutorService`+`CountDownLatch`, 실제 MySQL)
- 대기열 등록/반환/승급 경합에서 `OPEN` 슬롯에 활성 대기열이 남지 않음
- 상태 머신 전이(승인·타임아웃·노쇼·병원 취소) 조건부 UPDATE 0행 무시
- 무중단 배포 컷오버·롤백에서 요청 유실 없음, k6로 캐싱·락 전후 처리량 비교

## 관련 문서

- 동시성: [[Concurrency Strategy]] / 상태 전이: [[State Transitions]] / 정책: [[Policies]] §3·§6
- Entity: [[ERD]], [[ERD Spec Decisions]] #3·#6·#14 / API: [[API Contracts]]
- 배포: `docs/architecture/DoctorPet-무중단배포.md`, `DoctorPet-ALB-수평확장.md` / 최신 근거: `docs/enhancement/예약.md`
- SA: §5-1, §5-3, §8-5, §8-6, §9-3, §9-7, §9-9
