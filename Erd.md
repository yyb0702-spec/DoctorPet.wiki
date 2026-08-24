# ERD

Entity와 관계의 정본은 `docs/architecture/DoctorPet-SA.md` §4입니다. 이 문서는 그 요약이며, 각 관계를 이렇게 설계한 이유는 [[ERD Spec Decisions]]에 따로 정리합니다.

## 핵심 엔티티

```
members
pet_profiles
hospitals
hospital_details
hospital_capabilities
hospital_operating_schedules
hospital_favorites
reservation_slots
reservations
reservation_waitlists
reservation_events
reviews
payment_methods
payments
payment_items
payment_refunds
chat_messages
ai_consultations
notifications
payment_webhooks
schema_migrations
```

> 초기 MVP ERD에서 확장/MVP+ 고도화로 실제 도입되며 늘어난 테이블: `hospital_favorites`(병원 찜), `reservation_waitlists`(예약 대기열), `reviews`(병원 리뷰), `payment_items`(청구 항목), `payment_refunds`(환불 이력), `chat_messages`(예약 채팅), `schema_migrations`(마이그레이션 마커). `payment_webhooks`도 확장에서 실제 계약이 확정됐습니다.

다음은 별도 Entity가 아니라 컬럼·값으로 처리합니다.

- 반려동물 종 — `pet_profiles.species` 컬럼(enum: DOG/CAT/BIRD/RABBIT/HAMSTER/GUINEA_PIG/FERRET/REPTILE), 별도 species 테이블 없음
- 진료역량 화이트리스트 — 별도 참조 테이블 없이 `hospital_capabilities.capability_value` 문자열 값(확정 19개 값: SPECIES 8 + EXAM 3 + TREATMENT 5 + EQUIPMENT 3)으로 관리
- 예약·결제 통합 상태 — DB 컬럼이 아니라 `reservations.status` + 활성 `payments.status` 조합을 서비스/DTO에서 계산 (§5-4)
- 노쇼 여부 — 별도 플래그 테이블 없이 `reservations.status = NO_SHOW`와 `reservation_events`의 관련 이벤트로 판단
- 기본 결제수단 — 별도 테이블 없이 `payment_methods.is_default` + 생성 컬럼 `active_default_member_id`의 UNIQUE로 회원당 활성 기본값 1건 강제
- 활성 결제 — 별도 플래그 없이 `payments.superseded_at IS NULL` + 생성 컬럼 `active_reservation_id`의 UNIQUE로 예약당 활성 결제 1건 강제

## 관계 설명

