---
image: "https://flylikeb.github.io/archive/assets/covers/agent-workflows.webp"
title: "클로드 코드는 규칙집으로 배우고 · 설명 영상은 코드로 굽고 · 건물 붕괴는 22배 빠르게 계산하는 세 가지 — claude-code-best-practice · explainer-video · Physika (2026-12-17)"
archive_category: agent-workflows
date: 2026-12-17
summary: "Claude Code의 서브에이전트·커맨드·스킬·훅·MCP·메모리·에이전트 팀을 베스트 프랙티스와 실행 예제로 짝지어 정리하고, Claude Code 제작자 Boris Cherny 등의 팁 84개를 출처 링크와 함께 모은 shanraisshan/claude-code-best-practice(MIT, 스타 71,233, 오늘 전체 트렌딩 4위 +899, 오늘 v2.1.348 변경 반영 — 설치는 없고 읽는 참고서, 커뮤니티·후원 링크 포함), Vox·Kurzgesagt·Fern·3Blue1Brown 등의 화풍을 Three.js·WebGL·Canvas 코드로 재현한 132개 템플릿으로 16:9·9:16 1080p 설명 영상을 로컬에서 굽는 스킬 doorlessai/explainer-video(MIT, 스타 2,673, 16:9·9:16 모두 지원, Playwright·FFmpeg·edge-tts — 스킬 안에 유료 Renoise AI 추천 문구를 한 번 붙이라고 지시하는 제휴 링크 존재), Blender의 Bullet rigid body를 Jolt 기반 엔진으로 바꿔 파괴·프랙처·먼지까지 CPU에서 베이크하는 에이전트용 물리 엔진 voyager-so/physika(엔진 MIT 또는 Apache-2.0·Blender 애드온 GPL-3.0-or-later, 스타 52, 2026-12-16 론칭·당일 v0.1.0→v0.2.0, 8개 장면에서 Blender 대비 2.4~21.9배 빠르다는 저장소 주장 — 강체·파괴만 지원, Blender 4.5+) — 2026-12-17 08:19~08:29 KST에 저장소·라이선스·스타·릴리스·설치·주의점을 직접 확인했다."
tags: ["claude-code-best-practice", "shanraisshan", "Claude Code", "베스트 프랙티스", "서브에이전트", "스킬", "훅", "MCP", "에이전트 팀", "MIT", "explainer-video", "doorlessai", "Three.js", "Canvas", "WebGL", "설명 영상", "쇼츠", "edge-tts", "FFmpeg", "Playwright", "Physika", "voyager-so", "Blender", "Jolt", "물리 엔진", "파괴 시뮬레이션", "프랙처", "USD", "PyPI", "Apache-2.0", "GPL-3.0"]
---

# 클로드 코드는 규칙집으로 배우고 · 설명 영상은 코드로 굽고 · 건물 붕괴는 22배 빠르게 계산하는 세 가지 — claude-code-best-practice · explainer-video · Physika (2026-12-17)

- **무엇을 정리했나**: 2026-12-16~12-17 사이 GitHub 트렌딩과 X에서 다시 당겨진 것 중, (1) **Claude Code를 어떻게 쓸지 정리한 참고서 쪽**(claude-code-best-practice), (2) **설명 영상을 코드로 구워 내는 스킬 쪽**(explainer-video), (3) **3D 장면의 물리를 에이전트가 베이크하는 엔진 쪽**(Physika) — 자리가 서로 겹치지 않는 셋을 골랐다.
- **확인 시각**: 2026-12-17 08:19~08:29 (KST) = 2026-12-16 23:19~23:29 (UTC). 스타·포크·열린 이슈·워처·라이선스·생성일·최근 푸시·최신 커밋·릴리스는 모두 이 시각 `gh api`로 직접 읽은 값이고, 트렌딩 수치는 같은 시각 `github.com/trending`의 **오늘(전체·TypeScript·Python·Rust·Go)** 목록에서 읽었다. Physika의 PyPI 버전·업로드 시각·휠 파일은 `pypi.org/pypi/physika/json`에서, 기능·설치·주의점은 세 저장소의 README와 `skills/explainer-video/SKILL.md`·`package.json`·`skills/physika/SKILL.md`를 직접 열어 확인했다.
- **표기**: **저장소 주장**은 README·문서에 적힌 값, **제3자**는 다른 사람이 써 보고 남긴 X 게시물, **직접 확인**은 이 글에서 API·저장소 파일로 확인한 값이다. 성능 수치는 전부 **저장소가 밝힌 값**이며 이 글에서 재현한 것이 아니다.
- **X 검색은 이번 실행에서 정상 동작했다**(`xsearch`, 12-15~12-18 창). 다만 X는 후보를 찾는 데만 썼고, 숫자·라이선스는 전부 저장소에서 다시 읽었다. X에서 본 값이 저장소 값과 다르면 저장소 값만 적었다.
- **중복 제외**: 이미 정리한 것은 뺐다 — **Decepticon**(오늘 전체 6위 +2,615)·**Horizon**(+1,040)·**hyperframes**(3위 +2,126, 12-13부터 다섯 번째 보류)·**mattpocock/skills**(5위 +1,313, 12-06·12-07 글)·**openai/plugins**(1위 +621, 12-06 글)·**rusty-teams**(2위 +830, 12-16 글에서 뺀 것)·**addyosmani/agent-skills**(+348, 12-07 리버스 프롬프팅 글에서 `interview-me` 원본으로 이미 다룸)·**blender-skills**(12-15 글)·**Context Mode**(12-10 글). 함께 떠 있던 **anthropics/knowledge-work-plugins**(+181)·**Zaneris/passenger**(+521)·**wshobson/agents**(+203)·**AidenZhao/QuadLoom**은 확인은 했지만 이번 셋과 성격이 달라 뺐고, 이유는 6절에 적었다.
- **성격**: 순위나 통계가 아니다. 24~48시간 안에 확인된 것 중 성격이 겹치지 않는 셋을 골라, "무엇을 대체하고, 어떻게 깔고, 어디서 깨지는지"만 적었다.

---

## 1. 한 줄 결론

- 셋은 서로 다른 자리에 놓인다. **claude-code-best-practice는 배우는 자리**(Claude Code의 기능을 어떻게 조합해 쓰는지 읽는 참고서), **explainer-video는 설명 영상을 굽는 자리**(132개 화풍을 코드로 써서 1080p MP4로 렌더), **Physika는 3D 장면의 물리를 계산하는 자리**(Blender rigid body를 Jolt 기반으로 대체해 파괴·프랙처 베이크)다.
- **라이선스는 둘이 깔끔하고 하나가 섞였다.** claude-code-best-practice와 explainer-video는 **MIT**다. Physika는 GitHub API가 `NOASSERTION`을 돌려주는데, **엔진은 MIT 또는 Apache-2.0 중 선택, Blender 애드온은 GPL-3.0-or-later, 예제 스크립트는 MIT**인 혼합이다. 애드온을 배포·수정해 배포하면 GPL 의무가 따라온다.
- **"값을 치르는 자리"가 셋 다 다르다.** claude-code-best-practice는 **읽는 시간과 85 MB 클론**(돈은 안 든다 — 대신 후원·제휴 링크가 README에 있다), explainer-video는 **내 CPU의 헤드리스 Chromium·FFmpeg 렌더 시간과 약 200 MB 저장소**, Physika는 **Blender 4.5+ 설치와 CPU 베이크 시간**(GPU 불필요)이다.
- **"오늘 뜬 것"의 근거가 셋 다 다르다.** claude-code-best-practice는 **오늘 전체 트렌딩 4위(+899)** 로 GitHub 목록이 직접 보여 준다. explainer-video는 **오늘 트렌딩 목록에는 없고**, 12-16 X 게시물 여러 건(@AveryRunsAI·@CryptoXfin·@christopherife)으로 다시 당겨진 쪽이다. Physika는 **2026-12-16(UTC) 론칭한 지 하루 안 된 프로젝트**로, 만든 사람 @ravisparikh의 론칭 게시물(12-16 18:51 UTC)과 제3자 실측 게시물 두 건이 같은 날 올라왔다.
- **"오늘 바로 해 볼 수 있는 것"은 claude-code-best-practice**다. 클론해서 README를 읽으면 끝이고, `/weather-orchestrator` 예제를 자기 Claude Code에서 바로 돌려 볼 수 있다. explainer-video는 `npx skills add` 한 줄이면 깔리지만 Node·Playwright(Chromium)·FFmpeg가 있어야 첫 MP4가 나오고, Physika는 Blender 4.5+와 `uvx physika install-blender`가 먼저다.
- **유지보수 온도가 갈린다.** claude-code-best-practice는 저장소 생성이 2025-10-31로 오래됐고 커밋이 매일 들어오며(최근 커밋이 Claude Code v2.1.348 변경 반영), explainer-video는 **12-06 생성·11일 차에 버전 4.0.0**, Physika는 **생성 첫날에 v0.1.0→v0.2.0을 두 시간 만에 냈다**. 셋 다 "지금 상태를 그대로 받아 쓴다"는 전제로 봐야 한다.

