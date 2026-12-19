---
image: "https://flylikeb.github.io/archive/assets/covers/agent-workflows.webp"
title: "토큰은 덜 쓰고 · 집은 브라우저에서 짓고 · 클릭은 단계별 가이드로 남기는 세 가지 — caveman · Pascal Editor · Mimik (2026-12-20)"
archive_category: agent-workflows
date: 2026-12-20
summary: "코딩 에이전트가 덜 말하고 덜 읽게 하는 스킬 + 로컬 프록시 Caveman(JuliusBrussee/caveman, Apache-2.0, 스타 127,662, 오늘 Go 트렌딩 +193, v5.1.0 — README 주장 세션 비용 -42.9%는 과제당 n=1 통제 벤치마크, CLI 사용 통계 기본 전송·Auto는 무료 계정 필요), 브라우저에서 3D 건물·방을 짓고 로컬 CLI·MCP로 에이전트가 같은 장면을 읽고 고치는 Pascal Editor(pascalorg/editor, 코드 MIT·번들 에셋 별도, 스타 26,394, 오늘 TS 트렌딩 +58, @pascal-app/cli 1.1.6 — 호스팅 MCP·AI는 크레딧(무료 개인 1일 150), 로컬 서비스는 에이전트 클라이언트 하나만), 클릭과 입력을 따라가 주석 스크린샷이 붙은 단계별 가이드를 만들고 Markdown·DOCX·PDF·비디오로 내보내는 로컬 우선 도구 Mimik(westpoint-io/mimik, MIT, 스타 2,709, 오늘 TS 트렌딩 +261, 확장 v1.8.0·데스크톱 1.4.0 — 맥 데스크톱 앱은 아직 없음, Smart blur는 iframe·shadow DOM을 못 가림) — 2026-12-20 08:20~08:40 KST에 저장소·라이선스·스타·릴리스·설치·주의점을 직접 확인했다."
tags: ["caveman", "JuliusBrussee", "토큰 절약", "로컬 프록시", "Claude Code", "Codex", "에이전트 스킬", "Apache-2.0", "Pascal Editor", "pascalorg", "3D 건축", "평면도", "BIM", "WebGPU", "React Three Fiber", "MCP", "MIT", "Mimik", "westpoint-io", "가이드 생성", "스크린샷", "로컬 우선", "브라우저 확장", "문서화"]
---

# 토큰은 덜 쓰고 · 집은 브라우저에서 짓고 · 클릭은 단계별 가이드로 남기는 세 가지 — caveman · Pascal Editor · Mimik (2026-12-20)

- **무엇을 정리했나**: 2026-12-18~20 GitHub 트렌딩과 X에서 다시 당겨진 것 중, (1) **코딩 에이전트가 덜 말하고 덜 읽게 하는 스킬 + 로컬 프록시**(JuliusBrussee/caveman), (2) **브라우저에서 3D 건물·방을 짓고 에이전트가 MCP·CLI로 같은 장면을 읽고 고치는 쪽**(pascalorg/editor, Pascal Editor), (3) **클릭과 입력을 따라가 주석 달린 스크린샷이 붙은 단계별 가이드를 만드는 로컬 우선 도구**(westpoint-io/mimik, Mimik) — 자리가 서로 겹치지 않는 셋을 골랐다.
- **확인 시각**: 2026-12-20 08:20~08:40 (KST) = 2026-12-19 23:20~23:40 (UTC). 스타·포크·열린 이슈·구독(워처)·라이선스·생성일·최근 푸시·최근 커밋·릴리스·기여자 수는 이 시각 `gh api`로 직접 읽은 값이고, 트렌딩 항목·'오늘' 증가분은 같은 시각 `github.com/trending`의 전체·TypeScript·Python·Rust·Go·JavaScript 일간 목록에서 읽었다. 기능·설치·주의점은 세 저장소의 README와 문서·매니페스트·릴리스 노트·`ASSETS.md`·`SECURITY.md`·`HONEST-NUMBERS.md`를 직접 열어 확인했다. 웹 가격·약관은 `editor.pascal.app/pricing.md`·`editor.pascal.app/llms.txt`·`docs/developers/mcp.md`를 같은 시각 읽었다.
- **표기**: **저장소 주장**은 README·문서·릴리스 노트에 적힌 값, **제3자**는 다른 사람이 써서 남긴 X 게시물·기사, **직접 확인**은 이 글에서 API·저장소 파일로 확인한 값이다. 성능 수치는 전부 **저장소가 밝힌 값**이며 이 글에서 재현한 것이 아니다.
- **X 검색은 이번 실행에서 정상 동작했다**(`xsearch`, 12-17~12-21 창). X는 후보를 찾고 반응을 보는 데만 썼고, 숫자·라이선스는 전부 저장소에서 다시 읽었다. X에서 본 값이 저장소 값과 다르면 저장소 값만 적었다.
- **중복 제외**: 이미 정리한 것은 뺐다 — 오늘 트렌딩 상단에 다시 올라온 **Leonxlnx/cinetic**(전체·TS +1,319, 어제 12-19 글)·**mattpocock/skills**(전체 +1,170, 12-06·12-07 글)·**fastrepl/anarlog**(전체 +598, 어제 글)·**google-gemini/gemini-skills**(+464, 12-18 글)·**Leonxlnx/taste-skill**(JS +438, 12-01 글)·**openai/plugins**(JS +434, 12-06 글)·**yetone/magpie**(Go +274, 12-18 글)·**anomalyco/opencode**(Rust +337, 여러 글에서 언급)·**aquasecurity/trivy**(Go +242, 12-06·12-19 글)·**commaai/openpilot**(+383, 12-17~19 글 언급)·**NVIDIA/physicsnemo**(+305, 12-19 글 언급)·**dagger/dagger**(+2, 12-06 글)·**0x4m4/hexstrike-ai**(+334, 12-19 글에서 확인해 뺀 것)·**betterleaks/betterleaks**(Go +128, 12-06 글에서 언급)·**ahujasid/mcp-for-blender**(Python +197 — 12-15 글에서 브리지로 소개한 `ahujasid/blender-mcp`가 이름을 바꾼 같은 저장소라 제외). 오늘 후보로 올렸다가 자리가 겹쳐 뺀 것(`Bndrwe/bob`, `anthropics/rattle`, `Javis603/token-monitor`, `tobi/qmd`, `google/GNM`, `sickn33/agentic-awesome-skills`, `HiveForensics-AI/knolo-core` 등)은 6절에 적었다.
- **성격**: 순위나 통계가 아니다. 24~48시간 안에 확인된 것 중 성격이 겹치지 않는 셋을 골라, "무엇을 대체하고, 어떻게 깔고, 어디서 깨지는지"만 적었다.

---

## 1. 한 줄 결론

- 셋은 서로 다른 자리에 놓인다. **caveman은 에이전트가 쓰는 토큰의 자리**(에이전트가 말하는 방식·읽는 양·고르는 모델을 스킬과 로컬 프록시로 한꺼번에 줄여 코드는 그대로 두고 원문은 되찾게 함), **Pascal Editor는 공간을 짓는 자리**(브라우저·로컬·셀프호스트에서 집·방의 벽·바닥·천장·문·창·가구를 짓고, 사람과 에이전트가 MCP로 같은 장면을 읽고 고침), **Mimik은 화면의 절차를 문서로 남기는 자리**(클릭·입력·단축키를 따라가 주석 스크린샷이 붙은 단계별 가이드를 만들고 Markdown·DOCX·PDF·HTML·GIF·영상으로 내보냄).
- **라이선스는 셋 다 깔끔해 보이지만, 딸린 조건이 있다.** caveman은 **Apache-2.0**(3.0.0부터 저장소 전체 — 스킬·CLI·프록시·MCP·확장까지; 3.0.0 이전 릴리스는 그때 약관을 유지하고, MIT였던 부분의 고지는 `LICENSE-MIT`에 남아 있음). 다만 **Caveman Cloud는 저장소 밖의 별도 상용 서비스**이고 "Caveman"과 바위 로고는 상표다. Pascal Editor는 **코드만 MIT**이고, `ASSETS.md`가 번들 3D 모델·PBR 텍스처·아이콘·데모 장면·녹음 오디오와 호스팅 카탈로그 자산은 MIT가 아니라고 못 박는다(일부는 "No licence recorded yet", 재배포 금지). Mimik은 **MIT** © Westpoint다.
- **"값을 치르는 자리"가 셋 다 다르다.** caveman은 **무료**다 — 스킬·로컬 프록시는 내 키·내 구독으로 돌고, **Auto(모델·추론 강도 자동 선택)** 만 무료 Caveman Cloud 계정이 필요하며, 따로 운영되는 Caveman Cloud는 "내가 만드는 에이전트"용 별도 상용 호스팅 서비스다. Pascal Editor는 **짓고 고치고 공유하는 것은 무료**이고, 로컬 CLI·로컬 MCP는 계정도 API 키도 필요 없다. 돈이 드는 것은 **호스팅 쪽의 AI·Studio 렌더·사이트 정보·사진 분할**로 크레딧을 쓴다 — 무료 개인 계정은 **1일 150크레딧**, Starter **$10/워크스페이스/월(2,000크레딧)**, Pro **$100/월(25,000)**, Max **$200/월(100,000)**, 크레딧 팩 **$0.02/크레딧**. Mimik은 **도구 자체는 무료·계정·텔레메트리 없음**이고, 선택 기능(AI 설명·음성 받아쓰기·영상 보이스오버)만 **내 OpenAI·Anthropic·Groq·ElevenLabs 키**를 쓴다.
- **"오늘 뜬 것"의 근거가 셋 다 다르다.** caveman은 오늘 **Go 일간 목록에 +193**으로 보이고, X에서 12-18~19에 중국어·영어 요약 게시물이 여러 건 붙었다. Pascal Editor는 오늘 **TypeScript 목록에 +58**이고, X에서는 12-18~19에 중국어권 게시물들이 "브라우저에서 무료로 3D 건물을 짓고 Codex·Claude Code·Cursor를 MCP로 붙인다"는 각도로 연달아 올라왔다. Mimik은 오늘 **TypeScript 목록에 +261**로 셋 중 증가 폭이 가장 크고, X에서는 12-18 20:27 UTC에 소개 게시물 하나가 확인됐다.
- **"오늘 바로 해 볼 수 있는 것"은 caveman**이다. Node.js 22.13+가 있으면 `npx @caveman-ai/cli@latest` 한 줄로 설치가 끝나고, "짧게만 답하게" 원하면 스킬만 `npx skills add JuliusBrussee/caveman -g`로 넣으면 된다. 다만 README가 말하는 절감은 대부분 **입력(프록시)** 쪽이고 말투 스킬만으로는 차이가 작으니, 자기 과제로 A/B를 해 보고 유지할지 정해야 한다. Pascal Editor는 `npx @pascal-app/cli editor` 한 줄로 로컬 에디터와 MCP 서비스가 뜨고(웹 런타임을 버전당 한 번 내려받음), Mimik은 Chrome·Firefox·Edge 스토어에서 확장을 바로 깔 수 있다.
- **유지보수 온도**: caveman은 2026-04-04 생성 후 "장난으로 시작해 10만 스타를 넘긴"(README) 저장소로, 최신 릴리스 **v5.1.0(11-30)**, 기본 브랜치 최근 커밋 **12-08 11:03 UTC**(푸시 기록은 12-16 05:14 UTC), 열린 이슈 192건, 기여자 30명이다. Pascal Editor는 2025-10-16 생성 후 **12-19 06:06 UTC까지 매일 커밋**이 이어지고(30명·열린 이슈 74건) npm 패키지·CLI 모두 **1.1.6**이다. Mimik은 2026-03-20 생성, 최신 릴리스 **확장 v1.8.0·데스크톱 v1.4.0(12-15)**, 최근 커밋(12-18)은 의존성 봇 커밋이고 기여자 13명·열린 이슈 10건이다.

