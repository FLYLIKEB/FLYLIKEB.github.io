---
layout: none
title: "아카이브 — 선립"
---
{::nomarkdown}
<!doctype html><html lang="ko"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>아카이브 — 선립</title><style>
* {box-sizing:border-box}
body {margin:0; background:#f8f5ee; color:#29251f; font:1rem/1.65 system-ui,sans-serif; word-break:keep-all; overflow-wrap:anywhere}
main {max-width:64rem; margin:auto; padding:clamp(1.25rem,5vw,4.5rem)}
header {border-top:4px solid #832f34; padding-top:1.25rem}
h1,h2,li a {font-family:Georgia,'AppleMyungjo','Batang',serif}
h1 {font-size:clamp(3rem,8vw,6rem); line-height:1.15; margin:.25em 0}
h2 {font-size:clamp(1.6rem,4vw,2.4rem); line-height:1.35; margin:0}
small,time {color:#80343b; font:500 .85rem/1.5 system-ui,sans-serif; white-space:nowrap}
nav {display:flex; flex-wrap:wrap; gap:.3rem 1.4rem; border-block:1px solid #bbb1a3; padding:.7rem 0}
a {color:inherit; text-underline-offset:.25em}
nav a {padding:.35rem 0; font-size:.9rem}
a:hover,a:focus-visible {color:#832f34}
section {margin:3rem 0; scroll-margin-top:1rem}
section>p,li p,aside {color:#635b50}
ul {list-style:none; padding:0}
li {display:grid; grid-template-columns:3.2rem 1fr; gap:.5rem; padding:1rem 0; border-top:1px solid #d6cec0}
li a {font-size:1.22rem; font-weight:bold}
li p {margin:.3rem 0 0}
aside {font-size:.875rem; margin:1rem 0}
</style></head><body><main>
<header><h1>아카이브</h1><p>공유받은 링크와 자료를 주제별로 정리해 둔 곳입니다. 6개 폴더, 26편.</p></header>
<nav aria-label="주제별 폴더">
<a href="#agent-workflows">에이전트 워크플로 · 터미널 · 메모리 <small>4</small></a>
<a href="#review-security">코드 리뷰 · 보안 · 가드레일 <small>6</small></a>
<a href="#qa-release">QA · 테스트 · 앱 출시 <small>3</small></a>
<a href="#frontend-design">프론트 · 디자인 <small>6</small></a>
<a href="#3d-game">3D · 게임 <small>4</small></a>
<a href="#devops-infra">DevOps · CI/CD · 서버 <small>3</small></a>
</nav>
<section id="agent-workflows"><h2>에이전트 워크플로 · 터미널 · 메모리 <small>4편</small></h2><p>AI 에이전트를 실제로 굴리는 법 — 스킬·플러그인 생태계, 터미널·병렬 실행 세팅, 사내 코드·메신저 온보딩, 장기 기억 설계.</p><ul>
<li><time>12.06</time><div><a href="agent-workflows/2026-12-06-claude-codex-skills-and-omc-review.html">Claude Code·Codex 인기 스킬·플러그인과 OMC 여론 — 2026년 12월 정리</a><p>2026년 12월 기준 Claude Code·Codex 인기 스킬·플러그인과 OMC·OMX 여론 정리.</p></div></li>
<li><time>12.06</time><div><a href="agent-workflows/2026-12-06-mac-claude-codex-terminal-setup.html">맥에서 Claude Code·Codex 돌릴 때 터미널 세팅 — 2026년 12월 정리</a><p>맥에서 Claude Code·Codex를 돌릴 때 터미널·병렬 실행·알림·한글 입력 세팅.</p></div></li>
<li><time>12.05</time><div><a href="agent-workflows/2026-12-05-company-code-messenger-onboarding-tools.html">새 회사 첫 주에 사내 코드·메신저를 한 번에 파악하는 도구 29선 — Git 아키텍처 맵부터 Slack·ClickUp 히스토리, 사내 지식 통합까지 (실무 위험 표시)</a><p>새 회사 첫 주에 사내 코드·메신저·지식을 한 번에 훑는 도구 29선, 실무 위험 표시 포함.</p></div></li>
<li><time>11.29</time><div><a href="agent-workflows/2026-11-29-meow2149-agent-memory-subsystem-design.html">에이전트 장기 기억 시스템(Memory Subsystem) 9단계 설계 — Codex·Claude Code·OpenClaw·Hermes를 훑고 다시 짠 구조</a><p>Codex·Claude Code·OpenClaw·Hermes의 기억 구조를 훑고 다시 짠 에이전트 장기 기억 9단계 설계.</p></div></li>
</ul>
</section>
<section id="review-security"><h2>코드 리뷰 · 보안 · 가드레일 <small>6편</small></h2><p>리뷰를 어떻게 설계할지, AI 코딩을 어디서 멈추게 할지 — Claude Code 리뷰 팀, Cursor 가드레일, 보안 플러그인·버그헌터.</p><ul>
<li><time>12.06</time><div><a href="review-security/2026-12-06-ai-agent-mcp-security-guardrails.html">AI 에이전트가 읽는 MCP 서버·스킬을 먼저 검사한다 — agent-scan·claude-code-security-review·garak·PyRIT·promptfoo로 프롬프트 인젝션과 툴 포이즈닝 보기</a><p>에이전트·MCP 서버·스킬을 스캔하는 agent-scan, AI 코드 보안 리뷰 액션, LLM 취약점 스캐너 garak·PyRIT, 레드팀 평가 promptfoo의 2026-12 기준 실사용 설정과 신뢰 경계.</p></div></li>
<li><time>12.06</time><div><a href="review-security/2026-12-06-secret-dependency-container-scanning-stack.html">AI가 쓴 코드에서 비밀키부터 컨테이너 CVE까지 — gitleaks·TruffleHog·Trivy·Semgrep·OSV-Scanner·Scorecard를 실제로 붙이는 순서</a><p>시크릿·의존성·컨테이너·코드·저장소 위생을 나눠 맡는 스캐너 6종의 2026-12 기준 저장소·라이선스·설치 명령·CI 설정과, 각 도구가 실제로 놓치는 것.</p></div></li>
<li><time>12.02</time><div><a href="review-security/2026-12-02-s21walker-claude-bughunter-681-reports.html">「보안 점검해줘」가 원론만 늘어놓는 이유 — 공개 버그바운티 리포트 681건을 스킬로 박은 Claude-BugHunter</a><p>공개 버그바운티 리포트 681건을 스킬로 박아 넣은 Claude-BugHunter(스킬 85·커맨드 16).</p></div></li>
<li><time>12.01</time><div><a href="review-security/2026-12-01-ClaudeCode_love-claude-security-plugin-github-actions.html">PR마다 취약점을 찾아 검증하고, 위험하면 머지를 멈춘다 — Claude Security 플러그인의 GitHub Actions 지원</a><p>PR마다 취약점을 찾아 검증하고 위험하면 머지를 멈추는 Claude Security 플러그인의 GitHub Actions 지원 분석.</p></div></li>
<li><time>11.25</time><div><a href="review-security/2026-11-25-tyay2015-cursor-lauren-ai-coding-guardrails.html">Cursor 엔지니어 Lauren의 AI 코딩 가드레일 실전 회고</a><p>Cursor 엔지니어 Lauren이 하루 수백 개 PR을 합치는 AI 코딩 가드레일 실전 회고.</p></div></li>
<li><time>10.26</time><div><a href="review-security/2026-10-26-addyosmani-claude-code-code-review.html">Claude Code 팀의 코드 리뷰 — 6개 층의 검증, 그리고 &#x27;읽었는가&#x27; 대신 &#x27;무엇이 잘못될 수 있는가&#x27;</a><p>Claude Code 팀이 코드 리뷰를 6개 층으로 검증하는 방식 — &#x27;읽었는가&#x27; 대신 &#x27;무엇이 잘못될 수 있는가&#x27;를 묻는 리뷰 설계.</p></div></li>
</ul>
</section>
<section id="qa-release"><h2>QA · 테스트 · 앱 출시 <small>3편</small></h2><p>출시 전에 걸러내는 쪽 — 앱스토어 심사 거절 패턴, 페이지 소스 점검, 모바일 에이전트 테스터.</p><ul>
<li><time>12.03</time><div><a href="qa-release/2026-12-03-aibrary_ai-mobile-agent-testers.html">「앱 출시 전 AI 20명이 폰 20대로 테스트」 — 무료 오픈소스 mobile-agent-testers (Claude Code 에이전트 · MIT)</a><p>앱 출시 전 AI 페르소나 20명이 폰 20대로 테스트하는 무료 오픈소스 mobile-agent-testers.</p></div></li>
<li><time>11.29</time><div><a href="qa-release/2026-11-29-leehyoyoul-page-source-check-skill.html">&#x27;page-source-check&#x27; 스킬 — AI로 만든 홈페이지 페이지 소스에 남은 개인정보·비밀키 점검</a><p>AI로 만든 홈페이지 소스에 남은 개인정보·비밀키를 훑어주는 page-source-check 스킬.</p></div></li>
<li><time>11.26</time><div><a href="qa-release/2026-11-26-lucian__03-app-store-compliance-skill.html">&#x27;app-store-compliance&#x27; 스킬 — 앱스토어 심사 거절 패턴 124개 사전 점검</a><p>앱스토어 심사 거절 패턴 124개로 출시 전에 미리 점검하는 app-store-compliance 스킬.</p></div></li>
</ul>
</section>
<section id="frontend-design"><h2>프론트 · 디자인 <small>6편</small></h2><p>UI/UX, 디자인 시스템, 레퍼런스 사이트와 디자인 결과물을 뽑아내는 스킬.</p><ul>
<li><time>12.04</time><div><a href="frontend-design/2026-12-04-moodmode-ai-design-tools-5-setup.html">AI 디자인 도구 5종 설치 가이드 — Astryx·Hallmark·21st MCP·Hairline·Unslop</a><p>무드모드가 정리한 &#x27;AI에게 설치를 맡기는&#x27; 디자인 도구 5종 — 공식 저장소·실제 설치 명령·프롬프트·21st MCP 무료 한도와 API 키 주의까지.</p></div></li>
<li><time>12.01</time><div><a href="frontend-design/2026-12-01-double_burger_2-ai-ui-design-skills-5.html">AI 티 빼고 디자이너 수준 UI — 무료 오픈소스 Skill 5선</a><p>AI 티 빼고 디자이너 수준 UI를 뽑는 무료 오픈소스 디자인 스킬 5선.</p></div></li>
<li><time>12.01</time><div><a href="frontend-design/2026-12-01-teamdig-official-what-the-frontend.html">What the Frontend? — 웹사이트를 효과·기술·라이브러리로 뜯어 놓은 갤러리</a><p>웹사이트를 효과·기술·라이브러리로 뜯어 보여주는 갤러리 What the Frontend?.</p></div></li>
<li><time>11.30</time><div><a href="frontend-design/2026-11-30-lucass0x-design-resources-7.html">무료 웹·모바일 UI 디자인 &amp; 애니메이션 리소스 7선</a><p>무료 웹·모바일 UI 디자인과 애니메이션 레퍼런스 사이트 7선.</p></div></li>
<li><time>11.30</time><div><a href="frontend-design/2026-11-30-unjeon_auto-diagram-design-skill.html">다이어그램 52종을 브랜드 톤으로 뽑아주는 &#x27;diagram-design&#x27; 스킬</a><p>다이어그램 52종을 브랜드 톤으로 뽑아주는 diagram-design 스킬(깃허브 스타 7.5만).</p></div></li>
<li><time>11.28</time><div><a href="frontend-design/2026-11-28-aeng_kkang-generate-icons-skill.html">디자인 시스템에 맞춰 아이콘 세트를 새로 그려주는 &#x27;generate-icons&#x27; 스킬</a><p>디자인 시스템 톤에 맞춰 아이콘 세트를 새로 그려주는 generate-icons 스킬.</p></div></li>
</ul>
<a href="frontend-design/">프론트 · 디자인 폴더 열기 →</a>
</section>
<section id="3d-game"><h2>3D · 게임 <small>4편</small></h2><p>Three.js·셰이더, 로우폴리 제작 과정, 1인 게임용 에셋 생성 도구.</p><ul>
<li><time>12.01</time><div><a href="3d-game/2026-12-01-nemuina__zzZ-lowpoly-production-process.html">복잡한 소품은 사진을 뷰포트에 깔고 그 위에 로우폴리를 얹는다 — 化け猫零々의 로우폴리 제작 과정</a><p>사진을 뷰포트에 깔고 그 위에 로우폴리를 얹는 化け猫零々의 제작 과정.</p></div></li>
<li><time>11.30</time><div><a href="3d-game/2026-11-30-mapte_fireball-local-ai-game-asset-tools.html">1인 게임 개발용 로컬 AI 게임 소재 생성 툴 6선 — 캐릭터 4·8방향 애니메이션부터 타일·이펙트까지</a><p>1인 게임 개발용 로컬 AI 소재 생성 툴 6선 — 캐릭터 8방향 애니메이션·타일·이펙트.</p></div></li>
<li><time>11.25</time><div><a href="3d-game/2026-11-25-vibecoder_han-three-js-dot-3d-4steps.html">「3D를 도트처럼 보이게 만드는 법」 — Three.js 4단계 (@vibecoder_han)</a><p>3D를 도트처럼 보이게 만드는 Three.js 4단계 — 영상을 실제 API로 대응시킨 해석 포함.</p></div></li>
<li><time>07.17</time><div><a href="3d-game/2026-07-17-miikkomo-lowpoly-textures.html">미꼬모의 저화질 로우폴리 텍스처 실험</a><p>일부러 완성도를 낮춘 로우폴리 텍스처 실험 11장과 표면 관찰.</p></div></li>
</ul>
</section>
<section id="devops-infra"><h2>DevOps · CI/CD · 서버 <small>3편</small></h2><p>GitHub Actions, CI/CD 파이프라인, 원격 서버·SSH·보안 운영.</p><ul>
<li><time>12.06</time><div><a href="devops-infra/2026-12-06-github-actions-hardening-zizmor-pinact-oidc.html">GitHub Actions를 공격면에서 운영 도구로 — zizmor·pinact·harden-runner·actionlint·act, 그리고 OIDC 무키 배포까지</a><p>워크플로 정적 분석(zizmor)·버전 고정(pinact·lockfile)·러너 EDR(harden-runner)·문법 검사(actionlint)·로컬 실행(act)·OIDC 무키 배포를 2026-12 기준 설정과 함께 정리.</p></div></li>
<li><time>12.06</time><div><a href="devops-infra/2026-12-06-remote-server-ssh-hardening-and-monitoring.html">원격 서버 한 대를 안전하게 굴리기 — Tailscale SSH·Cloudflare Tunnel·ufw·fail2ban·Caddy, 그리고 Beszel·Dozzle·Uptime Kuma·Lazydocker</a><p>공인 IP에 22번을 열지 않고 서버에 들어가는 법(Tailscale SSH·Cloudflare Tunnel), 최소 방화벽·자동 차단·SSH 감사, Caddy HTTPS, 가벼운 모니터링 4종의 2026-12 기준 설치와 설정.</p></div></li>
<li><time>12.06</time><div><a href="devops-infra/2026-12-06-zero-downtime-deploy-kamal-coolify-dokploy.html">혼자서 무중단 배포까지 — Kamal 2·Coolify·Dokploy로 서버 한 대에 올리고, buildx 캐시로 빌드를 줄이는 실전 구성</a><p>Kamal 2의 kamal-proxy 무중단 교체, Coolify·Dokploy의 셀프호스팅 PaaS, Docker 멀티스테이지와 GitHub Actions 캐시, 환경 보호 규칙·롤백까지 2026-12 기준 실제 명령과 설정.</p></div></li>
</ul>
<a href="devops-infra/">DevOps · 서버 폴더 열기 →</a>
</section>
<aside>예전 주소로 들어와도 새 주소로 자동 이동합니다.</aside>
</main></body></html>
{:/nomarkdown}
