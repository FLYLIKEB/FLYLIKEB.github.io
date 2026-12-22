---
image: "https://flylikeb.github.io/archive/assets/covers/agent-workflows.webp"
title: "리뷰는 결정론이 먼저 훑고 · 브라우저는 에이전트 방을 나눠 쓰고 · 에이전트 하네스는 최소 코어로 조립한다 — open-code-review · ego-lite · Pi (2026-12-23)"
archive_category: agent-workflows
date: 2026-12-23
summary: "알리바바가 내부 AI 코드 리뷰에 쓰던 것을 Apache-2.0으로 공개한 alibaba/open-code-review(스타 59,969, 오늘 Go 트렌딩 1위·전체 9위 +55, v1.15.0 12-22, 릴리스 170개 — 파일 선택·묶음·규칙 매칭·위치 재조정은 결정론 코드가, 판단은 LLM 에이전트가 맡는 하이브리드, 언어·파일 유형 규칙 문서 70개+default, 내장 룰 NPE·스레드 안전·XSS·SQL 인젝션, native(자체 모델 설정)와 delegation(내 Claude Code·Codex 모델 재사용) 두 모드 — diff가 설정한 모델로 HTTPS 전송되고 리뷰는 보증이 아님), 사람과 에이전트가 Spaces로 나눠 쓰는 Chromium 브라우저 citrolabs/ego-lite(리포 콘텐츠만 MIT·앱은 별도 무료 배포, 스타 29,314, 오늘 JS 트렌딩 +233, v2.3.0 12-08 — 에이전트별 격리 Space, 실제 로그인·쿠키·탭에 ego-browser로 접근, snapshot·fill·click·wait·navigate·capture를 JS 함수로 호출, macOS·Windows만·Linux 로드맵 — macOS 설치 스크립트가 격리 속성 제거, 402 open issues·기여자 16명), 서브에이전트·플랜 모드를 일부러 빼고 확장·스킬·패키지로 조립하는 최소 에이전트 하네스 earendil-works/pi(MIT, 스타 128,505, 오늘 TS 트렌딩 +310·전체 16위, v1.11.0 12-21 — pi-ai 통합 LLM API·pi-agent-core·pi-durable·pi-tui 등 패키지 12개, print/JSON·RPC·TypeScript SDK, 12-22 Pi Roam 알파 공개 — 내장 권한·샌드박스 없이 실행 사용자 권한으로 돌고 신규 기여자 이슈·PR은 자동 닫힘) — 2026-12-23 08:20~08:43 KST에 저장소·라이선스·스타·릴리스·설치·주의점을 직접 확인했다. 오늘 함께 떠 있던 OP Studio·Bob 등은 6절에 근거와 뺀 이유를 적었다."
tags: ["alibaba", "open-code-review", "OpenCodeReview", "ocr", "코드 리뷰", "AI 코드 리뷰", "결정론적 파이프라인", "Agent Skills", "Claude Code", "Codex", "Cursor", "GitHub Actions", "CI", "AACR-Bench", "Apache-2.0", "citrolabs", "ego-lite", "ego-browser", "브라우저 자동화", "browser automation", "Chromium", "에이전트 브라우저", "MIT", "earendil-works", "pi", "pi-ai", "pi-coding-agent", "pi-tui", "Pi Roam", "agent harness", "TypeScript SDK", "RPC", "TUI", "터미널", "오픈소스"]
---

# 리뷰는 결정론이 먼저 훑고 · 브라우저는 에이전트 방을 나눠 쓰고 · 에이전트 하네스는 최소 코어로 조립한다 — open-code-review · ego-lite · Pi (2026-12-23)

- **무엇을 정리했나**: 2026-12-22~23 GitHub 트렌딩과 X에서 새로 당겨진 것 중, (1) **알리바바가 내부에서 쓰던 AI 코드 리뷰를 오픈소스로 내놓은 CLI**(`alibaba/open-code-review`, 명령 이름 `ocr`) — 파일 선택·묶음·규칙 매칭·댓글 위치 보정은 결정론 코드가, 판단과 코드베이스 탐색은 LLM 에이전트가 맡는 하이브리드 리뷰어, (2) **사람과 에이전트가 각자의 공간(Spaces)에서 같이 쓰는 브라우저**(`citrolabs/ego-lite`) — 에이전트는 자기 Space에서 내 실제 로그인·쿠키로 작업하고, 내 탭은 건드리지 않음, (3) **서브에이전트·플랜 모드를 일부러 빼고 확장·스킬·패키지·SDK로 조립하는 최소 에이전트 하네스 `Pi`**(`earendil-works/pi`)와 같은 날 공개된 **Pi Roam 알파**(공유 워크스페이스) — 자리가 서로 겹치지 않는 셋을 골랐다.
- **확인 시각**: 2026-12-23 08:20~08:43 (KST) = 2026-12-22 23:20~23:43 (UTC). 스타·포크·워처·열린 이슈·열린 PR·구독(워처)·라이선스·생성일·최근 푸시·최근 커밋·릴리스·태그·기여자 수·저장소 크기는 이 시각 `gh api`로 직접 읽은 값이고, 트렌딩 항목·'오늘' 증가분은 같은 시각 `github.com/trending`의 전체·TypeScript·Python·Rust·Go·JavaScript·HTML 일간 목록에서 읽었다. 기능·설치·주의점은 세 저장소의 README와 `LICENSE`·`SECURITY.md`·`ASSURANCE_CASE.md`·`package.json`·문서 트리·릴리스 노트를 직접 열어 확인했고, npm 레지스트리 메타데이터와 공식 문서 URL의 HTTP 상태도 같은 시각 확인했다.
- **표기**: **저장소 주장**은 README·문서·릴리스 노트·공식 사이트에 적힌 값, **제3자**는 다른 사람이 써서 남긴 X 게시물, **직접 확인**은 이 글에서 API·저장소 파일로 확인한 값이다. 벤치마크·비용 절감 수치는 전부 **만든 쪽이 밝힌 값**이며 이 글에서 재현한 것이 아니다.
- **X 검색은 이번 실행에서도 정상 동작했다**(`xsearch`, 12-20~24 창). X는 후보를 찾고 반응을 보는 데만 썼고, 숫자·라이선스는 전부 저장소에서 다시 읽었다. X에서 본 비공식 수치(펀딩, 타사 비교 토큰 수 등)는 제3자로 표시했다.
- **중복 제외**: 이미 정리한 것은 뺐다 — 오늘 트렌딩 상단에 다시 올라온 **NVIDIA/NOCA**(전체 1위 +2,494, 어제 12-22 글)·**google/GNM**(전체 2위 +2,300, 12-20 글에서 뺀 후보)·**Leonxlnx/cinetic**(전체 19위 +1,932, 12-19 글)·**openhackai/OpenHack**(+1,088, 12-20 후보)·**NVIDIA/garak**(+1,024, 12-06 글)·**MengTo/Skills**(+918, 어제 글)·**HKUDS/Vibe-Trading**(+829, 12-22 후보)·**fastrepl/anarlog**(+803, 12-19 글)·**deepseek-ai/3FS**(+568)·**google-research/harness2**(+516, 12-21 후보)·**kalil0321/reverse-api-engineer**(+457, 12-21 글)·**nextlevelbuilder/ui-ux-pro-max-skill**(+415, 12-01 글)·**1jehuang/jcode**(+336, 12-21 글)·**Jakubantalik/transitions.dev**(+298, 12-22 6절)·**colbymchenry/codegraph**(TS +200, 12-05 글)·**can1357/oh-my-pi**(TS +136, 12-12 언급)·**stablyai/orca**(TS 1위 +2,978, 12-09 글)·**affaan-m/ECC**(JS +666, 12-21 글)·**cathrynlavery/diagram-design**(HTML +215, 기존 아카이브)·**pbakaus/impeccable**(Rust +482, 기존 아카이브)·**pascalorg/editor**(TS +97, 12-20 글)·**BaaRai/ARTEX**(Go +1,064, 12-13 글)·**HiveForensics-AI/knolo-core**(JS +266, 12-20 후보)·**ardia-browser/ardia**(Rust +296, 12-20 후보)·**thedotmack/claude-mem**(기존 아카이브). 12-10 글(ELv2 플러그인)에서 다룬 **context-mode**는 오늘 X(@DailyAIObserver 12-22 22:45 UTC)에서 「트렌딩 1위·하루 +1,059·약 40K 별」로 다시 소개됐지만 이미 다룬 도구라 뺐다(이 시각 `github.com/trending` 일간 목록에는 보이지 않았다).
- **성격**: 순위나 통계가 아니다. 24~48시간 안에 확인된 것 중 성격이 겹치지 않는 셋을 골라, "무엇을 대체하고, 어떻게 깔고, 어디서 깨지는지"만 적었다.

---

## 1. 한 줄 결론