- 회원(`members`)은 여러 반려동물 프로필, 결제수단, 예약, 알림, 병원 찜, 대기열을 가질 수 있습니다. 역할은 `GUARDIAN`/`HOSPITAL_STAFF`이며 스태프는 `hospital_id`로 소속 병원을 참조합니다.
- 병원(`hospitals`)은 상세정보(`hospital_details`, 0..1)와 여러 진료역량(`hospital_capabilities`)을 가지며, 이 둘은 제휴 병원만 보강됩니다. 비제휴 병원은 공공데이터 원본 컬럼만 유지합니다.
- 병원은 여러 예약 슬롯(`reservation_slots`)을 제공하고 여러 예약을 받으며, 여러 리뷰(`reviews`)·찜(`hospital_favorites`)의 대상이 됩니다.
- 제휴 병원은 진료시간 시간표(`hospital_operating_schedules`)를 발효일(`effective_from`)별로 여러 벌 가지며, 현재 적용분과 미래 예정분을 구분합니다(#115, SA §9-9). 모든 제휴 병원은 현재 적용 가능한 스케줄을 최소 1건 가집니다.
- 예약 슬롯과 예약의 관계는 1:N입니다. 취소·거절·타임아웃 후 슬롯이 `OPEN`으로 반환돼 재사용되므로 슬롯 1개가 시간 축으로 여러 예약과 이어집니다. 같은 시점 활성 예약 1건은 DB 제약이 아니라 `reservation_slots.version` 낙관적 락으로 보장하는 애플리케이션 불변식입니다([[ERD Spec Decisions]] #6, [[Concurrency Strategy]]).
- 마감된 슬롯에는 여러 보호자가 대기열(`reservation_waitlists`)에 등록할 수 있고(`UNIQUE(member_id, slot_id)`), 슬롯 반환 시 FIFO로 승급 제안됩니다.
- 반려동물 프로필(`pet_profiles`)은 여러 예약에 사용될 수 있으며, Soft Delete돼도 예약에 이름·종 스냅샷이 남아 이력이 보존됩니다.
- 결제수단(`payment_methods`)은 여러 예약에서 선택되고 여러 결제(`payments`)에 청구될 수 있습니다. 회원당 활성 기본값은 1건입니다.
- 예약(`reservations`)은 여러 결제(`payments`, 1:N)와 연결됩니다 — 정정·복구 재청구로 대체된 과거 결제도 이력으로 남고, 어느 시점에도 활성 결제(`superseded_at IS NULL`)는 1건입니다. 진료 완료 전에는 결제가 생성되지 않습니다.
- 결제(`payments`)는 여러 청구 항목(`payment_items`, 0..N)과 최대 1건의 환불 이력(`payment_refunds`, `UNIQUE(payment_id)`)을 가집니다. 청구 항목은 청구 선기록 전 초안(`payment_id IS NULL`)으로 만들어졌다가 청구 시점에 결제에 스탬프됩니다.
- 예약은 예약당 리뷰 1개(`reviews`, `UNIQUE(reservation_id)`)와 하나의 채팅 스레드(`chat_messages`, `reservation_id`로 묶음)를 가집니다.
- 예약은 여러 `reservation_events`를 남길 수 있지만 append-only로 예외·비가역 사건(직원 도착 확인, 자동/수동 노쇼, 노쇼 정정, 병원 취소, 타임아웃 거절)만 기록합니다.
- 회원은 여러 AI 상담(`ai_consultations`)을 요청할 수 있으며, 비로그인 상담은 `member_id`가 NULL입니다.
- 알림(`notifications`)의 수신자는 `recipient_type`(MEMBER/HOSPITAL)+`recipient_id`이며, 회원·병원 둘 다 수신자가 될 수 있습니다(§4, 고도화 3.10).

## Mermaid 초안

```mermaid
erDiagram
    MEMBER ||--o{ PET_PROFILE : owns
    MEMBER ||--o{ PAYMENT_METHOD : registers
    MEMBER ||--o{ RESERVATION : requests
    MEMBER ||--o{ NOTIFICATION : receives
    MEMBER ||--o{ HOSPITAL_FAVORITE : marks
    MEMBER ||--o{ RESERVATION_WAITLIST : waits
    MEMBER ||--o{ REVIEW : writes
    HOSPITAL ||--o| HOSPITAL_DETAIL : has
    HOSPITAL ||--o{ HOSPITAL_CAPABILITY : has
    HOSPITAL ||--o{ HOSPITAL_FAVORITE : favorited_by
    HOSPITAL ||--o{ RESERVATION_SLOT : offers
    HOSPITAL ||--o{ RESERVATION : receives
    HOSPITAL ||--o{ REVIEW : receives
    RESERVATION_SLOT ||--o{ RESERVATION : used_by
    RESERVATION_SLOT ||--o{ RESERVATION_WAITLIST : queued_for
    PET_PROFILE ||--o{ RESERVATION : for
    PAYMENT_METHOD ||--o{ RESERVATION : selected_by
    RESERVATION ||--o{ PAYMENT : billed_by
    RESERVATION ||--o| REVIEW : reviewed_by
    RESERVATION ||--o{ CHAT_MESSAGE : thread
    PAYMENT_METHOD ||--o{ PAYMENT : charged_via
    PAYMENT ||--o{ PAYMENT_ITEM : itemized_by
    PAYMENT ||--o| PAYMENT_REFUND : refunded_by
    RESERVATION ||--o{ RESERVATION_EVENT : logs
    MEMBER ||--o{ AI_CONSULTATION : asks
```

> `RESERVATION_SLOT ||--o{ RESERVATION : used_by`(1:N)는 슬롯 반환·재사용을 반영한 표기입니다. 같은 시점 활성 예약 1건 제약은 다이어그램 카디널리티가 아니라 낙관적 락으로 보장하는 애플리케이션 불변식입니다.
> `RESERVATION ||--o{ PAYMENT`(1:N)도 마찬가지로 정정·복구 재청구로 결제 행이 이력으로 쌓이기 때문이며, 활성 결제 1건은 `active_reservation_id` UNIQUE로 보장합니다([[ERD Spec Decisions]] #5).
> `schema_migrations`, `payment_webhooks`는 인프라·확장 테이블이라 관계 다이어그램에 포함하지 않았습니다.

## 관련 문서

- 각 관계를 이렇게 나눈 이유: [[ERD Spec Decisions]]
- 상태 enum과 핵심 정책: [[Policies]]
- 상태 전이 다이어그램·조합표: [[State Transitions]]
- API 경로·요청/응답: [[API Contracts]]
- 시스템 구조 전체: [[System Architecture]]
