---
title: Engineering
layout: landing
description: 기술 상세 포트폴리오
image: assets/images/project.jpg
nav-menu: true
weight: 3
---

<!-- Main -->
<div id="main">

<!-- New ERP -->
<section id="new-erp">
	<div class="inner">
		<header class="major">
			<h2>신ERP 이관</h2>
		</header>
		<p><i><b>교육업체 사내 ERP 이관 — AI 에이전트 팀으로 진행하는 1인 외주 개발 (Multi-session Orchestration)</b></i></p>
		<p>Classic ASP + MSSQL로 오래 운영해 온 사내 ERP를 Spring Boot + MariaDB 신ERP로 옮기는 프로젝트. 업무 규칙이 저장 프로시저와 화면 소스에 흩어져 있고 회원·수업·회계가 같은 테이블을 함께 써서 부서별 단계 전환이 불가능한 상황에서, 구ERP 화면·업무를 그대로 보존하며 이관</p>
		<br>
		<div id="new-erp-details" class="spotlights">
			<header class="major">
				<h4>멀티 세션 에이전트 팀 운영</h4>
			</header>
			<p>오케스트레이터 세션이 작업 배분·조율·사용자 결정을 맡고, 포팅 세션 2개가 각각 밤 새로 고침·스테이징 시험과 [지도교사] 메뉴 포팅을 병렬로 진행. 세션끼리 메시지로 <b>앱 포트·브라우저 세션·시험 계정·DB 쓰기 시간대</b>를 나눠 서로의 작업을 깨뜨리지 않도록 운영. 하네스는 직접 만든 cc-baseline 사용.</p>
			<ul class="actions" style="text-align: center;">
				<li><a href="all_posts.html#멀티-세션-에이전트-팀-운영" class="button">자세히 보기</a></li>
			</ul>
			<header class="major">
				<h4>단계별 검증 관문과 사실 검증</h4>
			</header>
			<p>단계가 끝날 때마다 전체 테스트 → 보안감사·코드리뷰 에이전트 병렬 리뷰 → E2E 화면 시험 에이전트 병렬 실행 → <b>fact-auditor 독립 사실 검증</b> → 사용자 승인 순으로 통과해야 커밋. 사실 검증 단계에는 검증자를 시험하는 거짓 항목을 섞어 넣어, 검증자가 근거 없이 통과시키는지까지 확인.</p>
			<ul class="actions" style="text-align: center;">
				<li><a href="all_posts.html#단계별-검증-관문과-사실-검증" class="button">자세히 보기</a></li>
			</ul>
			<header class="major">
				<h4>모듈 경계와 데이터 소유권</h4>
			</header>
			<p>신ERP를 global·payment(입금)·settle(정산)·counsel(담임교사)·tutor(지도교사) 등 모듈로 나누고, 의존 방향을 하류→상류 한 방향으로 고정해 <b>ArchUnit 테스트</b>가 강제. 테이블마다 주인 모듈을 1개로 정한 소유권 목록을 두어 위반 시 테스트 실패. 회계 DB는 입금과 정산을 분리하고 정산→입금 한 방향만 참조.</p>
			<ul class="actions" style="text-align: center;">
				<li><a href="all_posts.html#모듈-경계와-데이터-소유권" class="button">자세히 보기</a></li>
			</ul>
			<header class="major">
				<h4>병행 운영과 트러블슈팅</h4>
			</header>
			<p>실제 업무는 구ERP에서 하고, 신ERP 스테이징은 매일 밤 구ERP 운영 DB(읽기 전용)로 새로 고쳐 같은 계산 결과를 대조하는 그림자 운영. 밤 새로 고침의 외래키 삭제 순서 문제, 인덱스 누락으로 21초 걸리던 화면, 요청 본문 이중 직렬화 등 이관 중 만난 문제를 원인부터 해결.</p>
			<ul class="actions" style="text-align: center;">
				<li><a href="all_posts.html#병행-운영과-트러블슈팅" class="button">자세히 보기</a></li>
			</ul>
		</div>
		<br>
		<h4>Tech Stack</h4>
		<ul>
			<li><b>Backend:</b> Java 21, Spring Boot 3.5, Gradle</li>
			<li><b>Frontend:</b> Thymeleaf 서버 렌더링</li>
			<li><b>Database:</b> MariaDB 11.4 (신ERP), MSSQL (구ERP 원본), Redis</li>
			<li><b>Infra:</b> Docker Compose (Colima) — MariaDB · Redis · S3 호환 저장소 · MSSQL</li>
			<li><b>Architecture Test:</b> ArchUnit (모듈 의존 방향 · 테이블 소유권)</li>
			<li><b>AI:</b> Claude Code 멀티 세션, cc-baseline 하네스 (security-auditor · code-reviewer · e2e-tester · fact-auditor), Playwright</li>
		</ul>

		<h4>개발기간</h4>
		<p>2026년 11월 ~ 진행 중</p>
	</div>