- 셋은 서로 다른 자리에 놓인다. **open-code-review는 에이전트에게 '코드 리뷰'라는 전용 일터를 주는 자리**(Git diff를 받아 파일을 고르고·묶고·규칙을 붙이는 일은 코드가 결정적으로 하고, 그 안에서 LLM 에이전트가 파일을 읽고 저장소를 검색해 라인 단위 댓글을 냄; `ocr scan`으로 diff 없는 파일 통째 감사도 함), **ego-lite는 에이전트에게 '내 로그인이 살아 있는 브라우저'의 한 방을 내주는 자리**(브라우저 안의 격리된 Space에서 에이전트가 JS 함수 `snapshot`·`fill`·`click`·`wait`·`navigate`·`capture`를 조합해 일하고, 나는 내 탭에서 계속 씀), **Pi는 에이전트의 '몸통'을 최소 코어로 조립하는 자리**(확장·스킬·프롬프트 템플릿·테마·패키지, 통합 LLM API `pi-ai`, 에이전트 런타임, TUI 라이브러리, 세션·작업·문서를 버티게 하는 `pi-durable`, print/JSON·RPC·TypeScript SDK, 그리고 12-22 공개한 공유 워크스페이스 Pi Roam 알파).
- **라이선스**: open-code-review는 **Apache-2.0**(© 2026 Alibaba), ego-lite는 **리포 콘텐츠가 MIT**(© 2026 CitroLabs — README가 "The ego lite browser is a separate, free download"라고 못 박는다. 브라우저 앱 자체는 이 저장소 소스가 아니다), Pi는 **MIT**(© 2026 Earendil Inc.). 셋 다 OSI 승인 라이선스지만 ego-lite만 "앱 본체는 별도 배포"라는 층이 하나 더 있다.
- **"값을 치르는 자리"가 셋 다 다르다.** open-code-review는 **도구는 무료**이고, native 모드에서는 내가 설정한 모델 프로바이더(Anthropic·OpenAI·Gemini·Qwen·DeepSeek·Kimi·Z.ai·MiniMax·Mistral·xAI 또는 호환 엔드포인트)의 API 요금이 들거나 사내 모델 서버를 쓴다 — API 키 없이 existing Claude Code·Codex 구독/모델로 돌리는 **delegation 모드**도 있다. ego-lite는 **브라우저 앱도 무료**이고(계정·클라우드 없음, 브라우징 데이터는 내 기기에 남는다고 README가 적음) 모델 비용은 에이전트 쪽(내 Claude Code·Codex 등)에서 나온다. Pi는 **도구·SDK는 MIT 무료**이고 모델은 `/login`으로 구독을 붙이거나 API 키를 넣어 쓰며, **Radius는 선택 과금 서비스**(Pi Roam의 원격 연결 "Roaming on Radius" 포함)이고 직접 인프라로 셀프호스트해도 된다고 적는다.
- **"오늘 뜬 것"의 근거가 셋 다 다르다.** open-code-review는 오늘 **Go 일간 목록 1위·전체 9위에 +55**로 보이고, X에서는 12-21 01:07 UTC~12-22 21:50 UTC에 @ddny09·@tsai_stone·@Ylj158852·@joaomaiadev·@0xLorne94·@ZionL54543·@villca_villegas가 중국어·영어로 연달아 정리했다. ego-lite는 오늘 **JavaScript 목록 9번째에 +233**, X에서는 12-21 01:34~12-22 08:21 UTC에 @ego_lite(보안 업데이트)·@anudeepadi(메인 브라우저 전환 후기)·@beautysheep1·@marktopper가 다뤘다. Pi는 오늘 **TypeScript 목록 2번째·전체 16번째에 +310**이고, 12-22 19:35~23:21 UTC 사이 Pi Roam 알파 공개와 함께 @badlogicgames(저자)·@Tyr_Nippon·@__su888·@YosemiteRangerX·@mauroziuxSV·@samwhoo·@AIWire_sh·@ContextWindow·@ahmedelgabri·@csshsh·@DanielGri 등이 몰렸다.
- **"오늘 바로 해 볼 수 있는 것"은 open-code-review**다. 새 API 키 없이 **delegation 모드**로 지금 쓰는 Claude Code·Codex·Cursor에 스킬만 붙여(`npx skills add alibaba/open-code-review`) 내 diff를 파이프라인(파일 선택·규칙 해석·커버리지 요구·구조화 보고)에 태워 리뷰하게 할 수 있다. ego-lite는 앱을 깔고 Chrome 데이터 이전을 한 번 고르면 `ego-browser`로 끝나지만 macOS·Windows만이고, Pi는 `curl -fsSL https://pi.dev/install.sh | sh`(또는 npm) 뒤 `/login`으로 구독을 붙이면 첫 대화를 띄울 수 있다.
- **유지보수 온도**: open-code-review는 2026-05-18 생성, **기여자 252명·릴리스 170개**(v1.0.0 05-21 → **v1.15.0 12-22**), **최근 커밋 12-22 11:30 UTC** `b4f617a` "perf(review): reassess evidence after three code search rounds (#2398)", 열린 이슈 98·열린 PR 217. ego-lite는 2026-04-16 생성, **기여자 16명**, 최근 main 커밋 **12-19 10:56 UTC** `2240a0a`(README의 X 링크 수정 — 최근 커밋 상당수가 문서), 최신 정식 릴리스 **v2.3.0(12-08)**, 2.3.1은 **베타 태그 2.3.1-beta.8**까지, 푸시 12-22 16:34 UTC, 열린 이슈 402·열린 PR 28. Pi는 2025-08-09 생성, **기여자 324명**, **최근 커밋 12-22 21:48 UTC** `a187d38` "fix(env): start the daemon, ssh and ssh-keygen without a console window on Windows (#13537)", 최신 릴리스 **v1.11.0(12-21 22:24 UTC)**(12-03 v1.8.0 이후 3주에 4번), 열린 이슈 281·열린 PR 55.

| | alibaba/open-code-review | citrolabs/ego-lite | earendil-works/pi |
|---|---|---|---|
| 하는 일 | Git diff를 읽어 라인 단위 리뷰를 내는 AI 코드 리뷰 CLI(결정론 파이프라인 + LLM 에이전트 하이브리드) | 사람과 에이전트가 Spaces로 나눠 쓰는 에이전트용 Chromium 브라우저 | 최소·확장형 에이전트 하네스 + TypeScript SDK·TUI·통합 LLM API + Pi Roam 알파 |
| 형태 | Go CLI `ocr`(npm 래퍼) + 스킬 2종 + 에이전트 플러그인(Claude Code·Codex·Cursor·Antigravity·Kimi Code·OpenCode) + CI 통합 | 데스크톱 브라우저 앱(macOS·Windows) + `ego-browser` 스킬·CLI | TypeScript 모노레포(CLI `pi`, 패키지 12개, 앱 5개 — p2·p2-mac·roam·roam-mac·roam-windows) |
| 스타 (12-23 08:2x KST) | **59,969** | **29,314** | **128,505** |
| 포크 / 워처 | 4,651 / 168 | 1,664 / 65 | 16,713 / 361 |
| 라이선스 | **Apache-2.0** | **리포 콘텐츠 MIT**(브라우저 앱은 별도 무료 배포) | **MIT** |
| 저장소 생성 | 2026-05-18 | 2026-04-16 | 2025-08-09 |
| 최근 커밋 (UTC) | 2026-12-22 11:30 `b4f617a` | 2026-12-19 10:56 `2240a0a` | 2026-12-22 21:48 `a187d38` |
| 최신 릴리스 | **v1.15.0** (12-22) · 릴리스 170개 | **v2.3.0** (12-08) · 베타 태그 2.3.1-beta.8 | **v1.11.0** (12-21) |
| 오늘 트렌딩 | Go **1위** · 전체 9위 **+55** | JavaScript **9위** **+233** | TypeScript **2위** · 전체 16위 **+310** |
| 요구 사항 | Git >= 2.41, npm 래퍼 Node >=14, 모델 프로바이더(native) 또는 호스트 에이전트(delegation) | macOS 또는 Windows(x64) + 사용자의 브라우저 데이터 | Node >= 22.19 (CLI), Pi Roam 서버는 Node >= 26.15.1, 모델 구독/키 |
| 한 줄 위험 | diff가 설정한 모델로 HTTPS 전송됨, "리뷰어이지 보증이 아니다" | 에이전트에 실제 로그인·쿠키를 열어 줌, 앱은 비오픈소스·설치 스크립트가 macOS 격리 속성 제거 | 내장 권한·샌드박스 없음(실행 사용자 권한), 신규 기여자 이슈·PR 자동 닫힘 |

---

## 2. alibaba/open-code-review — 결정론 파이프라인이 파일을 고르고, 에이전트가 라인을 짚는다

**저장소**: https://github.com/alibaba/open-code-review · **사이트**: https://open-codereview.ai · **npm**: `@alibaba-group/open-code-review` 1.15.0 · **분류**: agent-workflows(코드 리뷰·CI) · **만든 곳**: Alibaba (Apache-2.0)

### 2-1 무엇인가

- README 첫 단락: *"Open Code Review is an AI-powered code review CLI tool. It originated as Alibaba Group's internal official AI code review assistant — over the past two years, it has served tens of thousands of developers and identified millions of code defects."* — **Git diff를 읽어 변경 파일을 도구 호출 가능한 LLM 에이전트에 넘기고, 라인 위치가 정확한 구조화 리뷰 댓글을 내는 CLI**다. 에이전트는 변경 파일의 전체 내용을 열거나, 코드베이스를 검색하거나, 함께 바뀐 다른 파일을 대조해 깊이 리뷰한다. diff가 없는 저장소를 감사할 때는 `ocr scan`으로 파일 전체를 리뷰한다.
- **핵심 설계 — 결정론적 엔지니어링 × 에이전트 하이브리드**(README 직접 확인):
  - **결정론 쪽(하드 제약)**: ① 정밀한 파일 선택(무엇을 리뷰하고 무엇을 거를지) ② 스마트 파일 묶음(예: `message_en.properties`와 `message_zh.properties`를 한 리뷰 단위로 묶음) — 묶음마다 격리된 컨텍스트의 서브 에이전트로 돌려 큰 changeset에서도 안정적이고 병렬 리뷰가 됨 ③ 세밀한 규칙 매칭(파일 특성에 맞게 규칙을 붙여 모델 주의를 좁힘 — 템플릿 엔진 기반) ④ 댓글 **위치 보정**과 **반성(reflection)** 모듈을 외부에 따로 둠.
  - **에이전트 쪽(동적 판단)**: 코드 리뷰용으로 조정한 프롬프트 템플릿과, 대규모 프로덕션의 도구 호출 흔적을 분석해 다듬은 리뷰 전용 도구 세트.
  - README가 겨냥하는 문제: 일반 에이전트(Claude Code + 스킬)로 리뷰하면 **큰 변경에서 일부 파일만 대충 보고**, **댓글 위치가 실제 줄과 어긋나고**, **품질이 프롬프트에 따라 흔들린다**는 것.
- **규칙 문서(트리에서 직접 셈)**: `internal/config/rules/rule_docs/` 아래 **71개 Markdown = `default.md` + 70개 언어·파일 유형 문서**. Go·Java·TypeScript/JS(`ts_js_tsx_jsx.md`)·Python·SQL·Kotlin·Rust·C/C++·Swift·Solidity·Verilog·VHDL·Terraform·Protobuf·YAML·JSON·`pom.xml`·`package.json`·`build.gradle`·GitHub Actions 등이 들어 있다. 저장소 설명·사이트는 "40+ languages and file types"와 **NPE·스레드 안전·XSS·SQL 인젝션** 내장 체크를 말한다(사이트 주장 — 규칙 문서 개수 70개는 직접 확인).
- **두 가지 실행 모드**(README 표 직접 확인):

| | Native 모드 | Delegation 모드 |
|---|---|---|
| 스킬 | `open-code-review` | `open-code-review-delegate` |
| 누가 리뷰하나 | OCR의 전용 리뷰 에이전트·파이프라인 | 지금 쓰는 코딩 에이전트가 OCR의 리뷰 파이프라인·가드레일을 따라 리뷰 |
| 모델·인증 | OCR 자체 프로바이더 설정 | 호스트 에이전트의 기존 모델·인증 |
| 언제 고르나 | 모델 엔드포인트가 있고 전체 파이프라인을 쓰고 싶을 때 | 별도 API 키가 없거나 기존 에이전트 구독·세팅을 쓰고 싶을 때 |

- Delegation 모드에서 OCR CLI와 스킬이 주는 것: 파일 선택, 규칙 해석, 커버리지 요구, 구조화 보고. 분석·위치·보고는 호스트 에이전트가 한다 — README가 "does not run OCR's full native pipeline"라고 명시한다. CLI에도 `ocr delegate preview`·`ocr delegate rule <files>`가 있다.
- **에이전트·CI 통합**(README·트리 직접 확인): `npx skills add alibaba/open-code-review`, Claude Code 플러그인(`/open-code-review:review`, `/open-code-review:delegate-review`), Codex 플러그인, Cursor, Google Antigravity, Kimi Code, OpenCode, QCA Forward — `plugins/open-code-review/` 아래 각각의 플러그인·스킬·커맨드가 들어 있고 한국어 문서(`CODEX.ko-KR.md`)도 있다. CI는 GitHub Actions(`action.yml`, PR 댓글 게시 스크립트), GitLab CI, GitFlic CI, Gerrit. 세션 다시 보기(Session Viewer), OpenTelemetry, MCP 서버 문서도 있다.
- **프로바이더**(사이트·README): Anthropic·OpenAI·Gemini·Qwen·DeepSeek·Kimi·Z.ai·MiniMax·Mistral·xAI. 프로토콜은 Anthropic Messages API, OpenAI Chat Completions API, OpenAI Responses API. 리뷰 깊이는 **effort(low·medium·high)**로 조절하고, 새 위험이 안 나오면 스스로 수렴한다고 사이트가 적는다.

### 2-2 규모·상태 (직접 확인)