| | caveman | Pascal Editor | Mimik |
|---|---|---|---|
| 하는 일 | 코딩 에이전트가 덜 말하고 덜 읽게 하는 스킬 + 로컬 프록시 | 브라우저·로컬·셀프호스트에서 3D 건물을 짓고 에이전트가 MCP로 같은 장면을 읽고 고침 | 클릭·입력을 따라가 주석 스크린샷 단계별 가이드를 만들고 내보냄 |
| 형태 | 스킬 + CLI/로컬 프록시(Go) + Claude Code·Codex 플러그인·확장 | React Three Fiber·WebGPU 웹 에디터 + CLI + MCP 서버 + npm 패키지 | 브라우저 확장(Chrome·Firefox·Edge) + 데스크톱 앱(Windows·Linux) |
| 스타 (12-20 08:3x KST) | **127,662** | **26,394** | **2,709** |
| 라이선스 | **Apache-2.0** (3.0.0부터; Caveman Cloud는 별도 상용) | **MIT** (코드만; 번들 3D 에셋·녹음은 별도) | **MIT** |
| 저장소 생성 | 2026-04-04 | 2025-10-16 | 2026-03-20 |
| 최근 커밋 (UTC) | 2026-12-08 11:03 (main) | 2026-12-19 06:06 | 2026-12-18 20:12 (의존성 봇) |
| 최신 릴리스 | **v5.1.0** (11-30) · bin-v5.1.0 (자산 58개) | **@pascal-app/cli@1.1.6** (11-17) | **Extension v1.8.0** · **Desktop v1.4.0** (12-15) |
| 오늘 트렌딩 | Go 목록 **+193** | TypeScript 목록 **+58** | TypeScript 목록 **+261** |
| 요구 사항 | Node.js 22.13+ (CLI·프록시), 스킬은 Node 18+ | Node.js `^22.23.4 \|\| ^24.22.1 \|\| >=26.12.1` (CLI) | Chrome·Firefox·Edge 확장 / Windows·Linux x86_64(X11) 데스크톱 |
| 한 줄 위험 | CLI 사용 통계 기본 전송·Auto는 질문을 Caveman Cloud로 전송·벤더 자체 측정 | 번들 에셋 라이선스 별도·로컬 MCP는 한 번에 에이전트 클라이언트 하나 | 맥 데스크톱 없음·Smart blur 구조적 사각지대·AI 기능은 내 API 키 |

---

## 2. caveman — 에이전트가 덜 말하고 덜 읽게 하는 스킬과 로컬 프록시

**저장소**: https://github.com/JuliusBrussee/caveman · **문서**: https://docs.caveman.so/caveman · **분류**: agent-workflows · **만든 사람**: Julius Brussee (`JuliusBrussee`)

### 2-1 무엇인가

- README 첫 문장은 이 저장소의 전부를 농담으로 말한다: *"why many token when few do trick — Caveman make your AI agent say less and read less. Code stay exact. Brain still big."* — **코딩 에이전트의 답을 짧게(comic "원시인 말투" 규칙으로) 만들고, 에이전트가 읽는 로그·코드·diff·JSON·테스트 출력을 모델에 들어가기 전에 줄여 준다. 코드·명령·경로·오류 메시지는 글자 그대로 두고, 줄인 원문은 디스크에 남겨 필요하면 에이전트가 되찾게 한다.**
- 2026년 4월 장난으로 시작한 프로젝트가 10만 스타를 넘겼다고 README가 적는다. 현재는 **여섯 덩어리("Six rocks")** 다. README·`LICENSING.md`·`SECURITY.md`·`docs/HONEST-NUMBERS.md`에서 직접 확인한 내용은 이렇다.

| 덩어리 | 하는 일 | README가 밝힌 측정값 |
|---|---|---|
| **Say less** — 말투 | 답을 먼저, 한 문장에 한 생각(항공 정비 매뉴얼용 통제 영어 ASD-STE100에 기댄 20단어·능동태 규칙), 뜻은 안 떨어뜨림(`not`·`never`·`no`·`only`·숫자·단위 유지), 코드·명령·경로·오류는 원문 그대로, 보안 경고·되돌리기 어려운 동작·헷갈리는 사용자에는 평문. **사용자 프롬프트는 절대 다시 쓰지 않는다.** `/caveman`·`/ultracave`·`/megacave` | "`Answer concisely.`" 대조군 대비 출력 토큰 중앙값: `/caveman` 3%↓, `/ultracave` 35%↓(n=10, claude-opus-5-5, 한 번 실행) |
| **Read less** — 읽기(프록시) | `trim-2`: caveman 안의 **3.6 MB 로컬 모델**이 질문을 읽고 각 도구 출력에서 답에 필요한 줄만 남김(같은 바이트·같은 순서, 접은 구간엔 검증된 요약). 이전 도구 출력 접기, 반복 줄 접기, 도구 목록 축소, 프로바이더별 캐시 설정. **원문은 전부 디스크에 남고 에이전트가 `caveman_retrieve`로 되찾음** | 32개 과제(Claude Code, `claude-sonnet-5-5`, 직접 대 직접+`trim-2`, 캐시 무효화 0): **통과 32/32**, 세션 입력 토큰 2,447,108 → 2,047,020(**-16.3%**), 세션 비용 $1.6615 → $0.9482(**-42.9%**), 프로바이더 캐시 쓰기 -57.2%, 복구 3회 |
| **Auto** — 모델·강도 선택 | 에이전트 모델 선택기에 "Auto"가 생기고, 질문마다 모델과 추론 강도를 고름. `caveman login`(무료 계정) 필요, `caveman providers add openai`로 모델 추가 | 85개 과제(SWE-Interact·SWE-Together, 과제당 한 번): Opus 5.5 xhigh 44.3% 해결·$7.83·중앙 35.2분 → Auto 43.7%·$3.59·15.9분(Claude 모델만), **0.46× 비용** — "중간 결과, 점수 차 ±7은 구분 불가" |
| **Blocks** — 코드 모드 | 에이전트가 쓴 스크립트를 저장소에 남겨 다음 세션에서 다시 쓰게 함. 8개 블록(`json-peek`·`jsonl-stats`·`test-summary`·`first-error`·`wait-for`·`grep-defs`·`http-json`·`replace-in-file`) | `go test -v ./...` 326개 테스트: 원본 10,561 토큰 → 지금 흔한 `\| tail -20` 397 토큰 → `test-summary` **76 토큰**. `grep-defs`는 그냥 grep에 지는 행 그대로 공개 |
| **Waste fixes** | `caveman learn`이 디스크에 이미 있는 에이전트 기록에서 토큰을 많이 쓰는 곳을 순위로 보여 주고, 일시정지 중 Anthropic 프롬프트 캐시를 따뜻하게 유지 | "Not yet / 아직 측정 안 함"으로 표시 |
| **Browse** | `caveman browse <url>`: 에이전트에게 주는 웹 페이지를 압축 | 200행 표 Playwright 스냅샷 15,704 → **121 토큰**(질문이 있을 때), 작은 폼은 2.3배 손해 |

- **에이전트 안에서 쓰는 것들**(README "Commands"·`skills/` 폴더 직접 확인): `/caveman`·`/ultracave`·`/megacave`(말투), `/caveman-commit`(한 줄 Conventional Commit), `/caveman-review`(한 줄에 발견 하나), `/caveman-compress <file>`(CLAUDE.md 같은 메모리 파일을 줄이고 백업), `/caveman-stats`(이 세션의 실제 토큰 사용), `/caveman-help`. 그 밖에 부르는 즉시 스킬/패턴으로 `cavecrew`(조사·수정·리뷰 서브에이전트 3종)와 `investigate-first`·`lean-build`·`surgical-patch`·`safe-refactor`·`migration`·`verify-and-stop`이 `skills/` 아래에 있다.
- **지원 에이전트**: README 배지는 "30+ agents"이고, `INSTALL.md`는 Claude Code·Codex·Gemini CLI·Cursor·OpenCode 등을 행별 설치 명령과 함께 표로 적는다. CLI의 `caveman claude`로 `codex`·`gemini`·`opencode`·`aider`·`kilo`·`qwen`·`hermes`·`openclaw`·`pi` 등을 caveman을 씌워 시작할 수 있다고 README가 적는다.
- **Caveman Cloud와 Caveman Code**(저장소 밖): README는 "내가 만드는 에이전트"에 관측·평가·자동 절감을 붙이는 별도 상용 호스팅 서비스 `Caveman Cloud`를 따로 안내하고, 맥용 무료 앱 `Caveman Code`도 소개한다(맨 위 배너: "Terminal-Bench 4 과제당 해결 비용 Codex보다 21% 저렴 — GPT-6.1 Sol $1.21 vs $1.52, 192회 중 둘 다 90회 해결; 측정용 빌드이고 배포 앱은 벤치 설정 셋을 끈 같은 하네스" — 전부 **저장소 주장**이다).

### 2-2 규모·상태 (직접 확인)

| 항목 | 값 |
|---|---|
| 스타 / 포크 / 열린 이슈 / 워처 | **127,662** / 7,491 / **192** / 266 |
| 라이선스 | **Apache-2.0** (`LICENSING.md`: 3.0.0부터 스킬·CLI·SDK·미들웨어·확장·Engine·Proxy·Browse·MCP·shrink·cavemem까지 저장소 전체; 3.0.0 이전 릴리스는 그때 약관, MIT 부분 고지는 `LICENSE-MIT`) |
| 기여자 수 | **30명** (`contributors` API) |
| 주 언어 / 저장소 크기 | Go · `size` 25,618 KB — 약 **25 MB** |
| 저장소 생성 | 2026-04-04 10:03 UTC |
| 최근 커밋 / 최근 푸시 | **2026-12-08 11:03 UTC** `c5fea1e` "fix(catalog): recheck historical Sonnet price attestations (#1670)" / 2026-12-16 05:14 UTC (다른 브랜치 커밋 포함) |
| 최근 커밋 (앞 3건) | 12-08 11:03 가격 증빙 재확인 · 12-08 05:22 만료되는 프로바이더 가격 증빙 갱신 · 12-05 04:52 문서: 엔진 명칭 정리 |
| 최신 릴리스 | **v5.1.0** (2026-11-30 05:32 UTC) · **bin-v5.1.0** (05:09 UTC, 자산 58개) · v5.0.0 (11-29 11:20 UTC) · bin-v5.0.0 (10:46 UTC, 자산 58개) |
| 매니페스트 버전 | `package.json` **5.1.0** (`caveman-installer`, `engines.node >=18`) |
| 오늘 트렌딩 | Go 일간 목록에 **+193** (08:2x KST 목록) |
| 홈페이지 | https://docs.caveman.so/caveman — HTTP 200 |

