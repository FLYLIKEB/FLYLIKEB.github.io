---
image: "https://flylikeb.github.io/archive/assets/covers/agent-workflows.webp"
title: "화면은 말로 조종하고 · 기계어는 에이전트가 쓰고 · 웹사이트는 걸어 들어간다 — freefall · zerolang · walk-in-skill (2026-12-24)"
archive_category: agent-workflows
date: 2026-12-24
summary: "OpenAI가 12-14 공개한 Skydive(음성+화면 컴퓨터 사용) 뒤로 쏟아진 오픈소스 대체 중 별 1위 walidboulanouar/freefall(MIT, 스타 41,574, 12-15 생성·v0.3.1 12-23 22:40 UTC — 화면·음성·접근성 텍스트를 고른 모델로 보내며 클릭·타이핑, Background(기본)·Drive·Guide·Dry-run 4모드, Esc 두 번 정지, 행동 전 확인 게이트, `freefall mcp`·whisper-local 옵션, macOS 14+ Apple Silicon·Windows/Linux 프리뷰 — 화면이 모델로 나가고 앱이 아직 미서명·열린 이슈 2,466), Vercel Labs가 실험으로 운영하는 에이전트용 기계어 툴체인 vercel-labs/zerolang(Apache-2.0, 스타 6,020, 12-21~23 이틀 남짓(12-21 20:28~12-23 15:10 UTC) 사이 릴리스 5개·v0.17.0 12-23 15:10 UTC — 에이전트가 x86-64·AArch64·WebAssembly 기계어를 hex로 직접 쓰고 이중 디코더·fail-closed 정적 검증기가 실행 전에 검사, `zero mcp` 읽기 전용 도구 7개, Linux x86_64·aarch64만 네이티브이고 맥·윈도우는 AArch64 에뮬레이터·WASM 인터프리터, 직접 실행은 샌드박스 없음), 스크롤하면 공간을 걸어 들어가는 'walk-in' 웹사이트를 짓는 스킬 Motionsites-AI/walk-in-skill(MIT — 스킬·6개 완성 사이트·사진·영상 전부, 스타 219, 12-21 생성, 스킬+프롬프트 6종, 짧은 카메라 필름을 프레임 단위로 디코드해 스크롤에 묶는 방식, 차 하우스 데모 포함, 영상 생성은 크레딧 소모·참고 미디어는 다른 업체 것) — 2026-12-24 08:20~08:35 KST에 저장소·라이선스·스타·릴리스·설치·주의점을 직접 확인했다. 함께 떠 있던 Inferrax·Blood·Opensky·DeskDive·Origami OSS 등은 6절에 근거와 뺀 이유를 적었다."
tags: ["walidboulanouar", "freefall", "Skydive", "컴퓨터 사용", "computer use", "음성 에이전트", "screen agent", "macOS", "MIT", "MCP", "vercel-labs", "zerolang", "zero", "기계어", "machine code", "AArch64", "WebAssembly", "정적 검증", "fail-closed", "Apache-2.0", "Motionsites-AI", "walk-in-skill", "walk-in website", "스크롤 애니메이션", "Three.js", "카메라 필름", "Claude Code", "Codex", "Cursor", "에이전트 스킬", "프론트엔드", "3D"]
---

# 화면은 말로 조종하고 · 기계어는 에이전트가 쓰고 · 웹사이트는 걸어 들어간다 — freefall · zerolang · walk-in-skill (2026-12-24)

- **무엇을 정리했나**: 2026-12-22~24 사이 X·GitHub·Hacker News에서 새로 뜬 것 중, (1) **말로 시키면 내 화면을 보고 클릭·타이핑하는 오픈소스 데스크톱 에이전트**(`walidboulanouar/freefall`) — OpenAI Skydive(12-14 공개) 대체 오픈소스 중 별 1위, (2) **에이전트가 기계어(x86-64·AArch64·WebAssembly)를 hex 바이트로 직접 쓰고, `zero`가 실행 전에 이중 디코더·fail-closed 정적 검증기로 검사하는 Vercel Labs 실험 툴체인**(`vercel-labs/zerolang`), (3) **스크롤을 따라 짧은 카메라 필름을 프레임 단위로 재생해 '걸어 들어가는' 웹사이트를 짓는 Claude Code·Codex 스킬과 MIT 사이트 6종**(`Motionsites-AI/walk-in-skill`) — 자리가 서로 겹치지 않는 셋을 골랐다.
- **확인 시각**: 2026-12-24 08:20~08:35 (KST) = 2026-12-23 23:20~23:35 (UTC). 스타·포크·워처·열린 이슈·열린 PR·구독(워처)·라이선스·생성일·최근 푸시·최근 커밋·릴리스·기여자 수·저장소 크기는 이 시각 `gh api`로 직접 읽은 값이고, 트렌딩 항목·'오늘' 증가분은 같은 시각 `github.com/trending`의 전체·TypeScript·Python·Rust·Go·JavaScript·HTML 일간 목록(가장 최근 갱신분)에서 읽었다. 기능·설치·주의점은 세 저장소의 README와 `LICENSE`·`SKILL.md`·`references/media.md`·`package.json`·릴리스 노트·문서 트리를 직접 열어 확인했고, 공식 사이트·설치 스크립트·데모 페이지 URL의 HTTP 상태도 같은 시각 확인했다.
- **표기**: **저장소 주장**은 README·문서·릴리스 노트·공식 사이트에 적힌 값, **제3자**는 다른 사람이 써서 남긴 X 게시물·Hacker News 글, **직접 확인**은 이 글에서 API·저장소 파일로 확인한 값이다. 벤치마크·속도 수치는 전부 **만든 쪽이 밝힌 값**이며 이 글에서 재현한 것이 아니다.
- **X 검색은 이번 실행에서도 정상 동작했다**(`xsearch`, 12-22~24 창). X는 후보를 찾고 반응을 보는 데만 썼고, 숫자·라이선스는 전부 저장소에서 다시 읽었다. Hacker News는 Algolia API로 12-22~24 창의 글과 점수를 직접 읽었다.
- **중복 제외**: 이미 정리한 것은 뺐다 — 오늘 트렌딩 상단에 다시 올라온 **NVIDIA/NOCA**(전체 1위 +2,976, 12-22 글)·**google/GNM**(전체 2위 +1,059, 12-20 후보)·**alibaba/open-code-review**(Go 3위 +419, 어제 글)·**kalil0321/reverse-api-engineer**(+851, 12-21 글)·**google/skills**(+430, 12-18 글에서 언급)·**sickn33/agentic-awesome-skills**(+539, 12-20·12-21 후보)·**HKUDS/Vibe-Trading**(+744, 12-22 후보)·**NVIDIA/garak**(+508, 12-06 글)·**google-research/harness2**(+839, 12-21 후보)·**openhackai/OpenHack**(+821, 12-20 후보)·**MengTo/Skills**(+571, 12-22 글)·**1jehuang/jcode**(+269, 12-21 글)·**nextlevelbuilder/ui-ux-pro-max-skill**(+1,255, 12-01 글)·**fastrepl/anarlog**(+648, 12-19 글)·**earendil-works/pi**(+534, 어제 글)·**Jakubantalik/transitions.dev**(+495, 12-22 6절)·**Leonxlnx/cinetic**(+1,287, 12-19 글)·**wheresryan22/anatomy**(+244, 12-23 6절)·**affaan-m/ECC**(+701, 12-21 글)·**tt-a1i/archify**(+304, 12-08 글)·**deepseek-ai/3FS**(+494, 12-23 제외 목록)·**vercel-labs/skills**(TS +140, 12-23 6절)·**beenuar/AiSOC**(+65, 12-17 확인 후 제외)·**ardia-browser/ardia**(Rust 2위 +254, 12-20 후보)·**Ray-lea/Argus**(+1,660, 12-23 6절)·**ruvnet/RuView**(+676, 12-23 6절)·**Bndrwe/bob**(12-23 6절)·**21ar/open-ui**(12-22 6절, 라이선스 없음)·**TiElixir/blender-anything**(12-23 6절)·**openai/jillclimb**(12-23 6절)·**huizhi-ai/AI-IAM**(12-23 6절)·**sirkirby/unifi-mcp**(+34, 12-23 6절). 공식 저장소(`anthropics/claude-code` +138·`openai/codex` 등)와 오래된 프레임워크(`twbs/bootstrap` +310·`vitejs/vite` +291·`mrdoob/three.js` +149)도 늘 목록에 있어 따로 다루지 않았다. 12-18 글에서 **"X에서만 본 것"으로 넘긴 Freefall 0.3.0**은 이번에 저장소·릴리스·README를 직접 확인해 2절에 넣었다(그때 "저장소를 직접 열어 확인하지 않음"이라고 적어 둔 항목이다).
- **성격**: 순위나 통계가 아니다. 24~48시간 안에 확인된 것 중 성격이 겹치지 않는 셋을 골라, "무엇을 대체하고, 어떻게 깔고, 어디서 깨지는지"만 적었다.

---

## 1. 한 줄 결론