| 항목 | 값 |
|---|---|
| 스타 / 포크 / 워처 | **59,969** / 4,651 / 168 |
| 열린 이슈 / 열린 PR | 98 / 217 |
| 라이선스 | **Apache-2.0** (© 2026 Alibaba) |
| 기여자 수 | **252명** (`contributors?anon=1`) |
| 주 언어 / 저장소 크기 | Go · `size` 63,977 KB — 약 **62.5 MB** · 기본 브랜치 `main` |
| 저장소 생성 | 2026-05-18 02:16 UTC |
| 최근 커밋 / 최근 푸시 | **2026-12-22 11:30 UTC** `b4f617a` "perf(review): reassess evidence after three code search rounds (#2398)" / 2026-12-22 12:09 UTC |
| 최근 커밋 (앞 5건) | 12-22 11:30 코드 검색 3라운드 뒤 증거 재평가 · 12-22 10:54 CI: 독립 변경에서 루트 Go 잡 건너뛰기 · 12-22 09:00 CI: OCR 리뷰를 Node 24·Debian Trixie에서 · 12-22 07:53 예제 Node 24 핀 · 12-22 02:33 CLI 문서: `--background-file` 상대 경로 |
| 릴리스 | **v1.15.0** (2026-12-22 12:27 UTC) · v1.14.17(12-21) · v1.14.16(12-19) · v1.14.15(12-17) · v1.14.14(12-15) · … **총 170개**(첫 v1.0.0 2026-05-21) |
| npm | `@alibaba-group/open-code-review` **1.15.0**, Apache-2.0, 래퍼 요구 `node >=14`, 플랫폼 바이너리 6종(darwin-arm64/x64, linux-arm64/x64, win32-arm64/x64)이 optionalDependencies |
| 오늘 트렌딩 | **Go 일간 목록 1위 +55** · 전체 목록 9위 |
| 표준·문서 | README에 **OpenSSF Best Practices Gold** 배지(bestpractices.dev 프로젝트 13328 HTTP 200) · `ASSURANCE_CASE.md`(위협 모델) · `GOVERNANCE.md` · `ROADMAP.md` · `.github/SECURITY.md`(비공개 취약점 신고, 최신 버전만 지원) · 사이트 https://open-codereview.ai HTTP 200 · AACR-Bench 데이터셋 https://huggingface.co/datasets/Alibaba-Aone/aacr-bench HTTP 200 |

- **사이트가 밝히는 수치(사이트 주장, 이 글에서 재현하지 않음)**: "9K+ internal active users", "2M+ real-world tasks", "AACR-Bench v2.1 36.23% highest F1". README의 벤치마크 표는 **이미지**로만 실려 있어 숫자를 본문에서 읽을 수 없다(지표 정의 F1·Precision·Recall·Avg Time·Avg Token만 표로 적음). 사이트의 npm 다운로드·토큰 비용 칸은 이 시각 카운터가 비어 보여 인용하지 않았다.
- **오늘의 X 반응(제3자)**: 12-22 11:40 UTC @Ylj158852는 "阿里内部AI代码审查开源了，59792星 — 读Git diff逐行挑问题，查空指针、线程安全、XSS和SQL注入"으로 소개했고, 16:20 UTC @joaomaiadev는 "Alibaba open-sourced the AI code review tool it used internally for two years — file selection, grouping related files and matching review rules are done by deterministic code, not by the model"이라고 핵심을 짚었다. 16:46 UTC @0xLorne94는 명령 이름 `ocr`와 설치 후기를, 17:07 UTC @ZionL54543은 "파일을 건너뛰거나 줄 번호가 어긋나는 일반 에이전트와 달리 결정론 파이프라인+LLM 에이전트로 정확한 줄에 고정된 구조화 댓글, 별도 API 키 없이 delegation 모드"라고 정리했다. 21:50 UTC @villca_villegas는 "Native mode sends changed files to the model endpoint you configure, so keep PHI out of the repo. A reviewer, not a guarantee."라고 주의를 붙였다. 12-21 01:07 UTC @ddny09와 03:16 UTC @tsai_stone은 "작성 전에는 Plannotator, 작성 후 코드는 Open Code Review"라는 식의 가드레일 조합으로 언급했다. **스타·버전·문서 수는 저장소 값만 적었다.**

### 2-3 설치와 첫 리뷰

```bash
# 1) CLI — npm 전역 설치(플랫폼 바이너리를 GitHub Releases에서 내려받는 postinstall이 돈다)
npm install -g @alibaba-group/open-code-review
ocr --help

# 2) 에이전트 스킬 — Claude Code·Codex·Cursor·Antigravity·Kimi Code·OpenCode 등을 설치 중에 고른다
npx skills add alibaba/open-code-review
#    Claude Code 플러그인으로 쓰려면: plugins/open-code-review/README.md의 단계(슬래시 커맨드 /open-code-review:review, /open-code-review:delegate-review)

# 3a) Native 모드 — OCR가 쓰는 모델 프로바이더 설정(대화형, 연결 테스트까지)
ocr config provider
ocr config model

# 3b) Delegation 모드 — 별도 키 없이 호스트 에이전트의 모델로 리뷰
ocr delegate preview
ocr delegate rule src/main.go src/handler.go

# 4) 리뷰
cd your-project
ocr review                                      # 작업 트리(스테이지·언스테이지·untracked) 전체
ocr review --from main                          # main에서 갈라진 뒤의 변경
ocr review --from main --to feature-branch      # 브랜치 범위(merge-base 모드)
ocr review --commit abc123                      # 단일 커밋
ocr scan                                        # 전체 파일 스캔(diff 필요 없음)
ocr scan --path internal/agent                  # 디렉터리·파일 지정
ocr review --format json --output result.json   # AI 호스트 에이전트에게는 파일 출력 권장
ocr session list                                # 세션 목록·중단된 리뷰 --resume <session-id>
```

- 전제: **Windows·macOS·Linux**, **Git >= 2.41**. 큰 변경은 파일 묶음마다 서브 에이전트가 병렬로 돈다. 세션이 저장되며(`ocr session list`), 목록 캐시는 best-effort라 큰 저널의 가운데만 고치면 옛 요약이 보일 수 있다 — 이때는 저장소 세션 디렉터리의 `.ocr-list-v1.cache`를 지우면 다시 만들어진다(README 명시).
- npm 래퍼(`bin/ocr.js`)는 `package.json`의 `ocrConfig`에 적힌 대로 **`https://github.com/alibaba/open-code-review/releases/download/v{version}/opencodereview-{os}-{arch}`** 바이너리와 **`sha256sum.txt`**를 받아 설치한다(직접 확인). 사내 CI라면 버전을 고정하고 체크섬이 검증되는지 먼저 확인하는 게 맞다.

### 2-4 왜 쓸 만한가

- **"AI 리뷰어가 줄 번호를 틀리고 일부 파일만 본다"는 불만을 설계로 나눠 놓았다.** 파일 선택·묶음·규칙 매칭·위치 보정은 LLM이 아니라 코드가 하고, LLM은 "이 diff에서 무엇이 위험한가"라는 의미 판단과 컨텍스트 탐색에 집중한다. 댓글이 실제 줄에 고정되고 커버리지를 스스로 요구하는 점이, 자연어 스킬로 리뷰할 때와 다른 지점이다.
- **Claude Code·Codex 스킬로도, 플러그인으로도, CI 게이트로도 같은 도구를 쓴다.** delegation 모드에서는 지금 쓰는 에이전트 구독을 그대로 쓰고(별도 OCR 키 없음), native 모드에서는 OCR가 자기 프로바이더로 리뷰한다. GitHub Actions·GitLab CI 등에 넣어 PR마다 같은 파이프라인을 돌릴 수 있다.
- **"전체 파일 감사"라는 두 번째 문이 있다.** diff가 의미 없거나 낯선 저장소를 훑을 때 `ocr scan`이 파일 통째로 리뷰한다. 파일 유형 규칙 문서 70개가 있어 Go·Java·TS·Python 백엔드 코드에서 어떤 룰을 붙일지가 파일 특성으로 정해진다.
- **투명성이 문서화돼 있다.** Apache-2.0, 위협 모델(`ASSURANCE_CASE.md`: CLI는 로컬 저장소의 git diff를 읽어 설정한 LLM 프로바이더에 HTTPS로 보내고, 로컬 웹 뷰어는 선택), 거버넌스·로드맵·보안 정책 문서, OpenSSF Best Practices Gold 배지, HuggingFace에 공개한 AACR-Bench. 알리바바 규모의 내부 사용 이력(README 주장)을 바탕으로 한 프로젝트라는 점이 차별점이다.
- **이전 글과의 차이**: 10-26 **Addy Osmani 코드 리뷰** 글은 Claude Code 팀의 리뷰 *방법론*, 12-01 **Claude Security**는 PR 취약점 보안 플러그인, 12-02 **Claude-BugHunter**는 버그바운티 리포트 스킬, 12-06 **agent-scan·garak** 글은 스캐너, 12-12 **Cloudflare security-audit**는 보안 감사 스킬이었다. open-code-review는 **자체 CLI·파이프라인을 가진 범용 코드 리뷰 제품**이자 CI 도구로 자리가 다르다.

### 2-5 주의점

- **코드가 밖으로 나간다.** `ASSURANCE_CASE.md`의 시스템 설명: ① 로컬 저장소의 git diff를 읽어 ② 설정한 LLM 프로바이더(OpenAI·Anthropic 등)에 HTTPS로 보내고 ③ 리뷰 댓글을 받아 표시한다. 사내 코드·개인정보(환자 정보 등)가 들어 있는 저장소라면 호스팅 모델로 보내지 말고 **호환되는 사내 모델 서버**를 설정하거나 delegation 모드로 통제된 호스트 에이전트를 쓰는 식으로 경계를 먼저 정해야 한다(제3자 @villca_villegas도 같은 주의를 적었다).
- **"리뷰어이지 보증이 아니다"**: 결과는 LLM이 만든 댓글이다. 벤치마크 수치는 사이트·저장소가 자기 데이터셋(AACR-Bench)으로 낸 **저장소 주장**이고 이 글에서 재현하지 않았다. 실제로 쓸 땐 내 저장소 diff 몇 개로 precision(헛소리 비율)부터 보는 게 맞다.
- **native 모드 인증은 별개다.** README: "A host-agent subscription is not automatically an API credential for native mode." Claude Code Pro·Team 로그인이나 Codex 구독을 OCR의 프로바이더 키로 쓸 수 없다 — 키 없이 쓰려면 delegation 모드다. delegation 모드의 토큰 비용·사용 한도는 호스트 에이전트 쪽에 붙는다.
- **설치 시 postinstall이 돈다.** npm 래퍼는 `postinstall`에서 GitHub Releases 바이너리를 내려받아 실행 파일로 둔다. 사내망·오프라인 환경에서는 설치 스크립트·GitHub Release 바이너리·소스 빌드 중 어느 길로 갈지 미리 보고, 버전 고정·sha256 검증을 CI에 넣는다. Git >= 2.41 요구도 오래된 CI 이미지에서 걸릴 수 있다.
- **빠르게 움직이고, 백로그도 크다.** 5월 첫 릴리스(v1.0.0) 이후 7개월에 **170개 릴리스**, 최근에도 주 단위로 v1.14.14(12-15) → v1.15.0(12-22). 열린 PR 217·열린 이슈 98, 보안 정책은 **최신 버전만 지원**(취약점은 GitHub 비공개 신고로). 세션 목록 캐시는 best-effort라 오래된 요약이 보일 수 있다. 62.5 MB 저장소·바이너리 배포를 감안해 CI 캐시·버전 핀을 잡는 게 좋다.

---

## 3. citrolabs/ego-lite — 내 로그인이 살아 있는 브라우저를 에이전트의 방(Spaces)과 나눠 쓴다

