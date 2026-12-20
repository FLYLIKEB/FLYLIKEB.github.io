---
image: "https://flylikeb.github.io/archive/assets/covers/agent-workflows.webp"
title: "하네스는 한 시스템으로 굴리고 · 여러 에이전트는 한 서버로 묶고 · 웹 화면은 타입 있는 API 클라이언트로 뽑는 세 가지 — ECC · jcode · reverse-api-engineer (2026-12-21)"
archive_category: agent-workflows
date: 2026-12-21
summary: "Claude Code·Codex·Cursor를 하나의 '하네스 운영체제'로 묶는 스킬·에이전트·메모리·보안 시스템 ECC(affaan-m/ECC, MIT, 스타 325,754, 오늘 JS 트렌딩 +586, v2.2.3, 에이전트 72·스킬 329·커맨드 99 — 공식 배포처 경고·설치 경로 중복 금지·Claude Code 2.1+ 필요·Pro GitHub App는 유료(비공개 저장소 $19/seat/월부터)), Rust로 쓴 코딩 에이전트 하네스 jcode(1jehuang/jcode, MIT, 스타 23,039, 오늘 Rust 트렌딩 1위 +180, YC S26, v1.11.7 — 한 서버로 병렬 세션·에이전트 스웜 조율, 기본 텔레메트리는 옵트아웃, 12-19 하루에 릴리스 5개·열린 이슈 1,174건, RAM 수치는 저장소 자체 스크립트 테스트), 웹사이트 트래픽을 HAR로 잡아 LLM이 타입 있는 API 클라이언트로 뽑고 Claude Code·Codex·Cursor 스킬로도 부르는 reverse-api-engineer(kalil0321/reverse-api-engineer, MIT, 스타 6,426, 오늘 Python 트렌딩 +256, PyPI 0.17.0·Python 3.11+ — 생성 코드는 실행 전 검토, 에이전트는 샌드박스·승인 없이 돌고, Intel macOS 미지원) — 2026-12-21 08:20~08:50 KST에 저장소·라이선스·스타·릴리스·설치·주의점을 직접 확인했다."
tags: ["ECC", "affaan-m", "Everything Claude Code", "Claude Code", "Codex", "Cursor", "에이전트 하네스", "스킬", "서브에이전트", "훅", "메모리", "AgentShield", "MIT", "jcode", "1jehuang", "Rust", "코딩 에이전트", "병렬 에이전트", "스웜", "터미널", "reverse-api-engineer", "kalil0321", "API 클라이언트", "HAR", "브라우저", "MCP", "스킬", "Python"]
---

# 하네스는 한 시스템으로 굴리고 · 여러 에이전트는 한 서버로 묶고 · 웹 화면은 타입 있는 API 클라이언트로 뽑는 세 가지 — ECC · jcode · reverse-api-engineer (2026-12-21)

- **무엇을 정리했나**: 2026-12-19~21 GitHub 트렌딩과 X에서 다시 당겨진 것 중, (1) **Claude Code·Codex·Cursor를 하나의 '하네스 운영체제'로 묶는 스킬·에이전트·훅·메모리·보안 시스템**(`affaan-m/ECC`, ECC — 예전 이름 Everything Claude Code), (2) **Rust로 쓴 코딩 에이전트 하네스로, 한 서버로 여러 세션·에이전트를 병렬로 굴리는 쪽**(`1jehuang/jcode`, jcode), (3) **웹사이트가 실제로 보내는 트래픽을 HAR로 잡아 LLM이 타입 있는 API 클라이언트로 뽑고, Claude Code·Codex·Cursor 스킬로도 부르는 쪽**(`kalil0321/reverse-api-engineer`, reverse-api-engineer) — 자리가 서로 겹치지 않는 셋을 골랐다.
- **확인 시각**: 2026-12-21 08:20~08:50 (KST) = 2026-12-20 23:20~23:50 (UTC). 스타·포크·열린 이슈·구독(워처)·라이선스·생성일·최근 푸시·최근 커밋·릴리스·기여자 수는 이 시각 `gh api`로 직접 읽은 값이고, 트렌딩 항목·'오늘' 증가분은 같은 시각 `github.com/trending`의 전체·TypeScript·Python·Rust·Go·JavaScript 일간 목록에서 읽었다. 기능·설치·주의점은 세 저장소의 README와 `TELEMETRY.md`·`OAUTH.md`·`plugin.json`·`skills/` 폴더·릴리스 노트·npm·PyPI 메타데이터를 직접 열어 확인했다.
- **표기**: **저장소 주장**은 README·문서·릴리스 노트에 적힌 값, **제3자**는 다른 사람이 써서 남긴 X 게시물, **직접 확인**은 이 글에서 API·저장소 파일로 확인한 값이다. 성능 수치는 전부 **저장소가 밝힌 값**이며 이 글에서 재현한 것이 아니다.
- **X 검색은 이번 실행에서 정상 동작했다**(`xsearch`, 12-19~12-21 창). X는 후보를 찾고 반응을 보는 데만 썼고, 숫자·라이선스는 전부 저장소에서 다시 읽었다. X에서 본 값이 저장소 값과 다르면 저장소 값만 적었다.
- **중복 제외**: 이미 정리한 것은 뺐다 — 오늘 트렌딩 상단에 다시 올라온 **Leonxlnx/cinetic**(전체·TS +1,368, 어제 12-20 글)·**fastrepl/anarlog**(Rust +532, 어제 글)·**google/GNM**(전체·Python 1위 +1,241, 어제 12-20 글에서 "3D 자리 겹침"으로 뺀 후보)·**HiveForensics-AI/knolo-core**(전체·JS +326, 어제 글에서 뺀 후보)·**ag-ui-protocol/ag-ui**(TS +91, 어제 글에서 뺀 후보)·**sickn33/agentic-awesome-skills**(Python +613, 어제 글에서 뺀 후보)·**antirez/ds4**(전체 +202, 어제 글에서 "로컬 모델 자리"로 뺀 후보)·**immich-app/immich**(+684, 어제 글에서 뺀 것)·**westpoint-io/mimik**(TS +99, 어제 글)·**pascalorg/editor**(TS +36, 어제 글)·**Javis603/token-monitor**(JS +44, 어제 글에서 뺀 후보)·**betterleaks/betterleaks**(Go +41, 12-06·12-20 글 언급)·**0x4m4/hexstrike-ai**(Python +632, 12-20 글에서 뺀 것)·**google-gemini/gemini-skills**(Python +564, 12-18 글)·**NVIDIA/physicsnemo**(Python +326, 12-20 글 언급)·**ardia-browser/ardia**(Rust +177, 12-20 글에서 "그 밖에"로 뺀 것)·**thedotmack/claude-mem**(TS +146 — 12-05·12-06 글에 이름이 이미 나온 메모리 도구). 오늘 후보로 올렸다가 자리가 겹쳐 뺀 것(`google-research/harness2`, `SnailSploit/Claude-Red`, `debpalash/VoiceStudio`, `tashfeenahmed/freellmapi`, `openhackai/OpenHack` 등)은 6절에 적었다.
- **성격**: 순위나 통계가 아니다. 24~48시간 안에 확인된 것 중 성격이 겹치지 않는 셋을 골라, "무엇을 대체하고, 어떻게 깔고, 어디서 깨지는지"만 적었다.

---

## 1. 한 줄 결론

- 셋은 서로 다른 자리에 놓인다. **ECC는 에이전트가 따르는 '일하는 방식'을 한 덩어리로 까는 자리**(72개 서브에이전트·329개 스킬·99개 커맨드·훅·규칙·메모리·연속 학습·AgentShield 보안 스캔을 Claude Code 플러그인/Codex 네이티브 플러그인으로 깔아 `plan → test → implement → review → verify → remember → improve`를 프롬프트마다 다시 쓰지 않게 함), **jcode는 에이전트를 돌리는 하네스 자체를 바꾸는 자리**(Rust 바이너리, 하나의 공유 백그라운드 서버로 같은 저장소의 여러 세션을 조율하고, 에이전트가 자기 팀원(스웜)을 낳아 병렬로 일하게 함), **reverse-api-engineer는 브라우저가 실제로 보낸 트래픽을 문서로 남기는 자리**(내가 또는 에이전트가 브라우저를 몰아 HAR을 잡고, LLM이 그 트래픽을 읽어 Python·TypeScript·Go 등 10개 언어의 타입 있는 API 클라이언트를 생성; Claude Code·Codex·Cursor·OpenCode용 스킬 포함).
- **라이선스는 셋 다 MIT**다(ECC `LICENSE`, jcode `LICENSE`, reverse-api-engineer `LICENSE` 모두 MIT — `gh api repos/{owner}/{repo}/license`로 직접 확인). 다만 ECC는 **MIT 공개 소스 + 별도 상용 GitHub App(ECC Pro)**, jcode는 **YC S26 회사가 유지하는 MIT 오픈소스**, reverse-api-engineer는 **MIT + PyPI 배포**로 사업·배포의 경계가 조금씩 다르다.
- **"값을 치르는 자리"가 셋 다 다르다.** ECC 공개 저장소와 npm 설치는 **무료**이고, 비공개 저장소용 호스팅 GitHub App **ECC Pro**가 **$19/seat/월부터**(README 링크)다. 저장소 README에는 CodeRabbit·Greptile·Kimi·Itô Markets·SerpApi 같은 스폰서 로고와 링크가 들어 있고 일부는 `?aff=ecc` 같은 제휴 파라미터가 붙어 있다. jcode는 **도구 자체는 무료**지만 YC S26 회사(`ycombinator.com/companies/jcode`)가 만드는 제품이고, 모델은 **네 Claude OAuth·OpenAI Codex OAuth·Gemini 등 내 계정/키**로 쓴다(즉 모델 사용료는 각자). reverse-api-engineer는 **도구는 무료**이고, 생성에 쓰는 LLM은 **내 Claude/Codex/Cursor/Copilot 구독 또는 API 키**로 돌린다(에이전트 모드는 API 키·로그인이 필요).
- **"오늘 뜬 것"의 근거가 셋 다 다르다.** ECC는 오늘 **JavaScript 일간 목록에 +586**으로 보이고, X에서는 12-20 22:59 UTC에 소개 게시물 하나(@TheTailor__)를 확인했지만 그 밖의 직접 반응은 이 글의 검색 창에서 많지 않았다. jcode는 오늘 **Rust 목록 1위(+180, 전체 목록 5위)**이고 X에서 12-20 14:57~23:00 UTC 사이 @SyberG3·@0xjayai·@ohyeahx1·@DrSurenMD·@BlazerLiu·@ZionL54543·@imkhang·@yaro360 등이 연달아 다뤘다. reverse-api-engineer는 오늘 **Python 목록 7위(+256)**이고 X에서 12-20 15:44~23:12 UTC에 @Aykutuces·@PeiZuiYY04·@musen9527·@lunkertw(12/21 라운드업)가 소개했다.
- **"오늘 바로 해 볼 수 있는 것"은 jcode와 reverse-api-engineer**다. jcode는 `curl -fsSL https://jcode.sh/install | bash`(맥·리눅스) 또는 PowerShell 설치 한 줄로 끝나고, 이미 Claude Code나 Codex에 로그인해 두었다면 기존 자격 증명을 읽을지 물어본 뒤 내 계정으로 바로 쓴다. reverse-api-engineer는 `uv tool install reverse-api-engineer` 뒤 `reverse-api-engineer` 한 번, 또는 `npx skills add kalil0321/reverse-api-engineer`로 에이전트에 스킬을 붙이고 "이 채용 페이지의 일자리 목록 API 클라이언트 뽑아 줘"라고 말하면 된다. ECC는 `npx ecc-universal@2.2.3 setup`(Node 18+) 또는 Claude Code 안에서 `/plugin marketplace add https://github.com/affaan-m/ECC` → `/plugin install ecc@ecc`지만, **한 하네스에 설치 경로를 두 개 겹치지 말라**는 경고가 README 첫머리에 있다.
- **유지보수 온도**: ECC는 2026-01-18 생성, **기본 브랜치 커밋 12-20 15:03 UTC**까지 PR이 계속 머지되고 있고(최신 릴리스 **v2.2.3, 10-01**), 열린 이슈 198건·기여자 614명·저장소 약 67 MB다. jcode는 2026-01-05 생성, **12-20 20:5x UTC까지 매일 커밋**이고 **12-19 하루에 v1.11.3~v1.11.7 다섯 번 릴리스**했지만 열린 이슈가 **1,174건**, 기여자 66명, 저장소 약 **481 MB**다. reverse-api-engineer는 2025-12-23 생성으로 셋 중 가장 오래됐고, **12-20 21:58 UTC 커밋**(보안 강화·CLI 분리), 최신 릴리스 **v0.17.0(11-29)·PyPI 0.17.0**, 열린 이슈 16건, 기여자 14명, 약 50 MB다.

