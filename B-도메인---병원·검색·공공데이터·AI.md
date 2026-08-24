# B 도메인 - 병원·검색·공공데이터·AI (라예실)

병원·검색·공공데이터·AI 인수인계 문서입니다. 정본은 `docs/architecture/DoctorPet-SA.md` §8-3·§8-4·§9-1·§9-2·§9-5·§9-6·§9-9·§9-10, 스키마는 [[ERD]]·[[ERD Spec Decisions]] #7·#8·#9·#12·#13, 최신 근거는 `docs/enhancement/병원.md`입니다.

## 한 줄 설명

"공공데이터로 채운 병원을 다중 조건으로 검색하고, AI가 증상을 진료역량으로 구조화해 같은 검색을 대신 호출하며, 찜·리뷰·진료시간까지 병원 정보를 운영하는 영역"입니다.

## 왜 중요한가?

검색은 성능(캐싱·인덱스)과 정확도(2계층 노출·역량 매칭)를 함께 만족해야 하고, AI는 진단·처방으로 새지 않게 환각을 막아야 합니다. 사용자 직접 검색과 AI Tool Calling이 같은 검색 API를 공유하므로 조건 확장이 양쪽에 그대로 반영됩니다.

## 주요 책임

- 병원 마스터·상세·진료역량·슬롯, 공공데이터 전국 주 1회 배치 적재(`local_gov_code + mgmt_no` 복합 매핑)
- QueryDSL 동적 검색(제휴 우선 정렬·2계층 노출), Redis 검색 캐시
- AI 증상 상담(5필드 구조화 + Tool Calling + 환각 방어 + 실패 시 서버 fallback)
- 병원 찜, 병원 리뷰·평점·응답 지표, 진료시간 운영·임시 휴무·30분 고정 슬롯 생성

## 주요 API

- `GET /api/hospitals` · `/{hospitalId}` · `/{hospitalId}/slots`
- `PUT|DELETE /api/hospitals/{hospitalId}/favorite`, `GET /api/members/me/favorite-hospitals`
- 리뷰: `POST /api/reservations/{id}/reviews`, `GET .../review`, `GET /api/hospitals/{id}/reviews`, `PUT|DELETE /api/reviews/{reviewId}`
- 진료시간: `GET /api/hospital/operating-hours` · `/scheduled`, `PUT /api/hospital/operating-hours`
- AI: `POST /api/ai/consultations`

## 구현 규칙

- **검색은 항상 자체 DB.** 공공데이터 실시간 호출 없음. 매칭 키는 `UNIQUE(local_gov_code, mgmt_no)` 복합.
- **2계층 노출**: 제휴(상세·역량 보강, 예약 가능) / 비제휴(원본, 참고용, 배지). 초기 진입은 제휴 우선 정렬, 조건 검색 이후는 2계층 규칙.
- **진료역량 화이트리스트 19개**를 병원 시드·검색 조건·AI `requiredCapabilities`가 단일 계약으로 공유. 값 추가는 세 곳을 함께 변경.
- **검색 캐시는 Redis 원격**(Caffeine 미채택). 캐시 키는 조건 조합 prefix, 회원별 `favorite`은 캐시와 분리해 결합.
- **AI 역할 격리**: 병명·진료과 직접 판단 금지, 진료역량 단위 구조화만. `disclaimer`는 서버가 항상 주입. 응급 키워드 고정 라우팅·화이트리스트 카테고리 제한·`urgencyLevel:HIGH` 강제 분기.
- **AI 실패는 서버 fallback**(초기 문서 충돌 해소): Tool/LLM 실패 시 LLM 재호출 없이 `structured` 없는 서버 고정 안내 + `fallback=true`.
- **AI 격리·측정**: `AiGateway` + Circuit Breaker로 검색·예약·결제와 격리, `ai_consultations`에 비용·품질 지표 저장. `symptom_text`는 마스킹·30일 후 삭제.
- **리뷰**: 결제 완료 예약당 1회, 1.0~5.0 0.5 단위, Hard Delete, 재작성권은 `reservations.reviewed_at`으로 판정, 평점은 조회 시 집계.
- **진료시간**: 현재/예정 분리, 예정은 낙관적 토큰(`updatedAt`)으로 오래된 저장 차단, 전 병원 30분 고정 슬롯·기존 예약 보존.

## 예외 상황

- 지자체 다른 동일 관리번호 중복 / 비제휴 병원 예약 시도 / 폐업 병원 슬롯·찜
- AI 스키마 파싱 실패·Tool 실패·LLM 장애 / 응급 상황인데 좌표 없음(`locationRecommended`)
- 리뷰 자격 없는 예약 작성·환불 후 작성·직접 삭제 후 재작성 / 진료시간 예정 저장 경합

## 검증 기준

- 검색 캐시 적용 전/후 P95·DB 조회 횟수 비교(목표 P95 300ms·100 RPS·오류율 1% 이하), 캐시 장애 시 DB fallback
- AI 구조화 출력 파싱·Tool Calling 성공률·fallback 동작, 응급 키워드 고정 라우팅
- 리뷰 동시 작성·환불 경합 불변식, 진료시간 예정 저장 낙관적 토큰 경합

## 관련 문서

- 정책: [[Policies]] §3·§4 / 캐싱: [[Caching Strategy]] / API: [[API Contracts]]
- Entity: [[ERD]], [[ERD Spec Decisions]] #7·#8·#8-1·#9·#12·#13 / 최신 근거: `docs/enhancement/병원.md`
- SA: §8-3, §8-4, §9-1, §9-2, §9-5, §9-6, §9-9, §9-10