**저장소**: https://github.com/citrolabs/ego-lite · **사이트**: https://lite.ego.app · **문서**: https://lite.ego.app/document/ (`en/docs/quick-start`로 이동, HTTP 200) · **분류**: agent-workflows(에이전트 브라우저 자동화) · **만든 곳**: CitroLabs (리포 콘텐츠 MIT © 2026 CitroLabs)

### 3-1 무엇인가

- README: *"ego (lite) is a browser where you and your AI agents work in parallel. Your agents run their browser tasks in their own Spaces, isolated workspaces inside the same browser, while you keep browsing in yours, so no agent ever takes the browser away from you."* — **에이전트가 내 실제 로그인·탭에 접근해야 하는 문제를, 별도의 새 브라우저가 아니라 "사람과 에이전트가 같이 쓰는 브라우저"로 푼다.** 기존 도구(browser-use, agent-browser 등)는 브라우저로 가는 다리일 뿐이라 내 브라우저 데이터가 온전히 넘어오지 않고, 연결이 불안정하고, 사람과 에이전트가 같은 브라우저 제어권을 다툰다는 게 README의 주장이다.
- **핵심 특징**(README 표 직접 확인):

| 기능 | 내용 |
|---|---|
| 코드 기반(CLI 아님) | 에이전트에게 노출되는 능력이 **페이지 안 JS 함수**다 — `snapshot`, `fill`, `click`, `wait`, `navigate`, `capture`. 에이전트가 JS 한 조각으로 여러 단계를 한 번에 조합해 실행한다(README 주장: CLI 왕복보다 복잡한 작업이 빠르고 토큰이 적다) |
| 에이전트마다 전용 Space | 에이전트별로 격리된 Space에서 백그라운드로 일하고, 나는 앞에서 계속 브라우징. 어느 Space에서 에이전트가 도는지 보고, 언제든 가져오거나 멈출 수 있다 |
| 병렬 Spaces | Claude Code가 리드 10개를 10개 Space에서 보강하고 Codex가 경쟁사 5곳을 5개 Space에서 긁는 식의 동시 작업. 탭을 뺏지 않고 마우스도 안 움직인다(README 예시) |
| 페이지 스냅샷 | 텍스트만 보는 모델이 "보고 행동"하는 데 쓰는 스냅샷(페이지를 구조화된 텍스트로). 깊게 중첩된 iframe 같은 어려운 경우를 엔진 내부 커스터마이즈로 처리한다고 주장 |
| 아무 에이전트나 | `ego-browser`가 에이전트 CLI(Claude Code·Codex·Cursor·커스텀)와 ego lite를 잇는 연결 계층 |
| 경험 축적(예정) | 성공한 행동을 재사용 도구·워크플로로 증류해 비슷한 작업이 최대 5배 빨라진다(coming soon — 아직 없음) |

- **설치 경로 셋**(README 직접 확인):
  1. 앱 다운로드 — macOS Apple Silicon/Intel `.dmg`, Windows x64 `.exe` (링크는 `cdn.ego.app`). 앱을 열면 "에이전트의 스킬 디렉터리들"에 `ego-browser` 스킬이 추가된다.
  2. `npx skills add citrolabs/ego-lite` — `ego-browser` 스킬만 먼저 설치. 에이전트가 처음 브라우저 작업을 하면 앱 설치를 안내한다.
  3. 에이전트에게 "`skills/ego-browser/references/install.md`를 읽고 설치해"라고 붙여넣기.
- **첫 실행**: "Chrome 데이터를 이전할까요?" 한 번 묻는다 — 예를 고르면 기존 로그인·쿠키·확장·북마크를 물려받는다. 그다음 에이전트 CLI에서 `/ego-browser follow @ego_lite on x.com`처럼 부르면 에이전트가 스킬을 집어 자기 Space에서 페이지를 열고 스냅샷을 읽고 행동한다.
- **플랫폼**: **macOS·Windows**에서 돌고 **Linux는 로드맵**. 설치 스크립트(`plugins/ego/skills/ego-browser/scripts/install.sh`)는 macOS(`uname -s` = `Darwin`) 전용이고, DMG를 받아 `/Applications`(필요 시 `~/Applications`)에 `ego lite.app`을 설치한 뒤 **quarantine 속성을 제거해 Gatekeeper가 첫 실행을 막지 않게 하고** 앱을 띄운다(레퍼런스 문서 직접 확인). 온보딩이 `ego-browser`를 PATH(`~/.local/bin`)에 등록한다. Windows는 `install.ps1`·별도 레퍼런스 문서, 그 외 플랫폼은 설치 프로그램이 없다.
- **프라이버시 표기**(README): 브라우징 데이터·쿠키·브라우저의 모든 것은 **내 기기에 남는다**. 데이터 수집은 의도적으로 좁게 유지한다 — "기본 브라우저로 설정했는지" 같은 단순 제품 신호 수준. 12-21 17:15 UTC 공식 @ego_lite는 "에이전트는 **내가 권한을 줄 때만** 브라우저 확장에 저장된 데이터에 접근할 수 있다"는 보안 업데이트를 올렸다.

### 3-2 규모·상태 (직접 확인)

| 항목 | 값 |
|---|---|
| 스타 / 포크 / 워처 | **29,314** / 1,664 / 65 |
| 열린 이슈 / 열린 PR | **402** / 28 |
| 라이선스 | **MIT** — "The contents of this repository are released under the MIT License. The ego lite browser is a separate, free download."(앱 본체는 이 저장소 소스가 아니다) |
| 기여자 수 | **16명** (`contributors?anon=1`) |
| 주 언어 / 저장소 크기 | JavaScript · `size` 10,791 KB — 약 **10.5 MB** · 기본 브랜치 `main` |
| 저장소 생성 | 2026-04-16 12:51 UTC |
| 최근 커밋 / 최근 푸시 | **2026-12-19 10:56 UTC** `2240a0a` "docs(readme): point the X links to @ego_lite (#991)" / 2026-12-22 16:34 UTC |
| 최근 커밋 (앞 5건) | 12-19 README X 링크 · 12-08 main 동기화 머지 3건 · 12-08 버전 2.3.0 범프 |
| 릴리스 | **v2.3.0** (2026-12-08 05:02 UTC) · v2.2.2(12-07) · v2.2.1(11-16) · v2.2.0(11-05) · v2.1.0(10-16) · 베타 태그 **v2.3.1-beta.8**까지 |
| 스킬 패키지 | `ego-browser` 스킬(메타데이터 version 2.3.0, date 2026-10-16) · `.claude-plugin`·`.codex-plugin`·`.cursor-plugin`·`.codebuddy-plugin`·`.qoder-plugin` 플러그인 매니페스트 · `plugins/ego/` · 토픽: agent-skills, ai-agent, browser-automation, claude-code, codex, skills, skills-sh |
| 오늘 트렌딩 | **JavaScript 일간 목록 9위 +233** |
| 사이트·문서 | https://lite.ego.app HTTP 200 · https://lite.ego.app/document/ HTTP 200 |

- **벤치마크(저장소 주장, 이 글에서 재현하지 않음)**: "Real-World Bench" **31개 복잡한 라이브 웹사이트 자동화 과제**에서 `ego-browser`를 Browser Harness·playwright-cli·chrome-devtools-cli·agent-browser와 비교해 속도·성공률·비용 모두 앞서고, 다른 도구보다 **47%~63% 더 빠르다**고 README가 적는다. 모든 도구를 같은 에이전트(**pi**)와 같은 모델(**gpt-5.6-sol**, thinking effort max)로 돌리고 같은 심사자·과제별 루브릭으로 채점했다고 한다. 제3자 @beautysheep1(12-21 01:34 UTC)은 ChromeHelm이라는 다른 도구 소개에서 "제작자 자체 테스트로 페이지 스냅샷이 약 366토큰, Ego Lite는 1,722토큰"이라고 인용했다(제3자 수치).
- **오늘의 X 반응(제3자)**: 12-21 22:06 UTC @anudeepadi는 "ego lite로 메인 브라우저를 바꿨다 — 지난달 Claude가 Netflix·Prime Video 시청 이력을 읽고 106개 제목을 골랐고, 로그인된 X 스레드와 답글을 읽어 맥 앱을 만들었다"며 일상 브라우저로도 쓴다고 적었다. 12-22 08:21 UTC @marktopper는 "유일한 문제는 내가 Ego Lite 브라우저에 에이전트 접근을 허용한다는 것 — 에이전트가 보면 안 되는 건 다른 브라우저로 가야 하는데 다른 브라우저가 다 싫다"고 적었다(아래 주의점과 직결). **스타·버전·기능은 저장소 값만 적었다.**

### 3-3 설치와 첫 작업

```bash
# 1a) 앱 + 스킬 한 번에 (README의 링크로 .dmg / .exe 설치 후 앱 실행)
#     또는 앱만 먼저: 앱 실행 후 온보딩에서 Chrome 데이터 이전 여부를 고르고 ego-browser를 PATH에 등록

# 1b) 스킬만 설치 — 에이전트가 첫 브라우저 작업 때 앱 설치를 안내
npx skills add citrolabs/ego-lite

# 1c) 에이전트에게 설치를 맡기는 경우 — 아래를 붙여넣기
#     Set up ego lite for me: https://github.com/citrolabs/ego-lite
#     Read skills/ego-browser/references/install.md and follow the steps to install ego lite.

# 2) 설치 확인 (macOS 설치 스크립트 기준 ~/.local/bin)
command -v ego-browser
ego-browser nodejs <<'EOF'
console.log('ego-browser ready')
EOF
ego-browser skill              # 설치된 버전에 맞는 사용 안내를 출력

# 3) 에이전트 CLI에서 첫 작업
#    /ego-browser follow @ego_lite on x.com for me
#    → 에이전트가 자기 Space에서 페이지를 열고 스냅샷을 읽고 행동한 뒤 보고
```

- 스킬 문서(`plugins/ego/skills/ego-browser/SKILL.md`)는 "브라우저가 필요하면 기본으로 이 스킬을 읽으라"는 설명으로 시작해, 작업 전에 `ego-browser skill`을 실행해 **설치된 ego lite 버전에 맞는 사용 안내**를 받게 한다. 대화가 요약·압축된 뒤나 업그레이드 뒤에는 다시 실행하라고 적는다. 쿠키·캐시·저장소를 지우기 전에는 `references/clearing-state.md`를 읽으라고 경고한다(일부 삭제는 브라우저 프로필 전체에 닿을 수 있음).

### 3-4 왜 쓸 만한가

- **"에이전트가 내 로그인을 쓴다"를 브라우저 안의 격리로 해결한다.** 별도 브라우저 프로필·비밀번호 내보내기·원격 브라우저가 아니라, 같은 브라우저 안의 Space로 사람과 에이전트를 나눈다. 로그인이 필요한 사이트(사내 SaaS·SNS·메일·쇼핑)에서 에이전트가 일해도 내 탭·마우스가 뺏기지 않는다.
- **CLI 왕복 대신 JS 함수 조합**이라, 페이지 조작을 "코드로 쓴다"는 앱 에이전트의 강점을 살린다. 스냅샷을 구조화 텍스트로 주고 `fill`·`click`·`wait`·`navigate`·`capture`를 페이지 안에서 한 번에 돌린다.
- **설치·온보딩이 짧다.** 앱 설치 → Chrome 데이터 이전 한 번 → `ego-browser` 명령이 PATH에 잡히면 끝. 스킬만 먼저 받아 두고 에이전트가 설치를 안내하게 해도 된다. Linux는 아직 없지만 맥·윈도우에선 별도 세팅이 없다고 README가 적는다("zero cost, zero config"는 저장소 설명).
- **이전 글과의 차이**: 12-08 **Chrome DevTools MCP**는 내 크롬을 디버깅 콘솔·네트워크·성능 보기용으로 여는 쪽, 12-14 **wigolo**는 검색·수집을 내 기기에서 돌리는 MCP, 12-22 **NOCA**는 격리된 타깃 VM에서 컴퓨터를 조종하는 연구 툴킷이었다. ego-lite는 **내 일상 브라우저의 로그인 상태를 그대로 쓰는 에이전트 전용 공간**으로, 사람의 브라우저를 빼앗지 않는다는 점이 다르다.