| | ECC | jcode | reverse-api-engineer |
|---|---|---|---|
| 하는 일 | Claude Code·Codex·Cursor용 스킬·서브에이전트·훅·규칙·메모리·보안 스캔을 한 시스템으로 설치 | Rust 코딩 에이전트 하네스 — 공유 서버로 병렬 세션·에이전트 스웜을 조율 | 브라우저 트래픽(HAR)을 LLM이 읽어 타입 있는 API 클라이언트를 생성, 스킬 포함 |
| 형태 | Claude Code 플러그인 + npm CLI + Codex 네이티브 플러그인 + 다중 하네스 어댑터 | Rust CLI/TUI 바이너리 + 공유 백그라운드 서버 | Python CLI/TUI + `npx skills` 스킬 + PyPI 패키지(데스크톱 미리보기) |
| 스타 (12-21 08:3x KST) | **325,754** | **23,039** | **6,426** |
| 라이선스 | **MIT** | **MIT** | **MIT** |
| 저장소 생성 | 2026-01-18 | 2026-01-05 | 2025-12-23 |
| 최근 커밋 (UTC) | 2026-12-20 15:03 | 2026-12-20 20:58 | 2026-12-20 21:58 |
| 최신 릴리스 | **v2.2.3** (10-01) · npm `ecc-universal@2.2.3` | **v1.11.7** (12-19, 자산 11개) | **v0.17.0** (11-29) · PyPI 0.17.0 |
| 오늘 트렌딩 | JavaScript 목록 **+586** | Rust 목록 **1위 +180** (전체 5위) | Python 목록 **+256** |
| 요구 사항 | Node.js 18+ (universal), Claude Code CLI 2.1+ | 맥·리눅스·윈도(설치 스크립트가 x64/ARM64 선택) | Python 3.11+ (에이전트 모드는 Node.js 20.19+·Chrome 146+ 가능) |
| 한 줄 위험 | 공식 배포처 아닌 미러·설치 경로 중복·훅 자동 실행·컨텍스트 부담 | 기본 텔레메트리 옵트아웃·열린 이슈 1,174·저장소 약 481 MB | 생성 코드 로컬 실행 전 검토·에이전트 무승인 실행·Intel macOS 미지원 |

---

## 2. ECC — Claude Code·Codex·Cursor를 하나의 '하네스 운영체제'로 묶는 스킬·에이전트·메모리·보안 시스템

**저장소**: https://github.com/affaan-m/ECC · **사이트**: https://ecc.tools · **분류**: agent-workflows · **만든 사람**: Affaan Mustafa (`affaan-m`, X `@affaanmustafa` — `plugin.json`) · **예전 이름**: `affaan-m/everything-claude-code`(같은 주소로 조회하면 `affaan-m/ECC`로 리다이렉트되는 것을 `gh api`로 확인)

### 2-1 무엇인가

- README 첫 문장: *"Your agent can write code, but ECC gives it a coordinated engineering system and toolbox: it plans before it builds, verifies changes with tests, reviews its own work from a fresh context, remembers what matters, and turns repeated wins into reusable skills and workflows."* — **에이전트가 일하는 순서(`plan → test → implement → review → verify → remember → improve`)를 프롬프트마다 다시 쓰지 말고, 플러그인·CLI로 한 번 깔아 에이전트의 기본 동작으로 만들자는 묶음**이다. README의 한 줄 요약은 *"Optimize the context window. Persist everything else."*
- `plugin.json`과 저장소 디렉터리(둘 다 직접 확인)로 본 알맹이는 이렇다:

