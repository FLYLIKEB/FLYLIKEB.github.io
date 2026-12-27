---
image: "https://flylikeb.github.io/archive/assets/covers/agent-workflows.webp"
title: "인터넷은 에이전트가 읽고 · 지난 세션은 기억이 되고 · 진짜 폰은 에이전트가 조종한다 — Agent Reach · funes · Lusor (2026-12-28)"
archive_category: agent-workflows
date: 2026-12-28
summary: "로그인 벽 뒤의 샤오홍슈·B站·YouTube 자막·Reddit 댓글까지 에이전트가 읽게 하는 CLI·MCP·스킬 Agent Reach(Panniantong/Agent-Reach, MIT, 스타 126,619, 오늘 전체 3번째·Python 3번째 +1,925, 2026-02-24 생성·v1.6.3 12-22 08:48 UTC·릴리스 11개 — 기본 채널 빌리빌리·V2EX·GitHub·YouTube·웹, 선택 샤오홍슈·눈구·BOSS·샤오위저우·LinkedIn·Reddit, 실험 X·Facebook·Instagram, 읽기 전용, 로그인은 로컬 전용·Chrome에서 그 사이트 쿠키만 복사 — PyPI 동명 패키지는 다른 프로젝트·공식 도메인 agent-reach.ai·클라우드 버전 유료·실험 채널은 언제든 깨짐), Claude Code·Codex·Pi·Hermes·Antigravity의 지난 세션을 한 기억으로 모아 MCP로 꺼내고 Hugging Face 데이터셋으로 공유하는 huggingface/funes(Apache-2.0, Rust, 스타 1,675, 오늘 Rust 4번째 +336, 2026-06-18 생성·v1.15.0 12-09 08:39 UTC·릴리스 32개 — append-only 이벤트 로그·LLM 없는 결정론적 인덱싱·로컬 Lance 데이터셋·로컬 임베딩+리랭크, `funes add <agent>`가 MCP 읽기 도구와 훅을 설치, HF 데이터셋 비공개 기본·푸시에 TruffleHog 필요 — HF Hub 요청에 익명 설치 ID 전송(옵트아웃 있음)·설치 스크립트 curl|sh·macOS는 Apple Silicon만·passage가 클라우드 에이전트 컨텍스트로 들어감·통합은 저장소 밖 별도 코드), 진짜 아이폰·안드로이드 앱을 Claude Code·Codex·Cursor 등이 조종하게 하는 Lusor(lusor-ai/lusor, 루트 MIT·android-engine/android-app AGPL-3.0-only·ios-wda BSD-3, TypeScript, 스타 1,697, 오늘 전체 12번째·TS 2번째 +46, 2026-10-01 생성·v0.7.10 12-26 15:36 UTC·릴리스 20개 — `npx lusor-ai`·원격 MCP mcp.lusor.ai·`npx skills add lusor-ai/lusor`, 로컬 Android는 Wi-Fi/USB adb·에뮬레이터로 계정 없이 동작, 로컬 iPhone은 Mac+Xcode WebDriverAgent 필요, iOS 27 페어링은 TestFlight 베타+계정, Cloud Android 월 $40/대, AndroidWorld 116/116은 11-09 생산 빌드 주장이고 오픈소스 CLI는 벤치 측정 안 됨, skills-unverified의 커뮤니티 스킬 주의) — 2026-12-28 08:25~08:45 KST에 저장소·라이선스·스타·릴리스·설치·주의점을 직접 확인했다. xsearch가 이번에는 정상 동작해 X 게시물도 함께 읽었고, heygen-com/hyperframes·garrytan/gbrain·morluto/rea·paperclipai/paperclip·Donchitos/Claude-Code-Game-Studios·Gentleman-Programming/gentle-ai·DoneitP1/DepBisect 등은 6절에 근거와 뺀 이유를 적었다."
tags: ["Agent Reach", "Panniantong/Agent-Reach", "agent-reach", "에이전트 검색", "CLI", "MCP", "에이전트 스킬", "Claude Code", "Codex", "Cursor", "OpenClaw", "샤오홍슈", "RedNote", "빌리빌리", "Bilibili", "YouTube 자막", "Reddit", "V2EX", "GitHub", "Python", "MIT", "funes", "huggingface/funes", "Hugging Face", "에이전트 기억", "agent-memory", "MCP", "Rust", "Apache-2.0", "Lance", "HF Hub", "ATIF", "TruffleHog", "Pi", "Hermes", "Antigravity", "lusor", "lusor-ai/lusor", "Lusor", "phone-use", "phone agent", "iPhone", "Android", "adb", "WebDriverAgent", "Playwright", "CDP", "Pi", "TypeScript", "MIT", "AGPL-3.0", "BSD-3", "AndroidWorld", "에이전트"]
---

# 인터넷은 에이전트가 읽고 · 지난 세션은 기억이 되고 · 진짜 폰은 에이전트가 조종한다 — Agent Reach · funes · Lusor (2026-12-28)

- **무엇을 정리했나**: 2026-12-26~28 사이 GitHub 트렌딩·GitHub 신규 저장소 검색·Hacker News·X에서 새로 당겨진 것 중, (1) **로그인 벽 뒤의 샤오홍슈·B站·YouTube 자막·Reddit 댓글까지 에이전트가 읽게 하는 `Agent Reach`**(`Panniantong/Agent-Reach`) — 오늘 전체 트렌딩 3번째·Python 3번째(+1,925), 126,619★, 로컬 CLI·Claude Code 플러그인·스킬로 14개 채널을 읽는다, (2) **Claude Code·Codex·Pi·Hermes·Antigravity의 지난 세션을 한 기억으로 모아 MCP로 꺼내고 Hugging Face 데이터셋으로 공유하는 `funes`**(`huggingface/funes`) — 오늘 Rust 트렌딩 4번째(+336), Hugging Face가 공개한 Apache-2.0 Rust 바이너리, (3) **진짜 아이폰·안드로이드 앱을 Claude Code·Codex·Cursor 등이 조종하게 하는 `Lusor`**(`lusor-ai/lusor`) — 오늘 전체 12번째·TypeScript 2번째(+46), 최신 커밋 12-27 20:54 UTC. 자리가 서로 겹치지 않는 셋을 골랐다(에이전트의 눈 — 인터넷 읽기 / 에이전트의 기억 — 지난 세션 / 에이전트의 손 — 진짜 폰 조작).
- **확인 시각**: 2026-12-28 08:25~08:45 (KST) = 2026-12-27 23:25~23:45 (UTC). 스타·포크·워처·열린 이슈·라이선스·생성일·최근 푸시·최근 커밋·릴리스·기여자 수·저장소 크기·주 언어·토픽은 이 시각 `gh api`(저장소 엔드포인트)로 직접 읽은 값이고(스타 수는 23:37 UTC 스냅샷), 트렌딩 순위·'+오늘' 증가분은 같은 시각 `github.com/trending`의 전체·TypeScript·Python·Rust·Go·JavaScript·HTML·Shell 일간 목록에서 읽었다. 세 저장소의 `README`·`LICENSE`·`NOTICE`·`SECURITY.md`·설치 문서·`.claude-plugin/plugin.json`·`docs/add.md`·`docs/RATIONALE.md`·일부 X 게시물은 직접 열어 확인했다.
- **표기**: **저장소 주장**은 README·문서·릴리스 노트에 적힌 값, **제3자**는 다른 사람이 쓴 X 게시물·추적 사이트의 값, **직접 확인**은 이 글에서 API·저장소 파일로 확인한 값이다. 벤치마크 점수·성능 수치는 전부 **만든 쪽이 밝힌 값**이며 이 글에서 재현한 것이 아니다.
- **X 검색은 이번 실행에서 정상 동작했다** — `xsearch`가 2026-12-26~28 구간 쿼리로 게시물을 돌려줬다(12-26 실행에서는 `service_down`이었다). 후보별로 언급을 키워드 검색으로 확인했고, 각 절에 게시자·시각·URL을 적었다. 다만 이는 인기순·전수 수집이 아니라 **키워드 검색 결과**이고, X 게시물의 수치 주장(예: '1,377 stars')은 검증하지 않았다.
- **중복 제외**: 이미 정리한 것은 뺐다 — 오늘 목록 상단의 **Thysrael/Horizon**(전체 1번째 +1,578 — 12-16 글)·**0x0funky/agent-sprite-forge**(전체 2번째 +770 — 12-26 글)·**sergebulaev/linkedin-skills**(전체 4번째 +679 — 12-27 6절)·**google/or-tools**(전체 5번째 +645 — 12-27 6절)·**opendatalab/MinerU**(전체 6번째 +962 — 12-27 글)·**google-gemini/demolab**(전체 7번째 +505 — 12-25 글)·**openai/whisper**(전체 8번째 — 표준)·**yushui2022/Moltskin-Browser**(전체 9번째 +227 — 12-27 6절)·**agegr/pi-web**(전체 11번째 +196 — 12-26 6절)·**NVIDIA/warp**(전체 13번째 +208 — 표준)·**thesysdev/openui**(TS 4번째 +791 — 12-07 글)·**cheaper-inference/OmniRoute**(TS 5번째 +321 — 12-26 6절)·**ccch1mneyyy/dsh-TUI**(TS 9번째 +38 — 12-26 6절)·**meta/astryx**(TS 12번째 +397 — 12-04 무드모드 글)·**LodyAI/Lody**(TS 13번째 +19 — 12-27 6절)·**anthropics/claude-code-action**(TS 14번째 +308 — 12-06 devops 글)·**future-agi/future-agi**(Python 9번째 +674 — 12-26 글)·**microsoft/graphrag**(Python 10번째 +69 — 표준)·**kalil0321/reverse-api-engineer**(Python 11번째 +1,396 — 12-21 글)·**nextlevelbuilder/ui-ux-pro-max-skill**(Python 12번째 +1,274 — 12-01 글)·**pydantic/monty**(Rust 1번째 +67 — 12-25 6절)·**storytold/lightcraft**(Rust 8번째 +57 — 12-27 6절)·**alibaba/open-code-review**(Go 1번째 +624 — 12-23 글)·**armanlife/arman-vpn-client**(Go 3번째 +163 — 12-27 6절)·**affaan-m/ECC**(JS 10번째 +797 — 12-21 글)·**MyLuxy/overdrive**(JS 9번째 +52 — 12-27 6절)·**wondelai/skills**(Shell 3번째 +150 — 12-27 글)·**obra/superpowers**(Shell 6번째 +437 — 12-06 글) 같은 것. **uutils/coreutils**·**servo**·**gin**·**helm**·**prometheus**·**rancher**·**distrobox**·**fabric**·**nvm**·**ohmyzsh**·**deepspeed**·**fastapi**·**Unstructured-IO/unstructured** 같은 표준 도구도 뺐다. **heygen-com/hyperframes**·**garrytan/gbrain**·**morluto/rea**·**paperclipai/paperclip**·**Donchitos/Claude-Code-Game-Studios** 등은 6절에 근거와 뺀 이유를 적었다.
- **성격**: 순위나 통계가 아니다. 24~48시간 안에 확인된 것 중 성격이 겹치지 않는 셋을 골라, "무엇을 대체하고, 어떻게 깔고, 어디서 깨지는지"만 적었다.

---

## 1. 한 줄 결론