### 3-5 주의점

- **에이전트에게 내 로그인·쿠키를 열어 주는 게 이 제품의 본질이다.** 그만큼 에이전트가 나인 척 로그인된 사이트에서 행동할 수 있다. @marktopper의 말처럼 "에이전트가 보면 안 되는 것"은 다른 브라우저로 분리하는 게 현실적인 답이다. 최소한 ① 어떤 사이트에 어떤 에이전트를 붙이는지 정하고 ② 에이전트가 보낸 메시지·결제·삭제처럼 되돌리기 어려운 행동은 승인을 걸고 ③ 확장 데이터 접근 권한은 필요할 때만 주는 게 맞다(공식 @ego_lite도 agent가 확장 데이터에 접근하려면 권한을 줘야 한다고 안내).
- **리포가 MIT라고 앱 본체까지 오픈소스는 아니다.** README가 "The ego lite browser is a separate, free download"라고 명시한다 — 이 저장소에는 스킬·문서·플러그인·설치 스크립트가 있고, 브라우저 바이너리는 `cdn.ego.app`의 `.dmg`/`.exe`다. **macOS 설치 스크립트가 quarantine 속성을 제거해 Gatekeeper 검사를 건너뛰게** 하므로, 스크립트(`scripts/install.sh`)를 먼저 읽고 서명·출처를 직접 확인한 뒤 설치하는 게 안전하다.
- **플랫폼 제약**: **macOS(Apple Silicon·Intel)와 Windows x64만**. Linux는 로드맵이다. "다른 플랫폼에는 설치 프로그램이 없다"고 스킬 레퍼런스에 적혀 있다.
- **성숙도**: 기여자 16명·열린 이슈 402·열린 PR 28. 최근 main 커밋은 12-19의 README 문서 수정이고, 정식 릴리스는 12-08 v2.3.0, 그 뒤는 베타 태그(2.3.1-beta.8)다. 벤치마크·"경험 축적" 기능은 저장소 주장이거나 아직 "coming soon"이다 — 실사용 전에 내 사이트 몇 곳으로 스냅샷 품질·성공률을 먼저 본다.
- **스킬 공급망 경고와 같은 주의**: `npx skills add`는 에이전트의 스킬 디렉터리에 스킬을 심고, 스킬이 에이전트에게 설치 스크립트 실행을 안내한다. 12-22 글에서 다룬 JFrog **LeaderboardCoup**(skills.sh 상위를 채운 악성 스킬 약 9,100개) 경고를 이 상황에도 그대로 적용해, **공식 GitHub 저장소에서 받고 `SKILL.md`·`scripts/install.sh`를 먼저 읽을 것**. 여기 `ego-browser` 스킬은 업그레이드 전에 사용자 승인을 받으라고 적고 온보딩은 사용자가 GUI에서 마치게 되어 있지만, 설치는 어디까지나 사용자 확인 뒤에 한다.

---

## 4. earendil-works/pi — 서브에이전트·플랜 모드를 일부러 빼고, 확장·패키지·SDK로 조립하는 최소 에이전트 하네스와 Pi Roam 알파

**저장소**: https://github.com/earendil-works/pi · **사이트**: https://pi.dev · **문서**: https://pi.dev/docs/latest · **npm**: `@earendil-works/pi-coding-agent` 1.11.0 · **Pi Roam**: https://pi.dev/roam · **분류**: agent-workflows(에이전트 하네스·터미널·SDK) · **만든 곳**: Earendil Inc. (MIT)

### 4-1 무엇인가

- README 첫 문장: *"Pi is a minimal, extensible agent harness that you can make your own. Adapt Pi to your workflows, not the other way around."* — **기본 기능을 최소로 두고 확장(extensions)·스킬(skills)·프롬프트 템플릿(prompt templates)·테마(themes)로 내 워크플로에 맞춰 키우는 코딩 에이전트 하네스**다. 이 확장·스킬·템플릿·테마를 묶어 **Pi 패키지**로 npm이나 git으로 공유한다.
- **의도적으로 뺀 것**(README): *"Pi ships with powerful defaults but skips features like sub-agents and plan mode. Ask Pi to build what you want, or install a package that does it your way."* — 서브 에이전트·플랜 모드 같은 기능은 내장하지 않고 필요하면 패키지로 붙이게 했다.
- **쓰는 법 네 가지**(README): ① 대화형 CLI(`pi`) ② **print/JSON 모드**로 자동화 ③ **RPC**로 다른 프로세스에서 제어 ④ **Pi TypeScript SDK**로 앱 안에 붙여 쓰기. OpenClaw가 실제 통합 사례로 언급된다.
- **모노레포 구성**(README 표·`packages/` 트리 직접 확인. 패키지 12개: `agent`, `ai`, `chord`, `codemode`, `coding-agent`, `durable`, `env`, `evals`, `mcp`, `schema`, `telemetry`, `tui`; 앱은 `apps/`에 `p2`, `p2-mac`, `roam`, `roam-mac`, `roam-windows`):

| 패키지 | 하는 일 |
|---|---|
| **`@earendil-works/pi-coding-agent`** | 대화형 코딩 에이전트 CLI (`pi`). read·bash·edit·write 도구와 세션 관리 |
| **`@earendil-works/pi-ai`** | 통합 멀티프로바이더 LLM API(OpenAI·Anthropic·Google 등) — 자동 모델 발견·프로바이더 설정 |
| **`@earendil-works/pi-agent-core`** | 도구 호출과 상태 관리를 갖춘 에이전트 런타임 |
| **`@earendil-works/pi-durable`** | 버티는(durable) 대화·작업·문서 런타임 — 긴 세션의 자동 복구 |
| **`@earendil-works/pi-tui`** | 차분 렌더링(differential rendering)을 쓰는 터미널 UI 라이브러리 |
| **`@earendil-works/pi-telemetry`** | 벤더 중립 텔레메트리 계약·참조 어댑터·적합성 테스트 |
| **`@earendil-works/chord`** | 프로세스 간 앱을 위한 객체 런타임(계약·문서·스토어·링크·핫 리로드 플러그인·HTTP·워커·웹/터미널 클라이언트) |
| 그 외 | `codemode`(코드 모드·스크립트형 도구 호출), `mcp`, `env`, `evals`, `schema` |

- **설치·첫 실행**(README 직접 확인):
  ```bash
  # 1) 공식 설치 스크립트 — 모든 의존성을 고정(install-lock)하고, 업데이트는 `pi update`
  curl -fsSL https://pi.dev/install.sh | sh
  #    Windows: powershell -c "irm https://pi.dev/install.ps1 | iex"
  # 2) 또는 npm — 전이 의존성은 고정하지 않음, lifecycle 스크립트는 --ignore-scripts로 끔
  npm install -g --ignore-scripts @earendil-works/pi-coding-agent
  #    Nix: nix run github:earendil-works/pi/stable
  # 3) 프로젝트 디렉터리에서 실행 → /login으로 구독 또는 API 키 연결
  cd /path/to/project
  pi
  ```
  Node.js **22.19 이상** 필요 — 설치 스크립트는 Node가 없으면 알아서 설치한다(README). npm 패키지의 `engines`도 `node >=22.19.0`.
- **Pi Roam 알파 — 12-22 공개**(pi.dev/roam 페이지·`apps/roam/README.md` 직접 확인): *"Pi Roam is a shared space to craft software around the way you work, live and play."* — Pi CLI의 유연함을 데스크톱·브라우저로 옮긴 **공유 워크스페이스**. 코딩 앱뿐 아니라 에이전트 이메일·캘린더 워크스테이션, 아이들과 만드는 게임까지 만들 수 있다고 적는다. 멀티플레이어 에이전트 앱에 필요한 **에이전트 하네스·공유 상태·권한** 기본요소를 제공하고, 사람마다 역할(Viewers~Admins)을 줘 "허용한 것만" 하게 한다. 데스크톱 앱이나 **항상 켜 둔 서버**에 띄워 노트북·휴대폰 브라우저로 이어서 작업한다. 연결은 직접 터널을 쓰거나 **Radius의 "Roaming on Radius"**(Earendil의 선택 유료 서비스)를 쓴다 — 직접 인프라로도 된다고 적는다. 페이지가 "Pi Roam is an alpha"라고 명시하고, `apps/roam/README.md`는 서버에 **Node 26.15.1 이상**, 페이지에 Navigation API가 있는 브라우저(Chrome 102, Safari 26.2, Firefox 147 이상)를 요구한다. 설치: `curl -fsSL https://pi.dev/roam/install.sh | sh`.
- **v1.11.0 릴리스 노트의 새 기능**(12-21 22:24 UTC, 직접 확인): `models.json`에서 decision·image 모델(`"type": "classifier"` / `"image"`) 선언, Claude Opus 5.6·Sonnet 5.6와 Gemini Helium(Google AI Ultra 기본) 추가, Radius가 기본 모델을 추천하고 푸터에 `(sub)`/`(payg)` 과금 표시, 긴 트랜스크립트·프롬프트 렌더링 최적화(1,000줄 프롬프트 Up 365ms→0.5ms), 클릭 가능한 Markdown 파일 링크 등.

### 4-2 규모·상태 (직접 확인)

| 항목 | 값 |
|---|---|
| 스타 / 포크 / 워처 | **128,505** / 16,713 / 361 |
| 열린 이슈 / 열린 PR | 281 / 55 |
| 라이선스 | **MIT** (© 2026 Earendil Inc.) |
| 기여자 수 | **324명** (`contributors?anon=1`) |
| 주 언어 / 저장소 크기 | TypeScript · `size` 225,417 KB — 약 **220 MB** · 기본 브랜치 `main` |
| 저장소 생성 | 2025-08-09 14:03 UTC |
| 최근 커밋 / 최근 푸시 | **2026-12-22 21:48 UTC** `a187d38` "fix(env): start the daemon, ssh and ssh-keygen without a console window on Windows (#13537)" / 2026-12-22 22:36 UTC |
| 최근 커밋 (앞 5건) | 12-22 21:48 Windows 콘솔 창 수정 · 12-22 20:59 bash 타임아웃 뒤 소요시간·종료코드 · 12-22 18:08 pi-roam: 세션 첫 요청에 스킬 포함 · 12-22 18:01 pi-roam: 서브에이전트 모델 유지 · 12-22 17:05 pi-roam: 위치 선택기 테스트 |
| 릴리스 | **v1.11.0** (2026-12-21 22:24 UTC) · v1.10.0(12-11) · v1.9.1(12-10) · v1.9.0(12-09) · v1.8.0(12-03) |
| 오늘 트렌딩 | **TypeScript 일간 목록 2위 +310** · 전체 16위 |
| 사이트·문서 | https://pi.dev HTTP 200 · https://pi.dev/roam HTTP 200 · npm `@earendil-works/pi-coding-agent` 1.11.0 MIT (`node >=22.19.0`) · `@earendil-works/pi-ai` 1.11.0 |