- 셋은 서로 다른 자리에 놓인다. **freefall은 '화면을 보고 손을 움직이는 자리'**(내 맥 화면의 변경분을 스트리밍으로 보고, 말로 시키면 계획 모델이 한 줄에 한 명령씩 쓰고, 안전 게이트를 지나 실행기가 클릭·타이핑한다; Skydive가 ChatGPT Pro·macOS 사용자에게만 열어 준 것을, 아무 모델·로컬 모델로도, 소스 공개로 바꾼 것), **zerolang은 '에이전트가 기계어를 쓰는 자리'**(컴파일러·빌드 단계 없이 에이전트가 x86-64·AArch64·WebAssembly 바이트를 hex로 직접 쓰고, `zero`가 두 개의 독립 디코더와 fail-closed 정적 검증기로 실행 전에 검사한다; MCP 서버 `zero mcp`로 다른 에이전트가 검증·증명·테스트 도구를 부를 수 있다), **walk-in-skill은 '웹사이트를 걷는 공간으로 바꾸는 자리'**(사진 격자 대신 4~8초짜리 한 번의 카메라 이동 필름을 프레임 단위로 디코드해 스크롤 위치에 묶는다; 스크롤이 걷기고, 위로 스크롤하면 영상이 저절로 거꾸로 재생되며, 마지막 정류장의 버튼이 실제 행동을 해야 한다).
- **라이선스**: freefall은 **MIT**, zerolang은 **Apache-2.0**, walk-in-skill은 **MIT**(스킬·6개 완성 사이트·사진·영상까지 포함). 셋 다 OSI 승인 라이선스다.
- **"값을 치르는 자리"가 셋 다 다르다.** freefall은 **앱은 무료**이고, 고른 모델(OpenAI·Anthropic·Gemini·OpenRouter, 또는 Ollama·LM Studio·vLLM 같은 로컬)의 사용료가 든다 — 로컬 모델이면 아무것도 밖으로 나가지 않는다. zerolang은 **도구는 무료**이고 모델 비용은 에이전트 쪽에서 나온다. walk-in-skill은 **스킬·참고 사이트 6종·그 미디어까지 MIT 무료**이지만, **영상 생성 모델로 필름을 새로 만들면 그 크레딧이 든다**(스킬이 먼저 물어보라고 적어 두었다).
- **"오늘 뜬 것"의 근거가 셋 다 다르다.** freefall은 12-14 공개된 Skydive의 오픈소스 대체가 12-22~23 몰린 가운데 별 1위(41.6K)로 X 정리글에 오르고, 12-23 22:40 UTC v0.3.1을 냈다. zerolang은 이틀 남짓(12-21 20:28~12-23 15:10 UTC) 사이 릴리스 5개(v0.14.3→v0.17.0)를 냈고, 12-23 X에서 Anthropic Rattle·anomalyco Blood와 함께 "에이전트 시대의 새 언어" 비교글이 돌았다. walk-in-skill은 12-21 13:40 KST(약 67시간 전) 공개로 이번 48시간 창보다 하루 앞서지만, 이 창에 새로 뜬 트렌딩 항목이 대부분 이미 다룬 것이라 새 신규로 골랐고 스킬·사이트 6종·라이브 데모가 모두 HTTP 200인 상태를 직접 확인했다.
- **"오늘 바로 해 볼 수 있는 것"은 freefall과 walk-in-skill**이다. freefall은 Demo 모델(키·네트워크 없음)로 먼저 해 보고 로컬 모델이나 키를 붙이면 되고, walk-in-skill은 참고 사이트 하나를 그대로 복제하거나 스킬을 붙여 내 가게·공간으로 바꾸며, 차 하우스 데모는 브라우저에서 바로 열린다. zerolang은 `zero verify`·`zero test`까지는 금방이고, 실제로 쓰려면 Linux x86_64·aarch64 타깃이나 WebAssembly 타깃을 골라야 한다.
- **유지보수 온도**: freefall은 12-15 생성, **기여자 12명**(유지보수자 1명이 53커밋), **최근 커밋 12-23 22:10 UTC** `88520b2` "Release 0.3.1: version and release notes", 릴리스 3개(v0.2.0 12-15 → **v0.3.1 12-23 22:40 UTC**), 열린 이슈 2,466·열린 PR 30. zerolang은 2026-05-15 생성, **기여자 3명**(ctate 1,520커밋), **최근 커밋 12-23 21:40 UTC** `7018bf6` "Update README opening (#843)", **릴리스 25개**(v0.1.0 05-16 → **v0.17.0 12-23 15:10 UTC**), 열린 이슈 17·열린 PR 12. walk-in-skill은 12-21 04:40 UTC 생성, **기여자 1명**, **최근 커밋 12-21 05:09 UTC** `cdcd866`, 릴리스 **v1.0.0(12-21 05:07 UTC)** `walk-in.zip`, 열린 이슈 0·열린 PR 0.

| | walidboulanouar/freefall | vercel-labs/zerolang | Motionsites-AI/walk-in-skill |
|---|---|---|---|
| 하는 일 | 말·텍스트로 시키면 내 화면을 보고 클릭·타이핑하는 오픈소스 데스크톱 에이전트 | 에이전트가 직접 쓴 기계어(x86-64·AArch64·WASM)를 검증·실행·증명하는 툴체인 | 스크롤로 공간을 걸어 들어가는 'walk-in' 웹사이트를 짓는 에이전트 스킬 + 완성 사이트 6종 |
| 형태 | macOS 메뉴 막대 앱(Swift·SwiftUI) + Python brain CLI + 로컬 MCP 서버 | TypeScript/Node CLI `zero` + 이중 디코더·fail-closed 정적 검증기 + 내장 AArch64 에뮬레이터·WASM 인터프리터 + `zero mcp`·`zero lsp` | Claude Code 플러그인·스킬(`SKILL.md` + 프롬프트 6종) + 사이트 6종(단일 `index.html`) |
| 스타 (12-24 08:3x KST) | **41,574** | **6,020** | **219** |
| 포크 / 워처 | 6,949 / 157 | 377 / 32 | 21 / 2 |
| 라이선스 | **MIT** | **Apache-2.0** | **MIT**(스킬·사이트·사진·영상 포함) |
| 저장소 생성 | 2026-12-15 | 2026-05-15 | 2026-12-21 |
| 최근 커밋 (UTC) | 2026-12-23 22:10 `88520b2` | 2026-12-23 21:40 `7018bf6` | 2026-12-21 05:09 `cdcd866` |
| 최신 릴리스 | **v0.3.1** (12-23 22:40 UTC) · 릴리스 3개 | **v0.17.0** (12-23 15:10 UTC) · 릴리스 25개 | **v1.0.0** (12-21 05:07 UTC) `walk-in.zip` |
| 열린 이슈 / 열린 PR | 2,466 / 30 | 17 / 12 | 0 / 0 |
| 기여자 | 12명 | 3명 | 1명 |
| 오늘 트렌딩 | 일간 목록에는 없음(12-23 X 정리 글에서 별 1위로 소개) | TypeScript 일간 13번째 **+17** | 일간 목록에는 없음 |
| 요구 사항 | macOS 14+ Apple Silicon(Intel 미지원), Windows·Linux는 프리뷰; 모델 키 또는 로컬 모델 | Linux x86_64·aarch64 네이티브(ELF64 PIE), macOS·Windows는 AArch64 에뮬레이터·WASM 인터프리터; 소스 빌드는 Node·pnpm·clang·lld | 브라우저(로컬 http 서버로 서빙) + 4~8초 필름, 별도 런타임 없음 |
| 한 줄 위험 | 화면·음성·접근성 텍스트가 고른 모델로 전송, 앱이 아직 미서명 | 작성된 기계어를 실행하는 도구 — 호스트에서 직접 돌리면 샌드박스 없음, 실험 단계·실험 명령 | 영상 생성은 크레딧 소모, 참고 사이트 미디어는 다른 업체 것(스탠드인 표시·교체 필요) |

---

## 2. walidboulanouar/freefall — 내 화면을 보고 말로 클릭·타이핑하는 오픈소스 Skydive 대안

**저장소**: https://github.com/walidboulanouar/freefall · **사이트**: https://freefall.run · **설치 페이지**: https://walidboulanouar.github.io/freefall/ · **분류**: agent-workflows(컴퓨터 사용·화면 제어) · **라이선스**: MIT (© 2026 Walid Boulanouar)

### 2-1 무엇인가

- README 첫 줄: *"The #1 open-source alternative to OpenAI Skydive. Talk, it clicks."* — **화면을 계속 보고 있다가 말(또는 텍스트)로 시키면, 계획 모델이 명령을 한 줄씩 쓰고, 안전 게이트를 지나 실행기가 내 맥의 마우스·키보드로 클릭·타이핑하는 데스크톱 에이전트**다. OpenAI가 12-14 공개한 **Skydive**(ChatGPT 데스크톱 앱에서 음성·화면을 실시간으로 보고 조작)의 오픈소스 대체로, 별 41,574개로 이 물결에서 가장 크다.
- **작동 방식**(README 다이어그램 직접 확인): ① 화면 변경분을 타임스탬프와 함께 스트리밍 → ② 음성 부분 자막이 들어오면 **빠른 판단 모델**이 "나에게 하는 말인가·이 단계는 끝났나·위험한가·계획이 낡았나"를 답함 → ③ **계획 모델**이 한 줄에 한 명령(`click`, `type`, `press`, `drag`, `scroll`, `open`, `say`, `done` …)을 쓰고, 그 줄이 완성되는 즉시 실행 대기열로 흐름 → ④ 각 줄은 **안전 게이트**(규칙·위험도·확인)를 거쳐 실행기로 → ⑤ 새 프레임이 다시 흐름. **Esc 두 번(1초 안)으로 전부 정지**, 마우스·키보드를 건드리면(CLI·Drive·Dry-run 모드) 멈춤.
- **네 가지 입력 모드**(README·앱 문서 직접 확인): **Dry-run**(계획만, 아무것도 누르지 않음) · **Background**(앱 기본값 — 다른 앱 안에서 내 포인터는 그대로 두고 대신 조작) · **Drive**(진짜 마우스·키보드, 설정에서 따로 허용) · **Guide**(설명·가리킴·주석만 그리고 행동은 안 함).
- **모델은 아무거나**: `vendor:model` 문자열 하나로 OpenAI·Anthropic·Google Gemini·OpenRouter·Ollama·LM Studio·vLLM·OpenAI 호환 서버. **ChatGPT 플랜 로그인**(맥에서는 이미 로그인한 Codex CLI를 한 번 클릭으로 연결, API 키 없음)도 지원. 실시간 모델(OpenAI Realtime, Gemini Live, Gemini Computer Use)과 **Live 모드(프리뷰)** — 말하는 동안 듣고 보고 도구로 행동하는 상시 세션 — 도 있다.
- **그 밖의 기능**(README 직접 확인): ① 즉시 명령(모델 없이 1ms 안팎) — "scroll down", "next tab", "zoom in", "press cmd+t", "click", "type hello", "open Safari", "again" ② **`freefall mcp` 로컬 MCP 서버** — Claude Code·Codex·Cursor 같은 다른 에이전트가 화면을 보고 작업을 시키고 명령을 보낼 수 있음(HTTP는 `127.0.0.1` 바인드 + 베어러 토큰) ③ **음성이 기기를 떠나지 않는 옵션** — `--stt whisper-local` 또는 설정의 "Voice stays on this Mac"(127.0.0.1의 로컬 Whisper 서버, 다른 호스트·리다이렉트·프록시 거부) ④ **한국어 등 언어 지정** — `--stt-language ko`(명령은 영어 유지) ⑤ 여섯 개 시계로 관측·전송·추론·디스패치·앱 응답·피드백 시간을 로컬 JSONL에 기록(`freefall replay`·`freefall bench`) ⑥ `freefall serve` 로컬 WebSocket 브레인 서버.

### 2-2 규모·상태 (직접 확인)

| 항목 | 값 |
|---|---|
| 스타 / 포크 / 워처 | **41,574** / 6,949 / 157 |
| 열린 이슈 / 열린 PR | **2,466** / 30 |
| 라이선스 | **MIT** |
| 기여자 수 | **12명** — 유지보수자 `walidboulanouar` 53커밋, 나머지 1~3커밋씩 |
| 주 언어 / 저장소 크기 | Python·Swift·Rust (`languages` API 기준) · `size` 13,805 KB — 약 **13.5 MB** · 기본 브랜치 `main` |
| 저장소 생성 | 2026-12-15 00:03 UTC (Skydive 공개 다음 날) |
| 최근 커밋 / 최근 푸시 | **2026-12-23 22:10 UTC** `88520b2` "Release 0.3.1: version and release notes" / 2026-12-23 22:29 UTC |
| 최근 커밋 (앞 5건) | 12-23 22:10 릴리스 0.3.1 · 12-23 10:53 안전: 힌디어를 라틴 문자로 쓴 위험 단어 · 12-23 08:39 Linux Wayland: 화면 공유 기억·모든 데스크톱에서 되는 정지 · 12-23 05:29 벤치마크: 시뮬레이터 실행에 스텁 모델 표시 · 12-23 03:30 보안: 숨은 비밀번호 관리자 목록을 `SECURITY.md`에 |
| 릴리스 | **v0.3.1** (2026-12-23 22:40 UTC, 자산 6개) · v0.3.0(12-17 06:43) · v0.2.0(12-15 22:21) — 새 릴리스 노트: 온디바이스 음성 모델(Parakeet v3·Canary 180M Flash) 다운로드 복구, Windows 모델 설정 오류 메시지, Linux 정지 개선, 같은 메시지를 두 번 보내기 전 확인 |
| 토픽 | `skydive-alternative`, `computer-use`, `desktop-agent`, `screen-agent`, `voice-control`, `mcp`, `macos`, `windows`, `linux`, `openai`, `claude`, `gemini` |
| 사이트·다운로드 | https://freefall.run HTTP 200 · https://walidboulanouar.github.io/freefall/install.sh HTTP 200 · https://freefall.run/install.sh (릴리스 노트의 한 줄 설치 명령) |