</section>

<!-- cc-baseline -->
<section id="cc-baseline">
	<div class="inner">
		<header class="major">
			<h2>cc-baseline</h2>
		</header>
		<p><i><b>Claude Code 하네스 번들 인스톨러 — 개발환경 표준화 사이드 프로젝트</b></i></p>
		<p>머신이 바뀌어도 동일한 AI 코딩 환경을 재현하기 위한 도구. 행동규칙·에이전트·스킬·훅·MCP 설정을 하나의 번들로 묶어, 기존 설정을 덮어쓰지 않고 병합 설치하는 npx 인스톨러</p>
		<p>※ 개별 기능은 독립 스킬로 분리하여 유료 판매 중이며, 소스는 비공개입니다.</p>
		<br>
		<div id="cc-baseline-details" class="spotlights">
			<header class="major">
				<h4>5-에이전트 QA 파이프라인 설계</h4>
			</header>
			<p>design-director(방향 결정) → publisher(마크업·CSS 작성) → security-auditor + code-reviewer(병렬 리뷰) → e2e-tester(동작 검증)의 5단계 파이프라인을 정의. 각 게이트의 소유자를 <b>중복제거 매트릭스</b>로 명시하여 에이전트끼리 같은 검사를 반복하지 않도록 했고, 모든 이슈에 <code>decision_type</code>(auto / design / business)을 부여해 자동 수정 대상과 사용자 판단이 필요한 항목을 분리.</p>
			<ul class="actions" style="text-align: center;">
				<li><a href="all_posts.html#5-에이전트-qa-파이프라인-설계" class="button">자세히 보기</a></li>
			</ul>
			<header class="major">
				<h4>런타임 결함 게이트 (§0 Pre-pass)</h4>
			</header>
			<p>정적 리뷰로는 구조적으로 잡히지 않는 결함군(에러 화면, 동작하지 않는 버튼)을 잡기 위해 e2e-tester에 필수 사전검사를 내장. 화면 전환·클릭마다 에러가 없는지 확인하고, 클릭 가능한 요소를 모두 눌러 반응이 없으면 FAIL 처리.</p>
			<ul class="actions" style="text-align: center;">
				<li><a href="all_posts.html#런타임-결함-게이트-설계" class="button">자세히 보기</a></li>
			</ul>
			<header class="major">
				<h4>비파괴 병합 & 자가 진단</h4>
			</header>
			<p>사용자의 기존 <code>~/.claude</code> 설정을 보존하는 것이 설계의 제1원칙. 문서·훅·MCP 설정을 유형별로 다르게 병합하며 설치 전 타임스탬프 백업을 남김. 실제로 세션종료 훅이 23회 중복 등록된 설치 사례를 발견해, 첫 항목만 교체하고 멈추던 병합 로직을 전량 수렴 방식으로 수정하고 <code>--doctor</code>가 중복 등록을 경고하도록 보강.</p>
			<ul class="actions" style="text-align: center;">
				<li><a href="all_posts.html#비파괴-병합--자가-진단" class="button">자세히 보기</a></li>
			</ul>
			<header class="major">
				<h4>보안 스캔 & 감사 리포트 자동화</h4>
			</header>
			<p>semgrep(SAST) · gitleaks(시크릿) · trivy(SCA)를 실제로 실행해 JSON + Markdown 구조화 리포트를 생성. 스캐너가 설치되어 있지 않으면 조용히 건너뛰지 않고 <code>scanner-gap</code> 이슈로 명시 보고하며, 에이전트·커맨드 정의 파일 자체의 <b>프롬프트 인젝션 패턴</b>도 점검 대상에 포함. 결과 JSON은 심각도순 색상 코딩된 HTML 리포트로 변환되어 스캔 종료 시 자동으로 열림.</p>
			<ul class="actions" style="text-align: center;">
				<li><a href="all_posts.html#보안-스캔--감사-리포트-자동화" class="button">자세히 보기</a></li>
			</ul>
		</div>
		<br>
		<h4>Tech Stack</h4>
		<ul>
			<li><b>Runtime:</b> Node.js 18+ (외부 의존성 0 — 내장 모듈만 사용)</li>
			<li><b>CLI:</b> 설치 오케스트레이션, 훅 충돌 감지</li>
			<li><b>Merge:</b> 문서·훅·MCP 설정 유형별 비파괴 병합</li>
			<li><b>Templates:</b> CLAUDE.md, memory 16개, agents 5개, commands 4개 (총 33개 파일)</li>
			<li><b>Integration:</b> Claude Code Hooks, MCP (Playwright ×5 병렬), terminal-notifier</li>
			<li><b>Scanners:</b> semgrep, gitleaks, trivy (자동 설치)</li>
			<li><b>Install:</b> <code>npx</code> 단일 명령 설치, <code>--dry-run</code> / <code>--doctor</code> / <code>--uninstall</code> 지원</li>
		</ul>

		<h4>개발기간</h4>
		<p>2026년 4월 ~ 진행 중</p>
	</div>