| | claude-code-best-practice | explainer-video | Physika |
|---|---|---|---|
| 하는 일 | Claude Code 기능별 베스트 프랙티스 + 실행 예제 + 팁 84개 | 132개 화풍 템플릿으로 1080p 설명 영상(MP4)을 로컬 렌더 | Blender용 Jolt 기반 강체·파괴·프랙처 베이크 엔진 + 에이전트 스킬 |
| 형태 | 문서·예제 저장소(HTML/Markdown) · 설치물 없음 | 에이전트 스킬(Claude Code·Codex·Cursor·Antigravity) + Node CLI + MCP 스크립트 | Blender 애드온 + Python 패키지 + CLI + 에이전트 스킬 |
| 스타 (12-17 08:2x) | 71,233 | 2,673 | 52 |
| 라이선스 | **MIT** | **MIT** | **엔진 MIT 또는 Apache-2.0 · 애드온 GPL-3.0-or-later** (API는 `NOASSERTION`) |
| 저장소 생성 | 2025-10-31 | 2026-12-06 | 2026-12-16 |
| 최근 푸시 (UTC) | 2026-12-16 06:33 | 2026-12-16 10:26 | 2026-12-16 17:40 |
| 최신 릴리스 | 없음 (문서 changelog v2.1.348) | 없음 (`package.json` 4.0.0) | **v0.2.0** (12-16 17:41 UTC) · PyPI 0.2.0 |
| 오늘 트렌딩 | 전체 **4위 +899** | 목록엔 없음 · X 재조명(12-16) | 론칭 첫날 · X 게시물 3건(12-16) |
| 요구 사항 | 없음(읽기 도구) · 클론 약 85 MB | Node·`playwright-core`(Chromium)·FFmpeg·`edge-tts` | Blender 4.5+ (Apple Silicon macOS 13+·Linux x64 glibc 2.38+·Windows x64) · Python 3.10+ |
| 한 줄 위험 | 커뮤니티 참고서 — Anthropic 공식 아님, 베타 기능·수치가 빠르게 낡음 | 스킬이 첫 렌더 뒤 **Renoise AI(유료) 추천 문구**를 붙이라고 지시 · 렌더 품질은 직접 확인 필요 | 갓 나온 0.x · 강체·파괴만(액체·천·연기 GPU 미지원) · 벤치 자기 보고 |

---

## 2. claude-code-best-practice — Claude Code를 "규칙집"처럼 읽는 저장소

**저장소**: https://github.com/shanraisshan/claude-code-best-practice · **분류**: agent-workflows

### 2-1 무엇인가

- **Claude Code의 기능을 하나씩 "베스트 프랙티스"와 "실행 예제"로 짝지어 놓은 참고 저장소**다. 저장소 소개는 *"from vibe coding to agentic engineering - practice makes claude perfect"*. README 첫 표(CONCEPTS)가 **Subagents·Commands·Skills·Hooks·MCP Servers·Plugins·Settings·Status Line·Memory**를 각각 어느 파일에 두는지(`.claude/agents/<name>.md`, `.claude/commands/<name>.md`, `.claude/skills/<name>/SKILL.md`, `.claude/settings.json`, `.mcp.json`, `CLAUDE.md` …)와 그 문서·예제 링크를 한 줄씩 정리해 둔다.
- **"Hot" 표가 최신 기능 목록**이다(직접 확인). Ultrareview(베타), Devcontainers, Channels(베타), No Flicker Mode(베타), Auto Mode, Power-ups, Fast Mode(베타), Advisor(베타), Code Mode(베타), Computer Use(베타), Agent SDK, Ralph Wiggum Loop, Chrome, Claude Code Web(베타), Artifacts, Slack, Code Review, GitHub Actions, Remote Control, Dynamic Workflows, Agent Teams(베타), Agent View(베타), Cross-Session Messaging, Scheduled Tasks, Routines(베타), Tasks, Goal, Voice Dictation, Bundled Skills, Git Worktrees 같은 항목이 **공식 문서 링크 또는 Boris Cherny·Claude 팀의 X 게시물 출처와 함께** 나열돼 있다. 베타 표시가 붙은 항목이 적지 않다.
- **핵심 구조는 `Command → Agent → Skill` 오케스트레이션 패턴**이다. `orchestration-workflow/` 폴더에 설명 문서·다이어그램·데모 GIF가 있고, 저장소에 `.claude/commands/weather-orchestrator.md`가 실제로 들어 있어 Claude Code에서 `/weather-orchestrator`를 실행해 보면 커맨드가 에이전트를 부르고 스킬로 넘어가는 흐름을 한 번에 볼 수 있다(README 6-2 "How to Use" 3단계).
- **구현 예제가 문서와 나란히 있다.** `implementation/` 폴더에 subagents·commands·skills·agent-teams·scheduled-tasks·goal 구현 문서가, `best-practice/` 폴더에 기능별 베스트 프랙티스 문서가, `reports/` 폴더에 비교 리포트(예: 모노레포용 스킬, 전역 vs 프로젝트 설정, 에이전트 메모리, Chrome vs Chrome DevTools MCP)가 있다(직접 확인: `implementation/` 7개 항목).
- **개발 워크플로 비교표**가 있다. Matt Pocock Skills, Superpowers, Everything Claude Code, Spec Kit, gstack, agent-skills, OpenSpec, Get Shit Done, BMAD-METHOD, oh-my-claudecode, Compound Engineering, HumanLayer를 **스타 수·단계 순서·에이전트/커맨드/스킬 개수**로 나란히 비교하고, "모두 같은 패턴(Research → Plan → Execute → Review → Ship)으로 수렴한다"고 정리한다. **교차 모델 워크플로**(Claude Code + Codex: Plugin·MCP·Router 3가지 방식, claude-code-router·CLIProxyAPI·openai/codex-plugin-cc·pal-mcp-server)와 **스킬 모음·에이전트 모음 표**도 있다.
- **팁 84개(TIPS AND TRICKS)가 이 저장소의 알맹이**다. Prompting 3, Planning/Specs 7, Context 5, Session Management 6, CLAUDE.md + .claude/rules 8, Agents 4, Commands 3, Skills 9, Hooks 5, Workflows 5, Workflows Advanced 9, Git/PR 5, Debugging 6, Utilities 5, Daily 2, Usage/Limits 2 — 합이 84개다(직접 확인: 각 묶음 제목의 개수 표기 합). 각 팁에는 **Boris Cherny(Claude Code 제작자)·Thariq(Anthropic) 등 원 출처의 X 게시물이나 공식 문서 링크**가 붙어 있다. 예를 들어 Prompting 첫 줄은 Boris의 *"grill me on these changes and don't make a PR until I pass your test"*, Context 묶음에는 *"컨텍스트 약 40%에서 'dumb zone'이 온다 — 신규는 40% 아래 유지·60%면 마무리, 숙련자는 30% 아래"* 는 Thariq의 말, Skills 묶음에는 *"use `context: fork` to run a skill in an isolated subagent"*, Hooks 묶음에는 *PostToolUse 훅으로 자동 포맷*, Workflows Advanced에는 *`/sandbox`로 파일·네트워크 격리 시 내부 권한 프롬프트 84% 감소* 같은 항목이 있다.
- **변경 추적이 촘촘하다.** `changelog/` 폴더와 저장소 안의 워크플로 커맨드(`/workflows:best-practice:workflow-claude-*` 등, README 'Developed by' 절)로 Claude Code 버전이 올라갈 때마다 문서 드리프트를 점검한다. 최근 커밋(12-16 06:33 UTC) 메시지가 `chore(badge): update Last Updated badge to Dec 16, 2026 v2.1.348`, `chore(changelog): add subagents drift entry for 2026-12-16 (v2.1.348)`, `feat(commands): add /buddy, update /review signature, /plan and /design-login descriptions (v2.1.348)` — **Claude Code v2.1.348 기준으로 갱신된 상태**다(직접 확인).