- **"Skydive"라는 배경(제3자·공식 페이지)**: OpenAI는 2026-12-14 "Meet Skydive" 페이지를 냈다 — ChatGPT 데스크톱 앱(macOS)에서 화면의 라이브 비디오와 마이크 음성을 실시간으로 보고, 말하는 도중에 클릭·타이핑을 시작하며, 반복 스크린샷 방식보다 10배 이상 빠르다고 주장한다. Pro(100·200·500) 사용자에게 EEA·영국·스위스 밖에서, Business Premium 좌석에 전 세계 제공, 12-18 Windows 지원 추가. Reuters는 12-15 "second pair of hands on your screen"이라 설명했고 보안 우려(화면에 보이는 민감 정보를 다룰 수 있음, 콘텐츠 속 숨은 지시)도 함께 적었다.
- **12-23의 X 반응(제3자)**: 23:02 UTC @theresanaiforit — *"OpenAI's Skydive launched 9 days ago. There are dozens of open source versions now. Here are 10 to try, from most to least GitHub stars. 1/ Freefall (41.6K stars) Talk to your Mac. It starts acting before you finish."* 23:04 UTC @iamsupersocks(프랑스어) — "Freefall, Opensky, Skyfall, OpenDive, DeskDive를 며칠 써 봤는데 당신 것이 가장 완성도가 높다"며 생태계 통합을 칭찬. 14:00 UTC ZDNET은 다른 오픈소스 대체 `web-casa/divemakeup`을 소개했다. 12-22 18:44 UTC HN에는 Rust 재구현 `manurueda/dardo`(Show HN 58점)가 올라왔다. **스타·버전·기능은 저장소 값만 적었다.**
- 참고: 이 아카이브의 12-18 글은 Freefall 0.3.0을 **"X에서만 본 것(저장소를 직접 열어 확인하지 않음)"**으로 적어 두었다 — 6일 만에 별이 4만 개 넘게 붙었고 이번에 저장소·README·릴리스 노트를 직접 확인했다.

### 2-3 설치와 첫 실행

```bash
# 1a) 한 줄 설치 (SHA-256을 확인한 뒤 설치, sudo 없음 — 맥·리눅스)
curl -fsSL https://walidboulanouar.github.io/freefall/install.sh | sh
#     또는 공식 사이트 https://freefall.run 의 한 줄 설치

# 1b) DMG 직접: https://github.com/walidboulanouar/freefall/releases/latest (Freefall-macOS.dmg)
#     미서명이라 첫 실행 때 막히면: 시스템 설정 > 개인정보 보호 및 보안 > [확인 없이 열기]
#     (macOS 14는 앱을 우클릭 > 열기). 한 번만 하면 됨.

# 2) 소스에서 (Command Line Tools + Python 3.11+ 또는 uv, Xcode 불필요)
git clone https://github.com/walidboulanouar/freefall && cd freefall
make app            # Python brain(.venv) + Freefall.app
open app/build/Freefall.app
make doctor         # 앱과 터미널의 권한, 키(이름만), 모델 응답을 평문으로 점검

# 3) 첫 화면에서 모델을 고르거나 Demo(키·네트워크 없음) / Local(Ollama) 선택
# 4) 시스템 설정에서 Freefall에 화면 기록·손쉬운 사용·마이크 권한 부여 → Quit & Reopen
# 5) ⌃Space(기본) 꾹 눌러 말하거나 메뉴 막대 아이콘에서 입력

# CLI만: 권한을 준 터미널에서 — 기본은 dry-run
freefall run --dry-run --text "search for ... in the browser" \
  --provider openrouter:anthropic/claude-haiku-5.5 --decider openai:gpt-6-luna
freefall run --live ...       # 실제 실행(확인 후)
freefall mcp                  # 다른 에이전트에서 쓰는 로컬 MCP 서버
```

- 전제: **macOS 14 이상, Apple Silicon만**(Intel Mac은 미지원·미검증 — DMG가 Apple Silicon 전용). **Windows(미서명 MSI)와 Linux x86_64(AppImage, X11·Wayland)는 프리뷰**. 앱을 쓰려면 macOS 권한 세 가지(화면 기록·손쉬운 사용·마이크)를 Freefall.app에 줘야 하고, **터미널·에디터에 준 권한은 Freefall.app에는 효력이 없다**(README 명시). 앱이 `~/Library/Application Support/Freefall/readiness.json`에 빠진 권한 목록을 쓴다.

### 2-4 왜 쓸 만한가

- **"화면을 실시간으로 보고 말하는 대로" 라는 컴퓨터 사용 UX를 오픈소스·모델 중립으로 옮겼다.** Skydive는 ChatGPT Pro($100/월부터, README 표 기준)·macOS 사용자에게만 열려 있지만, freefall은 아무 모델이나(로컬 모델 포함) 고를 수 있고 소스가 MIT다. 이미 Claude Code·Codex 구독을 쓰고 있다면 **ChatGPT 플랜 로그인을 Codex CLI 경유로 붙이는 선택지**도 있다.
- **안전 장치가 README에 구체적으로 적혀 있다.** 되돌릴 수 없는 행동(메시지·이메일 보내기, 삭제, 구매·결제, 자격 증명 입력)은 먼저 묻고, **비밀번호·보안 필드는 읽지도 보내지도 않으며**, 맥 앱과 Windows·Linux X11 클라이언트는 화면 프레임에서 비밀번호 관리자 데스크톱 앱(1Password, Bitwarden, KeePassXC, Dashlane, LastPass, Proton Pass, Keychain Access 등)의 보이는 부분을 검게 가린다. 입력한 텍스트는 로그에 남기지 않고 길이·종류만 남긴다(`[typed 12 chars: password]`). 텔레메트리 없음.
- **MCP 서버와 로컬 음성 옵션**이 있어 "다른 에이전트가 내 화면을 보게 하기"(Claude Code·Codex·Cursor에서 `freefall mcp` 호출), "음성은 내 맥 밖으로 안 보내기"(`whisper-local`)를 조합할 수 있다.
- **이전 글과의 차이**: 12-22 **NVIDIA NOCA**는 격리된 타깃 VM에서 CLI로 데스크톱·브라우저·터미널을 조종하는 연구용 툴킷이었고, 12-23 **ego-lite**는 에이전트가 Chrome 안의 자기 Space에서 브라우저 탭을 쓰는 쪽이었다. freefall은 **내가 지금 쓰는 맥 화면 자체를, 말로, 내 앱들 위에서** 조종하는 데스크톱 매니저다. 12-14 **wigolo**는 검색·수집 MCP, 12-08 **Chrome DevTools MCP**는 내 크롬의 디버깅 콘솔·네트워크·성능 보기용이었다.

### 2-5 주의점

- **화면이 모델로 나간다.** README의 "What leaves your computer": 실행 중인 동안 **화면 프레임**(기본은 디스플레이 전체, "Private mode"는 한 앱 창만·나머지는 검게), **음성**(⌃Space 누른 동안, 또는 Live 켜진 동안 약 1초에 1프레임), **조작 대상 앱의 접근성 텍스트**(비밀번호 필드는 제외)가 고른 제공자(OpenRouter·OpenAI·Anthropic·Google·DeepSeek 등)로 간다 — 계획 한 턴에 한 번. 로컬 모델(Ollama 등)이면 전부 내 맥에 남는다. **회사 계정이 로그인된 화면이라면 무엇이 나가는지 먼저 정하고**, Private mode·`--exclude-app`(번들 ID로 앱 제외)을 쓰는 게 맞다.
- **아직 미서명 앱이다.** Apple Developer ID 서명·공증이 없어 DMG 첫 실행은 막히고 "확인 없이 열기"를 눌러야 한다(로드맵에 서명·공증 예정). 한 줄 설치 스크립트는 SHA-256을 먼저 확인한 뒤 격리 속성(quarantine)을 지운다. README는 **공식 다운로드는 릴리스 자산과 `walidboulanouar.github.io/freefall`·`freefall.run`의 설치 스크립트뿐**이라 경고하며 유사 저장소·사이트 제보를 요청한다. Windows MSI·Linux AppImage는 프리뷰·미서명.
- **가려지는 것의 구멍이 적혀 있다.** 비밀번호 관리자 가림은 **브라우저 확장 팝업과 Linux Wayland에서 적용되지 않는다**(README 명시). MCP 서버는 `127.0.0.1` + 베어러 토큰이지만 **토큰을 가진 누구라도 같은 브레인을 쓰고 화면 이미지를 볼 수 있다.**
- **규모가 곧 신호는 아니다.** 12-15 생성 이틀 뒤 공개된 프로젝트로 **열린 이슈 2,466·열린 PR 30**, 기여자 12명(유지보수자 1명이 53커밋). README는 **12-15 이후 외부 PR은 그대로 머지하지 않고 유지보수자 트리에 직접 포팅**(작성자를 공동작성자로 표기)한다고 적는다. 빠르게 움직이니 버전을 확인하고, 벤치마크 수치는 저장소 자체 측정("단일 실행, 벤치마크 아님"이라고 스스로 적은 수치 포함)으로 읽는다.
- **Intel Mac은 지원하지 않는다**(DMG가 Apple Silicon 전용이고, 소스 설치는 `cryptography` 49 이상이 Intel Mac용 휠이 없어 Rust·OpenSSL 3 빌드가 필요). 기능은 "내 앱 위에서 말로 조종"이라 **결제·송금·전송을 함께 쓸 때의 승인 습관**을 먼저 정하는 게 좋다.

---

## 3. vercel-labs/zerolang — 에이전트가 기계어를 직접 쓰고, `zero`가 실행 전에 검증한다

**저장소**: https://github.com/vercel-labs/zerolang · **사이트**: https://zerolang.ai (HTTP 200) · **문서**: https://zerolang.ai/docs/cli · **분류**: agent-workflows(에이전트 툴체인·언어·검증) · **만든 곳**: Vercel Labs (실험 프로젝트, Apache-2.0)

### 3-1 무엇인가