- **오늘의 X 반응(제3자)**: 12-22 21:51 UTC @Tyr_Nippon은 "서브에이전트와 플랜 모드를 일부러 빼고 확장·SDK로 자유롭게 재조립하는 TypeScript 툴킷, 대화형 CLI·print/JSON·RPC·TypeScript SDK, 통합 LLM API·TUI·텔레메트리 계약, OpenClaw 통합 사례, 기본은 실행 사용자 권한이라 컨테이너·샌드박스가 전제"라고 정리했다. 같은 시각대에 @james_frkn_carr는 1.11의 작은 개선("이미지 결과가 파일 이름을 말하게 됨")을, 19:35 UTC @samwhoo는 "Roam 피드백이 덜 익었다는 반응 — 첫 단어가 말 그대로 alpha"라며 기대와 유보를 함께 적었다. 22:15~22:19 UTC @YosemiteRangerX·@__su888은 "Pi Roam 알파 — 내 기기에서 돌리고, 휴대폰 브라우저로 이어서 쓰고, 친구와 같은 워크스페이스를 공유; 원격 연결 서비스는 테스트 기간 무료지만 모델 추론은 무료가 아님, 초기 버전이라 격리해 시험해 보는 게 안전"이라고 번역·정리했다. 23:06~23:21 UTC @ContextWindow·@AIWire_sh는 "Earendil이 Pi Roam을 공개하며 USV·Accel·Balderton 주도 2,500만 달러 시드, Pi는 이미 NVIDIA·Shopify 등서 쓰인다"고 적었고(제3자 보도 — 이 글에서 원문 검증 안 함), @badlogicgames(저자)는 23:10 UTC에 직접 Pi Roam 세션을 열어 자동화/스케줄러 플러그인을 만드는 모습을 공유했다. @ahmedelgabri·@csshsh·@DanielGri는 Roam을 써 보고 "오래간만에 신선하다"는 반응을 남겼고, @zujingpgg는 "셀프호스트·플러그인화·멀티플레이 협업·**아직 알파라 내장 샌드박스가 없고 호스트 프로세스 권한을 가졌으니 유휴 기기나 별도 VM에서 먼저**"라고 정리했다. **스타·버전·기능은 저장소 값만 적었다.**

### 4-3 설치와 첫 사용

```bash
# 1) 설치 (공식 스크립트는 의존성을 고정, npm 설치는 --ignore-scripts로 lifecycle 스크립트를 끔)
curl -fsSL https://pi.dev/install.sh | sh
#    또는: npm install -g --ignore-scripts @earendil-works/pi-coding-agent
pi --version

# 2) 프로젝트 디렉터리에서 시작 → /login 으로 구독 또는 API 키 연결
cd /path/to/project
pi
# 3) 안에서 할 수 있는 것
#    - extensions / skills / prompt templates / themes 를 붙여 내 워크플로로 키우기
#    - print 모드·JSON 모드로 자동화, RPC로 외부 프로세스에서 제어
#    - SDK로 앱에 붙이기: @earendil-works/pi-agent-core, @earendil-works/pi-ai

# 4) Pi Roam (알파) — 내 기기 서버 + 데스크톱/브라우저 (서버는 Node 26.15.1+)
curl -fsSL https://pi.dev/roam/install.sh | sh
pi-roam          # 서버를 백그라운드로 시작하고 포트 출력(로그인 플러그인이 있으면 소유자 링크)
pi-roam status
pi-roam plugin new --name my-plugin     # 플러그인 저장소 만들기
```

- **확장·스킬·패키지**: README는 `extensions.md`·`skills.md`·`prompt-templates.md`·`themes.md`·`packages.md`·`containerization.md`를 공식 문서로 연결한다. 패키지는 npm이나 git으로 배포·설치한다. Google AI Ultra 플랜 로그인은 pi 전용으로 구글 승인을 받은 OAuth 클라이언트를 쓰므로, **포크·다른 앱은 자기 OAuth 클라이언트를 등록**해야 한다(README).
- **Pi Roam의 실행 단위**(`apps/roam/README.md`): "One Pi per person" — 내 기기에 서버(`pi-roam`)를 두고 세션마다 워커를 띄운다. 서버 명령은 `pi-roam server/status/stop/restart/apply/list/paths/config`, 플러그인 명령은 `plugin new/check/off/on/list/install/remove/update/sources` 등. 설정은 `~/.config/pi/server/<name>`, 데이터는 macOS `~/Library/Application Support/Pi/pis/<name>`·Linux `$XDG_DATA_HOME/pi/pis/<name>`에 둔다. 에이전트의 파일(`AGENTS.md`, `mcp.json`, `skills/`, `prompts/`)도 거기 있다.

### 4-4 왜 쓸 만한가

- **"내 워크플로에 맞게 에이전트를 줄이는" 방향이 뚜렷하다.** 서브에이전트·플랜 모드 같은 고정 기능을 빼고, 확장·스킬·템플릿·테마를 조립하게 한 점은 "거대한 만능 하네스"보다 **적은 코어 위에 내가 필요한 것만 얹는** 쪽을 좋아하는 사람에게 맞다. 패키지로 공유할 수 있어 팀·커뮤니티에 세팅을 유통하기 쉽다.
- **CLI 하나가 아니라 재료를 모듈로 판다.** `pi-ai`(통합 LLM API), `pi-agent-core`(도구 호출·상태), `pi-durable`(긴 세션·복구), `pi-tui`(차분 렌더링 TUI), `pi-telemetry`(벤더 중립 계약), `chord`(프로세스 간 객체 런타임)가 따로 패키지로 있다. **내 TypeScript 백엔드·앱에 에이전트 루프나 TUI를 붙일 때** CLI를 통째로 쓰지 않고 필요한 부품만 가져다 쓸 수 있다. print/JSON 모드·RPC·SDK라는 네 가지 문도 있다.
- **Pi Roam 알파가 "에이전트를 여럿이 쓰는" 문제를 다룬다.** 하네스·공유 상태·권한을 기본요소로 주고, 셀프호스트 서버에 노트북·휴대폰 브라우저로 붙고, 사람마다 역할을 둔다. 개인용 자동화를 넘어 "같이 쓰는 에이전트 앱"을 만들려는 1인 개발·팀에게 바로 깔아 볼 수 있는 틀이 생겼다.
- **유지보수·보안에 신경 쓴 흔적**: MIT, `SECURITY.md`(신고 창구 security@earendil.com·GitHub private advisory, 범위와 제외 범위 명시), 공급망 강화 섹션(직접 의존성 정확한 버전 핀, `.npmrc`에 `min-release-age=2`, install-lock, `--ignore-scripts`, `npm audit signatures`), 릴리스마다 소스 아카이브·SHA256SUMS.
- **이전 글과의 차이**: 12-21 **jcode**는 Rust 코딩 에이전트 하네스, **ECC**는 스킬·에이전트·메모리 운영체제, 12-20 **caveman**은 토큰 절약 스킬·로컬 프록시, 12-10 **Context Mode**는 도구 출력을 창 밖으로 빼는 플러그인이었다. Pi는 **최소 코어를 SDK·패키지로 조립해 내 에이전트·앱을 만드는 툴킷**이고, 같은 날 **Pi Roam**으로 공유 워크스페이스까지 넓혔다.

### 4-5 주의점

- **내장 권한 시스템·샌드박스가 없다.** README: *"Pi does not include a built-in permission system for restricting filesystem, process, network, or credential access. By default, it runs with the permissions of the user and process that launched it."* `SECURITY.md`도 "Pi coding agent intentionally does not have a sandbox"라며, 홈 디렉터리·워크스페이스·셸 시작 파일·환경·Pi 설정 등 내 계정이 쓸 수 있는 파일을 Pi 프로세스와 같은 신뢰 경계로 본다. `AGENTS.md`나 코드 주석의 지시로 프롬프트 인젝션이 쉽게 일어난다고 스스로 밝힌다. 더 강한 경계가 필요하면 README의 **containerization** 세 패턴 중 하나를 쓴다: **Gondolin 확장**(pi와 프로바이더 인증은 호스트에 두고 내장 도구·`!` 명령을 로컬 Linux 마이크로VM으로 라우팅) · **Plain Docker**(pi 전체를 컨테이너로) · **OpenShell**(정책 제어 샌드박스).
- **Pi Roam은 알파다.** pi.dev/roam 페이지가 "expect changes"라 적고, X에서도 "덜 익었다"는 피드백과 "유휴 기기·별도 VM에서 먼저"라는 조언이 나왔다. 서버는 Node **26.15.1 이상**, 페이지는 Navigation API가 있는 최신 브라우저가 필요하다. **Radius**(원격 연결)는 Earendil의 선택 유료 서비스지만 직접 인프라로도 돌릴 수 있고, **모델 추론 비용은 별도**다(제3자 @YosemiteRangerX).
- **신규 기여자 이슈·PR은 기본으로 자동 닫힌다.** README 상단: "New issues and PRs from new contributors are auto-closed by default. Maintainers review auto-closed issues daily." — 실험·변형을 올리려는 사람은 전제를 알아야 한다. 열린 이슈 281·열린 PR 55, 기여자 324명, 3주에 릴리스 4번(v1.8.0→v1.11.0)이라는 속도도 감안해 버전을 고정하고 쓴다.
- **설치 경로에 따라 의존성 고정 수준이 다르다.** pi.dev 설치 스크립트는 `packages/coding-agent/install-lock/`의 잠금 파일로 전이 의존성까지 고정하지만, `npm install -g @earendil-works/pi-coding-agent`는 전이 의존성을 고정하지 않는다(README). 공식 설치 스크립트를 쓰거나 `--ignore-scripts`를 붙이고, `curl | sh`는 내용을 먼저 읽어 보는 게 맞다.
- **세션 공유는 선택이지만 민감할 수 있다.** README는 오픈소스 작업 세션을 Hugging Face에 공개하는 `badlogic/pi-share-hf`를 소개하고 저자 세션 데이터셋(`badlogicgames/pi-mono`)을 링크한다. 세션에는 프롬프트·도구 호출·실패·수정 내용이 들어가니, 공개 전에 시크릿·내부 정보가 섞이지 않았는지 확인하는 게 맞다. 기본으로 공개되는 것은 아니다.
- **포크·구글 로그인**: Google AI Ultra 플랜 로그인은 pi 전용 OAuth 클라이언트라서, 포크·다른 앱은 자기 클라이언트를 등록해야 한다. Radius가 돌아가는 게이트웨이가 바뀌면 자격 증명을 다시 로그인하라고 안내한다(1.11.0 노트).

---

## 5. 고르는 법