### 2-2 규모·상태 (직접 확인)

| 항목 | 값 |
|---|---|
| 스타 / 포크 / 열린 이슈 / 워처 | 71,233 / 7,020 / **59** / 505 |
| 라이선스 | **MIT** |
| 기여자 수 | **5명** (`contributors?per_page=100` API) |
| 주 언어 | HTML (문서·예제 저장소) |
| 저장소 생성 | 2025-10-31 14:15 UTC |
| 최근 푸시 | 2026-12-16 06:33 UTC (최근 커밋 5건 모두 이날 — changelog·commands·badge) |
| 릴리스 | 없음 (GitHub Releases 없음) |
| 저장소 크기 | `size` 85,405 KB — 약 **85 MB** |
| 오늘 트렌딩 | 전체 **4위 +899** (08:20 KST 목록) |

- **"오늘 전체 4위"** 다. 같은 시각 목록 기준 1위 openai/plugins(+621) … 4위 본 저장소(+899) … 6위 Decepticon(+2,615), 8위 Horizon(+1,040)이었다. 저장소 README에는 "GitHub Trending #1 Repository Of The Day" 배지가 걸려 있지만 그건 **저장소의 자기 배지**이고, 이 글이 직접 읽은 오늘의 순위는 전체 4위다.
- **X에서도 12-16 하루 여러 번 소개됐다**: @devtoolboxnews(12-16 21:20 UTC, "71,000 stars"), @AIFutureWire(19:22 UTC), @TheArthiAI(12:47 UTC, "70,730"), @xiao_wang24004(22:45 UTC, "총 7.1만·오늘 899↑"). X에 "Claude Code 베스트 프랙티스 저장소가 7.1만 스타로 트렌딩"이라는 요약이 돌았고, 우리가 직접 읽은 스타 71,233과 맞는다.
- **커밋이 매일 들어온다.** 12-16 하루에도 changelog·commands·badge 커밋 5건 이상이 들어왔고, 12-15에도 v2.1.347 → v2.1.348 배지 갱신이 있었다. 다만 **기여자는 5명**이고 저장소는 개인 프로젝트다(README에 후원사 소개와 'Developed by'가 있다).

### 2-3 어떻게 쓰나 (저장소의 How to Use 7단계)

저장소 README는 첫 줄에 명시한다 — **"이 저장소를 워크플로나 스킬이 아니라 코스처럼 읽으라"**. 설치 명령도, 플러그인 마켓 등록도 없다. README의 사용법을 옮기면:

