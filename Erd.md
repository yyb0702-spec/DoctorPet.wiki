# ERD
 
Entity와 관계의 정본은 `docs/architecture/DoctorPet-SA.md` §4입니다. 이 문서는 그 요약이며, 각 관계를 이렇게 설계한 이유는 [[ERD Spec Decisions]]에 따로 정리합니다.
 
## 핵심 엔티티
 
```
members
pet_profiles
hospitals
hospital_details
hospital_capabilities
reservation_slots
reservations
reservation_events
payment_methods
payments
ai_consultations
notifications
payment_webhooks   (확장 — MVP 이후)
```
 
다음은 별도 Entity가 아니라 컬럼·값으로 처리합니다.
 
- 반려동물 종(개/고양이) — `pet_profiles.species` 컬럼(enum), 별도 species 테이블 없음
- 진료역량 화이트리스트 — 별도 참조 테이블 없이 `hospital_capabilities.capability_value` 문자열 값(소수 고정 카테고리 10~15개)으로 관리
- 예약·결제 통합 상태 — DB 컬럼이 아니라 `reservations.status` + `payments.status` 조합을 서비스/DTO에서 계산 (§5-4)
- 결제 실패 이력 — 별도 이력 테이블 없이 `payments.retry_count`, `payments.failure_reason` 컬럼으로 최신 상태만 관리
- 노쇼 여부 — 별도 플래그 테이블 없이 `reservations.status = NO_SHOW`와 `reservation_events`의 관련 이벤트로 판단
## 관계 설명
 
- 회원(`members`)은 여러 반려동물 프로필, 여러 결제수단(빌링키), 여러 예약, 여러 알림을 가질 수 있습니다.
- 병원(`hospitals`)은 상세정보(`hospital_details`)를 최대 1개 가지며, 실제로는 제휴 병원만 이 값이 채워집니다.
- 병원은 여러 진료역량(`hospital_capabilities`) 행을 가지며, 이 역시 제휴 병원만 보강됩니다. 비제휴 병원은 공공데이터 원본 컬럼만 유지합니다.
- 병원은 여러 예약 슬롯(`reservation_slots`)을 제공하고, 여러 예약을 받습니다.
- 예약 슬롯과 예약의 관계는 1:N입니다(SA v1.8에서 확정). 취소·거절·타임아웃 후 슬롯이 `OPEN`으로 반환되어 다른 예약에 재사용되므로, 시간 축으로 보면 슬롯 1개가 여러 예약과 이어집니다. 같은 시점에는 활성 예약이 1건만 허용되며, 이는 DB 제약이 아니라 `reservation_slots.version` 낙관적 락으로 원자적으로 보장하는 애플리케이션 레벨 불변식입니다. 자세한 내용은 [[ERD Spec Decisions]] #6, [[Concurrency Strategy]] 참고.
- 반려동물 프로필(`pet_profiles`)은 여러 예약에 사용될 수 있으며, 프로필이 삭제돼도 예약에는 이름·종 스냅샷이 남아 이력이 보존됩니다.
- 결제수단(`payment_methods`)은 여러 예약에서 선택될 수 있고, 여러 결제(`payments`)에 실제로 청구될 수 있습니다.
- 예약(`reservations`)은 결제(`payments`) 1건과 연결됩니다(0..1) — 진료 완료 전에는 결제 자체가 생성되지 않습니다.
- 예약은 여러 `reservation_events`를 남길 수 있지만, 이는 append-only로 예외적·비가역적 사건(자동/수동 노쇼, 노쇼 정정, 타임아웃 거절)만 기록하고, 일반적인 상태 전이는 `reservations`의 컬럼(`confirmed_at`, `canceled_at` 등)에서 직접 관리합니다.
- 회원은 여러 AI 상담(`ai_consultations`)을 요청할 수 있으며, 비로그인 상담은 `member_id`가 NULL일 수 있습니다.
## Mermaid 초안
 
```mermaid
erDiagram
    MEMBER ||--o{ PET_PROFILE : owns
    MEMBER ||--o{ PAYMENT_METHOD : registers
    MEMBER ||--o{ RESERVATION : requests
    MEMBER ||--o{ NOTIFICATION : receives
    HOSPITAL ||--o| HOSPITAL_DETAIL : has
    HOSPITAL ||--o{ HOSPITAL_CAPABILITY : has
    HOSPITAL ||--o{ RESERVATION_SLOT : offers
    HOSPITAL ||--o{ RESERVATION : receives
    RESERVATION_SLOT ||--o{ RESERVATION : used_by
    PET_PROFILE ||--o{ RESERVATION : for
    PAYMENT_METHOD ||--o{ RESERVATION : selected_by
    RESERVATION ||--o| PAYMENT : billed_by
    PAYMENT_METHOD ||--o{ PAYMENT : charged_via
    RESERVATION ||--o{ RESERVATION_EVENT : logs
    MEMBER ||--o{ AI_CONSULTATION : asks
```
 
> `payment_webhooks`(확장 테이블)는 MVP 핵심 다이어그램에는 포함하지 않았습니다. 상세는 [[ERD Spec Decisions]] 참고.
 
> `RESERVATION_SLOT ||--o{ RESERVATION : used_by`(1:N)는 SA v1.8에서 확정된 표기입니다. 같은 시점 활성 예약 1건 제약은 다이어그램 카디널리티가 아니라 낙관적 락으로 보장하는 애플리케이션 불변식이므로, 이 표기만 보고 "슬롯당 여러 예약이 동시에 성립 가능"으로 오해하지 않도록 주의합니다.
 
## 관련 문서
 
- 각 관계를 이렇게 나눈 이유: [[ERD Spec Decisions]]
- 상태 enum과 핵심 정책: [[Policies]]
- 상태 전이 다이어그램·조합표: [[State Transitions]]
- API 경로·요청/응답: [[API Contracts]]
- 시스템 구조 전체: [[System Architecture]]
 