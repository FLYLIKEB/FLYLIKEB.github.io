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
<header><h1>아카이브</h1><p>공유받은 링크와 자료를 주제별로 정리해 둔 곳입니다. 6개 폴더, 63편.</p></header>
<nav aria-label="주제별 폴더">
<a href="#agent-workflows">에이전트 워크플로 · 터미널 · 메모리 <small>21</small></a>
<a href="#review-security">코드 리뷰 · 보안 · 가드레일 <small>6</small></a>
<a href="#qa-release">QA · 테스트 · 앱 출시 <small>3</small></a>
<a href="#frontend-design">프론트 · 디자인 <small>6</small></a>
<a href="#3d-game">3D · 게임 <small>4</small></a>
<a href="#devops-infra">DevOps · CI/CD · 서버 <small>23</small></a>
</nav>
<section id="agent-workflows"><h2>에이전트 워크플로 · 터미널 · 메모리 <small>21편</small></h2><p>AI 에이전트를 실제로 굴리는 법 — 스킬·플러그인 생태계, 터미널·병렬 실행 세팅, 사내 코드·메신저 온보딩, 장기 기억 설계.</p><ul>
<li><time>12.19</time><div><a href="agent-workflows/2026-12-19-daily-trending-tools.html">영상은 스킬이 연출하고 · 에이전트는 클라우드로 옮기고 · 회의록은 내 맥에만 남기는 세 가지 — cinetic · cloudroom · anarlog (2026-12-19)</a><p>브리프 한 줄로 론칭 필름·모션 그래픽을 만들고 컷·소리·수출까지 검수하게 하는 Claude Code·Codex용 모션 디자인 스킬 Leonxlnx/cinetic v3(MIT, 스타 3,966, 오늘 전체·TypeScript 트렌딩 +768, 12-16 v3.0.0 — Remotion 킷은 Node 22+와 Remotion 자체 라이선스(3인 초과 회사는 유료), 음원 기록은 별도 약관), Claude Code·Codex·Pi 등을 격리된 클라우드 샌드박스에서 돌리고 실행 중인 세션을 맥과 클라우드 사이로 옮기는 Apache-2.0 데스크톱 앱 davidondrej/cloudroom(스타 2,758, 오늘 TS 트렌딩 +94, 12-18 gui-v209 — 클라우드 크레딧 무료 1,000 소진 후 유료(Pro $50/월부터), 에이전트는 승인 프롬프트 없이 돌고 앱 사용 통계 전송), 봇 없이 기기 소리로 받아 적고 로컬 SQLite에 저장하며 로컬 MCP·CLI로 에이전트가 회의록을 읽게 하는 Granola 오픈소스 대안 fastrepl/anarlog(MIT·엔터프라이즈 별도, 스타 10,539, 12-18 desktop_v2.0.20 — 2.0.20부터 마이크 자동 녹음 카운트다운·자동 요약 기본 켜짐, SOC 2 등 인증 없음·선택 클라우드는 미국) — 2026-12-19 08:24~08:40 KST에 저장소·라이선스·스타·릴리스·설치·주의점을 직접 확인했다.</p></div></li>
<li><time>12.18</time><div><a href="agent-workflows/2026-12-18-daily-trending-tools.html">Gemini는 공식 스킬로 API를 가르치고 · 여러 AI 구독은 한 풀에 묶고 · 3D 캐릭터는 브라우저에서 빚는 세 가지 — gemini-skills · magpie · Humanoit (2026-12-18)</a><p>Gemini API·SDK·모델 상호작용을 스킬 6종으로 정리해 Claude Code·Codex·Cursor·Antigravity에 붙이는 Google 공식 저장소 google-gemini/gemini-skills(Apache-2.0, 스타 5,926, plugin.json 2.15.0, 12-17 2.15.0 갱신과 함께 오늘 전체·Python 트렌딩 +242 — Google 자체 평가 87%/96%, 다만 '공식 지원 제품 아님' 고지), Claude·ChatGPT·Copilot·GLM·Kimi 구독부터 API 키·로컬 모델까지 127.0.0.1:3425 로컬 게이트웨이 하나로 모아 어떤 에이전트든 쓰게 하고 할당량이 떨어지면 다음 계정으로 넘기는 yetone/magpie(MIT, 스타 49,882, 오늘 Go 트렌딩 +407, 최신 v0.1.6651 — 기본으로 에이전트 로그인 파일·키체인을 읽고 하루 1회 사용 통계 전송, 이슈 7,131건 열림·PR 불가), 브라우저에서 얼굴·몸 조형, 가닥 단위 머리, 패턴 재봉·천 시뮬레이션, 리깅·GLB/OBJ 수출까지 하는 오픈소스 3D 캐릭터 에디터 azakhary/humanoit(MIT, 스타 1,576, 2026-12-15 공개 후 이틀, 12-17 야간 커밋 — Companion 필수·첫 설정 최대 약 186 MB(제3자 정리 440 MB)·Chrome/Edge, 캐릭터·리그 자산은 MIT 아닌 별도 약관) — 2026-12-18 08:16~08:25 KST에 저장소·라이선스·스타·릴리스·설치·주의점을 직접 확인했다.</p></div></li>
<li><time>12.17</time><div><a href="agent-workflows/2026-12-17-daily-trending-tools.html">클로드 코드는 규칙집으로 배우고 · 설명 영상은 코드로 굽고 · 건물 붕괴는 22배 빠르게 계산하는 세 가지 — claude-code-best-practice · explainer-video · Physika (2026-12-17)</a><p>Claude Code의 서브에이전트·커맨드·스킬·훅·MCP·메모리·에이전트 팀을 베스트 프랙티스와 실행 예제로 짝지어 정리하고 Claude Code 제작자 Boris Cherny 등의 팁 84개를 출처 링크와 함께 모은 claude-code-best-practice(MIT, 스타 71,233, 오늘 전체 트렌딩 4위 +899, v2.1.348 기준 — 설치는 없고 읽는 참고서, 커뮤니티·후원 링크 포함), Vox·Kurzgesagt·Fern·3Blue1Brown 등의 화풍을 Three.js·WebGL·Canvas 코드로 재현한 132개 템플릿으로 16:9·9:16 1080p 설명 영상을 로컬에서 굽는 스킬 explainer-video(MIT, 스타 2,673, Playwright·FFmpeg·edge-tts — 스킬 안에 유료 Renoise AI 추천 문구·제휴 링크), Blender의 rigid body를 Jolt 기반 엔진으로 바꿔 파괴·프랙처·먼지까지 CPU에서 베이크하는 에이전트용 물리 엔진 Physika(엔진 MIT 또는 Apache-2.0·Blender 애드온 GPL-3.0-or-later, 스타 52, 2026-12-16 론칭·당일 v0.1.0→v0.2.0, Blender 대비 2.4~21.9배 빠르다는 저장소 주장 — 강체·파괴만 지원, Blender 4.5+) — 2026-12-17 08:19~08:29 KST에 저장소·라이선스·스타·릴리스·설치·주의점을 직접 확인.</p></div></li>
<li><time>12.16</time><div><a href="agent-workflows/2026-12-16-daily-trending-tools.html">문서는 스킬로 굽고 · 공격은 승인 위에서 돌고 · 마인크래프트는 러스트로 다시 짓는 세 가지 — Skill Seekers · Decepticon · Horizon (2026-12-16)</a><p>공식 문서·GitHub 저장소·PDF·영상·위키 export를 에이전트가 쓰는 스킬 폴더로 구워 주는 Skill Seekers(MIT, 스타 15,509, PyPI 3.11.0·Python 3.10+, 23개 패키지 타깃·MCP 서버·SQLite 색인 — README 상단 새 기능은 아직 미릴리스 development 브랜치, 기본 보강 수준이 내 모델을 호출), 승인된 대상과 RoE를 먼저 받고 16개 전문 에이전트가 리콘→익스플로잇→권한상승→측면이동→C2를 Kali 샌드박스에서 도는 레드팀 에이전트 Decepticon(Apache-2.0, 스타 15,923, 오늘 전체·Python 트렌딩 1위 +1,689, 자체 포크 XBOW 벤치 102/104 — research 텔레메트리는 추론·명령 원문까지 전송, Rust 포팅·데스크톱 앱 미완), Minecraft Java 26.3을 처음부터 Rust·wgpu로 다시 구현해 기존 월드·바닐라 서버를 그대로 여는 Horizon(LGPL-3.0-or-later, 스타 13,930, 오늘 Rust 트렌딩 1위 +1,215, 정품 Java Edition 26.3 필요 — 이슈 1,526건·Linux ARM 미지원, 벤치 방법과 한계를 문서로 공개) — 2026-12-16 08:2x KST에 저장소·라이선스·스타·릴리스·설치·주의점을 직접 확인.</p></div></li>
<li><time>12.15</time><div><a href="agent-workflows/2026-12-15-daily-trending-tools.html">요금은 세션에서 배워 깎고 · 3D는 95개 규칙으로 짓고 · 채널은 유지율 숫자로 읽는 세 가지 — TokenEconomizer · blender-skills · youtube-agent-skill (2026-12-15)</a><p>세션을 거듭할수록 저장소에 맞는 규칙·도구·루프를 학습해 코딩 에이전트 요금을 깎는 Microsoft Research·UC Berkeley의 플러그인 TokenEconomizer(MIT, 스타 9,152, arXiv 기준 평균 비용 -18.4~-30.9%·30개 조합 전부 절감·Pass@1은 5개 중 4개 상승, v0.1.0 — 마지막 커밋 12-01), 블렌더 안에서 95개 규칙으로 에셋을 짓게 하는 스킬 팩 blender-skills(MIT, 스타 7,792, 오늘 TS 트렌딩 +317, 레퍼런스 175 — BlenderMCP 브리지 필수, 켜 둔 블렌더에서 임의 파이썬 실행), 유튜브 스튜디오 유지율 CSV와 자막을 숫자로 읽어 고칠 곳 하나를 남기는 Claude 스킬 11종 youtube-agent-skill(MIT, 스타 10,078·포크 2,679, 오늘 Python 트렌딩 +179 — 9월 16일 커밋 하나 이후 업데이트 없음, 훅·제목 휴리스틱은 영어 기준) — 2026-12-15 08:2x KST에 저장소·라이선스·스타·릴리스·설치·주의점을 직접 확인.</p></div></li>
<li><time>12.14</time><div><a href="agent-workflows/2026-12-14-daily-trending-tools.html">쇼츠는 코드로 굽고 · 웹은 내 기계에서 찾고 · 모델은 내 하드웨어에 맞춰 고르는 세 가지 — claude-animated-shorts · wigolo · llmfit (2026-12-14)</a><p>2D 캐릭터를 3D 세계에 세워 55~70초 세로 애니 쇼츠를 three.js + Remotion으로 내 PC에서 굽는 무료 Claude 스킬 claude-animated-shorts(MIT, 스타 6,939·포크 1,364, 참조 20편에서 측정한 스타일 바이블·완성작 전체 소스 포함 — 다만 11-01 이후 커밋 없음), 검색·수집·크롤을 내 기기에서 돌려 MCP로 에이전트에 붙이는 wigolo(AGPL-3.0, 스타 5,618, 퍼블릭 베타 v0.3.6, 키 없이 9개 도구·디스크 1.5GB), 내 CPU·GPU·통합 메모리를 읽고 돌아갈 로컬 모델을 순위로 보여 주는 llmfit(MIT, 스타 4.0만·Rust 트렌딩 1위 +193·v1.1.24) — 2026-12-14 기준 저장소·라이선스·스타·릴리스·설치·주의점.</p></div></li>
<li><time>12.13</time><div><a href="agent-workflows/2026-12-13-daily-trending-tools.html">영상은 로컬에서 자르고 · 공격은 자동화되고 · 픽셀은 엔진이 칠하는 세 가지 — Concat · ARTEX · pixelcore (2026-12-13)</a><p>CapCut을 대체하는 오픈소스 편집기 Concat(AGPL-3.0, 스타 2.68만, Rust 트렌딩 6위 +267, 앱 안에 MCP 서버·JSON-RPC API 내장, 자막·목소리·배경 제거가 전부 로컬), LLM 에이전트가 실제 도구로 모의해킹을 수행하는 ARTEX(AGPL-3.0, 스타 3.91만, 오늘 전체 4위 +1,068 — FBI가 악용을 경고하고 원 개발자가 저장소를 내린 그 도구의 커뮤니티 계속판과 주의점), 픽셀아트 게임·루프·캐릭터를 WebGL2 엔진이 빛까지 계산해 그리는 에이전트 스킬 pixelcore(MIT, 스타 2,692, v0.2.0) — 2026-12-13 기준 저장소·라이선스·스타·릴리스·설치·주의점.</p></div></li>
<li><time>12.12</time><div><a href="agent-workflows/2026-12-12-pstack.html">AI가 코드를 너무 많이 쓴다면 — pstack: 증거를 먼저 세우는 에이전트 워크플로 (poteto-mode 22 플레이북 · 스킬 60개, 2026-12-12)</a><p>Cursor가 공개한 엔지니어링 스킬 팩 pstack(Lauren Tan, MIT, 원본 cursor/plugins/pstack ★23,359·저장소 전체)과 독립 미러 backnotprop/pstack(★6,900, `npx skills add backnotprop/pstack`)을 나눠 정리 — 스킬 60개(원칙 24 + 나머지 36), `/poteto-mode` 플레이북 22개, 서브에이전트 2종, 기본 모델 라우팅(Opus 5.5 xhigh·3모델 패널), `/setup-pstack` 추론 예산(large·medium·small), 단독 스킬(unslop 규칙 28개·tdd·typescript-best-practices·blast-radius·arena·swarm), 그리고 공식 문서가 인정한 토큰 비용과 제3자 비교 실험.</p></div></li>
<li><time>12.12</time><div><a href="agent-workflows/2026-12-12-daily-trending-tools.html">덜 쓰게 하고 · 의심하게 하고 · 진짜 파일로 넘기는 세 가지 — Ponytail · Cloudflare security-audit · GenOffice (2026-12-12)</a><p>에이전트가 쓸데없는 코드를 안 쓰게 만드는 스킬 Ponytail(MIT, 스타 20.9만·오늘 +645·v5.3.3), 코드베이스를 보안 감사하고 발견을 두 번째 에이전트가 검증하는 Cloudflare security-audit-skill(MIT, 스타 8.5만·오늘 +453·감사 1회 약 $19), Word·Excel·PowerPoint 실파일을 로컬에서 읽고 고치게 하는 GenOffice(Apache-2.0, 스타 1.45만·TS 트렌딩 4위·v0.14.625) — 2026-12-12 기준 저장소·라이선스·스타·설치·주의점.</p></div></li>
<li><time>12.11</time><div><a href="agent-workflows/2026-12-11-daily-trending-tools.html">동시성 버그를 심어 확인하고 · 저장소마다 기억을 붙이고 · 브라우저 게임을 10개 스킬로 짓는 세 가지 — tear · Hindsight · threejs-game-skills (2026-12-11)</a><p>OpenCode를 올려 둔 Anomaly 조직이 2026-12-10 공개한 결정론적 시뮬레이션·모델 기반 테스트 도구 tear(MIT, 스타 675·v0.3.1, 에이전트 스킬 내장), git 히스토리와 지난 세션에서 저장소별 기억을 만들어 코딩 에이전트에 주입하는 Hindsight(MIT, 스타 6.96만·오늘 +2,236), Three.js 게임을 10개 스킬로 나눠 만들고 검사하는 threejs-game-skills(MIT, 스타 3,633) — 2026-12-11 기준 저장소·라이선스·스타·설치·주의점.</p></div></li>
<li><time>12.10</time><div><a href="agent-workflows/2026-12-10-daily-trending-tools.html">도구 출력을 창 밖으로 빼고 · 브랜드 디자인을 파일 하나로 읽히고 · 영상 편집을 41개 도구로 넘기는 세 가지 — Context Mode · awesome-design-md · ffmpeg-skill (2026-12-10)</a><p>도구 출력을 로컬 SQLite에 쌓고 필요한 조각만 돌려주는 Context Mode 플러그인(ELv2, 11개 에이전트), 브랜드 134곳의 디자인 시스템을 DESIGN.md로 뽑아 둔 awesome-design-md(MIT), 로컬 FFmpeg 41개 도구로 컷·자막·9:16·라우드니스·플랫폼 내보내기까지 하는 ffmpeg-skill(MIT) — 2026-12-10 기준 저장소·라이선스·스타·설치·주의점.</p></div></li>
<li><time>12.09</time><div><a href="agent-workflows/2026-12-09-daily-trending-tools.html">여러 에이전트를 한 창에서 몰고 · 맥에서 모델을 직접 돌리고 · 커뮤니티 반응을 30일치로 훑는 세 가지 — Orca · oMLX · last30days (2026-12-09)</a><p>Claude Code·Codex를 worktree마다 병렬로 굴리고 폰에서 승인까지 하는 오픈소스 에이전트 IDE Orca(MIT), 애플 실리콘에서 continuous batching과 RAM+SSD 2단 KV 캐시로 로컬 모델을 메뉴 막대에서 굴리는 oMLX(Apache-2.0), Reddit·X·유튜브·틱톡 등 15개 이상 소스를 30일 창으로 모아 반응 순으로 정리하는 last30days 스킬(MIT) — 저장소·라이선스·스타·설치 명령·주의점.</p></div></li>
<li><time>12.08</time><div><a href="agent-workflows/2026-12-08-daily-trending-tools.html">잘라 만들고 · 진짜 브라우저로 확인하고 · 코드베이스를 그려 읽는 세 가지 — AutoClip · Chrome DevTools MCP · Archify (2026-12-08)</a><p>롱폼을 세로 클립으로 자동 컷하는 AutoClip(로컬 우선, MCP·스킬 내장), 에이전트가 실제 Chrome을 열어 콘솔·네트워크·성능을 보게 하는 공식 chrome-devtools-mcp, 코드베이스를 인터랙티브 다이어그램과 의존성 진단으로 바꾸는 Archify — 2026-12-08 기준 저장소·라이선스·스타·설치 명령·주의점.</p></div></li>
<li><time>12.08</time><div><a href="agent-workflows/2026-12-08-lydia-hallie-claude-code-workflow.html">클로드 코드 최신 운용법 — 리디아 할리(Anthropic)의 CLAUDE.md 다이어트·자동 모드·훅·프로젝트 (2026-12-08 검증)</a><p>앤트로픽 클로드 코드 팀 리디아 할리의 강연(AI Engineer CODE 2026)을 요약한 유튜브 영상을 원본 대본과 공식 문서로 교차 검증했다. CLAUDE.md 다이어트(/doctor prompt-audit), 자동 모드의 14% vs 89% 실험과 거부 규칙, 샌드박스·클라우드 세션, 훅 exit code 2 규칙, CI·새 세션 리뷰, 프로젝트 코디네이터-스레드 구조와 모델 분리까지 — 고정 댓글의 공개 노션 가이드에 있는 복붙용 JSON·프롬프트 전문과 자동 자막 오역 정정표를 함께 정리했다.</p></div></li>
<li><time>12.07</time><div><a href="agent-workflows/2026-12-07-agent-native-video-3d-ui-tools.html">영상·3D·UI를 에이전트 손에 쥐여주는 세 가지 — fframes · Forma · OpenUI (2026-12-07)</a><p>코드로 영상(fframes)·3D 모델(Forma)·UI(OpenUI)를 에이전트가 직접 만들고 스스로 검사하게 하는 2026-12-07 급상승 도구 3종 — 저장소·라이선스·설치 명령·주의점.</p></div></li>
<li><time>12.07</time><div><a href="agent-workflows/2026-12-07-ai-persistent-memory-worklog-agents-md.html">AI가 지난 대화를 전부 기억하게 만드는 법 — 업무일지 + AGENTS.md 로컬 세션 메모리</a><p>일반 채팅 메모리·대화 검색의 한계(요약 손실, 매 턴 컨텍스트 점유, 서버 API 조회 범위)를 정리하고, Claude Code·Codex·Antigravity가 대화를 로컬 파일로 쌓는 구조 위에 &#x27;날짜별 업무일지 → 원본 세션&#x27; 2단 색인과 AGENTS.md 시작 지침을 얹는 허드 AI의 방법을, 영상 고정 댓글의 세팅 프롬프트 원문과 다른 시청자의 RAG 파이프라인 댓글·답글까지 함께 정리했다.</p></div></li>
<li><time>12.07</time><div><a href="agent-workflows/2026-12-07-reverse-prompting-interview-me.html">리버스 프롬프팅 — 내가 설명하는 대신 AI가 먼저 묻게 만드는 법 (interview-me · grill-me · Spec Kit clarify, 2026-12-07)</a><p>AI가 결과물을 쓰기 전에 나를 인터뷰하게 만드는 &#x27;리버스 프롬프팅&#x27;의 정의·학계 근거·패턴 5가지와, Addy Osmani의 interview-me·Matt Pocock의 grill-me·Sorbh의 interview-me·GitHub Spec Kit clarify의 실제 설치 명령·동작 방식·정지 규칙·주의점.</p></div></li>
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
<section id="devops-infra"><h2>DevOps · CI/CD · 서버 <small>23편</small></h2><p>GitHub Actions, CI/CD 파이프라인, 원격 서버·SSH·보안 운영.</p><ul>
<li><time>12.06</time><div><a href="devops-infra/2026-12-06-auto-airbyte.html">Airbyte — 업무 시스템 데이터를 웨어하우스로 복제하기</a><p>데이터베이스와 SaaS에서 웨어하우스로 데이터를 복제한다. 원천별 커넥터와 동기화 주기를 관리해 수집 배치를 각각 유지하는 부담을 줄인다.</p></div></li>
<li><time>12.06</time><div><a href="devops-infra/2026-12-06-auto-apache-airflow.html">Apache Airflow — 의존성이 있는 데이터 배치 예약하기</a><p>예약 배치의 의존 관계를 DAG로 정의한다. 데이터 적재 뒤 품질 검사와 집계를 차례로 실행하고 실패한 구간을 다시 돌릴 수 있다.</p></div></li>
<li><time>12.06</time><div><a href="devops-infra/2026-12-06-auto-argo-cd.html">Argo CD — Git 변경을 클러스터 배포로 연결하기</a><p>Git에 승인된 Kubernetes 매니페스트와 클러스터를 비교하고 배포 상태를 자동 동기화한다. 환경별 설정을 Git에서 검토하는 배포팀에 맞는다.</p></div></li>
<li><time>12.06</time><div><a href="devops-infra/2026-12-06-auto-backstage-software-templates.html">Backstage Software Templates — 포털에서 새 서비스 저장소 만들기</a><p>개발자가 포털에서 양식을 채우면 저장소 생성·프로젝트 초기화·카탈로그 등록을 한 흐름으로 실행한다. 플랫폼팀은 팀별 서비스 생성 절차를 템플릿으로 배포한다.</p></div></li>
<li><time>12.06</time><div><a href="devops-infra/2026-12-06-auto-crossplane.html">Crossplane — 개발팀에 셀프서비스 자원 제공하기</a><p>데이터베이스·네트워크 등 여러 자원을 팀에서 정한 API 하나로 묶는다. 개발자가 자원을 요청하면 컨트롤러가 생성하고 선언한 상태를 유지한다.</p></div></li>
<li><time>12.06</time><div><a href="devops-infra/2026-12-06-auto-dagger.html">Dagger — 로컬과 CI에서 같은 빌드 실행하기</a><p>빌드·테스트 단계를 코드로 작성해 컨테이너에서 실행한다. 개발자가 노트북에서 CI와 같은 작업을 재현하고 공통 단계를 모듈로 공유할 수 있다.</p></div></li>
<li><time>12.06</time><div><a href="devops-infra/2026-12-06-auto-dagster.html">Dagster — 데이터 자산 간 의존 관계와 갱신 추적</a><p>데이터셋을 자산으로 정의하고 선후 관계, 갱신 주기, 실행 이력을 함께 관리한다. 원천 테이블 변경이 어느 지표에 영향을 주는지 추적할 수 있다.</p></div></li>
<li><time>12.06</time><div><a href="devops-infra/2026-12-06-auto-flux.html">Flux — 여러 클러스터의 Helm 설정 동기화</a><p>Git·OCI 저장소에서 선언한 구성을 읽어 Kubernetes에 반영한다. 여러 클러스터의 Helm 릴리스와 설정을 팀별로 관리할 수 있다.</p></div></li>
<li><time>12.06</time><div><a href="devops-infra/2026-12-06-auto-inngest.html">Inngest — 제품 이벤트에서 백그라운드 작업 시작하기</a><p>제품 이벤트를 받아 비동기 함수를 실행한다. 긴 작업을 재시도 가능한 단계로 나누고, 실패한 실행의 기록을 따라갈 수 있다.</p></div></li>
<li><time>12.06</time><div><a href="devops-infra/2026-12-06-auto-kargo.html">Kargo — 검증을 마친 빌드를 다음 환경으로 승격하기</a><p>검증을 통과한 이미지와 설정을 개발·스테이징·운영 환경으로 차례로 승격한다. 서비스별 승인 시점과 승격 이력을 기록한다.</p></div></li>
<li><time>12.06</time><div><a href="devops-infra/2026-12-06-auto-keda.html">KEDA — 메시지 대기열에 맞춰 워커 수 조절하기</a><p>큐에 쌓인 메시지나 이벤트의 양에 맞춰 Kubernetes 워커 수를 조절한다. 간헐적으로 몰리는 비동기 작업에 맞춰 유휴 복제본을 줄일 수 있다.</p></div></li>
<li><time>12.06</time><div><a href="devops-infra/2026-12-06-auto-kestra.html">Kestra — 파일 도착부터 적재 알림까지 연결하기</a><p>YAML로 일정, 이벤트 트리거, 플러그인 작업을 조합한다. 파일 도착을 감지해 적재·변환·알림까지 이어지는 흐름을 관리할 수 있다.</p></div></li>
<li><time>12.06</time><div><a href="devops-infra/2026-12-06-auto-kyverno.html">Kyverno — Kubernetes 배포 정책 자동 점검</a><p>Kubernetes 자원에 적용할 정책을 코드로 관리한다. 예를 들어 필수 라벨을 검증하거나 컨테이너 이미지 서명 정책을 여러 팀에 공통 적용한다.</p></div></li>
<li><time>12.06</time><div><a href="devops-infra/2026-12-06-auto-n8n.html">n8n — 여러 SaaS를 거치는 승인 업무 연결하기</a><p>웹훅, 외부 서비스 API, 승인 단계를 시각적으로 연결한다. 계정 복구처럼 사람의 확인이 필요하고 여러 SaaS에 변경을 반영해야 하는 업무에 쓸 수 있다.</p></div></li>
<li><time>12.06</time><div><a href="devops-infra/2026-12-06-auto-opentofu.html">OpenTofu — 클라우드 자원 변경을 적용 전에 검토하기</a><p>클라우드 자원을 코드로 정의하고 계획 단계에서 변경 내역을 검토한 뒤 적용한다. 여러 환경을 관리하는 인프라팀이 동일한 검토 절차를 반복할 수 있다.</p></div></li>
<li><time>12.06</time><div><a href="devops-infra/2026-12-06-auto-prefect.html">Prefect — Python 배치의 예약 실행과 재시도</a><p>기존 Python 함수를 예약·재시도 가능한 작업으로 등록한다. 매일 돌아가는 수집기나 모델 추론 배치의 실행 상태를 한곳에서 확인할 수 있다.</p></div></li>
<li><time>12.06</time><div><a href="devops-infra/2026-12-06-auto-renovate.html">Renovate — 의존성 업데이트 PR을 팀 일정에 맞춰 열기</a><p>여러 저장소에서 패키지·컨테이너 이미지 버전을 찾아 업데이트 PR을 연다. 팀이 정한 일정과 그룹 규칙으로 검토량을 조절한다.</p></div></li>
<li><time>12.06</time><div><a href="devops-infra/2026-12-06-auto-temporal.html">Temporal — 중단된 서비스 간 작업 이어가기</a><p>여러 서비스에 걸친 주문·정산·AI 작업의 실행 이력을 보관한다. 워커가 중단되어도 완료된 단계부터 작업을 이어갈 수 있다.</p></div></li>
<li><time>12.06</time><div><a href="devops-infra/2026-12-06-auto-trigger-dev.html">Trigger.dev — TypeScript 장시간 작업을 웹 요청에서 분리하기</a><p>TypeScript로 장시간 작업을 정의하고 웹 요청 수명과 분리해 실행한다. 대용량 파일 처리나 AI 추론처럼 오래 걸리는 작업의 큐와 재시도를 관리할 수 있다.</p></div></li>
<li><time>12.06</time><div><a href="devops-infra/2026-12-06-auto-windmill.html">Windmill — 팀 스크립트를 예약 작업과 내부 도구로 공유하기</a><p>Python·TypeScript·SQL 스크립트를 예약 작업, API, 내부용 화면으로 공유한다. 운영팀이 반복 실행하는 데이터 조회나 보고서 생성에 적용할 수 있다.</p></div></li>
<li><time>12.06</time><div><a href="devops-infra/2026-12-06-github-actions-hardening-zizmor-pinact-oidc.html">GitHub Actions를 공격면에서 운영 도구로 — zizmor·pinact·harden-runner·actionlint·act, 그리고 OIDC 무키 배포까지</a><p>워크플로 정적 분석(zizmor)·버전 고정(pinact·lockfile)·러너 EDR(harden-runner)·문법 검사(actionlint)·로컬 실행(act)·OIDC 무키 배포를 2026-12 기준 설정과 함께 정리.</p></div></li>
<li><time>12.06</time><div><a href="devops-infra/2026-12-06-remote-server-ssh-hardening-and-monitoring.html">원격 서버 한 대를 안전하게 굴리기 — Tailscale SSH·Cloudflare Tunnel·ufw·fail2ban·Caddy, 그리고 Beszel·Dozzle·Uptime Kuma·Lazydocker</a><p>공인 IP에 22번을 열지 않고 서버에 들어가는 법(Tailscale SSH·Cloudflare Tunnel), 최소 방화벽·자동 차단·SSH 감사, Caddy HTTPS, 가벼운 모니터링 4종의 2026-12 기준 설치와 설정.</p></div></li>
<li><time>12.06</time><div><a href="devops-infra/2026-12-06-zero-downtime-deploy-kamal-coolify-dokploy.html">혼자서 무중단 배포까지 — Kamal 2·Coolify·Dokploy로 서버 한 대에 올리고, buildx 캐시로 빌드를 줄이는 실전 구성</a><p>Kamal 2의 kamal-proxy 무중단 교체, Coolify·Dokploy의 셀프호스팅 PaaS, Docker 멀티스테이지와 GitHub Actions 캐시, 환경 보호 규칙·롤백까지 2026-12 기준 실제 명령과 설정.</p></div></li>
</ul>
<a href="devops-infra/">DevOps · 서버 폴더 열기 →</a>
</section>
<aside>예전 주소로 들어와도 새 주소로 자동 이동합니다.</aside>
</main></body></html>
{:/nomarkdown}