| 하고 싶은 것 | 고를 것 | 첫 행동 |
|---|---|---|
| 새 API 키 없이 지금 쓰는 Claude Code·Codex·Cursor로 내 diff를 결정론 파이프라인에 태워 리뷰하고 싶다 | **open-code-review — delegation 모드** | `npm install -g @alibaba-group/open-code-review` → `npx skills add alibaba/open-code-review` → `/open-code-review:delegate-review` 또는 `ocr delegate preview` · `ocr review --format json --output result.json` |
| 리뷰 전용 에이전트·자체 모델 엔드포인트로 전체 파이프라인(파일 선택·묶음·규칙 매칭·위치 보정)을 쓰고 싶다 | **open-code-review — native 모드** | `ocr config provider` → `ocr config model` → `ocr review` (또는 `ocr scan`) → `ocr session list` |
| PR마다 CI에서 같은 리뷰를 돌리고 싶다 | **open-code-review CI 통합** | `action.yml`(GitHub Actions)·GitLab CI·Gerrit 문서 → 버전 고정·호환 엔드포인트 확인 |
| 로그인이 필요한 사이트에서 에이전트가 내 탭을 뺏지 않고 일하게 하고 싶다 | **ego-lite** | 앱 설치(맥·윈도우) 또는 `npx skills add citrolabs/ego-lite` → 온보딩에서 Chrome 데이터 이전 선택 → 에이전트 CLI에서 `/ego-browser <작업>` |
| 에이전트 여러 개를 병렬로 돌려 페이지 작업을 나눠 맡기고 싶다 | **ego-lite Spaces** | Space마다 다른 에이전트/작업을 붙이고, 진행 중인 Space를 보고 필요하면 가져오기·중지 |
| 내 TypeScript 프로젝트에 에이전트 루프·통합 LLM API·TUI를 부품으로 가져다 쓰고 싶다 | **Pi 패키지(SDK)** | `@earendil-works/pi-ai`·`pi-agent-core`·`pi-tui`·`pi-durable`을 npm으로 설치 → README의 SDK·RPC 문서 |
| 최소 하네스 기반 코딩 에이전트를 터미널에서 바로 쓰고 싶다 | **Pi CLI** | 공식 설치 스크립트(`pi.dev/install.sh`) 실행 → `pi` → `/login` → 확장·스킬·패키지 붙이기 |
| 에이전트 앱을 여러 사람이 같이 쓰고 노트북·휴대폰에서 이어서 쓰고 싶다 | **Pi Roam(알파)** | 공식 설치 스크립트(`pi.dev/roam/install.sh`) 실행 → `pi-roam` → **유휴 기기·VM에서 먼저**, 역할·권한 확인 |
| 에이전트에게 권한 경계를 강하게 걸고 싶다 | **Pi containerization** | `packages/coding-agent/docs/containerization.md`의 Gondolin 확장·Plain Docker·OpenShell 중 하나 |
| 코드 리뷰를 "보증"처럼 쓰려 한다 | 멈춤 | open-code-review는 LLM 리뷰어다 — 환각·누락 가능성을 전제로, 내 diff로 precision부터 측정하고 사람 리뷰의 대체가 아니라 보조로 둔다 |

- **진입 난이도 순**: ego-lite(앱 설치 → Chrome 데이터 이전 → `/ego-browser`, 맥·윈도우 한정) → open-code-review delegation 모드(CLI 설치 + 스킬 추가, 기존 에이전트 모델 재사용) → Pi CLI(스크립트 설치 → `/login`, Node 22.19+) → open-code-review native 모드(프로바이더 설정) → Pi Roam(서버·Node 26.15.1+·플러그인 구조).
- **"오늘 바로 값어치가 나오는 것"은 open-code-review와 ego-lite**다. OCR는 delegation 모드로 기존 구독만 있으면 되고, ego-lite는 내가 매일 쓰는 로그인을 그대로 쓰는 에이전트 작업을 열어 준다. Pi는 패키지·SDK가 재료이고, Pi Roam은 알파라 유휴 기기에서 먼저 보는 게 맞다.
- **회사 업무에 붙일 때**: OCR는 **diff가 호스팅 모델로 나가는지**를 먼저 정하고(사내 호환 엔드포인트 또는 delegation), Actions 권한·버전 핀을 잡는다. ego-lite는 **회사 계정이 로그인된 브라우저에 에이전트를 붙이는** 일이므로 업무용 프로필과 개인용 프로필을 나누고, 확장 데이터 권한을 최소화한다. Pi는 **샌드박스가 없으므로** 사내 코드에 쓰기 전에 컨테이너·마이크로VM으로 경계를 만들고, 신뢰하는 확장·스킬만 설치한다.
- **셋을 같이 쓰는 그림**: 내 기기(또는 마이크로VM)의 **Pi**가 에이전트 루프를 돌리고, **ego-lite**의 자기 Space에서 로그인된 사이트를 확인·조작하며, 코드 변경은 **open-code-review**의 결정론 파이프라인에 태워 라인 단위 리뷰를 받는다. 셋 다 "판단을 대신하지 않고, 에이전트가 일할 전용 공간과 검수 기준을 붙여 주는" 쪽이다.

---

## 6. 오늘 함께 떠 있었지만 뺀 것

- **ZSeven-W/op-studio(구 OpenPencil)** — **MIT**, **스타 7,864**·포크 679·워처 46·열린 이슈 16·열린 PR 5·기여자 24명, Rust, `size` 448,940 KB — 약 **438 MB**, 2026-02-17 생성, **12-22 22:51 UTC 푸시**, 최근 커밋 `d962a24`(v0.10.1 릴리스 매니페스트), **v0.10.1 12-22 · v0.10.0 12-20("Cloudspire · 云阙") · v0.9.4 12-17**, 오늘 Rust 목록 5번째 **+59**, 홈페이지 https://op.zseven.tech HTTP 200. **무엇인가**: Rust + 자체 wgpu UI 프레임워크 `Jian`으로 짠 AI 네이티브 편집기로, **벡터 디자인·클릭 프로토타입·부품 단위로 편집 가능한 3D 장면을 `.op`(JSON) 파일 하나에** 담는다. 3D 스테이지(6종 솔리드 + 커스텀 표면, 재질·조명·카메라, 부품 이름·변환 유지한 GLB 내보내기), MCP 서버 + `op` CLI(HTTP MCP; `op start --headless`, `op design`, `op codegen:export --framework react-tailwind`, `op import:figma`, `op export-deck`), React+Tailwind·Vue·Svelte·Flutter·SwiftUI·Jetpack Compose·React Native 코드 생성, 모션 타임라인, 발표 PPTX·PDF, Figma `.fig` 가져오기, 로컬 협업·Git 통합, VS Code·Codex·Chrome 확장. **뺀 이유**: 기능은 이 사용자 취향(디자인→코드·3D)에 잘 맞지만 **3D·디자인 편집기+에이전트 MCP 자리는 12-20 Pascal Editor와 어제 12-22 MengTo/Skills 글이 연달아 다뤄** 오늘 셋과 겹치고, 저장소가 약 438 MB로 커서(서브모듈 3개) 가볍게 깔아 보기엔 부담이다. 관심 있으면 단독으로 다시 볼 만하다.
- **Bndrwe/bob** — **MIT**, **스타 3,043**·포크 270·워처 9·열린 이슈 8·열린 PR 37·기여자 30명, Python(README 기준 컴파일러는 **Rattle** — x86-64 Linux 타깃), `size` 35,101 KB, **2026-12-18 생성**, **12-22 14:39 UTC 푸시**, 최근 커밋 `fa751c5`, 릴리스 **v1.1.1(12-22 14:38 UTC)**·v1.1(12-22)·v1.0.3(12-21)·v1.0.2(12-21). **무엇인가**: "A 3D modeling, lighting and rendering engine for AI agents — one 1.16 MB file, no dependencies." 에이전트가 짧은 Bob 스크립트(`plate.pipe`)를 써서 모델링·조명·패스 트레이싱 렌더(PNG·GIF·영상)를 하고, 부품마다 **닫힌 솔리드인지·구멍 수·부피·거의 닿는 부품**을 체크로 돌려줘 에이전트가 스스로 고친다. GLB·STL·OBJ·3MF 내보내기, MCP 서버, 스킬(`skills/bob/SKILL.md`) 제공. **뺀 이유**: 새롭고 흥미롭지만 **64비트 Linux(x86-64) 전용**(Rattle 타깃)이라 **맥에서는 Docker, 애플 실리콘에서는 QEMU(실험적 Metal 빌드는 미검증)**로 돌아야 하고, "블렌더보다 최대 403배(평균 192배), Sculta보다 평균 1.8배 빠르다"는 수치는 저장소 자체 벤치마크 주장이며, 3D 자리가 어제 글과 겹친다. Linux 서버·클라우드 에이전트에서 3D 에셋 파이프라인을 돌릴 사람이라면 다시 볼 만하다.
- **vercel-labs/skills** — **MIT**, **스타 44,705**·포크 4,052·열린 이슈 760·기여자 다수, TypeScript, `size` 4,896 KB, 2026-01-14 생성, **12-22 08:06 UTC 푸시**, 오늘 TS 목록 **+117**. "The open agent skills tool — `npx skills`". **뺀 이유**: 12-22 글에서 다룬 LeaderboardCoup(악성 스킬 공급망) 이후 스킬 설치 도구 자체는 관심사지만 **오늘 새로 떠오른 것이 아니라** 이미 여러 글에서 `npx skills add …` 명령으로 이름이 반복됐고, 열린 이슈가 760건이다.
- **openai/codex-plugin-cc** — **Apache-2.0**, **스타 36,118**·포크 2,511·열린 이슈 560, JavaScript, `size` 158 KB, 2026-03-30 생성, **최근 푸시 2026-07-08**(약 5개월 전), 오늘 JS 목록 **+25**. "Use Codex from Claude Code to review code or delegate tasks". 오늘 X(@KOF97AI 12-22 23:01 UTC)에서 `/codex:review`·`/codex:adversarial-review`·`/codex:rescue`·`/codex:transfer`와 Node 18.18+·ChatGPT 계정/OpenAI API 키 바인딩으로 다시 소개됐지만, **저장소가 7월 이후 커밋이 없고** 오늘의 코드 리뷰 자리(open-code-review)와 겹치며, 12-21 jcode·ECC 글이 다룬 멀티 에이전트 운영과도 인접해 6절로 내렸다.
- **wheresryan22/anatomy** — **MIT**, **스타 32,656**·포크 2,805·열린 이슈 76, JavaScript, `size` 12,817 KB, 2026-10-08 생성, **최근 푸시 2026-10-18**(두 달 전), 오늘 JS 목록 **+299**. "실제 기계·복잡한 시스템을 인터랙티브 아이소메트릭 일러스트로 — 완성 SVG, 선택적 WebGL 셰이더·3D 효과를 만드는 에이전트 스킬". **뺀 이유**: 두 달간 업데이트가 없고, 오늘 셋과 성격이 다르며, 일러스트 스킬 자리는 남겨 두었다(관심 있으면 단독 검토).
- **brijr/gui** — Apache-2.0, 795★·포크 94·이슈 10, TypeScript, `size` 161,574 KB, 2026-10-04 생성, 12-22 23:08 UTC 푸시, 오늘 TS **+81**. "Design real interfaces with your own AI agents". **뺀 이유**: 아직 규모가 작고(795★) op-studio·Pi 등과 자리가 겹친다.
- **aoci-spec/aoci-code** — 라이선스 `NOASSERTION`, 3,399★·포크 303·이슈 23, Go, 2026-08-08 생성, 12-22 19:51 UTC 푸시, 오늘 Go **+17**. "코딩 에이전트가 손대기 전에 읽는, Git 버전의 코드베이스·DB 스키마 지도(로컬 우선 MCP 서버+CLI)". **뺀 이유**: 라이선스가 OSI로 판별되지 않고(NOASSERTION), 12-05 codegraph 글과 지도·맥락 자리가 겹친다.
- **huizhi-ai/AI-IAM**(798★, MIT, Java, 12-16 생성, 12-22 02:08 푸시 — 사람·에이전트용 엔터프라이즈 아이덴티티·RBAC·게이트웨이 거버넌스: OIDC/JWT·토큰 교환·APISIX·MCP 게이트웨이)과 **openai/jillclimb**(784★, Apache-2.0, Rust, 12-16 생성, 12-22 21:35 푸시 — 의존성 없는 실험적 JavaScript 엔진, 버전드 상태 스냅샷)은 생성 일주일 안 된 실험 단계이고, 12-22 agent-governance-toolkit 글·기존 아카이브와 겹치거나 사용자 용도와 거리가 있어 뺐다. **xzx34/PaperDraw**(Apache-2.0, 1,091★, 12-16 생성·12-16 푸시 — 논문 그림·표를 에이전트로 그리는 하네스)는 한 번 커밋 뒤 멈춰 있고, **TiElixir/blender-anything**(MIT, 1,972★, 12-16 생성, 12-21 푸시 — 휴대폰으로 찍은 장소를 실측 크기로 Blender에 재현하는 에이전트 스킬)은 12-15 blender-skills 글과 Blender 자리가 겹친다.
- **오늘 트렌딩 상단의 이미 다룬 것들**: **NVIDIA/NOCA**(전체 1위 +2,494 — 어제 글, @Sorend9i 12-22 22:41 UTC도 "오늘 트렌딩 1위, 8,400★ 돌파"로 소개)·**google/GNM**(+2,300 — 12-20 후보)·**Leonxlnx/cinetic**(+1,932 — 12-19 글)·**stablyai/orca**(TS 1위 +2,978 — 12-09 글)·**openhackai/OpenHack**(+1,088 — 12-20 후보)·**NVIDIA/garak**(+1,024 — 12-06 글)·**MengTo/Skills**(HTML 1위 +918 — 어제 글)·**HKUDS/Vibe-Trading**(+829 — 12-22 후보)·**fastrepl/anarlog**(Rust 2위 +803 — 12-19 글)·**affaan-m/ECC**(+666 — 12-21 글)·**deepseek-ai/3FS**(+568)·**google-research/harness2**(+516 — 12-21 후보)·**kalil0321/reverse-api-engineer**(+457 — 12-21 글)·**nextlevelbuilder/ui-ux-pro-max-skill**(+415 — 12-01 글)·**1jehuang/jcode**(Rust 1위 +336 — 12-21 글)·**Jakubantalik/transitions.dev**(+298 — 12-22 6절)·**pbakaus/impeccable**(+482 — 기존 아카이브)·**colbymchenry/codegraph**(+200 — 12-05 글)·**can1357/oh-my-pi**(+136 — 12-12 언급)·**pascalorg/editor**(+97 — 12-20 글)·**cathrynlavery/diagram-design**(+215 — 기존 아카이브)·**BaaRai/ARTEX**(Go +1,064 — 12-13 글)·**HiveForensics-AI/knolo-core**(+266 — 12-20 후보)·**ardia-browser/ardia**(+296 — 12-20 후보)·**thedotmack/claude-mem**(12-05·12-06 언급)·**google/skills**(+109 — 12-18 글에서 `skills/cloud/gemini-api`로 언급, "공식 지원 제품 아님" 고지).
- **그 밖에 오늘 목록에 있던 것**(저장소를 깊게 열지 않았거나 자리가 아니라 뺀 것): **twobirdsfly/Hentai-Park**(TS +1,503 — 성인 콘텐츠), **Ray-lea/Argus**(Rust +1,877 — 윈도 작업 관리자), **ruvnet/RuView**(Rust +1,237 — WiFi 신호 공간 지능), **HuskerMinion/techo5**(Go +355 — Echo Show 오픈 펌웨어), **trycua/cua**(Rust +135 — 컴퓨터 사용 드라이버·벤치마크, NOCA와 겹침), **grapedjuice/ytm-rs**(Rust +344 — YouTube Music 데스크톱), **twbs/bootstrap**(+16), **vitejs/vite**(+158), **immich-app/immich**(+213), **sansan0/TrendRadar**(+53), **elie222/rakazo**(+102 — Grok Bot 대안), **l0ng-ai/openidea**(TS +227 — IntelliJ IDEA 스타일 IDE를 Rust로 다시), **THU-MAIC/OpenMAIC**(+302), **ag-ui-protocol/ag-ui**(+106), **readest/readest**(+53), **ZSeven-W/op-studio**(위 6절), **DayuanJiang/PecoFence**(Rust +91), **shadijhade/glint**(Rust +64), **wezterm/wezterm**(+47), **storytold/effectcraft**(Rust +42), **ZhuLinsen/daily_stock_analysis**(+708), **sirkirby/unifi-mcp**(+105), **QwenLM/Qwen3-TTS**(+79), **lcy362/agnes-video-generator**(+84), **MDX-Tom/gpt-instruct**(+126 — 탈옥 프롬프트), **usestrix/strix**(+206 — AI 침투 테스트, ARTEX·기존 보안 글과 겹침), **K-Dense-AI/scientific-agent-skills**(+154), **hacksider/Deep-Live-Cam**(+412 — 딥페이크), **fabio-rovai/open-ontologies**(+113), **bitxeno/atvloadly**(+8), **datawhalechina/Agent-Learning-Hub**(+41 — 학습 자료), **EricTechPro/super-board**(+60 — 10-29 이후 푸시 없음), **InukaAsith/TwinDesk**(+144 — 12-22 6절 후보), **21ar/open-ui**(Swift 2,655★·12-21 생성 — 라이선스 없음), **the-shop/mitnc**(NOASSERTION), **anthropics/rattle**(Rust 31,475★ — 12-17 생성 이후 푸시 없음, 12-20 글에서 언급). **오늘 코딩 에이전트 저장소 자체** — `anthropics/claude-code`(+136)·`openai/codex`·`anomalyco/opencode` 같은 공식 저장소는 늘 목록에 있어 별도로 다루지 않았다.

