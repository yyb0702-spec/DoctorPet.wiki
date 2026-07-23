<html>
<body>
<!--StartFragment--><h1 dir="ltr" class="text-text-100 mt-3 -mb-1 text-[1.375rem] font-bold" data-sourcepos="1:1-1:12;0-11">SmartCare</h1>

<p class="font-claude-response-body break-words whitespace-normal" dir="ltr" data-sourcepos="3:1-3:61;13-73">AI를 통해 내 반려동물의 정보을 입력하고, 간단한 예방조치 뒤 근처 전문동물병원으로 예약을 도와주는 플랫폼</p>

<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h2 dir="ltr" class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold" data-sourcepos="7:1-7:11;80-90">팀원 및 역할</h2>

<div dir="ltr" class="overflow-x-auto w-full px-2 mb-6 print:overflow-x-visible" data-sourcepos="9:1-14:21;92-234">
역할 | 담당자 | 도메인
-- | -- | --
A | 윤영범 | 인증/회원, 반려동물 프로필, 공통설정
B | 라예실 | 병원, 검색, 공공데이터, AI
C | 박송이 | 예약, 배포
D | 김준형 | 결제, 알림

</div>

<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h2 dir="ltr" class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold" data-sourcepos="18:1-18:9;241-249">기술 스택</h2>

<p class="font-claude-response-body break-words whitespace-normal" dir="ltr" data-sourcepos="20:1-20:12;251-262"><strong>Backend</strong></p>

<ul dir="ltr" class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3 print:block print:space-y-1" data-sourcepos="21:1-22:48;263-320">
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="21:1-21:10;263-272">Java 21</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="22:1-22:48;273-320">Spring Boot, Spring Data JPA, Spring Security</li>
</ul>

<p class="font-claude-response-body break-words whitespace-normal" dir="ltr" data-sourcepos="24:1-24:9;322-330"><strong>Data</strong></p>

<ul dir="ltr" class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3 print:block print:space-y-1" data-sourcepos="25:1-27:19;331-407">
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="25:1-25:12;331-342">MySQL 8.x</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="26:1-26:46;343-388">Redis(Lettuce) — Refresh Token 저장, 검색 결과 캐싱</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="27:1-27:19;389-407">QueryDSL — 동적 검색</li>
</ul>

<p class="font-claude-response-body break-words whitespace-normal" dir="ltr" data-sourcepos="29:1-29:11;409-419"><strong>동시성 제어</strong></p>

<ul dir="ltr" class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3 print:block print:space-y-1" data-sourcepos="30:1-30:32;420-451">
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="30:1-30:32;420-451">낙관적 락(버전 컬럼) — 예약 슬롯 중복 예약 방지</li>
</ul>

<p class="font-claude-response-body break-words whitespace-normal" dir="ltr" data-sourcepos="32:1-32:7;453-459"><strong>인증</strong></p>

<ul dir="ltr" class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3 print:block print:space-y-1" data-sourcepos="33:1-33:52;460-511">
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="33:1-33:52;460-511">JWT (Access / Refresh Token, Refresh 회전 + 재사용 감지)</li>
</ul>

<p class="font-claude-response-body break-words whitespace-normal" dir="ltr" data-sourcepos="35:1-35:7;513-519"><strong>결제</strong></p>

<ul dir="ltr" class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3 print:block print:space-y-1" data-sourcepos="36:1-36:28;520-547">
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="36:1-36:28;520-547">PortOne V2 (빌링키 기반 후불 결제)</li>
</ul>

<p class="font-claude-response-body break-words whitespace-normal" dir="ltr" data-sourcepos="38:1-38:7;549-555"><strong>AI</strong></p>

<ul dir="ltr" class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3 print:block print:space-y-1" data-sourcepos="39:1-39:75;556-630">
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="39:1-39:75;556-630">LLM 연동 (구조화 출력 + Tool Calling), 제공자는 <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">AiGateway</code> 인터페이스로 격리(미정, 착수 시점 결정)</li>
</ul>

<p class="font-claude-response-body break-words whitespace-normal" dir="ltr" data-sourcepos="41:1-41:9;632-640"><strong>스케줄링</strong></p>

<ul dir="ltr" class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3 print:block print:space-y-1" data-sourcepos="42:1-42:69;641-709">
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="42:1-42:69;641-709">Spring Scheduler(<code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">@Scheduled</code>) — 노쇼 자동판정, 승인 타임아웃, 결제 정산, 공공데이터 배치</li>
</ul>

<p class="font-claude-response-body break-words whitespace-normal" dir="ltr" data-sourcepos="44:1-44:11;711-721"><strong>빌드/테스트</strong></p>

<ul dir="ltr" class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3 print:block print:space-y-1" data-sourcepos="45:1-45:45;722-766">
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="45:1-45:45;722-766">Gradle, JUnit5, Mockito, <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">@SpringBootTest</code></li>
</ul>

<p class="font-claude-response-body break-words whitespace-normal" dir="ltr" data-sourcepos="47:1-47:16;768-783"><strong>인프라 (도전 과제)</strong></p>

<ul dir="ltr" class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3 print:block print:space-y-1" data-sourcepos="48:1-51:33;784-894">
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="48:1-48:39;784-822">Docker, AWS(EC2 · RDS · ElastiCache)</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="49:1-49:25;823-847">GitHub Actions (CI/CD)</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="50:1-50:14;848-861">k6 (부하 테스트)</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="51:1-51:33;862-894">WebSocket + STOMP (실시간 알림, 도전)</li>
</ul>

<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h2 dir="ltr" class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold" data-sourcepos="55:1-55:9;901-909">문서 목록</h2>

<ul dir="ltr" class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3 print:block print:space-y-1" data-sourcepos="57:1-65:29;911-1272">
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="57:1-57:44;911-954">[[프로젝트 소개]] — 기획 배경, 문제 정의, 핵심 기능, 서비스 흐름</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="58:1-58:56;955-1010">[[정책 결정 사항]] — 회원/프로필/검색·예약/AI/결제/노쇼 정책, MVP vs 확장 범위</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="59:1-59:48;1011-1058">[[시스템 아키텍처]] — 아키텍처 개요, 패키지 구조, 상태 머신, 핵심 시퀀스</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="60:1-60:30;1059-1088">[[ERD]] — 테이블 정의, ERD 다이어그램</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="61:1-61:34;1089-1122">[[API 명세서]] — 엔드포인트별 요청/응답/에러코드</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="62:1-62:49;1123-1171">[[컨벤션]] — Git 브랜치 전략, 커밋 컨벤션, PR 템플릿, 코드 리뷰 규칙</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="63:1-63:36;1172-1207">[[역할 분담]] — 도메인별 담당자, 크로스팀 계약 포인트</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="64:1-64:36;1208-1243">[[의사결정 로그]] — 주요 설계 결정과 그 이유(ADR)</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2" data-sourcepos="65:1-65:29;1244-1272">[[트러블슈팅]] — 개발 중 이슈와 해결 기록</li></ul><!--EndFragment-->
</body>
</html>