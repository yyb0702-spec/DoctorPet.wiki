# ERD 설계 결정
 
[[ERD]]를 실제 구현으로 옮길 때 헷갈릴 수 있는, Entity를 이렇게 나누고 설계한 이유를 기록합니다. 일부 항목은 아직 팀 확정 전이며, 그 경우 "결정 필요"로 표시했습니다. #6·#7·#8은 SA v1.8에서 확정되었습니다.
 
## 1. 회원 탈퇴는 Hard Delete가 아니라 Soft Delete + 이메일 익명화
 
`members.deleted_at`으로 소프트 삭제하고, 탈퇴 시 이메일을 `withdrawn_{memberId}@deleted.doctorpet` 형식으로 익명화합니다. 예약·결제 이력이 회원 삭제 후에도 참조 무결성을 유지해야 하기 때문입니다.
 
## 2. 반려동물 프로필도 Soft Delete + 예약에 스냅샷 보존
 
`pet_profiles.deleted_at`으로 소프트 삭제합니다. 프로필이 삭제돼도 과거 예약 기록에서 반려동물 이름·종을 그대로 보여줘야 하므로, `reservations`에 `pet_name_snapshot`, `pet_species_snapshot` 컬럼을 별도로 둡니다.
 
```
reservations.pet_name_snapshot     -- 예약 생성 시점 스냅샷
reservations.pet_species_snapshot  -- 예약 생성 시점 스냅샷
```
 
## 3. `reservation_events`는 append-only, 예외·비가역 사건만 기록 (방식 B)
 
일반적인 상태 전이(요청→승인→체크인→진료완료 등)는 `reservations`의 컬럼(`confirmed_at`, `canceled_at` 등)으로 충분히 표현되므로 별도 이력 테이블에 매번 남기지 않습니다. `reservation_events`는 오직 예외적이고 되돌리기 어려운 사건만 append-only로 기록합니다: `AUTO_NO_SHOW`, `MANUAL_NO_SHOW`, `NO_SHOW_CORRECTED`, `TIMEOUT_REJECTED`.
 
**구현 시 주의**: 정상 흐름 전이를 `reservation_events`에도 같이 기록하는 코드를 추가하지 않도록 합니다. 이벤트 테이블이 커지고 조회 로직이 이중화됩니다.
 
## 4. 결제수단 삭제는 자유롭게 허용, 청구 시점에 재확인
 
`payment_methods.status`가 `DELETED`여도 과거 예약에서 선택했던 기록 자체는 남습니다. 실제 청구(`payments` 생성) 시점에 해당 결제수단이 여전히 `ACTIVE`인지 다시 확인하고, 아니면 `OFFLINE_REQUIRED`로 전환합니다. 즉 "삭제 방지"가 아니라 "청구 시점 재검증"으로 무결성을 지킵니다.
 
## 5. `payments`는 예약당 단일 행 유지 (환불 없음 전제)
 
`payments.reservation_id`는 UNIQUE입니다. 환불(REFUNDED) 상태 자체를 SA 문서에서 의도적으로 두지 않기로 확정했기 때문에(MVP 제외), 결제 1건당 이력이 여러 행으로 분기될 이유가 없습니다. 재시도는 `retry_count`/`failure_reason` 컬럼 갱신으로 처리하고, 새 행을 만들지 않습니다.
 
## 6. 슬롯–예약 관계: 1:N으로 확정 (SA v1.8)
 
SA v1.7까지는 `RESERVATION_SLOT ||--o| RESERVATION : occupied_by`로 슬롯 1개당 예약을 0..1로 표기했습니다. 예약 취소·거절·타임아웃 시 슬롯이 `OPEN`으로 반환되어 다른 예약에 재사용되는 정책과 맞지 않는다는 문제가 있었는데, SA v1.8에서 `RESERVATION_SLOT ||--o{ RESERVATION : used_by`(1:N)로 수정하며 확정되었습니다.
 
- 슬롯 1개는 시간이 지나며 여러 예약과 순차적으로 연결됩니다(1:N).
- "같은 시점에 활성 예약은 1건만 허용"은 DB 카디널리티가 아니라 애플리케이션 레벨 불변식이며, 예약 요청 트랜잭션에서 `reservation_slots.version` 낙관적 락으로 `OPEN → RESERVED` 점유를 원자적으로 처리해 보장합니다(SA §9-3, [[Concurrency Strategy]]).
```
RESERVATION_SLOT ||--o{ RESERVATION : used_by
```
 