---

## 7. 참고 링크

- alibaba/open-code-review: https://github.com/alibaba/open-code-review · https://open-codereview.ai · https://huggingface.co/datasets/Alibaba-Aone/aacr-bench · npm https://www.npmjs.com/package/@alibaba-group/open-code-review · 릴리스 https://github.com/alibaba/open-code-review/releases/tag/v1.15.0 · `README.md` · `LICENSE` · `ASSURANCE_CASE.md` · `GOVERNANCE.md` · `ROADMAP.md` · `.github/SECURITY.md` · `package.json` · `internal/config/rules/rule_docs/`(71개) · `skills/open-code-review/SKILL.md` · `skills/open-code-review-delegate/SKILL.md` · `plugins/open-code-review/README.md` · `action.yml` · https://www.bestpractices.dev/en/projects/13328
- open-code-review X: @Ylj158852(https://x.com/Ylj158852/status/2135339567532126548) · @joaomaiadev(https://x.com/joaomaiadev/status/2135410179839611104) · @0xLorne94(https://x.com/0xLorne94/status/2135416668851474464) · @ZionL54543(https://x.com/ZionL54543/status/2135421860175139130) · @villca_villegas(https://x.com/villca_villegas/status/2135493079247265844) · @tsai_stone(https://x.com/tsai_stone/status/2134850460960047193) · @ddny09(https://x.com/ddny09/status/2134818106342314246)
- citrolabs/ego-lite: https://github.com/citrolabs/ego-lite · https://lite.ego.app · https://lite.ego.app/document/ · 릴리스 https://github.com/citrolabs/ego-lite/releases/tag/v2.3.0 · `README.md` · `README.ko.md` · `LICENSE` · `plugins/ego/skills/ego-browser/SKILL.md` · `plugins/ego/skills/ego-browser/references/install.md` · `references/install-macos.md` · `scripts/install.sh` · `package/ego-browser/` · `docs/ego-browser-skill-command.md`
- ego-lite X: @anudeepadi(https://x.com/anudeepadi/status/2135134786653966389) · @marktopper(https://x.com/marktopper/status/2135289705524605169) · @ego_lite 보안 업데이트(https://x.com/ego_lite/status/2135061495189065876) · @beautysheep1(https://x.com/beautysheep1/status/2134824675070837066)
- earendil-works/pi: https://github.com/earendil-works/pi · https://pi.dev · https://pi.dev/docs/latest · https://pi.dev/roam · npm https://www.npmjs.com/package/@earendil-works/pi-coding-agent · 릴리스 https://github.com/earendil-works/pi/releases/tag/v1.11.0 · `README.md` · `LICENSE` · `SECURITY.md` · `.npmrc` · `packages/coding-agent/docs/containerization.md` · `packages/coding-agent/docs/extensions.md` · `packages/coding-agent/docs/skills.md` · `packages/coding-agent/docs/packages.md` · `apps/roam/README.md` · https://github.com/badlogic/pi-share-hf
- Pi X: @badlogicgames(https://x.com/badlogicgames/status/2135513266667323884) · @Tyr_Nippon(https://x.com/Tyr_Nippon/status/2135493558883025009) · @__su888(https://x.com/__su888/status/2135500377050980453) · @YosemiteRangerX(https://x.com/YosemiteRangerX/status/2135499456833540578) · @james_frkn_carr(https://x.com/james_frkn_carr/status/2135490274558427345) · @mauroziuxSV(https://x.com/mauroziuxSV/status/2135461025390448845) · @samwhoo(https://x.com/samwhoo/status/2135459171046699369) · @AIWire_sh(https://x.com/AIWire_sh/status/2135516081058140648) · @ContextWindow(https://x.com/ContextWindow/status/2135512354054152294) · @ahmedelgabri(https://x.com/ahmedelgabri/status/2135512339638325644) · @csshsh(https://x.com/csshsh/status/2135511777727091098) · @zujingpgg(https://x.com/zujingpgg/status/2135513555994894441) · @DanielGri(https://x.com/DanielGri/status/2135513419843596428)
- 6절 참고: ZSeven-W/op-studio https://github.com/ZSeven-W/op-studio(https://op.zseven.tech) · Bndrwe/bob https://github.com/Bndrwe/bob · vercel-labs/skills https://github.com/vercel-labs/skills · openai/codex-plugin-cc https://github.com/openai/codex-plugin-cc · wheresryan22/anatomy https://github.com/wheresryan22/anatomy · brijr/gui https://github.com/brijr/gui · aoci-spec/aoci-code https://github.com/aoci-spec/aoci-code · huizhi-ai/AI-IAM https://github.com/huizhi-ai/AI-IAM · openai/jillclimb https://github.com/openai/jillclimb · xzx34/PaperDraw https://github.com/xzx34/PaperDraw · TiElixir/blender-anything https://github.com/TiElixir/blender-anything · @lunkertw 12-22 라운드업(https://x.com/lunkertw/status/2135501122408476743) · @DailyAIObserver context-mode(https://x.com/DailyAIObserver/status/2135507008233365687)
- 같은 주제의 지난 글: 12-22 MengTo/Skills·NOCA·agent-governance-toolkit · 12-21 ECC·jcode·reverse-api-engineer · 12-20 caveman·Pascal Editor·Mimik · 12-19 cinetic·cloudroom·anarlog · 12-18 gemini-skills·magpie·Humanoit · 12-17 claude-code-best-practice·explainer-video·Physika · 12-16 Skill Seekers·Decepticon·Horizon · 12-15 TokenEconomizer·blender-skills·youtube-agent-skill · 12-14 claude-animated-shorts·wigolo·llmfit · 12-13 Concat·ARTEX·pixelcore · 12-12 Ponytail·Cloudflare security-audit·GenOffice · 12-11 tear·Hindsight·threejs-game-skills · 12-10 Context Mode·awesome-design-md·ffmpeg-skill · 12-09 Orca·oMLX·last30days · 12-08 AutoClip·Chrome DevTools MCP·Archify · 12-07 fframes·Forma·OpenUI · 12-06 Claude Code·Codex 인기 스킬·플러그인 · 12-05 사내 코드·메신저 온보딩 29선 · 12-01 Leonxlnx/taste-skill·UI UX Pro Max
