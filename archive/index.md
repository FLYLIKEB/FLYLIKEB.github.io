---
title: "아카이브 — 선립"
---

# 아카이브

공유받은 링크와 자료를 주제별로 정리해 둔 곳입니다. 5개 폴더, 21편.

- 🧭 [에이전트 워크플로 · 터미널 · 메모리](#agent-workflows)
- 🛡️ [코드 리뷰 · 보안 · 가드레일](#review-security)
- 🚦 [QA · 테스트 · 앱 출시](#qa-release)
- 🎨 [프론트 · 디자인](#frontend-design)
- 🎮 [3D · 게임](#3d-game)

> 예전 주소(`/archive/<파일>.html`, `/archive/skills-plugins/<파일>.html`)로 들어와도 새 주소로 자동 이동합니다.


<a id="agent-workflows"></a>

## 🧭 에이전트 워크플로 · 터미널 · 메모리 · 4편

AI 에이전트를 실제로 굴리는 법 — 스킬·플러그인 생태계, 터미널·병렬 실행 세팅, 사내 코드·메신저 온보딩, 장기 기억 설계.

| 날짜 | 글 | 기능 |
|---|---|---|
| 12.06 | [Claude Code·Codex 인기 스킬·플러그인과 OMC 여론 — 2026년 12월 정리](agent-workflows/2026-12-06-claude-codex-skills-and-omc-review.html) | 2026년 12월 기준 Claude Code·Codex 인기 스킬·플러그인과 OMC·OMX 여론 정리. |
| 12.06 | [맥에서 Claude Code·Codex 돌릴 때 터미널 세팅 — 2026년 12월 정리](agent-workflows/2026-12-06-mac-claude-codex-terminal-setup.html) | 맥에서 Claude Code·Codex를 돌릴 때 터미널·병렬 실행·알림·한글 입력 세팅. |
| 12.05 | [새 회사 첫 주에 사내 코드·메신저를 한 번에 파악하는 도구 29선 — Git 아키텍처 맵부터 Slack·ClickUp 히스토리, 사내 지식 통합까지 (실무 위험 표시)](agent-workflows/2026-12-05-company-code-messenger-onboarding-tools.html) | 새 회사 첫 주에 사내 코드·메신저·지식을 한 번에 훑는 도구 29선, 실무 위험 표시 포함. |
| 11.29 | [에이전트 장기 기억 시스템(Memory Subsystem) 9단계 설계 — Codex·Claude Code·OpenClaw·Hermes를 훑고 다시 짠 구조](agent-workflows/2026-11-29-meow2149-agent-memory-subsystem-design.html) | Codex·Claude Code·OpenClaw·Hermes의 기억 구조를 훑고 다시 짠 에이전트 장기 기억 9단계 설계. |


<a id="review-security"></a>

## 🛡️ 코드 리뷰 · 보안 · 가드레일 · 4편

리뷰를 어떻게 설계할지, AI 코딩을 어디서 멈추게 할지 — Claude Code 리뷰 팀, Cursor 가드레일, 보안 플러그인·버그헌터.

| 날짜 | 글 | 기능 |
|---|---|---|
| 12.02 | [「보안 점검해줘」가 원론만 늘어놓는 이유 — 공개 버그바운티 리포트 681건을 스킬로 박은 Claude-BugHunter](review-security/2026-12-02-s21walker-claude-bughunter-681-reports.html) | 공개 버그바운티 리포트 681건을 스킬로 박아 넣은 Claude-BugHunter(스킬 85·커맨드 16). |
| 12.01 | [PR마다 취약점을 찾아 검증하고, 위험하면 머지를 멈춘다 — Claude Security 플러그인의 GitHub Actions 지원](review-security/2026-12-01-ClaudeCode_love-claude-security-plugin-github-actions.html) | PR마다 취약점을 찾아 검증하고 위험하면 머지를 멈추는 Claude Security 플러그인의 GitHub Actions 지원 분석. |
| 11.25 | [Cursor 엔지니어 Lauren의 AI 코딩 가드레일 실전 회고](review-security/2026-11-25-tyay2015-cursor-lauren-ai-coding-guardrails.html) | Cursor 엔지니어 Lauren이 하루 수백 개 PR을 합치는 AI 코딩 가드레일 실전 회고. |
| 10.26 | [Claude Code 팀의 코드 리뷰 — 6개 층의 검증, 그리고 '읽었는가' 대신 '무엇이 잘못될 수 있는가'](review-security/2026-10-26-addyosmani-claude-code-code-review.html) | Claude Code 팀이 코드 리뷰를 6개 층으로 검증하는 방식 — '읽었는가' 대신 '무엇이 잘못될 수 있는가'를 묻는 리뷰 설계. |


<a id="qa-release"></a>

## 🚦 QA · 테스트 · 앱 출시 · 3편

출시 전에 걸러내는 쪽 — 앱스토어 심사 거절 패턴, 페이지 소스 점검, 모바일 에이전트 테스터.

| 날짜 | 글 | 기능 |
|---|---|---|
| 12.03 | [「앱 출시 전 AI 20명이 폰 20대로 테스트」 — 무료 오픈소스 mobile-agent-testers (Claude Code 에이전트 · MIT)](qa-release/2026-12-03-aibrary_ai-mobile-agent-testers.html) | 앱 출시 전 AI 페르소나 20명이 폰 20대로 테스트하는 무료 오픈소스 mobile-agent-testers. |
| 11.29 | ['page-source-check' 스킬 — AI로 만든 홈페이지 페이지 소스에 남은 개인정보·비밀키 점검](qa-release/2026-11-29-leehyoyoul-page-source-check-skill.html) | AI로 만든 홈페이지 소스에 남은 개인정보·비밀키를 훑어주는 page-source-check 스킬. |
| 11.26 | ['app-store-compliance' 스킬 — 앱스토어 심사 거절 패턴 124개 사전 점검](qa-release/2026-11-26-lucian__03-app-store-compliance-skill.html) | 앱스토어 심사 거절 패턴 124개로 출시 전에 미리 점검하는 app-store-compliance 스킬. |


<a id="frontend-design"></a>

## 🎨 프론트 · 디자인 · 6편

UI/UX, 디자인 시스템, 레퍼런스 사이트와 디자인 결과물을 뽑아내는 스킬.

| 날짜 | 글 | 기능 |
|---|---|---|
| 12.04 | [AI 디자인 도구 5종 설치 가이드 — Astryx·Hallmark·21st MCP·Hairline·Unslop](frontend-design/2026-12-04-moodmode-ai-design-tools-5-setup.html) | 무드모드가 정리한 'AI에게 설치를 맡기는' 디자인 도구 5종 — 공식 저장소·실제 설치 명령·프롬프트·21st MCP 무료 한도와 API 키 주의까지. |
| 12.01 | [AI 티 빼고 디자이너 수준 UI — 무료 오픈소스 Skill 5선](frontend-design/2026-12-01-double_burger_2-ai-ui-design-skills-5.html) | AI 티 빼고 디자이너 수준 UI를 뽑는 무료 오픈소스 디자인 스킬 5선. |
| 12.01 | [What the Frontend? — 웹사이트를 효과·기술·라이브러리로 뜯어 놓은 갤러리](frontend-design/2026-12-01-teamdig-official-what-the-frontend.html) | 웹사이트를 효과·기술·라이브러리로 뜯어 보여주는 갤러리 What the Frontend?. |
| 11.30 | [무료 웹·모바일 UI 디자인 & 애니메이션 리소스 7선](frontend-design/2026-11-30-lucass0x-design-resources-7.html) | 무료 웹·모바일 UI 디자인과 애니메이션 레퍼런스 사이트 7선. |
| 11.30 | [다이어그램 52종을 브랜드 톤으로 뽑아주는 'diagram-design' 스킬](frontend-design/2026-11-30-unjeon_auto-diagram-design-skill.html) | 다이어그램 52종을 브랜드 톤으로 뽑아주는 diagram-design 스킬(깃허브 스타 7.5만). |
| 11.28 | [디자인 시스템에 맞춰 아이콘 세트를 새로 그려주는 'generate-icons' 스킬](frontend-design/2026-11-28-aeng_kkang-generate-icons-skill.html) | 디자인 시스템 톤에 맞춰 아이콘 세트를 새로 그려주는 generate-icons 스킬. |


<a id="3d-game"></a>

## 🎮 3D · 게임 · 4편

Three.js·셰이더, 로우폴리 제작 과정, 1인 게임용 에셋 생성 도구.

| 날짜 | 글 | 기능 |
|---|---|---|
| 12.01 | [복잡한 소품은 사진을 뷰포트에 깔고 그 위에 로우폴리를 얹는다 — 化け猫零々의 로우폴리 제작 과정](3d-game/2026-12-01-nemuina__zzZ-lowpoly-production-process.html) | 사진을 뷰포트에 깔고 그 위에 로우폴리를 얹는 化け猫零々의 제작 과정. |
| 11.30 | [1인 게임 개발용 로컬 AI 게임 소재 생성 툴 6선 — 캐릭터 4·8방향 애니메이션부터 타일·이펙트까지](3d-game/2026-11-30-mapte_fireball-local-ai-game-asset-tools.html) | 1인 게임 개발용 로컬 AI 소재 생성 툴 6선 — 캐릭터 8방향 애니메이션·타일·이펙트. |
| 11.25 | [「3D를 도트처럼 보이게 만드는 법」 — Three.js 4단계 (@vibecoder_han)](3d-game/2026-11-25-vibecoder_han-three-js-dot-3d-4steps.html) | 3D를 도트처럼 보이게 만드는 Three.js 4단계 — 영상을 실제 API로 대응시킨 해석 포함. |
| 07.17 | [미꼬모의 저화질 로우폴리 텍스처 실험](3d-game/2026-07-17-miikkomo-lowpoly-textures.html) | 일부러 완성도를 낮춘 로우폴리 텍스처 실험 11장과 표면 관찰. |