## 7. `hospitals.mgmt_no` 복합 UNIQUE로 확정 (SA v1.8)
 
`mgmt_no` 단독 UNIQUE는 공공데이터 관리번호가 지자체별로 채번돼 지자체가 다르면 같은 번호가 중복될 수 있다는 문제가 있었습니다. SA v1.8에서 제약을 `UNIQUE(local_gov_code, mgmt_no)` 복합 키로 확정했고, 공공데이터 배치 조인 키도 `local_gov_code + mgmt_no`로 함께 바뀌었습니다(SA §9-6).
 
```sql
mgmt_no VARCHAR,           -- 더 이상 단독 UNIQUE 아님
local_gov_code VARCHAR,
CONSTRAINT UNIQUE (local_gov_code, mgmt_no)
```
 
## 8. AI 상담 5필드 저장 범위: 전체 저장으로 확정 (SA v1.8)
 
기존에는 AI 구조화 출력 5필드 중 `required_capabilities`(JSON), `urgency_level` 2개만 컬럼으로 저장하고 나머지(`possibleFocusAreas`, `preVisitCheckpoints`, `recommendVetVisit`)는 저장하지 않았습니다. SA v1.8에서 `ai_consultations.structured_result`(JSON) 컬럼을 추가해 5필드 원본 전체를 저장하는 것으로 확정했습니다.
 
```
ai_consultations.structured_result   -- 5필드 원본 전체(JSON)
ai_consultations.required_capabilities  -- 검색·조회 편의를 위한 중복 저장
ai_consultations.urgency_level          -- 검색·조회 편의를 위한 중복 저장
```
 
`required_capabilities`·`urgency_level`은 삭제되지 않고 `structured_result`와 함께 유지됩니다 — 검색 조건 조인·집계 쿼리에서 JSON을 매번 파싱하지 않도록 하기 위한 중복 저장이며, 같은 트랜잭션에서 일관되게 기록해야 합니다.
 
## 8-1. 새로 등록된 미확정 항목: 검색 Tool 실패 응답 생성 주체 (결정 필요)
 
SA v1.8은 위 세 항목을 확정하면서 동시에 새로운 문서 충돌 하나를 `[결정 필요]`로 등재했습니다. 이는 ERD/Entity 결정은 아니지만 관련 API 설계에 영향을 주므로 여기에도 남깁니다.
 
- PRD §5-4·정책 §3.9: 검색/예약 API 실패 시 실패 컨텍스트를 **LLM에 전달**해 자연어 안내를 생성.
- SA §8-4·§9-5: 서버가 `fallback=true` + **고정 문구**로 직접 검색을 유도(LLM 재호출 없음).
두 정본의 응답 생성 주체가 다릅니다. 팀 합의 후 PRD·정책·SA를 함께 수정해야 하며, 결정 전에는 이 실패 응답 로직을 구현하지 않습니다. 상세는 [[Policies]] §3, §9 참고.
 
## 9. `hospital_details` / `hospital_capabilities`는 제휴 병원만 보강
 
공공데이터로 수집되는 `hospitals` 원본 컬럼은 비제휴 병원도 다 채워지지만, `hospital_details`(진료시간·입원·야간진료 등)와 `hospital_capabilities`(진료역량)는 제휴 병원만 별도로 입력·보강됩니다. 비제휴 병원은 검색 결과에는 노출되지만 이 두 테이블에는 행이 없습니다.
 
## 10. `payment_webhooks`는 확장 테이블, 중복 수신 방지는 UNIQUE 제약으로
 
PG사 웹훅은 같은 이벤트가 재전송될 수 있어 `UNIQUE(payment_id, event_type)`로 중복 반영을 막습니다. 이 테이블은 MVP 핵심 ERD에는 포함하지 않았고, 결제 확장 기능 작업 시 추가하는 것으로 둡니다.
 
## 관련 문서
 
- 관계 다이어그램: [[ERD]]
- 상태 enum·정책 전반: [[Policies]]
- 결제·예약 API: [[API Contracts]]
- 결제 도메인 상세: [[D 도메인 - 결제·알림]]