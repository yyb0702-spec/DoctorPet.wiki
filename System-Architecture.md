# 시스템 아키텍처
 
정본은 `docs/architecture/DoctorPet-SA.md`입니다. 이 문서는 그 요약이며, Entity·상태 머신·API·동시성·캐싱은 이미 [[ERD]], [[Policies]], [[API Contracts]], [[Concurrency Strategy]], [[Caching Strategy]]에서 다루므로 여기서는 그 외의 구조적인 내용(구성 요소, 패키지 구조, 인증·인가, 공통 응답/예외, 핵심 시퀀스, 보안, 인프라)만 정리합니다.
 
## 전체 조감도

```mermaid
graph TB
    User[사용자 브라우저]
    Vercel[프론트엔드 · Vercel]
    subgraph AWS["AWS (ap-northeast-2)"]
      subgraph EC2["App EC2 · Docker Compose"]
        Nginx["nginx · api.doctorpet.click<br/>80·8080 → 443"]
        Blue[app-blue · Spring Boot]
        Green["app-green (비활성)"]
      end
      Mon["Monitoring<br/>Prometheus+Grafana · :8081"]
      RDS[(RDS MySQL)]
      Valkey[(ElastiCache Valkey)]
      S3[(S3 · 펫 이미지)]
    end
    subgraph Ext["외부 서비스"]
      PortOne[PortOne · 결제]
      OpenAI[OpenAI · AI 상담]
      SMTP[SMTP · 이메일]
    end
    subgraph CICD["CI/CD"]
      GHA[GitHub Actions]
      GHCR[(GHCR)]
    end

    User -->|HTTPS| Vercel
    User -->|"SSE 알림 / STOMP 채팅"| Nginx
    User -.->|presigned PUT| S3
    Vercel -->|api.doctorpet.click| Nginx
    Nginx --> Blue
    Nginx -.전환 대기.-> Green
    Blue --> RDS
    Blue --> Valkey
    Blue -->|presigned 발급| S3
    Blue --> PortOne
    Blue --> OpenAI
    Blue --> SMTP
    Mon -->|scrape| Blue
    GHA -->|develop push → 이미지| GHCR
    GHA -->|SSH 배포| EC2
    EC2 -->|pull| GHCR
```

> 실시간 경로는 알림 SSE(단방향)와 예약 채팅 WebSocket+STOMP 두 가지다. 배포 상세(GitHub Actions·GHCR·blue/green 헬스체크)는 [[A 도메인 - 인증·회원·프로필·공통설정·배포]], 도메인 코드 구조는 아래 패키지 구조 절을 참고.

## 구성 요소
 
구성 요소는 다섯입니다.
 
- **API 서버** — Spring Boot. 도메인 로직·API 제공.
- **MySQL** — 회원·병원·예약·결제 트랜잭션 데이터.
- **Redis** — Refresh Token 저장, 검색 원격 캐시([[Caching Strategy]]). 동시성은 낙관적 락이라 Redis 분산 락은 쓰지 않습니다.
- **LLM** — 증상 → 진료역량 구조화, 검색 Tool 호출. 외부 서비스.
- **PortOne V2** — 빌링키 발급·후불 결제 승인·단건 조회·환불(전액 취소).
- **SMTP / S3 호환 스토리지** — 이메일 인증·비밀번호 재설정(`EmailGateway`), 반려동물 프로필 이미지(`ImageStorageGateway`, presigned URL).