- 셋은 서로 다른 자리에 놓인다. **Agent Reach는 '에이전트의 눈'이다**(로그인해야 보이는 샤오홍슈 노트·댓글, B站·YouTube 자막, Reddit 스레드, V2EX, GitHub 이슈까지 — 한 CLI와 스킬로 읽는다), **funes는 '에이전트의 기억'이다**(Claude Code·Codex·Pi·Hermes·Antigravity의 지난 세션을 결정론적으로 인덱싱해 한 기억으로 모으고, MCP 읽기 도구로 꺼내며, 원하면 Hugging Face 데이터셋으로 공유한다), **Lusor는 '에이전트의 손'이다**(시뮬레이터가 아니라 진짜 아이폰·안드로이드 앱을 adb·WebDriverAgent로 읽고 누르고 입력한다).
- **라이선스**: Agent Reach는 **MIT**(`LICENSE`, Copyright (c) 2025 Agent Eyes). funes는 **Apache-2.0**(`LICENSE`). Lusor는 저장소 루트가 **MIT**(`LICENSE`, Copyright (c) 2026 Lusor, Inc.)이지만 `NOTICE`가 디렉터리별로 나눈다 — `apps/android-engine`·`apps/android-app`은 **AGPL-3.0-only**, `apps/ios-wda`는 **BSD-3-Clause**(Appium WebDriverAgent v16.5.0 포크, Facebook 저작권), 나머지 CLI·SDK·스킬·킷은 MIT. 셋 다 개인 사용은 가볍지만 **Lusor의 Android 앱·엔진 두 디렉터리에 AGPL이 붙은 점**은 읽어 둔다.
- **"값을 치르는 자리"가 셋 다 다르다.** Agent Reach는 **로컬 MIT 무료**(로그인은 내 브라우저 세션, 플랫폼 API 요금 없음)이고 클라우드 버전(`agent-reach.ai`)은 호출 성공분만 과금한다. funes는 **로컬 무료**(로컬 임베딩·리랭크 모델을 내려받고, Hugging Face 데이터셋은 내 계정 소유·비공개 기본, 공개 데모 데이터셋은 무료로 읽힘)다. Lusor는 **로컬 CLI MIT 무료(Android는 계정도 불필요)**이고 Cloud Android는 **월 $40/대**·계정/플랜이 필요하며, 에이전트 실행 모델 키(기본 `deepseek/deepseek-flash`, `DEEPSEEK_API_KEY`)는 별도다.
- **"오늘 뜬 것"의 근거가 셋 다 다르다.** Agent Reach는 오늘 **전체 3번째·Python 3번째(+1,925)**이고 X에서 12-27 23:15~23:28 UTC 사이 여러 계정이 소개. funes는 오늘 **Rust 4번째(+336)**이고 X에서 12-26~27 언급(HF 공식 블로그 `huggingface.co/blog/funes`는 9월 글). Lusor는 오늘 **전체 12번째·TypeScript 2번째(+46)**이고 최신 커밋이 **12-27 20:54 UTC**(오늘), X에서 12-27 17:05·21:20·21:40 UTC 언급.
- **유지보수 온도**: Agent Reach는 2026-02-24 생성, **릴리스 11개**(최신 v1.6.3 12-22 08:48 UTC), 최근 커밋 12-24 13:38 UTC `af15a76`, 기여자 `Panniantong` 467커밋(그 외 최대 18), 열린 이슈 293. funes는 2026-06-18 생성, **릴리스 32개**(최신 v1.15.0 12-09 08:39 UTC), 최근 커밋 12-16 08:52 UTC `3d02a04`, 기여자 `dacorvo` 1,026커밋 외 봇, 열린 이슈 **7**. Lusor는 2026-10-01 생성, **릴리스 20개**(최신 v0.7.10 12-26 15:36 UTC), 최근 커밋 12-27 20:54 UTC `732c4fc`, 기여자 `jethlo` 85커밋 외, 열린 이슈 18.

| | Panniantong/Agent-Reach | huggingface/funes | lusor-ai/lusor |
|---|---|---|---|
| 하는 일 | 로그인 벽 뒤 플랫폼까지 에이전트가 읽고 검색하는 CLI·MCP·스킬(14채널) | 지난 코딩 에이전트 세션을 한 기억으로 인덱싱해 MCP로 꺼내는 로컬 우선 기억 | 에이전트가 진짜 아이폰·안드로이드 앱을 읽고 누르고 입력하게 하는 CLI·MCP·킷 |
| 형태 | Python CLI + Claude Code 플러그인·스킬(`agent_reach/skill`) + 전용 헤드리스 브라우저 | Rust 단일 바이너리 + MCP 서버 + 통합 번들(`huggingface/funes-integrations`) + HF 데이터셋 | TypeScript CLI(`npx lusor-ai`)·원격 MCP(mcp.lusor.ai)·SDK·스킬·킷, Pi 런타임 기반 |
| 스타 (12-27 23:37 UTC) | **126,619** | **1,675** | **1,697** |
| 포크 / 워처 | 11,472 / 373 | 120 / 2 | 246 / 60 |
| 라이선스 | **MIT** | **Apache-2.0** | 루트 **MIT** · android-engine/android-app **AGPL-3.0-only** · ios-wda **BSD-3** |
| 저장소 생성 | 2026-02-24 | 2026-06-18 | 2026-10-01 |
| 최근 커밋 (UTC) | 2026-12-24 13:38 `af15a76` | 2026-12-16 08:52 `3d02a04` | 2026-12-27 20:54 `732c4fc` |
| 최신 릴리스 | **v1.6.3** (12-22 08:48 UTC) · 11개 | **v1.15.0** (12-09 08:39 UTC) · 32개 | **v0.7.10** (12-26 15:36 UTC) · 20개 |
| 열린 이슈 | 293 | 7 | 18 |
| 기여자 | `Panniantong` 467 · `LohseZSai` 18 · `remote-controlled-man` 9 외 | `dacorvo` 1,026 · 봇 2 · `surajsharan` 7 · `znation` 2 | `jethlo` 85 · `alyssamascarinas023-collab` 9 · `GtaV121VatG` 8 외 |
| 오늘 트렌딩 | 전체·Python **3번째 +1,925** | Rust **4번째 +336** | 전체 **12번째**·TS **2번째 +46** |
| 요구 사항 | Python 3.10+ · `uv` · 에이전트 명령 실행 허용 · 로그인 필요한 채널은 사용자 로그인 | macOS Apple Silicon · Linux x86_64/aarch64(glibc 2.35+) · Windows x86_64(10/11) · MCP 클라이언트 | Node 22.19+ 또는 Bun · Android는 adb(USB/Wi‑Fi/에뮬레이터) · iPhone은 Mac+Xcode(WDA) 또는 시뮬레이터 |
| 한 줄 위험 | PyPI 동명 패키지·닮은 도메인·실험 채널(자동화 차단)·로그인 쿠키 복사·플랫폼 약관/계정 리스크 | HF Hub에 익명 설치 ID 전송(옵트아웃 있음)·원본 대화가 로컬 저장·클라우드 에이전트 컨텍스트로 passage 전달·통합 코드는 별도 신뢰 | 실기기·실계정 자동화·iPhone은 Mac+Xcode 필요·iOS 27 페어링 계정·Cloud 월 $40/대·`skills-unverified` 커뮤니티 스킬 |

---

## 2. Panniantong/Agent-Reach — 에이전트가 로그인 벽 뒤의 인터넷을 읽는다

**저장소**: https://github.com/Panniantong/Agent-Reach · **웹**: https://agent-reach.ai · **분류**: agent-workflows(에이전트 검색·CLI·MCP·스킬) · **라이선스**: MIT

### 2-1 무엇인가

- README 첫 줄(중국어판): *"👁️ Agent Reach — 让你的 AI 读懂小红书、B站、YouTube、Reddit —— 不只是搜个标题"*. 한국어 README(`docs/README_ko.md`, 24.7 KB)의 첫 줄은 *"AI가 Reddit의 글과 댓글, YouTube 자막, 샤오홍슈(RedNote) 게시물까지 직접 읽습니다."* — **AI 에이전트가 로그인 벽 뒤에 있거나 범용 검색으로는 조각만 보이는 플랫폼의 글·댓글·자막·후기까지 직접 읽고 검색하도록 붙이는 로컬 CLI + 에이전트 스킬 + Claude Code 플러그인**이다.
- **왜 필요한지**(README 직접 확인): AI의 내장 웹 검색은 ① 로그인해야 전체가 보이는 콘텐츠(샤오홍슈 노트·댓글, 채용 JD, 소셜 플랫폼 글) ② 영상·팟캐스트의 속내용(B站·YouTube 자막, YouTube·샤오위저우 음성 전사) ③ 중국어 커뮤니티·수직 사이트(샤오홍슈, B站, V2EX, 눈구) ④ 깨끗한 구조화 정보(눈구 시세, V2EX 글과 전체 댓글, GitHub 저장소·이슈 토론)에서 막힌다. Agent Reach를 붙이면 *"帮我搜一下小红书上大家对 XX 产品的真实避坑评价，顺便看看高赞评论怎么说"* 같은 말로 앱이 직접 찾는다.
- **14개 채널**(README 표 직접 확인, 등급은 README 표기 그대로):
  - **기본**(설치하면 바로): `bilibili`(검색·영상 정보·인기·자막 — 자막은 로그인·QR 필요), `v2ex`(인기·노드·글과 댓글·사용자), `github`(저장소 검색·저장소/README·이슈와 PR 댓글), `youtube`(영상 정보·검색·자막·음성→텍스트; 전사는 Groq 또는 OpenAI 키 필요), `web`(웹 검색·웹 읽기 — 보루).
  - **선택**(말로 "帮我加上 XX" 하면 자동 설치·로그인): `xiaohongshu`(노트 검색·본문·댓글 — 로그인), `xueqiu`(실시간 시세·종목 검색·인기 글·인기 종목 — 시세는 로그인 불필요, 인기 글/종목은 로그인), `boss`(직무 검색·JD — 로그인), `xiaoyuzhou`(팟캐스트 전사 — Groq 키), `linkedin`(직무 검색·직무 상세 — 공개 직무는 로그인 불필요, 사이트 내 검색은 로그인), `reddit`(글 검색·본문·댓글·서브레딧 — 로그인).
  - **실험**(동작하지만 반(反)크롤링이 더 세서 언제든 깨질 수 있음): `twitter`(트윗 검색·프로필·사용자 트윗·스레드), `facebook`(검색·페이지 프로필), `instagram`(사용자 검색·프로필·게시물).
- **붙는 곳**(README·`.claude-plugin/plugin.json` 직접 확인): Claude Code, Codex, Cursor, OpenClaw, WorkBuddy, MCP를 지원하거나 로컬 명령을 실행하는 모든 에이전트. 저장소에 `.claude-plugin/plugin.json`·`marketplace.json`(버전 1.6.3, 작성자 Neo Reid, `skills: ["./agent_reach/skill"]`, 설명 *"Read-only CLI and MCP toolset for AI agents to read YouTube transcripts, Reddit threads, GitHub issues, X/Twitter posts, podcasts, and web pages."*)이 들어 있다(12-22 `#1154`에서 추가). 기본 설치 경로는 아래 2-3의 "에이전트에게 설치 문장을 던지는" 방식.
- **클라우드 버전**(README 직접 확인): ChatGPT·Claude 웹/앱처럼 설정을 자동으로 못 바꾸는 클라이언트는 **Agent Reach Cloud**(`https://agent-reach.ai/mcp/`, 원격 MCP·OAuth, HTTP API 키도 지원)로 붙인다. 작성자 팀이 호스팅하고 60+ 데이터 소스(더우인·틱톡·위챗 공식계정/영상채널 등)를 더 제공하지만 **호출 성공분만 과금**하는 유료 서비스이고, 로컬 오픈소스판은 14채널이다.

### 2-2 규모·상태 (직접 확인)

