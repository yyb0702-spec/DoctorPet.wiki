# SmartCare
 
AI를 통해 내 반려동물의 정보을 입력하고, 간단한 예방조치 뒤 근처 전문동물병원으로 예약을 도와주는 플랫폼
 
---
 
## 팀원 및 역할
 
| 역할 | 담당자 | 도메인 |
|---|---|---|
| A | 윤영범 | 인증/회원, 반려동물 프로필, 공통설정 |
| B | 라예실 | 병원, 검색, 공공데이터, AI |
| C | 박송이 | 예약, 배포 |
| D | 김준형 | 결제, 알림 |
 
---
 
## 기술 스택
 
**Backend**
- Java 21
- Spring Boot, Spring Data JPA, Spring Security
**Data**
- MySQL 8.x
- Redis(Lettuce) — Refresh Token 저장, 검색 결과 캐싱
- QueryDSL — 동적 검색
**동시성 제어**
- 낙관적 락(버전 컬럼) — 예약 슬롯 중복 예약 방지
**인증**
- JWT (Access / Refresh Token, Refresh 회전 + 재사용 감지)
**결제**
- PortOne V2 (빌링키 기반 후불 결제)
**AI**
- LLM 연동 (구조화 출력 + Tool Calling), 제공자는 `AiGateway` 인터페이스로 격리(미정, 착수 시점 결정)
**스케줄링**
- Spring Scheduler(`@Scheduled`) — 노쇼 자동판정, 승인 타임아웃, 결제 정산, 공공데이터 배치
**빌드/테스트**
- Gradle, JUnit5, Mockito, `@SpringBootTest`
**인프라 (도전 과제)**
- Docker, AWS(EC2 · RDS · ElastiCache)
- GitHub Actions (CI/CD)
- k6 (부하 테스트)
- WebSocket + STOMP (실시간 알림, 도전)
---
 
## 문서 목록
 
- [[INTRO]] — 기획 배경, 문제 정의, 핵심 기능, 서비스 흐름
- [[정책 결정 사항]] — 회원/프로필/검색·예약/AI/결제/노쇼 정책, MVP vs 확장 범위
- [[시스템 아키텍처]] — 아키텍처 개요, 패키지 구조, 상태 머신, 핵심 시퀀스
- [[ERD]] — 테이블 정의, ERD 다이어그램
- [[API 명세서]] — 엔드포인트별 요청/응답/에러코드
- [[Convention]] — Git 브랜치 전략, 커밋 컨벤션, PR 템플릿, 코드 리뷰 규칙
- [[역할 분담]] — 도메인별 담당자, 크로스팀 계약 포인트
- [[의사결정 로그]] — 주요 설계 결정과 그 이유(ADR)
- [[트러블슈팅]] — 개발 중 이슈와 해결 기록
 