- README 첫 줄: *"Write the intent in plain English, and let agents write the machine code. No compiler, no build step. Agents write the machine code directly, and zerolang checks it before it runs."* — **컴파일러도 빌드 단계도 없이, 평문 의도(`intent.md`)를 사람이 정하고 코딩 에이전트가 x86-64·AArch64·WebAssembly 기계어를 hex 바이트로 직접 쓰면, `zero` CLI가 실행 전에 이중 디코더와 fail-closed 정적 검증기로 검사하는 툴체인**이다. Vercel Labs 배지("LABS EXPERIMENT")가 붙어 있고, https://vercel.com/labs#active-experiments 로 연결된다.
- **프로젝트 구조**(README 직접 확인): `intent.md`(무엇인지, 계획이 아니라 행동·비목표·자원 한도·모호한 판단 규칙을 현재형으로) · `tests/public.json`(리터럴 테스트 케이스, 표현식·프레임워크 없음) · `project.json`(이름 붙은 바이트 범위와 `allowed_edges` 등) · `exceptions.json`(검토·바이트 고정된 검증기 예외) · `revisions/<digest>/`(받아들인 이미지와 **HMAC 인증 `receipt.json`** — 키는 프로젝트 밖 `~/.zerolang/key` 또는 `ZEROLANG_KEY_FILE`). **`zero`는 `intent.md`를 해석하지 않는다** — 사람이 의도를 읽고 리뷰하며, 동작을 바꾸는 PR은 같은 커밋에서 `intent.md`도 고친다.
- **정적 검증이 이 툴의 본체다**(README 직접 확인): ① **이중 프로세스 내 디코딩** — 쓴 바이트를 같은 바이너리에 들어간 두 개의 독립 디코더(x86-64 `builtin-x64`, AArch64 `builtin-arm64`, WASM `builtin-wasm32`)가 모두 해독하고, 명령 경계·길이·opcode 분류·레지스터에서 하나라도 다르면 `decoder-disagreement`로 후보를 거부 ② **ISA 프로파일·허용 목록** — `zerolang-leaf-v1`, `zerolang-func-v2`, `zerolang-simd-v1`, `zerolang-avx2-v1`, `zerolang-avx512-v1`, AArch64용 `zerolang-leaf-arm64-v1`·`zerolang-neon-arm64-v1`(x18은 항상 거부), WASM 프로파일 11종 ③ **CFG·루프·메모리·호출 검사** — 환원 가능한 CFG·지배자 트리, 전방 추출 해석, 경계 지켜지는 루프 종료, 점프 테이블, 선언된 재귀 한도, 스택·callee-saved 레지스터 불변식, 선언된 구역·스택 경계 검사, 2~64바이트 정렬 검사(속성 확인 안 되는 접근은 `unaligned-memory-access`) ④ **ELF 이미지 syscall 정책** — 프로젝트가 `allowed_syscalls`(최대 128개)를 선언하면 그 상수가 든 직접 호출만 허용, 간접 점프·호출 거부 ⑤ **전체 프로젝트 검증** `zero verify --project <dir>` — ELF64 컨테이너(W^X·NX 스택·가드·CET IBT/SHSTK·AArch64 BTI/PAC), `GNU_PROPERTY` CPU 레벨, 모든 작성 범위, `exceptions.json` 감사 ⑥ `zero symbols`·`zero verify-leaf`·`zero infer-contract`·`zero audit` ⑦ 실험 플래그 `--experimental=prove`(SMT-LIB2 함수 정합성 증명, `zerolang-proof-receipt-v2`), `--experimental=hex-index`(읽기 전용 인덱스·검색·슬라이스), `zero coverage`(LCOV·JSON 내보내기, 실험).
- **실행·훼이즈·프로파일링**(README 직접 확인): Linux x86_64에서는 `guest-exec`가 후보 바이트를 **일회용 게스트**(user·pid·net·mnt·ipc·uts 네임스페이스, Landlock 파일 규칙, seccomp-bpf 허용 목록, W^X 매핑, 가드 페이지, 월·CPU·RSS 외부 한도, ptrace 호스트 판정)에서 돌린다. Linux aarch64는 소스 빌드한 `guest-exec`, **그 외 호스트(맥·윈도우 포함)는 내장 AArch64 에뮬레이터와 WASM 인터프리터**로 `linux-aarch64` 리프·정적 ELF·WASM 모듈을 검증·실행한다. `zero run-leaf`·`zero trace-leaf`(레지스터 추적, `--predict`와 첫 분기 보고)·`zero fuzz`(결정적 시드, 최단 크래시 입력 축소)·`zero profile`·`zero host-features`·하드웨어 브레이크포인트/워치포인트 4슬롯(`--break-offset`·`--watch-addr`).
- **MCP 서버**: `zero mcp`가 **읽기 전용 도구 7개**(`zero_verify`, `zero_prove`, `zero_test`, `zero_lint`, `zero_offset_propose`, `zero_hex_index_search`, `zero_hex_index_slice`)를 stdio JSON-RPC 2.0으로 제공한다. `.mcp.json`에 `"command": "zero", "args": ["mcp"]`. `zero lsp`도 단일 바이너리에 들어 있다.
- **타깃·예제**(README·사이트 직접 확인): 네이티브는 **Linux `x86_64`·`linux-aarch64`의 정적 PIE ELF64**(`W^X`, `non-executable stack`)만. WebAssembly는 `wasm32-core`·`wasm32-wasi`·`wasm32-browser`·`wasm64-core`·`wasm64-browser`와 4종 스레드 타깃. 예: `examples/yes` — **352바이트 정적 PIE W^X 리눅스 실행 파일**(ELF64 헤더 176 B + x86-64 코드 176 B, 링크 라이브러리 0) · `examples/ocean-wasm` — 5,970바이트 WASM SIMD 해양 시뮬레이션 + WebGPU 드로우 패스 · `examples/pingpong` — 6,349바이트 HTTP/1.1 서버(느린 클라이언트 3,000ms 마감, 26개 syscall 지점이 허용된 리눅스 syscall 15개에 대해 검사, 순수 리프 6개는 `--experimental=prove`로 증명). 사이트에는 `leaf_sum` 25바이트(10명령)가 검증되고 세 가지 다른 루틴(비단조 역방향 엣지·허용 안 된 opcode·불법 메모리 접근)은 거부된 예가 나온다.

### 3-2 규모·상태 (직접 확인)

| 항목 | 값 |
|---|---|
| 스타 / 포크 / 워처 | **6,020** / 377 / 32 |
| 열린 이슈 / 열린 PR | 17 / 12 |
| 라이선스 | **Apache-2.0** |
| 기여자 수 | **3명** (`ctate` 1,520커밋 · `lahfir` 2 · `Railly` 2) |
| 주 언어 / 저장소 크기 | TypeScript·C·Zig (`languages` API 기준) · `size` 89,099 KB — 약 **87 MB** · 기본 브랜치 `main` |
| 저장소 생성 | 2026-05-15 16:55 UTC |
| 최근 커밋 / 최근 푸시 | **2026-12-23 21:40 UTC** `7018bf6` "Update README opening (#843)" / 2026-12-23 21:42 UTC |
| 최근 커밋 (앞 5건) | 12-23 21:40 README 첫 문단 갱신 · 12-23 21:25 `write`·`write_all` 카탈로그 케이스 · 12-23 21:25 `run-leaf`·`trace-leaf`로 외부 ABI 심볼 실행·추적 · 12-23 20:25 `--experimental=prove` 아래 증명 커버리지 보고·게이트 · 12-23 19:53 외부 ABI 리프 검증·증명 |
| 릴리스 | **v0.17.0** (12-23 15:10 UTC, 자산 9개) · v0.16.0(12-22 23:26) · v0.15.0(12-22 14:11) · v0.14.4(12-22 02:05) · v0.14.3(12-21 20:28) — **총 25개**(첫 v0.1.0 2026-05-16) |
| 패키지 | `package.json` 이름 `zerolang` 0.17.0, Apache-2.0, `bin: zero` (npm 레지스트리에 공개되어 있지는 않음 — 릴리스 바이너리·설치 스크립트·소스 빌드로 설치) |
| 오늘 트렌딩 | TypeScript 일간 목록 13번째 **+17** |
| 사이트·설치 | https://zerolang.ai HTTP 200 · https://zerolang.ai/install.sh HTTP 200 · 릴리스 자산: Linux x64/arm64/musl, macOS arm64/x64, Windows x64 exe + `CHECKSUMS.txt` |

- **12-23의 X 반응(제3자)**: 22:27 UTC @luongnv89 — "Rattle(Anthropic) vs Blood(anomalyco) vs Zerolang(Vercel) 중 뭘 고를까… blood가 당장은 제일 재밌고, rattle은 검증 병목을 다루는 쪽으로 제일 흥미롭고, zerolang은 글쎄 — 에이전트가 좋아할지도." 20:18·20:24 UTC @tantaman — "zerolang은 생각이 작동하는 방식에 대한 오해처럼 보인다 / 최선의 변호는 모델이 이미 개념을 가중치에 갖고 있어 바이트는 출력 형식일 뿐이라는 것." 18:46 UTC @HaseebMir91 — "ZeroLang은 텍스트 파일이 아니라 바로 실행되는 그래프를 쓴다"는 요약. 18:36 UTC @ctatedev — "아직 내장 TLD는 없지만 에이전트가 쓰는 건 막을 게 없다. zerolang은 상수 시간 실행과 시크릿 삭제를 증명할 수 있다." 17:33 UTC @southpolesteve — 11월 이후 새 언어로 Blood·Truss·potetolang·zerolang·Alang·Ship·Mk·Axiom·Rattle을 나열. **스타·버전·기능은 저장소 값만 적었다.**
- 참고: 이 아카이브에는 12-20 글에서 `anthropics/rattle`(12-17 생성 이후 푸시 없음)을 제외 사유와 함께 언급했고, **anomalyco/blood**는 6절에 적었다.

### 3-3 설치와 첫 사용

```bash
# 1) 릴리스 바이너리 (macOS arm64/x64, Linux x64/arm64/musl, Windows x64)
curl -fsSL https://zerolang.ai/install.sh | sh
zero --help

# 2) 소스에서 (Node, pnpm, clang, lld)
git clone https://github.com/vercel-labs/zerolang && cd zerolang
pnpm install && pnpm run build
install -m 0755 dist/zero ~/.local/bin/zero
#    (Linux x64에서 guest-exec도 필요: install -m 0755 dist/guest-exec ~/.local/bin/guest-exec)

# 3) 첫 프로젝트 — 정적 PIE ELF64 템플릿에서 시작
zero new demo
zero observe --project demo --range leaf_main
zero write --project demo --range leaf_main --leaf-hex "31 c0 48 85 f6 74 11 31 d2 0f b6 0c 17 48 01 c8 48 ff c2 48 39 f2 72 f1 c3"
zero verify --project demo      # 실패하면 exit 1 (디코더 불일치·무한 루프·불법 메모리·허용 안 된 syscall)
zero test --project demo
zero receipt --project demo     # HMAC 인증 영수증

# 4) AArch64·WASM (맥에서도 내장 에뮬레이터/인터프리터로)
zero verify-leaf --target linux-aarch64 --hex "e0 03 01 aa c0 03 5f d6"
zero run-leaf --target linux-aarch64 --code-hex "e00301aac0035fd6" --stdin-hex "616263"
zero new demo-arm64 --template elf64-pie-arm64 && zero verify --project demo-arm64
zero validate-wasm ... && zero verify-wasm-leaf ...

# 5) 에이전트에 붙이기 — 읽기 전용 MCP 서버
#    .mcp.json: {"mcpServers":{"zero":{"command":"zero","args":["mcp"]}}}

# 6) 실험 — SMT 증명·커버리지·hex 인덱스
zero --experimental=prove prove ...      # 실험 명령
```

