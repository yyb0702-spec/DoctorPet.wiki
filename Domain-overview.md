# 도메인 개요
 
도메인은 프로젝트 안에서 하나의 책임을 가진 업무 영역입니다. 패키지 구조는 [[System Architecture]]의 "패키지 구조" 절이 정본이고, 이 문서는 도메인들이 서로 어떻게 연결되는지, 담당자별로 어떤 기준 문서를 봐야 하는지를 안내합니다.
 
## 도메인 지도
 
DoctorPet의 패키지 도메인과 담당(A~D)은 [[Home]]의 팀 구성을 따릅니다.
 
```
member (A)
  └─ 회원가입·로그인·토큰·탈퇴. 보호자(GUARDIAN)/병원 스태프(HOSPITAL_STAFF) 역할 구분.
 
pet (A)
  └─ 반려동물 프로필(PetProfile). 예약 요청의 필수 선행 조건.
 
hospital (B)
  └─ 병원 마스터·상세정보·진료역량·예약 슬롯. 공공데이터를 자체 필드로 보강.
 
search (B)
  └─ QueryDSL 동적 검색. AI Tool Calling과 사용자 직접 검색이 같은 API를 공유.
 
publicdata (B)
  └─ 공공데이터 배치 수집·적재. 런타임 검색 경로와는 분리된 배치 전용 도메인.
 
ai (B)
  └─ 증상 → 진료역량 구조화, 검색 Tool 호출, 환각 방어.
 
reservation (C)
  └─ 예약 요청·승인/거절·상태 전이·노쇼 판정·이력. 병원 확정 예약 취소·대기열 포함. 노쇼·타임아웃·정산·대기열 만료 스케줄러도 담당.
 
payment (D)
  └─ 결제수단(빌링키·기본값·재지정), 후불 청구·항목화·영수증, 실패 분기·셀프 복구, 전액 환불·정정 재청구, 오프라인 정산.
 
notification (D)
  └─ 알림 저장·조회·읽음·미읽음 수·모두 읽음. 실시간 SSE(수신자 회원/병원).
 
chat (D)
  └─ 병원↔회원 예약당 채팅(WebSocket+STOMP). 예약별 1스레드, 저장 커밋 후 전달.
```
 
배포(인프라)는 특정 패키지 도메인이 아니라 A 담당(윤영범)이 [[System Architecture]]의 인프라·배포 절, [[TechStack]]을 기준으로 맡습니다(nginx·CI/CD·무중단 배포·모니터링). C 담당(박송이)은 `reservation`과 스케줄러를, D 담당(김준형)은 `payment`·`notification`·`chat`과 프론트엔드를 맡습니다.
 
## 도메인 간 흐름
 
```
Member 로그인
→ Pet 프로필 등록 (예약 전 선행 조건)
→ PaymentMethod 빌링키 등록 (예약 전 선행 조건)
→ AI 상담(증상 구조화) 또는 Search 직접 검색
   → 두 경로 모두 Search의 QueryDSL 조회 API로 수렴
→ Hospital 슬롯 선택 → Reservation 요청(REQUESTED)
→ Hospital 운영(병원 스태프)이 Reservation 승인(CONFIRMED)/거절(REJECTED)
→ Reservation 체크인 → 진료중 → 진료완료
→ Payment 진료비 청구 → 성공(PAID) 또는 실패 분기(OFFLINE_REQUIRED → OFFLINE_PAID)
→ Notification 상태 변경 알림 발행 (예약 승인/거절, 결제 완료 등)
 
(런타임과 분리) Scheduler → PublicData 배치 수집 → Hospital 마스터 갱신
```
 
## 의존 방향
 
- `member`는 거의 모든 도메인에서 인증 주체(`@AuthenticationPrincipal`) 형태로 필요합니다.
- `pet`, `payment`(빌링키 등록)는 `reservation` 요청의 필수 선행 조건입니다 — 없으면 예약 요청 자체가 거부됩니다.
- `hospital`·`search`는 예약의 시작점입니다. `ai`는 `search`의 QueryDSL 조회 API를 Tool로 호출하는 방향으로만 의존하고, 역방향 의존은 없습니다.
- `reservation`과 `hospital`(운영 API)은 같은 리소스(예약)를 보호자용/병원용 두 경로로 다루지만 PK는 하나입니다 — 인가 규칙만 다릅니다([[API Contracts]] 참고).
- `payment`의 실제 청구는 `reservation`이 진료완료(TREATMENT_COMPLETED) 상태가 된 이후에만 가능합니다.
- `notification`은 `reservation`·`payment`의 상태 변경 결과로 트리거되는 방향으로만 의존합니다 — `notification`이 다른 도메인의 상태를 바꾸는 일은 없습니다.
- `publicdata`는 `hospital`의 배치 데이터 공급원일 뿐 런타임 검색 경로에는 개입하지 않습니다.
## 도메인별 기준 문서
 
A~D 도메인 상세 문서는 각 담당 영역이 구현 완료되며 작성됐습니다(도메인 세부 정책·검증 기준 포함, [[Home]] "도메인별 인수인계" 참고). 저장소 `docs/enhancement/`의 도메인별 델타 문서가 최신 구현 근거이며, 이 표는 함께 볼 공통 기준 문서입니다.
 
| 담당 | 도메인 | 도메인 문서 | 함께 볼 기준 문서 |
| --- | --- | --- | --- |
| A | member, pet, global, 배포 | [[A 도메인 - 인증·회원·프로필·공통설정·배포]] | [[Policies]] §1·§2, [[API Contracts]], [[System Architecture]] §인증·인가 |
| B | hospital, search, publicdata, ai, review | [[B 도메인 - 병원·검색·공공데이터·AI]] | [[Policies]] §3·§4, [[ERD Spec Decisions]], [[Caching Strategy]], [[API Contracts]] |
| C | reservation, scheduler | [[C 도메인 - 예약·스케줄러]] | [[Policies]] §3, [[Concurrency Strategy]], [[ERD Spec Decisions]] #6, [[TechStack]] |
| D | payment, notification, chat | [[D 도메인 - 결제·알림·채팅]] | [[Policies]] §5·§7, [[ERD Spec Decisions]] #4·#5·#11·#15·#16, [[API Contracts]] |
 
## AI가 구현할 때 주의할 점
 
- 다른 도메인의 Repository를 직접 호출하지 않고 Service를 경유합니다([[System Architecture]] 패키지 구조 원칙).
- 여러 도메인을 조합하는 흐름은 `XxxApplicationService`로 분리합니다.
- 상태 변경은 반드시 [[Policies]]·[[ERD Spec Decisions]]와 맞아야 하며, 정본과 다르게 구현하지 않습니다.
- 도메인 간 순환 참조가 생기지 않게 합니다 — `global.gateway`는 모든 도메인이 참조할 수 있지만 역방향은 안 됩니다.
- 문서 간 충돌이 있는 항목은 결정 전까지 구현하지 않습니다(예전 "검색 Tool 실패 응답 주체" 충돌은 서버 고정 fallback으로 해소됨, [[ERD Spec Decisions]] #8-1).
## 관련 문서
 
- 패키지 구조·계층 원칙: [[System Architecture]]
- 정책·상태 머신: [[Policies]]
- Entity 관계·설계 결정: [[ERD]], [[ERD Spec Decisions]]
- API 목록: [[API Contracts]]
- 실제 작업 단위: [[Issue Plan]]
 