실시간 경로는 두 가지입니다 — 예약·결제·노쇼 알림은 서버→클라이언트 **단방향 SSE**(#40), 병원↔회원 예약당 채팅은 **native WebSocket + STOMP**(`/ws/chat`, PR #151)입니다. 병원 공공데이터 API는 배치 수집원으로만 쓰고 런타임 검색 경로에는 개입하지 않습니다. 검색은 항상 자체 DB를 대상으로 합니다.
 
```
[클라이언트]
     │  HTTPS
     ▼
[DoctorPet API 서버] ──▶ [MySQL]
     │   │   │
     │   │   └────────▶ [Redis]  (RefreshToken / 검색 캐시)
     │   └────────────▶ [LLM]    (증상→역량, Tool Calling)
     └────────────────▶ [PortOne](빌링키·결제·단건조회)
 
[스케줄러] ──▶ [공공데이터 API] ──▶ [MySQL]   (배치 적재, 런타임과 분리)
```
 
## 패키지 구조
 
```
com.doctorpet
├── global
│   ├── config          보안·JPA·스케줄러·캐시·QueryDSL 설정
│   ├── security         JWT 필터, 인증 주체(Principal) 해석
│   ├── exception        ErrorCode, CommonErrorCode, ServiceException, GlobalExceptionHandler
│   ├── response         ApiResponse
│   └── gateway          외부 연동 추상화 (PaymentGateway, AiGateway, PublicDataGateway)
│
└── domain
    ├── member           회원·인증·역할(보호자/병원 스태프)
    ├── pet              반려동물 프로필(PetProfile)
    ├── hospital         병원 마스터·진료역량·예약 슬롯
    ├── search           병원 검색(QueryDSL)
    ├── reservation      예약 요청·승인/거절·상태 전이·노쇼·대기열·채팅
    ├── payment          결제수단(빌링키)·후불 결제·항목화·영수증·환불·정정 재청구·오프라인 정산
    ├── ai               증상 → 진료역량 추천·Tool Calling
    ├── notification     알림(SSE, 수신자 회원/병원)
    └── publicdata       공공데이터 배치 적재
```
 
원칙: 다른 도메인의 Repository를 직접 호출하지 않고 Service를 경유합니다. 여러 도메인에 걸친 흐름은 `XxxApplicationService`로 분리합니다. `global.gateway`는 모든 도메인이 참조할 수 있지만 역방향(도메인 → global 참조 방향의 반대)은 안 됩니다. 상세 네이밍·클래스 규약은 [[CodeConvention]] 참고.
 
## 인증·인가
 
**JWT**: Access Token 30분~1시간, Refresh Token 14일, Redis에 저장·회전(키 `refresh:{memberId}`, 기기 1세션 기준). 폐기된 Refresh Token이 재사용되면 해당 사용자 전체 세션을 무효화합니다. 미인증 401, 권한 없음 403.
 
**역할·인가**: 역할은 `GUARDIAN`(보호자), `HOSPITAL_STAFF`(병원 스태프)입니다. 사용자 식별은 항상 `@AuthenticationPrincipal`로만 하고, 요청 body/query/path의 `memberId`·`hospitalId`는 신뢰하지 않습니다. 병원 스태프의 예약·결제 접근은 로그인 계정 소속 병원과 대상 건의 병원이 같은지 서버가 재검증한 뒤 허용합니다. 병원 스태프 계정은 회원가입이 아니라 제휴 병원 더미 데이터와 함께 **시드로 생성**됩니다(소속 `hospital_id` 포함) — 병원 회원가입·직원 관리 자체는 범위 밖입니다.
 
**이메일 인증·비밀번호 재설정**: 가입 시 이메일 인증 필수(인증 전 로그인 403). 비밀번호 재설정 성공 시 기존 Refresh Token 삭제 + 이미 발급된 Access Token 무효화(발급 시각 비교). 같은 무효화 검사를 STOMP 채팅 CONNECT에도 적용합니다(SA §6-4).

**탈퇴와 재가입**: 탈퇴는 Soft Delete(`deleted_at`)입니다. 이메일 중복 검사·로그인은 활성 회원만 대상으로 하므로 탈퇴 후 동일 이메일로 재가입할 수 있습니다. 탈퇴 시 `email`을 고유한 익명 값으로 치환하고(§4-2 `withdrawn_{memberId}@deleted.doctorpet`) 원 이메일을 반환하므로, `email UNIQUE` 제약을 그대로 유지하면서 부분 인덱스 없이도 재가입이 가능합니다.
 
## 공통 응답·예외
 
응답은 `ApiResponse<T>{ code, message, data }`로 통일합니다. 성공은 `code="SUCCESS"`, 실패 시 `data=null`. 예외는 `ServiceException(ErrorCode)`로 던지고 `GlobalExceptionHandler`가 일괄 처리합니다. `ErrorCode`는 공통 `CommonErrorCode`와 도메인별 `{Domain}ErrorCode`로 나누고, 코드값 형식은 `{DOMAIN}_{3자리}`입니다.
 
| 도메인 | 예시 코드 |
| --- | --- |
| ReservationErrorCode | RESERVATION_NOT_FOUND, PROFILE_REQUIRED, PAYMENT_METHOD_REQUIRED, LEAD_TIME_VIOLATION, CANCEL_DEADLINE_PASSED, INVALID_STATUS |
| SlotErrorCode | SLOT_NOT_FOUND, ALREADY_RESERVED |
| PaymentErrorCode | PAYMENT_NOT_FOUND, ALREADY_PAID, DUPLICATE_PAYMENT, INVALID_AMOUNT, OFFLINE_PRECONDITION_FAILED, PAYMENT_METHOD_UNAVAILABLE |
| HospitalErrorCode | HOSPITAL_NOT_FOUND, NOT_OWN_HOSPITAL, NOT_PARTNER |
| AiErrorCode | AI_UNAVAILABLE, SCHEMA_VALIDATION_FAILED |
 
코드/예외 클래스 예시는 [[Code Convention Examples]] 참고.
 
## 핵심 시퀀스
 
### AI 검색 → 예약 요청 → 승인 → 진료 → 후불 결제
 
```mermaid
sequenceDiagram
    participant U as 보호자
    participant S as API 서버
    participant AI as LLM
    participant DB as MySQL
    participant H as 병원 스태프
    participant PG as PortOne
 
    U->>S: 증상 입력(POST /ai/consultations)
    S->>AI: 증상 → requiredCapabilities 구조화
    AI->>S: 구조화 결과 + Tool 호출(searchNearbyVets)
    S->>DB: QueryDSL 병원 검색
    DB-->>S: 병원 목록
    S-->>U: 자연어 안내 + 병원 목록 (disclaimer 서버 주입)
    U->>S: 예약 요청(POST /reservations, petId, slotId, paymentMethodId)
    S->>DB: 프로필·빌링키·리드타임 검증 + 스냅샷 + 슬롯 점유
    S-->>U: REQUESTED
    H->>S: 예약 승인(PATCH /approve)
    S-->>U: CONFIRMED 알림
    H->>S: 체크인 → 진료 시작 → 진료 완료
    H->>S: 진료비 청구(POST .../payments, amount)
    S->>S: merchant_payment_id 생성·PENDING 선기록
    S->>PG: 승인 요청(트랜잭션 밖, 멱등키 사용)
    PG-->>S: 승인 결과
    S-->>U: 결제완료(조합 상태) 알림
```
 
### 결제 실패 → 원인별 분기 → 오프라인 정산
 
```mermaid
sequenceDiagram
    participant S as API 서버
    participant PG as PortOne
    participant H as 병원 스태프
 
    S->>S: merchant_payment_id 생성·PENDING 선기록
    S->>PG: 승인 요청(멱등키)
    PG-->>S: 실패 또는 응답 유실
    alt 응답 유실(타임아웃)
        S->>PG: 단건 조회 먼저 (재시도보다 우선)
        Note over S: 미확정이면 PENDING 유지 → 정산 스케줄러가 확정
    else 재시도 유효(네트워크·일시장애)
        S->>PG: 제한 횟수 재시도 (PENDING 유지)
    else 재시도 무의미(한도초과·만료)
        S->>S: OFFLINE_REQUIRED 확정
    end
    H->>S: 오프라인 정산(PATCH /offline-settle)
    S->>S: OFFLINE_PAID + offline_settled_at/by 기록 + 재시도 중단
```
 
### 노쇼 자동/수동 판정·정정
 
```mermaid
sequenceDiagram
    participant SCH as 스케줄러
    participant S as API 서버
    participant H as 병원 스태프
 
    SCH->>S: 1분 주기 스캔
    S->>S: 예약시각+10분 경과·미체크인 → NO_SHOW (이력 AUTO_NO_SHOW)
    alt 병원 수동 우선
        H->>S: 노쇼 수동 확정 (이력 MANUAL_NO_SHOW)
    end
    alt 정정
        H->>S: 노쇼 정정 → CHECKED_IN (이력 NO_SHOW_CORRECTED)
        Note over S: noShowCount는 현재 상태 기준이라 정정 건 제외
    end
```
 
## 보안
 
- 빌링키는 암호화 저장하고 카드번호·유효기간·CVC 원본은 저장하지 않습니다.
- PortOne 인증정보는 서버 환경변수로만 쓰고 클라이언트에 노출하지 않으며 코드·설정에 커밋하지 않습니다.
- 결제는 클라이언트 결과를 믿지 않고 서버 단건 조회로 검증하며 `merchant_payment_id`로 멱등 처리합니다.
- 요청의 `memberId`·`hospitalId`를 믿지 않고 `@AuthenticationPrincipal`과 소속 병원 일치를 재검증합니다.
- 회원·거래 데이터는 물리 삭제하지 않고(Soft Delete) 활성 기준으로 조회합니다.
- AI 증상 원문은 30일 보존 + 패턴 마스킹.
- 데모 고지: 실제 병원명·주소가 노출되므로 학습용 데모임을 상단 고정 배너와 예약/접수 실행 직전 확인 단계 두 곳에서 고지합니다.
- 웹훅은 서명 검증 + `webhook_id` 멱등(재조회 선점으로 정확히 1회, [[ERD Spec Decisions]] #10).
## 인프라·배포 (상당수 구현)
 
- Docker 이미지화, docker-compose로 로컬(app+MySQL+Redis) 구성. 운영은 AWS EC2(앱, Docker Compose), RDS(MySQL), ElastiCache(Valkey, Redis 호환)로 관리형 이관 완료.
- 백엔드 공개 도메인은 `https://api.doctorpet.click`(nginx가 HTTP 80·구 포트 8080을 443으로 리다이렉트, Let's Encrypt + crontab 자동 갱신). 프론트는 Vercel.
- **CD**: GitHub Actions. `develop` push → CI 통과 → 이미지 빌드 → **GHCR** 푸시 → EC2에 **SSH**로 접속해 자동 배포.
- **무중단 blue/green**: Docker Compose로 `app-blue`·`app-green`을 운영하고, 새 버전이 **10초 간격 최대 18회(최대 3분) 헬스체크**를 통과해야 nginx가 트래픽을 전환한다(`docs/architecture/DoctorPet-무중단배포.md`). **ALB 수평확장**(`DoctorPet-ALB-수평확장.md`)은 별도 설계. 배포 상세는 [[A 도메인 - 인증·회원·프로필·공통설정·배포]].
- k6로 검색·예약 처리량·응답시간을 캐싱·락 적용 전후로 비교([[Concurrency Strategy]], [[Caching Strategy]]).
- 관찰성: Spring Actuator를 관리 포트(8081)로 분리하고 **Prometheus + Grafana**를 별도 compose 프로젝트(`docker-compose.monitoring.yml`)로 운용.
- 실시간 메시징은 알림 SSE·예약 채팅 WebSocket+STOMP로 확정·구현(SA §9-8·§9-12). 다중 인스턴스 fan-out은 후속.
기술 스택 목록 자체는 [[TechStack]]에서 확인합니다.
 
## 관련 문서
 
- Entity·관계: [[ERD]], [[ERD Spec Decisions]]
- 정책·상태 머신: [[Policies]]
- API 목록: [[API Contracts]], [[API Spec Decisions]]
- 동시성·캐싱: [[Concurrency Strategy]], [[Caching Strategy]]
- 기술 스택: [[TechStack]]
- 코드 스타일: [[CodeConvention]], [[Code Convention Examples]]