- 전제: **Linux x86_64·aarch64만 네이티브 ELF 실행**. macOS(arm64·x64)·Windows x64 바이너리는 `linux-aarch64` 리프·정적 ELF64 이미지와 WASM 모듈을 내장 AArch64 에뮬레이터·WASM 인터프리터로 검증·실행한다. 소스 빌드는 Node·pnpm·clang·lld. 프로젝트 이미지 상한은 `MAX_IMAGE_BYTES = 1,048,576`.

### 3-4 왜 쓸 만한가

- **"에이전트가 코드를 쓴다"의 다음 칸을 실험한다.** 컴파일러·빌드 단계를 없애고 **모델이 바로 바이트를 쓰게** 한 뒤, 사람이 읽을 수 있는 `intent.md`와 결과 바이너리를 묶고, 실행 전에 기계적으로 검증한다. "에이전트가 만든 코드를 어떻게 믿을 것인가"라는 질문에 대해 **실행 전 fail-closed 검증·HMAC 영수증·선택적 SMT 증명**으로 답하는 쪽이다.
- **결과물이 눈으로 확인되는 작은 바이너리**다 — 352바이트 `yes`, 6,349바이트 HTTP 서버, 5,970바이트 WASM 해양 시뮬레이션. 크기 자체를 실험의 주장으로 내세운다(사이트 "Measured artifact size": 손으로 쓴 sum_bytes 254바이트 vs Go static 1,589,410바이트).
- **에이전트와 붙는 문이 여러 개다.** `zero mcp`(읽기 전용 도구 7개), `zero lsp`, AGENTS.md·`skills/`·`catalog/`가 저장소에 들어 있고, 검증이 거부하면 `non-monotone-back-edge`·`opcode-not-allowed`·`illegal-memory-access` 같은 이유를 돌려준다 — 에이전트가 스스로 고치기 좋은 피드백이다.
- **이전 글과의 차이**: 12-11 **tear**는 결정론적 시뮬레이션·모델 기반 테스트 도구, 12-12 **Ponytail**은 "쓸데없는 코드를 안 쓰게" 하는 스킬, 12-21 **jcode**는 Rust 코딩 에이전트 하네스, 12-23 **open-code-review**는 리뷰 CLI였다. zerolang은 **에이전트가 쓰는 산출 형식 자체를 기계어로 내리고 검증기를 그 앞에 세운 실험**으로 자리가 다르다.

### 3-5 주의점

- **호스트에서 직접 실행하면 샌드박스가 아니다.** README의 Safety: *"zerolang executes machine code written by an author. Run untrusted candidates only inside a disposable, network-free guest with external limits, and never expose credentials, production data, or host infrastructure to them. A zerolang binary run directly on a host is not sandboxed."* 격리 실행은 Linux x86_64의 `guest-exec`(네임스페이스·Landlock·seccomp-bpf)나 내장 에뮬레이터를 거칠 때만 생긴다.
- **Vercel Labs 실험 프로젝트다.** 배지가 "LABS EXPERIMENT"이고, 실험 명령(`zero coverage`, `--experimental=hex-index`, `--experimental=prove`)은 *"메이저 릴리스 없이 바뀌거나 사라질 수 있다"*고 README가 적는다. 기여자가 사실상 1명(`ctate` 1,520커밋), 이틀 남짓(12-21 20:28~12-23 15:10 UTC) 사이 릴리스 5개 — **버전을 고정하고** 쓰는 게 맞다.
- **타깃 제약**: 네이티브 실행 파일은 Linux x86_64·aarch64뿐이다. 맥·윈도우에서는 AArch64 에뮬레이터·WASM 인터프리터로만 돌고, `guest-exec`의 Linux x86_64 격리(kernel 기능)도 Linux에서만 쓴다. 저장소가 약 87 MB(네이티브 바이너리·카탈로그 포함)로 크다.
- **검증기는 "할 수 없는 것은 거부"한다.** fail-closed라서 모르면 exit 1이다 — 좋은 성질이지만, 복잡한 프로그램은 정직하게 선언 가능한 구조로 쪼개야 하고, 이중 디코더·ISA 프로파일이 허용하는 명령 집합 밖이면 소스가 아무리 맞아도 거부된다. X에서 나온 회의도 그 지점("중간 개념 없이 바이트를 바로 쓰는가")이다 — 실험의 가설을 함께 검토하는 자세로 보는 게 맞다.
- **"제품"이 아니라 실험의 출발점이다.** 문서 사이트(zerolang.ai)와 `zero --help`·CHANGELOG·예제가 붙어 있지만, 쓰려는 일이 Linux 서버·WASM 모듈·작은 검증 가능한 루틴이 아니면 이득이 작다. `zero mcp` 도구가 전부 읽기 전용이라는 점(검증·증명·테스트·린트·hex 인덱스)도 기억해 둔다.

---

## 4. Motionsites-AI/walk-in-skill — 스크롤이 걷는 웹사이트, 짧은 카메라 필름을 프레임 단위로 묶어서

**저장소**: https://github.com/Motionsites-AI/walk-in-skill · **데모(방문형 웹사이트 6종)**: https://motionsites.ai/design/tea-house 등 · **분류**: agent-workflows(프론트·3D 웹·에이전트 스킬) · **만든 곳**: MotionSites (MIT — 스킬·6개 사이트·사진·영상 포함)

### 4-1 무엇인가

- README 첫 줄: *"Make your AI agent build websites people walk into."* — **사진 격자 대신, 스크롤하면 실제 장소 안으로 '걸어 들어가는' 첫 화면을 가진 웹사이트를 만들게 하는 Claude Code·Codex·Cursor용 스킬**과, 그 스킬이 출발점으로 쓰는 **완성 사이트 6종**(각각 MIT, `index.html` 한 파일과 전체 빌드 프롬프트 `PROMPT.md` 포함)이다.
- **SKILL.md가 밝히는 핵심**: *"The trick is not 3D modelling. Almost every site here is a short film of a camera move, decoded frame by frame and tied to the scroll position, with the page's text and buttons placed over it at the right moments."* — 3D 모델링이 아니라 **한 번의 끊김 없는 카메라 이동을 담은 4~8초짜리 필름**을 프레임 단위로 미리 디코드해 두고, 스크롤 위치를 하나의 시간 값으로 삼아 그 프레임과 글자·버튼을 함께 움직인다. **스크롤을 올리면 영상이 저절로 거꾸로 재생된다.** 예외 둘: `ghost-gallery`는 진짜 three.js 3D 방(6~20개 물건 사진만 있으면 됨), `bakery-tour`는 미니맵과 조명·오븐 스위치가 있는 자유 이동(가장 작업량 많음).
- **완성 사이트 6종**(README 표 직접 확인 — "산업"이 아니라 "걷는 방식"으로 고름):

| 참고 사이트 | 걷는 방식 | 고르는 경우 | 저장소 (스타) |
|---|---|---|---|
| **Barbershop Walk-In** | 거리에서 문을 지나 의자까지 한 번의 스크롤 스크럽 필름, 뒤에 전체 랜딩 페이지 | 대부분의 지역 사업장·살롱·클리닉·카페·가게 (가장 안전한 기본값) | `Motionsites-AI/barbershop-walk-in` (0) |
| **Gym Flythrough** | 체육관 바닥을 지나 요금 카드가 뜨고 위에서 내려다보기까지 한 시간 값이 전부 구동 | 한 공간에 보여 줄 요금·조건이 몇 개 있는 곳 | `Motionsites-AI/gym-flythrough` (10) |
| **Alpine Tower Ride** | 스틸 여러 정류장을 짧은 비행 클립으로 이어 엘리베이터 타고 꼭대기까지 | 층이 있는 건물·호텔·부동산 | `Motionsites-AI/alpine-tower-ride` (0) |
| **Chaverse Tea House** | 불 켜진 골목 필름이 한 번 재생되며 안으로 걸어 들어가 상품 슬라이더에 착지. 스크럽 없음(가장 가벼움) | 식당·카페·바·대표 상품 몇 개가 있는 브랜드 | `Motionsites-AI/chaverse-tea-house` (0) |
| **Ghost Gallery** | 진짜 3D 방(three.js) — 스크롤·드래그로 곡면 회랑을 걷고 물건을 눌러 열고 장바구니에 담기. 물건 사진만 필요 | 갤러리·인쇄소·포트폴리오·작은 상점 | `Motionsites-AI/ghost-gallery` (4) |
| **Bakery Tour** | 방 사이 자유 이동 + 미니맵, 조명·오븐 스위치로 장면이 바뀜(가장 작업량 많음) | 장소 자체가 상품인 체험형 투어 | `Motionsites-AI/bakery-tour` (67) |

- **스킬의 작업 순서**(SKILL.md 직접 확인): ① 브리프에서 장소·걷기(시작과 끝)·가진 미디어를 정하고 **모르는 것은 되묻지 않고 결정**(단, 진짜 이름과 영상 보유 여부는 묻고, 실제 사업체의 가격·주소·영업시간·후기는 지어내지 않음) ② 걷는 방식이 가장 비슷한 참고 하나를 고르고 이유를 한 줄로 말함 ③ 그 참고의 프롬프트(명세)를 끝까지 읽음 — 6종의 `references/prompts/*.md`가 15~37 KB ④ **정류장 3~6개로 걷기를 먼저 계획**해 보여 줌 ⑤ 미디어 확보(아래) ⑥ 한 파일 `index.html`(인라인 CSS·JS)과 `assets/`로 빌드 ⑦ 방문자처럼 검사 — 로컬 서버(`python3 -m http.server 8000`)로 띄우고, 위아래로 천천히 스크롤해 필름이 양방향으로 따라오는지·포스터가 먼저 뜨는지·폰 크기와 축소 애니메이션·콘솔 깨끗함 확인 ⑧ 넘겨줄 때 실행 방법·바꿀 미디어·지어낸 자리표시자를 목록으로 알림.
- **미디어 세 가지 길**(`references/media.md` 직접 확인): **A. 사용자 영상** — 한 번의 꾸준한 전진 이동, 끊는 곳 없이 4~8초로 자르고 H.264 1920×1080 25/30fps 무음(100~200프레임 권장, 30초 필름은 무거움), 첫 프레임을 포스터로 **B. 생성** — 스틸을 같은 화풍으로 먼저 만들고(16:9, 약 2700×1520), 스틸 k를 시작·k+1을 끝 프레임으로 받는 image-to-video 모델로 4~6초 클립, 이음매 확인, 유휴 루프는 시작=끝 프레임 클립 **C. 스탠드인** — MIT인 참고 사이트의 미디어(`https://motionsites-ai.github.io/<reference>/assets/...`)로 오늘 작동하는 사이트를 먼저 만들고 "Stand-in film" 태그를 달아 두고 나중에 교체.
- **끝의 행동 규칙**: 마지막 정류장 버튼은 실제로 뭔가 해야 한다(예약 도구 링크, `mailto:`, 전화번호, 폼 전송). 가짜 "예약되었습니다" 확인 화면은 절대 만들지 않는다. 실제 사업체에 대해 지어낸 것은 `[대괄호]` 자리표시자로 두고 넘겨줄 때 목록으로 알린다.