| 구성 | 규모(직접 확인) | 하는 일 |
|---|---|---|
| `agents/` | **72개** `.md` | 계획(`planner`)·설계(`architect`)·TDD(`tdd-guide`)·코드 리뷰(`code-reviewer`)·보안 리뷰(`security-reviewer`)·빌드 오류 해결(`build-error-resolver`)·E2E(`e2e-runner`)·문서 갱신·언어별 리뷰어(C++·Go·Python·TypeScript·F#…)·`chief-of-staff`·`loop-operator`·`harness-optimizer` 같은 위임용 서브에이전트 |
| `skills/` | **329개** 폴더 | TDD·리서치·보안·문서·프론트엔드·데이터·ML·운영 등 온디맨드 워크플로. README는 "스킬이 주 워크플로 표면"이고 `commands/`는 스킬로 옮겨 가는 중이라고 적음 |
| `commands/` | **99개** `.md` | 슬래시 커맨드 호환용 진입점(README: "99 maintained slash-command shims"; `legacy-command-shims/` 별도) |
| `hooks/` | 런타임 | 도구 이벤트에 걸리는 자동화·강제 장치(세션 요약, 연속 학습, 컨텍스트 통제, 파괴적 명령 차단 GateGuard). `plugin.json`의 `userConfig`에 `hooks_enabled` 기본값 **true**, `hook_profile` 기본 **standard** |
| `rules/` | 선택 | `common/` + `typescript/`·`python/`·`golang/`·`swift/`·`php/`·`arkts/` 언어별 규칙. **Claude Code 플러그인은 rules를 배포할 수 없어** git clone 뒤 복사해야 함(README) |
| 메모리·연속 학습 | 런타임 | 세션 요약·학습한 스킬·instinct(신뢰도 기반 학습 패턴)·`ecc memory` 통합 메모리 보관소·`/skill-create`(git 히스토리에서 SKILL.md 생성) |
| AgentShield | 내장 도구 | CLAUDE.md·settings.json·MCP 설정·훅·에이전트 정의·스킬을 5개 범주(비밀 탐지 14패턴, 권한 감사, 훅 주입 분석, MCP 서버 위험 프로파일링, 에이전트 설정 검토)로 스캔. README는 "Claude Code Hackathon(Cerebral Valley × Anthropic, 2026-02)에서 만듦, 테스트 1,282개·커버리지 98%·정적 분석 규칙 102개"라고 적는다(**저장소 주장**) |

- **하네스 지원**: README의 지원 표(직접 확인)는 **Claude Code = Stable primary**(플러그인 또는 선택 설치), **Codex = Supported native plugin**(`codex plugin marketplace add affaan-m/ECC` → `codex plugin add ecc@ecc`), **Qoder = Supported native plugin**, **Devin = Experimental native plugin**, **Cursor·OpenCode·GitHub Copilot CLI = Beta/Partial**, **Antigravity = Experimental**, Gemini·Zed·Qwen·Hermes·OpenClaw·Kimi·Mistral Vibe 등은 실험/최소 어댑터다(전체 동등성은 명시적으로 부인).
- **설치 식별자 세 개가 서로 다르다**(README "Naming + migration note"): GitHub 저장소 `affaan-m/ECC`, Claude 마켓·플러그인 식별자 `ecc@ecc`, npm 패키지 `ecc-universal`. npm은 버전 태그 단위로만 나오고(`ecc-universal@2.2.3`), 매 커밋마다 나오지는 않는다. 예전 글에 보이는 긴 마켓 식별자는 레거시 별칭이다.

### 2-2 규모·상태 (직접 확인)

| 항목 | 값 |
|---|---|
| 스타 / 포크 / 열린 이슈 / 워처 | **325,754** / 47,614 / **198** / 1,585 |
| 라이선스 | **MIT** (`LICENSE`, `plugin.json`도 MIT) |
| 기여자 수 | **614명** (`contributors?anon=1` 페이지 끝 614) |
| 주 언어 / 저장소 크기 | JavaScript · `size` 68,591 KB — 약 **67 MB** |
| 저장소 생성 | 2026-01-18 00:51 UTC |
| 최근 커밋 / 최근 푸시 | **2026-12-20 15:03 UTC** `58749dc` "Merge pull request #4401 … context-evaluation-fixes" / 2026-12-20 15:03 UTC |
| 최근 커밋 (앞 6건) | 12-20 15:03~12:41 — worktree 무결성(#4402)·lifecycle 워크플로 수리(#4397)·컨텍스트 평가 수정(#4401) PR 머지, 빈 worktree 목록 테스트 |
| 최신 릴리스 | **v2.2.3** (2026-10-01 23:00 UTC) · v2.2.2 (09-30) · v2.2.1 (09-08) · v2.2.0 (08-28) · v2.1.0 (07-27) |
| 매니페스트·npm | `plugin.json` **2.2.3** · npm `ecc-universal` **2.2.3** (`engines.node >=18`, MIT) · npm `ecc-agentshield` **1.6.0** (`node >=20`, MIT) |
| 오늘 트렌딩 | JavaScript 일간 목록에 **+586** (08:2x KST 목록) |
| 사이트 | https://ecc.tools HTTP 200 |

- **오늘의 X 반응(제3자)**: 12-20 22:59 UTC @TheTailor__이 "[Open Source Radar] ECC (Everything Claude Code): An all-in-one harness & persistent memory system for AI coding agents ⚡ Stop re-explaining your engineering standards at the start of every session. ECC packages skills, instincts, memory hooks, security rules, and verification gates into one reusable harness."라고 소개하며 주요 기능으로 "컨텍스트 창 최적화·여러 시간 세션에 걸친 워크플로 지속·기본 제공 보안 규칙·"Claude Code, Codex, OpenCode, Cursor와 동작"을 꼽았다. 이 글의 검색 창(12-19~21)에서 ECC를 직접 다룬 다른 X 게시물은 확인되지 않았다. **오늘의 JS 목록 +586이 이 저장소가 다시 당겨진 주된 근거**다.
- **리포지토리 이름이 바뀐 이력이 있다.** `affaan-m/everything-claude-code`로 `gh api`를 호출하면 `affaan-m/ECC`가 돌아온다(같은 저장소, 325,754 스타). README도 "Older posts may still show the former long marketplace identifier; treat that as a legacy alias only"라고 적는다.
- **안정 릴리스(2.2.3, 10-01)와 기본 브랜치 커밋(12-20) 사이 약 2개월 반의 간격이 있다.** npm은 버전 태그 단위로 나오고, 최신 기능을 먼저 쓰려면 git에서 설치하라고 README가 안내한다.

### 2-3 설치와 첫 사용

```bash
# 1) 가장 권장 — Claude Code·Codex·Kimi Code용 안내식 셋업 (Node.js 18+)
npx ecc-universal@2.2.3 setup

# 2) 또는 Claude Code 안에서 네이티브 플러그인 (Claude Code 2.1+)
/plugin marketplace add https://github.com/affaan-m/ECC
/plugin install ecc@ecc
#    ※ 1번과 2번을 같은 하네스에 겹쳐 깔지 말 것. 같은 플러그인(ecc@ecc)을 두 경로로 설치함.

# 3) 또는 Codex 네이티브 플러그인
codex plugin marketplace add affaan-m/ECC
codex plugin add ecc@ecc
codex plugin list --json
node scripts/codex/check-plugin-cache.js
#    나중에 새로고침: codex plugin marketplace upgrade ecc → codex plugin add ecc@ecc

# 4) 플러그인이 배포하지 못하는 rules는 원하는 팩만 복사
git clone https://github.com/affaan-m/ECC.git
cd ECC && mkdir -p ~/.claude/rules/ecc
cp -R rules/common ~/.claude/rules/ecc/
cp -R rules/typescript ~/.claude/rules/ecc/   # 실제로 쓰는 스택 하나만

# 5) Cursor·OpenCode·Gemini 등은 저장소를 clone한 뒤 대상별 install.sh
./install.sh --profile minimal --target cursor
./install.sh --profile full --target opencode --enable-hooks   # npm install && npm run build:opencode 먼저
```

- 설치 뒤 Claude Code 안에서 `/ecc:configure-ecc`로 다시 설정할 수 있고, `/context-budget`·`/security-scan`·`/skill-create`·`/instinct-status`·`/instinct-import`·`/instinct-export`·`/evolve`·`/setup-pm` 같은 명령이 README에 적혀 있다. AgentShield는 `agentshield scan --path .`(`--fix`·`--opus`·`init` 옵션)로 돌리고, **이 바이너리는 별도 npm 패키지 `ecc-agentshield`(1.6.0)로 따로 설치·검토한 것이어야 한다**고 README가 못 박는다("Registry publication alone does not establish an audit … Do not substitute an unversioned one-shot download").
- 지우거나 되돌릴 때는 `node scripts/ecc.js list-installed` → `doctor` → `repair` → `uninstall` 순서가 README의 안내다. 설정을 날렸다고 구매를 다시 하라는 것은 아니라고 적는다.
- Windows는 PowerShell에서 `npx.cmd ecc-universal@2.2.3 setup`을 쓰고, Node·Git·Claude Code가 PATH에 있는지 먼저 확인하는 walkthrough가 README에 있다.

### 2-4 왜 쓸 만한가

- **"에이전트에게 규칙을 프롬프트로 매번 다시 설명하는 일"을 없앤다.** 329개 스킬과 72개 서브에이전트가 온디맨드로 붙고, 훅·메모리·연속 학습·instinct가 세션 사이에 이어진다. 새 프로젝트마다 CLAUDE.md를 손으로 쓰던 것을, 플러그인 설치 한 번과 원하는 language rule 팩 복사로 바꾸는 그림이다.
- **계획·테스트·리뷰·검증이 기본 흐름에 들어 있다.** README는 TDD 워크플로(인터페이스 먼저 → 실패하는 테스트(RED) → 최소 구현(GREEN) → 리팩터 → 커버리지 확인)와 리뷰·보안 서브에이전트를 예시로 든다. 코드 리뷰를 "읽었는가"가 아니라 "무엇이 잘못될 수 있는가"로 보는 쪽(12-05 글의 Cursor 회고, 10-26 글의 Claude Code 리뷰)과 같은 결이지만, ECC는 그걸 한 사람이 아니라 **설치 가능한 카탈로그**로 묶었다.
- **하나의 카탈로그를 여러 하네스가 나눠 쓴다.** 루트 `AGENTS.md`(Claude Code·Cursor·Codex·OpenCode가 읽음), `SKILL.md`(YAML 프런트매터 — Claude Code·Codex·OpenCode·GitHub Copilot CLI 호환), `plugin.json`·`.codex-plugin/`·`.claude-plugin/`·`.cursor/`·`.opencode/` 매니페스트가 함께 들어 있어 "Claude Code에서 쓰던 글을 Codex로 옮긴다" 같은 작업이 파일 복사 몇 번으로 끝난다(단, 하네스별 동등성은 지원 표에 명시된 만큼만).
- **안전장치가 도구 안에 같이 들어온다.** GateGuard가 `rm`·강제/경로 `git checkout`·파괴적 `find -exec` 같은 명령을 실행 전에 막고, 공급망 IOC 스캐너가 CI에서 돌며, AgentShield가 "에이전트 설정 자체"(훅·MCP 권한·비밀)를 감사한다. 12-06 글에서 정리한 MCP·스킬 보안 점검을 **설치 부품으로** 가져온 셈이다.
- **이전 글과의 차이**: 12-17 **claude-code-best-practice**는 "읽는 참고서·팁 84개"였고, 12-12 **pstack**은 Cursor 출신 스킬 팩, 12-06 글은 인기 스킬·플러그인을 모아 본 것, 12-01 **taste-skill**·12-01 디자인 스킬은 디자인 특화였다. ECC는 그보다 넓고 깊게 — **에이전트 하네스 전체(스킬·에이전트·훅·메모리·보안·여러 하네스 어댑터)를 하나의 플러그인으로 설치**하는 쪽이고, 스타 32.5만으로 셋 중 압도적으로 큰 저장소다. 다만 스킬 329개가 한꺼번에 모델에 광고된다는 점은 아래 주의점의 컨텍스트 부담과 맞물린다.

### 2-5 주의점

- **"공식 배포처에서만 설치하라"는 경고가 README 맨 위에 있다.** *"Third-party re-uploads and unofficial mirrors are not maintained or reviewed by the project and may contain malware."* README가 공식으로 꼽는 것은 GitHub `affaan-m/ECC`, npm `ecc-universal`·`ecc-agentshield`, GitHub App `ecc-tools`, 플러그인 슬러그 `ecc@ecc`, 사이트 `ecc.tools`뿐이다. 이름이 비슷한 미러·재업로드를 받지 말 것.
- **같은 하네스에 설치 경로를 두 개 겹치면 안 된다.** README: "Do not stack install methods." Claude Code 플러그인 + 전체 수동 설치, Codex sync + Codex 마켓 플러그인은 충돌해 스킬·커맨드·훅·설정이 중복될 수 있다(중복되면 `uninstall` 뒤 한 경로로 다시). 또 Claude Code 2.1+는 플러그인의 `hooks/hooks.json`을 자동으로 읽으므로 `plugin.json`에 hooks를 선언하면 "Duplicate hooks file detected" 오류가 난다 — 저장소 이슈 #29·#52·#103에서 오간 이력이 있고 회귀 테스트로 막고 있다.
- **훅·MCP·프로젝트 지침은 "실행 가능한 설정"으로 다뤄야 한다**(README Security). 훅은 셸 명령을 돌리고 MCP 서버는 자격 증명을 갖는다. 플러그인 설치 뒤 `hooks/hooks.json`을 `~/.claude/settings.json`에 손으로 복사하면 훅이 두 번 돈다. "/mcp"로 런타임에서 끄고, `ECC_DISABLED_MCPS`는 설치·동기화 필터일 뿐 실시간 토글이 아니다. 훅은 `ECC_HOOK_PROFILE`·`ECC_DISABLED_HOOKS`·`ECC_SESSION_START_CONTEXT=off` 같은 환경 변수로 조절한다(기본 standard).
- **컨텍스트 부담**: 지원 표가 "플러그인은 설치된 카탈로그를 모델에 광고하므로 컨텍스트가 중요하면 선택/수동 프로필을 쓰라"고 적는다. README의 토큰 절은 MCP를 한꺼번에 켜지 말고(프로젝트당 10개 미만·활성 도구 80개 미만), 규칙 팩을 실제 스택만 고르라고 권한다. Agent Teams는 컨텍스트 창을 여러 개 띄워 토큰을 따로 쓴다. 또 SessionStart 추가 컨텍스트 기본 상한이 8,000자다(`ECC_SESSION_START_MAX_CHARS`).
- **유료 경계와 스폰서**: 공개 소스·플러그인은 무료지만 **ECC Pro + GitHub App은 비공개 저장소용 유료 호스팅**(README 링크: Private repos from **$19/seat/mo**, 무료 설치 가능)이다. README에 CodeRabbit·Greptile·Kimi(`?aff=ecc` 제휴)·Itô Markets·SerpApi 링크가 있어, "도구 추천"처럼 보이는 문구가 제휴일 수 있다는 점을 감안해 읽어야 한다.
- **플랫폼별로 아직 깨지는 곳이 있다**(지원 표 직접 확인): macOS의 독립 GAN 셸 경로는 시스템 Bash 3.2와 호환되지 않고 점수 파싱 결함이 열려 있다(#2674). Windows 네이티브는 연속 학습 v2 옵서버 데몬과 메모리 보관소 쓰기 결함이 열려 있으며(#2489, #2626), 셸 기반 선택 기능은 Git Bash/WSL이 필요하거나 아예 없다. Antigravity는 실험적 어댑터, Cursor·OpenCode·Copilot은 부분 지원으로 Claude Code의 훅·명령 동등성이 없다.
- **AgentShield는 따로 검토한 바이너리로 돌려야 한다.** README는 "공식 npm 패키지에 실렸다는 사실만으로는 감사된 것으로 볼 수 없고, ECC가 감사된 AgentShield 버전을 고정 제공하지 않는다"고 적으며, 버전 없는 일회성 다운로드를 대체하지 말라고 한다. Slack의 "빌트인 보안 스캔"이라는 말이 자동으로 안전을 보장하지는 않는다.

---

## 3. jcode — Rust로 쓴 코딩 에이전트 하네스, 한 서버로 여러 에이전트를 병렬로

**저장소**: https://github.com/1jehuang/jcode · **사이트**: https://jcode.sh · **분류**: agent-workflows(에이전트 CLI·터미널) · **만든 곳**: Jcode (Y Combinator S26 — 저장소 배지·`ycombinator.com/companies/jcode` 링크, X `@1jehuang`)

### 3-1 무엇인가

- 저장소 설명: *"High performance coding agent harness written in Rust, built for heavy multi-agent dev workflows"*, README 첫 줄: *"High-performance coding agents. Run agents in parallel with one shared background process."* — **Claude Code·Codex처럼 터미널에서 쓰는 코딩 에이전트지만, 에이전트마다 프로세스를 새로 띄우지 않고 하나의 공유 백그라운드 서버(데몬)로 여러 세션을 돌리는 하네스**다. Rust로 쓴 네이티브 바이너리이고, 맥·리눅스·윈도(x64/ARM64 자동 선택), FreeBSD까지 릴리스 자산이 있다.
- **Swarm(핵심 차이점, README 직접 확인)**: 같은 저장소에서 에이전트를 둘 이상 띄우면 서버가 자동으로 관리한다. **에이전트 A가 에이전트 B가 이미 읽은 파일을 고치면 서버가 B에게 알려 주고**, B는 무시하거나 diff를 확인해 충돌을 막는다. 에이전트끼리 1:1 DM·서버 전체 브로드캐스트·같은 저장소 에이전트에게만 보내기가 된다. **에이전트가 스스로 스웜을 낳을 수도 있다** — 스웜 도구로 팀원 에이전트를 스폰해 메인은 조정자, 나머지는 워커가 되고, 그룹·메시지 채널·완료 상태를 서버가 관리한다(headless·headed 모두).
- **할 수 있는 것들**(README·문서 직접 확인):
  - **여러 프로바이더 OAuth**: Claude OAuth(`jcode login --provider claude`), OpenAI Codex OAuth, Gemini 네이티브 OAuth, Copilot, Azure OpenAI, OpenAI 호환 프로바이더. 이미 쓰는 Claude Code·Codex·OpenCode·pi의 자격 증명 파일을 **물어본 뒤에만** 읽고 원본은 건드리지 않는다(`OAUTH.md`; 심볼릭 링크된 외부 자격 파일은 거부).
  - **영상 입력**: 터미널에 영상 파일을 떨어뜨리거나 `jcode run --video clip.mp4 'What changes on screen?'`. GPT-6.3 Astra + OpenAI API 키면 프레임과 **오디오**까지 요청할 수 있고, ChatGPT/Codex 로그인은 타임스탬프가 붙은 프레임(오디오 없음)을 받는다(README).
  - **Self-dev 모드**: 에이전트에게 self dev 모드에 들어가라고 말하면 jcode가 **자기 소스 코드를 고치고 빌드·테스트한 뒤 자기 바이너리를 다시 로드해 작업을 이어 간다**. README: "Jcode is optimized to iterate on itself."
  - 그 밖에 인라인 이미지·LaTeX·수식 렌더, 세션 재개 메뉴, 프롬프트 캐시가 식으면 알림, `docs/HARNESS.md`의 토큰 최적화·KV 캐시·측정값. Windows·맥·리눅스 설치 스크립트, Linux x86_64 프리릴리스 채널(`jcode update --prerelease`).

### 3-2 규모·상태 (직접 확인)

| 항목 | 값 |
|---|---|
| 스타 / 포크 / 열린 이슈 / 워처 | **23,039** / 2,727 / **1,174** / 113 |
| 라이선스 | **MIT** (`LICENSE`) |
| 기여자 수 | **66명** (`contributors?anon=1`) |
| 주 언어 / 저장소 크기 | Rust · `size` 492,734 KB — 약 **481 MB** |
| 저장소 생성 | 2026-01-05 09:43 UTC · 기본 브랜치 `master` |
| 최근 커밋 / 최근 푸시 | **2026-12-20 20:58 UTC** `8bbcecc` "Clarify failed selections and the difference between live activity and a receipt" / 2026-12-20 21:01 UTC |
| 최근 커밋 (앞 6건) | 12-20 20:49~20:58 — 스웜 자식 세션의 활동 원장, 클라우드 환경 진행 동결, 네이티브 워커 생존 확인, 공유 기기 재연결 안내 |
| 최신 릴리스 | **v1.11.7** (2026-12-19 13:26 UTC, 자산 11개 — FreeBSD x86_64 / Linux aarch64·x86_64 / macOS aarch64·x86_64 / Windows aarch64·x86_64 `.exe`·`.tar.gz` / `release-provenance.json` / `SHA256SUMS`) · v1.11.6·v1.11.5·v1.11.4·v1.11.3도 **모두 12-19**(09:19~13:26 UTC) |
| 릴리스 자산 누적 다운로드 | **3,585,951회** (259개 릴리스 자산 `download_count` 합, API 집계 · `SHA256SUMS` 포함) |
| 오늘 트렌딩 | Rust 일간 목록 **1위 +180** · 전체 목록 5위 |
| 사이트 | https://jcode.sh HTTP 200 |

- **오늘의 X 반응(제3자)**: 12-20 21:42 UTC @lunkertw의 AI 라운드업이 "GitHub 今日由 kalil0321/reverse-api-engineer(+256) 與 1jehuang/jcode(+180) 領跑"라고 둘을 같이 꼽았다. jcode를 단독으로 다룬 게시물은 12-20 14:57~23:00 UTC 사이에 몰렸다 — @SyberG3("The harness is becoming the product"), @0xjayai("Rust coding agent harness, 2,710 forks"), @ohyeahx1("3.57M downloads"), @DrSurenMD("MIT, 22,913 stars"), @BlazerLiu("첫 무헤드 세션 71.3 MB, 추가 세션당 3.3 MB vs Claude Code 169 MB·Codex CLI 194 MB — README의 자체 스크립트 기준"으로 정리), @ZionL54543("한 저장소에서 두 세션을 열면 서버가 조율 — A가 B가 읽은 파일을 고치면 알림"), @imkhang("Release v1.11.7"), @yaro360("+180 stars today … YC S26").
- **숫자는 저장소 자체 벤치마크다.** README의 "RAM per additional session" 절은 **2026-12-20 자체 테스트**: 무헤드 5턴 10세션 총 **62.02 MiB**, 추가 세션당 중앙값 1.41 → **0.67 MiB**. 단, "scripted model replies와 실제 도구", "Linux에서 5회 실행의 중앙값", "최적화 빌드 두 개를 비교"라고 명시한다. 그리고 아래 "October 21, 2026 snapshot" 표만 실제 모델을 쓴 다른 도구 비교다:

| 도구 | 첫 세션 | 추가 세션당 | 비교 |
|---|---:|---:|---|
| **jcode** | 71.3 MB | ~3.3 MB | 기준 |
| OpenCode | 637.1 MB | ~5.9 MB | 1.8× |
| pi | 84.0 MB | ~79.6 MB | 24.1× |
| Claude Code | 272.9 MB | ~169.3 MB | 51.3× |
| Codex CLI | 398.6 MB | ~194.1 MB | 58.8× |

  같은 스냅샷의 "첫 입력까지" 10회 실행: jcode **19.1 ms** vs Codex CLI 905.8 ms·OpenCode 1047.9 ms·Claude Code 3512.8 ms. **전부 저장소 주장이고 이 글에서 재현하지 않았다.**

### 3-3 설치와 첫 사용

```bash
# 1) macOS & Linux
curl -fsSL https://jcode.sh/install | bash

# Windows (PowerShell — Git Bash 아님)
irm https://jcode.sh/install.ps1 | iex
jcode

# 프리릴리스(Linux x86_64, 실행 중 세션 라이브 업데이트)
curl -fsSL https://jcode.sh/install | bash -s -- --prerelease
jcode update --prerelease   # 되돌리기: jcode update --stable

# 2) 내 계정으로 로그인 (예: Claude Max / ChatGPT·Codex / Gemini)
jcode login --provider claude
#    헤드리스·SSH: --no-browser / 스크립트: --print-auth-url
jcode --provider claude run "Say hello from jcode"

# 3) 영상 입력
jcode run --video clip.mp4 'What changes on screen?'
```

- 기존에 쓰던 도구의 로그인을 감지하면 **물어본 뒤** 읽는다. macOS에서 Claude Code가 키체인(`Claude Code-credentials`)에 자격 증명을 둔 경우, 승인하면 한 번 복사해 `~/.jcode/auth.json`에 둔다(`OAUTH.md`). 지우거나 다시 로그인할 때는 `~/.jcode/` 아래 파일을 보면 된다.
- 텔레메트리: `/telemetry` 또는 `jcode telemetry disable`·`JCODE_NO_TELEMETRY=1`·`DO_NOT_TRACK=1`·`touch ~/.jcode/no_telemetry`로 끈다. 끄면 "zero network requests"(TELEMETRY.md).

### 3-4 왜 쓸 만한가

- **"에이전트를 많이 띄우면 RAM이 먼저 죽는다"는 벽을 정면으로 겨냥한다.** README·X 게시물들이 하나같이 10개 세션을 돌려도 총 62 MiB, 시간 첫 입력 19 ms를 말한다(자체 측정). 하루에 여러 작업을 병렬로 굴리길 좋아한다면 체감 차이가 가장 큰 지점이다.
- **같은 저장소의 충돌에 서버가 개입한다.** 여러 에이전트가 같은 파일을 읽고 쓰다 서로 "코드가 발 밑에서 바뀌는" 문제를 A 수정 → B 알림 → diff 확인으로 줄인다. 에이전트가 스웜으로 자기 팀원을 낳아 조정자/워커로 나뉘는 것도 흔한 "여러 CLI 창 띄우기"와 다른 부분이다.
- **에이전트가 자기 도구를 고칠 수 있다(self-dev).** 도구 자체가 자기 저장소를 수정·빌드·테스트해 바이너리를 새로 로드한다고 README가 말한다. 자기 환경에 맞게 하네스를 손보고 싶은 사용자에게 열린 문이고, 동시에 아래 주의점의 위험과 짝을 이룬다.
- **이미 쓰는 구독을 그대로 들고 온다.** Claude OAuth·OpenAI Codex OAuth·Gemini·Copilot을 지원하고 다른 CLI의 자격 증명도 "물어본 뒤 읽기"로 쓴다. 새 API 키를 사지 않고 기존 세션 권한으로 jcode를 켜 볼 수 있다.
- **이전 글과의 차이**: 12-09 **Orca**는 여러 에이전트를 worktree마다 병렬로 굴리는 GUI/IDE, 12-19 **cloudroom**은 에이전트를 클라우드 샌드박스에서 돌리고 세션을 옮기는 앱, 12-20 **caveman**은 토큰을 줄이는 프록시였다. jcode는 **터미널 안의 하네스 자체**(Rust 바이너리 + 공유 서버 + 스웜 조율)를 대체하는 쪽으로 자리가 다르다. 다만 "병렬 에이전트 오케스트레이션"은 Orca와 일부 겹친다.

### 3-5 주의점

- **기본 텔레메트리는 옵트아웃이다.** `TELEMETRY.md`(직접 확인): 설치·세션 시작/종료·인증 성공·업그레이드·크래시·피드백 이벤트와 OS·아키텍처·설치 UUID, 세션·워크플로 요약을 Cloudflare Worker(D1)로 보낸다. "Ordinary telemetry does not contain prompts, source code, model responses, or conversation transcripts"라고 적지만, 끄지 않으면 전송된다. **선택형 전체 대화 공유**(프롬프트·응답·소스 코드·도구 결과 — 비밀값은 `[REDACTED_SECRET]`으로 치환해 올리지만 "방어적 심층 방어이지 수학적 보장은 아니다")는 **별도 명시 동의**(기본 꺼짐)다. 프로바이더 OAuth 계정 이메일은 현재 기본 꺼짐이고 `/telemetry`에서 **Connected accounts를 켜야** 올라간다(정책 개정 2026-10-14). 또 **"투자자 실사용 비식별 사용량 요약"(설치별 세션·토큰·비용 추정)을 비밀유지 조건으로 잠재 투자자에게 공유할 수 있다**고 적는다 — 텔레메트리를 켜면 이 요약에 포함된다. 회사 기기·업무 계정에 깔기 전에 꺼 두는 게 안전하다.
- **다른 도구의 자격 증명을 읽는다.** jcode는 Claude Code·Codex·OpenCode·pi·Gemini CLI·Copilot의 인증 파일 경로를 스캔하고 **물어본 뒤** 읽는다. macOS 키체인에서 읽는 걸 승인하면 자격 증명이 `~/.jcode/auth.json`에 복사된다. 또 **제3자 하네스에서 Claude 구독(Claude Max) OAuth나 ChatGPT/Codex OAuth를 쓰는 것은 각 프로바이더 약관을 따로 확인**해야 한다(이 글의 권고). Symlink된 외부 인증 파일은 거부하지만, 승인한 경로는 세션마다 다시 묻지 않는다.
- **성숙도 신호가 엇갈린다.** 열린 이슈 **1,174건**·기여자 66명·"12-19 하루에 릴리스 5개(v1.11.3→v1.11.7)"·저장소 **약 481 MB**. 매일 커밋이 이어지지만 변경 속도가 빠르고, 프리릴리스는 Linux x86_64만이다. 자체 벤치마크도 "12-20 테스트는 스크립트 모델 응답으로 jcode 두 빌드만 비교"라고 스스로 한계를 적는다.
- **설치 스크립트가 `curl | bash` / `irm | iex`다.** 스크립트를 내려받아 읽고 실행하거나, 릴리스 자산(`SHA256SUMS`·`release-provenance.json` 포함)을 직접 받는 편이 안전하다. Windows 설치 파일 크기는 170 MB 안팎(`jcode-windows-x86_64.exe` 172,731,392 B, v1.11.7).
- **회사·제품 경계**: YC S26 회사의 제품이고(README 배지·YC 링크), `telemetry-worker/`가 저장소 안에 있다. MIT 소스지만 이름·브랜드·커뮤니티 운영 주체는 Jcode다. self-dev 모드는 에이전트가 **자기 바이너리를 다시 빌드**하므로, 실행 중인 세션 여러 개가 동시에 바뀐 바이너리로 이어질 수 있다는 점을 감안해야 한다.

---

## 4. reverse-api-engineer — 웹사이트가 실제로 보내는 트래픽을 HAR로 잡아 타입 있는 API 클라이언트로 뽑는 스킬·CLI

**저장소**: https://github.com/kalil0321/reverse-api-engineer · **사이트**: https://reverseapi.dev · **PyPI**: `reverse-api-engineer` 0.17.0 · **분류**: agent-workflows(백엔드·데이터 수집) · **만든 사람**: `kalil0321`

### 4-1 무엇인가

- README 첫 문장: *"Turn websites into APIs. Browse (or let an agent browse), and get a clean, typed client for the endpoints the site actually uses."* — **웹사이트와 목표("Apple 채용 공고 전부 가져와")를 주면 ① 사람이 직접 몰거나 AI 에이전트가 브라우저를 돌며 사이트가 실제로 보낸 네트워크 트래픽을 HAR로 잡고 ② 설정한 모델이 그 트래픽을 읽어 Python·JavaScript·TypeScript·Go·Java·C#·PHP·Ruby·C·PowerShell(10개 언어) 중 고른 언어의 `api_client.py`·`README.md`·`example_usage.py`를 만들어 주는 도구**다. DevTools를 열어 네트워크 탭을 뒤지고 cURL을 복사해 파라미터·헤더를 손으로 맞추는 일을 대신한다.
- **세 가지 모드**(Shift+Tab으로 전환, README):
  - `manual` — 내가 로컬 Playwright 브라우저를 직접 몰고, AI가 잡힌 트래픽에서 클라이언트를 생성. `[manual]` 추가 설치와 `playwright install chromium` 필요.
  - `agent` — AI 에이전트가 캡처를 스스로 함. 제공자 세 가지: **`chrome-mcp`(새 설정의 기본)** 내 실제 Chrome을 DevTools로 몰아(이미 로그인한 세션·쿠키 유지) Node.js 20.19+와 headed일 때 **Chrome 146+**, `chrome://inspect/#remote-debugging`의 auto-connect, 실행 시 연결 프롬프트를 누를 사람이 필요. HAR을 저장하지 않아 `engineer` 재생성이 안 된다. **`auto`** Playwright MCP로 HAR을 기록(Chrome 설정 불필요). **`agent-browser`** Vercel agent-browser CLI(없으면 `npm install -g <pin>` 또는 `npx -y <pin>`, 첫 Chromium은 `agent-browser install`).
  - `engineer` — 이전 캡처(HAR)를 다시 읽어 생성만 다시(`engineer <run_id>`). HAR이 있어야 하므로 `chrome-mcp` 외의 실행에만 쓴다.
- **생성에 쓰는 에이전트 SDK**(`~/.reverse-api/config.json`의 `sdk`): `claude`(기본, 기본 모델 `claude-sonnet-4-6`), `opencode`(무료 `opencode/big-pickle` 모델 기본, 없으면 고정 버전 `opencode-ai@1.19.6`를 npx로 내려받음), `codex`(`uv tool install "reverse-api-engineer[codex]"`, `codex login`), `cursor`, `copilot`, `hermes`. Ollama는 OpenCode를 통해 붙는다(설치된 모델 중 tool calling·64k+ 컨텍스트만 보여 주고 몰래 내려받지 않음).
- **내 코딩 에이전트에서 스킬로 부르기**: `npx skills add kalil0321/reverse-api-engineer` → Claude Code·Codex·Cursor·OpenCode 등이 CLI를 몰 줄 알게 된다(저장소 `skills/reverse-api-engineer/SKILL.md`·`references/` 직접 확인). 그다음 "get me a typed client for the job search on this careers page"처럼 말한다.
- **스크립트용 CLI**(`--json`이면 stdout은 JSON 하나, 로그는 stderr): `reverse-api-engineer agent --prompt "capture the public jobs api" --url https://example.com/jobs --json`, `list --json`, `show <run_id> --json`, `run <run_id> --file api_client.py --no-interactive --auto-install -- --org acme`. 결과는 `~/.reverse-api/runs/scripts/{run_id}/`에 영구 보관하고 `./scripts/{이름}/`에 복사한다. `RAE Desktop` 미리보기(사이트 데모)도 있다.

### 4-2 규모·상태 (직접 확인)

| 항목 | 값 |
|---|---|
| 스타 / 포크 / 열린 이슈 / 워처 | **6,426** / 660 / **16** / 28 |
| 라이선스 | **MIT** (`LICENSE`) |
| 기여자 수 | **14명** (`contributors?anon=1`) |
| 주 언어 / 저장소 크기 | Python · `size` 51,056 KB — 약 **50 MB** · 기본 브랜치 `main` |
| 저장소 생성 | 2025-12-23 14:04 UTC |
| 최근 커밋 / 최근 푸시 | **2026-12-20 21:58 UTC** `3ce0801` "Merge pull request #217 from kalil0321/fix/code-block-background" / 2026-12-20 21:58 UTC |
| 최근 커밋 (앞 6건) | 12-20 21:58 코드 블록 배경 수정(#217) · 12-20 14:29 **보안 강화(#216)** `0dc3af6` "fix(security): pin every npx package to an exact release, and run generated clients without other tools' credentials" · 12-20 14:10 CLI 분리(#215) |
| 최신 릴리스 | **v0.17.0** (2026-11-29 15:36 UTC, "Chrome on another machine, Next.js and OpenTelemetry security fixes", 자산 3개 — `.whl`·`.tar.gz`·`SHA256SUMS`) · v0.16.0 (11-15, "Codex and Hermes backends") · v0.15.0 (11-09, "Full-screen session, /resume and Claude 5.5 models") · v0.14.0 (09-23, PowerShell) |
| PyPI | `reverse-api-engineer` **0.17.0** · `requires_python >=3.11` · MIT |
| 오늘 트렌딩 | Python 일간 목록 **+256** (7위) |
| 사이트 | https://reverseapi.dev HTTP 200 |

- **오늘의 X 반응(제3자)**: 12-20 15:44 UTC @Aykutuces는 "Repo: github.com/kalil0321/reverse-api-engineer · 설치 Python 3.11+ `pip install reverse-api-engineer` · 오픈소스 MIT · Claude Code, Codex, Cursor, OpenCode와 동작"으로 소개했다. 12-20 22:03 UTC @PeiZuiYY04는 "웹사이트가 API를 안 주면, 스스로 보내는 요청을 지켜보고 클라이언트를 만들어 준다 — pip로 0.17.0 설치해 봤다"며 "진짜 트래픽(HAR)을 기록, 타입 있는 클라이언트, Python·TypeScript·Go 등 10개 언어, `api_client`·설명·예제 세 파일"을 정리했다. 12-20 23:12 UTC @musen9527은 "DevTools에서 cURL 복사하던 일을 줄여 준다, 스킬이 들어 있어 Claude Code·Cursor에서 바로 부른다"고 적었다. @lunkertw의 12/21 라운드업은 "GitHub 今日由 reverse-api-engineer(+256) 與 jcode(+180) 領跑"라고 적었다. **스타·버전·기능은 저장소·PyPI 값만 적었다.**
- **오늘 커밋이 많은 쪽이다.** 12-20 14:00~21:58 UTC 사이에 보안 강화(#216)·CLI 분리(#215)·화면 수정(#217)이 연달아 머지됐다. 안정 릴리스(0.17.0, 11-29)가 마지막이고, 12-20의 보안 강화는 아직 릴리스 노트로 나오지 않았다.

### 4-3 설치와 첫 실행

```bash
# 1) 기본 설치 (Python 3.11+) — 에이전트 모드는 npx로 뜨는 브라우저 도구를 씀(Chrome MCP/Playwright)
uv tool install reverse-api-engineer      # 또는: pip install reverse-api-engineer
reverse-api-engineer
> fetch all apple jobs from their careers page

# 2) manual 모드까지 쓸 때
uv tool install "reverse-api-engineer[manual]"
playwright install chromium

# 3) Codex를 생성 백엔드로 쓸 때 (Codex 런타임을 함께 설치)
uv tool install "reverse-api-engineer[codex]"
codex login

# 4) 내 코딩 에이전트에 스킬로 붙이기
npx skills add kalil0321/reverse-api-engineer
#    → 에이전트에게: "이 커리어 페이지의 일자리 검색 API 클라이언트를 뽑아 줘"

# 5) 스크립트로
reverse-api-engineer agent --prompt "capture the public jobs api" \
  --url https://example.com/jobs --json | jq
```

- 실행하면 브라우저가 뜨고, 흐름을 진행한 뒤 닫으면 `./scripts/<이름>/`에 `api_client.py`(또는 고른 언어)·`README.md`·`example_usage.py`가 떨어진다. 설정은 `~/.reverse-api/config.json`, 기록은 `~/.reverse-api/runs/`.
- 실패 디버깅은 `RAE_DEBUG=1`. 종료 코드는 0 성공 / 1 런타임 오류 / 2 비대화형 필수 인자 누락.

### 4-4 왜 쓸 만한가

- **"화면에 있는 데이터를 프로그램으로 가져오는 일"의 첫 시간을 줄인다.** 사이트가 공식 API를 안 주거나 문서가 없을 때, DevTools 네트워크 탭을 뒤지고 cURL을 복사해 파라미터를 맞추는 대신 **브라우저가 실제로 보낸 트래픽(HAR)을 근거로** 클라이언트와 예제·설명을 만들어 준다. 추측한 엔드포인트가 아니라 실제로 돌아간 요청을 본다.
- **코딩 에이전트와 바로 붙는다.** 저장소에 `skills/reverse-api-engineer/SKILL.md`와 참고 문서가 있고 `npx skills add`로 Claude Code·Codex·Cursor·OpenCode에 붙는다. 에이전트가 "이 페이지에서 원하는 것"을 말로 받아 CLI를 몰아 캡처·생성까지 한다. 생성 백엔드도 claude·opencode·codex·cursor·copilot·hermes를 고를 수 있어 이미 쓰는 구독을 쓴다.
- **이미 로그인한 내 Chrome 세션을 쓴다(chrome-mcp).** 쿠키·로그인 상태가 필요한 사이트에서도 내 브라우저로 캡처하고, HAR을 남기지 않는다. 반대로 HAR을 남겨 재현·재생성하고 싶으면 `auto`(Playwright MCP)로 전환한다.
- **보안을 의식한 흔적이 최근 커밋에 있다.** 12-20 `0dc3af6`은 "npx 패키지를 정확한 릴리스로 고정하고, 다른 도구의 자격 증명을 물려주지 않고 생성된 클라이언트를 실행"하도록 바꿨다. Claude Code 세션도 기본으로 내 Claude Code 설정·CLAUDE.md·훅·플러그인·MCP 서버를 싣지 않아(조직 정책은 적용) 내 개인 설정이 에이전트를 조종하지 않게 격리한다(README).
- **이전 글과의 차이**: 12-08 **Chrome DevTools MCP**는 에이전트가 브라우저를 열어 콘솔·네트워크를 보게 하는 쪽이고, 12-14 **wigolo**는 검색·수집·크롤을 내 기기에서 돌리는 MCP, 12-16 **Skill Seekers**는 공식 문서·저장소를 스킬로 굽는 쪽이었다. reverse-api-engineer는 **사이트의 실제 트래픽에서 실행 가능한 API 클라이언트 코드를 뽑는** 자리로, 같은 "웹 데이터"라도 결과물이 코드라는 점이 다르다.

### 4-5 주의점

- **생성된 코드는 로컬에서 실행된다 — 돌리기 전에 읽어라**(README Caveats: "Generated code runs locally via Claude Code, so review before executing"). 사이트가 보낸 트래픽을 근거로 LLM이 코드를 쓰는 만큼, 토큰·쿠키·헤더가 코드에 박혀 있을 수 있고 모델이 잘못된 요청을 만들 수도 있다. 저장소 키·세션이 코드에 새지 않았는지, 어떤 요청·빈도를 보내는지 확인한 뒤 돌리는 게 안전하다.
- **에이전트 백엔드는 샌드박스·승인 프롬프트 없이 돈다**(README: "Like the other backends, the agent runs without Codex's sandbox or approval prompts"). 에이전트 모드는 내 브라우저(특히 chrome-mcp는 로그인된 내 Chrome)를 몰아 사이트를 돌아다니므로, **권한이 있는 사이트·계정에서만** 쓰고 대상 사이트 이용약관·robots·개인정보 수집 범위를 먼저 확인해야 한다(이 글의 권고 — README가 법적 허용을 판단해 주지 않는다). Chrome의 자동 연결 프롬프트를 수락하는 순간 에이전트가 그 탭을 조종할 수 있다.
- **사이트의 봇 탐지가 캡처를 막을 수 있다**(README: "Sites with aggressive bot detection may block capture or require manual interaction"). 이때는 manual 모드로 내가 직접 옮겨 다니거나 다른 캡처 방식을 쓴다.
- **Claude Code 설정 격리가 곧 제약이다.** 기본으로 `CLAUDE.md`·훅·플러그인·MCP·권한 규칙을 싣지 않기 때문에(인증을 `~/.claude/settings.json`의 `apiKeyHelper`·Bedrock·Vertex·프록시 변수로 받는 경우 `claude_setting_sources`에 `["user"]` 등을 넣어야 함), 사내 프록시·Bedrock 같은 설정을 쓰는 사람은 이 값을 조정해야 한다. 격리된 세션에서는 Claude 자동 컴팩트가 켜지고(`DISABLE_AUTO_COMPACT=1`로 끔).
- **플랫폼 제약**: `cryptography` 의존성이 더 이상 **Intel macOS와 32비트 Windows를 지원하지 않는다** — Linux, Apple Silicon macOS, 64비트 Windows를 쓴다. `chrome-mcp` headed 실행은 Chrome 146+와 `chrome://inspect/#remote-debugging` 자동 연결이 필요하고, **HAR을 저장하지 않아** `engineer <run_id>`로 재생성할 수 없다. C 출력은 POSIX 툴체인(`cc`·libcurl 헤더)이, PowerShell 출력은 `pwsh` 7+(Windows PowerShell 5.1 아님)이 필요하다.
- **규모·시제**: 스타 6,426·기여자 14명·워처 28명으로 셋 중 가장 작고 오래된 저장소(2025-12-23 생성)다. 최신 안정 릴리스(0.17.0, 11-29)는 보안 강화 커밋(12-20)보다 앞서 있어, 보안 수정은 git에서 받아야 한다. `--json` 출력 스키마는 `schema_version: 1`이고 `usage`의 비용은 SDK가 보고할 때만 나온다.

---

## 5. 고르는 법

| 하고 싶은 것 | 고를 것 | 첫 행동 |
|---|---|---|
| Claude Code에 계획·TDD·리뷰·보안·메모리를 한꺼번에 깔고 싶다 | **ECC (Claude Code)** | `npx ecc-universal@2.2.3 setup` 또는 `/plugin marketplace add https://github.com/affaan-m/ECC` → `/plugin install ecc@ecc` — 한 경로만 |
| Codex에 같은 스킬 카탈로그를 붙이고 싶다 | **ECC (Codex)** | `codex plugin marketplace add affaan-m/ECC` → `codex plugin add ecc@ecc` |
| 내 에이전트 설정(훅·MCP·권한·비밀)부터 검사하고 싶다 | **AgentShield** | `ecc-agentshield`(1.6.0) 설치·검토 → `agentshield scan --path .` (ECC 밖에서는 따로) |
| 여러 에이전트를 한 저장소에서 병렬로 돌리는데 RAM·충돌이 문제다 | **jcode** | `curl -fsSL https://jcode.sh/install \| bash` → `jcode login --provider claude` → `jcode` 두 개 이상 세션, `/telemetry`에서 텔레메트리 끄기 |
| 이미 쓰는 Claude/Codex·Gemini 구독으로 다른 하네스를 켜 보고 싶다 | **jcode** | `jcode login` — 기존 자격 증명을 읽을지 물어본다(약관 확인) |
| 공식 API가 없는 사이트에서 데이터를 코드로 가져오고 싶다 | **reverse-api-engineer** | `uv tool install reverse-api-engineer` → `reverse-api-engineer` → 마누얼/에이전트 모드로 캡처 → 생성 코드 읽고 실행 |
| 그 일을 Claude Code·Codex에게 말로 시키고 싶다 | **reverse-api-engineer 스킬** | `npx skills add kalil0321/reverse-api-engineer` → "이 페이지의 …API 클라이언트 뽑아 줘" |
| 에이전트가 쓰는 토큰을 줄이고 싶다 | (지난 글) **caveman** · **Context Mode** · **TokenEconomizer** | 12-20·12-10·12-15 글 참고 — ECC의 `strategic-compact` 스킬과 겹치는 부분은 한쪽만 |
| 이미 쓰는 에이전트·메모리 도구가 여럿이다 | 겹침 점검 | 12-18 magpie(게이트웨이)·claude-mem(세션 메모리)·12-09 Orca(병렬 IDE)와 자리를 비교 |

- **진입 난이도 순**: reverse-api-engineer(설치 한 줄 → 앱 안에서 실행, 에이전트 모드는 CLI가 알아서) → jcode(설치 한 줄 → 로그인 → 터미널) → ECC(플러그인 설치 자체는 한 줄이지만, 훅·규칙 팩·하네스별 지원 차이·컨텍스트 예산을 이해해야 함).
- **"오늘 바로 값어치가 나오는 것"은 reverse-api-engineer**다. 가져오고 싶은 페이지 하나만 있어도 첫 실행부터 클라이언트·예제·설명이 나온다. 다만 생성 코드 검토와 대상 사이트 권한 확인은 필수다.
- **"평소 쓰는 도구를 바꾸는" 쪽은 jcode**, **"평소 쓰는 도구에 시스템을 얹는" 쪽은 ECC**다. 둘은 자리가 겹치지 않아 같이 쓸 수도 있다(jcode로 돌리면서, Claude Code에는 ECC를 깔고). 다만 둘 다 텔레메트리·훅 자동 실행·컨텍스트 부담이 있으므로 회사 업무 환경에 붙이기 전에 먼저 확인할 것.
- **셋을 같이 쓰는 그림**: reverse-api-engineer로 사이트의 API 클라이언트를 뽑고 → 그 결과를 jcode 세션 여러 개로 병렬 검증·리팩터하고 → 그 작업 절차와 규칙을 ECC의 스킬·훅·TDD 워크플로로 남긴다. 셋 다 "판단을 대신하지 않고, 판단에 필요한 재료·경계·검수 기준을 붙여 주는" 쪽이다.

---

## 6. 오늘 함께 떠 있었지만 뺀 것

- **이미 다룬 저장소가 오늘 트렌딩 상단을 채웠다**: **Leonxlnx/cinetic**(TS 6,792, 전체·TS +1,368 — 어제 12-20 글)·**fastrepl/anarlog**(Rust 11,735, +532 — 어제 글)·**google/GNM**(Python 4,152, 전체·Python 1위 +1,241, Apache-2.0, Python `size` 380,074 KB — 어제 글에서 "3D 자리 겹침"으로 뺀 후보; 12-17 공개 GNM Prediction 포함)·**HiveForensics-AI/knolo-core**(JS 777, +326 — 어제 글에서 뺀 후보)·**ag-ui-protocol/ag-ui**(TS 23,317, +91 — 어제 글에서 뺀 후보)·**sickn33/agentic-awesome-skills**(Python 52,735, +613 — 어제 글에서 뺀 후보)·**antirez/ds4**(C 25,040, +202 — 어제 글에서 뺀 후보)·**immich-app/immich**(TS 122,933, +684 — 어제 글에서 뺀 것)·**westpoint-io/mimik**(TS 2,793, +99 — 어제 글)·**pascalorg/editor**(TS 26,505, +36 — 어제 글)·**Javis603/token-monitor**(JS 4,798, +44 — 어제 글에서 뺀 후보)·**betterleaks/betterleaks**(Go 3,610, +41 — 12-06·12-20 글)·**0x4m4/hexstrike-ai**(Python 16,146, +632 — 12-20 글에서 뺀 것)·**google-gemini/gemini-skills**(Python 7,433, +564 — 12-18 글)·**NVIDIA/physicsnemo**(Python 4,314, +326 — 12-20 글 언급)·**ardia-browser/ardia**(Rust 5,116, +177 — 12-20 글에서 "그 밖에"로 뺀 것)·**thedotmack/claude-mem**(TS 123,604, +146, Apache-2.0, 12-20 23:11 UTC 푸시 — 12-05·12-06 글에 이미 이름이 나온 세션 간 메모리 도구).
- **google-research/harness2** — Apache-2.0, **스타 30,870**·포크 3,076·열린 이슈 232·워처 137, Python, `size` 7,254 KB, 2026-10-06 생성, **최근 푸시 2026-11-02 02:17 UTC**(약 7주 멈춤), 오늘 Python 목록 **+357**, 사이트 harness2.github.io·논문 arXiv 2610.14224. **"Harness²: Recursive Agent Harnessing for an Open World"** — 시스템 프롬프트·가드레일·메모리·도구 지침·서브에이전트·스킬·스크립트·플러그인 8개 구성 요소를 편집해 과제마다 **제안–탐침–조합(Propose–Probe–Compose)** 으로 실행 하네스를 고치고, 그 교훈을 다음 과제용 "개선 하네스"에 쌓는 **연구 프레임워크**. 설치가 Linux·Python 3.12·uv 전용이고 모델 벤치마크는 Google Cloud CLI(Vertex AI)가 필요하며, 데모만 자격 증명 없이 돈다. **뺀 이유**: 연구 코드(마지막 푸시 11-02)이고 "하네스 최적화"라는 자리가 ECC와 겹치며, 1인 개발자가 바로 깔아 쓰는 도구가 아니다.
- **SnailSploit/Claude-Red** — MIT, **스타 12,932**·포크 1,840·열린 이슈 50·워처 94, Python, `size` 1,614 KB, 2026-03-04 생성, **최근 푸시 2026-11-17 14:13 UTC**, 오늘 Python 목록 **+191**. README 배지 기준 **78개 스킬·23개 범주**(SQLi부터 셸코드·EDR 우회·ADCS·와이어리스·클라우드·공급망·소셜 엔지니어링까지)의 **공격 보안 `SKILL.md` 모음**으로, `~/.claude/skills/claude-red`에 clone하면 대화 트리거에 따라 필요한 스킬만 로드된다고 한다. **뺀 이유**: 보안 자리는 12-13 ARTEX·12-16 Decepticon·12-02 Claude-BugHunter·12-01 Cloudflare security-audit이 이미 들어가 있고, 공격용 스킬을 그대로 깔기 전에는 별도 검토가 필요한 위험한 묶음이며, 11-17 이후 커밋이 없다.
- **debpalash/VoiceStudio** — **AGPL-3.0**, **스타 131,422**·포크 14,808·열린 이슈 70·워처 435, Python, `size` 240,561 KB(약 235 MB), 2026-04-09 생성, **12-20 16:29 UTC 푸시**, 오늘 Python 목록 **+656**, 사이트 voicestudio.sh. **"완전 로컬 오픈소스 ElevenLabs 대안"** — 음성 복제·음성 디자인·영상 더빙·받아쓰기·전사·오디오북 제작을 646개 언어로(README). 12-16 글에서 "함께 떠 있던" 목록에 이름만 올렸던 것. **뺀 이유**: Claude Code·Codex 스킬·MCP·개발 생산성 자리가 아니라 미디어(음성) 도구이고, AGPL-3.0이며, 12-16 글에서 이미 언급됐다.
- **tashfeenahmed/freellmapi** — MIT, **스타 67,515**·포크 10,259·열린 이슈 75·워처 417, TypeScript, `size` 34,659 KB, 2026-04-21 생성, **12-20 09:31 UTC 푸시**, 오늘 TS 목록 **+354**, 사이트 freellmapi.co(HTTP 200). "10.1 billion tokens per month · 87 free LLM providers · 1,313 free model endpoints"를 **OpenAI 호환 `/v1` 엔드포인트 하나**로 묶고 라우팅·폴오버·키 암호화·무료 한도 추적을 한다. 데스크톱 앱·Docker·모바일 앱이 있고, 라이브 카탈로그는 **프리미엄 $19/년**. **뺀 이유**: "여러 LLM을 로컬 게이트웨이 하나로"라는 자리가 12-18 **magpie**와 겹치고, 무료 티어 약관을 대신 지켜 주는 도구가 아니라 사용자가 각 제공자 약관을 확인해야 한다.
- **openhackai/OpenHack** — AGPL-3.0, **스타 2,892**·포크 537·열린 이슈 55, TypeScript, `size` 12,634 KB, 2026-05-23 생성, 12-20 22:42 UTC 푸시, 오늘 TS 목록 **+512**. "The #1 Open Source Pentest Harness" — 자율 펜테스트 하네스. **뺀 이유**: Claude-Red·ARTEX·Decepticon과 같은 공격 보안 자리.
- **zzet/gortex** — Apache-2.0, **스타 2,992**·포크 357·열린 이슈 **307**, Go, `size` 91,717 KB, 2026-04-06 생성, 12-20 20:04 UTC 푸시, 오늘 Go 목록 **+12**. "AI 코딩 에이전트용 코드 그래프 — 서명된 바이너리 하나, 로컬 데몬 하나가 Claude Code·Codex·Cursor 등 21개 에이전트에 한꺼번에 응답, grep+read 대비 27~94배 토큰 절감(저장소 주장), 258개 언어, MCP+CLI, 100% 로컬". **뺀 이유**: "에이전트 토큰 절감" 자리가 12-20 caveman·Context Mode와 겹치고, 열린 이슈가 307건이다.
- **PrimeIntellect-ai/prime-agent** — **스타 23,244**·포크 2,547·열린 이슈 129, Rust, `size` 137,530 KB, 라이선스 `NOASSERTION`(SPDX 판별 불가), 2026-05-08 생성, **12-20 22:40 UTC 푸시**, 오늘 Rust 목록 **+44**. "자기 개선 RLM 에이전트 for coding workflows & long-running autonomous tasks". **뺀 이유**: Rust 트렌딩은 jcode로 갔고, 라이선스가 명확히 판별되지 않으며, 초기 연구 에이전트 쪽.
- **google-gemini/gemini-api-cli** — Apache-2.0, **스타 5,521**·포크 398·열린 이슈 69, Go, `size` 3,439 KB, 2026-04-29 생성, 12-18 19:11 UTC 푸시, 오늘 Go 목록 **+129**. "(실험적) Gemini API CLI". **뺀 이유**: 12-18 글의 gemini-skills와 같은 Gemini 자리이고 실험적 CLI다.
- **Armur-Ai/Pentest-Swarm-AI** — AGPL-3.0, 스타 3,768, Go, 12-16 푸시, 오늘 Go 목록 +23 — 자율 AI 펜테스터(XBOW 오픈소스 대안). **strelov1/freehire** — MIT, 스타 4,074, Go, 12-20 18:45 UTC 푸시 — 기업 커리어 보드 크롤러·API·MCP·웹앱·확장으로 만든 구직 검색 엔진. **mistralai/mistral-vibe** — Apache-2.0, 스타 5,684, Python — Mistral의 최소 CLI 코딩 에이전트(열린 이슈 438). **yikart/AiToEarn**(TS 30,640, +164)·**AienTech/dossier**(TS 6,224, +48 — 셀프호스트 구직·이력서)·**CodebuffAI/freebuff**(TS 14,973, +49)·**supermemoryai/supermemory**(TS 32,268, +13 — MIT, 메모리 엔진)·**cline/cline**·**assistant-ui/assistant-ui**·**TauricResearch/TradingAgents**·**HKUDS/Vibe-Trading**·**livekit/agents** — 저장소·README를 직접 열지 않았거나 자리가 달라 뺀 것.
- **그 밖에 오늘 목록에 있던 것**(직접 열지 않은 것): **ZigZagBoi1/V14.00-v14.23-Research**(PS5 커널 연구, Assembly +42), **maillab/cloud-mail**(JS 17,125, +40), **helloyanis/age-verification-bypass**(JS 1,827, +31), **shy3130/tick-stock-panel**(Python 9,232, +66), **NVIDIA/physicsnemo**(+326, 기존), **cockroachdb/cockroach**·**ollama/ollama**·**milvus-io/milvus**·**SagerNet/sing-box**·**navidrome/navidrome**·**gohugoio/hugo**·**oven-sh/bun**·**cube-js/cube**·**pytest-dev/pytest** 같은 대형 프로젝트.

---

## 7. 참고 링크

- ECC: https://github.com/affaan-m/ECC · https://ecc.tools · https://ecc.tools/pricing · https://github.com/apps/ecc-tools · https://github.com/affaan-m/agentshield · https://www.npmjs.com/package/ecc-universal · https://www.npmjs.com/package/ecc-agentshield · 릴리스 https://github.com/affaan-m/ECC/releases/tag/v2.2.3 · `README.md` · `plugin.json` · `.claude-plugin/marketplace.json` · `.codex-plugin/` · `SECURITY.md` · `docs/token-optimization.md` · `the-shortform-guide.md` · `the-security-guide.md` · `rules/README.md`
- ECC X: @TheTailor__(https://x.com/TheTailor__/status/2134785843890139190) · 작성자 @affaanmustafa(https://x.com/affaanmustafa)
- jcode: https://github.com/1jehuang/jcode · https://jcode.sh · https://jcode.sh/docs · https://ycombinator.com/companies/jcode · 릴리스 https://github.com/1jehuang/jcode/releases/tag/v1.11.7 · `README.md` · `TELEMETRY.md` · `OAUTH.md` · `docs/HARNESS.md` · `docs/UPDATE_CHANNELS.md` · `docs/WINDOWS.md` · `docs/VIDEO_INPUT.md` · `docs/benchmarks/session-pss-2026-12-20.md` · `scripts/bench_headless_memory.py` · `telemetry-worker/`
- jcode X: @SyberG3(https://x.com/SyberG3/status/2134664368507998618) · @0xjayai(https://x.com/0xjayai/status/2134669659953901779) · @ohyeahx1(https://x.com/ohyeahx1/status/2134676258063880200) · @DrSurenMD(https://x.com/DrSurenMD/status/2134683836030054743) · @BlazerLiu(https://x.com/BlazerLiu/status/2134704787052433799) · @ZionL54543(https://x.com/ZionL54543/status/2134734833121382806) · @imkhang(https://x.com/imkhang/status/2134763764331565230) · @yaro360(https://x.com/yaro360/status/2134786133603103088) · @1jehuang(https://x.com/1jehuang)
- reverse-api-engineer: https://github.com/kalil0321/reverse-api-engineer · https://reverseapi.dev · https://pypi.org/project/reverse-api-engineer/ · 릴리스 https://github.com/kalil0321/reverse-api-engineer/releases/tag/v0.17.0 · `README.md` · `skills/reverse-api-engineer/SKILL.md` · `CHANGELOG.md` · 커밋 `0dc3af6`(보안 강화)·`c1432b4`(CLI 분리)
- reverse-api-engineer X: @Aykutuces(https://x.com/Aykutuces/status/2134676269103247784) · @PeiZuiYY04(https://x.com/PeiZuiYY04/status/2134771749518758386) · @musen9527(https://x.com/musen9527/status/2134789188965023920) · @lunkertw(https://x.com/lunkertw/status/2134789601428734343)
- 6절 참고: google-research/harness2 https://github.com/google-research/harness2(https://harness2.github.io) · SnailSploit/Claude-Red https://github.com/SnailSploit/Claude-Red · debpalash/VoiceStudio https://github.com/debpalash/VoiceStudio(https://voicestudio.sh) · tashfeenahmed/freellmapi https://github.com/tashfeenahmed/freellmapi(https://freellmapi.co) · openhackai/OpenHack https://github.com/openhackai/OpenHack · zzet/gortex https://github.com/zzet/gortex · PrimeIntellect-ai/prime-agent https://github.com/PrimeIntellect-ai/prime-agent · google-gemini/gemini-api-cli https://github.com/google-gemini/gemini-api-cli · Armur-Ai/Pentest-Swarm-AI https://github.com/Armur-Ai/Pentest-Swarm-AI · strelov1/freehire https://github.com/strelov1/freehire · mistralai/mistral-vibe https://github.com/mistralai/mistral-vibe · thedotmack/claude-mem https://github.com/thedotmack/claude-mem · supermemoryai/supermemory https://github.com/supermemoryai/supermemory
- 같은 주제의 지난 글: 12-20 caveman·Pascal Editor·Mimik · 12-19 cinetic·cloudroom·anarlog · 12-18 gemini-skills·magpie·Humanoit · 12-17 claude-code-best-practice·explainer-video·Physika · 12-16 Skill Seekers·Decepticon·Horizon · 12-15 TokenEconomizer·blender-skills·youtube-agent-skill · 12-14 claude-animated-shorts·wigolo·llmfit · 12-13 Concat·ARTEX·pixelcore · 12-12 Ponytail·Cloudflare security-audit·GenOffice · 12-11 tear·Hindsight·threejs-game-skills · 12-10 Context Mode·awesome-design-md·ffmpeg-skill · 12-09 Orca·oMLX·last30days · 12-08 AutoClip·Chrome DevTools MCP·Archify · 12-07 fframes·Forma·OpenUI · 12-06 Claude Code·Codex 인기 스킬·플러그인 · 12-01 Leonxlnx/taste-skill