- **오늘 다시 당겨진 이유는 X와 "월간 목록" 쪽이다.** 12-18 06:08 UTC @dls_c9가 "오늘 GitHub에서 다시 훑은 5개"로 headroom·caveman 등을 소개했고, 12-19 11:42 UTC @Anoyroyc는 "매일 쓰는 Claude Code 스킬 5개" 목록에 caveman을 넣었고, 12-19 12:35 UTC @Chenfacai0는 "Go 월간 목록 6위, 스타 약 13만, 여섯 덩어리, 세션 비용 -42.9%는 README 인용"이라고 길게 요약했으며, 12-19 14:00 UTC @BuBuildsAI는 "답만 짧게 원하면 스킬 형태(`npx skills add JuliusBrussee/caveman -g`)면 충분, Apache-2.0"이라고 적었다. 12-18 14:30 UTC @Big_Brain_Ape는 "63 토큰으로 말할 걸 20 토큰으로, 출력·로그·diff·테스트 출력을 줄이고 코드는 그대로·원문 복구 가능"으로 소개했다. **월간 순위·"약 13만" 같은 값은 제3자 게시물 표현**이고, 이 글의 숫자는 저장소 값이다.
- **릴리스는 11-30이 마지막이고 기본 브랜치 커밋은 12-08에 멈춰 있다.** 다만 같은 기간 다른 브랜치 푸시는 12-16까지 이어졌고(`pushed_at`), 저장소의 `automation/*` 브랜치들이 많이 보인다. "지금 받는 v5.1.0"을 전제로 봐야 한다.

### 2-3 설치와 첫 사용

```sh
# 1) 기본 — CLI·로컬 프록시·스킬을 한 번에 (Node.js 22.13+, Mac·Linux·Windows)
npx @caveman-ai/cli@latest
#    → 설치된 에이전트와 로그인을 찾아 무엇을 바꿀지 보여 주고 Enter로 진행.

# 2) 말투(스킬)만 원할 때 — 프록시 없이
npx skills add JuliusBrussee/caveman -g
#    에이전트에서 /caveman (Codex는 $caveman), 멈추려면 "stop caveman"

# 3) Claude Code 플러그인 (플러그인 마켓 안에서)
/plugin marketplace add JuliusBrussee/caveman
/plugin install caveman@caveman

# 4) Gemini CLI 확장
gemini extensions install https://github.com/JuliusBrussee/caveman

# 5) 모든 에이전트 한 번에 + Claude Code 상태줄 배지 (설치 스크립트, v5.1.0 태그 고정)
curl -fsSL https://raw.githubusercontent.com/JuliusBrussee/caveman/v5.1.0/install.sh | bash
#    미리 보기: ... | bash -s -- --dry-run

# 6) 되돌리기
npx -y github:JuliusBrussee/caveman -- --uninstall   # npm 12+는 --allow-git=root 추가
npx skills remove JuliusBrussee/caveman -g           # 스킬만 넣었다면
```

- 설치 뒤 터미널 명령: `caveman claude`(에이전트를 caveman과 함께 시작), `caveman status`(켜진 것·닿는 에이전트), `caveman on/off <이름>`(output·input·waste-fixes·routing·scripts·browse), `caveman login`(무료 계정, Auto 켜기), `caveman learn`(토큰을 어디에 쓰는지), `caveman trial -- claude`(내 작업으로 A/B), `caveman shrink -- pnpm test`(시끄러운 명령 출력 압축), `caveman stats`, `caveman doctor`.
- 끄는 스위치: 개별 기능은 `caveman off <rock>`, 설정 파일 `~/.caveman/caveman.yaml`의 `trim_level: off`·`epoch_compact: off`·`savings_profile: standard`, 텔레메트리는 `caveman telemetry off` 또는 `DO_NOT_TRACK=1`.
- 설치 프로그램은 에이전트별 **네이티브 설치 경로**(플러그인·확장·규칙 파일·`npx skills add`)를 쓰고, Claude Code 훅·상태줄 배지와 Codex 세션 시작 훅을 붙인다. `caveman-shrink` MCP 미들웨어는 `--with-mcp-shrink`를 줘야 할 때만 붙는다(README "What it does"). 설치 스크립트는 "보지 않고 셸로 파이프"하는 방식이므로, 필요하면 내려받아 읽고 실행하라고 `INSTALL.md`도 말한다(훅 파일은 같은 태그의 SHA-256 목록으로, 런타임 바이너리는 CLI에 박힌 키로 서명된 체크섬 목록으로 검사).

### 2-4 왜 쓸 만한가

- **에이전트 세션 비용에서 큰 몫은 "읽는 양"이다.** README의 32과제 표에서 출력 말투가 아니라 프록시(`trim-2`)가 도구 출력을 회선에서 85.7% 줄여(307,140 → 43,972 `o200k_base` 토큰) 세션 입력 토큰 -16.3%, 캐시 쓰기 -57.2%, **비용 -42.9%**를 냈다고 한다. README 스스로 강조하듯 시스템 프롬프트·도구는 프롬프트 캐시에 따뜻하게 남고 새 도구 출력은 캐시 쓰기(1.25×)라, 입력 토큰 감소보다 비용 감소가 큰 구조다.
- **외부 실험도 말투 쪽은 지지한다.** README가 인용한 Adobe Research 논문(arXiv 2606.24083, CAVEWOMAN — 8개 모델에서 1.4~2.4배 비용 절감), JetBrains 블로그(실제 코딩 과제 86개 짝지은 A/B, 출력 토큰 8.5% 감소, 품질 차이는 측정되지 않음 p=0.82), Elasticsearch Labs(응답 토큰 63.6% 감소, "정보 손실 없음")가 있다. 이 글에서 논문·블로그 원문을 직접 열어 검증한 것은 아니고 **README가 인용한다는 사실만 확인**했다.
- **한 번 설치하면 "평소처럼 `claude`·`codex`"만 쳐도 적용된다.** CLI가 에이전트와 로그인을 찾아 네이티브 경로로 붙고, `caveman status`·`caveman off`로 기능별로 끌 수 있다. **여섯 덩어리가 각자 스위치를 갖고 한꺼번에 켜진다**는 점이 "플러그인 하나 더"와 갈리는 지점이다.
- **원문 복구가 설계에 들어 있다.** 줄인 결과를 보내기 전에 원문을 로컬 CCR 저장소에 남기고, 에이전트가 필요할 때 `caveman_retrieve`로 꺼낸다(SECURITY.md "Recovery originals stay in local CCR storage"). "압축하다 중요한 한 줄을 잃었다"는 위험을 줄이는 장치다.
- **이전 글과의 차이**: 12-10 **Context Mode**는 도구 출력을 로컬 SQLite에 쌓고 필요한 조각만 MCP로 돌려주는 플러그인이었고, 12-15 **TokenEconomizer**는 세션을 거듭하며 저장소에 맞는 규칙·도구·루프를 학습해 요금을 깎는 Microsoft Research 플러그인이었다. **caveman은 그보다 앞단에서 — 에이전트와 프로바이더 사이에 로컬 프록시로 앉아** 응답 말투·입력 압축·모델 라우팅·반복 스크립트를 한꺼번에 다룬다. 다만 "도구 출력을 줄인다"는 부분은 Context Mode와 분명히 겹치므로, 이미 Context Mode나 TokenEconomizer를 쓰고 있다면 겹치는 몫을 비교해 한쪽으로 정하는 게 낫다.

### 2-5 주의점