### 4-2 규모·상태 (직접 확인)

| 항목 | 값 |
|---|---|
| 스타 / 포크 / 워처 | **219** / 21 / 2 |
| 열린 이슈 / 열린 PR | 0 / 0 |
| 라이선스 | **MIT** — "the skill, the six sites, their pictures and their films" |
| 기여자 수 | **1명** |
| 주 언어 / 저장소 크기 | (스킬·문서) · `size` 7,261 KB — 약 **7.1 MB** · 기본 브랜치 `main` |
| 저장소 생성 | 2026-12-21 04:40 UTC |
| 최근 커밋 / 최근 푸시 | **2026-12-21 05:09 UTC** `cdcd866` "README: two ways to use it…" / 2026-12-21 05:09 UTC (커밋 3개) |
| 릴리스 | **v1.0.0** (2026-12-21 05:07 UTC) — 자산 `walk-in.zip`(Claude.ai·데스크톱 업로드용) |
| 토픽 | `agent-skill`, `claude-code`, `claude-skill`, `scroll-animation`, `website-template`, `landing-page`, `3d`, `interactive` |
| 데모 URL | `motionsites.ai/design/{bakery-tour, gym-flythrough, print-gallery, tea-house, barbershop-walk-in, alpine-tower-ride}` — 6개 모두 HTTP 200 (직접 확인) |
| 사이트 6종 저장소 | 모두 MIT, 12-17~21 생성 — bakery-tour 67★(약 86 MB) · gym-flythrough 10★(약 9.4 MB) · ghost-gallery 4★(약 0.9 MB) · chaverse-tea-house·barbershop-walk-in·alpine-tower-ride 0★(각 약 27·15·43 MB, 12-21 생성) |

- README 끝: 이 6종은 MotionSites의 "1,000+ 프롬프트·3D 사이트·템플릿" 중 6개라고 적는다(링크에 utm 파라미터).
- **오늘의 근거**: 저장소가 12-21 04:40 UTC(= 12-21 13:40 KST, 약 67시간 전) 생성으로 48시간 창보다 하루 앞서지만, 12-22~24 창의 일간 트렌딩 항목이 대부분 이미 다룬 것이어서 이 기간에 라이브 데모 6개와 v1.0.0(12-21 05:07 UTC, 6개 데모 한꺼번에 공개)을 직접 확인해 고른 신규다. 라이브 데모 6개가 모두 HTTP 200인지 직접 확인했고, 12-23~24 일간 트렌딩 상단에는 보이지 않아 **X·HN 반응은 따로 확인하지 못했다** — 저장소 값만 적는다.

### 4-3 설치와 첫 사용

```bash
# 1) Claude Code 플러그인으로
#    /plugin marketplace add Motionsites-AI/walk-in-skill
#    /plugin install walk-in@walk-in-skill
#    (GitHub SSH 키가 없으면 /plugin marketplace add https://github.com/Motionsites-AI/walk-in-skill.git)

# 2) Claude.ai·데스크톱: 릴리스 v1.0.0의 walk-in.zip을 Customize > Skills > + > Create skill > Upload a skill

# 3) Codex·Cursor 등 다른 에이전트: SKILL.md를 읽히고 장소를 말함
#    "Read https://github.com/Motionsites-AI/walk-in-skill/blob/main/plugins/walk-in/skills/walk-in/SKILL.md
#     and follow it. Then build a walk-in website for my [place]."

# 4) 손으로: plugins/walk-in/skills/walk-in 폴더를 ~/.claude/skills/ 에 복사

# 5) 참고 사이트 하나만 그대로 써 보기 (한 줄)
#    "Clone https://github.com/Motionsites-AI/chaverse-tea-house and preview it."
#    → index.html 한 파일 + assets/. 로컬 서버로 열기:
cd chaverse-tea-house && python3 -m http.server 8000
```

- 시도해 볼 말(SKILL.md·README 예): "내 가게 Kings & Co의 walk-in 사이트를 예약 버튼까지 만들어 줘" · "10초짜리 카페 들어가는 영상이 있는데 이걸 스크롤하는 사이트로 바꿔 줘" · "신축 아파트 타워: 로비에서 옥상까지 타고 올라가는 사이트".
- 필름을 직접 만들 때: 스틸(약 2700×1520) → start/end 프레임을 받는 image-to-video로 4~6초 클립 → 이음매 확인. 로컬 서버로 띄워야 한다(워커가 필름을 가져오므로 파일 더블클릭으론 로드 안 됨).

### 4-4 왜 쓸 만한가

- **"사진 격자 대신 장소에 들어가 보게 한다"는 웹 프레젠테이션 문법을, 완성 사이트 6종 + 실행 가능한 프롬프트로 내려 놓았다.** 6개가 각각 다른 걷기(스크럽 1회 이동·비행·정류장 연결·필름 한 번 재생·three.js 3D·자유 이동)를 보여 주고, 프롬프트가 사이즈·색·타이밍·동작까지 명세로 들어 있다.
- **기술적으로 얇고 단단하다.** 3D 엔진 없이 **프레임을 미리 디코드해 하나의 시간 값으로 그린다** — `video.currentTime` 스크럽의 버벅임을 피하고, 스크롤 업이 공짜로 역재생이 된다. 결과물은 `index.html` 한 파일(+ `assets/`), 사진만 있으면 3D 방(`ghost-gallery`)도 된다.
- **'차 하우스' 데모가 이 사용자 취향에 딱 맞는다.** `chaverse-tea-house`는 등불 켜진 골목을 지나 다실로 들어가 여섯 가지 차가 먹 붓 터치로 바뀌는 구성(README 설명) — 3D·웹 시각물과 차 콘텐츠를 같이 다루는 사람에게 참고·재료가 된다.
- **미디어가 없어도 오늘 작동하는 사이트**가 나온다(스탠드인, "Stand-in film" 태그). 영상 생성은 스킬이 **크레딧이 든다고 먼저 묻고** 함부로 돌리지 않게 적어 두었다.
- **이전 글과의 차이**: 12-07 **OpenUI**는 UI를 코드로 만들고, 12-20 **Pascal Editor**는 브라우저에서 3D 건물을 짓고, 12-22 **MengTo/Skills**는 3D 씬·게임·랜딩 스킬 310개 묶음이었다. walk-in-skill은 **'스크롤=걷기'라는 한 가지 문법을 완성 사이트와 프롬프트로 좁혀** 놓은 스킬이다.

### 4-5 주의점

- **갓 나온 작은 프로젝트다.** 12-21 생성·스타 219·기여자 1명·워처 2·커밋 3개. 릴리스는 v1.0.0 하나이고, 12-23~24 트렌딩·X·HN 반응은 확인되지 않았다. 실사용 전에 6개 데모를 직접 열어 필름 크기·로딩을 본다.
- **영상 생성은 돈이 든다.** `references/media.md`: "Video generation costs the user real credits, so ask before running it; if you cannot ask, don't." 스틸까지는 싸지만 클립 생성은 크레딧 — 스킬이 물어보게 되어 있는데도, 생성형 영상은 사용자 동의 없이 돌리면 안 된다. 참고 미디어는 **다른 사업체의 것**이므로 스탠드인 태그를 달고 나중에 교체해야 한다(스킬이 그렇게 적도록 되어 있으나 확인 필요).
- **사실을 지어내지 않는 규칙은 스킬 안에만 있다.** 실제 사업체의 가격·주소·시간·후기를 지어내면 안 되고, `[대괄호]` 자리표시자를 목록으로 보고해야 한다. 가짜 "예약되었습니다" 화면 금지. 결과 사이트를 그대로 공개하기 전에 이 목록을 사람이 확인해야 한다.
- **무게·서빙 제약**: 필름은 브라우저에서 프레임마다 디코드하므로 100~200프레임(4~8초)을 넘기면 무거워진다. 6개 저장소의 자산 합계가 약 185 MB(가장 큰 bakery-tour 약 86 MB, alpine-tower-ride 약 43 MB, chaverse-tea-house 약 27 MB). 반드시 **로컬 http 서버**로 띄워 확인(더블클릭 금지). 참고 페이지의 CDN 라이브러리는 같은 핀 버전으로 두거나 `assets/`에 저장할 수 있다.
- **스킬 공급망 주의는 그대로 적용된다.** 12-22 글에서 다룬 JFrog **LeaderboardCoup**(skills.sh 상위를 채운 악성 스킬 약 9,100개) 경고 이후에도, 스킬은 공식 저장소에서 받고 `SKILL.md`·`references/`를 먼저 읽는다. 여기 `SKILL.md`·`references/media.md`·`references/scrub.md`는 전부 평문 문서이고 `scripts/` 같은 실행 파일 목록은 보이지 않았지만(저장소 트리 확인), `npx skills add`류로 자동 설치하기 전에 내용을 직접 확인하는 게 맞다.

---

## 5. 고르는 법

| 하고 싶은 것 | 고를 것 | 첫 행동 |
|---|---|---|
| 말로 시켜 내 맥 화면의 앱을 조작하고 싶다(로그인된 사이트·앱 포함) | **freefall — Background 모드** | 앱 설치 → Demo로 먼저 해 보기 → 모델 키 또는 Ollama 연결 → 권한 3가지 부여 → ⌃Space로 말하기 |
| 다른 에이전트(Claude Code·Codex·Cursor)가 내 화면을 보고 조작하게 하고 싶다 | **freefall — `freefall mcp`** | `freefall mcp` → MCP 클라이언트에 등록 → 토큰·`127.0.0.1` 확인 |
| 화면·음성이 밖으로 안 나가게 하고 싶다 | **freefall — 로컬 모델 + `whisper-local`** | Ollama·LM Studio·vLLM 연결, 설정 > Voice "Voice stays on this Mac", Private mode |
| 말로 미리 계획만 보고 직접 누르고 싶다 / 위험한 앱은 가리며 쓰고 싶다 | **freefall — Dry-run·Guide·`--exclude-app`** | Dry-run으로 계획 확인 → Guide로 가리키기만 → 필요할 때만 Drive |
| 에이전트가 쓴 기계어(리눅스 리프·ELF·WASM)를 실행 전에 기계적으로 검사하고 싶다 | **zerolang — `zero verify`·`zero test`** | `zero new demo` → `zero observe` → `zero write` → `zero verify` → `zero receipt` |
| 에이전트에게 검증·증명·테스트 도구를 MCP로 쥐여 주고 싶다 | **zerolang — `zero mcp`** | `.mcp.json`에 `zero mcp` 등록(읽기 전용 도구 7개) |
| 맥에서 AArch64·WASM 조각을 검증·실행해 보고 싶다 | **zerolang — AArch64 내장 에뮬레이터·WASM 인터프리터** | `zero verify-leaf --target linux-aarch64 …`, `zero validate-wasm …` |
| 작은 핵심 루틴을 SMT로 증명해 보고 싶다 | **zerolang — `--experimental=prove`** | `zero --experimental=prove prove …` (실험 명령, 바뀔 수 있음) |
| 가게·카페·공간 사이트를 '걸어 들어가는' 형태로 만들고 싶다 | **walk-in-skill — Barbershop Walk-In(기본)** | 플러그인 설치 또는 `walk-in.zip` 업로드 → "내 가게 walk-in 사이트" 요청 |
| 차·카페처럼 대표 상품 몇 개를 보여 주는 가벼운 사이트 | **walk-in-skill — Chaverse Tea House** | `git clone … chaverse-tea-house`로 먼저 열어 보기(스크럽 없음, 가장 가벼움) |
| 스크롤·드래그로 걷는 진짜 3D 방에 물건을 진열 | **walk-in-skill — Ghost Gallery** | 물건 사진 6~20장 준비 → three.js 방에서 물건 누르기·장바구니 |
| 이미 필름·사진이 있다 | **walk-in-skill — A(사용자 영상)** | 4~8초·H.264 1920×1080·무음으로 자르고 첫 프레임을 포스터로 |
| 필름이 없고 영상 크레딧을 써도 된다 | **walk-in-skill — B(생성)** | 스틸 먼저 → start/end 프레임 image-to-video 클립 → 이음매 확인 |
| 기계어·언어 실험에 흥미가 없다 | 멈춤 | zerolang은 Vercel Labs 실험 — 관심이 없으면 `zero mcp`만 써 보고 넘어간다 |

