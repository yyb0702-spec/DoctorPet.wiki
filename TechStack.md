# 기술 스택

## Backend

- Java 17
- Spring Boot
- Spring Data JPA
- Spring Security
- QueryDSL(동적 쿼리)
- Spring Scheduler
- Spring WebFlux SSE(단방향 실시간 알림, #40)
- native WebSocket + STOMP(예약당 채팅, PR #151)

## Database / Cache

- MySQL 8.x — 회원·병원·예약·결제 트랜잭션 데이터
- Redis(Lettuce 클라이언트) — Refresh Token 저장 + 검색 원격 캐시(§9-2). 슬롯 동시성은 낙관적 락으로 처리하므로 Redis 분산 락은 쓰지 않음

## 인증

- JWT(Access Token 30분~1시간, Refresh Token 14일, 서버 저장·회전)

## 외부 연동

- LLM — 증상 → 진료역량 구조화, 검색 Tool Calling(`AiGateway` 인터페이스로 격리, 모델/제공자는 착수 시점에 정함)
- PortOne V2 — 빌링키 발급, 후불 결제 승인, 단건 조회(`PaymentGateway` 인터페이스로 격리)
- 공공데이터포털 / 행안부 지방행정인허가데이터 — 병원 정보 전국 주 1회 배치 수집(`PublicDataGateway`, 런타임 검색 경로에는 개입하지 않음)
- 이메일(SMTP) — 이메일 인증·비밀번호 재설정(`EmailGateway`: Fake/Smtp, `mail.provider` 설정)
- S3 호환 오브젝트 스토리지 — 반려동물 프로필 이미지(`ImageStorageGateway`: Fake/S3, presigned URL 방식)

## 테스트

- Gradle
- JUnit5
- Mockito
- `@SpringBootTest`
- 동시성 테스트: `ExecutorService` + `CountDownLatch`([[Concurrency Strategy]])

## 인프라·배포 (상당수 구현)

- Docker — 이미지화, docker-compose로 로컬(app+MySQL+Redis) 구성. 운영은 EC2에서 Docker Compose로 앱 구동
- AWS EC2(앱), RDS(MySQL), ElastiCache(Valkey), GHCR(이미지 레지스트리)
- 백엔드 도메인 `api.doctorpet.click` — nginx 리버스 프록시(80·8080 → 443), Let's Encrypt HTTPS + crontab 자동 갱신. 프론트는 Vercel
- GitHub Actions — 빌드·테스트 자동 실행, `develop` push 시 이미지 빌드·GHCR 푸시 후 EC2에 SSH 자동 배포
- **무중단 blue/green 배포 + nginx 컷오버**(app-blue/app-green, 헬스체크 통과 후 전환) / **ALB 수평확장**(`docs/architecture/DoctorPet-무중단배포.md`, `DoctorPet-ALB-수평확장.md`)
- k6 — 검색·예약 처리량·응답시간을 캐싱·락 적용 전후로 비교([[Concurrency Strategy]], [[Caching Strategy]])
- 관찰성: Spring Actuator(관리 포트 8081 분리) + **Prometheus + Grafana**(별도 `docker-compose.monitoring.yml` 프로젝트로 분리)

## 확정 사항 요약

- 검색 캐시: Redis 원격 캐시로 확정, 로컬 Caffeine은 미채택(TTL·키 prefix는 구현 시 조정 — [[Caching Strategy]] 참고)
- 슬롯 동시성: 낙관적 락(`@Version`) 실채택, 조건부 UPDATE는 베이스라인 비교용, Redis 분산 락은 미채택([[Concurrency Strategy]] 참고)
- AI: LLM 연동(구조화 출력 + Tool Calling), `AiGateway`로 격리. 실패 시 서버 고정 fallback 확정(SA §8-4)
- 실시간 알림: **단방향 SSE 확정·구현**(#40), 수신자 회원/병원. 예약당 채팅은 **WebSocket+STOMP 확정·구현**(PR #151). 초기 "폴링/미정"은 폐기

## 관련 문서

- 동시성·캐싱 채택 이유 상세: [[Concurrency Strategy]], [[Caching Strategy]]
- 패키지 구조·코드 스타일: [[CodeConvention]]
- 아직 확정하지 않은 항목 전체: [[ERD Spec Decisions]], [[Policies]]
