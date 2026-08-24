# Issue 계획
 
이 문서는 GitHub Issue를 만들기 전 검토용 목록입니다. 담당자별 백로그(칸반보드 초안)를 정리한 것이며, 실제 Issue를 만들 때는 이 문서만 보고 바로 구현하지 않고 [[API Contracts]], [[Policies]], 담당 도메인 문서를 함께 확인한 뒤 Issue 본문에 성공 조건과 예외 조건을 적습니다.

> **현황(2026-08 기준)**: 아래 "1차 MVP Issue 후보"는 대부분 구현 완료됐고, MVP 이후에는 전액 환불(#37)·정정 재청구·셀프 복구·청구 항목화·영수증·결제수단 기본값·병원 찜·리뷰·진료시간·예약 대기열·병원 확정 예약 취소·SSE 실시간 알림·예약 채팅·무중단 배포·모니터링이 추가로 들어갔습니다. 이 페이지는 착수기 백로그의 스냅샷이며, 최신 작업 근거는 저장소 `docs/enhancement/` 델타 문서와 실제 GitHub Issue/PR입니다.
 
## Issue 생성 원칙
 
- Issue 하나는 하나의 도메인 기능 또는 검증 가능한 작업 단위로 만듭니다.
- API 구현 Issue에는 요청/응답 DTO, 권한, 예외, 테스트가 포함되어야 합니다.
- 동시성, 캐싱, 결제, AI처럼 구현과 검증이 분리되는 영역은 구현 Issue와 테스트/검증 Issue를 나눠도 됩니다(예: "낙관적 락 구현"과 "동시성 테스트 작성"을 별도 Issue로).
- 같은 도메인 이슈가 동시에 2명 이상에게 배정되면 [[Github Rules]]의 병렬 작업 예외 브랜치 규칙을 따릅니다.
## 보드 구성 (GitHub Projects)
 
### 컬럼
 
| 컬럼 | 의미 |
|---|---|
| Backlog | 전체 작업 목록, 아직 착수 전 |
| To Do | 이번 주에 할 일로 확정 |
| In Progress | 작업 중 |
| In Review | PR 올라간 상태 (리뷰 대기) |
| Done | merge 완료 |
 
### 라벨
 
- **도메인 라벨**(담당자별 필터링용): `domain:member` `domain:pet` `domain:hospital` `domain:search` `domain:reservation` `domain:payment` `domain:ai` `domain:notification` `domain:publicdata` `domain:infra`
- **타입 라벨**([[Github Rules]] 커밋 컨벤션과 동일): `feat` `fix` `docs` `test` `chore` `refactor`
- **우선순위 라벨**
  - `P0` — 없으면 MVP가 아닌 것(필수 과제 포함: 동시성, 캐싱, AI 3종)
  - `P1` — 중요하지만 순서 조정 가능
  - `P2` — 도전 과제/여유 있을 때
### 마일스톤
 
1주차~6주차 또는 `기반설정` / `도메인개발` / `통합테스트` / `도전과제` / `발표준비`
 
## 1차 MVP Issue 후보
 
### A — 윤영범 (인증·회원·프로필·공통설정·배포)
 
- [chore][P0] 프로젝트 초기 설정(Gradle, 패키지 구조, docker-compose, Git 브랜치 세팅)
- [chore][P0] 공통 응답/예외 골격(`ApiResponse`, `GlobalExceptionHandler`, `CommonErrorCode`)
- [feat][P0] 회원가입/로그인/토큰 재발급/로그아웃 API
- [feat][P0] Refresh Token 회전 + 재사용 감지
- [feat][P1] 반려동물 프로필 CRUD API(Soft Delete 포함)
- [feat][P2] 로그인 실패 잠금/비밀번호 재설정(도메인 세부 고도화 정책)
- [chore][P1] AWS 배포(EC2/RDS/ElastiCache)·GitHub Actions CI/CD·무중단 blue/green·모니터링
### B — 라예실 (병원·검색·공공데이터·AI)
 
- [feat][P0] 병원 마스터/상세/진료역량 엔티티 + 시드 데이터
- [feat][P0] QueryDSL 병원 검색 API(다중 조건 + 페이징/정렬, [[API Spec Decisions]] 참고)
- [feat][P0] Redis 검색 결과 캐싱(v1 미적용 → v2 적용 비교, [[Caching Strategy]] 참고)
- [feat][P1] 공공데이터 배치 수집 + `local_gov_code + mgmt_no` 복합 키 조인 매핑([[ERD Spec Decisions]] #7 확정 반영)
- [chore][P1] `PublicDataGateway` 구현
- [chore][P1] 병원 스태프 계정 시드(A와 협업)
- [chore][P1] `AiGateway` 인터페이스 정의
- [feat][P0] AI 상담 API — 구조화 출력 스키마 + `structured_result` 5필드 전체 저장([[ERD Spec Decisions]] #8 확정 반영)
- ~~[feat][P1] 검색 Tool 실패 응답 로직~~ — **해소·구현**: 서버 고정 fallback(`fallback=true`)으로 확정(SA §8-4, [[ERD Spec Decisions]] #8-1)
- [feat][P0] AI Tool Calling — 검색 API 연동
- [feat][P0] AI 환각 방어(disclaimer 주입, 응급 키워드 라우팅, Circuit Breaker)
### C — 박송이 (예약·스케줄러)
 
- [feat][P0] 예약 슬롯 엔티티 + 동시성 제어(낙관적 락, [[Concurrency Strategy]] 참고)
- [test][P0] 동시성 테스트(`ExecutorService` + `CountDownLatch`)
- [feat][P0] 예약 요청/취소 API
- [feat][P0] 병원 운영 API(승인/거절/체크인/진료시작/진료완료)
- [feat][P0] 노쇼 수동 확정/정정 API
- [feat][P0] 노쇼 자동판정 스케줄러
- [feat][P0] 승인 타임아웃 스케줄러(하이브리드 데드라인)
- [feat][P1] 결제 정산 스케줄러 연동(`PENDING` 확정, D와 공유)
- [chore][P2] k6 부하테스트(MVP 완성 후, 전원 공동)
### D — 김준형 (결제·알림·채팅)
 
- [feat][P0] 빌링키 등록/조회 API
- [feat][P0] 진료비 청구 + 결제 실패 원인별 분기(§9-4 재시도 유효/무의미 분기)
- [feat][P0] 결제 정산 스케줄러(`PENDING` 확정)
- [feat][P1] 오프라인 정산 API
- [chore][P1] `PaymentGateway` 구현(PortOne 연동)
- [feat][P1] 알림 목록조회/읽음처리 API
- ~~[feat][P2] 실시간 알림~~ — **구현 완료**: 단방향 SSE 확정(#40), 수신자 회원/병원 확장(3.10)
- ~~[feat][P2] 예약당 채팅~~ — **구현 완료**: 병원↔회원 예약당 WebSocket+STOMP(PR #151)
- 보호자·병원 프론트엔드(백엔드 위키 범위 밖, 담당 표기)
### 공통 (전원)
 
- [docs][P1] Wiki 문서화(계속 진행 중 — 도메인 착수 시 각자 도메인 문서에 세부 정책·검증 기준 추가)
- [test][P1] 크로스팀 계약 포인트 검증(슬롯 점유, AI→검색, 결제→예약, 알림 트리거)
- [chore][P2] Prometheus+Grafana(여력 시)
## Plus / 이후 확장 Issue 후보
 
[[DoctorPet]] 문서의 "이후 확장" 범위에 해당하는 이슈입니다. MVP 완성 후 여력이 있을 때 착수합니다.
 
- ~~[feat][P2] 전액 환불·정정 재청구 API~~ — **구현 완료**(#37, PR #172). `payments`를 예약당 1:N + 활성 결제 UNIQUE로 전환하고 `payment_refunds` 이력 테이블을 추가했습니다([[ERD Spec Decisions]] #5). **부분 환불**만 확장으로 남습니다.
- [feat][P2] 비제휴 병원 예약 지원
- [feat][P2] 노쇼 수수료 부과
- [chore][P2] 공공데이터 배치 고도화(증분 갱신 등)
- [feat][P2] 병원 전용 프론트엔드
## 관련 문서
 
- API 목록과 권한: [[API Contracts]]
- 상태 enum과 정책: [[Policies]]
- 작업 브랜치와 PR 규칙: [[Github Rules]]
- MVP/도전/이후확장 범위: [[DoctorPet]]
- Entity 설계와 아직 확정 안 된 항목: [[ERD]], [[ERD Spec Decisions]]
- 동시성·캐싱 상세: [[Concurrency Strategy]], [[Caching Strategy]]