- **진행 난이도 순**: walk-in-skill 참고 사이트 하나 복제(클론 → 로컬 서버) → freefall Demo·설치 → zerolang `zero new→verify` → walk-in-skill로 내 사이트 짓기(미디어 생성 포함) → freefall MCP 연동·zerolang `prove` — 실험 명령.
- **"오늘 바로 값어치가 나오는 것"은 freefall과 walk-in-skill**이다. freefall은 Demo로 키 없이 해 보고, walk-in-skill은 라이브 데모를 열어 보는 데 1분이면 된다. zerolang은 검증 철학과 산출물(352바이트 실행 파일)을 확인하는 데 가깝다.
- **회사 업무에 붙일 때**: freefall은 **화면·음성·접근성 텍스트가 모델로 나가는지**를 먼저 정하고(로컬 모델·Private mode·`--exclude-app`, 회사 계정 화면은 분리), 미서명 앱·MCP 토큰을 관리한다. zerolang은 **작성된 기계어를 호스트에서 직접 돌리지 말고** Linux `guest-exec`·에뮬레이터 안에서만 돌리며, 실험 API를 버전 고정한다. walk-in-skill은 **실제 사업체 사실·가짜 예약 확인 금지** 규칙을 확인하고, 스탠드인 미디어를 정식 교체한 뒤 공개한다.
- **셋을 같이 쓰는 그림**: **freefall**이 내 맥 화면에서 이메일·예약·파일 정리를 말로 처리하고(또는 `freefall mcp`로 다른 에이전트에 화면을 열어 주고), 코드·룬은 **zerolang**의 `zero verify`·`zero mcp`로 검증을 통과시키고, 그 결과 페이지를 **walk-in-skill**로 '걸어 들어가는' 웹사이트로 만든다. 셋 다 "에이전트에게 일할 공간과 검수 기준을 붙여 주는" 쪽이다.

---

## 6. 오늘 함께 떠 있었지만 뺀 것

- **erfanzar/inferrax(저장소는 `inferrax`, HN URL은 `inferrex`)** — **MIT**, **스타 327**·포크 13·열린 이슈 8, Rust, `size` 7,489 KB, **2026-12-22 23:17 UTC 생성**, **12-23 19:35 UTC 푸시**, 릴리스 **v0.1.0(12-23 15:04 UTC)**. "Rust + Metal 4.1로 바꿔 쓴 Apple Silicon 추론 전용 LLM 엔진·OpenAI/Anthropic 서버" — MLX SafeTensors를 읽기 전용 mmap으로 바로 읽고, 95B-A7B MoE를 ~23 GiB에 올린다(저장소 주장: MLX 42.62 GiB + 스왑 5.20 GiB 대비 23.19 GiB·스왑 0, 19 GiB 캐시에서 91.1 tok/s·MLX의 1.55배). `ANTHROPIC_BASE_URL=http://127.0.0.1:8085 ANTHROPIC_API_KEY=local claude`로 Claude Code를 바로 붙일 수 있다. **12-23 13:43 UTC HN Show HN 292점**, X에서도 12-23 22:19~23:25 UTC에 한국어·일본어·중국어 정리 글이 연달아 돌았다(예: @tau_home 23:19 UTC). **뺀 이유**: Apple Silicon 로컬 LLM 자리는 **12-09 oMLX**·**12-14 llmfit**이 최근 2주 안에 연달아 다뤘고, 요구 사양(32~36 GiB 이상 M5 Pro·M5 Max, macOS 27.3/Metal 4.1)이 이 사용자 맥의 사양과 맞는지 이 글에서 확인할 수 없어 6절로 내렸다. 맥 사양이 넉넉하면 단독으로 다시 볼 만하다.
- **anomalyco/blood** — **MIT**, **스타 7,268**·포크 217·열린 이슈 1,394, C, `size` 95,636 KB, **2026-12-12 01:26 UTC 생성**, **12-23 23:24 UTC 푸시**. "A stupidly fast language for building anything" — 시스템 프로그래밍 언어(네이티브·WebAssembly), 증분 체크(자기 저장소 360만 줄, 한 줄 변경 체크 ~0.2초), 필요 서비스(`needs { std.sys.Fs }`)를 함수에 적어 테스트에서 교체, 속성 기반 테스팅·모델 체킹, 소유권 검사(GC·수명 파라미터 없음), 구조적 동시성, 컴파일 타임 코드 생성. **12-22 20:37 UTC HN 597점**. README 경고: **pre-alpha, 1.0 전 하위 호환 없음, 소유권 검사에 알려진 구멍, 암호·TLS 감사 안 됨, 운영에 쓰지 말 것**. **뺀 이유**: 12-23 X에서 Rattle(Anthropic)·Blood·zerolang을 함께 비교하는 글이 돌았고(에이전트 시대의 새 언어 물결), 그중 이 글은 **zerolang을 대표로 골랐기** 때문에 6절에 둔다. 12-20 글에서 언급한 `anthropics/rattle`(12-17 생성 이후 푸시 없음)도 같은 물결이다.
- **Skydive 오픈소스 대체 물결의 나머지** — **saadkamal/opensky**(MIT, 스타 7,842·포크 1,159·열린 이슈 52, JS, `size` 96,720 KB, 12-14 22:23 생성, 12-23 23:20 푸시 — "macOS·Windows·Linux, ChatGPT/Gemini Live 또는 Ollama+Whisper로 오프라인"), **lyvvista/DeskDive**(Apache-2.0, 스타 5,837, Rust, 12-15 생성, 12-23 22:00 푸시), **PycKamil/skyfall**(MIT, 스타 1,808, Swift, 12-19 생성, 12-23 23:18 푸시 — Gemma·Apple Core AI 기반 로컬-퍼스트), **web-casa/divemakeup**(Apache-2.0, 스타 1,389, Go, 12-17 생성, 12-23 18:25 푸시 — 12-23 14:00 UTC ZDNET 소개), **manurueda/dardo**(MIT, 스타 78, Rust, 12-22 10:15 생성 — HN Show HN 58점 12-22 18:44 UTC), **RealtimeAgents/awesome-skydive-agents**, **nakasyou/skydive-niri-and-not-niri** 등. **뺀 이유**: 12-23 23:02 UTC @theresanaiforit의 "Skydive 나온 지 9일, 오픈소스가 수십 개" 정리에서 별 순으로 1위가 **freefall**이어서 freefall로 대표를 잡았고, 나머지는 6절에 이렇게 적는다. Skydive가 macOS 26+·ChatGPT Pro($100/월~) 전용인 것을 생각하면 크로스 플랫폼 `opensky`도 다음 타깃이다.
- **facebookincubator/origami-oss** — **Apache-2.0**, **스타 674**·포크 57·열린 이슈 12, Objective-C++, `size` 156,726 KB, **2026-12-16 21:15 UTC 생성**, **최근 푸시 12-20 14:05 UTC**(그 뒤 활동 없음) — Meta의 macOS 프로토타이핑 앱 Origami Studio(편집기·Core Animation 렌더러·C++ 엔진·iOS용 Origami Viewer) 오픈소스. Apple silicon 맥 + Xcode 빌드(첫 빌드 약 15분, 의존성 ~1 GB), `nix run github:facebookincubator/origami-oss`도 가능. **뺀 이유**: 12-16 생성으로 이 창(24~48시간) 안의 새 소식이 아니고, 최근 커밋도 12-20에서 멈춰 있다. 디자인 프로토타이핑에 관심 있으면 단독으로 볼 만하다.
- **Blender·3D 스킬 2종** — **YILING0013/character-rig-craft**(MIT, 스타 230·포크 20, Python, `size` 407 KB, 2026-12-22 02:53 생성·같은 날 푸시 — "AI 코딩 에이전트용 캐릭터 리깅·보정 변형·애니메이션 스킬, 경험 728건·자가 점검 절차·Blender 검사 스크립트 3개(읽기 전용 헤드리스)", 중국어, Blender 5.2/Windows 테스트) · **CheshireMew/character-3d**(MPL-2.0, 스타 129·포크 12, Python, `size` 28,993 KB, 2026-12-23 01:38 생성·10:15 푸시 — "AI가 캐릭터 원화를 보고 편집 가능한 Blender 모델을 만들고 고치게 하는 스킬·부품별 모델링 안내서") · **aimrdy/pixel-worlds**(MIT, 스타 46·포크 3, JS, `size` 19,175 KB, 2026-12-22 02:41 생성·16:31 푸시 — "작은 떠 있는 3D 세계를 짓는 Claude Code 스킬: 셀 셰이딩·픽셀 아트, WebGPU + Three.js, Node 20.12+, Windows에서 테스트"). **뺀 이유**: Blender·3D 스킬 자리는 **12-15 blender-skills**·**12-18 Humanoit**·**12-22 MengTo/Skills(character-rig 포함)**가 최근 일주일 안에 다뤘고, 오늘 셋과 자리가 겹친다. 3D 모델링·리깅을 직접 한다면 character-rig-craft의 "728건 경험 지식베이스 `scripts/kb.py ask`"는 다시 볼 만하다.
- **TKY-27/gemini-web-bridge** — MIT, 스타 157·포크 10, JavaScript, `size` 4,454 KB, 2026-12-21 09:13 생성, 12-22 19:37 푸시. "Gemini Web 모델을 Pi·DeepSeek Harness·Hermes·Codex CLI·OpenCode 2.x에서 쓰게 하는 루프백 OpenAI 호환 게이트웨이"(로컬 `Gemini-Web2API` 백엔드를 함께 설치·launchd/systemd 등록, Node 24+, 관리 콘솔 `127.0.0.1:18007`). README에 "Educational Purposes Only" 배지가 붙어 있다. **뺀 이유**: Gemini 웹 계정을 자동화해 게이트웨이로 감싸는 구조라 **이용약관·계정 위험**이 있고, 12-18 **magpie**(여러 AI 구독을 한 풀에 묶는 로컬 게이트웨이)와 자리가 겹친다.
- **그 밖에 오늘 목록에 있던 작은 신규들**: **enhengX/krita-relay**(MIT, 53★, 12-22 생성 — Codex·Claude Code가 macOS의 Krita 5 캔버스·레이어를 보고 고치고 내보내기) · **atharvamhaske/viral-hook-launch**(MIT, 75★, 12-23 생성 — 웹사이트 링크 하나로 7초 런치 영상, Remotion) · **benjilx/cli-kit**(MIT, 121★, 12-22 생성 — 타자로 만든 터미널 로딩·진행 막대·스피너, Rust) · **day50-dev/unrefuse**(80★, 12-22 생성 — Pi·Claude Code·OpenCode용, 거부(refusal)에 닿으면 자동 전환 플러그인) · **taylorotwell/tables**(323★, 라이선스 없음, macOS 네이티브 스프레드시트) · **context-dot-dev/slopsans**(409★, 라이선스 없음, AI 상투어에 밑줄을 긋는 OpenType 폰트) · **southforemancrack/Lossless-Scaling-Desktop**(746★, 라이선스 없음, HTML) — 성격이 오늘 셋과 다르거나 라이선스가 불분명해 뺐다.
- **오늘 트렌딩 상단의 이미 다룬 것들**: **NVIDIA/NOCA**(11,107★ +2,976 — 12-22 글)·**google/GNM**(8,956★ +1,059 — 12-20 후보)·**deepseek-ai/3FS**(12,537★ +494 — 12-23 제외)·**kalil0321/reverse-api-engineer**(8,531★ +851 — 12-21 글)·**google/skills**(27,152★ +430 — 12-18 글)·**sickn33/agentic-awesome-skills**(54,685★ +539 — 12-20·12-21 후보)·**HKUDS/Vibe-Trading**(43,124★ +744 — 12-22 후보)·**NVIDIA/garak**(12,909★ +508 — 12-06 글)·**google-research/harness2**(33,035★ +839 — 12-21 후보)·**alibaba/open-code-review**(60,337★ +419 — 12-23 글)·**openhackai/OpenHack**(5,744★ +821 — 12-20 후보)·**MengTo/Skills**(13,651★ +571 — 12-22 글)·**1jehuang/jcode**(23,955★ +269 — 12-21 글)·**nextlevelbuilder/ui-ux-pro-max-skill**(168,477★ +1,255 — 12-01 글)·**fastrepl/anarlog**(13,807★ +648 — 12-19 글)·**earendil-works/pi**(128,950★ +534 — 12-23 글)·**Jakubantalik/transitions.dev**(7,893★ +495 — 12-22 6절)·**Leonxlnx/cinetic**(11,559★ +1,287 — 12-19 글)·**wheresryan22/anatomy**(32,867★ +244 — 12-23 6절)·**affaan-m/ECC**(327,469★ +701 — 12-21 글)·**tt-a1i/archify**(113,687★ +304 — 12-08 글)·**vercel-labs/skills**(44,837★ +140 — 12-23 6절)·**beenuar/AiSOC**(9,474★ +65 — 12-17 확인 후 제외)·**sirkirby/unifi-mcp**(1,484★ +34 — 12-23 6절)·**coreyhaines31/marketingskills**(68,112★ +271 — 2026-01-15 생성·12-22 00:21 UTC 푸시, MIT, "Claude Code·AI 에이전트용 마케팅 스킬(CRO·카피·SEO·분석)"; 이 글의 창에서 새로 생긴 것이 아니고 개발 생산성 자리와 달라 뺐다)·**DuarteSantos8/openGym**(JS, 운동 기록) · **nautechsystems/nautilus_trader**(32,702★ +142, Rust — 2018년 생성 트레이딩 엔진, 신규 아님). **Rust 일간의 나머지**(ruvnet/RuView 110,028★ +676, ardia-browser/ardia 5,820★ +254, Ray-lea/Argus 34,570★ +1,660, vaultwarden, rustdesk 등)는 12-20·12-23 제외 목록에 있거나 오래된 프로젝트다. **twbs/bootstrap**(175,654★ +310)·**vitejs/vite**(85,032★ +291)·**mrdoob/three.js**(122,256★ +149)·**n8n-io/n8n**·**appwrite**·**directus**·**onlook-dev/onlook**·**motiondivision/motion** 같은 표준 도구는 늘 목록에 있어 다루지 않았다. **hacksider/Deep-Live-Cam**(101,478★ +858)은 딥페이크. **21ar/open-ui**(3,578★, 12-21 생성, 라이선스 없음)·**Bndrwe/bob**(3,474★, 12-23 6절)·**TiElixir/blender-anything**(2,082★, 12-23 6절)·**openai/jillclimb**(860★, 12-23 6절)·**huizhi-ai/AI-IAM**(853★, 12-23 6절)·**xzx34/PaperDraw**(1,140★, 12-23 6절)·**the-shop/mitnc**(23,429★, 12-19 생성 — "MIT + NO CLAUDE License" 비표준 라이선스)는 이전 글에서 이미 확인·제외했다.