- **README의 큰 숫자는 "통제 벤치마크(과제당 n=1)"이고, 저장소도 그렇게 말한다.** 32과제 표 아래: *"Honest part: controlled benchmark (n=1 per task on Sonnet 5.5), not production billing."* 실패 닫힘 대조(전체 파일 리뷰)는 비용 **-2.5%**(손해)가 났고, 복구 3회(법무·금융)도 합계에 포함돼 있다. `docs/HONEST-NUMBERS.md`는 더 직설적이다 — **말투 스킬 자체는 입력을 0% 줄이고**, 입력 비용을 더하며(규칙 약 1,160 입력 토큰), "`Answer concisely.`" 대조군 대비 절감은 `/caveman` 3%·`/ultracave` 35%·`/megacave` 9% 중앙값(n=10, 단일 실행)이고, **의미·기술적 동등성은 증명되지 않았다**(질문 게시판 #145 "짧은 코딩 Q&A에서 순손실", #506 "Copilot은 요청당 과금이라 짧아져도 절감 없음", #550 "Cursor A/B 한 번은 caveman 430만 토큰 vs 없이 100만 토큰, 시간 2배 — 재현 불가라 규칙 재주입·재시도·캐시 회계가 출력 절감을 덮을 수 있다는 결론만 안전"). **같은 과제로 프로바이더 청구서를 보고 직접 A/B하라**는 것이 저장소의 권고다.
- **Auto의 "0.46×"는 중간 결과다.** 85과제 중 절반만 돈 중간 실행이고, Opus 5.5 xhigh와 점수 차 ±7은 동점과 구분할 수 없다고 README가 먼저 적는다. "절감 대부분은 쉬운 질문에서 강도를 낮춘 것"이라고 밝히며, "이미 Opus medium을 쓴다면 기대만큼 작을 것(측정 전)"이라고 적는다. Auto는 `caveman login`으로 무료 계정에 로그인해 **[Auto]를 고를 때만** 켜지고, 요청마다 최신 질문(에이전트가 붙인 CLAUDE.md·메모리·@멘션 포함), 그 전 질문, 마지막 답의 끝부분, 도구 이름·effort·헤더, 이전 토큰 수를 Caveman Cloud로 보낸다(무료 플랜은 라우팅 개선 목적으로 보관할 수 있다; `caveman off routing`으로 중단).
- **CLI 사용 통계는 기본 켜짐이다.** 명령 실행·토큰 수·blocks 사용 횟수·임의 설치 ID·OS·IP를 보내고(프롬프트·코드·경로·스크립트는 안 보냄), `SECURITY.md`는 IP를 90일 뒤 지우고 이벤트를 13개월 뒤 삭제한다고 적는다. **끄려면 `caveman telemetry off` 또는 `DO_NOT_TRACK=1`**(blocks 포함 영구 중지). "관리형 게이트웨이" 모드는 요청·응답이 Caveman Cloud를 경유하고, 실행한 저장소(`owner/name`)와 현재 브랜치 이름을 `x-cave-tags`로 보낸다(브랜치 이름에 사람·고객 이름이 있을 수 있으니 `CAVEMAN_WORK_TAGS=0`).
- **로컬 프록시는 요청 내용과 프로바이더 자격 증명을 다룬다.** 변환된 요청과 자격 증명은 내가 고른 프로바이더로 간다. waste-fixes의 "따뜻한 캐시"는 Anthropic 요청을 같은 바이트·같은 자격 증명에 `max_tokens: 0`·비스트리밍으로 한 번 더 보내며(메모리에 최대 1시간), 끄려면 `CAVEMAN_CACHE_WARM=off`·`caveman off waste-fixes`. 회사 기기·업무 계정에 붙이기 전에 이 경계를 먼저 봐야 한다.
- **라이선스·상표·상용 경계**: 3.0.0 이전 릴리스는 그때 약관(MIT 부분 + Business Source License 1.1 부분)을 유지하고, 3.0.0부터 저장소 전체가 Apache-2.0이다. `Caveman Cloud`는 저장소 밖의 별도 상용 소프트웨어이고 "Caveman"·바위 로고는 Julius Brussee의 상표다.
- **유지보수 관측**: 기여자 30명이지만 README는 "한 사람이 무료로 유지보수한다"고 적고, `SECURITY.md`도 응답 정책을 "계약상 SLA가 아닌 목표"로 적는다. 기본 브랜치 커밋이 12-08 이후 12일째 없고(다른 브랜치 푸시는 12-16), 열린 이슈 192건. **Blocks는 사전 공개(v0.1.0-rc.5)** 로 파이썬만·샌드박스 없음·별도 저장소(`caveman-ai/blocks`)다. 설치 스크립트가 여러 에이전트 설정과 훅을 자동으로 바꾸므로, 자기 환경의 변경 내역을 확인하고 쓰는 게 안전하다.

---

## 3. Pascal Editor — 브라우저에서 3D 건물을 짓고, 에이전트가 MCP로 같은 장면을 읽고 고치는 에디터

**저장소**: https://github.com/pascalorg/editor · **웹 에디터·문서**: https://editor.pascal.app · **분류**: agent-workflows(3D·디자인) · **만든 곳**: Pascal (Pascal Group Inc., `pascal.app`)

### 3-1 무엇인가

- README 첫 단락: *"Create and edit 3D building models in your browser, run Pascal locally with its CLI, or connect AI agents through the Model Context Protocol (MCP). Pascal Editor is a local-first, MIT-licensed building editor for architecture, engineering, construction, and operations (AECO) work."*
- **무엇을 그리나**: 부지(sites)·건물·층(levels)·벽·바닥(slabs)·지붕·개구부(문·창)·방·가구를 **편집 가능한 3D 요소**로 모델링한다. **3D 스캔을 참조 레이어로 깔고 그 위에 벽·문·창을 얹는 scan-to-BIM** 워크플로를 지원한다(README). 스택은 **React Three Fiber + WebGPU**이고, npm 패키지 **`@pascal-app/core`·`viewer`·`editor`·`nodes` 1.1.6**으로 뷰어·에디터를 내 앱에 넣을 수 있다. IFC 파일은 **`@pascal-app/ifc-converter`**가 부지·건물·층·벽·문·창·바닥·기둥·공간을 가능한 경우 네이티브 Pascal 노드로, 나머지는 선택 가능한 가져온 메시로 바꾼다.
- **사람과 에이전트가 같은 장면을 본다**(README·`docs/developers/mcp.md` 직접 확인): MCP 서버가 **에이전트에게 장면을 만들고·읽고·고치고·검증하고·저장하는 도구**를 준다. 변경은 에디터와 같은 프로젝트 저장소를 쓰므로, 에이전트가 고친 결과를 에디터에서 열어 계속 만질 수 있고, 에이전트는 검증 뒤 돌려주는 `editorUrl`을 남긴다. mcp.md의 절 이름이 에이전트가 하는 일을 그대로 보여 준다 — 노드 찾기·읽기, 표면 칠하기, 계단 짓기, 배럴·유리 지붕, 박공 처마 설정, 부지 읽기, 층 고르기, 1층 지정·지하 추가, Blender에서 오브젝트 만들기, three.js 디자인 변환, Architect에게 묻기, 가구 치수 확인.
- **두 갈래의 연결**(README·mcp.md 직접 확인):
  - **로컬(계정 없음)** — `npx @pascal-app/cli editor`가 에디터와 인증된 MCP 서비스를 띄우고, 프로젝트는 `~/.pascal/data/pascal.db`에 남는다. **아무것도 업로드하지 않고 Pascal 계정·API 키가 필요 없다.** `pascal mcp connect`는 계정 없이 붙는다.
  - **호스팅 워크스페이스** — `https://editor.pascal.app/api/mcp`(Streamable HTTP). 내 Pascal 계정·조직 안의 프로젝트를 쓰고 그 계정의 권한이 필요하다. Claude(웹·데스크톱·Claude Code)·ChatGPT·공식 Pascal Cursor 커넥터는 **브라우저 OAuth**로, 다른 호스팅 클라이언트는 **Pascal 설정에서 만든 API 키**로 인증한다. README는 "Pascal의 호스팅 OAuth 로그인이 Codex 클라이언트를 받지 않아 Codex 플러그인은 호스팅 서버를 추가하지 않는다"고 적고, 호스팅을 쓰려면 Codex에는 API 키를 환경 변수로 등록하라고 안내한다. 공식 MCP Registry에도 `app.pascal/editor`로 올라가 있다.
- **에이전트 스킬·플러그인**: 저장소에 `skills/pascal-3d`(로컬/호스팅 MCP 설정과 검증된 장면 작업)와 `skills/architect`(생성형 평면·공간 설계)가 있고, `plugin.json`(agent-plugins.org 스키마 1.0.0, 버전 **0.1.13**, MIT)을 비롯해 `.claude-plugin/marketplace.json`·`.codex-plugin/plugin.json`·`.cursor-plugin`·`.mcp.json`이 들어 있다. Claude Code 플러그인 이름은 `pascal-agent-skills@pascal`, Cursor 마켓에도 `Pascal`이 있다.
- **셀프호스트·배포**: `ghcr.io/pascalorg/pascal-editor:latest` 컨테이너 하나. 프로젝트는 `/data` 아래 SQLite, 관리자 비밀번호 하나로 보호, `PASCAL_PUBLIC_URL`은 런타임에 읽는다(README). `docker run -d -p 3000:3000 -v pascal-data:/data -e PASCAL_ADMIN_PASSWORD=change-me -e PASCAL_PUBLIC_URL=https://pascal.example.com ghcr.io/pascalorg/pascal-editor:latest`.
- **주변 제품**(`llms.txt` 직접 확인): 공사·리모델링 현장을 사진·영상·음성 메모·LiDAR 3D 룸 스캔으로 기록해 Pascal Editor에서 여는 **Pascal Capture**(iOS·iPadOS·Android)가 있고, "Pascal Next"라는 다음 에디터 방향의 **호스팅 미리보기**(`editor.pascal.app/next`)는 **오픈소스 릴리스에 아직 포함되지 않았다**(README).

### 3-2 규모·상태 (직접 확인)

| 항목 | 값 |
|---|---|
| 스타 / 포크 / 열린 이슈 / 워처 | **26,394** / 3,306 / **74** / 132 |
| 라이선스 | **MIT** (코드·패키지·CLI·MCP 서버·절차적 지오메트리·자산 생성 스크립트; 번들 에셋은 `ASSETS.md` 별도) |
| 기여자 수 | **30명** (`contributors` API) |
| 주 언어 / 저장소 크기 | TypeScript · `size` 203,658 KB — 약 **199 MB** |
| 저장소 생성 | 2025-10-16 19:35 UTC |
| 최근 커밋 / 최근 푸시 | **2026-12-19 06:06 UTC** `85b2edc` "[Deps] Upgrade to Bun 1.5.0 (#1444)" / 2026-12-19 06:06 UTC |
| 최근 커밋 (앞 5건) | 12-19 06:06 Bun 1.5.0 · 12-19 04:39 TypeScript 7.1.2·AI SDK 7.1.15·주요 의존성 업그레이드(#1441) · 12-19 04:28 CI 500 오류·포트 링크 플레이크 수정(#1442) · 12-18 03:27 viewer가 캡처 렌더 파이프라인을 GPU 스레드 밖에서 빌드(#1416) · 12-13 23:53 인증 신뢰 프록시·공유 스로틀링(#1417) |
| 최신 릴리스 | **@pascal-app/cli@1.1.6** (2026-11-17 18:56 UTC, 자산 `pascal-web-runtime-1.1.6.tar.gz` + `.sha256`) · CLI 1.1.5 (11-17 12:38 UTC) · 1.1.4 (11-12) · 태그 v1.0.3·v1.0.0·v1.0.0-beta.1·v0.9.1·v0.9.0 |
| npm 버전 | `@pascal-app/cli`·`core`·`viewer`·`editor` 모두 **1.1.6**, MIT; `cli`의 `engines.node`는 `^22.23.4 \|\| ^24.22.1 \|\| >=26.12.1` |
| 플러그인 매니페스트 | `plugin.json`·`.claude-plugin/marketplace.json` **0.1.13** |
| 오늘 트렌딩 | TypeScript 일간 목록에 **+58** (08:2x KST 목록) |
| 문서·가격 | `editor.pascal.app/llms.txt`·`pricing.md`·`docs/developers/mcp.md` 모두 HTTP 200 · `editor.pascal.app/`은 307 리다이렉트(따라가면 200) |

- **X 반응(제3자)**: 12-18 05:39 UTC @developmentime은 "두 개발자가 브라우저에서 도는 무료 오픈소스 3D 건축 에디터를 만들었다, AutoCAD·Revit·연 $5K 라이선스 필요 없다"고 소개했고(같은 글에서 코인 이야기도 함 — 저장소와 무관한 제3자 이야기다), 12-18 19:36 UTC @scarfpinkgirl의 "3D 도구 20선" 목록에도 들어갔다. 12-19 07:44 UTC @CY160909는 "26K 스타, MCP·스킬·플러그인을 Agent가 바로 호출"이라 했고, 12-19 10:10 UTC @SilasThorne25는 "WebGPU·MCP로 Codex·Claude Code·Cursor 연결, 모델링은 무료지만 호스팅 AI는 크레딧 과금, 개인 계정 하루 최대 150크레딧"을 안내했으며(이 150크레딧은 **공식 `pricing.md`의 "personal accounts get 150 credits a day"와 일치**), 12-19 13:20 UTC @xiaoanlab은 "26,375 스타, MIT, `npx` 한 줄, 로컬 서비스는 한 번에 에이전트 하나, Node 버전이 세밀함"을 짚었고, 12-19 14:24 UTC @aChow_hz는 "120㎡ 세 식구 집 프롬프트" 예시를 붙였다. **스타·버전·요금은 저장소·공식 문서 값만 적었다.**
- **오래된 저장소가 다시 올라온 경우다.** 2025-10-16 생성으로 1년 2개월이 지난 저장소이고, 오늘 TypeScript 목록 +58은 작은 증가 폭이다. 최근 12-18~19 커밋은 의존성 업그레이드·CI·렌더 스레드가 중심이라, "오늘 새 기능"보다는 **X에서 MCP·스킬 사용법이 퍼지며 다시 당겨진** 쪽으로 보인다(해석).

### 3-3 설치와 첫 장면

```sh
# 1) 로컬 에디터 + 인증된 MCP 서비스 (계정·API 키 없음, 프로젝트는 ~/.pascal/data/pascal.db)
npx @pascal-app/cli editor

# 2) CLI를 PATH에 두고 쓰려면 (Node ^22.23.4 || ^24.22.1 || >=26.12.1)
npm install --global @pascal-app/cli

# 3) 로컬 MCP를 Claude Code / Codex에 등록
pascal mcp setup claude      # = claude mcp add --scope user pascal -- pascal mcp connect
pascal mcp setup codex       # = codex mcp add pascal -- pascal mcp connect
pascal mcp status            # 연결·포트 확인 · pascal doctor

# 4) 또는 Claude Code 플러그인 (스킬 + 로컬 pascal + 호스팅 pascal-hosted)
/plugin marketplace add pascalorg/editor
/plugin install pascal-agent-skills@pascal
#    ※ Claude Code 2.1.258은 사용자 범위 pascal 서버와 플러그인 서버를 둘 다 불러옴
#    수동 등록이 먼저 있다면: claude mcp remove --scope user pascal

# 5) 또는 Codex 플러그인 (스킬 + 로컬 서버; 호스팅 OAuth는 Codex를 안 받음)
codex plugin marketplace add pascalorg/editor
codex plugin add pascal-agent-skills@pascal
#    호스팅 워크스페이스는 API 키를 환경 변수로:
codex mcp add pascal-hosted --url https://editor.pascal.app/api/mcp --bearer-token-env-var PASCAL_API_KEY

# 6) 스킬만 (skills.sh)
npx skills add pascalorg/editor --skill pascal-3d --skill architect

# 7) 소스에서 개발
bun install && bun dev       # http://localhost:3002 · turbo build
```

- **에이전트에게 붙이기 전에 정할 것 셋**(mcp.md): ① 프로젝트가 어느 저장소에 있나(내 Pascal 계정·조직 = 호스팅 엔드포인트 / CLI로 만든 로컬 프로젝트 = 내 기계, 두 저장소는 별개이고 호스팅을 붙여도 로컬이 업로드되지 않음), ② 클라이언트가 어떻게 로그인하나(Claude·공식 Cursor 커넥터는 브라우저 OAuth, 나머지 호스팅 클라이언트는 API 키), ③ 결과 확인(에이전트에게 검증·저장을 시키고 돌려받은 `editorUrl`을 열어 새로고침해 확인).
- **"로컬 서비스 하나에 활성 에이전트 클라이언트 하나"** — README의 강조 상자: 독립 로컬 HTTP 런타임은 클라이언트 사이에 **활성 장면 상태를 공유**하므로, 동시 작업이 필요하면 `PASCAL_HOME` 디렉터리와 서비스 프로세스를 따로 두라고 적는다. 호스팅 엔드포인트는 세션 격리 브리지를 쓴다.
- **요금**(`pricing.md` 직접 확인): *"Building, editing and sharing in Pascal Editor are free. Credits pay for AI work."* 호스팅 API·MCP 접근은 Free 플랜과 모든 유료 플랜에 있고 사용하면 크레딧이 소모된다.

| 플랜 | 가격 | 월 크레딧 | 워크스페이스 저장소 |
|---|---|---|---|
| Free | $0 | 없음 — **개인 계정은 하루 150크레딧**, 크레딧 팩으로 충전 | 15 GB |
| Pascal Starter | $10/워크스페이스/월 | 2,000 | 15 GB |
| Pascal Pro | $100/월 (연 $1,000) | 25,000 | 500 GB |
| Pascal Max | $200/월 (연 $2,000) | 100,000 | 2 TB |

  - 크레딧은 **Pascal AI(`llm.generate`, 모델 토큰 계량)**, **Studio 모델(`studio.generate`)**, **사이트 정보(`site.pull`, 회당 50크레딧·저장된 결과는 무료)**, **사진 분할(`photo.mask`, 사진당 1크레딧·저장된 결과는 무료)** 에 쓴다. 유료 MCP 도구는 `maxCredits` 상한을 받고 그 위 청구는 거부된다. 실패한 생성은 구매 크레딧을 환불한다. **Architect 프리미엄 플러그인은 Pascal Starter 이상**이 필요하다. 크레딧 팩은 **$0.02/크레딧**, 만료되지 않는다. 월 플랜 크레딧은 먼저 쓰고 이월되지 않는다.
  - `llms.txt`는 한계도 못 박는다: *"Pascal is not the right tool for structural engineering sign-off, permit drawings, building-code compliance or construction cost estimates... They are not a guarantee of buildability."* mcp.md도 "장면 검사는 모델링 문제를 찾는 것이고 공학·측량·건축법 검토가 아니다"라고 적는다.

### 3-4 왜 쓸 만한가

- **"공간"을 만지는 1인 개발·디자이너에게 진입 장벽이 낮다.** AutoCAD·Revit 같은 설치형 소프트웨어 없이 **브라우저에서 바로** 부지·층·벽·문·창·가구를 3D로 짓고 고친다. 온라인 데모(`editor.pascal.app`)가 있고, 로컬은 `npx @pascal-app/cli editor` 한 줄, 프로젝트는 내 기계의 SQLite에 남는다.
- **"사람이 쓰는 에디터"와 "에이전트가 쓰는 MCP"가 같은 장면이다.** "120㎡ 세 식구 집, 거실·주 침실 남향"처럼 말하면 에이전트가 벽·문·창·가구를 만들고 **검증하고 저장해 `editorUrl`을 돌려주면**, 사람이 브라우저에서 열어 직접 고친다. Claude Code·Codex·Cursor·VS Code·OpenClaw를 같은 방식으로 붙이고, `pascal-3d`·`architect` 스킬과 플러그인 마켓이 저장소 안에 같이 배포된다.
- **로컬 우선에 계정이 없다.** 로컬 CLI·로컬 MCP는 계정·API 키 없이 돌고 업로드가 없다(README·mcp.md). 호스팅이 싫으면 **컨테이너 하나로 셀프호스트**한다. 회사·개인 프로젝트의 경계를 고를 수 있다는 점이 이 저장소의 큰 선택지다.
- **보이는 패키지가 열려 있다.** `@pascal-app/core`·`viewer`·`editor`·`nodes`를 내 React 앱에 넣어 뷰어나 에디터 전체를 임베드할 수 있고, 플러그인 매니페스트(노드 종류·3D/2D 렌더·배치 도구·파라미터 인스펙터·패널)를 따르는 플러그인 예제(`pascalorg/plugin-trees`)도 있다. IFC 변환, 3D 스캔 참조 레이어, Scene API(`api/openapi.json`)·OpenAI SDK 페이지도 문서에 있다.
- **이전 3D 글과의 차이**: 12-07 **Forma(Sculta)** 는 소품·부품 GLB를 코드로 뽑는 1.7 MB 엔진, 12-15 **blender-skills**는 Blender 안에서 에셋을 짓는 스킬, 12-17 **Physika**는 파괴·물리 엔진, 12-18 **Humanoit**은 3D 캐릭터 에디터였다. Pascal Editor는 **건축·인테리어 공간의 편집기이자 에이전트용 MCP 장면 서버**로, 같은 3D라도 자리가 다르다.

### 3-5 주의점

- **라이선스는 "코드만 MIT"다.** `ASSETS.md` 직접 확인: 루트 `LICENSE`(MIT)는 소스 코드·`@pascal-app/*` 패키지·CLI·MCP 서버·절차적 노드 지오메트리·자산 생성 스크립트를 덮는다. 그러나 **`apps/editor/public/` 아래 번들 3D 모델·PBR 텍스처·아이콘·데모 장면·녹음 오디오, 그리고 `editor.pascal.app`·Pascal 공개 스토리지가 내주는 원격 카탈로그 자산은 별도 표기가 없는 한 MIT가 아니다.** 예로 기록·제작한 사운드 이펙트는 "No licence recorded yet (owner notice pending)", "재배포하려면 Pascal 허가 필요"이고, 번들 3D 아이템 카탈로그도 같은 취급이다. HDRIs 3개는 CC0, 글꼴은 OFL 1.1, 합성 UI·스위치·문 소리 9개는 MIT, 절차적 urinal 아이템은 MIT다. **제품·상업용에 에셋을 재배포할 계획이면 `ASSETS.md`의 표를 먼저 봐야 한다.**
- **호스팅 서비스는 오픈소스와 별개 약관이다**(README FAQ). 호스팅 크레딧은 돈이고, 특히 **Architect는 Starter($10/월) 이상**에서만 쓴다. Free 플랜은 개인 계정 **1일 150크레딧**뿐이며, Studio 렌더·사이트 정보·사진 분할처럼 무거운 유료 도구는 크레딧을 빨리 쓴다. 유료 MCP 도구는 `maxCredits` 상한이 필요하고, Pascal이 가격을 계산해 상한 위 청구를 거부한다(llms.txt: "Paid tools take a maxCredits ceiling").
- **로컬 MCP는 한 번에 에이전트 클라이언트 하나.** README 경고: 독립 로컬 HTTP 런타임이 활성 장면 상태를 공유하므로 동시 작업은 `PASCAL_HOME`과 서비스 프로세스를 분리해야 한다. Claude Code 2.1.258은 사용자 범위 `pascal` 서버와 플러그인 서버를 **둘 다 불러오므로** 수동 등록이 남아 있으면 지워야 한다(`claude mcp remove --scope user pascal`). 호스팅 OAuth는 Codex를 받지 않아 Codex 호스팅은 API 키 방식만 가능하다.
- **장면 검사는 건축 검토가 아니다.** mcp.md·llms.txt 모두 "공학·측량·건축법 검토가 아니다"라고 적는다. 또 X의 한 게시물은 "지금은 Revit처럼 깊은 시공 도면을 대신하진 못한다"고 본다(제3자 의견).
- **저장소가 크고 시제가 섞여 있다.** `size` 약 **199 MB**, 기여자 30명·열린 이슈 74건. README는 첫 실행 때 웹 에디터 런타임을 버전당 한 번 내려받아 패키지 안의 다이제스트로 검증한다고 적고(네트워크 없는 호스트는 `--runtime <dir-or-archive>`), "Pascal Next" 미리보기는 호스팅 전용으로 오픈소스 릴리스에 아직 없다. 소스 개발은 bun·turbo 기반이다. 설치 전에 Node 버전(`^22.23.4 || ^24.22.1 || >=26.12.1`)이 세밀하게 고정돼 있다는 점도 확인할 것.

---

## 4. Mimik — 클릭과 입력을 따라가 주석 스크린샷이 붙은 단계별 가이드를 만드는 로컬 우선 도구

**저장소**: https://github.com/westpoint-io/mimik · **사이트**: https://mimik.westpoint.io · **분류**: agent-workflows(1인 개발자용 문서·생산성 도구) · **만든 곳**: Westpoint (`westpoint-io`, 런던)

### 4-1 무엇인가

- README 첫 문장: *"Auto-capture any workflow into a step-by-step guide, in your browser or on your desktop. No account, no cloud, no tracking."* — **브라우저 확장은 탭 하나를, 데스크톱 앱은 화면의 어떤 애플리케이션이든 녹화해, 클릭·입력·단축키·클립보드·드래그·페이지 이동을 단계로 바꾸고 클릭한 요소가 강조·확대된 스크린샷을 붙인 가이드를 만든다.** 두 앱 모두 내 기계에서 돌고 백엔드·계정·텔레메트리가 없다.
- **무엇을 단계로 잡나**(README): 버튼·링크 클릭, 폼 입력, 키보드 단축키, 클립보드 동작, 드래그 이벤트, 페이지 이동. 가까운 곳을 빠르게 여러 번 클릭하면 하나로 합치고, SPA·전체 페이지 이동에서도 잃지 않게 이동 전에 클릭을 가로챈다. **Pause**는 녹화를 끝내지 않고 캡처만 멈추고 **Resume**로 이어 간다.
- **기능**(README 직접 확인):
  - **Smart blur**(확장 전용): 녹화 중에 모드를 켜고 마치면, 페이지에서 민감 정보(이메일·전화번호·SSN·신용카드·IP·MAC 주소)를 찾아 스크린샷에서 가린다. 항목별 토글, 원하는 DOM 요소를 골라 모든 스크린샷에서 가리는 수동 블러도 있다.
  - **AI 설명(선택)**: 내 OpenAI 또는 Anthropic 키를 넣으면 `Click Submit` 같은 규칙 기반 문장 대신 "Click the **Submit** button to save changes" 같은 설명을 만든다. 스크린샷이 아니라 **약 50~100 토큰의 가벼운 DOM 문맥**으로 생성한다고 README가 적는다. 설명 언어로 고를 수 있는 것은 영어·스페인어·포르투갈어·프랑스어·독일어·중국어(UI 언어와 별개 설정).
  - **Guide Me 재생**(확장 전용): 가이드를 실제 페이지 위에서 다시 재생해 다음 클릭할 요소를 강조하고 진행을 따라가며 자동으로 넘긴다. 온보딩·절차 안내용.
  - **음성 내레이션(선택)**: 녹화하면서 말하면 내 OpenAI·Groq 키로 받아써 단계 설명에 맞춘다. 전체 자막은 기기에 남고 내보내는 가이드에는 들어가지 않는다.
  - **가이드 편집기**: 다시 녹화하지 않고 스크린샷 자르기·주석·가리기, AI로 단계 문장 고치기, 단계 사이 제목·메모 넣기, 순서 바꾸기·일괄 삭제, 버전 기록 되돌리기.
  - **영상 보이스오버(선택)**: 내 OpenAI 또는 ElevenLabs 키로 영상 내보내기의 각 단계를 읽어 준다. **기본 꺼짐**(키가 있어도 내가 켜야 함).
  - **내보내기**(전부 클라이언트에서 생성): **영상**(mp4/H.264, 커서가 대상으로 움직이는 내레이션 워크스루, 보이스오버를 켜면 Section 508 호환), **GIF**, **PDF**(A4 세로, 자동 페이지 나눔), **DOCX**, **HTML**(자체 포함, 이미지 base64), **Markdown**(노션·GitHub·위키에 붙여넣기), **`.mimik` 파일**(다시 불러올 수 있는 유일한 형식).
  - **공유**: `.mimik`은 매니페스트·스크린샷·`README.md`가 든 일반 zip이다. 내보낼 때 **가린 영역은 픽셀에 구워지고, 입력한 글자는 단계 문장·제목·링크에서 지워지고, 링크는 기본으로 페이지 주소만 남겨(세션 토큰이 든 쿼리 삭제)** 나간다. 받는 사람은 가져오기 전에 보낸 사람이 무엇을 지웠는지 본다.
  - **언어**: UI는 독일어·영어·스페인어·프랑스어·일본어·**한국어**·브라질 포르투갈어·러시아어·중국어 번체·간체 10개(저장소 `.github/readme/README.ko.md` 18,911 B 직접 확인).

### 4-2 규모·상태 (직접 확인)

| 항목 | 값 |
|---|---|
| 스타 / 포크 / 열린 이슈 / 워처 | **2,709** / 285 / **10** / 6 |
| 라이선스 | **MIT** © Westpoint (`LICENSE`) |
| 기여자 수 | **13명** (`contributors` API) |
| 주 언어 / 저장소 크기 | TypeScript · `size` 29,441 KB — 약 **29 MB** · 기본 브랜치 `dev` |
| 저장소 생성 | 2026-03-20 15:16 UTC |
| 최근 커밋 / 최근 푸시 | **2026-12-18 20:12 UTC** `aafb84e` "build(deps): bump the dependencies group with 15 updates (#318)" / 2026-12-18 20:12 UTC |
| 최근 커밋 (앞 6건) | 12-18 20:12·19:08 의존성 그룹·release-please-action 범프 · **12-15 18:06** CI: 윈도 설치 파일을 다운로드 호스트에 게시(#311) · **12-14 17:00** PDF 기호를 래스터화 대신 내장 글꼴로 그림(#308) · **12-11 16:34** 데스크톱: macOS QA가 찾은 문제 수정(#306) |
| 최신 릴리스 | **Extension v1.8.0** + **Desktop v1.4.0** (둘 다 2026-12-15 19:45 UTC · 확장 자산 `mimik-1.8.0-chrome.zip`·`-firefox.zip`·`-sources.zip`, 데스크톱 자산 `Mimik-1.4.0-amd64.deb`·`x86_64.AppImage`·`x86_64.rpm`·`Mimik-1.4.0.exe`) · v1.7.0·desktop-v1.3.0 (12-09) · v1.6.0 (11-05) |
| 오늘 트렌딩 | TypeScript 일간 목록에 **+261** (08:2x KST 목록) |
| 사이트 | https://mimik.westpoint.io HTTP 200 · `/privacy/` HTTP 200 · Chrome Web Store 200 · Firefox Add-ons 200 |

- **오늘의 X 반응(제3자)**: 12-18 20:27 UTC @Pias443이 "클릭을 주석 스크린샷이 붙은 단계별 가이드로 바꾸는 확장·데스크톱 앱(당시 2.1k 스타)"으로 README을 인용해 소개했다. 그 밖에 이 글의 검색 창(12-17~21)에서 mimik을 직접 다룬 X 게시물은 더 확인되지 않았다. 오늘 TypeScript 목록 **+261**은 셋 중 가장 큰 일간 증가 폭이다.
- **최근 새 기능의 흔적**: 12-11 macOS 관련 수정(데스크톱 앱은 아직 "Coming soon"인데도), 12-14 PDF 내보내기 글꼴 개선, 12-15 윈도 설치 파일 게시·확장/데스크톱 1.8.0·1.4.0 릴리스. 최근 12-18 커밋은 의존성 봇이다.

### 4-3 설치와 첫 가이드

```text
# 1) 브라우저 확장 — Chrome Web Store / Firefox Add-ons / Microsoft Edge Add-ons (README의 링크)
#    또는 릴리스 자산 mimik-1.8.0-chrome.zip · mimik-1.8.0-firefox.zip을 풀어 개발자 모드로 로드

# 2) 데스크톱 앱 — GitHub Releases의 Desktop v1.4.0
#    Windows:   Mimik-1.4.0.exe
#    Linux:     Mimik-1.4.0-amd64.deb (.deb 권장; 우분투 24.04+는 AppImage가 실행 직후 닫힘)
#               Mimik-1.4.0-x86_64.AppImage · Mimik-1.4.0-x86_64.rpm   (x86_64 · X11 세션 필요)
#    macOS:     Coming soon (README)
```

- 사용 흐름: **Record**(확장은 탭, 데스크톱은 화면) → 하던 일을 그대로 하면 클릭·입력·단축키·이동이 단계와 주석 스크린샷으로 쌓임 → 필요하면 Smart blur·Pause/Resume → 편집기에서 문장·제목·순서·가리기 수정 → **내보내기**(Markdown·DOCX·PDF·HTML·GIF·영상·`.mimik`) 또는 확장의 **Guide Me**로 실제 페이지에서 다시 재생.
- AI 기능을 쓰려면 설정에서 내 OpenAI·Anthropic(설명), Groq(음성), ElevenLabs(보이스오버) 키를 넣는다. **키는 내 기기에만 저장되고 프로바이더를 직접 호출**한다.

### 4-4 왜 쓸 만한가

- **"설명서·튜토리얼·온보딩 문서"를 만들 때 손이 가장 많이 가는 일(캡처·자르기·주석·순서 정리·여러 형식 변환)을 녹화 한 번으로 줄인다.** 클릭한 요소가 강조·확대된 스크린샷이 단계마다 자동으로 붙고, 내보내기가 Markdown·DOCX·PDF·HTML·GIF·mp4로 열려 있다. 노션·GitHub 위키에 붙일 Markdown, 인쇄용 A4 PDF, 채팅·이슈 댓글용 GIF, 사내 교육용 영상까지 한 도구로 나온다.
- **로컬 우선·계정 없음·텔레메트리 없음**이 기본값이다. 가이드·단계·스크린샷은 기기에만 있고, 내보내기는 전부 클라이언트에서 만들어진다. 공유용 `.mimik` 파일도 zip이라 어디든(메일·슬랙·저장소) 보낼 수 있고, 받는 사람이 같은 편집기에서 다시 편집·재생할 수 있다.
- **민감 정보를 가리려는 장치가 내장돼 있다.** Smart blur·수동 블러·공유 시 가린 영역 픽셀 굽기·입력 글자 제거·링크 쿼리 제거. 다만 아래 주의점처럼 **구조적 사각지대가 있어 "자동으로 안전하다"고 가정하면 안 된다**(README도 "GDPR을 기대고 쓴다면 스크린샷을 직접 확인하라"고 적는다).
- **한국어 UI와 한국어 README**가 있다. 확장의 Guide Me 재생은 "같은 절차를 다른 사람에게 보여 주며 따라 하게" 하는 온보딩용으로 쓸 수 있다.
- **이전 글과의 차이**: 12-08 Archify(코드·계획을 다이어그램으로), 12-10 awesome-design-md 등은 산출물을 설계·시각화하는 쪽이었고, Mimik은 **화면에서 이미 한 절차를 문서로 남기는 쪽**이다. 같은 자리를 다룬 글이 아직 없다.

### 4-5 주의점

- **플랫폼 제약**: 데스크톱 앱은 **Windows·Linux x86_64만** 있고 **macOS는 "Coming soon"**이다. Linux는 **X11 세션**이 필요하고 우분투 24.04 이상에서는 AppImage가 실행 직후 닫혀 `.deb` 설치를 권한다. Smart blur와 Guide Me 재생은 **확장 전용**(실제 웹 페이지 필요)이다.
- **Smart blur는 만능 마스킹이 아니다**(README 직접 확인). 페이지의 **최상위 프레임(text node·input 값)만** 훑기 때문에 ① iframe(교차 출처는 접근 불가), ② shadow DOM, ③ `<canvas>`·이미지 안에 그려진 글자, ④ CSS `::before`/`::after`, ⑤ `<select>`·`<option>` 글자, ⑥ `title`·`alt` 같은 속성값, ⑦ 최상위 외의 프레임, ⑧ 모드를 켠 탭 외의 다른 탭, ⑨ **Done을 누른 뒤에 나타나는 글자**(SPA 재렌더·다음 페이지·이동)는 가려지지 않는다. 또한 **모드를 켠 시점 이후 스크린샷에만 적용**되어 이전에 찍힌 것은 소급되지 않는다(편집기에서 단계 삭제). SVG `<text>`의 일치는 흐리는 대신 **지워져** 렌더에서 빠지고, 일치한 `<input>`·`<textarea>`는 부분이 아니라 **필드 전체**가 가려진다. 내보낼 때 가린 영역은 픽셀에 구워지지만 **스크린샷에는 찍혔을 때 화면에 있던 것이 그대로** 들어 있다.
- **기기를 떠나는 것 두 가지**(README "Privacy & storage"): ① 사이트 아이콘을 **Google favicon 서비스**에서 받으며(그 사이트 도메인이 전송됨), ② 선택 기능(AI 설명·음성 내레이션·영상 보이스오버)을 켰을 때만 텍스트·오디오가 **내가 설정한 프로바이더**로 간다. 그 외에는 백엔드·계정·텔레메트리가 없다고 README가 적는다. AI 기능은 내 API 키로 쓰는 만큼 **키 사용료**가 든다.
- **크기·시제**: 스타 2,709·기여자 13명·워처 6명으로 셋 중 가장 작고, 최근 커밋은 의존성 봇이고 기본 브랜치가 `dev`다. 최신 실제 기능 커밋은 12-11~15(데스크톱 macOS QA 수정, PDF 글꼴, 릴리스). 라이선스는 MIT © Westpoint.

---

## 5. 고르는 법

| 하고 싶은 것 | 고를 것 | 첫 행동 |
|---|---|---|
| 코딩 에이전트(Claude Code·Codex 등)가 덜 말하고 로그·diff·테스트 출력을 덜 읽게 해 세션 요금을 낮추고 싶다 | **caveman** | `npx @caveman-ai/cli@latest` (Node 22.13+) → `caveman status` → 같은 과제로 청구서 A/B, 텔레메트리는 `caveman telemetry off` |
| 답만 짧게 하고 싶고 프록시는 싫다 | **caveman 스킬만** | `npx skills add JuliusBrussee/caveman -g` → `/caveman` (효과는 크지 않음 — "Answer concisely" 대비 3% 중앙값) |
| 집·방·평면을 3D로 짓고, 에이전트에게 "120㎡ 세 식구 집"처럼 말로 맡겨 같은 장면을 에디터에서 고치고 싶다 | **Pascal Editor (로컬)** | `npx @pascal-app/cli editor` → `pascal mcp setup claude` 또는 `/plugin install pascal-agent-skills@pascal` → `editorUrl` 열어 확인 |
| 설치 없이 브라우저에서 먼저 만져 보고 싶다 | **Pascal Editor (호스팅)** | `editor.pascal.app`에서 열어 보기 → 호스팅 MCP `https://editor.pascal.app/api/mcp` (무료 개인 1일 150크레딧, API 키/OAuth) |
| 3D 모델·뷰어를 내 웹 앱에 넣거나 서버에 셀프호스트하고 싶다 | **Pascal 패키지·컨테이너** | `npm i @pascal-app/core @pascal-app/viewer @pascal-app/editor @pascal-app/nodes` 또는 `ghcr.io/pascalorg/pascal-editor:latest` |
| 브라우저·데스크톱에서 한 절차를 주석 스크린샷 가이드·PDF·DOCX·Markdown·영상으로 만들고 싶다 | **Mimik** | Chrome/Firefox/Edge 확장(v1.8.0) 또는 Windows·Linux 데스크톱(v1.4.0) → Record → 내보내기 |
| 이미 Context Mode·TokenEconomizer·Hindsight 같은 걸 쓰고 있다 | (이전 글) **Context Mode·TokenEconomizer** | 12-10·12-15 글 참고 — caveman과 겹치는 "도구 출력 압축"은 한쪽만 |

- **진입 난이도 순**: caveman(명령 한 줄, Node 22.13+만 있으면 첫 `caveman status`까지) → Mimik(스토어에서 확장 설치 → Record → 내보내기) → Pascal Editor(에디터 자체는 브라우저 한 줄이지만, 에이전트·MCP까지 붙이면 Node 버전·로컬/호스팅 저장소·클라이언트 하나 규칙을 이해해야 함).
- **"오늘 바로 값어치가 나오는 것"은 Mimik**이다. 가이드·문서를 하나라도 만들어야 한다면 첫 녹화부터 결과물이 나온다. 다만 스토어 확장 판(1.8.0)이 데스크톱(1.4.0)보다 기능이 많고, 맥에서 데스크톱 앱을 쓰려면 아직 기다려야 한다.
- **회사 업무에 붙일 때**: caveman은 로컬 프록시가 요청·자격 증명을 다루고 CLI 텔레메트리 기본 켜짐·Auto는 클라우드로 질문 전송이라는 점을 먼저 확인한다. Pascal Editor는 **코드 MIT·번들 에셋 별도**이고 로컬은 계정이 필요 없지만, 호스팅은 별도 약관·크레딧이며 평면·장면 검사는 건축 검토가 아니다. Mimik은 로컬 우선이지만 Smart blur 사각지대·선택 기능의 외부 전송·공유 파일에 남는 스크린샷을 먼저 확인한다.
- **셋을 같이 쓰는 그림**: caveman으로 에이전트의 세션 비용을 줄이며 Pascal Editor의 MCP로 공간을 말로 빚고, 그 작업 절차(브라우저에서 장면을 열어 고치는 과정)를 Mimik으로 녹화해 단계별 가이드로 남긴다. 셋 다 "판단을 대신하지 않고, 판단에 필요한 재료·경계·검수 기준을 붙여 주는" 쪽이다.

---

## 6. 오늘 함께 떠 있었지만 뺀 것

- **이미 다룬 저장소가 오늘 트렌딩 상단을 채웠다**: **Leonxlnx/cinetic**(TS 5,249, 전체·TS +1,319 — 어제 12-19 글)·**mattpocock/skills**(353,025, +1,170 — 12-06·12-07 글)·**fastrepl/anarlog**(11,070, +598 — 어제 글)·**google-gemini/gemini-skills**(7,068, +464 — 12-18 글)·**Leonxlnx/taste-skill**(131,360, JS +438 — 12-01 글)·**openai/plugins**(12,264, JS +434 — 12-06 글)·**yetone/magpie**(50,487, Go +274 — 12-18 글)·**anomalyco/opencode**(234,529, Rust +337 — 여러 글)·**aquasecurity/trivy**(41,215, Go +242 — 12-06·12-19 글)·**dagger/dagger**(16,714, +2 — 12-06 글)·**commaai/openpilot**(66,187, +383 — 12-17~19 글에서 언급)·**NVIDIA/physicsnemo**(4,110, +305 — 12-19 글에서 언급)·**0x4m4/hexstrike-ai**(+334 — 12-19 글에서 확인해 뺀 것)·**betterleaks/betterleaks**(3,586, Go +128 — 12-06 글에서 언급)·**ahujasid/mcp-for-blender**(40,097, Python +197 — 12-15 글의 `ahujasid/blender-mcp`가 이름을 바꾼 같은 저장소, GPL-3.0, 12-16 09:56 UTC 푸시). 이력이 있는 오늘 상단 재진입이다.
- **Bndrwe/bob** — MIT, **스타 1,173**·포크 103·열린 이슈 10·워처 4, Python(Rattle `.rt` 소스), `size` 4,623 KB, **2026-12-18 20:56 UTC 생성**, 12-19 22:54 UTC 푸시, 기여자 9명, 릴리스 **v0.1.3→v0.1.7이 모두 12-19**(22:14 UTC)에 나옴(자산 `bob-linux-x86_64`+`SHA256SUMS`). **"AI 에이전트용 3D 모델링·조명·패스 트레이싱 엔진"**: 의존성 없는 **1.08 MB 정적 바이너리(1,076,720 B)**, `bob spec`이 한 화면(약 1,300 토큰)에 들어가는 스크립트 언어, 부품마다 폐곡면·구멍·부피·치수·거의 닿은 부품을 JSON으로 보고해 에이전트가 스스로 고침, GLB·STL·OBJ와 PNG·GIF·Y4M 수출, MCP 서버, Claude Code 스킬(`skills/bob/SKILL.md`). **Anthropic이 12-17 공개한 검증 언어 Rattle로 작성**. 벤치(자체 31개 부품, 공유 4코어): Blender 4.0.2 대비 전체 실행 평균 192배(최대 407배) 빠르고 피크 메모리 1.90 MB vs 219 MB(저장소 주장). X에서 12-19 13:12~21:30 UTC에 @FReza1984·@vexkern·@kumard_3 등이 소개. **뺀 이유**: 오늘 셋과 **3D 자리가 Pascal Editor와 겹치고**, 생성 이틀 차·릴리스 하루 5개로 급변 중이며, **바이너리가 64비트 x86-64 Linux 전용** — 맥은 Docker로, 애플 실리콘은 Rosetta에서 베벨·컷이 틀려 QEMU로 돌려야 하고(이슈 #34) CPU 렌더가 수 초~수 분이다. 12-07 글의 **Forma(현재 이름 Sculta, GPL-3.0)** 파이프 언어를 잇는 엔진이라 관심 있으면 단독으로 다시 볼 후보(README: Sculta 스크립트 719개 중 612개 동일 결과).
- **anthropics/rattle** — Apache-2.0, **스타 20,726**·포크 1,438·열린 이슈 256·워처 166, Rust, `size` 151,161 KB, **2026-12-17 15:10 UTC 생성**, 12-17 18:59 UTC 푸시, 릴리스 없음. **Anthropic의 "연구 프리뷰" 검증 언어** — 러스트 비슷한 dependent type 언어, AnTT 증명 보조기, x86 프로세서·Linux 프로세스의 형식 모델, `requires`/`ensures` 계약이 x86-64 실행 파일 바이트까지 증명된다고 README가 적는다. 저장소에 `skills/`·`CLAUDE.md`·`AGENTS.md`가 들어 있다. README 첫 줄: *"Research preview. Not maintained and not accepting contributions."*, 경고: *"Rattle is not security audited, so it should not be used for deployment or verification of untrusted or malicious code."* X에서 12-19 22:00~23:20 UTC에 인용·반응이 몰렸다(@JenksGuo·@b1ackd0g 등; "No Thanks"라는 열린 PR #27 밈도). **뺀 이유**: 언어·증명 도구 연구 프리뷰이지 스킬·플러그인·MCP·1인 생산성 도구가 아니고, 유지보수·기여를 받지 않는 상태다. 다만 Bob이 이 언어로 쓰였다는 점과 12-17~19 X에서의 화제성 때문에 6절에 남긴다.
- **Javis603/token-monitor** — MIT, **스타 4,756**·포크 454·열린 이슈 167·워처 7, JavaScript, `size` 136,831 KB, 2026-05-19 생성, **12-19 19:19 UTC 푸시**, 기여자 30명, **v0.110.0 12-19 10:27 UTC 릴리스**(macOS arm64/x64 dmg·zip, Windows exe, Linux AppImage), 오늘 JS 목록 **+76**, `brew install --cask token-monitor`. **57개 이상의 AI 코딩 도구**(Claude Code·Codex·Cursor·Copilot·Antigravity·OpenCode·OpenClaw 등)의 토큰·비용·한도·세션을 로컬 기록에서 읽어 한 대시보드로 보여 주고, 자체 허브로 여러 기기를 동기화한다(프롬프트·응답·코드는 안 보냄, 플러그인은 샌드박스 없음). **뺀 이유**: caveman과 **"토큰·비용" 자리가 겹쳐** 셋에 넣지 않았다. caveman 없이 "내 에이전트들이 얼마 쓰는지 먼저 보고 싶다"면 이쪽이 더 맞다.
- **tobi/qmd** — MIT, **스타 32,146**·포크 2,036·열린 이슈 323·워처 108, TypeScript, `size` 9,698 KB, 2025-12-08 생성, 12-19 03:07 UTC 푸시, 오늘 TS 목록 **+22**, npm `@tobilu/qmd`. **온디바이스 검색 엔진**: 마크다운 노트·회의 전사·문서를 BM25 전문 검색 + 벡터 의미 검색 + GGUF 모델(node-llama-cpp) 리랭킹으로 찾고, MCP 서버·Claude Code 플러그인(`claude plugin marketplace add tobi/qmd`, `claude plugin install qmd@qmd`)이 있다. **뺀 이유**: 12-10 Context Mode·12-11 Hindsight 같은 기억·검색 자리와 겹치고 오늘 증가 폭(+22)이 작다.
- **google/GNM** — Apache-2.0, **스타 2,906**·포크 280·열린 이슈 42·워처 49, Python, `size` 380,074 KB, 2026-03-23 생성, 12-19 22:03 UTC 푸시, **오늘 전체 목록 +329(1위)**, 기술 보고 arXiv 2607.23687. **인체 파라메트릭 3D 통계 모델 생태계**("GNM = Generative aNthropometric Model") — 고정밀 머리·얼굴 3D 모델 **GNM Head**(표정·자세·정체성 분리 제어, 안구·치아·혀 포함, NumPy·JAX·PyTorch·TensorFlow 백엔드)와 **12-17 공개한 GNM Prediction**(단안 RGB 이미지·영상에서 3D 머리 메시 추정). **뺀 이유**: 연구 모델·인식 스택이지 스킬·MCP·에디터가 아니고, 3D 자리는 Pascal Editor로 갔다. 3D 캐릭터·아바타 작업을 한다면 따로 볼 가치가 있다.
- **sickn33/agentic-awesome-skills** — MIT, **스타 52,130**·포크 7,594·열린 이슈 9·워처 301, Python, `size` 553,023 KB(약 540 MB), 2026-01-14 생성, 12-19 23:18 UTC 푸시, **오늘 전체 목록 +83**, 사이트 aaskills.tech. **Claude Code·Codex·Cursor·Gemini CLI용 재사용 에이전트 스킬 3,823개 이상** 모음 + `AAS Core`(로컬 카탈로그 발견, 에이전트가 고르기, 계획 미리보기, CLI·MCP·플러그인). **뺀 이유**: 거대 스킬 카탈로그·모음집으로 12-06 스킬·플러그인 글과 12-12 pstack 같은 스킬 모음 자리와 겹친다.
- **HiveForensics-AI/knolo-core** — Apache-2.0, **스타 442**·포크 269·열린 이슈 **1,088**·워처 56, JavaScript, `size` 6,184 KB, 2025-08-24 생성, 12-19 19:53 UTC 푸시, 오늘 JS 목록 **+12**, knolo.org. **에이전트끼리 지식을 나누는 오픈 프레임워크**: 지식을 "Knowledge Image"로 묶어 다이제스트로 고정하고 로컬 MCP로 마운트하며 무엇이 쓰였는지 증명(로컬 우선·결정적·벡터 DB 불필요). **뺀 이유**: 스타가 작고 열린 이슈가 1,088건이며, 12-11 Hindsight와 기억·지식 공유 자리가 가깝다.
- **그 밖에 오늘 목록에 있던 것**(저장소·README를 직접 열지 않았거나 자리가 달라 뺀 것): **CloakHQ/CloakBrowser**(36,198, Python +165 — 봇 탐지를 통과한다는 스텔스 Chromium), **p-e-w/heretic**(47,972, Python +218 — 학습 없는 모델 수정), **HKUDS/Vibe-Trading**(40,672, +241 — 개인 트레이딩 에이전트), **yikart/AiToEarn**(30,501, TS +248), **Anil-matcha/open-skydive**(4,260, +129 — Mac용 음성·화면 에이전트), **CodebuffAI/freebuff**(14,922, TS +57), **ag-ui-protocol/ag-ui**(23,133, +105 — 에이전트-프론트엔드 프로토콜), **AienTech/dossier**(6,172, TS +125 — 셀프호스트 구직·이력서), **ardia-browser/ardia**(4,912, Rust +122), **longbridge/nsh**(5,206, Rust +124), **FortoGraphy/prism-download-manager**(5,888, Rust +236), **cube-js/cube**(21,621, Rust +113), **degenview/degenview**(563, Rust +50), **FlashML-org/FreeToken**(18,093, Python +73), **openbq-org/OpenBB**(76,600, Python +86), **Shubhamsaboo/awesome-llm-apps**(148,585, +126), **rohitg00/ai-engineering-from-scratch**(83,675, +110), **immich-app/immich**(122,289, +197), **seemoo-lab/openhaystack**(14,934, +189), **antirez/ds4**(24,846, +95 — 12-19 글에서 "로컬 모델 자리"로 이미 빼 둔 후보).

---

## 7. 참고 링크

- caveman: https://github.com/JuliusBrussee/caveman · https://docs.caveman.so/caveman · https://github.com/JuliusBrussee/caveman/releases/tag/v5.1.0 · `README.md` · `INSTALL.md` · `LICENSING.md` · `SECURITY.md` · `docs/HONEST-NUMBERS.md` · `docs/technical/trim-2.md` · `skills/`(caveman·ultracave·megacave·cavecrew·caveman-commit·caveman-review·caveman-compress·caveman-stats·caveman-help 등) · `agents/` · `package.json`
- caveman X: @dls_c9(https://x.com/dls_c9/status/2133806615916896675) · @Big_Brain_Ape(https://x.com/Big_Brain_Ape/status/2133932857819099281) · @Anoyroyc(https://x.com/Anoyroyc/status/2134253034305917103) · @Chenfacai0(https://x.com/Chenfacai0/status/2134266245566566660) · @BuBuildsAI(https://x.com/BuBuildsAI/status/2134287644876239176)
- Pascal Editor: https://github.com/pascalorg/editor · https://editor.pascal.app · https://editor.pascal.app/llms.txt · https://editor.pascal.app/pricing.md · https://editor.pascal.app/docs/developers/mcp.md · https://github.com/pascalorg/editor/releases/tag/@pascal-app/cli@1.1.6 · `README.md` · `ASSETS.md` · `SETUP.md` · `plugin.json` · `.claude-plugin/marketplace.json` · `skills/pascal-3d/SKILL.md` · `skills/architect` · npm `@pascal-app/cli`·`core`·`viewer`·`editor`·`nodes` 1.1.6 · 컨테이너 `ghcr.io/pascalorg/pascal-editor`
- Pascal Editor X: @developmentime(https://x.com/developmentime/status/2133799294373122424) · @shafranofficial(https://x.com/shafranofficial/status/2133814309700644969) · @scarfpinkgirl(https://x.com/scarfpinkgirl/status/2134009938867376585) · @CY160909(https://x.com/CY160909/status/2134193116970094965) · @SilasThorne25(https://x.com/SilasThorne25/status/2134229774558015969) · @xiaoanlab(https://x.com/xiaoanlab/status/2134277570564591750) · @aChow_hz(https://x.com/aChow_hz/status/2134293676188946867)
- Mimik: https://github.com/westpoint-io/mimik · https://mimik.westpoint.io · https://mimik.westpoint.io/privacy/ · https://github.com/westpoint-io/mimik/releases/tag/v1.8.0 · https://github.com/westpoint-io/mimik/releases/tag/desktop-v1.4.0 · `README.md` · `.github/readme/README.ko.md` · `LICENSE`
- Mimik X: @Pias443(https://x.com/Pias443/status/2134022669981127101)
- 6절 참고: Bndrwe/bob https://github.com/Bndrwe/bob(릴리스 v0.1.7) · X @FReza1984(https://x.com/FReza1984/status/2134275639775776940)·@vexkern(https://x.com/vexkern/status/2134305017737695712)·@kumard_3(https://x.com/kumard_3/status/2134401098077344097) · anthropics/rattle https://github.com/anthropics/rattle · Javis603/token-monitor https://github.com/Javis603/token-monitor · tobi/qmd https://github.com/tobi/qmd · google/GNM https://github.com/google/GNM · sickn33/agentic-awesome-skills https://github.com/sickn33/agentic-awesome-skills · HiveForensics-AI/knolo-core https://github.com/HiveForensics-AI/knolo-core
- 같은 주제의 지난 글: 12-19 cinetic·cloudroom·anarlog · 12-18 gemini-skills·magpie·Humanoit · 12-17 claude-code-best-practice·explainer-video·Physika · 12-16 Skill Seekers·Decepticon·Horizon · 12-15 TokenEconomizer·blender-skills·youtube-agent-skill · 12-14 claude-animated-shorts·wigolo·llmfit · 12-13 Concat·ARTEX·pixelcore · 12-12 Ponytail·Cloudflare security-audit·GenOffice · 12-11 tear·Hindsight·threejs-game-skills · 12-10 Context Mode·awesome-design-md·ffmpeg-skill · 12-09 Orca·oMLX·last30days · 12-08 AutoClip·Chrome DevTools MCP·Archify · 12-07 fframes·Forma·OpenUI · 12-06 Claude Code·Codex 인기 스킬·플러그인 · 12-01 Leonxlnx/taste-skill
