# 기술 스택

## Backend

- Java 17
- Spring Boot
- Spring Data JPA
- Spring Security
- QueryDSL(동적 쿼리)
- Spring Scheduler

## Database / Cache

- MySQL 8.x — 회원·병원·예약·결제 트랜잭션 데이터
- Redis(Lettuce 클라이언트) — Refresh Token 저장 + 검색 원격 캐시(§9-2). 슬롯 동시성은 낙관적 락으로 처리하므로 Redis 분산 락은 쓰지 않음

## 인증

- JWT(Access Token 30분~1시간, Refresh Token 14일, 서버 저장·회전)

## 외부 연동

- LLM — 증상 → 진료역량 구조화, 검색 Tool Calling(`AiGateway` 인터페이스로 격리, 모델/제공자는 착수 시점에 정함)
- PortOne V2 — 빌링키 발급, 후불 결제 승인, 단건 조회(`PaymentGateway` 인터페이스로 격리)
- 공공데이터포털 / 행안부 지방행정인허가데이터 — 병원 정보 배치 수집(`PublicDataGateway`, 런타임 검색 경로에는 개입하지 않음)

## 테스트

- Gradle
- JUnit5
- Mockito
- `@SpringBootTest`
- 동시성 테스트: `ExecutorService` + `CountDownLatch`([[Concurrency Strategy]])

## 인프라·배포 (도전 과제)

- Docker — 이미지화, docker-compose로 로컬(app+MySQL+Redis) 구성
- AWS EC2(앱), RDS(MySQL), ElastiCache(Redis)
- GitHub Actions — 빌드·테스트 자동 실행, 이미지 빌드·배포
- k6 — 검색·예약 처리량·응답시간을 캐싱·락 적용 전후로 비교([[Concurrency Strategy]], [[Caching Strategy]])
- 관찰성은 Spring Actuator + 로그(MVP 수준). Prometheus/Grafana는 여력에 따라 확장

## 확정 사항 요약

- 검색 캐시: Redis 원격 캐시로 확정, 로컬 Caffeine은 미채택(TTL·키 prefix는 구현 시 조정 — [[Caching Strategy]] 참고)
- 슬롯 동시성: 낙관적 락(`@Version`) 실채택, 조건부 UPDATE는 베이스라인 비교용, Redis 분산 락은 미채택([[Concurrency Strategy]] 참고)
- AI: LLM 연동(구조화 출력 + Tool Calling), 인터페이스(`AiGateway`)만 먼저 확정하고 모델/제공자는 착수 시점에 결정([결정 필요] 항목)
- 실시간 알림: MVP는 폴링, SSE/WebSocket push는 채팅 도입 여부에 따라 추후 재논의([결정 필요] 항목)

## 관련 문서

- 동시성·캐싱 채택 이유 상세: [[Concurrency Strategy]], [[Caching Strategy]]
- 패키지 구조·코드 스타일: [[CodeConvention]]
- 아직 확정하지 않은 항목 전체: [[ERD Spec Decisions]], [[Policies]]