---

## 7. 참고 링크

- walidboulanouar/freefall: https://github.com/walidboulanouar/freefall · https://freefall.run · https://walidboulanouar.github.io/freefall/ · 릴리스 https://github.com/walidboulanouar/freefall/releases/tag/v0.3.1 · `README.md` · `LICENSE` · `SECURITY.md` · `BENCHMARKS.md` · `CONTRIBUTING.md`
- Skydive 원문: https://openai.com/index/meet-skydive/ · https://learn.chatgpt.com/docs/features/skydive · https://help.openai.com/en/articles/20001745-using-skydive-on-mac-and-windows · Reuters 12-15(https://www.investing.com/news/stock-market-news/explainerwhat-is-openais-skydive-and-how-does-it-let-chatgpt-run-your-computer-5088532) · ZDNET divemakeup 기사(https://www.zdnet.com/innovation/dive-makeup-open-source-skydive-alternative/)
- freefall X(제3자): @theresanaiforit(https://x.com/theresanaiforit/status/2135873670690316449) · @iamsupersocks(https://x.com/iamsupersocks/status/2135874335143334223) · @SOHAMPATRA18(https://x.com/SOHAMPATRA18/status/2135742929352483128) · @r_u_thinking opensky 후기(https://x.com/r_u_thinking/status/2135763079849820560)
- vercel-labs/zerolang: https://github.com/vercel-labs/zerolang · https://zerolang.ai · https://zerolang.ai/docs/cli · 릴리스 https://github.com/vercel-labs/zerolang/releases/tag/v0.17.0 · `README.md` · `LICENSE` · `package.json` · `docs/artifact-contract.md` · `docs/wasm-contract.md` · `docs/experimental/prove.md` · https://vercel.com/labs#active-experiments
- zerolang X(제3자): @luongnv89(https://x.com/luongnv89/status/2135864970197762458) · @tantaman(https://x.com/tantaman/status/2135833873842074109)·(https://x.com/tantaman/status/2135832327494492566) · @HaseebMir91(https://x.com/HaseebMir91/status/2135809269761241218) · @ctatedev(https://x.com/ctatedev/status/2135806783037833220) · @southpolesteve(https://x.com/southpolesteve/status/2135790792124026905) · @caffeine2codes(https://x.com/caffeine2codes/status/2135800554748252279)
- Motionsites-AI/walk-in-skill: https://github.com/Motionsites-AI/walk-in-skill · 릴리스 https://github.com/Motionsites-AI/walk-in-skill/releases/tag/v1.0.0 · `README.md` · `LICENSE` · `plugins/walk-in/skills/walk-in/SKILL.md` · `references/media.md` · `references/scrub.md` · `references/prompts/` 6종 · https://motionsites.ai/design/tea-house
- walk-in 사이트 6종: https://github.com/Motionsites-AI/bakery-tour · https://github.com/Motionsites-AI/gym-flythrough · https://github.com/Motionsites-AI/ghost-gallery · https://github.com/Motionsites-AI/chaverse-tea-house · https://github.com/Motionsites-AI/barbershop-walk-in · https://github.com/Motionsites-AI/alpine-tower-ride
- 6절 참고: erfanzar/inferrax https://github.com/erfanzar/inferrax (HN https://news.ycombinator.com/item?id=51022963) · anomalyco/blood https://github.com/anomalyco/blood (HN https://news.ycombinator.com/item?id=51013015) · saadkamal/opensky https://github.com/saadkamal/opensky · lyvvista/DeskDive https://github.com/lyvvista/DeskDive · PycKamil/skyfall https://github.com/PycKamil/skyfall · web-casa/divemakeup https://github.com/web-casa/divemakeup · manurueda/dardo https://github.com/manurueda/dardo · facebookincubator/origami-oss https://github.com/facebookincubator/origami-oss · YILING0013/character-rig-craft https://github.com/YILING0013/character-rig-craft · CheshireMew/character-3d https://github.com/CheshireMew/character-3d · aimrdy/pixel-worlds https://github.com/aimrdy/pixel-worlds · TKY-27/gemini-web-bridge https://github.com/TKY-27/gemini-web-bridge · enhengX/krita-relay https://github.com/enhengX/krita-relay · atharvamhaske/viral-hook-launch https://github.com/atharvamhaske/viral-hook-launch · benjilx/cli-kit https://github.com/benjilx/cli-kit · day50-dev/unrefuse https://github.com/day50-dev/unrefuse · coreyhaines31/marketingskills https://github.com/coreyhaines31/marketingskills
- 같은 주제의 지난 글: 12-23 open-code-review·ego-lite·Pi · 12-22 MengTo/Skills·NOCA·agent-governance-toolkit · 12-21 ECC·jcode·reverse-api-engineer · 12-20 caveman·Pascal Editor·Mimik · 12-19 cinetic·cloudroom·anarlog · 12-18 gemini-skills·magpie·Humanoit · 12-17 claude-code-best-practice·explainer-video·Physika · 12-16 Skill Seekers·Decepticon·Horizon · 12-15 TokenEconomizer·blender-skills·youtube-agent-skill · 12-14 claude-animated-shorts·wigolo·llmfit · 12-13 Concat·ARTEX·pixelcore · 12-12 Ponytail·Cloudflare security-audit·GenOffice · 12-11 tear·Hindsight·threejs-game-skills · 12-10 Context Mode·awesome-design-md·ffmpeg-skill · 12-09 Orca·oMLX·last30days · 12-08 AutoClip·Chrome DevTools MCP·Archify · 12-07 fframes·Forma·OpenUI · 12-06 Claude Code·Codex 인기 스킬·플러그인 · 12-05 사내 코드·메신저 온보딩 29선 · 12-01 Leonxlnx/taste-skill·UI UX Pro Max