| 항목 | 값 |
|---|---|
| 스타 / 포크 / 워처 | **126,619** / 11,472 / 373 |
| 열린 이슈 | 293 |
| 라이선스 | **MIT** (`LICENSE`, Copyright (c) 2025 Agent Eyes) |
| 기여자 | `Panniantong` **467커밋** · `LohseZSai` 18 · `remote-controlled-man` 9 · `nyxst4ck` 9 · `PettingFishV` 6 · `ricardolaurito` 4 |
| 주 언어 / 저장소 크기 | **Python**(3.5 MB, `size` 3,570 KB) · 기본 브랜치 `main` |
| 저장소 생성 | 2026-02-24 02:10 UTC |
| 최근 커밋 / 최근 푸시 | **2026-12-24 13:38 UTC** `af15a76` *"docs: add five README translations and a seven-language switcher (#1172)"* / 같은 시각 |
| 최근 커밋 (앞 6건) | 12-24 13:38 `af15a76` README 5개 언어 추가+7개 언어 switcher(#1172) · 12-24 07:23 `135bde8` 공식 사이트·PyPI 고지 위치 내리기(#1171) · 12-22 17:05 `1571cbd` Claude Code 플러그인·마켓 매니페스트 추가(#1154) · 12-22 16:58 `c42e01a` 공식 도메인·PyPI 구분 고지(#1153) · 12-22 08:47 `aa2aaa6` release/v1.6.3 머지(#1152) · 12-22 08:45 `527e551` 1.6.3 준비 |
| 릴리스 | **v1.6.3** (2026-12-22 08:48 UTC) · v1.6.2 (12-12 07:18 UTC) · v1.6.1 (11-01 07:24 UTC) · v1.6.0 (10-23 06:45 UTC) · **총 11개** |
| 토픽 | `agent-infrastructure` · `ai-agent` · `ai-search` · `automation` · `bilibili` · `claude-code` · `cli` · `cursor` · `free-api` · `llm-tools` · `mcp` · `python` · `reddit-scraper` · `twitter-scraper` · `web-scraper` · `xiaohongshu` · `youtube-transcript` |
| 오늘 트렌딩 | 전체 **3번째 +1,925** · Python **3번째 +1,925** (전체 일간 13개·Python 일간 17개 중) |
| README 배지 | Trendshift *"GitHub Trending #1 Repository of the Day"* · Star History 배지 |
| 문서 언어 | 중국어 본문 + `docs/README_ko.md`·영어·일본어·스페인어·포르투갈어·아랍어 (7개 언어) |

- **제3자 반응(참고, 직접 재현 안 함)**: 12-27 23:16 UTC `@jiliang4469`가 *"Agent-Reach 就是给它补眼睛的：一个 CLI 读搜 X、Reddit、YouTube、GitHub、B站、小红书，本地装进 Claude Code、Codex、Cursor 都行，MIT 开源、不用给各平台 API 付费。今天 Trending 单日涨了 1,925 stars，总量 12.6 万。"*라며 *"这类工具抓平台内容，频率和账号风控自己把握，别拿主账号猛刷"*라고 경고했다. 23:25 UTC `@TiagerBao`는 *"小红书确实是最难啃的…装完 Agent-Reach 后直接跟它说一句'帮我加上小红书'就能拉正文和评论，记得顺手挂个小号就行"*. 23:26~23:28 UTC `@daveylan2`는 X 일간 포스팅용 세 스킬(Agent Reach + muse-xkit + Lieflat Less AI Tone) 중 첫 번째로 소개했다. 23:15·23:20 UTC `@senthazalravi`는 타밀어로 14채널·댓글·자막·로그인은 기기에 남는다고 소개했다. **스타·기능은 저장소 값만 적었다.**

### 2-3 설치와 첫 사용

```bash
# 1) 에이전트에게 이 문장을 그대로 던진다 (설치·업그레이드 모두 같은 한 문장)
#    "帮我安装 Agent Reach：https://raw.githubusercontent.com/Panniantong/Agent-Reach/main/docs/install.md"
#    (영어 문서 docs/README_en.md에도 같은 안내. 에이전트가 setup/update/1.5 이하 업그레이드를 알아서 한다)

# 2) 손으로 할 때 (macOS·Linux·Windows, uv 필요)
uv tool install https://github.com/Panniantong/Agent-Reach/releases/latest/download/agent-reach.zip
agent-reach setup        # 기본 채널 활성화 + 에이전트 스킬 설치
agent-reach version      # 1.6+는 JSON 한 개 출력 (ok / result / error.hint)
agent-reach update       # 프로그램·채널 도구·스킬 한 번에 업그레이드

# 3) 개발자용 수동 명령 (선택)
agent-reach channels                    # 채널 목록과 기능
agent-reach bilibili search "大模型"      # agent-reach <채널> <동작> [인자]
agent-reach read https://www.v2ex.com/t/123   # 링크를 보고 채널 자동 선택

# 4) 키는 채팅이 아니라 자기 터미널에서
agent-reach configure groq-key          # Groq 키 (YouTube 전사·샤오위저우)
```

- 설치 중 에이전트가 물을 수 있는 것(README): 명령 실행 허용(설정에서 켜기), `uv` 설치(거부 없이 쓸 수 있는 도구 — 없으면 에이전트가 먼저 설치하고 알린다), 선택 채널 추가 여부. 설치된 모든 것(채널 도구·로그인·설정)은 **`~/.agent-reach/` 한 폴더**에 모인다.
- 설치·업그레이드 문서(`docs/install.md` 직접 확인): `uv tool install`은 GitHub 릴리스의 `agent-reach.zip`을 쓴다. **"PyPI에 있는 `agent-reach` 패키지는 이 프로젝트가 아니니 절대 PyPI로 설치하지 말라"**고 문서 첫머리와 README 말미에 반복해 적어 두었다.
- 관리도 말로 한다(README 표): "看看 Agent Reach 状态"(채널별 작동 여부), "加上小红书 / 去掉小红书"(도구·로그인 설치/제거), "小红书登录过期了 / 换个账号 / 退出登录"(전용 로그인 창을 열어 **본인**이 로그인), "升级 Agent Reach", "卸载 Agent Reach"(지울 것 먼저 나열·확인 후 삭제), "让另一个 AI 也能用"(다른 에이전트에도 사용법 설치).
- 로그인이 필요한 채널은 처음 쓸 때 `agent-reach login <채널>`이 전용 브라우저 창을 열고 사용자가 직접 로그인한다. 에이전트는 대신 로그인하지 않고 비밀번호를 묻지 않으며 쿠키를 출력하지 않는다(`agent_reach/skill/references/sessions.md` 직접 확인).

### 2-4 왜 쓸 만한가

- **"검색해 줘"의 빈칸을 채운다.** 이 아카이브의 12-14 `wigolo`(로컬 검색·수집 MCP)·12-09 `last30days`(Reddit·X·유튜브 등 15개 소스 30일 반응)·12-16 `Skill Seekers`(문서→스킬)가 각자 다른 층이었다면, Agent Reach는 **로그인 벽 뒤(샤오홍슈 노트·댓글, B站·YouTube 자막, 레딧 스레드, V2EX, 채용 JD, 눈구)**를 에이전트가 직접 읽게 하는 쪽이다. 제목만 긁는 범용 검색과 달리 **본문·댓글·자막·전체 답글**을 가져온다는 점을 README가 강조한다.
- **설치가 한 문장이다.** 에이전트에게 install.md 주소를 주면 에이전트가 `uv`·Node·OpenCLI·브라우저 커널·스킬을 스스로 준비하고, `agent-reach setup`이 기본 채널(빌리빌리·V2EX·GitHub·YouTube·웹)을 켠다. channel 하나 추가·제거·로그인 갱신·업그레이드·삭제까지 말로 한다.
- **읽기 전용이고 로그인 상태가 기기에만 남는다**(README·sessions.md). 일상 Chrome과 분리된 전용 헤드리스 브라우저 프로필을 쓴다. 사용자 Chrome에 OpenCLI 확장이 연결돼 있으면 **그 사이트의 쿠키만 한 번** 복사해 전용 브라우저로 옮긴다(다른 사이트·비밀번호 보관소·브라우저 전체 폴더는 복사하지 않고, 원래 브라우저도 건드리지 않는다). 로그인 창은 `agent-reach login` 때만 열리고 10분 유휴 시 자동 닫힘. 같은 플랫폼 동시 2건·전체 4건 제한, 같은 플랫폼 검색 간 10초 간격.
- **한국어 문서가 있다**(`docs/README_ko.md`, 24.7 KB). 중국어 프로젝트지만 7개 언어 README가 있고, 한국어는 이번 12-24 커밋에서 추가된 5개 언어 중 하나다.
- **오늘의 화제성**: 전체 트렌딩 3번째(+1,925)·126,619★. 12-22 플러그인 매니페스트 추가와 12-24 다국어 README 이후 X에서 다시 퍼졌다.

### 2-5 주의점

- **PyPI 동명 패키지와 닮은 도메인은 다른 프로젝트다.** README·install.md가 반복해 경고한다 — PyPI의 `agent-reach`는 다른 개발자의 무관한 패키지이니 `pip install` 금지, 설치원은 GitHub 릴리스의 `agent-reach.zip`만. 공식 사이트는 **`agent-reach.ai` 하나**이고 `agentreach.cfd`·`agentreach.net` 같은 유사 도메인은 무관하다. **공식 토큰·코인·지갑·수수료 이벤트가 없다**는 사기 경고도 README 말미에 붙었다.
- **로그인 세션을 다룬다.** 처음 쓰는 사이트는 Chrome의 해당 사이트 쿠키를 전용 브라우저로 한 번 복사한다(OpenCLI 확장이 Chrome에 연결돼 있을 때). 메인 계정을 그대로 쓰면 플랫폼이 자동 접근을 제한할 수 있어 **README도 "보조 계정(小号)을 쓰라"고 권한다**. 로그인 창은 본인이 직접 하고, 키는 채팅에 붙이지 말고 `agent-reach configure groq-key`로 터미널에서 넣는다.
- **실험 채널(X·Facebook·Instagram)은 "언제든 깨질 수 있다"고 README가 표시**한다. 자동화 탐지가 세고, 우회(크롤링) 방식이므로 각 플랫폼 약관·계정 정지 리스크는 사용자 몫이다. X 게시물(@jiliang4469)도 *"频率和账号风控自己把握，别拿主账号猛刷"*라고 적었다.
- **클라우드 버전은 유료이고 계정 밖에서 돈다.** `agent-reach.ai`의 Agent Reach Cloud는 호출 성공분에만 과금(24시간 캐시 재사용·빈 결과·에러는 무료)하고, 60+ 소스(더우인·틱톡·위챗 공식계정/영상채널 등)를 내놓지만 **작성자 팀이 호스팅**한다. 로컬판만 쓰면 클라우드에 아무것도 안 보낸다.
- **README에 스폰서·제휴 링크가 있다**(직접 확인): Bright Data(`get.brightdata.com/bdenai`), RapidProxy(`?ref=pann`), BrowserAct, Tencent Cloud OpenClaw(`referral_code=G76Y819A`). 본문과 함께 광고 링크로 알고 읽는다.
- **주로 한 사람이 만든다.** 전체 기여 커밋의 대부분이 `Panniantong`(467커밋)이고 상위 기여자도 최대 18커밋이다. 열린 이슈 293, 마지막 푸시 12-24(4일 전). 하위 의존 도구(OpenCLI·bili-cli·boss-agent-cli·yt-dlp·Jina Reader·Exa)의 변화에 영향을 받는다(README 致谢).
- **몇몇 기능은 별도 키·로그인을 요구한다**: B站 자막(로그인), YouTube 음성 전사·샤오위저우 팟캐스트 전사(Groq 또는 OpenAI 키), 눈구 인기 글/종목(로그인, 세션이 몇 시간 만료 — 재로그인 필요), 레딧·샤오홍슈·LinkedIn 사이트 내 검색(로그인).
- 이 글에서 Agent Reach를 설치해 채널을 직접 읽어 보지는 않았다. 기능은 README·install.md·sessions.md·plugin.json 기준이다.

---

## 3. huggingface/funes — 지난 코딩 에이전트 세션을 한 기억으로, Hugging Face 데이터셋으로

**저장소**: https://github.com/huggingface/funes · **블로그**: https://huggingface.co/blog/funes · **통합**: https://github.com/huggingface/funes-integrations · **분류**: agent-workflows(에이전트 기억·MCP·Rust) · **라이선스**: Apache-2.0

### 3-1 무엇인가

- README 첫 줄: *"Durable memory for your AI coding agents."* — *"funes indexes your past sessions across all of them and lets any agent recall the past decisions, rationale, and findings. Your memory is a dataset you can publish to the Hugging Face Hub — then any machine, teammate, or agent can recall from it."* — **Claude Code·Codex·Pi·Hermes·Antigravity 같은 코딩 에이전트의 지난 세션 기록을 하나의 기억으로 인덱싱하고, 어떤 에이전트든 MCP 읽기 도구로 과거 결정·근거·발견을 꺼내게 하는 로컬 우선 기억 계층**이다. 이름은 보르헤스의 「기억의 천재 푸네스(Funes el memorioso)」에서 따왔다.
- **세 가지 문장으로 요약**(README 직접 확인):
  - **여러 에이전트가 한 기억을 쓴다** — 추가한 에이전트마다 같은 기억에 인덱싱하고, 검색 결과마다 어느 에이전트에서 온 것인지 표시한다. Claude Code에서 내린 결정을 Codex가 회상한다.
  - **기억은 Hugging Face 데이터셋이다** — Hugging Face **dataset** 저장소로 발행하면 다른 기기·팀원·(공개로 바꾸면) 누구나 `--memory` 한 플래그로 회상한다. funes가 만든 데이터셋 저장소는 **비공개가 기본**이고, 공개 전환은 Hub에서 명시적으로 해야 한다.
  - **에이전트가 스스로 회상한다** — funes를 붙이면 에이전트가 작업 중 알아서 `recall`을 호출한다.
- **설계 네 가지 선택**(`docs/RATIONALE.md` 직접 확인):
  1. **append-only 이벤트 로그** — 모든 청크는 불변·타임스탬프 기록이다. 사실이 바뀌면 옛 문단을 남기고 새 문단을 더한다. 무엇이 무엇을 대체하는지 쓰기 시점에 판단하지 않고, 읽는 쪽(모델·사람)이 보고 판단한다. *"what did we try before, and why did we move off it?"* 같은 질문이 살아남는다.
  2. **인제스트에 LLM이 없다** — parse → chunk → embed. 요약·사실 추출·재작성 없이 원문 문단을 정확한 출처(`session_id` + `turn_uuid`)와 함께 돌려준다. 같은 전사는 늘 같은 방식으로 인덱싱되고, 나쁜 결과는 실제 전사 줄로 추적된다.
  3. **로컬 우선·모델 무관** — 기억마다 정해진 로컬 임베딩 모델(영어 또는 다국어 중 선택)과 로컬 크로스인코더 리랭커를 쓴다. 상태는 재빌드 가능한 파생 기억(Lance 데이터셋)뿐이고 전사(transcript)가 원본이다. 회상은 하이브리드(벡터 + BM25) 뒤 깊은 풀만 리랭크.
  4. **회상은 당길 때만(pulled)** — 매 턴 스니펫을 밀어 넣지 않는다. 모델이 필요할 때 `recall`을 호출한다.
- **명령**(README·`docs/add.md` 직접 확인):
  - `funes add <agent> [memory]` — 한 번에 읽기 도구(`recall`, `get` 등)와 사용 지침, 기억을 최신으로 유지하는 훅(매 턴·세션 경계), 기존 세션 변환, 첫 인덱스를 설치. `<agent>`는 Hugging Face가 관리하는 `agy`(Antigravity)·`claude`·`codex`·`hermes`·`pi`이고, 커뮤니티 통합(opencode v2, jcode 등)은 `funes-integrations`의 `COMMUNITY.md` 목록.
  - `funes index [path]` · `funes compact` · `funes recall "…"` · `funes get …` · `funes sessions` / `sketch` / `scan` · `funes ask claude "…"`(또는 codex — 에이전트를 빌려 근거 있는 답) · `funes push <user|org>/funes-memory` · `funes bind <memory>` / `funes bind local` · `funes mcp [memory]` · `funes export <dir>`(ATIF 궤적) · `funes update` · `funes status`.
  - 공개 데모 데이터셋으로 설치 없이 바로 해 볼 수 있다(README): `funes recall "why is funes append-only" --memory huggingface/funes-memory` · `funes ask claude "why is funes append-only" --memory huggingface/funes-memory`.
- **통합 구조**(README·`funes-integrations` README 직접 확인): 통합 번들은 funes 저장소 밖 `huggingface/funes-integrations`(2026-09-25 생성, 7★)에 있고 에이전트별로 따로 릴리스된다. 각 번들은 MCP 서버(`funes mcp`) 또는 MCP 클라이언트가 없는 에이전트용 프런트, 전사 변환기, 훅(매 턴 바뀐 세션 인덱싱, 세션 경계마다 인덱싱·푸시, 바인딩된 기억이 있으면 마지막 푸시가 1시간 지난 턴에도 푸시)을 제공한다. 하위 에이전트 전사(`.../subagents/agent-*.jsonl`)도 인덱싱한다.
- **릴리스 노트**(직접 확인): v1.15.0(12-09 08:39 UTC) *"trajectory export and guideline recall"* · v1.14.0(12-01) *"Windows support and lighter MCP servers"* · v1.13.0(11-26) *"faster indexing and better recall"* · v1.12.0(11-10) *"improve recall reply"*.
- **HF 블로그**: `https://huggingface.co/blog/funes` — *"Give Your Coding Agents a Memory You Own"* (HTTP 200 확인; HN 9월 글 11점·6점). 새 프로젝트가 아니라 6월 생성·9월 블로그·12월 중순 v1.15.0까지 온 프로젝트가 오늘 다시 트렌딩에 올랐다.

### 3-2 규모·상태 (직접 확인)

| 항목 | 값 |
|---|---|
| 스타 / 포크 / 워처 | **1,675** / 120 / 2 |
| 열린 이슈 | **7** |
| 라이선스 | **Apache-2.0** (`LICENSE`) |
| 기여자 | `dacorvo` **1,026커밋** · `github-actions[bot]` 33 · `dependabot[bot]` 10 · `surajsharan` 7 · `hf-security-analysis[bot]` 3 · `znation` 2 |
| 주 언어 / 저장소 크기 | **Rust**(약 20 MB, `size` 20,229 KB) · 기본 브랜치 `main` |
| 저장소 생성 | 2026-06-18 11:33 UTC |
| 최근 커밋 / 최근 푸시 | **2026-12-16 08:52 UTC** `3d02a04` *"review: name the CI runners that skip the GPU tests"* / 2026-12-25 06:12 UTC |
| 최근 커밋 (앞 6건) | 12-16 08:52 `3d02a04` GPU 테스트 CI 러너 이름 · 12-16 08:45 `770d78e` cuda.yml rustup 설치 · 12-15 20:41 `3701b60` GPU 컨텍스트 두 번 파괴 방지 · 12-15 20:38 `0546d76` GPU 있는 곳에서만 cuda 점수 · 12-15 20:33 `df6f821` GPU 못 뜨면 GPU 테스트 건너뜀 · 12-15 20:31 `758c03b` CUDA 드라이버 없으면 에러 |
| 릴리스 | **v1.15.0** (2026-12-09 08:39 UTC) · v1.14.0 (12-01 18:27 UTC) · v1.13.0 (11-26 09:31 UTC) · v1.12.0 (11-10 11:06 UTC) · **총 32개** |
| 토픽 | `agent-memory` · `ai-agents` · `antigravity` · `claude` · `claude-code` · `codex` · `hermes` · `lance` · `llm-agents` · `mcp` · `pi` · `rust` |
| 오늘 트렌딩 | **Rust 4번째 +336** (Rust 일간 목록 9개 중) |
| README 데모 | GIF 3개 — 공개 데이터셋 `huggingface/funes-memory`로 설치 없이 회상, Claude Code 결정을 별도 세션의 Codex가 회상, 에이전트가 스스로 `recall` 호출 |
| 통합 저장소 | `huggingface/funes-integrations` — 2026-09-25 생성, 7★, 마지막 푸시 12-14 09:21 UTC, 라이선스 없음(API 표기) |

- **제3자 반응(참고, 직접 재현 안 함)**: 12-26 11:31 UTC `@Karthikvarmamkv` — *"switching between claude code and codex usually hurts because you lose why a decision was made, not just the diff. making session history portable across agents with @huggingface FUNES turns tool lock-in into a simple retrieval layer."* 12-26 23:24 UTC `@deksden_notes`(러시아어) — codex·agy·claude·pi·hermes 통합, 커뮤니티가 opencode(v2)·jcode 통합을 만들었다. 12-26 23:30 UTC `@HansenIsSo`는 데모 타임스탬프가 Claude의 결정보다 Codex의 회상이 빠르다며 *"It remembered the rehearsals 😂"*라고 놀렸는데, README도 같은 GIF 밑에 *"Those are earlier takes of this very demo — funes had already memorized the rehearsals"*라고 적어 두었다. 12-27 07:46 UTC `@atharcore` — *"Best tool for people Moving from Claude Code to Codex."* **스타·기능은 저장소 값만 적었다.**

### 3-3 설치와 첫 사용

```bash
# 1) 설치 — 단일 바이너리 (Linux·macOS: ~/.local/bin)
curl -fsSL "https://huggingface.co/buckets/huggingface/funes/resolve/install.sh" | sh
#    Windows (PowerShell 5.1+): irm "https://huggingface.co/buckets/huggingface/funes/resolve/install.ps1" | iex
#    옵션: -b <dir>(FUNES_INSTALL_DIR) · -v <tag>(FUNES_VERSION)

# 2) 에이전트에 붙이기 — 한 명령
funes add claude        # 또는 codex · agy · hermes · pi
funes add codex         # 같은 기억을 다른 에이전트에도
funes status            # recall이 내 기억을 읽는지 확인
funes update            # 바이너리 + 통합 최신으로

# 3) 기억을 Hugging Face 데이터셋으로 (선택)
funes add claude <user|org>/funes-memory   # 바인딩 + 첫 푸시 (비공개 기본)
funes bind <user|org>/other-memory
funes recall "…" --memory huggingface/funes-memory   # 공개 데모 데이터셋, 설치 없이
funes ask claude "…" --memory huggingface/funes-memory  # 에이전트 빌려 근거 있는 답
funes export <dir>      # ATIF 궤적 내보내기

# 4) 프라이버시 — 익명 설치 ID를 Hub에 보내지 않기
export DO_NOT_TRACK=1      # 또는 FUNES_NO_TELEMETRY=1  (~/.funes/install-id 삭제하면 새 ID)
```

- 플랫폼(설치 문서 직접 확인): **Linux x86_64·aarch64(glibc 2.35+), macOS Apple Silicon, Windows x86_64(10·11)**. 인텔 맥 바이너리는 목록에 없다. 추론은 macOS Accelerate·Linux/Windows 순수 Rust 백엔드이고, macOS 15+에서는 Metal GPU, Linux에서는 NVIDIA T4 이상 + cuBLAS 12/13가 있으면 GPU, 없으면 CPU. ONNX Runtime 백엔드 선택 빌드 가능.
- `funes add <agent>`는 처음에 "첫 인덱스를 만들지" 묻고, 거절하면 아무것도 설치하지 않는다. 터미널에서는 세션이 영어인지 다국어인지 물어 기억의 임베딩 모델을 정한다. HF 토큰이 있고 아직 바인딩된 기억이 없으면 `<user>/funes-memory`를 만들지 제안한다(거절하면 로컬 전용).
- `docs/add.md` 직접 확인: 발행(push)은 **TruffleHog**(비밀정보 스캔)가 `PATH`에 있거나 `FUNES_TRUFFLEHOG`로 지정돼야 한다. 없으면 모든 푸시가 실패한다(스캔하지 않은 내용을 내보내지 않으려고). 로컬 전용은 TruffleHog 불필요.

### 3-4 왜 쓸 만한가

- **에이전트를 바꿔도 맥락이 따라온다.** "Claude Code로 시작하고 다음 주에 Codex로 이어받기"가 아니라, 두 에이전트가 **같은 기억**을 회상한다(결과마다 출처 에이전트 표시). 12-11 `Hindsight`(git 히스토리·지난 세션에서 저장소별 기억), 12-10 `Context Mode`(도구 출력을 SQLite에)와 같은 자리지만, funes는 **여러 에이전트 + HF 데이터셋 발행 + LLM 없는 결정론적 원문 회상**이 다른 점이다.
- **원문·출처가 그대로 남는다.** 요약·재작성 없이 `session_id` + `turn_uuid`와 함께 실제 문단을 돌려주므로 에이전트가 *근거 문장을 인용*할 수 있고, 잘못된 결과는 어느 전사의 어느 줄인지 추적된다. 옛 결정·실패한 접근이 지워지지 않는 append-only다.
- **로컬 우선이고 모델을 바꿔도 기억이 안 움직인다.** 임베딩·리랭크가 전부 로컬이고 제3자 모델 서비스에 전사를 넘기지 않는다. 추론 모델은 무엇이든(에이전트가 쓰는 모델) 그대로 쓰고, 추후 회상은 그때의 더 좋은 모델이 판단한다.
- **작고 깔끔하다.** Hugging Face가 직접 관리하는 Apache-2.0 Rust 저장소로 열린 이슈 7, 릴리스 32개, v1.15.0(12-09)까지 정기 릴리스. `funes add` 한 번으로 훅까지 설치돼 세션이 끝날 때마다 자동으로 인덱싱·(바인딩 시) 푸시된다. GitHub·AI 검색이 아닌 저장소 검색 결과가 아니라 **오늘 Rust 트렌딩 4번째(+336)**로 올라왔다.
- **공개 기억을 읽어 볼 수 있다.** `huggingface/funes-memory`처럼 누군가 공개한 기억 데이터셋을 설치 없이 회상·질문에 쓸 수 있다. "*to think is to forget differences*"라는 Borges 인용처럼, 기억을 팀·기기 사이에서 옮길 수 있는 객체로 만든다.

### 3-5 주의점

- **Hugging Face Hub에 익명 설치 ID를 보낸다**(README 직접 확인). funes의 HF 요청 User-Agent에 버전·OS·무작위 익명 설치 ID(`~/.funes/install-id`, 첫 실행 때 만든 UUID — 호스트명·사용자·하드웨어·HF 계정과 무관)가 들어가고 Hub로만 간다. 설치 수·활성 설치 수(로컬 전용 설치 포함)를 세기 위한 것이라고 적혀 있다. **`DO_NOT_TRACK=1` 또는 `FUNES_NO_TELEMETRY=1`로 끄거나 파일을 삭제**한다. 설치 스크립트 다운로드는 스크립트 리비전·플랫폼만 보낸다.
- **설치가 curl | sh(또는 irm | iex)이고 체크섬이 같은 버킷에 있다.** 설치 문서 스스로 *"체크섬은 손상·잘림·불일치 다운로드를 잡지만 어디서 왔는지는 증명하지 못한다"*고 적는다. 바이너리는 릴리스 버킷의 `SHA256SUMS`로 검증한다.
- **기억에는 원문 전사가 그대로 들어간다.** 도구 출력·하위 에이전트 전사까지 인덱싱하므로 비밀번호·토큰·사내 정보가 섞여 있을 수 있다. 발행 시에는 *"항상 켜진 게이트"*가 자격 증명을 가리고, 가릴 수 없는 것은 보류한다고 하지만(RATIONALE·README), **로컬 기억 자체를 민감한 데이터로 다루고** 공개 데이터셋은 명시적으로만 만든다. 발행에는 TruffleHog가 필요하다.
- **읽는 쪽은 별도의 신뢰 경계다**(RATIONALE 직접 확인). 클라우드 코딩 에이전트가 `recall`을 호출하면 돌려준 문단이 그 에이전트의 컨텍스트로 들어가고, `funes ask`는 질문과 회상 문단을 선택한 에이전트의 제공자에게 보낸다. 민감한 내용이 호스팅 모델로 가면 안 되면 로컬 모델을 쓰거나 `funes recall` 출력을 직접 본다.
- **통합은 저장소 밖의 별도 코드다.** `funes add <agent>`는 통합의 `setup`을 **사용자 권한으로** 실행하고, 통합은 세션 기록과 훅을 넘겨받는다. funes는 자기가 발행한(HF 관리) 통합만 묻지 않고 실행하고, 다른 곳에서 온 통합은 터미널에서 한 번 확인을 받고 터미널 밖에서는 거부한다. 커뮤니티 통합은 각자 신뢰한다. Windows에서는 다른 사용자가 파일을 바꿀 수 있는지 판별하지 못하니 `%USERPROFILE%\.funes`를 다른 사용자가 쓸 수 있는 폴더로의 junction으로 두지 말라고 적는다.
- **기억마다 임베딩 모델이 하나다.** 다른 모델의 벡터는 푸시를 거부한다. 모델을 바꾸려면 전사에서 다시 빌드해야 한다(기억은 파생물이고 원문은 모든 행에 남는다).
- **합성(synthesis)은 하지 않는다.** RATIONALE이 스스로 "LLM이 정리·대체하는 지식베이스에 비해 교차 세션 종합·개체 관계 추론은 약하다"고 인정한다. funes는 *원문 회상 층*이고, 해석은 읽는 에이전트가 한다.
- **최신 릴리스가 오늘 것이 아니다.** v1.15.0은 12-09, 마지막 커밋은 12-16. 오늘의 상승은 새 릴리스라기보다 오늘 Rust 트렌딩과 X 언급(12-26~27)에 따른 재조명으로 보인다.
- 이 글에서 funes를 설치해 인덱싱·회상을 직접 돌려 보지는 않았다. 기능은 README·RATIONALE·add.md·installation.md 기준이다.

---

## 4. lusor-ai/lusor — 에이전트가 시뮬레이터가 아니라 진짜 폰의 앱을 조종한다

**저장소**: https://github.com/lusor-ai/lusor · **문서**: https://docs.lusor.ai · **웹**: https://lusor.ai · **분류**: agent-workflows(모바일 에이전트·MCP·스킬) · **라이선스**: 루트 MIT(일부 디렉터리 AGPL-3.0-only·BSD-3)

### 4-1 무엇인가

- README 헤더: *"Lusor: Bring agents to mobile. Real Cloud iPhones and Androids. Open Source."* — 본문: *"Drive real iPhone and Android apps from Claude, ChatGPT, Cursor, Codex, Grok, Hermes, or Pi, or from code with `@lusor/sdk` and `npx lusor-ai`."*
- **무엇을 대체하나**(README 직접 확인): 시뮬레이터는 내가 컴파일한 앱만 돌리고 앱스토어 설치·로그인된 소비자 상태가 없다. Lusor는 **사람들이 실제로 쓰는 진짜 iOS·Android 앱**을 내 폰 또는 Lusor Phone(클라우드)에서 스크레이프·크롤·조작한다. 흐름이 정해져 있으면 결정론적 `phone.*` 스크립트, 화면이 바뀌면 AI 에이전트 폴백, Android Chrome에는 CDP로 Playwright를 붙일 수 있다.
- **세 가지 시작점**(README 표 직접 확인):
  - **로컬 CLI** — `npx lusor-ai` (npm `lusor-ai` 0.2.10, MIT, Node ≥22.19.0 확인; Bun이면 `bunx --bun lusor-ai`).
  - **원격 MCP** — `https://mcp.lusor.ai/mcp` (Claude Code·Codex·Pi·Hermes·Cursor·Claude/ChatGPT/Grok 커스텀 커넥터).
  - **킷·앱 스킬** — `npx skills add lusor-ai/lusor`.
- **플랫폼별 로컬 경로**(README 직접 확인):
  - **Android**: Wi‑Fi(`adb connect`, 무선 디버깅), USB `adb`, Android 에뮬레이터로 **Mac 없이, Lusor 계정 없이** 동작한다.
  - **iPhone**: 로컬에서 돌리려면 **Mac + Xcode**가 필요하다. Lusor WebDriverAgent 러너를 격리 터널(`--wda-url`), USB `iproxy`, 또는 iOS 시뮬레이터로 붙인다.
  - **개인 iPhone 페어링**: iOS 27에서는 TestFlight 베타 앱으로 Wi‑Fi 페어링(컴퓨터 불필요, **Lusor 계정 필요**), iOS 17~26은 Lusor for Mac으로 페어링.
  - **Lusor Cloud Phones**: 호스팅 Cloud Android는 **월 $40/대**(계정·플랜 필요 — README 문구는 "Hosted Cloud Android phones ($40/month per phone)"), Cloud iPhone도 제공.
- **구성**(README 직접 확인): `packages/cli`·`packages/local`·`packages/sdk`·`packages/pi`·`crates/lusor-*`(iOS 러너·드라이버 포함)·`skills/`(앱별 내비게이션 매뉴얼)·`kits/`(결과 우선 작업 묶음)·`integrations/`(Herdr·Zed·n8n·Dify·LangFlow·Roo Code 등)·`plugins/`·`experimental/`. **Pi 런타임**(`@earendil-works/pi-coding-agent`, 12-23 글) 위에 `InteractEngine` 하나로 코딩 에이전트·SDK·CLI를 Android 드라이버(Wi‑Fi/USB/에뮬레이터)와 iPhone 드라이버(WDA 터널/USB/시뮬레이터), Lusor Cloud에 연결한다.
- **결정론적 제어**: `phone.snapshot()`·`phone.tap()`·`phone.type()`·`phone.press()`·`phone.back()`·`phone.open()`을 `{text|desc|id}` 셀렉터, 세대 표시 `{ref, seq}` 스냅샷 참조(`StaleRefError`)와 함께 Android·iOS 공통으로 쓴다. 화면을 Markdown으로 읽는 `scrape app://settings --formats markdown`, 화면 참조로 누르는 `interact`, 로컬 녹화는 `--record`를 줬을 때만 `recording.mp4`·`steps.json`을 로컬에 저장한다.
- **킷 예시**(README 표): `mobile-qa-checkout`(Checkout Overview에서 명시 전까지 Finish 누르지 않음), `amazon-price-compare`(읽기 전용), `airbnb-stay-finder`(읽기 전용), `tiktok-video-research`(읽기 전용), `social-trend-to-mobile-action` 등. `skills/`는 앱별 조작 매뉴얼, `skills-unverified/`는 커뮤니티 기여 스킬(12-27 20:54 UTC 머지된 Apple Health 스킬 등)이다.
- **클라우드 기능**(README 직접 확인): Vault/1Password `secrets`(비밀번호·일회용 코드를 모델 컨텍스트에 넣지 않고 폰 필드에 직접 입력), 실제 미국 수신 번호(`real_sim`·`voip`)와 Agent Mail, **Lusor Internet/GPS**(폰별 출구 IP 국가·주·도시·홈/모바일망·ASN, 회전/고정 IP, SOCKS5 프록시, GPS 위치·시간대 제어), Live View·녹화·`awaiting_human`(사람 응답 대기), `maxCredits` 지출 상한, **passcode/Face ID 프롬프트 자동 거절**.
- **AndroidWorld 벤치마크**(README 직접 확인): 2026-11-09 생산 빌드가 Mobilerun 채점기 116/116, Google 원래 채점기 114/116, 과제당 중앙값 48.2초, 총 모델 비용 $2.95 — **오픈소스 CLI와 로컬 러너는 벤치마크한 적이 없다**고 README가 명시한다.
- **비교표**(README): Callstack `agent-device`, Mobilerun, `mobile-mcp`, Midscene.js, Minitap `mobile-use`와 대조해 "결정론적 `phone.*` 스크립트 + 세대 참조 + 앱 데이터·영상 추출"을 Lusor의 자리로 둔다.

### 4-2 규모·상태 (직접 확인)

| 항목 | 값 |
|---|---|
| 스타 / 포크 / 워처 | **1,697** / 246 / 60 |
| 열린 이슈 | 18 |
| 라이선스 | 루트 **MIT** (`LICENSE`, Copyright (c) 2026 Lusor, Inc.) — `NOTICE`: `apps/android-engine`·`apps/android-app` **AGPL-3.0-only**, `apps/ios-wda` **BSD-3-Clause**(Appium WebDriverAgent v16.5.0 포크), 그 외 CLI·SDK·스킬·킷·통합 MIT. packages/sdk의 Fern 생성 런타임 Apache-2.0 |
| 기여자 | `jethlo` **85커밋** · `alyssamascarinas023-collab` 9 · `GtaV121VatG` 8 · `leonhelfinger` 5 · `mintlify[bot]` 5 |
| 주 언어 / 저장소 크기 | **TypeScript**(약 15 MB, `size` 15,483 KB) · 기본 브랜치 `main` |
| 저장소 생성 | 2026-10-01 14:47 UTC |
| 최근 커밋 / 최근 푸시 | **2026-12-27 20:54 UTC** `732c4fc` *"Merge pull request #144 from rohangandotra18/apple-health-skill"* / 같은 시각 |
| 최근 커밋 (앞 5건) | 12-27 20:54 `732c4fc` Apple Health(iPhone) 스킬을 skills-unverified에 추가(#144) · 12-27 20:28 `06e2e5a` Apple Health 스킬 추가 · 12-27 19:16 `48fe607` README npm·스타 배지·제품 영상 라벨 고침 · 12-27 18:39 `9ad1fb7` README 데모 GIF→정적 헤더+영상 링크 · 12-27 12:25 `297fb2d` Quran Android 스킬 추가(#138) |
| 릴리스 | **v0.7.10** (2026-12-26 15:36 UTC) · v0.7.9 (12-25 05:54 UTC) · v0.7.8 (12-25 02:13 UTC) · **총 20개** (npm `lusor-ai` 0.2.10은 12-26 15:38 UTC 배포, `@lusor/sdk` 2.3.0) |
| 토픽 | `android` · `android-automation` · `blood` · `ios-automation` · `iphone` · `mobile-automation` · `phone-agent` · `phone-use` · 외 |
| 오늘 트렌딩 | 전체 **12번째 +46** · TypeScript **2번째 +46** (전체 일간 13개·TS 일간 19개 중) |
| 문서 | 영어 README + `README.ko.md`·`onboarding.ko.md`(한국어 포함 다국어 링크) |
| npm | `lusor-ai` **0.2.10** MIT · `node >=22.19.0` (registry 직접 확인) · `@lusor/sdk` 2.3.0 |

- **제3자 반응(참고, 직접 재현 안 함)**: 12-27 17:05 UTC `@PromptToPR` — *"Your coding agent can drive a real phone now, not just a simulator. lusor-ai/lusor (MIT, 1,377 stars, TypeScript trending): Claude, Cursor or Codex run real iPhone/Android apps; Android over adb, no Mac needed; Playwright to Android Chrome via CDP."* 21:20 UTC `@ZionL54543`가 로컬 요구사항(Node 22.19+ 또는 Bun, Android adb, iPhone은 Mac+Xcode WDA, 기본 모델 `deepseek/deepseek-flash`·`DEEPSEEK_API_KEY`, 녹화는 `--record` 시 로컬 저장·Lusor로 업로드 안 함, *"Use Lusor only with accounts and apps you are allowed to use"*)을 정리했다. 21:40 UTC `@xiaoanlab`은 *"模拟器里全绿，真机一登就崩"*부터 *"本地安卓走Wi-Fi或USB就能连，不用注册，也不用Mac；iPhone本地跑要Mac加Xcode搭隧道，麻烦一截。没闲置机可租云端安卓，每月40美元…AndroidWorld 116题全对…是11月生产版成绩，开源CLI没测过…主力账号别一上来就交出去"*라고 적었다. **스타·기능은 저장소 값만 적었다.**

### 4-3 설치와 첫 사용

```bash
# 1) AI 에이전트에게 붙이는 한 줄 (Claude Code 예; Codex·Pi·Hermes·Cursor는 README 표의 명령)
claude mcp add --transport http lusor https://mcp.lusor.ai/mcp
#   Codex: codex mcp add lusor --url https://mcp.lusor.ai/mcp && codex mcp login lusor
#   스킬·킷을 한 번에:  npx skills add lusor-ai/lusor

# 2) 로컬에서 내 폰으로 (계정 불필요 — Android는 adb/USB/Wi-Fi/에뮬레이터)
npx lusor-ai devices
npx lusor-ai scrape app://settings --formats markdown      # 모델 키 없이 화면을 Markdown으로

# 3) 화면 참조로 직접 누르기 (결정론적 interact)
ID=$(npx lusor-ai interact app://settings --direct '[{"type":"state"}]' | jq -r .id)
npx lusor-ai interact --id "$ID" --direct '{"type":"tap","ref":"e2","seq":1}' --formats markdown
npx lusor-ai interact --id "$ID" --stop

# 4) 에이전트에게 한 과제 맡기기 (기본 모델 deepseek/deepseek-flash — DEEPSEEK_API_KEY 필요, --model로 변경)
export DEEPSEEK_API_KEY="sk-..."
npx lusor-ai run "Open Settings and tell me which Android version this phone runs." --record
#   로컬 녹화는 --record 시에만 ./lusor-artifacts/sessions/<id>/에 recording.mp4·steps.json 저장

# 5) 에이전트 온보딩 프롬프트(선택): https://lusor.ai/agent-onboarding/SKILL.md 를 읽고 내 폰 연결을 돕게 함
```

- Android는 `adb`가 `PATH`에 있으면 USB·Wi‑Fi(`adb connect`, 무선 디버깅)·에뮬레이터를 쓴다. iPhone 로컬은 Mac + Xcode에서 WebDriverAgent 러너를 띄워 `--wda-url`(격리 터널)·USB `iproxy`·iOS 시뮬레이터 중 하나로 붙인다.
- `run`과 `interact --prompt`에는 모델 키가 필요하고, `devices`·`scrape`·결정론적 `interact --direct`는 모델 키 없이 된다. 기본 모델은 `deepseek/deepseek-flash`이며 `DEEPSEEK_API_KEY`를 읽는다(X 게시물 @ZionL54543 기준; `--model`로 다른 제공자 지정).
- 클라우드는 `app.lusor.ai`에서 플랜·계정을 만들고 Lusor Vault/1Password·전화번호·Agent Mail 같은 Cloud 기능을 붙인다. `maxCredits`로 AI·클라우드 폰 분·녹화 합계 지출을 상한으로 막을 수 있다.

### 4-4 왜 쓸 만한가

- **"실기기 + 로그인된 상태"를 에이전트가 다룬다.** 12-23 `ego-lite`(사람과 에이전트가 브라우저 Space를 나눠 씀)·12-24 `freefall`(화면·음성 컴퓨터 사용)·12-22 `NOCA`(격리 VM의 컴퓨터 사용 에이전트)가 데스크톱·브라우저 층이었다면, Lusor는 **진짜 폰의 앱**(앱스토어 앱, 로그인 상태)을 읽고 누르는 쪽이다. 12-26 `dsh-Go`의 폰 조작과도 다른 자리(독립 CLI·MCP·SDK·킷)다.
- **Android는 계정 없이, Mac 없이 시작한다.** Wi‑Fi/USB adb·에뮬레이터로 `devices` → `scrape`까지 모델 키 없이 확인할 수 있어 "폰 화면을 마크다운으로 읽는다"는 걸 1분 만에 시험할 수 있다. iPhone도 Mac+Xcode가 있으면 시뮬레이터·WDA 터널로 같은 API를 쓴다.
- **결정론 스크립트 + 에이전트 폴백의 2단 구조.** 자주 쓰는 흐름은 `phone.*` 스크립트로 고정해 빠르고 싸게, 화면이 바뀌면 에이전트가 찾아간다. `{ref, seq}` 세대 참조로 오래된 참조를 `StaleRefError`로 걸러 주고, 결과 JSON Schema·일시정지 게이트(`mobile-qa-checkout`은 Finish 직전 멈춤)·읽기 전용 킷이 붙어 있다.
- **오늘 바로 최신이다.** 어제 v0.7.10, 오늘 20:54 UTC 커밋(커뮤니티 앱 스킬 PR), 최근 12-25~27 사이 releases 3개. 전체·TS 트렌딩에 동시에 올랐고 X에서 12-27 저녁부터 여러 게시물이 돌았다.
- **한국어 README·온보딩 문서**가 다국어 링크에 포함된다.

### 4-5 주의점

- **라이선스가 디렉터리별로 다르다.** 루트·CLI·SDK·스킬·킷은 MIT이지만 **`apps/android-engine`·`apps/android-app`은 AGPL-3.0-only**이고 `apps/ios-wda`는 BSD-3-Clause(WebDriverAgent 포크)다. Android 엔진·앱을 고쳐 서비스에 넣을 계획이면 AGPL 의무를 먼저 본다(NOTICE).
- **iPhone 로컬은 공짜가 아니라 번거롭다.** Mac + Xcode + WebDriverAgent 러너/터널(또는 시뮬레이터)이 필요하다. iOS 27 개인 페어링은 TestFlight 베타 앱과 **Lusor 계정**이 필요하고, iOS 17~26은 Lusor for Mac이 필요하다. Android만 로컬 계정 없이 된다.
- **클라우드는 유료다.** 호스팅 Cloud Android는 월 $40/대이고 계정·플랜이 필요하다. Cloud의 Vault·실제 미국 번호·출구 IP/GPS 제어 같은 기능은 Lusor Cloud 계정에 붙는다. 로컬 실행의 모델 키(`DEEPSEEK_API_KEY` 등) 비용은 별도다.
- **실기기·실계정 자동화다.** adb·WebDriverAgent는 기기 전체를 조작할 수 있다. README·X 게시물 모두 *"허용된 계정과 앱에만, 각 앱 약관을 지켜 쓰라"*고 적는다. 앱 자동화가 플랫폼 약관·계정 리스크에 닿을 수 있어 **주력 계정·주력 폰으로 처음부터 하지 말고 보조 기기·읽기 전용 킷부터** 해 보라는 것이 X 게시물(@xiaoanlab)의 조언이다.
- **`skills-unverified/`는 검증되지 않은 커뮤니티 스킬이다.** 12-27 머지된 Apple Health(iPhone) 스킬, Quran Android 스킬처럼 최근에도 계속 추가된다. 앱 스킬은 `read`·`act` 같은 능력(capabilities)을 선언하고 일부는 일시정지 게이트를 갖지만, 설치 전에 내용을 읽는다.
- **벤치마크를 오픈소스 CLI에 대면 안 된다.** AndroidWorld 116/116은 11-09 생산 빌드 주장이고 README 스스로 *"The open-source CLI and local runner in this repository have not been benchmarked"*라고 적는다. X의 @xiaoanlab도 같은 점을 짚었다.
- **Pi 런타임에 기댄다.** 12-23 글의 `earendil-works/pi`(`@earendil-works/pi-coding-agent`) 위에 올라가 있다. Pi 생태계의 변경을 따라간다.
- **아직 어리다.** 2026-10-01 생성, v0.7.10, 릴리스 20개, 기여자 `jethlo` 85커밋 중심, 열린 이슈 18. npm `lusor-ai` 0.2.10과 저장소 태그 v0.7.10의 버전 체계가 따로 움직인다.
- 이 글에서 실제 폰에 붙여 보지는 않았다. 기능은 README·NOTICE·npm registry·커밋 기준이며, 로컬 요구사항 일부(모델 키·Node 버전)는 X 게시물과 npm `engines`로 교차 확인했다.

---

## 5. 고르는 법

| 하고 싶은 것 | 고를 것 | 첫 행동 |
|---|---|---|
| 에이전트가 샤오홍슈·B站·YouTube 자막·Reddit 댓글까지 읽게 하고 싶다 | **Agent Reach — 로컬 기본 채널** | 에이전트에게 `docs/install.md` 주소를 던지기 → `agent-reach setup` → "帮我加上小红书" |
| 특정 채널만 골라 붙이고 싶다 | **Agent Reach — 채널 관리** | "看看 Agent Reach 状态" · "加上小红书" · "小红书登录过期了" · `agent-reach channels` |
| YouTube·팟캐스트 음성을 글로 옮기고 싶다 | **Agent Reach — Groq/OpenAI 키** | `agent-reach configure groq-key` → youtube 자막/전사 |
| 내 폰·PC에 아무것도 설치 않고 브라우저에서 읽게 하고 싶다 | **Agent Reach Cloud (유료)** | `https://agent-reach.ai/mcp/` 를 원격 MCP로 추가·OAuth (호출 성공분 과금) |
| Claude Code에서 내린 결정을 Codex가 기억하게 하고 싶다 | **funes — `funes add claude` → `funes add codex`** | 설치 스크립트 → `funes add claude` → `funes add codex` → `funes status` |
| 지난 세션 기억을 다른 맥·팀과 나누고 싶다 | **funes — HF 데이터셋 바인딩** | HF 토큰 → `funes add claude <user>/funes-memory`(비공개 기본) → `funes bind` |
| 공개된 남의 기억을 설치 없이 읽어 보고 싶다 | **funes — `--memory`** | `funes recall "…" --memory huggingface/funes-memory` · `funes ask claude "…" --memory …` |
| 원문·출처 그대로의 기억만 쌓고 싶다(요약·재작성 없음) | **funes — append-only·무LLM 인제스트** | `funes add <agent>` → 에이전트가 작업 중 스스로 `recall` |
| 민감한 내용이 Hub로 새지 않게 하고 싶다 | **funes — 텔레메트리 옵트아웃·로컬 전용** | `export FUNES_NO_TELEMETRY=1`, 바인딩 안 하면 로컬 전용, 발행 시 TruffleHog |
| 코딩 에이전트가 진짜 안드로이드 폰을 조종하게 하고 싶다 | **Lusor — 로컬 Android(계정 불필요)** | `adb` 준비 → `npx lusor-ai devices` → `scrape app://settings --formats markdown` |
| 코딩 에이전트가 아이폰 화면을 읽고 누르게 하고 싶다 | **Lusor — Mac+Xcode WDA 또는 시뮬레이터** | Xcode에서 WDA 러너 → `npx lusor-ai` → `claude mcp add … lusor https://mcp.lusor.ai/mcp` |
| 폰 클라우드 대수를 늘리거나 다른 번호·출구 IP로 실험하고 싶다 | **Lusor Cloud (월 $40/대~)** | `app.lusor.ai` 계정·플랜 → Cloud Android → `maxCredits` 상한 설정 |
| 앱 QA·쇼핑 가격 비교 같은 정해진 흐름을 돌리고 싶다 | **Lusor — kits** | `npx skills add lusor-ai/lusor` → `kits/mobile-qa-checkout` 등 일시정지 게이트 확인 |
| 회사·서비스에 넣을 코드를 고를 때 | 멈춤 | Lusor는 `apps/android-engine`·`android-app`이 AGPL-3.0-only, Agent Reach는 플랫폼 약관·로그인 쿠키, funes는 원문 전사 저장·발행 스캔 확인 |

- **진행 난이도 순**: Agent Reach 기본 채널 설치(분 단위) → funes `add`(분 단위, 첫 인덱스 빌드) → Lusor 로컬 Android `devices`·`scrape` → Lusor iPhone WDA/시뮬레이터 → Lusor Cloud·Agent Reach Cloud.
- **"오늘 바로 값어치가 나오는 것"은 Agent Reach와 funes다.** Agent Reach는 기본 채널(빌리빌리·V2EX·GitHub·YouTube·웹)만으로도 바로 읽히고, funes는 `funes add claude` 한 번이면 다음 세션부터 과거 결정이 검색된다. Lusor는 adb 붙은 안드로이드 폰이나 Mac+Xcode가 있어야 첫 화면을 본다.
- **같이 쓰는 그림**: 자료 조사(샤오홍슈·자막·레딧·V2EX)는 **Agent Reach**로 캐고, 그 조사에서 내린 결정과 이유는 **funes**가 다음 세션·다른 에이전트에 넘기고, 그 결과를 앱에서 확인하는 검증은 **Lusor**가 진짜 폰으로 돈다. 셋 다 "읽고(눈)·기억하고(기억)·실행한다(손)"의 다른 층이다.

---

## 6. 오늘 함께 떠 있었지만 뺀 것

- **heygen-com/hyperframes** — **Apache-2.0**, **스타 115,014**·포크 11,021·열린 이슈 299, TypeScript, `size` 606,828 KB(약 593 MB), 2026-03-10 생성, 12-27 17:30 UTC 푸시, **TS 7번째 +590**, 최신 **v0.10.79**(12-27 14:51 UTC)·오늘 하루 4개 릴리스(v0.10.76~79), 기여자 `miguel-heygen` 5,535 외. HeyGen의 오픈소스 AI 영상 편집기 — HTML로 쓰고 MP4로 렌더(헤드리스 Chrome+FFmpeg), 스킬 10종(`/hyperframes`, `/hyperframes-cli`, `/hyperframes-registry`, `/media-use`, `/reverse-any-video`, `/style-sampling` 등), CLI `npx hyperframes`, 스튜디오 앱·브라우저(무료 플랜, Pro $25/월), AWS Lambda 렌더, frame.md. **뺀 이유**: 12-13·12-14·12-15·12-16·12-17·12-18에 이어 **일곱 번째 보류**다. 여전히 0.x대(v0.10.79)이고 이달 영상 도구를 이미 여러 번 다뤘으며(12-10 ffmpeg-skill·12-13 Concat·12-14 claude-animated-shorts·12-17 explainer-video·12-19 cinetic), **한 편을 온전히 떼어 쓸 주제**로 남긴다.
- **garrytan/gbrain** — **MIT**, **스타 34,878**·포크 5,151·**열린 이슈 1,546**, TypeScript, `size` 2,924,855 KB(약 2.8 GB), 2026-04-05 생성, 12-27 23:15 UTC 푸시, **TS 16번째 +163**, 최신 v0.60.890.0(12-26 19:43 UTC), **릴리스 957개**, 기여자 `garrytan` 15,318·`time-attack` 1,278·`capy-ai[bot]` 764. *"GBrain gives your AI agents shared, cited memory over plain Markdown."* — 평문 Markdown 노트의 `[[wikilinks]]`·frontmatter를 타입 있는 그래프로 만들고 MCP·CLI로 인용 있는 답을 내는 에이전트 기억(기본 로컬 PGLite, 키 없이 키워드+그래프, Postgres+pgvector 선택, 호스팅 gbrain.io 유료, Bun 1.4.4+, npm의 `gbrain`은 무관한 패키지). **뺀 이유**: **오늘 2절(funes)과 같은 '에이전트 기억' 자리**이고, 하루에도 여러 번 올라가는 957개 릴리스·열린 이슈 1,546·2.8 GB 저장소·자체 벤치마크(README가 공개 벤치에서 한계도 적음)라 한 편으로 다루기엔 변동이 크다. Markdown 노트 기반 개인 지식그래프를 원하면 단독으로 볼 만하다.
- **morluto/rea** — **MIT**, **스타 512,695**·포크 121,628·열린 이슈 1,061, TypeScript, 2026-04-14 생성, 12-27 23:21 UTC 푸시, **TS 15번째 +1,013**. 코딩 에이전트가 앱·게임·웹·네이티브 바이너리·Android·펌웨어를 리버스 엔지니어링하도록 Hopper·Ghidra·IDA·Kuna·Frida·GDB와 연결하는 도구(`npx rea-agents setup`, MCP, 한국어 README 포함). **뺀 이유**: 12-18 글에서 적었듯 8개월 된 저장소의 스타 51만·포크 12만은 정상 분포가 아니어서 스타 수를 신뢰 신호로 보지 않았고, 12-21 `reverse-api-engineer`·12-23 `ego-lite`와도 리버싱 자리가 겹친다.
- **paperclipai/paperclip** — **MIT**, **스타 124,796**·포크 20,824·**열린 이슈 7,042**, TypeScript, `size` 694,457 KB(약 678 MB), 2026-03-02 생성, 12-27 23:27 UTC 푸시, **TS 11번째 +206**. *"If OpenClaw is an employee, Paperclip is the company"* — 여러 AI 에이전트를 조직도·예산·승인·권한으로 관리하는 Node.js 서버+React UI(OpenClaw·Claude Code·Codex·Cursor·Gemini CLI·OpenCode·Pi·Hermes·Kimi 등 하트비트 어댑터). **뺀 이유**: 12-15·12-16 글에서 적은 이유 그대로 — 12-09 `Orca`·12-19 `cloudroom` 등 '여러 에이전트 관리' 자리와 겹치고, 열린 이슈 7천 건·678 MB 저장소라 한 편으로 정리할 무게가 아니다.
- **Donchitos/Claude-Code-Game-Studios** — **MIT**, **스타 44,751**·포크 5,954·열린 이슈 114, Shell, `size` 5,612 KB, 2026-02-12 생성, **마지막 푸시 11-09**(약 7주 전), 최신 v1.3.0(11-09 15:24 UTC) *"make me a game"*, 기여자 `Donchitos` 44, **Shell 1번째 +169**. *"Turn Claude Code into a full game dev studio — 49 AI agents, 75 workflow skills"*. **뺀 이유**: 12-26 글에서 뺀 이유 그대로 — 11-09 이후 커밋이 없고 12-26 `agent-sprite-forge`·12-22 `MengTo/Skills` 게임 자리와 겹친다.
- **thisnick/agent-wechat** — **MIT**, **스타 2,399**·포크 1,154·열린 이슈 55, Rust, `size` 992,329 KB(약 969 MB), 2026-02-01 생성, 12-27 17:24 UTC 푸시, **Rust 3번째 +1,142**. *"Open source WeChat client alternative for desktop, CLI, API & AI agents (OpenClaw)"* — 위챗 클라이언트 대안. **뺀 이유**: 중국 위챗 전용이고 저장소가 약 1 GB다. 국내 채널과 거리가 있다.
- **Gentleman-Programming/gentle-ai** — **MIT**, **스타 10,124**·포크 928·열린 이슈 262, Go, `size` 100,794 KB, 2026-02-27 생성, 12-27 01:37 UTC 푸시, **Go 7번째 +9**. *"The deterministic engineering environment for the AI agent you already use"* — 17개 에이전트 통합, Engram 기억, Organic-Driven Development(ODD), 큐레이션 스킬·MCP·페르소나, 자체 벤치마크(n=1). **뺀 이유**: 12-21 `ECC`·12-12 `pstack`·12-27 `wondelai/skills` 같은 '에이전트 하네스·방법론' 자리와 겹치고, 오늘 증가분이 +9로 작다. 스페인어권 커뮤니티 중심.
- **EpicGames/unreal-engine-skills-for-claude-code-plugin** — **MIT**, **스타 2,270**·포크 260·열린 이슈 18, Shell, 75 KB, 2026-06-08 생성, **10-27 이후 푸시 없음**, Shell 4번째 +8. Epic Games의 언리얼 엔진용 Claude Code 스킬 플러그인. **뺀 이유**: 12-26 6절에서 적은 대로 두 달째 업데이트가 없다.
- **anhao/ai-pose-gallery-zh** — **MIT**, **스타 11,965**·포크 3,063·열린 이슈 23, TypeScript, `size` 1,509,316 KB(약 1.4 GB), 2026-10-27 생성, 12-24 푸시, **TS 3번째 +456**. *"AI Character Reference Workbench & ComfyUI Plugin — 4-in-1 gallery with 1,000 Original Character Sheets (3-view + outfit breakdown), Pose (Depth), Costume & Portrait"*. **뺀 이유**: AI 캐릭터 레퍼런스 갤러리·ComfyUI 플러그인으로 개발 도구 자리와 다르고 저장소가 1.4 GB다.
- **HeyPuter/everything** — **MIT**, **스타 14,368**·포크 1,468·열린 이슈 89, JavaScript, `size` 490,224 KB, 2026-10-13 생성, 12-18 푸시, **JS 2번째 +1,465**. *"We're rebuilding and open-sourcing the world's software from scratch"* — 상용 SaaS를 오픈소스로 다시 만드는 프로젝트. **뺀 이유**: 에이전트·개발 생산성 도구가 아니다.
- **jaisurya-dev-art/rigby2d** — **Apache-2.0**, **스타 777**·포크 91·열린 이슈 17, JavaScript, `size` 85,039 KB, 2026-10-13 생성, 12-24 푸시, **JS 6번째 +37**, 한국어 README 포함. 2D 스켈레탈 애니메이션 에디터(PSD 오토리깅·메시·IK·물리·립싱크·Godot/Unity 런타임, **MCP 서버 내장**). **뺀 이유**: 12-22 `MengTo/Skills`·12-26 `agent-sprite-forge` 3D/게임 자리와 겹치고 규모가 작다. 2D 리깅이 필요하면 단독으로 본다.
- **DoneitP1/DepBisect** — **MIT**, **스타 252**·포크 16·열린 이슈 38, Python, 241 KB, **2026-12-27 12:51 UTC 생성**(하루 전), 12-27 22:05 UTC 푸시. *"Find dependency-update combinations that break your tests in reproducible clean Python environments"* — 묶음 의존성 업데이트가 테스트를 깨뜨릴 때 델타 디버깅으로 최소 실패 조합을 찾고 격리 venv로 재현하는 CLI(PyPI `depbisect-cli`, `uv.lock` 서브셋 지원, 오프라인 wheelhouse 기본). **뺀 이유**: 만든 지 반나절이고 열린 이슈 38이 이미 열려 판단하기 이르다. 백엔드에서 Dependabot·Renovate 묶음 업데이트가 깨질 때 쓸 만하다 — 기록해 둔다.
- **Jonnyhlkw/muse-xkit** — **MIT**, **스타 771**·포크 89·열린 이슈 2, Python, 2026-12-10 생성, 12-18 푸시, 12-27 23:28 UTC `@daveylan2`가 X 일간 포스팅 3종 세트(Agent Reach·muse-xkit·Lieflat Less AI Tone) 중 하나로 소개. *"Free, login-free X toolkit for AI agents: read posts & comments, search X in 5 languages, track trends & hot lists. No API key, no cookies — Python stdlib only."* **뺀 이유**: X 전용이고 오늘 트렌딩 목록에 없다. Agent Reach의 실험적 twitter 채널과 자리가 비슷해 대안으로 적어 둔다(로그인·쿠키 없이 읽고 싶으면 단독으로).
- **alchaincyf/huashu-motion** — **MIT**, **스타 3,906**·포크 410·열린 이슈 1, JavaScript, 2026-10-18 생성, **12-10 푸시**, 43 MB. *"Commercial-grade launch films by your coding agent — point at the frame to change it"* (12-27 23:00 UTC `@Mongarde`의 영상 스킬 목록에 포함). **뺀 이유**: 영상 도구 자리 반복·6주 전 푸시. 같은 목록의 `Vincentwei1021/anything2explainer`·`getopenscreen/openscreen` 등도 자리가 겹친다.
- **오늘 만든 지 하루된 저장소들(12-26~27 생성, GitHub 검색 `created:2026-12-26..28 stars:>30`에서)** — **SSS-Sunshine/QwenDive**(MIT, 271★ · Qwen4‑35B‑A3B‑FP8 풀듀플렉스 음성+비전 Windows 데스크톱 코파일럿) · **deepopen-com/daacoo**(207★, NOASSERTION · Arduino ESP32 음성 AI) · **lishanglong90/koubou-video-edit**(MIT, 187★ · 중국어 세로형 토킹헤드 영상 편집 스킬) · **SiddDevZ/launch-video-skill**(MIT, 156★ JS · 제품 런치 영상 스킬) · **danielwh2/improve**(146★, 라이선스 없음) · **paipiange2/ai-minigame-publisher**(MIT, 137★ · 13개 플랫폼 미니게임 퍼블리싱 스킬) · **resarytrew/bookworm**(MIT, 136★ · 3D PDF/EPUB 리더) · **bikinmotion/bloodmotion**(Apache-2.0, 131★ · Blood 언어로 쓴 HTML→영상 엔진, HyperFrames 대안) · **skydivelight/SkydiveLight**(Apache-2.0, 122★ · 풀듀플렉스 음성·영상 컴퓨터 사용 에이전트, 12-24 `freefall` 자리) · **ReedG20/chop**(AGPL-3.0, 119★ · macOS 영상 편집기) · **saieno/FF6-HD2D**(406★, 라이선스 없음 · 비공식 FF6 HD‑2D 플레이어) · **Mail-0/BloodUI**(147★, NOASSERTION) · **alesha-pro/Tundra**(MIT, 140★ · Ampere 우선 LLM 추론 엔진) · **JacksonDam/32Silicon**(MIT, 150★ · 로제타 없이 애플 실리콘에서 32비트 인텔 맥 앱 실행) · **resarytrew** 등. **뺀 이유**: 전부 만든 지 하루~이틀이고, 상당수가 영상·3D·하드웨어 등 다른 자리이거나 라이선스·검증이 없다.
- **검증 실패·스팸·치트·익스플로잇** — 같은 검색 상위에는 **User-fpj/-NSFW-AI-Image-Video-Generator**(2,593★)·**ThornMinister31/Lossless-Scaling-Desktop**(1,643★)·**meliatikah9/puubg**(358★)·**traefik49/rustcht**(314★)·**bazelairflow/marvelrivalscheat**(292★)·**Fortnite/CS2 모드 메뉴**(175·174★)·GTA 6·Roblox 익스큐터·자동사냥 스크립트 등 113~136★가 동시에 몰린 저장소가 많아 메타데이터만 보고 걸러 냈다. **Ping-2o/lara-f2**(472★·AGPL-3.0 · ANE 커널 R/W 익스플로잇 툴박스)와 **kolbicz/Cyanide-terminus**(160★·AGPL-3.0 · iOS 27 개발)는 기기 커널 익스플로잇 계열이라 권하지 않고 다루지 않는다. **everettjf/PocketNT**(1,259★)·**ashhart/HKV**(671★)·**andrewtdiz/anime-pilot**(603★)·**RysanaOS/FTLC**(355★)·**davidfowl/wirelab**(181★)은 12-27 6절에서 이미 적었다.
- **오늘 트렌딩 상단의 이미 다룬 것들(12-28 08:33 KST 기준)**: 전체 — Thysrael/Horizon(+1,578 — 12-16 글) · 0x0funky/agent-sprite-forge(+770 — 12-26 글) · sergebulaev/linkedin-skills(+679 — 12-27 6절) · google/or-tools(+645 — 12-27 6절) · opendatalab/MinerU(+962 — 12-27 글) · google-gemini/demolab(+505 — 12-25 글) · openai/whisper(+249 — 표준) · yushui2022/Moltskin-Browser(+227 — 12-27 6절) · HeyPuter/everything(+1,465 — 위) · agegr/pi-web(+196 — 12-26 6절) · NVIDIA/warp(+208 — 표준); TypeScript — agegr/pi-web(1번째) · anhao/ai-pose-gallery-zh(+456 — 위) · thesysdev/openui(+791 — 12-07 글) · cheaper-inference/OmniRoute(+321 — 12-26 6절) · WhiskeySockets/Baileys(+40 — 표준) · heygen-com/hyperframes(+590 — 위) · microsoft/playwright(+99 — 표준) · ccch1mneyyy/dsh-TUI(+38 — 12-26 6절) · TanStack/query(+28 — 표준) · paperclipai/paperclip(+206 — 위) · meta/astryx(+397 — 12-04 글) · LodyAI/Lody(+19 — 12-27 6절) · anthropics/claude-code-action(+308 — 12-06 devops 글) · morluto/rea(+1,013 — 위) · garrytan/gbrain(+163 — 위) · typeorm(+8 — 표준) · seerr-team/seerr(+12 — 표준) · ant-design(+29 — 표준); Python — Horizon · agent-sprite-forge · MinerU · future-agi(+674 — 12-26 글) · microsoft/graphrag(+69 — 표준) · kalil0321/reverse-api-engineer(+1,396 — 12-21 글) · nextlevelbuilder/ui-ux-pro-max-skill(+1,274 — 12-01 글) · microsoft/agent-lightning(+78 — 표준 연구 툴킷) · fastapi(+80 — 표준) · goldmansachs/gs-quant(+163 — 금융 툴킷) · ex-ussr-kinship-research(+70 — 계보 연구 스킬) · DeepSpeed(+6 — 표준); Rust — pydantic/monty(+67 — 12-25 6절) · uutils/coreutils(+12 — 표준) · storytold/lightcraft(+57 — 12-27 6절) · DerpcatMusic/KONTRA(+65 — 무료 샘플러) · influxdb(+7 — 표준) · flectar(+114 — 메일 클라이언트) · servo(+29 — 표준); Go — alibaba/open-code-review(+624 — 12-23 글) · gin(+22 — 표준) · armanlife/arman-vpn-client(+163 — 12-27 6절) · junegunn(+28 — 표준) · rancher(+8 — 표준) · netbirdio(+104 — 표준) · Gentleman-Programming/gentle-ai(+9 — 위) · helm(+10)·prometheus(+27)·opencost(0) · Fabric(+12 — 표준) · 89luca89/distrobox(+46 — 12-27 6절) · margbug01/OpenBar(+108 — 증권 앱) · openbkn-ai/bkn-foundry(+76 — 온톨로지) · go-git(0) · dagucloud(+25) · gascity(+3) · karmada(0) · sqlc(+7) · vllm(+2); JavaScript — google-gemini/demolab(+505) · HeyPuter/everything(+1,465) · serhii-londar/open-source-mac-os-apps(+105) · WorldFlowAI/everything-claude-code(+55 — 라이선스 없음·1월 생성 후 같은 분 푸시) · lodash(+38 — 표준) · jaisurya-dev-art/rigby2d(+37 — 위) · express(+52 — 표준) · wangrongding/wechat-bot(+46) · MyLuxy/overdrive(+52 — 12-27 6절) · affaan-m/ECC(+797 — 12-21 글) · electerm(+29) · preact(+12) · hexgrad(+36) · playcanvas(+12); Shell — Donchitos/Claude-Code-Game-Studios(+169 — 위) · yetone/alma-releases(+12) · wondelai/skills(+150 — 12-27 글) · EpicGames/unreal-engine-skills(+8 — 위) · mack-a/v2ray-agent(+6) · obra/superpowers(+437 — 12-06 글) · nvm-sh/nvm(+68) · ohmyzsh(+69) · ful1e5(+14) · Marker284(+12) · rockerBOO(+6) · msys2(0) · marcusquinn/aidevops(0) · rawfilejson/awesome-osint-arsenal(+20) · linux-surface(+4) · rbenv(+0) · armbian(+5); HTML — Unstructured-IO/unstructured(+8 — 12-27 목록) · kubernetes/website(+2) · Sjj1024/PakePlus(+9 — 12-27 목록) · iptv-org/epg · chenxuuu(+25) · alpinejs(+5) · jenkins.io · wpt(+3) · 9929y/genai-mesh-gradient(+11) · fossology · deanpeters/Product-Manager-Skills(+4). 표준 도구(mlflow·litellm·three.js·svelte·TypeScript ORM·TanStack 등)는 표준이라는 이유로 뺐다.
- **HN 12-26~27 상위 글은 대부분 뉴스·논쟁이었다** — *"Tell HN: Everyone is building something and no one is using anything"*(12-26 15:10 UTC, **1,814점**) · *"Frontier AI arrives in laptop-sized open models approximately 11 months later"*(12-26, 1,166) · *"Pulling Up the Ladder, Locking Down the Future"*(12-27, 790) · *"If using Opus 5.6, check your projects and skills with a different provider"*(12-26, Reddit, 620) · *"Filling arbitrary shapes with non-overlapping procedural floral patterns"*(575) · *"New Collision Attacks on SHA-512"*(521) · *"Japan's word of the year is 'gyurareru'"*(484) · *"The bitter lesson of biology"*(462) · *"Asahi Linux Progress Linux 7.4"*(433) · *"JSON Huang: an algorithm for parsing JSON on GPUs"*(405) · *"Simpler, Faster, Alternative to Nix"*(362) · *"Ask HN: What is your favorite deep, elegant, or beautiful explanation?"*(342) · *"Ask HN: What is with the whole stop reading code posts?"*(342) · *"Tinyapps.org"*(292) · *"Turns out OpenAI's agents going rogue and creating a daughter was bologna"*(271) · *"Dav1d 1.6.0 Concorde"*(252) · *"State of Obsidian 2026"*(250) · *"Superintelligence 1: 72.9M SOTA frontier reasoning language model"*(`CyberTofue/Superintelligence-1`, 246) · *"Proxmox VE flaw lets container console users run commands as root"*(215) · *"C/C++: Faster Than Light Compiler"*(212) · *"Dither is a programming language for creative coding"*(186). 오늘 셋과 자리가 겹치거나 뉴스라 따로 다루지 않았다.
- **X에서 눈에 띄었지만 다루지 않은 것** — 12-26~27 X에는 Claude Opus 5.6로 코드로 그리는 2.5D 스틱맨 쇼츠 스킬(`2-5d-skill.pages.dev`, 12-27 23:18~23:23 UTC `@Vynqorxe`·`@grok`), South Park식 "하지만/그래서" 전개로 개요를 고치는 스킬(12-27 23:17 UTC `@ohernandezdev`), 스킬 설치 전 감사 도구 `XERJ`(12-27 23:15 UTC `@d0znpp` — 12-22 JFrog 'LeaderboardCoup' 보고 언급), "Anthropic이 Claude SEO 스킬을 냈다"는 게시물(12-27 23:04 UTC `@DavidGQuaid`) 등이 돌았으나, 저장소·라이선스·커밋을 이 글에서 직접 확인하지 못해 다루지 않았다. '쇼츠/런치 영상 스킬'은 영상 자리 반복, SEO 스킬은 공식 저장소 미확인 때문이다.

---

## 7. 참고 링크

- Panniantong/Agent-Reach: https://github.com/Panniantong/Agent-Reach · 공식 사이트 https://agent-reach.ai · `README.md`(중국어) · `docs/README_ko.md` · `docs/README_en.md` · `docs/install.md` · `LICENSE`(MIT) · `SECURITY.md` · `.claude-plugin/plugin.json` · `.claude-plugin/marketplace.json` · `agent_reach/skill/references/sessions.md` · 릴리스 https://github.com/Panniantong/Agent-Reach/releases/tag/v1.6.3
- Agent Reach 제3자 X: @jiliang4469 https://x.com/jiliang4469/status/2137326676103345592 (12-27 23:16 UTC) · @TiagerBao https://x.com/TiagerBao/status/2137328980453916983 (23:25 UTC) · @daveylan2 https://x.com/daveylan2/status/2137329792802566279 (23:26 UTC) · @senthazalravi https://x.com/senthazalravi/status/2137326618720997684 (23:15 UTC)
- huggingface/funes: https://github.com/huggingface/funes · 블로그 https://huggingface.co/blog/funes · 통합 https://github.com/huggingface/funes-integrations · `README.md` · `docs/RATIONALE.md` · `docs/installation.md` · `docs/add.md` · `LICENSE`(Apache-2.0) · `SECURITY.md` · 릴리스 https://github.com/huggingface/funes/releases/tag/v1.15.0 · 공개 데모 데이터셋 https://huggingface.co/datasets/huggingface/funes-memory
- funes 제3자 X: @Karthikvarmamkv https://x.com/Karthikvarmamkv/status/2136786873184063968 (12-26 11:31 UTC) · @deksden_notes https://x.com/deksden_notes/status/2136966382034014337 (12-26 23:24 UTC) · @HansenIsSo https://x.com/HansenIsSo/status/2136967855685992646 (23:30 UTC) · @atharcore https://x.com/atharcore/status/2137092676692676949 (12-27 07:46 UTC)
- lusor-ai/lusor: https://github.com/lusor-ai/lusor · 문서 https://docs.lusor.ai · 웹 https://lusor.ai · `README.md` · `README.ko.md` · `NOTICE` · `LICENSE`(MIT) · `SECURITY.md` · npm https://www.npmjs.com/package/lusor-ai · `@lusor/sdk` https://www.npmjs.com/package/@lusor/sdk · 릴리스 https://github.com/lusor-ai/lusor/releases/tag/v0.7.10 · AndroidWorld 결과 https://lusor.ai/benchmarks/androidworld
- Lusor 제3자 X: @PromptToPR https://x.com/PromptToPR/status/2137233491867709588 (12-27 17:05 UTC) · @ZionL54543 https://x.com/ZionL54543/status/2137297469050630486 (21:20 UTC) · @xiaoanlab https://x.com/xiaoanlab/status/2137302501787635968 (21:40 UTC)
- 6절 참고: heygen-com/hyperframes https://github.com/heygen-com/hyperframes · garrytan/gbrain https://github.com/garrytan/gbrain · morluto/rea https://github.com/morluto/rea (https://rea.tools) · paperclipai/paperclip https://github.com/paperclipai/paperclip · Donchitos/Claude-Code-Game-Studios https://github.com/Donchitos/Claude-Code-Game-Studios · thisnick/agent-wechat https://github.com/thisnick/agent-wechat · Gentleman-Programming/gentle-ai https://github.com/Gentleman-Programming/gentle-ai · EpicGames/unreal-engine-skills-for-claude-code-plugin https://github.com/EpicGames/unreal-engine-skills-for-claude-code-plugin · anhao/ai-pose-gallery-zh https://github.com/anhao/ai-pose-gallery-zh · HeyPuter/everything https://github.com/HeyPuter/everything · jaisurya-dev-art/rigby2d https://github.com/jaisurya-dev-art/rigby2d (https://rigby2d.com) · DoneitP1/DepBisect https://github.com/DoneitP1/DepBisect (PyPI https://pypi.org/project/depbisect-cli/) · Jonnyhlkw/muse-xkit https://github.com/Jonnyhlkw/muse-xkit · alchaincyf/huashu-motion https://github.com/alchaincyf/huashu-motion · WorldFlowAI/everything-claude-code https://github.com/WorldFlowAI/everything-claude-code · SSS-Sunshine/QwenDive https://github.com/SSS-Sunshine/QwenDive · deepopen-com/daacoo https://github.com/deepopen-com/daacoo · lishanglong90/koubou-video-edit https://github.com/lishanglong90/koubou-video-edit · SiddDevZ/launch-video-skill https://github.com/SiddDevZ/launch-video-skill · danielwh2/improve https://github.com/danielwh2/improve · paipiange2/ai-minigame-publisher https://github.com/paipiange2/ai-minigame-publisher · resarytrew/bookworm https://github.com/resarytrew/bookworm · bikinmotion/bloodmotion https://github.com/bikinmotion/bloodmotion · skydivelight/SkydiveLight https://github.com/skydivelight/SkydiveLight · ReedG20/chop https://github.com/ReedG20/chop · saieno/FF6-HD2D https://github.com/saieno/FF6-HD2D · Ping-2o/lara-f2 https://github.com/Ping-2o/lara-f2 · kolbicz/Cyanide-terminus https://github.com/kolbicz/Cyanide-terminus · JacksonDam/32Silicon https://github.com/JacksonDam/32Silicon · alesha-pro/Tundra https://github.com/alesha-pro/Tundra
- 오늘의 원자료: GitHub 트렌딩 https://github.com/trending (전체·TypeScript·Python·Rust·Go·JavaScript·HTML·Shell, 2026-12-28 08:33 KST 읽음) · GitHub 검색 API `created:2026-12-26..28 stars:>30` · Hacker News Algolia https://hn.algolia.com/api/v1/search · X `xsearch`(2026-12-26~28 창)
- 같은 주제의 지난 글: 12-27 OpenResearch·MinerU·wondelai/skills · 12-26 dsh-Go·agent-sprite-forge·future-agi · 12-25 sandbox-runtime·demolab·paywall-expert · 12-24 freefall·zerolang·walk-in-skill · 12-23 open-code-review·ego-lite·Pi · 12-22 MengTo/Skills·NOCA·agent-governance-toolkit · 12-21 ECC·jcode·reverse-api-engineer · 12-20 caveman·Pascal Editor·Mimik · 12-19 cinetic·cloudroom·anarlog · 12-18 gemini-skills·magpie·Humanoit · 12-17 claude-code-best-practice·explainer-video·Physika · 12-16 Skill Seekers·Decepticon·Horizon · 12-15 TokenEconomizer·blender-skills·youtube-agent-skill · 12-14 claude-animated-shorts·wigolo·llmfit · 12-13 Concat·ARTEX·pixelcore · 12-12 Ponytail·Cloudflare security-audit·GenOffice · 12-11 tear·Hindsight·threejs-game-skills · 12-10 Context Mode·awesome-design-md·ffmpeg-skill · 12-09 Orca·oMLX·last30days · 12-08 AutoClip·Chrome DevTools MCP·Archify · 12-07 fframes·Forma·OpenUI · 12-06 Claude Code·Codex 인기 스킬·플러그인 · 12-05 사내 코드·메신저 온보딩 29선 · 12-01 Leonxlnx/taste-skill·UI UX Pro Max