</section>

<!-- Grimbang -->
<section id="grimbang">
	<div class="inner">
		<header class="major">
			<h2>Grimbang (그림방)</h2>
		</header>
		<p><i><b>AI 유튜브 썸네일 생성 SaaS — 바이브코딩 1인 풀스택 개발 (Prompt Engineering)</b></i></p>
		<p>"Your Sentence, Becomes Art." — 한 문장의 프롬프트로 유튜브 썸네일을 생성하고, 자연어 지시만으로 정밀 편집까지 수행하는 SaaS 서비스</p>
		<br>
		<div id="grimbang-details" class="spotlights">
			<header class="major">
				<h4>AI 파이프라인 아키텍처</h4>
			</header>
			<p>5개 AI 모델 비교 후 Gemini 3.1 Flash를 단일 생성 모델로 선정 (Global Elo #2, 2K 네이티브). 정밀 편집은 Kontext Pro + Recraft Crisp 2단계 파이프라인으로 <b>45% 비용 절감</b>. PostgreSQL 단일 UPDATE문으로 크레딧 원자적 차감 및 실패 시 자동 롤백. Gemini 3.1 실패 시 2.5 Flash 자동 Fallback.</p>
			<ul class="actions" style="text-align: center;">
				<li><a href="all_posts.html#ai-파이프라인-설계" class="button">자세히 보기</a></li>
			</ul>
			<header class="major">
				<h4>한글 NLP & Prompt Engineering</h4>
			</header>
			<p>비라틴 문자 자동 감지 → Gemini 2.5 Flash 번역 → Kontext 전달 파이프라인. 유튜브 CTR 이론(Rule of Thirds, 색상 심리학, 호기심 갭)을 70줄 시스템 프롬프트에 압축하여 전문가 수준 썸네일 자동 생성.</p>
			<ul class="actions" style="text-align: center;">
				<li><a href="all_posts.html#한글-nlp--프롬프트-엔지니어링" class="button">자세히 보기</a></li>
			</ul>
		</div>
		<br>
		<h4>Tech Stack</h4>
		<ul>
			<li><b>Frontend:</b> Next.js 16, React 19, Tailwind CSS v4, TypeScript 5</li>
			<li><b>Backend:</b> Next.js API Routes (Serverless), Vercel</li>
			<li><b>Database & Auth:</b> Supabase (Google OAuth, PostgreSQL, Storage)</li>
			<li><b>AI:</b> Google Gemini 3.1 Flash (생성), fal.ai FLUX Kontext Pro + Recraft Crisp Upscale (정밀 편집)</li>
			<li><b>Payments:</b> Polar (구독 결제)</li>
		</ul>

		<h4>개발기간</h4>
		<p>2026년 2월초 ~ 3월말</p>

		<p><a href="https://grimbang.art" target="_blank">서비스 바로가기</a> &nbsp;|&nbsp; <a href="https://github.com/fffight88/grimbang-public" target="_blank">GitHub</a></p>
	</div>
</section>

<!-- AllviA Admin -->
<section id="allviA-admin">
	<div class="inner">
		<header class="major">
			<h2>AllviA Admin</h2>
		</header>
		<p><i><b>B2B 교육 플랫폼 관리자 시스템 — 바이브코딩 1인 풀스택 개발 (Harness Engineering)</b></i></p>
		<p>학생·강사·기관을 통합 관리하는 멀티테넌트 어드민 대시보드. AOP 기반 감사 로깅, RSA+AES 하이브리드 암호화, 선언적 RBAC, 6개 언어 다국어 지원까지 엔터프라이즈 수준의 보안·컴플라이언스를 구현한 관리 시스템</p>
		<br>
		<div id="allvia-admin-details" class="spotlights">
			<header class="major">
				<h4>Harness Engineering — AI 협업 개발</h4>
			</header>
			<p>Claude Code를 핵심 개발 파트너로 활용하여 1인 풀스택 개발을 실현. OpenSpec 기반 요구사항 명세 → AI 구현 → 검증의 체계적 워크플로우를 구축하고, 19개 참조 문서(코드 컨벤션, DB 규칙, 보안 가이드 등)를 CLAUDE.md로 관리하여 AI가 프로젝트 맥락을 완전히 이해한 상태에서 코드를 생성. AOP 감사 로깅, 암호화 파이프라인, i18n 시스템까지 엔터프라이즈급 기능을 빠르게 구현.</p>
			<ul class="actions" style="text-align: center;">
				<li><a href="all_posts.html#harness-engineering--ai-협업-개발" class="button">자세히 보기</a></li>
			</ul>
			<header class="major">
				<h4>보안 & 암호화 아키텍처</h4>
			</header>
			<p>서버 세션 기반 인증에 이메일 OTP 2차 인증(6자리, 5분 TTL)을 결합. 민감 데이터 전송 시 세션별 RSA 2048-bit 키 교환 후 AES-256-CBC로 요청/응답 전체를 암호화하며, 키는 Redis에 24시간 TTL로 관리. 5회 로그인 실패 시 계정 잠금 + IP SHA-256 해싱으로 개인정보 보호.</p>
			<ul class="actions" style="text-align: center;">
				<li><a href="all_posts.html#보안--암호화-아키텍처" class="button">자세히 보기</a></li>
			</ul>
			<header class="major">
				<h4>AOP 감사 로깅 & 선언적 RBAC</h4>
			</header>
			<p>AspectJ가 Repository.save()를 인터셉트하여 모든 데이터 변경을 자동 기록 — 관리자 ID, 해싱된 IP, 타임스탬프, 엔티티 변경분(delta)을 불변 감사 로그로 저장하며 비밀번호·토큰 등 민감 필드는 자동 제외. 커스텀 <code>@RequirePermission</code> 어노테이션으로 메뉴 코드 + CRUD 액션을 선언적으로 제어하고, 인터셉터 체인이 런타임에 권한을 검증.</p>
			<ul class="actions" style="text-align: center;">
				<li><a href="all_posts.html#aop-감사-로깅--권한-제어" class="button">자세히 보기</a></li>
			</ul>
			<header class="major">
				<h4>멀티테넌트 & 확장성</h4>
			</header>
			<p>기관별 데이터 격리(관리자당 접근 가능 기관 필터링), QueryDSL 타입 세이프 동적 쿼리, S3 Presigned URL 직접 업로드(백엔드 무경유), Apache POI 기반 Excel 대량 등록(행별 성공/실패 피드백), Kafka 비동기 이벤트 처리. 6개 언어(한/영/일/베트남/우즈벡/몽골) i18n을 Cookie 기반 로케일로 지원.</p>
			<ul class="actions" style="text-align: center;">
				<li><a href="all_posts.html#멀티테넌트--확장성" class="button">자세히 보기</a></li>
			</ul>
		</div>
		<br>
		<h4>Tech Stack</h4>
		<ul>
			<li><b>Backend:</b> Spring Boot 3.3.0, Java 21, Gradle (멀티모듈)</li>
			<li><b>Database:</b> PostgreSQL, Spring Data JPA, QueryDSL 5.0, Hibernate</li>
			<li><b>Cache & Session:</b> Redis (암호화 키 TTL, 캐시)</li>
			<li><b>Security:</b> Spring Security, HttpSession, RSA+AES 하이브리드 암호화</li>
			<li><b>Infra:</b> AWS S3 (Presigned URL), Kafka (비동기 메시징)</li>
			<li><b>Frontend:</b> Thymeleaf, Alpine.js, KendoUI Grid</li>
			<li><b>API:</b> Springdoc OpenAPI 3.0, OpenAPI Generator (JS 클라이언트 자동 생성)</li>
		</ul>

		<h4>개발기간</h4>
		<p>2025년 11월 ~ 2026년 3월</p>
	</div>
 </section>
</div>