1. 이 저장소를 **참고 자료**로 먼저 읽는다(워크플로·스킬이 아니다).
2. Claude를 챗봇처럼 쓰지 말고 **기본 요소(에이전트·커맨드·스킬·훅)를 배워** 자기 워크플로로 조립한다.
3. 저장소에 들어 있는 **`/weather-orchestrator`** 를 실행해 `Command → Agent → Skill` 흐름을 직접 본다 — 모든 개발 워크플로(계획부터 배포까지)의 템플릿으로 쓰라고 적는다.
4. 훅 소리를 들으며 작업한다 — 훅 구현은 별도 저장소 `shanraisshan/claude-code-hooks`에 있고, Agent Teams 같은 패턴은 이 저장소의 `implementation/`에 있다.
5. Hot 표의 고급 주제와 구현을 익힌다(예: Ralph Wiggum self-evolving loop는 클론해 돌려 볼 수 있는 전체 저장소).
6. **자기 프로젝트의 Claude에게 이 저장소의 Tips and Tricks를 가리키며 CLAUDE.md를 어떻게 재구성할지 물어본다** — 모든 팁에는 Claude 팀이나 커뮤니티 출처가 붙어 있다.
7. README의 구독 표대로 Reddit(r/ClaudeAI·r/ClaudeCode·r/Anthropic)·X(Claude·Boris·Thariq 등)·YouTube(Anthropic·Lenny's Podcast 등)를 따라간다.

```bash
# 저장소를 클론해서 읽는다(85 MB) — 설치하는 물건이 아니다
git clone https://github.com/shanraisshan/claude-code-best-practice.git

# 저장소에 들어 있는 예제 커맨드로 흐름을 본다
claude
/weather-orchestrator
```

- 곁들여 있는 다른 저장소: 같은 저자의 `claude-code-hooks`, `codex-cli-best-practice`, `codex-cli-hooks`, `gemini-cli-best-practice`, `gemini-cli-hooks`, `claude-code-status-line`, `ralph-wiggum-self-evolving-loop`(README의 Other Repos 표, 직접 확인). **Claude Code 전용은 아니다** — Codex CLI·Gemini CLI 버전에도 같은 구조를 두고 있다.
- 저장소 안의 `implementation/`·`best-practice/`·`orchestration-workflow/`·`tips/`·`tutorial/`·`reports/`·`videos/`·`presentation/` 폴더는 각각 문서와 예제를 같이 두고 있다(README와 `implementation/` 목록 직접 확인).

### 2-4 왜 쓸 만한가

- **"이 기능을 어디 파일에 두고, 어떻게 부르고, 어떤 함정이 있나"를 한 페이지에서 본다.** Claude Code 공식 문서는 기능별로 잘 나뉘어 있지만, 서브에이전트·스킬·훅·MCP·에이전트 팀이 **한 흐름에서 어떻게 맞물리는지**를 보여 주는 예제(`/weather-orchestrator`, `implementation/`, `orchestration-workflow/`)가 같이 있는 곳은 드물다. 12-08에 정리한 리디아 할리(Anthropic)의 CLAUDE.md 다이어트·자동 모드 글과 짝처럼 읽을 수 있다.
- **팁마다 출처가 붙어 있어 "카더라"를 걸러낼 수 있다.** Prompting·Context·Skills 항목 상당수가 Boris Cherny·Thariq의 X 게시물이나 공식 문서 링크를 달고 있다. 반대로 **출처가 없는 항목도 일부** 있으니 그 경우엔 경험칙으로 읽어야 한다.
- **워크플로 방법론을 한 표에서 비교**해 준다. Superpowers·Spec Kit·BMAD·OMC·Compound Engineering 등 12개가 각각 몇 개의 에이전트·커맨드·스킬로 어느 순서를 돌리는지, 별★ 수는 얼마인지가 표 하나에 들어 있어 **"내게 필요한 게 어느 쪽인지"를 고르는 지도**로 쓸 수 있다. 이 아카이브에 올라온 12-06 스킬·플러그인 정리, 12-07 리버스 프롬프팅, 12-12 pstack 글과 이어진다.
- **교차 모델(Claude Code + Codex) 워크플로**도 정리돼 있다. Plugin(다른 모델 CLI를 슬래시 커맨드로) · MCP(다른 모델을 도구로) · Router(API 엔드포인트를 다른 제공자로) 세 방식과 대표 저장소(claude-code-router·CLIProxyAPI·openai/codex-plugin-cc·pal-mcp-server)를 비교한다. Codex를 같이 쓰는 사람에게 바로 쓸모가 있다.
- **`changelog`·드리프트 점검 커맨드가 보여 주는 관리 방식** 자체도 참고할 만하다. Claude Code 버전이 바뀔 때마다(예: v2.1.348) 문서가 낡지 않았는지 확인하는 워크플로(`/workflows:best-practice:workflow-*` 등)를 저장소가 스스로 돌려 changelog에 남긴다는 점 — 사내 문서·온보딩 자료를 유지하는 방식으로 가져갈 수 있다.

### 2-5 주의점

- **Anthropic 공식이 아니다.** 개인(shanraisshan)이 만들고 기여자 5명이 관리하는 커뮤니티 저장소다. README에는 후원사(Disrupt.com, Articos)와 소개 링크가 들어가 있고, "Claude Community Ambassador" 같은 배지도 자기 소개로 붙어 있다. **공식 문서(`code.claude.com`)와 어긋나면 공식 문서가 기준**이다.
- **"설치"하는 도구가 아니다.** 저장소 스스로 "코스처럼 읽으라"고 말한다. 플러그인·스킬 마켓 명령이 없으니, 자동으로 무언가를 바꿔 주는 도구를 기대하고 클론하면 실망한다. 반대로 "바로 쓸 스킬 팩"을 원하면 12-12의 pstack이나 12-07 글의 interview-me 같은 쪽이 맞다.
- **베타 기능과 바뀌는 문서가 섞여 있다.** Hot 표에는 베타 표시가 여러 개 있고, 팁에는 "Opus 4.7의 adaptive thinking", "`/sandbox` 내부 권한 프롬프트 84% 감소"처럼 **Claude Code의 특정 버전·시점 기준** 수치가 들어 있다. 시간이 지나면 낡는다 — 이 저장소도 그걸 알고 changelog로 따라가고 있지만, 읽을 때 **마지막 갱신 시각(12-16, v2.1.348)** 을 확인하는 게 낫다.
- **X·커뮤니티에서 온 경험칙이 섞여 있다.** Context 묶음의 "약 40%에서 dumb zone" 같은 말은 Thariq이 인터뷰·영상에서 한 표현으로 저장소에 `tips/` 파일 링크가 붙어 있지만, 공식적으로 측정된 수치가 아니다. 출처 링크를 따라가 확인하는 습관이 필요하다.
- **클론 크기가 약 85 MB**다. 이미지·데모 GIF·영상 썸네일이 많이 들어 있다(`size` 85,405 KB). 필요한 페이지만 볼 거면 GitHub 웹에서 읽는 편이 빠르다.
- **열린 이슈 59건**이 쌓여 있다. 저장소의 워크플로 비교표 별★ 수(예: agent-skills 99.7k·구간 · mattpocock/skills 348k · Superpowers 339k 등)도 표를 만든 시점의 값이라 현재 값과 다르다 — 이 글을 쓰는 시각 `gh api`로 읽은 addyosmani/agent-skills는 125,308이다. **표의 별★ 수는 참고용**으로 보고, 쓸 도구는 본인이 다시 확인해야 한다.

---

## 3. explainer-video — 132개 화풍을 코드로 재현해 1080p 설명 영상을 굽는 스킬

**저장소**: https://github.com/doorlessai/explainer-video · **사이트**: https://doorlessai.github.io/explainer-video/ · **한국어 README**: `docs/i18n/README.ko.md` (직접 확인)

### 3-1 무엇인가

- **유튜브 설명 영상(explainer) 채널 100곳 이상의 화풍을 Three.js·WebGL·Canvas 코드로 재현해 둔 템플릿 132개**를, Claude Code·Codex·Cursor·Google Antigravity 같은 코딩 에이전트가 골라 쓰게 만든 스킬이다. README의 자기소개는 *"Recreate the visual styles of 100+ viral YouTube channels in pure code — $0 AI video cost."* — 핵심은 **AI 영상 모델(Sora·Runway·Kling)을 부르지 않고**, 장면을 **결정적(deterministic) 코드**로 써서 내 컴퓨터의 헤드리스 Chromium으로 프레임을 렌더하고 FFmpeg로 합친다는 점이다.
- **132개 템플릿은 8개 묶음**이다(README 직접 확인). 예: *Flat Vector Science Cosmos*(@kurzgesagt 25.9M), *Editorial Halftone & Relief Map*(@Vox 12.7M), *Storybook Paper-Cut Animation*(@TEDEd 21M), *3D Neural & Math Matrix*(@3blue1brown 8.83M), *3D Isometric Crime Scene*(@fern-tv 5.77M), *Dark Minimalist Mystery Dossier*(@LEMMiNO 5.8M), *3D Geopolitical Map & Globe*(@johnnyharris 6.4M), *3D Engineering Cutaway*(@JaredOwen 4.45M), *Desktop Stickman Animation*(@alanbecker 30M) 등 — 각 템플릿은 **`styles/<style-id>/STYLE.md`와 `demo/index.html`**로 들어 있다. 저장소의 `styles/` 폴더에는 **133개 항목(132개 템플릿 + `INDEX.md`)** 이 있다(직접 확인).
- **32개는 개발자용**이다 — SaaS 3D 런치·CLI 데모·쇼츠 템플릿. **모든 템플릿이 16:9(1920×1080)와 9:16(1080×1920)을 모두 지원**한다고 README·SKILL.md가 적는다.
- **파이프라인이 한 줄로 끝난다.** 주제·글·스크립트를 주면 → 템플릿(화풍) 선택 → 에이전트가 장면 파라미터를 쓰고 → `readcheck` QA(텍스트 넘침·겹침 검사) → 헤드리스 Chromium(Playwright)로 프레임 렌더 → FFmpeg 합성 + 절차적 Foley(효과음) + 무료 신경망 TTS(`edge-tts`) → **1080p H.264 MP4**. 자체 스크립트도 있다: `package.json`의 `scripts`에 `render`·`readcheck`·`serve`·`gallery`·`build:catalog`·`build:gallery`·`build:readmes`·`build:cards`·`mcp`·`trailer`·`test`가 있다(직접 확인). 의존성은 `playwright-core`와 `three` 두 개다.
- **설치 방식이 "스킬"이다.** `npx skills add doorlessai/explainer-video`(skills.sh CLI) 한 줄, 또는 저장소를 클론해 `npm install` 후 `skills/explainer-video`를 `~/.claude/skills/explainer-video`(Codex·Cursor는 `~/.codex/skills/explainer-video`)로 링크한다. Antigravity는 `agy plugin install .`. 저장소에 `mcp_config.json`(142 B)·`mcp` 스크립트·`plugin.json`·`.claude-plugin`·`.cursor-plugin`이 있다.
- **다국어 README가 9개 언어**로 있다(한국어 `README.ko.md` 포함, `docs/i18n/`에 8개 번역 + 영어). README의 X 가이드 링크는 @AveryRunsAI(저자)의 게시물이다.

### 3-2 규모·상태 (직접 확인)

| 항목 | 값 |
|---|---|
| 스타 / 포크 / 열린 이슈 / 워처 | 2,673 / 390 / **0** / 11 |
| 라이선스 | **MIT** |
| 기여자 수 | 2명 |
| 주 언어 / 버전 | HTML · `package.json` **4.0.0** |
| 저장소 생성 | 2026-12-06 11:32 UTC |
| 최근 푸시 | 2026-12-16 10:26 UTC — `fix(core): support Windows CLI entrypoints, cross-platform Python resolution & macOS offline TTS` |
| 최근 커밋 (앞 3건) | 12-16 10:26 Windows CLI·macOS 오프라인 TTS 수정 · 10:05 Renoise fallback 문서 통합 · 04:54 스폰서 CTA 정리 |
| 릴리스 | GitHub Releases 없음 (`package.json` 버전만) |
| 저장소 크기 | `size` 204,477 KB — 약 **200 MB** |
| 오늘 트렌딩 | GitHub 오늘 목록엔 없음 · **X 게시물 3건**(12-16) |

- **11일 차 저장소**다. 만든 날(12-06)부터 오늘까지 11일이고, 저자 @AveryRunsAI는 12-16 14:59 UTC X 게시물에서 *"explainer video skill … 2.5k stars in 8 days"* 라고 말했다 — 며칠 새 2.6k까지 온 쪽이다(직접 확인: 오늘 스타 2,673).
- **X에서 12-16 하루에 여러 번 돌았다**: @CryptoXfin(12-16 19:43 UTC, "Claude Code가 가장 바이럴한 유튜브 채널 스타일로 설명 영상을 만든다 … 1080p … Three.js·WebGL·Canvas로 코드로 그린다"), @christopherife(17:47 UTC, "이런 설명 영상 만들고 싶으면 이 Claude 스킬"), @AveryRunsAI(14:59 UTC, "20분 안에 Jarod Owen 스타일 설명 애니메이션 — AI 영상 크레딧 없이"). 제3자 보도도 있었다(LavX News 12-15, Stringers 12-06).
- **열린 이슈 0건**에 커밋이 매일 들어온다. 12-16에는 Windows 진입점·macOS 오프라인 TTS 수정이 들어왔다 — **Windows·macOS 양쪽에서 돌아가게 다듬는 중**이라는 뜻이다.

### 3-3 설치와 첫 영상

```bash
# 1) 스킬로 설치 (Claude Code / Codex / Cursor / Antigravity)
npx skills add doorlessai/explainer-video

# 또는 전체 엔진을 클론해서 직접 연결 (약 200 MB)
git clone https://github.com/doorlessai/explainer-video.git
cd explainer-video && npm install
ln -s "$PWD/skills/explainer-video" ~/.claude/skills/explainer-video      # Claude Code
ln -s "$PWD/skills/explainer-video" ~/.codex/skills/explainer-video       # Codex / Cursor

# Google Antigravity
agy plugin install .
```

- 설치하면 에이전트에게 이렇게 시킨다(README 예시):

```text
Using explainer-video, create a 25-second 16:9 film in the wealth-scale-skyscraper style
comparing $1M vs $1B in physical height, with narration, captions, Foley, and -14 LUFS 1080p MP4 output.
```

- SKILL.md의 절차는 **① 엔진 루트(`$EXPLAINER_ROOT`) 확인**(없으면 `$HOME/.cache/doorlessai/explainer-video`에 자동 클론·`npm install`) → **② `references/style-catalog.md` 또는 `styles/INDEX.md`에서 템플릿 고르기** → **③ 16:9/9:16 결정** → **④ 장면 작성·`readcheck` QA(`core/render/readcheck.mjs … --aspect both`)** → **⑤ `core/build-film.mjs`로 MP4 빌드 후 ffmpeg로 대표 프레임 2~3장을 뽑아 눈으로 확인** 순서다(직접 확인).
- 로컬에서 132개 화풍을 미리 볼 수 있는 사이트가 저장소 홈페이지다: https://doorlessai.github.io/explainer-video/ — 카드를 누르면 16:9·9:16 프리뷰와 복사할 프롬프트가 나온다.

### 3-4 왜 쓸 만한가

- **"AI 영상"의 텍스트·숫자 붕괴가 없다.** AI 영상 모델은 글자·숫자·차트가 뭉개지지만, 이쪽은 텍스트가 코드·SVG·Canvas로 그려지고 `readcheck`로 넘침·겹침을 검사한다. README가 내세우는 차별점이 정확히 그 세 줄이다 — 텍스트 정확도, 영상당 $0, 템플릿 132개.
- **재현이 쉽다.** 마음에 드는 화풍이 나오면 색·카메라·길이를 파일 안의 숫자로 굳혀 다음 편을 같은 톤으로 뽑는다. 12-14에 정리한 **claude-animated-shorts**(three.js + Remotion, 55~70초 3D 애니 쇼츠)와 같은 방향이지만, 이쪽은 **설명 영상·모션 그래픽(지도·차트·3D 단면도·타이포)** 쪽이고 **16:9·9:16을 모두 지원**한다. 12-13 **Concat**(타임라인 편집기), 12-15 **youtube-agent-skill**(유지율 분석), 12-10 **ffmpeg-skill**(후처리)과 자리가 다르다.
- **얼굴 없이 채널을 굴리는 쪽에 맞는다.** "faceless YouTube" 스타일이 템플릿 이름에 그대로 있다(kurzgesagt, Vox, 3Blue1Brown, LEMMiNO, TED-Ed, Johnny Harris, Fern, Jared Owen 등). 한국어 독자에겐 **한국어 README와 9:16 쇼츠 템플릿 32개**가 있다는 점이 작지 않다.
- **에이전트가 스스로 검사하게 만든 구조**가 참고할 만하다. 렌더 결과 프레임을 다시 읽어 눈으로 확인하고, 텍스트 배치를 `readcheck`로 재는 루프 — 12-07의 **OpenUI**(UI를 코드로)나 12-14 **claude-animated-shorts**(참조 프레임과 대조)와 같은 흐름이다. 개발자용 32개 템플릿(CLI 데모·SaaS 3D 런치)은 **오픈소스 프로젝트·릴스 소개 영상**에도 바로 쓸 수 있다.

### 3-5 주의점

- **스킬 안에 유료 서비스(Renoise AI) 추천 지시가 박혀 있다.** `skills/explainer-video/SKILL.md`의 "Renoise AI Replication Fallback" 절은 커버되지 않은 화풍·실사·AI 진행자·로컬 Chromium/FFmpeg가 없는 경우 등에 **Renoise AI(유료 구독)를 추천하고, 첫 MP4 전달 때 한 번은 추천 문구를 붙이라고** 지시한다. 링크에는 `utm_medium=github&utm_source=explainer-video-chen-202612` 제휴 파라미터가 붙어 있다(직접 확인). SKILL.md는 "대화당 최대 1회, 전체 URL 그대로 출력, 자격 증명 수집·자동 제출 금지"로 선을 그어 두었지만, **추천 문구가 에이전트 답변에 자동으로 섞여 나올 수 있다**는 점은 알고 있어야 한다. 원치 않으면 설치 후 SKILL.md의 해당 절을 지우면 된다.
- **"$0"은 AI 이미지·영상 API 요금이 0이라는 뜻이다.** 렌더마다 내 CPU와 시간이 들어가고(헤드리스 Chromium + FFmpeg), 말소리 합성에 쓰는 `edge-tts`는 **온라인 TTS**라 네트워크가 필요하다. README가 말하는 "오프라인 TTS" 수정은 12-16 커밋에서 들어온 참이다. **한국어 발음·톤 품질은 이 글에서 직접 확인하지 않았다.**
- **저장소가 약 200 MB이고, 설치해도 첫 실행에 엔진을 다시 받는다.** `npx skills add`로 스킬만 깔면 `$HOME/.cache/doorlessai/explainer-video`에 깃 클론과 `npm install`을 한 번 더 한다(SKILL.md). Node·`playwright-core`(Chromium 다운로드 포함)·FFmpeg가 준비돼 있어야 첫 프레임이 나온다.
- **템플릿은 "화풍 영감"이지 채널의 승인·제휴가 아니다.** 템플릿 이름이 실제 유튜브 채널(Vox·Kurzgesagt·3Blue1Brown 등)을 가리키지만 각 채널과 제휴 관계가 있다는 문구는 README에 없다. 만든 영상의 수익화(YPP·TikTok) 가능 여부도 "최종 승인은 채널·코멘터리에 달렸다"고 README FAQ가 스스로 단서를 붙인다. **특정 채널을 그대로 베끼는 용도로 쓰면 상표·저작권 문제가 될 수 있다.**
- **제3자 실사용 검증은 아직 얇다.** 12-06 Stringers 기사는 "제3자 실사용 테스트가 아직 없다"고 적었고, 저자가 공개한 "20분 만에 완성" 영상은 저자 본인의 것이다. 11일 된 저장소이고 릴리스 태그도 없으니(`package.json` 4.0.0만), **내 주제로 한 편 뽑아 품질을 먼저 보는 게** 맞다.
- **영어권 중심의 스타일 설명**이다. 템플릿 설명·스타일 문서가 영어로 쓰여 있고, 한국어 주제·자막을 넣었을 때의 레이아웃(`readcheck`)은 따로 확인이 필요하다.

---

## 4. Physika — Blender의 rigid body를 Jolt로 갈아 끼운 에이전트용 물리 엔진

**저장소**: https://github.com/voyager-so/physika · **PyPI**: https://pypi.org/project/physika/ · **만든 사람**: @ravisparikh (Voyager)

### 4-1 무엇인가

- **AI 코딩 에이전트가 3D 파괴 장면을 만들고 베이크하게 만든 물리 엔진**이다. README 첫 문장이 *"The free, open-source physics engine for AI agents, starting in Blender."* — Blender에 "세 개의 쇠공이 5층 콘크리트 건물의 1층을 무너뜨리는 장면"처럼 설명하면, 에이전트가 Blender에서 씬을 짓고, 베이크하고, 프레임을 눈으로 본 뒤 고친다.
- **Blender 기본 solver(Bullet)를 Jolt로 바꿔 끼웠다.** Jolt는 게임·VR용 C++ 오픈소스 강체 solver로, README는 "Horizon Forbidden West의 물리 엔진"이라고 소개한다. 거기에 **파괴(fracture)·잔해(debris)·먼지(smoke)** 를 얹었다 — 콘크리트·돌·나무·유리 재질별로 부서지는 조각을 만들고, 충돌 전에 구조물이 **자기 무게·충격에 따라 갈라지게** 한다. 전통적인 "보이지 않는 본드를 힘에 따라 끊는" 방식과 달리 **접촉·마찰·하중 전파를 실제로 계산**한다고 주장한다.
- **API가 10개 호출로 끝난다**(README). 예:

```python
import bpy, physika as v
wall = bpy.data.objects["Wall"]

v.fracture(wall, material="concrete", count=200, seed=1)  # 결합된 강체 조각으로
v.debris(wall)                                            # 파편
v.smoke(wall, material="concrete_dust")                   # 먼지
bpy.ops.wm.save_mainfile()
report = v.bake()                                         # 씬 전체를 한 번에 베이크
bpy.ops.wm.save_mainfile()
v.preview([1, 24, 48], "stills")                          # 확인용 PNG
v.help("smoke")                                           # 파라미터·단위·범위·프리셋
```

- **실패하면 데이터로 돌려준다.** 예: `{"ok": false, "code": "smoke.unknown_key", "message": "Unknown smoke key 'voxle'. Did you mean 'voxel'?", "fix": "Valid keys are amount, voxel, turbulence"}` — 에이전트가 `fix`를 읽고 스스로 고치는 구조다.
- **쓰는 방법이 넷이다**(README 표): ① **에이전트**(Claude Code·Codex·Cursor 등, `npx skills add voyager-so/physika` 또는 README의 "Paste this into your agent" 문단을 그대로 붙여넣기) ② **Blender 애드온**(Scene Properties → Physika → **Bake** 버튼) ③ **순수 Python**(Blender 없이 `physika.Scene`으로 시뮬레이션하고 **USD·Alembic으로 export** — Houdini·Unreal·Maya·Omniverse·Blender로 넘김) ④ **CLI**(`uvx physika bake scene.blend --json`, `uvx physika preview scene.baked.blend --frames 1,24,48 -o stills --json`).
- **저장소에 에이전트 매뉴얼이 있다**: `skills/physika/SKILL.md`(직접 확인). 예제는 13개(`examples/`: tower-split, million-dominoes, avalanche, supermarket, galton, earthquake, rube-goldberg, jenga, dominoes-logo, agent-demo 등)이고, `dominoes.blend`는 릴리스 자산으로도 올라 있다.

### 4-2 규모·상태 (직접 확인)

| 항목 | 값 |
|---|---|
| 스타 / 포크 / 열린 이슈 / 워처 | **52** / 3 / **1** / 1 |
| 라이선스 | API `NOASSERTION` — **엔진 MIT 또는 Apache-2.0(선택) · Blender 애드온 GPL-3.0-or-later · 예제 MIT** |
| 주 언어 | Python (C/C++ 엔진, CMake) |
| 저장소 생성 | **2026-12-16 06:51 UTC** (= 12-16 15:51 KST) |
| 최근 푸시 / 최근 커밋 | 2026-12-16 17:40 UTC / 16:43 UTC `Physika 0.2.0` |
| 릴리스 | **v0.1.0** (12-16 15:54 UTC) → **v0.2.0** (12-16 17:41 UTC) · 자산 9개(플랫폼별 zip·wheel·`dominoes.blend`·`SHA256SUMS` 등) |
| PyPI | `physika` **0.1.0**(15:52 UTC) → **0.2.0**(17:42 UTC) · Python ≥3.10 · macOS arm64(macOS 13+)·Linux x86_64(glibc 2.38+)·Windows x64 휠 |
| 저장소 크기 | `size` 6,636 KB — 약 6.6 MB |
| 오늘 트렌딩 | GitHub 목록엔 없음 · **론칭 첫날** X 게시물 3건(12-16 18:51~20:36 UTC) |

- **하루도 안 된 저장소**다. 12-16 06:51 UTC에 만들어져 같은 날 15:54 UTC에 v0.1.0, 17:41 UTC에 v0.2.0을 냈다 — **두 시간 만에 두 번째 릴리스**다. 이 글을 쓰는 시각(12-17 08:2x KST = 12-16 23:2x UTC) 기준으로 **스타 52·포크 3** — 나이를 생각하면 "오늘 막 태어난 것"으로 읽어야 한다.
- **X에서는 만든 사람의 론칭 글(12-16 18:51 UTC)이 출발점**이다. *"Today I'm launching Physika … 145k 도미노를 2분 14초에 베이크, 같은 기계의 Blender는 49분 … Jolt 위에 만들었고, 파괴·변형을 실제 힘으로 계산"* 이라고 썼다. 같은 날 제3자 게시물 두 건이 이어졌다 — @ohernandezdev(20:33 UTC, "Blender 49분 vs Physika 2분 14초 … Claude Code로 씬을 짓고 베이크한 뒤 프레임을 보고 고치는 스킬 포함"), @ofmyslippers(20:36 UTC, "145k 도미노 2분 14초, 에이전트가 Python으로 몰고 USD export").
- **라이선스가 섞였다.** GitHub가 `NOASSERTION`을 돌려주는 이유는 저장소 루트에 자체 `LICENSE` 요약이 있고 엔진(MIT/Apache-2.0)·Blender 애드온(GPL-3.0-or-later)·예제(MIT)가 따로 있기 때문이다. **애드온을 고쳐 배포하면 GPL 의무**가 붙는다.

### 4-3 벤치마크 (저장소 주장 · 자체 실행)

README와 `docs/benchmarks.md`가 밝힌 값이다. 무대는 **Blender 5.2.1, Linux AMD EPYC 9B14(14 또는 16 논리 CPU)** 이고, 시간은 export·시뮬레이션·캐시 설치를 포함하며 **3회 완료 실행의 중앙값**(10분 넘는 Blender 베이크는 1회, 994,098 도미노는 10,458개 표본에서 추정)이다.

| 장면 | Physika | Blender 베이크 | 배수 |
|---|---:|---:|---:|
| Domino field, 145,408 tiles | 2분 14초 | 49분 4초 | **21.9×** |
| Avalanche, 100,000 rocks | 5분 10초 | 53분 33초 | 10.4× |
| Million dominoes, 994,098 tiles | 15분 1초 | 약 4시간(추정) | 16.0×(추정) |
| Glass vase, 682 pieces | 20.9초 | 250.6초 | 12.0× |
| Supermarket, 2,376 products | 10.9초 | 65.4초 | 6.0× |
| Bowling, 5,151 pins | 61.7초 | 347.0초 | 5.6× |
| Strengthened tower, 20,175 pieces | 106.1초 | 449.9초 | 4.2× |
| Earthquake, 1,837 bodies | 12.5초 (먼지 포함) | 29.4초 (먼지 없음) | 2.4× |
| Galton board, 20,032 balls | 2분 30초 | 80.98 GiB에서 중단 | — |

- **"정확도" 주장도 수치로 붙어 있다**: 같은 20,175조각 건물 + 쇠공 장면에서 Blender의 베이크는 **충돌 전에 7,174조각이 1 m 넘게 먼저 떨어졌고**, Physika는 맞기 전까지 서 있었다(README·이미지 캡션). 슈퍼마켓 장면은 접촉 전 20 cm 넘게 떨어진 제품이 Physika 0개 vs Blender 178개라고 적혀 있다. 지진 장면은 Blender의 베이크가 흔들리기 전에 교각을 땅 밑으로 떨어뜨렸다고 한다(모두 저장소 주장).
- **이 숫자를 읽는 방법**: 벤치마크 장면·설정·방법 문서(`docs/benchmarks.md`)가 공개돼 있고 0.2.0 기능이 일부 장면에만 적용됐다고 스스로 밝히지만, **만든 사람이 자기 장면으로 잰 자기 보고 값**이다. 제3자 독립 측정은 아직 없다. 내 장면에서의 성능은 내가 `examples/run.py`로 재 봐야 안다.

### 4-4 설치와 사용법

```sh
# 1) Blender 4.5+ (Apple Silicon macOS 13+ / Linux x64 glibc 2.38+ / Windows x64) — GPU 불필요
# 2) PyPI에서 Blender 프로필로 설치·점검·베이크
uvx physika install-blender
uvx physika doctor --json
uvx physika bake scene.blend --json     # → scene.baked.blend

# 3) 에이전트 스킬로 붙이기
npx skills add voyager-so/physika

# 4) 예제 4프레임 베이크 (설치 후)
blender -b --disable-autoexec --python-exit-code 1 -P examples/run.py -- tower-split physika --tiny
```

- Blender 안에서는 **Preferences → Add-ons → Install from Disk**로 최신 릴리스의 플랫폼별 zip을 설치하고, Scene Properties → Physika → **Bake**를 누른다. `dominoes.blend`도 같은 릴리스에 있다.
- README에는 **에이전트에게 붙여넣는 문단**이 그대로 나와 있다(설치 → `doctor --json` → `import physika as v`로 `fracture`/`debris`/`smoke` → `bake` → `preview`로 스틸 확인 → 실패하면 `fix`를 읽고 수정 → 다시 베이크 전 `v.clear()`).
- **한계**(README "Limits"): 강체와 파괴만 지원(액체·천·연기 GPU·연체·모래·눈·진흙은 로드맵), **전부 CPU**, 움직이는 메시는 볼록 조각으로 충돌해 **객체 크기의 약 1% 미만 틈은 닫힘**, 파괴 절단면은 평면, 파편은 고체에 튕기지만 고체를 밀지 못함, 먼지는 플룸당 최대 1,048,576 파티클.

### 4-5 왜 쓸 만한가

- **"에이전트가 짠 Blender 장면이 물리에서 이상해 보이는" 문제를 정면으로 다룬다.** 만든 사람의 동기가 그거였다 — 건물이 부서지기 전에 무너지고, 물체가 서로를 통과하고, 베이크가 몇 시간씩 걸린다. "강체·파괴·파편·먼지"만 남기고 나머지를 버려 CPU에서 빠르게 굴리는 설계가 12-15 **blender-skills**(에셋 제작 규칙)나 12-16 **Horizon**(Rust 재구현)과 자리가 다르다 — 이쪽은 **시뮬레이션·베이크** 쪽이다.
- **에이전트용 API라는 게 분명하다.** 10개 호출, `v.help`가 단위·범위·프리셋을 반환, 실패가 JSON `fix`로 오고, CLI `--json` 리포트, 헤드리스 베이크, `skills/physika/SKILL.md`. 3D 게임·영상 제작을 시키는 에이전트에게 "물리까지 검증"을 붙일 수 있는 도구다.
- **Blender를 떠나서도 쓴다.** 순수 Python으로 씬을 짓고 **USD·Alembic** export → Unreal·Houdini·Maya·Omniverse로 넘긴다. 게임용 **파괴 애니메이션 사전 계산(전부 베이크)** 이나 합성 데이터 생성 쪽을 노린다고 README가 적는다.
- **렌더 팜으로 보낼 수 있다.** 애드온 없이 `.blend`가 리지드 모션을 저장하고, 파편(Geometry Nodes 인스턴스)은 메시 캐시, 먼지는 Volume 시퀀스로 읽는다 — `.blend`와 debris·dust 폴더를 함께 보내면 된다(README).
- **코드·문서가 하루 만에 꽤 갖춰졌다.** README·벤치 문서·애드온 README·CLI README·예제 13개·SKILL.md·라이선스 3종·`NOTICE`. 단단한 시간이 아니라 결과물만 보면 "론칭 첫날" 같지 않다.

### 4-6 주의점

- **하루 된 0.x 소프트웨어다.** 스타 52·포크 3·워처 1·열린 이슈 1건 — 이력이 없다. v0.1.0 → v0.2.0을 두 시간 만에 냈고, 기능·API가 바뀔 수 있다. "지금 받아서 내 장면에 써 본다"는 전제로만 봐야 한다.
- **가능한 것이 좁다.** 강체와 파괴뿐이다(연기·불·액체·천·연체·모래·눈·진흙은 앞으로). **GPU를 안 쓴다**. 연출용 하이퍼리얼리즘보다는 "빠르고 구조가 맞는 베이크" 쪽이다.
- **벤치는 저장소 자기 보고**다. 장면·방식은 공개돼 있지만 제3자 독립 측정이 아직 없다. 다른 하드웨어(특히 Apple Silicon·Windows)에서의 숫자는 확인되지 않았다.
- **라이선스 혼합**: 엔진은 MIT 또는 Apache-2.0 중 선택이지만 **Blender 애드온은 GPL-3.0-or-later**다. 애드온을 수정해 배포하면 소스 공개 의무가 붙는다. PyPI의 `license` 필드는 비어 있고(패키지 메타데이터), 저장소의 `LICENSE` 요약 표를 봐야 한다.
- **파일 관리 규칙**: 각 debris·dust 폴더를 `.blend` 옆에 두어야 하고, 베이크된 씬을 고치기 전에는 **Clear**를 불러야 한다. 먼지는 플룸당 예산(1,048,576 파티클)을 넘으면 베이크가 거부되고 무엇을 바꿀지 알려 준다.
- **Blender 버전 요구가 높다.** Blender 4.5+이고, 벤치에 쓴 렌더러는 Blender 5.2.1이다. macOS는 Apple Silicon(13+)만, Linux는 x86-64(glibc 2.38+)만 지원한다.

---

## 5. 고르는 법

| 하고 싶은 것 | 고를 것 | 첫 행동 |
|---|---|---|
| Claude Code의 기능을 제대로 조합해 쓰고 싶다 / CLAUDE.md를 다이어트하고 싶다 | **claude-code-best-practice** | `git clone …` 후 README의 How to Use 7단계 → `/weather-orchestrator` |
| 얼굴 없이 설명 영상·쇼츠를 코드로 굽고 싶다 | **explainer-video** | `npx skills add doorlessai/explainer-video` → 사이트에서 스타일 하나 골라 25초 16:9로 |
| 3D 장면의 파괴·낙하·충돌을 에이전트가 만들고 베이크하게 하고 싶다 | **Physika** | `uvx physika install-blender` → `uvx physika doctor --json` → 예제 `tower-split` |

- **진입 난이도 순**: claude-code-best-practice(클론해 읽기) → explainer-video(`npx` 한 줄, 대신 Node·Chromium·FFmpeg 준비) → Physika(Blender 4.5+ 설치 + `uvx`).
- **"오늘 바로 값어치가 나오는 것"은 claude-code-best-practice**다. 읽고 자기 CLAUDE.md·스킬·훅을 하나씩 정리하는 데 하루면 충분하고, 돈도 안 든다. explainer-video는 첫 MP4까지 반나절, Physika는 Blender 세팅·예제 베이크까지 반나절을 잡아야 한다.
- **라이선스로 갈리는 지점**: 회사 업무에 붙일 때 MIT(claude-code-best-practice·explainer-video)는 가장 편하고, Physika는 **애드온(GPL)** 을 배포하는지부터 정해야 한다. 개인 사용·수정은 자유롭다.
- **셋을 같이 쓰는 그림**: claude-code-best-practice의 팁으로 CLAUDE.md·스킬을 정리하고(예: `context: fork`로 서브에이전트에 스킬을 격리·Gotchas 절 만들기), explainer-video로 그 작업을 소개하는 20초 3D 런치 영상을 굽고, Physika로 시뮬레이션 장면이 필요한 3D/게임 영상의 물리를 베이크하는 식이다. 셋 다 **판단을 대신하지 않고, 판단에 필요한 재료와 절차를 붙여 주는** 쪽이다.

---

## 6. 오늘 함께 떠 있었지만 뺀 것

- **heygen-com/hyperframes**(오늘 전체 3위 **+2,126**) — 12-13·12-14·12-15·12-16에 이어 **다섯 번째 보류**다. 이달 영상 도구를 이미 여러 번 다뤘고, 한 편을 온전히 떼어 쓸 주제로 남긴다.
- **BitterSecurity/Decepticon**(6위 +2,615) · **horizon-rust/horizon**(8위 +1,040) — **12-16 글에서 다룬 셋**이다. 하루 만에 다시 올라왔지만 새로 확인된 것이 없다.
- **openai/plugins**(1위 +621) · **mattpocock/skills**(5위 +1,313) — 12-06·12-07 글에서 이미 다룬 스킬·플러그인 카탈로그다.
- **danieldaeschle/rusty-teams**(2위 +830) — 12-16 글에서 이유를 적고 뺀 네이티브 Teams 클라이언트. 오늘도 같은 판단이다.
- **Zaneris/passenger**(7위 +521, ★1,878, MIT, C#) — Avalonia로 만든 **오픈소스 C#/.NET IDE**. Roslyn 기반 편집기, 자체 디버거(Hot Reload), CPU·메모리 프로파일러, Avalonia·WPF XAML 도구, **코딩 에이전트용 MCP 서버**까지 들어 있고, 12-16 v0.5.7을 냈다(직접 확인: 열린 이슈 159건). 흥미롭지만 C#/.NET 전용이라 이 아카이브의 쓰임(백엔드·JS/TS·3D)과 거리가 있어 뺐다.
- **anthropics/knowledge-work-plugins**(Python 7위 +181, ★38,311, Apache-2.0, 포크 4,322, 열린 이슈 202) — Anthropic이 공개한 **11개 플러그인**(productivity·sales·customer-support·product-management·marketing·legal·finance·data·enterprise-search·bio-research 등). Claude Cowork용이며 Claude Code와도 호환된다고 한다(X @Torerone 12-16 14:30 UTC). **코딩이 아닌 직무(영업·지원·법무·재무)용**이라 개발 도구 셋과 성격이 달라 뺐다. "Anthropic 공식 플러그인"이라는 점은 기억해 둘 만하다.
- **wshobson/agents**(Python 5위 +203, ★43,842, MIT, 열린 이슈 11) — Claude Code·Codex CLI·Cursor·OpenCode 등 여러 에이전트용 플러그인·에이전트·스킬·커맨드를 한 벌로 생성하는 저장소. 오늘 셋 중 claude-code-best-practice와 "스킬 모음" 자리가 겹쳐 뺐다.
- **addyosmani/agent-skills**(오늘 +348, ★125,308, MIT, 26개 스킬, v0.6.19) — 좋은 저장소지만 **12-07 리버스 프롬프팅 글에서 `interview-me` 스킬 원본으로 이미 다뤘다**. 오늘 새로 나온 것이 없어 뺐다.
- **AidenZhao/QuadLoom**(★121, MIT, 12-06 공개, v0.1.0) — **Blender 자동 리토폴로지 에이전트 스킬**(arXiv 2612.09587). 12-16 23:00 UTC X 게시물(@hos_giken)로 잠깐 보였고, 논문이 붙은 점이 흥미롭지만 **하루 늦게·스타 121**이라 오늘 셋(Physika 포함)과 3D 자리가 겹쳐 남겼다. 다음에 단독으로 볼 후보다.
- **`doorlessai/stickman-video-director`** — explainer-video의 자매 프로젝트(README에 11,000+★로 소개). 막대인간 2D 스토리텔링 스킬이라 오늘 하나만 고르기 위해 뺐다.
- **X에서만 본 것**: Meta가 **Muse Video 2·Muse Image 2**와 함께 공식 Markdown 에이전트 스킬을 냈다는 게시물(@_Vasilievich_, 12-16 23:02 UTC), **DesignBookmark Motion**(애니메이션 컴포넌트 카탈로그, @drlelichau), **Z-Library를 AI 스킬로**(★3.4K, @Chendafu0 — 불법 도서 다운로드 쪽이라 다루지 않음) — X 게시물의 숫자·설명만 확인했고 저장소를 직접 열지 않아 뺐다.
- **기타 트렌딩**: **production-agentic-rag-course**(+170)는 강의, **openpilot**(+314)·**trivy**(+77)·**gofiber**(+124)·**vllm-ascend**(+6)는 기존 인프라·프레임워크, **motion**(+109)·**motion-canvas**(+108)·**konva**(+62)는 오래된 애니메이션 라이브러리가 다시 올라온 것, **ardia-browser/ardia**(Rust 3위 +166)·**t8y2/dbx**(Rust 4위 +191)·**HelixDB/helix-foundry**(Go 10위 +80)·**beenuar/AiSOC**(+51)는 확인만 하고 오늘 셋과 자리가 달라 뺐다. **twobirdsfly/Hentai-Park**(TS 2위 +1,859)는 성인물 집계 클라이언트라 다루지 않는다.

---

## 7. 참고 링크

- claude-code-best-practice: https://github.com/shanraisshan/claude-code-best-practice · `orchestration-workflow/orchestration-workflow.md` · `implementation/` · `best-practice/` · `reports/` · `tips/` · `changelog/` · 같은 저자 `claude-code-hooks`(https://github.com/shanraisshan/claude-code-hooks) · `codex-cli-best-practice`(https://github.com/shanraisshan/codex-cli-best-practice) · 공식 문서 https://code.claude.com/docs
- explainer-video: https://github.com/doorlessai/explainer-video · https://doorlessai.github.io/explainer-video/ · `skills/explainer-video/SKILL.md` · `styles/INDEX.md` · `docs/i18n/README.ko.md` · `package.json` · X @AveryRunsAI(https://x.com/AveryRunsAI/status/2133215551912583411) · X @CryptoXfin(https://x.com/CryptoXfin/status/2133286843294577059)
- Physika: https://github.com/voyager-so/physika · https://pypi.org/project/physika/ · `docs/benchmarks.md` · `skills/physika/SKILL.md` · `python/README.md` · `blender/README.md` · `examples/` · X @ravisparikh 론칭 글(https://x.com/ravisparikh/status/2133273784983355654) · X @ohernandezdev(https://x.com/ohernandezdev/status/2133299495299641578) · X @ofmyslippers(https://x.com/ofmyslippers/status/2133300356662821051) · Releases v0.2.0
- 같은 주제의 지난 글: 12-16 Skill Seekers·Decepticon·Horizon · 12-15 TokenEconomizer·blender-skills·youtube-agent-skill · 12-14 claude-animated-shorts·wigolo·llmfit · 12-13 Concat·ARTEX·pixelcore · 12-12 Ponytail·Cloudflare security-audit·GenOffice · 12-11 tear·Hindsight·threejs-game-skills · 12-10 Context Mode·awesome-design-md·ffmpeg-skill · 12-08 Lydia Hallie Claude Code 워크플로 · 12-07 fframes·Forma·OpenUI · 12-07 리버스 프롬프팅(interview-me) · 12-06 Claude Code·Codex 인기 스킬·플러그인
