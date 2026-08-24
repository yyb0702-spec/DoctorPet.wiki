# ERD 설계 결정

[[ERD]]를 실제 구현으로 옮길 때 헷갈릴 수 있는, Entity를 이렇게 나누고 설계한 이유를 기록합니다. 초기 MVP에서 미확정이던 항목 상당수가 MVP+ 고도화로 확정·구현되었고(#5·#11~#16), 그 변화를 함께 남깁니다.

## 1. 회원 탈퇴는 Hard Delete가 아니라 Soft Delete + 이메일 익명화

`members.deleted_at`으로 소프트 삭제하고, 탈퇴 시 이메일을 `withdrawn_{memberId}@deleted.doctorpet` 형식으로 익명화합니다. 예약·결제 이력이 회원 삭제 후에도 참조 무결성을 유지해야 하기 때문입니다. `phone`은 재사용할 고유 식별자가 아니므로 익명화 대신 완전히 null로 지웁니다(개인정보 정리, SA §6-3). 활성 예약(`CONFIRMED`·`CHECKED_IN`)이나 미수금(`OFFLINE_REQUIRED`)이 남은 회원은 탈퇴를 보류합니다(409, 부록A #4 확정).

## 2. 반려동물 프로필도 Soft Delete + 예약에 스냅샷 보존

`pet_profiles.deleted_at`으로 소프트 삭제합니다. 프로필이 삭제돼도 과거 예약에서 이름·종을 보여줘야 하므로 `reservations`에 `pet_name_snapshot`, `pet_species_snapshot`을 별도로 둡니다. 프로필 사진은 `pet_profiles.image_url`(presigned URL 방식 S3 업로드, §8-2·§9-11)로 저장합니다.

## 3. `reservation_events`는 append-only, 예외·비가역 사건만 기록 (방식 B)

일반적인 상태 전이는 `reservations`의 컬럼(`confirmed_at`, `canceled_at` 등)으로 표현하고, `reservation_events`는 예외적·비가역 사건만 append-only로 기록합니다: `CHECKED_IN`(최초 도착 시각·처리자 멱등 반환용, 예외적 저장), `AUTO_NO_SHOW_PENDING`, `AUTO_NO_SHOW`, `MANUAL_NO_SHOW`, `HOSPITAL_CANCELED`, `NO_SHOW_CORRECTED`, `TIMEOUT_REJECTED`.

`UNIQUE(reservation_id, event_type)`로 같은 사건의 재요청·경쟁 실행에도 이력을 한 번만 남깁니다(자동 판정 뒤 수동 확인은 event_type이 달라 둘 다 보존). 기존 중복 이력은 `ReservationEventUniqueMigrationRunner`가 정리한 뒤 UNIQUE를 붙입니다.

## 4. 결제수단 삭제는 자유롭게 허용, 청구 시점에 재확인 + 활성 기본값 1건

`payment_methods.status`가 `DELETED`여도 과거 예약의 선택 기록은 남습니다. 실제 청구(`payments` 생성) 시점에 `status == ACTIVE`인지 재확인하고, 아니면 자동 청구 없이 `OFFLINE_REQUIRED`로 확정합니다("삭제 방지"가 아니라 "청구 시점 재검증").

기본 결제수단(고도화 3.2, PR #152): 회원별 **활성 기본 결제수단은 최대 1건**입니다. MySQL에 부분 UNIQUE가 없어 생성 컬럼 `active_default_member_id`(`status='ACTIVE' AND is_default=true`일 때만 `member_id`) + `UNIQUE`로 강제합니다. 카드 교체 후 예약에 고정된 옛 결제수단으로 청구가 전부 실패하던 문제 때문에 도입했고, 예약 결제수단 재지정 API도 함께 추가됐습니다.

## 5. `payments`는 예약당 1:N, 활성 결제 UNIQUE로 전환 (환불·정정 재청구 도입) — **초기 결정 폐기**

> **변경 주의**: 초기 MVP는 "`payments.reservation_id`는 UNIQUE, 환불(REFUNDED) 상태 없음, 예약당 단일 행"이었습니다. MVP+ 고도화에서 **전액 환불(#37)**과 **정정 재청구·셀프 복구**가 도입되며 이 결정은 폐기됐습니다.

- **전액 환불(#37, SA §5-2·§9-4)**: `payments.status`에 `REFUNDED`를 추가하고, "누가·언제·얼마를·왜 되돌렸는지"를 남기기 위해 이력 테이블 `payment_refunds`를 추가했습니다. `payment_refunds.UNIQUE(payment_id)`가 곧 환불 선점(claim)이고 소유권 펜스(`claim_token`)가 확정·실패 전이를 보호합니다. 대상은 빌링키 자동결제(`PAID`)뿐이며 `OFFLINE_PAID`는 대상이 아닙니다. 부분 환불은 여전히 확장이고, 그때 `UNIQUE(payment_id)`를 떼어 1:N으로 확장합니다.
- **정정 재청구·셀프 복구(SA §5-2·§9-4)**: 금액 정정은 기존 `PAID`를 전액 환불(`REFUNDED`)한 뒤 **새 `payments` 행**을 만들어 `correction_of`로 연결합니다. 결제 실패 셀프 복구는 `OFFLINE_REQUIRED` 원 결제를 대체하는 새 행을 `recovery_of`로 연결합니다. 원 행은 지우지 않고 `superseded_at`으로 비활성화하므로 예약당 결제는 **1:N**이 됩니다.
- **활성 결제 UNIQUE**: "활성"은 상태가 아니라 `superseded_at IS NULL`로 판정합니다(`OFFLINE_REQUIRED`도 재청구 전까지 활성). 구 `UNIQUE(reservation_id)`를 제거하고, 생성 컬럼 `active_reservation_id`(활성일 때만 `reservation_id`) + `UNIQUE`로 "예약당 활성 결제 1건"을 강제합니다(`payment_methods.active_default_member_id`와 동일 패턴). `correction_of`/`recovery_of`는 동시 사용 금지(`CHECK`).
- **제약 교체는 expand→contract 순서**: 새 UNIQUE를 먼저 만들고 중복 활성 결제가 없음을 검사한 뒤에야 구 `UNIQUE(reservation_id)`를 제거합니다(순서를 바꾸면 이중 활성 결제가 생김). Level 3 검증은 "구버전식 INSERT 성공"과 "신버전 동시 재청구에서 활성 1건만 성립"을 함께 봅니다.

## 6. 슬롯–예약 관계: 1:N으로 확정

예약 취소·거절·타임아웃 시 슬롯이 `OPEN`으로 반환돼 다른 예약에 재사용되므로 `RESERVATION_SLOT ||--o{ RESERVATION : used_by`(1:N)입니다.

- 슬롯 1개는 시간이 지나며 여러 예약과 순차 연결됩니다(1:N).
- "같은 시점 활성 예약 1건"은 DB 카디널리티가 아니라 애플리케이션 레벨 불변식이며, 예약 요청 트랜잭션에서 병원 행 `FOR UPDATE` 잠금 아래 `reservation_slots.version` 낙관적 락으로 `OPEN → RESERVED` 점유를 원자적으로 처리해 보장합니다(SA §9-3, [[Concurrency Strategy]]).

## 7. `hospitals.mgmt_no` 복합 UNIQUE

`mgmt_no` 단독 UNIQUE는 공공데이터 관리번호가 지자체별로 채번돼 중복될 수 있어, `UNIQUE(local_gov_code, mgmt_no)` 복합 키로 확정했습니다. 공공데이터 배치 조인 키도 `local_gov_code + mgmt_no`입니다(SA §9-6). 전국 데이터 검색 성능 측정 후 이름순·좌표 바운딩박스 인덱스를 적용했습니다.

## 8. AI 상담 5필드 저장 범위: 전체 저장 + 운영·비용 측정 컬럼

AI 구조화 출력 5필드 원본 전체를 `ai_consultations.structured_result`(JSON)에 저장하고, `required_capabilities`·`urgency_level`은 검색·조회·집계 편의를 위한 중복 저장 컬럼입니다. 여기에 운영·비용 측정용 컬럼(`model`, `prompt_version`, `prompt_tokens`, `completion_tokens`, `latency_ms`, `status`, `error_type`, `fallback_used`, `tool_call_status`, `schema_parse_success`)을 함께 둬 AI 필수 요건과 비용·품질을 수치로 검증합니다. `symptom_text`는 개인정보 마스킹 후 저장하고 30일 후 삭제합니다.

## 8-1. 검색 Tool 실패 응답 생성 주체 — **해소됨 (서버 고정 fallback)**

> 초기에는 "실패 시 LLM 재호출(PRD·정책) vs 서버 고정 문구(SA)"가 문서 충돌(`[결정 필요]`)이었습니다. **SA §8-4에서 서버 고정 fallback으로 확정·해소**됐습니다.

검색 Tool 실패·timeout·LLM 장애 시 LLM을 재호출하지 않고, `structured` 없이 **서버가 고정 안내 + `fallback=true` + 직접 검색 유도**를 반환합니다. `ai_consultations.fallback_used`·`tool_call_status`로 발생을 측정합니다.

## 9. `hospital_details` / `hospital_capabilities`는 제휴 병원만 보강

공공데이터로 수집되는 `hospitals` 원본은 비제휴 병원도 채워지지만, `hospital_details`(진료시간·입원·야간 등)와 `hospital_capabilities`(19개 화이트리스트 역량)는 제휴 병원만 보강됩니다. 비제휴 병원은 검색 결과에 노출되지만 이 두 테이블에는 행이 없습니다.

## 10. `payment_webhooks`: 중복 수신은 `webhook_id` UNIQUE로

PG 웹훅은 재전송될 수 있어 `UNIQUE(webhook_id)`(PortOne Standard Webhooks id)로 재전송만 1회로 흡수합니다. 초기 초안의 `UNIQUE(payment_id, event_type)`는 같은 결제의 독립 이벤트를 오탐 제거하는 문제가 있어 교체됐습니다. `reconcile_started_at` 선점으로 재조회를 정확히 1회만 수행합니다.

## 11. `payment_items`: 청구 항목은 초안(`payment_id IS NULL`)으로 시작 (PR #158)

청구 항목은 **청구 선기록 전에** 작성·수정되므로 그 시점엔 `payments` 행이 없습니다. 그래서 예약에 매달린 초안(`payment_id IS NULL`)으로 만들고, 청구 트랜잭션에서 `payments`를 INSERT해 얻은 id로 초안을 스탬프해 스냅샷을 고정합니다. "청구 후 수정 금지"는 문서가 아니라 `WHERE payment_id IS NULL` 조건부 UPDATE/DELETE로 강제합니다(스탬프된 항목은 0건→409). 총액은 서버가 항목 합계로 산출하고 클라이언트 총액을 신뢰하지 않습니다. 할인·조정은 별도 필드가 아니라 **음수 금액 항목**이라 `unit_price`·`amount`는 signed이며 **UNSIGNED로 만들면 안 됩니다**. 항목화 이전 결제는 항목이 없고 백필하지 않습니다(SA §4).

## 12. `reviews`: 예약당 1개, 재작성권은 행이 아니라 `reservations.reviewed_at`으로 판정 (#114)

`reviews.UNIQUE(reservation_id)`로 예약당 리뷰 1개, `CHECK`로 1.0~5.0 0.5 단위 평점을 강제합니다. 작성 자격은 활성 결제가 `PAID`/`OFFLINE_PAID`이고 `reviewed_at`이 비어 있을 때만입니다. 삭제는 Hard Delete이며 재작성 가능 여부는 행 존재가 아니라 `reservations.reviewed_at`으로 판정합니다(직접 삭제 후 재작성 불가, 환불 시 `reviewed_at`을 NULL로 초기화해 작성권 복구). 평점 집계는 조회 시 `AVG`/`COUNT`로 계산해 별도 카운터 불일치를 만들지 않습니다.

## 13. `hospital_favorites`: 멱등 등록, 회원 탈퇴 시 함께 삭제 (SA v1.42)

`UNIQUE(member_id, hospital_id)`로 중복 찜을 차단하고, 등록·해제 모두 멱등입니다. 병원은 공공데이터·이력 때문에 하드 삭제하지 않지만, 회원 탈퇴 시 그 회원의 찜은 개인정보·사용자 설정이므로 함께 삭제합니다.

## 14. `reservation_waitlists`: 마감 슬롯 대기열, `HELD` 슬롯 상태 없이 FIFO 승급 (PR #161)

`UNIQUE(member_id, slot_id)`로 동일 슬롯 중복 등록을 차단하고, `(slot_id, status, created_at, id)`로 FIFO 후보를 조회합니다. 슬롯 상태는 `OPEN`/`RESERVED` 둘만 유지하고 별도 `HELD` 상태나 슬롯 컬럼을 추가하지 않습니다 — `OFFERED`가 있는 동안 슬롯을 `RESERVED`로 유지하는 방식으로 점유합니다.

## 15. `chat_messages`: 예약당 스레드, 도메인 경계 논리 참조 (PR #151)

예약당 1개 스레드를 `reservation_id`로 묶고, `sender_type`(GUARDIAN/HOSPITAL)·`hospital_id`·`member_id`(감사)를 둡니다. `UNIQUE(reservation_id, member_id, client_message_id)`로 재전송을 멱등 처리합니다. 예약·병원·회원은 도메인 경계를 넘는 논리 참조로 **DB FK를 두지 않습니다**. 메시지는 생성 1년 후 hard delete합니다.

## 16. `notifications`: 수신자 모델을 회원/병원으로 확장 (고도화 3.10)

수신자는 `recipient_type`(MEMBER/HOSPITAL)+`recipient_id`가 정본이며(`member_id`는 백필·하위호환용 nullable), 병원 수신은 병원 단위 공유(스태프 개인 복제·개인 읽음 없음)입니다. 멱등 발행은 `dedup_key`(NULL 허용 UNIQUE)로 1건만 저장하고, `type`·`resource_type`·`recipient_type`은 native ENUM이 아니라 `VARCHAR(40)`으로 전환해 값 추가에 DDL이 필요 없게 했습니다(#176). 연결 리소스는 `resource_type`+`resource_id` generic 참조입니다.

## 17. `schema_migrations`: Flyway 없이 일회성 마이그레이션 마커

이 프로젝트는 Flyway/Liquibase 없이 `ddl-auto=update`로 스키마를 관리하므로, "배포 시 한 번만" 실행돼야 하는 백필·제약 보정의 실행 여부를 `schema_migrations(migration_key, applied_at)` 마커로 기록합니다. 다중 인스턴스 최초 기동은 MySQL `GET_LOCK`으로 직렬화하고, 마커와 실제 스키마가 다르면 부팅을 실패시켜 불일치를 드러냅니다.

## 관련 문서

- 관계 다이어그램: [[ERD]]
- 상태 enum·정책 전반: [[Policies]]
- 결제·예약 API: [[API Contracts]]
- 결제 도메인 상세: [[D 도메인 - 결제·알림·채팅]]
