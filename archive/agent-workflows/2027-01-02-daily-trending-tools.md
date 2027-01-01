---
image: "https://flylikeb.github.io/archive/assets/covers/agent-workflows.webp"
title: "3D는 한 모델로 고치고 · 노트는 에이전트와 같이 쓰고 · UI는 속성으로 두들긴다 — TRELLIS.3 · Quiet · Bombadil (2027-01-02)"
archive_category: agent-workflows
date: 2027-01-02
summary: "Microsoft Research가 12-30 공개한 VAE 없는 3D 생성 모델 microsoft/TRELLIS.3(MIT, Python, 스타 903·포크 42·열린 이슈 7, 2026-11-24 저장소 생성·12-30 18:56 UTC 첫 커밋 a278c10·12-31 07:07 UTC 마지막 푸시, arXiv:2612.49085 12-30 18:43 UTC 제출, 프로젝트 페이지가 01-01 17:06 UTC HN에 올라 594→603점·196댓글, 12-31~01-01 X 게시물 다수 — 3.88B 희소 Transformer가 16³ 복셀 블록으로 나눈 목표 영역 안에만 표면 변위장을 flow matching으로 생성, 최대 8장 참고 이미지와 텍스트 프롬프트, 512³·1024³·2048³, 전체 형태 생성·부분 편집·표면 정밀화·부품 분해·장면 확장을 같은 가중치 하나로, 저장소에는 형태 생성 추론 코드와 로컬 Gradio 데모만 있고 사전학습 가중치는 승인 대기 중이라 아직 실행할 수 없음, Linux·Python 3.12·BF16 NVIDIA GPU·CUDA PyTorch·C++ 컴파일러 필요, 보조 모델 Qwen3-VL·DINOv3·RMBG-2.0(Bria는 비상업 라이선스), 프로젝트 페이지 자료는 학술·연구용이고 상업적 이용 의도가 아니라고 명시), Rust+GPUI 로컬 노트 앱이자 에이전트 CLI·스킬·Codex/Claude 플러그인인 s1dashu/quiet-md(Quiet, MIT, Rust, 스타 5,428·포크 451·열린 이슈 186, 2026-11-01 생성·v0.2.20 12-31 22:22 UTC·릴리스 36개·커밋 2,620개·최근 푸시 01-01 20:08 UTC, 오늘 Rust 트렌딩 5번째 +190, 12-30~01-01 X 게시물 — 노트는 .md·.xml·.excalidraw·.sqlite 평문 파일이고 사이드바 폴더가 실제 디스크 폴더, 100만 자 문서 타이핑 P50 5.06ms·P95 5.78ms(저장소 측정), `quiet` CLI가 앱과 같은 라이브러리를 읽고 검색하고 편집하며 `quiet mcp`로 MCP 도구 2개·`quiet run`은 내장 QuickJS 스크립트를 한 트랜잭션으로 실행, `npx skills add s1dashu/quiet-md` 에이전트 스킬과 Codex 사이드패널 플러그인·Claude Code 플러그인, 자기 Cloudflare 계정으로 무료 셀프호스팅 동기화, 익명 일일 사용 횟수·충돌 보고·업데이트 확인이 기본 켜짐이라 설정에서 꺼야 함, 베타·사실상 1인 유지보수·Nucleo 아이콘은 MIT 제외), Antithesis가 만든 웹·터미널 UI 속성 기반 테스트 도구 antithesishq/bombadil(MIT, Rust, 스타 4,938·포크 169·열린 이슈 36, 2025-12-17 생성·v0.9.0 12-17 15:49 UTC·릴리스 27개·커밋 553개, 12-30 20:49 UTC 푸시, 오늘 Rust 트렌딩 9번째 +62, 12-31~01-01 X 게시물 — TypeScript 명세로 속성과 행동 생성기를 적으면 Bombadil이 DOM 상태 추출→속성 검사→행동 선택→이벤트 대기 루프로 상태 공간을 무작위 탐색, `npm i -D @antithesishq/bombadil`·`bombadil browser test --time-limit=1m URL`·GitHub Actions antithesishq/bombadil-action@v2·Docker·Nix, v0.9.0에서 `bombadil skill` 에이전트 스킬·WebDriver BiDi(`bombadil bidi`)·외부 드라이버 RPC·학습 행동 가중치·Quest 업로드 추가, macOS·Linux 개발 머신용, 아직 0.9대라 파괴적 변경이 있고 Antithesis·Quest 상용 서비스 연계는 선택 플래그) — 2027-01-02 08:16~08:40 KST에 저장소·라이선스·스타·트렌딩·릴리스·커밋·README·HN·X·공식 문서를 직접 확인했다. xsearch는 여러 질의에서 정상 동작했고 한 번(55초 제한) 시간 초과가 나 같은 질의를 단독으로 다시 보내 받았다. NVIDIA/SkillEvaluator(12-06 글)·t8y2/dbx(12-18 6절)·jazzenchen/agent-hud-open(12-25 6절)·islandmed/SculptForge·HarnessRouter/harnessrouter·Niko1221/Strata·artemnovitckii/claude-animation-skills 등은 6절에 근거와 뺀 이유를 적었다."
tags: ["microsoft/TRELLIS.3", "TRELLIS.3", "3D 생성", "VAE-free", "flow matching", "표면 변위장", "sparse Transformer", "Qwen3-VL", "DINOv3", "RMBG-2.0", "Gradio", "MIT", "arXiv:2612.49085", "Microsoft Research", "Hacker News", "s1dashu/quiet-md", "Quiet", "로컬 노트", "Rust", "GPUI", "quiet CLI", "MCP", "Codex 플러그인", "Claude Code 플러그인", "에이전트 스킬", "Excalidraw", "DocxXML", "QuickJS", "Cloudflare", "antithesishq/bombadil", "Bombadil", "속성 기반 테스트", "property-based testing", "fuzzing", "UI 테스트", "Playwright", "WebDriver BiDi", "Chromium", "Antithesis", "Quest", "bombadil skill", "GitHub Actions", "Docker", "Nix", "islandmed/SculptForge", "HarnessRouter", "Niko1221/Strata", "t8y2/dbx", "jazzenchen/agent-hud-open", "artemnovitckii/claude-animation-skills", "toyxyz/Anime-Character-AI-Guide", "koalabrezo/ValEngine"]
---

# 3D는 한 모델로 고치고 · 노트는 에이전트와 같이 쓰고 · UI는 속성으로 두들긴다 — TRELLIS.3 · Quiet · Bombadil (2027-01-02)

- **무엇을 정리했나**: 2026-12-31(UTC)~2027-01-01(UTC) 사이 GitHub 트렌딩·X·Hacker News에서 새로 당겨진 것 중 성격이 겹치지 않는 셋을 골랐다. (1) **Microsoft Research가 12-30 공개한 통합 3D 생성 모델 `microsoft/TRELLIS.3`** — 프로젝트 페이지가 01-01 17:06 UTC Hacker News에 올라 **594→603점·196댓글**을 받았고, 01-01 밤(UTC) X 게시물이 일본어·중국어·영어로 이어졌다. 다만 **추론 코드만 공개됐고 가중치는 승인 대기 중**이다. (2) **Rust+GPUI 로컬 노트 앱 `s1dashu/quiet-md`(Quiet)** — 오늘 GitHub Rust 트렌딩 5번째(+190, 스타 5,428), 12-31 22:22 UTC v0.2.20 릴리스, 12-30~01-01 X 게시물. 사람과 에이전트가 같은 파일을 쓰도록 `quiet` CLI·스킬·Codex/Claude 플러그인을 갖췄다. (3) **Antithesis의 웹·터미널 UI 속성 기반 테스트 도구 `antithesishq/bombadil`** — 오늘 Rust 트렌딩 9번째(+62, 스타 4,938), 12-31~01-01 X 게시물, 12-17 v0.9.0에서 `bombadil skill`(에이전트 스킬)과 WebDriver BiDi(`bombadil bidi`)가 붙었다. 자리는 서로 겹치지 않는다(3D 생성 모델 / 노트+에이전트 CLI·플러그인 / QA·테스트).
- **확인 시각**: 2027-01-02 08:16~08:40 (KST) = 2027-01-01 23:16~23:40 (UTC). 스타·포크·워처·열린 이슈·라이선스·생성일·최근 푸시·릴리스·커밋·기여자·저장소 크기·주 언어·토픽은 **08:27 KST(23:27 UTC) `gh api` 스냅샷**이고, 트렌딩 순위·'+오늘' 증가분은 **08:17 KST(23:17 UTC) `github.com/trending`**의 전체·TypeScript·Python·Rust·Go·JavaScript·Shell·HTML·C·C++·Jupyter Notebook 일간 목록에서 읽었다. HN 수치는 Algolia API(08:18·08:27 KST, 항목 51148915), X 게시물은 `xsearch`(2026-12-30~2027-01-02 및 2026-12-31~2027-01-02 창), 릴리스·커밋·README·LICENSE·`requirements.txt`·`configs/shape.json`은 `gh api`로 직접 열었다. 프로젝트 페이지·arXiv·Bombadil 매뉴얼은 `web_fetch`/`curl`, 교차 확인에 `web_search`를 썼다.
- **표기**: **저장소 주장**은 README·문서·릴리스 노트에 적힌 값(성능 벤치마크 포함), **제3자**는 다른 사람이 쓴 X 게시물·HN·기사·요약의 값, **직접 확인**은 이 글에서 API·저장소 파일·라이브 페이지로 확인한 값이다.
- **X 검색은 이번 실행에서 정상 동작했다** — `xsearch`를 2026-12-31~2027-01-02 창과 12-30~01-02 창으로 12번 조회해 모두 ok를 받았고 403·service_down이 없었다. 다만 한 질의(`Codex skill plugin`)가 55초 셸 제한으로 끊겨 같은 질의를 단독으로 다시 보냈고 정상 응답했다. X 검색은 인기순·전수 수집이 아니라 **키워드 검색 결과**다.
- **중복 제외**: 이미 다룬 것은 뺐다 — 오늘 트렌딩에 다시 올라온 **physicsdolphin/nv-uefi-unlocker**(전체 1위 +1,568 — 12-31 6절)·**mattpocock/skills**(전체 2위 +1,052 — 12-06·07 글)·**firecrawl/firecrawl**(전체 3위 +912 — 표준)·**t8y2/motty**(전체 4위 +160 — 12-30 6절)·**AlexsJones/llmfit**(전체 5위 +37 — 12-14 글)·**OpenBMB/MiniCPM-o**(전체 6위 +365 — 모델 저장소)·**KeygraphHQ/shannon**(전체 7위 +450 — 12-14·15·16·01-01 6절)·**soxoj/maigret**(전체 8위 +683 — 01-01 6절)·**google/osv-scanner**(전체 9위 +160 — 표준)·**LadybirdBrowser/ladybird**(전체 10위 +168 — 기존 브라우저)·**unslothai/unsloth**(+244 — 표준)·**huggingface/speech-to-speech**(+225 — 12-31 목록)·**hatchet-dev/hatchet**(+313 — 기존 워크플로 엔진)·**NVIDIA/SkillEvaluator**(전체 14위·Python 5위 +153 — 12-06 글)·**DavidHDev/react-bits**(전체 15위·JS 1위 +374 — 기존 라이브러리)·**shinyobjectz/raea**(TS 3위 +1,125 — 12-30 글)·**cursor/plugins**(TS 4위 +508 — 12-31 글)·**Bennettxai/FounderOS**(TS 5위 +195 — 12-29 6절)·**heygen-com/hyperframes**(TS 6위 +527 — 12-28 6절)·**ruvnet/ruflo**(TS 12위 +112 — 12-29 6절)·**l0ng-ai/openidea**(TS 17위 +88 — 12-31 6절)·**genspark-ai/genoffice**(TS 15위 +88 — 12-12 글)·**0x0funky/agent-sprite-forge**(Python 12위 +916 — 12-26 글)·**opendatalab/MinerU**(Python 9위 +691 — 12-27 글)·**yushui2022/Moltskin-Browser**(Python 13위 +221 — 12-27·28 6절)·**headroomlabs-ai/headroom**(Python 14위 +55 — 01-01 6절)·**OpenBMB/VoxCPM**(+113 — 12-29 6절)·**BaaRai/ARTEX**(Go 4위 +897 — 12-13 글)·**superplanehq/superplane**(Go 7위 +112 — 12-31 6절)·**runkids/skillshare**(Go 13위 +13 — 12-30 6절)·**google-gemini/gemini-api-cli**(Go 6위 +158 — 01-01 6절)·**jub0t/Concat**(Rust 10위 +264 — 12-13 글)·**kajisho5/ffmpeg-skill**(Rust 11위 +429 — 12-10 글)·**alphaXiv/OpenResearch**(Rust 12위 +113 — 12-27 글)·**dmtrKovalenko/fframes**(Rust 6위 +210 — 12-07 글)·**pbakaus/impeccable**(Rust 15위 +444 — 기존 아카이브)·**EpicGames/unreal-engine-skills-for-claude-code-plugin**(Shell 3위 +11 — 12-28 6절)·**obra/superpowers**(Shell 2위 +440 — 12-06 글)·**kunchenguid/firstmate**(Shell 12위 +16 — 12-31 6절)·**shanraisshan/claude-code-best-practice**(HTML 1위 +184 — 12-17 글)·**kaankiziltug/logo-design-skill**(HTML 4위 +93 — 12-31 6절)·**t8y2/dbx**(Rust 4위 +108 — 12-18 6절)·**jazzenchen/agent-hud-open**(Rust 7위 +179 — 12-25 6절)·**tt-a1i/archify**(JS 12위 +372 — 12-08 글)·**coreyhaines31/marketingskills**(JS 6위 +201 — 12-24 글)·**cloudflare/security-audit-skill** 등. **islandmed/SculptForge**·**HarnessRouter/harnessrouter**·**Niko1221/Strata**·**artemnovitckii/claude-animation-skills**·**toyxyz/Anime-Character-AI-Guide**·**koalabrezo/ValEngine**·**anomalyco/darkline** 등 오늘 목록의 새 후보는 6절에 근거와 뺀 이유를 적었다.
- **성격**: 순위나 통계가 아니다. 24~48시간 안에 확인된 것 중 성격이 겹치지 않는 셋을 골라, "무엇을 대체하고, 어떻게 깔고, 어디서 깨지는지"만 적었다.

---

## 1. 한 줄 결론

- 셋은 서로 다른 자리에 놓인다. **TRELLIS.3는 '3D를 한 모델로 생성·수정·정밀화하는 엔진'이다** — VAE 없이 표면 변위장을 직접 flow matching으로 만들고, 16³ 복셀 블록으로 나눈 목표 영역(Ω) 안만 다시 생성하니 손잡이 하나만 바꾸고 몸통은 그대로 둘 수 있다. 3.88B 희소 Transformer가 의미·공간·기하 조건을 받아 전체 형태·부분 편집·정밀화·부품 분해·장면 확장을 같은 가중치로 처리한다. 다만 **지금 공개된 건 추론 코드와 로컬 Gradio 앱뿐이고 체크포인트는 아직 없다**. **Quiet는 '노트를 평문 파일로 두고 사람과 에이전트가 같은 엔진으로 고치는 데스크톱 앱'이다** — Rust+GPUI로 그린 네이티브 앱이고, 앱 안에 들어 있는 `quiet` CLI가 에이전트에게 같은 라이브러리의 읽기·검색·편집을 열어 준다. 스킬(`npx skills add s1dashu/quiet-md`), Codex 사이드패널 플러그인, Claude Code 플러그인, `quiet mcp`(MCP 도구 2개)까지 한 저장소에 있다. **Bombadil은 '웹·터미널 UI를 속성과 무작위 행동으로 두들겨 깨뜨려 보는 테스트 도구'다** — TypeScript로 속성과 행동 생성기를 쓰면, 고정 시나리오를 재생하는 대신 상태 공간을 무작위·체계적으로 탐색하며 깨진 곳을 재현·축소(shrink)해 준다. v0.9.0에서 `bombadil skill`로 코딩 에이전트용 스킬을 설치한다.
- **라이선스**: 셋 다 MIT다. TRELLIS.3는 `LICENSE`(MIT, Copyright Microsoft Corporation, 1,141바이트) 직접 확인 — 다만 **코드만 MIT**이고 보조 모델(Qwen3-VL, DINOv3, RMBG-2.0)은 각자 라이선스이며 README가 **Bria(RMBG-2.0) 가중치는 비상업용**이라고 적는다. Quiet은 `LICENSE`(MIT, 1,064바이트)지만 README가 **Nucleo 아이콘 82개(`assets/icons/`)·24개(`assets/editor-icons/`)는 상용 Nucleo 라이선스라 MIT에서 제외되고 포크에서는 교체하라**고 명시한다. Bombadil은 영국식 파일명 `LICENCE`(MIT, 1,067바이트)다.
- **"값을 치르는 자리"가 셋 다 다르다.** TRELLIS.3는 **코드·모델은 무료**지만 **BF16을 받는 NVIDIA GPU(사실상 24GB급 이상)·CUDA PyTorch·Linux**가 필요하고, 가중치 승인 전에는 아무것도 못 돌린다. Quiet은 **앱·CLI·동기화(자기 Cloudflare 무료 플랜)까지 무료** — 대가는 익명 일일 사용 횟수·충돌 보고·업데이트 확인이 기본 켜져 있다는 것과, 베타·사실상 1인 개발 속도다. Bombadil은 **오픈소스 도구 자체는 무료** — 다만 극한 조건의 결정론적 테스트는 Antithesis 상용 플랫폼으로 넘어가고, v0.9.0의 학습 가중치·추적 업로드는 'Quest(예정 동반 서비스)'의 선택 플래그(`--quest-upload` 등)다.
- **"오늘 뜬 것"의 근거가 셋 다 다르다.** TRELLIS.3는 **HN 594→603점·196댓글(01-01 17:06 UTC)**과 01-01 22:29~23:11 UTC X 게시물 10건+ — 다만 GitHub 트렌딩 목록에는 없다. Quiet은 **Rust 트렌딩 5번째(+190)** 와 12-30~01-01 X 게시물, 전날 밤 v0.2.20 릴리스. Bombadil은 **Rust 트렌딩 9번째(+62)** 와 12-31~01-01 X 게시물.
- **유지보수 온도**: TRELLIS.3는 2026-11-24 저장소 생성 · **커밋 3개**(12-30 18:56 UTC `a278c10` 첫 커밋 → 12-31 06:58 UTC `273c0ef` 논문 링크) · **GitHub Releases 0개** · 열린 이슈 7 · 기여자 `JeffreyXiang` 3커밋(상위 목록 기준). Quiet은 2026-11-01 14:22 UTC 생성(62일) · **릴리스 36개**(최신 v0.2.20, 12-31 22:22 UTC) · 커밋 2,620개(`s1dashu` 2,416·`Zhanminyue98` 45·`gexiaosen` 29·`Lzjin426` 13·`Jiarui05` 9·`ethanspiring` 9) · 열린 이슈 186. Bombadil은 2025-12-17 14:47 UTC 생성(1년) · **릴리스 27개**(최신 v0.9.0, 12-17 15:49 UTC — 저장소 생성 1주년) · 커밋 553개(`owickstrom` 488·`Uzaaft` 36·`ink7047` 6·`aleksandar-had` 3·`esauro` 3·`cataladev` 2) · 열린 이슈 36.

| | microsoft/TRELLIS.3 | s1dashu/quiet-md (Quiet) | antithesishq/bombadil |
|---|---|---|---|
| 하는 일 | 목표 영역 Ω 안에만 3D 표면 변위장을 생성하는 통합 3D 생성 모델(전체 형태·부분 편집·정밀화·부품·장면) | 평문 파일 기반 로컬 노트 앱 + 사람과 에이전트가 같은 라이브러리를 쓰는 `quiet` CLI·스킬·플러그인 | 웹·터미널 UI를 속성과 무작위 행동으로 탐색·검증하는 속성 기반 테스트(퍼징) |
| 형태 | Python 추론 코드 + 로컬 Gradio 데모(`app.py`) + CuMesh 확장(가중치는 별도 승인) | Rust+GPUI 데스크톱 앱(macOS/Windows/Linux) + `quiet` CLI·MCP + 에이전트 스킬 + Codex/Claude 플러그인 | Rust 바이너리 + npm 패키지(`@antithesishq/bombadil`) + GitHub Action + Docker + Nix |
| 스타 (01-01 23:27 UTC) | **903** | **5,428** | **4,938** |
| 포크 / 워처 | 42 / 23 | 451 / 9 | 169 / 9 |
| 라이선스 | **MIT**(코드) · 보조 모델은 별도(Bria 비상업) | **MIT**(코드; Nucleo 아이콘 제외) | **MIT**(`LICENCE`) |
| 저장소 생성 | 2026-11-24 07:06 UTC | 2026-11-01 14:22 UTC | 2025-12-17 14:47 UTC |
| 최근 커밋 (UTC) | 2026-12-31 06:58 `273c0ef` (푸시 12-31 07:07) | 2027-01-01 20:05 `2c9c7f0` (푸시 01-01 20:08) | 2026-12-21 16:09 `7e3056c` (푸시 12-30 20:49) |
| 최신 릴리스 | **없음**(Releases 0) | **v0.2.20** (12-31 22:22 UTC) · 36개 | **v0.9.0** (12-17 15:49 UTC) · 27개 |
| 오늘 화제 | **HN 594→603점·196댓글** (01-01 17:06 UTC) · X 게시물 10건+ (01-01) | Rust 트렌딩 **5 (+190)** · X 게시물 (12-30~01-01) · 전날 밤 v0.2.20 | Rust 트렌딩 **9 (+62)** · X 게시물 (12-31~01-01) |
| 열린 이슈 | 7 | 186 | 36 |
| 요구 사항 | Linux · Python 3.12 · BF16 NVIDIA GPU · CUDA PyTorch · C++ 컴파일러 · Mesa EGL | macOS 13+ / Windows 10 1809+ / Linux x86_64(실험적, glibc 2.35+) | macOS·Linux 개발 머신 (npm 또는 바이너리) |
| 한 줄 위험 | 가중치 미공개로 아직 실행 불가 · 연구용 고지 · 보조 모델 비상업 | 베타·사실상 1인 유지보수 · 익명 사용 통계 기본 켜짐 · Nucleo 아이콘 | 0.9대(pre-1.0) 파괴적 변경 · TS 명세 작성 필요 · Antithesis/Quest 상용 연계 |

---

## 2. microsoft/TRELLIS.3 — 한 모델로 3D를 생성하고, 고르고, 고치고, 나눈다

**저장소**: https://github.com/microsoft/TRELLIS.3 · **프로젝트 페이지**: https://microsoft.github.io/TRELLIS.3/ · **논문**: https://arxiv.org/abs/2612.49085 · **HN**: https://news.ycombinator.com/item?id=51148915 · **분류**: agent-workflows(3D 생성 모델·에이전트 3D 워크플로) · **라이선스**: MIT(코드)

### 2-1 무엇인가

- README 첫 줄: *"A Unified 3D Generation Model for the Agent Era"*. README 요약: *"TRELLIS.3 is a unified 3D generative model that lets creators and agents compose geometric operations at inference time. The same model can generate a whole shape, refine a surface, or update a selected region while preserving the surrounding geometry."*
- **무엇을 대체하나**(논문 초록·프로젝트 페이지 직접 확인): 지금까지 3D 생성은 "전체를 한 번에 뽑는" 단방향 합성이거나, 생성·검사·수정 같은 단계마다 전용 모델을 따로 학습한 파이프라인이었다. TRELLIS.3는 **모델 학습과 워크플로 설계를 분리**한다 — 여러 3D 작업을 전부 "**지정된 3D 영역 Ω 안에서, 의미 참조·3D 공간 단서·깨끗한 기하 문맥을 받아 형상을 조건부 생성**"하는 한 문제로 바꿔, 영역·해상도·조건을 바꿔 가며 **같은 가중치 하나**로 전체 형태 초안·표면 정밀화·빈 곳 완성·국소 편집·장면 확장·부품 합성을 해낸다.
- **동작 방식**(논문 초록·프로젝트 페이지 직접 확인): **VAE 없이** 명시적 표면 변위장(surface-displacement field) 위에서 바로 flow matching을 한다. 각 복셀이 가장 가까운 표면까지의 변위를 담으므로 안팎 라벨이 필요 없고, **열린 표면·비다양체(non-manifold) 위상**도 표현한다. 3차원 격자를 **16³ 복셀 블록**으로 나누고, 이 중 생성할 블록이 목표 영역 Ω다 — Ω는 전체 부피, 국소 부품 상자, 표면 근처의 얇은 껍질, 장면 바깥 확장 영역 등이 될 수 있다. Ω 밖의 복셀 값은 그대로 두고 다시 쓴다(VAE 재인코딩으로 인한 drift 없음). 그래서 "머그컵 손잡이만 다시 만들기", "조각상의 뭉갠 손가락만 다시 깎기", "지붕과 벽 경계를 이어 장면 확장하기"가 같은 모델로 된다. 프로젝트 페이지: *"An agent inspects the current geometry, decides what to change, and invokes TRELLIS.3 to generate or modify the selected region. Each result becomes the starting point for the next operation."*
- **조건 입력 세 갈래**(프로젝트 페이지·논문 직접 확인): ① **의미 조건** — 텍스트·이미지·부품 크롭·클레이 렌더·다중 시점 등 최대 8장 참고 이미지와 텍스트 프롬프트 ② **공간 단서** — 3D에 정렬된 이미지 특징·전체/부분 포인트 클라우드 ③ **기하 문맥** — 선택한 바깥 블록의 깨끗한 필드(새 표면이 기존 표면에 어떻게 이어질지 안내).
- **구조**(프로젝트 페이지 직접 확인): Qwen3-VL(frozen VLM)과 DINOv3(frozen ViT)가 의미 조건을, 3D 위치가 붙은 DINOv3 토큰과 내부 PointNet이 공간 조건을 만든다. **3.88B 파라미터 희소 Transformer(3.88B sparse DiT)** 가 깨끗한 문맥 토큰과 노이즈 낀 목표 블록을 함께 처리하고, 4층 내부 가이던스 헤드가 세부를 살린다. 논문은 **학습 가능 3.88B·동결 백본 2.43B**로 적는다(초록 페이지 인용).
- **논문**: arXiv:2612.49085, *"A Unified 3D Generation Model for the Agent Era"*, **2026-12-30 18:43:11 UTC 제출**(v1). 저자 Jianfeng Xiang(칭화대·Microsoft Research), Sicheng Xu, Ruicheng Wang, Zelong Lv, Yue Dong, Jiaolong Yang — 프로젝트 페이지 소속 표기: 칭화대·Microsoft Research·USTC. 초록은 이미지→3D 생성에서 **SOTA 품질**을 이룬다고 주장하고, 워크플로 예로 초고해상도 에셋 생성·대규모 장면 생성·참조 기반 부품 분해·다중 턴 편집·생성적 3D 재구성을 든다(**저장소·논문 주장, 이 글에서 재현 안 함**).
- **오늘의 계기 — 신제품이 아니라 '공개 이틀째'다.** 첫 커밋이 **2026-12-30 18:56 UTC**(`a278c10` Initial commit), 논문 제출이 같은 날 18:43 UTC. 프로젝트 페이지가 **2027-01-01 17:06:58 UTC**(KST 01-02 02:06) HN에 올라(`lasajar`) 낮 동안 **594점·196댓글**(08:18 KST 검색 API)을 받았고 08:27 KST item API에서 **603점**이었다. X에서는 01-01 22:29~23:11 UTC에 일본어·중국어·영어 게시물이 몰렸다 — `@LowdCode`("하나의 가중치로 네 가지 3D 작업"), `@SHAQ_SORE`·`@manan_santoki`("가중치는 아직 없어서 지금은 돌릴 수 없다"), `@Zen_with_AI`(코드는 MIT, 가중치는 승인 대기, Linux+BF16), `@DerkiesAd001`(3.88B 요약), `@tuamoreterno3`(*"Not Ready to Download"* 기사 링크), `@N6MAC41717`(뉴스 4번 항목). GitHub 트렌딩 목록에는 없다.

### 2-2 규모·상태 (직접 확인)

| 항목 | 값 |
|---|---|
| 스타 / 포크 / 워처 | **903** / 42 / 23 |
| 열린 이슈 | 7 |
| 라이선스 | **MIT** (`LICENSE`, 1,141바이트, Copyright Microsoft Corporation) |
| 기여자 | `JeffreyXiang` 3커밋 (상위 목록 기준) |
| 주 언어 / 저장소 크기 | **Python** (약 619 MB, `size` 634,095 KB) · 기본 브랜치 `main` · 토픽 없음 |
| 저장소 생성 | 2026-11-24 07:06 UTC |
| 커밋 | **3개** — 12-30 18:56 `a278c10` Initial commit · 12-31 02:51 `8a4138a` 프로젝트 페이지 링크 · 12-31 06:58 `273c0ef` 논문 링크·arXiv 인용 |
| 최근 푸시 | 2026-12-31 07:07 UTC |
| 릴리스 / 태그 | **GitHub Releases 0개**(`releases/latest` 404) |
| 저장소 루트 | `.github/` `.gitignore` `CODE_OF_CONDUCT.md` `LICENSE` `README.md` `SECURITY.md` `SUPPORT.md` `app.py` `assets/` `configs/shape.json` `extensions/`(CuMesh) `requirements.txt` `trellis3/` |
| `requirements.txt` | `torch>=2.15.0` · `torchvision` · `numpy` · `Pillow` · `transformers>=5.27.1,<6` · `accelerate` · `safetensors` · `moderngl` · `glcontext` · `trimesh` · `tqdm` · `ninja` · `gradio>=6.33.0,<7` · `easydict` · `scipy` · `opencv-python-headless` · `timm` · `imageio` · `imageio-ffmpeg` (주석: *"CUDA PyTorch and Mesa EGL/llvmpipe are required; no training-only packages."*) |
| HN | 항목 51148915 · **594→603점** · 196댓글 · 2027-01-01 17:06:58 UTC · `lasajar` · URL은 프로젝트 페이지 |
| 오늘 X | 01-01 22:29~23:11 UTC 10건+ (일본어·중국어·영어) · @LowdCode·@SHAQ_SORE·@manan_santoki·@Zen_with_AI·@DerkiesAd001·@0xkynexben·@tuamoreterno3·@N6MAC41717 등 |
| 웹 | microsoft.github.io/TRELLIS.3/ HTTP 200 · arxiv.org/abs/2612.49085 HTTP 200 (08:2x KST) |
| 이전 세대 | microsoft/TRELLIS(v1) **14,815★**·MIT·2024-12-02 생성·2026-10-27 푸시 · microsoft/TRELLIS.2 **14,353★**·포크 1,725·MIT·2025-11-26 생성·2026-07-10 푸시 (08:18 KST `gh api`) |

- **`configs/shape.json`은 가중치가 아니다**(README 직접 확인). README: *"configs/shape.json describes the network architecture only. It is not a checkpoint. The examples below require a separate checkpoint directory containing the weights and the full inference configuration."* 이 파일에는 `VoxelFlowMMEncoderDecoderModel`(model_channels 2048·mllm_cond_channels 8192·dino_cond_channels 4096·num_blocks 32·num_heads 16·voxel_channels 384 등)이 적혀 있을 뿐이다.
- **가중치 상태**(README 직접 확인): *"The release of pretrained model weights is subject to approval."* 로드맵은 추론 코드 공개만 체크(`[x] Release inference code`), 학습 코드는 미공개(`[ ] Release training code`, 본문 *"TODO: Release training code."*). 제3자 보도(Traictory, 2027-01-02)는 "체크포인트 없이 코드만 나왔고 호스팅 데모도 없다"고 적으며, HN 제출자가 "Microsoft가 보통 TRELLIS 가중치를 몇 주 늦게 푼다"고 했다는 말을 전한다(**제3자·미검증**).
- **보조 모델**(README 직접 확인): Qwen3-VL·DINOv3·RMBG-2.0은 별도 의존성으로 첫 사용 때 내려받는다(로컬에 두면 그걸 씀). DINOv3와 RMBG-2.0은 접근 신청 후 같은 환경에서 `hf auth login`. *"The Bria open weights are for non-commercial use under their license. The models run locally; no image API is used."* 링크는 `Qwen/Qwen3-VL-2B-Instruct`, `facebook/dinov3-vitl16-pretrain-lvd1689m`, `briaai/RMBG-2.0`.

### 2-3 설치와 첫 사용

```bash
# 1) 요구 사항 — Linux, Python 3.12, BF16을 지원하는 NVIDIA GPU, CUDA PyTorch/torchvision + 맞는 CUDA 툴킷
git clone -b main --single-branch https://github.com/microsoft/TRELLIS.3.git
cd TRELLIS.3
sudo apt-get install build-essential libegl-mesa0 libgl1-mesa-dri   # Ubuntu 기준 · CuMesh C++ 확장과 Mesa EGL
python -m venv .venv && source .venv/bin/activate
python -m pip install -U pip setuptools wheel
#   먼저 CUDA 빌드의 torch·torchvision 설치
python -m pip install -r requirements.txt
python -m pip install --no-build-isolation ./extensions/CuMesh

# 2) 체크포인트 — 승인 후 받은 별도 디렉터리 (저장소에는 가중치 없음)
export TRELLIS3_CHECKPOINT=/path/to/your/checkpoint
#   보조 모델(Qwen3-VL·DINOv3·RMBG-2.0) 접근 신청 후:  hf auth login
#   오프라인 매팅: RMBG_MODEL_PATH=/trusted/local/RMBG-2.0

# 3) 최소 예제 (Python)
python - <<'PY'
import os
from trellis3.pipelines import Trellis3ShapeToolkit
pipeline = Trellis3ShapeToolkit.from_checkpoint(os.environ["TRELLIS3_CHECKPOINT"], device="cuda:0")
result = pipeline.generate(["front.png", "side.jpg"], prompt="a ceramic teapot",
                           resolution=1024, seed=42, output_dir="outputs/example")
mesh = pipeline.extract_mesh(result, output_dir="outputs/example")
del result
pipeline.render_mesh_videos(mesh, output_dir="outputs/example")
PY
#   텍스트만(이미지 생략) 또는 이미지만(prompt 생략)도 가능

# 4) 로컬 웹 데모
python app.py --checkpoint "$TRELLIS3_CHECKPOINT"
#   http://127.0.0.1:7860 · 프롬프트/이미지 업로드 → Generate · 512³ / 1024³(기본) / 2048³
#   Advanced: seed, steps per stage, CFG, 내부 가이던스 강도·구간, CFG rescale, timestep shift
#   결과: outputs/<request-id>/ 에 mesh.ply, MP4, 스틸, sample_metadata.json
```

- **기능 요약**(README 직접 확인): ① 최대 **8장 참고 이미지**(사진·클레이 렌더·디테일 클로즈업·다른 각도)를 섞고 텍스트 프롬프트를 더할 수 있다 ② **3D VAE 없이** 전체 형태부터 **2048³ 해상도**의 미세 디테일까지 한 모델이 직접 생성. 프로젝트 페이지는 "210개 사례 2048³ 갤러리"(14개 분야)와 TRELLIS.2·Pixal3D·Hi3D 1.0·UltraShape와의 비교를 내걸지만 **벤치마크 수치는 이 글에서 재현하지 않았다**.
- **주의**: 이 글에서 TRELLIS.3를 설치해 돌려 보지는 못했다 — 체크포인트가 공개되지 않았기 때문이다. 명령·기능은 README·`requirements.txt`·`configs/shape.json`·프로젝트 페이지·arXiv·`gh api` 메타데이터·HN·X 기준이다.

### 2-4 왜 쓸 만한가

- **"에이전트가 3D를 다루는 인터페이스"를 정면으로 겨냥한다.** 프로젝트 페이지 제목이 *"One Unified Model + AI Agent for Asset Generation"* 이다. 에이전트가 현재 기하를 보고 → 바꿀 영역을 고르고 → 조건을 골라 TRELLIS.3를 호출하고 → 결과를 다시 보는 폐루프(생성→검사→수정)를 전제로 설계했다. 3D 에셋을 뽑는 스킬·파이프라인을 만드는 사람에게는 "부분만 다시 뽑기"가 가능한 백엔드가 생기는 셈이다.
- **한 가중치로 여러 작업을 처리한다.** 모델을 다섯 개 따로 학습하고 관리하는 대신, 영역(Ω)·해상도·조건만 바꿔 전체 형태·부분 편집·정밀화·부품 분해·장면 확장·생성적 재구성을 한다. "손잡이 하나가 이상해서 모델 전체를 다시 뽑는" 낭비를 없앤다는 것이 핵심 주장이다 — X `@manan_santoki`가 *"redo just the handle on a 3d mug and leave the rest of the mug alone"* 라고 요약했다(제3자).
- **VAE 없이 열린 표면·비다양체도 다룬다.** 변위장을 직접 flow matching하므로 물건 내부가 비어 있는 게임 에셋·얇은 껍질·열린 메시에서 유리하다는 설명이다(논문·프로젝트 페이지 주장).
- **계보가 분명하다.** TRELLIS(v1, 2024-12) → TRELLIS.2(2025-11) → TRELLIS.3(2026-12). 앞선 두 저장소는 각각 1.48만·1.44만 스타를 받았고 MIT다. Microsoft Research가 저장소 주체다.
- **오늘의 반응이 실제로 크다** — HN 603점·196댓글, X 게시물 10건+(일본어·중국어·영어), 프로젝트 페이지 200. 다만 그 반응의 절반은 "**가중치가 아직 없다**"는 아쉬움·주의다.

### 2-5 주의점

- **지금 당장은 못 돌린다 — 가중치가 승인 대기 중이다.** README 원문 *"The release of pretrained model weights is subject to approval."* 로컬 Gradio 앱도 체크포인트 디렉터리 없이는 시작하지 않는다. 호스팅 데모도 프로젝트 페이지에 없다(이 글에서 확인). "오늘 바로 써 보는 도구"는 아니다 — 논문을 읽고 코드 구조·워크플로를 미리 살펴 두는 단계다.
- **연구용 고지가 붙어 있다.** 프로젝트 페이지 말미 *Material Disclaimer*: 페이지 자료는 *"solely for academic and research purposes"* 이고 *"not intended for commercial exploitation or use"* 라고 적는다. 코드 라이선스는 MIT지만(README: *"The code is released under the MIT License. Third-party components and auxiliary models are subject to their respective licenses."*) 상업 제품·에셋 파이프라인에 넣기 전에 이 문구와 Microsoft의 책임 있는 AI 정책을 확인해야 한다. 페이지는 *"purely a research project"* 라고도 밝힌다.
- **보조 모델 라이선스가 섞여 있다.** RMBG-2.0(Bria)은 README가 **비상업**(non-commercial under their license)이라고 명시한다. DINOv3·RMBG-2.0은 별도 접근 신청·`hf auth login`이 필요하다(README). 자동 매팅을 쓰지 않으려면 `RMBG_MODEL_PATH`로 로컬 스냅샷을 지정한다.
- **하드웨어·OS 문턱이 높다.** Linux·Python 3.12·**BF16 지원 NVIDIA GPU**·CUDA PyTorch·맞는 CUDA 툴킷·C++ 컴파일러·Mesa EGL이 필요하다. Windows·macOS·Apple Silicon·AMD는 README 설치 절차에 없다. 저장소 크기가 약 619 MB이고, 체크포인트·보조 모델 가중치를 더 받아야 한다.
- **릴리스가 없고 커밋이 3개다.** GitHub Releases 0개, 커밋 3개(첫 커밋에서 이틀), 이슈 7개. 학습 코드는 TODO다. 커밋 해시(`273c0ef`)를 고정해 두고 쓰는 편이 안전하다.
- **성능 수치는 전부 저자 주장이다.** "SOTA 이미지→3D", "210사례 갤러리", 비교 그래픽은 저장소·논문이 만든 것이고 이 글에서 재현·검증하지 않았다. X의 "3.88B"는 프로젝트 페이지·논문과 일치하지만, X의 다른 요약(예: 후속 기대)은 추측이다.

---

## 3. s1dashu/quiet-md (Quiet) — 노트는 평문 파일, 에이전트는 `quiet`로 같은 라이브러리를 쓴다

**저장소**: https://github.com/s1dashu/quiet-md · **사이트**: https://quiet.md/ · **분류**: agent-workflows(로컬 노트·에이전트 CLI·MCP·에이전트 스킬·Codex/Claude 플러그인) · **라이선스**: MIT(코드)

### 3-1 무엇인가

- README 첫 줄: *"Quiet — beautiful, lightweight, high-performance local notes, built in Rust. Made for people and agents to work together. Your notes are plain files on your own computer. Built natively with Rust + GPUI, sync through Quiet or a server of your own, and AI agents read and write your notes with the `quiet` command. Free and open source."*
- **무엇을 대체하나**(README 직접 확인): Notion·Obsidian·Apple Notes 사이 어디쯤 — 다만 **노트가 남의 클라우드 DB가 아니라 내 디스크의 평문 파일**이고, **AI 에이전트가 앱과 같은 편집 엔진으로 같은 파일을 읽고 쓴다**는 점이 다르다. README: *"Every folder in the sidebar is a real folder on your disk, and every note is a file named after its title: `.md` for Markdown, `.xml` for rich documents… If you ever stop using Quiet, your files stay right where they are."* 사이드바에 아무 폴더나 **그 자리에서** 추가할 수 있고, iCloud·Git 등 아무 도구로 동기화해도 된다. 리치 문서는 Feishu(Lark) DocxXML 형식이고, 화이트보드(보드)는 Excalidraw에서 이식한 `.excalidraw` 파일이다.
- **앱**(README 직접 확인): Rust + **GPUI**로 GPU에 직접 그리는 네이티브 앱 — Electron도 WebView도 없다. README 벤치마크(저장소 측정): 100만 자·549개 챕터 혼합 문서에서 **타이핑 P50 5.06ms·P95 5.78ms, 백스페이스 4.99/5.55ms, 스크롤 2.08/4.14ms**(Apple M5 Pro 48GiB, macOS 26.5, 릴리스 빌드, `docs/PERFORMANCE.md`에 재현 스크립트). 120Hz 화면의 프레임 예산 8.3ms 안에 P95도 들어온다는 설명. macOS 다운로드 약 18MB·Windows 설치본 약 14MB.
- **기능**(README 직접 확인): 제목·목록·할 일·인용·콜아웃·컬럼·병합 셀 표·코드(구문 강조)·LaTeX 수식·이미지·파일·커버. `/` 메뉴, 노트 멘션과 백링크, `[[위키링크]]`(Obsidian 링크 유지; v0.2.20에서 `[[` 입력으로 문서·제목·새 문서 연결). **데이터베이스**(select·date·number·formula·lookup·link 필드, 필터·정렬·그룹 뷰; Notes 칸은 실제 노트). **보드**(화이트보드, Excalidraw 포팅, 도형·화살표·자유곡선·스티키·프레임·그림, 10,000개 도형도 부드럽다는 주장). **PDF** 읽기·주석·폼 채우기·편집. 코드·텍스트 파일 200+ 확장자, HTML 페이지 열람, `.excalidraw` 열기. Obsidian·Logseq·SiYuan·Typora·iA Writer·Markdown 폴더 가져오기. **버전 이력**은 기본 20개·최대 30개 스냅샷. 빠른 노트(⌥Space), 테마 4종(Craft·Feishu·Notion·Obsidian)+커스텀 CSS, UI 9개 언어(**한국어 포함** — `docs/readme/README.ko.md`), 단축키 재지정, 앱 안 업데이트(서명 검증).
- **에이전트와 함께 쓰기**(README·`docs/ARCHITECTURE.md`·`skills/quiet-md/SKILL.md` 직접 확인): `quiet` CLI는 앱 안에 들어 있다. 에이전트가 같은 라이브러리를 읽고·검색하고·편집한다 — 개요(outline)로 블록을 찾고, 앱과 같은 `editor::Core` 엔진으로 고치고, 문서가 움직이면 링크를 다시 쓰고, 데이터베이스에 행을 넣고, 보드에 그리고, **읽은 뒤 사용자가 바꾼 것을 덮어쓰기를 거부**한다. 열려 있는 노트에는 에이전트 편집이 도착하는 대로 반영되고, 모든 저장은 이전 텍스트를 버전으로 남긴다. `quiet run`은 JavaScript 스크립트 전체를 **하나의 변경**으로 취급해 전부 쓰거나 전부 버린다(내장 QuickJS, 파일·네트워크 없음). `quiet mcp`는 같은 연산을 **MCP 도구 2개**로 노출한다(ARCHITECTURE.md).
- **붙이는 문**(README 직접 확인):
  ```sh
  # 1) 에이전트 스킬 (Node.js 필요 · Quiet 0.2.0+)
  npx skills add s1dashu/quiet-md -g -y -a claude-code   # 또는 -a codex, 생략하면 선택
  # 2) 음성(PATH)에 quiet 올리기 — macOS: Settings › Agent › Install Command
  #    또는 brew install --cask quiet-md / ln -sf /Applications/Quiet.app/Contents/MacOS/quiet ~/.local/bin/quiet
  quiet ls        # Quiet가 열고 있는 폴더 확인
  ```
  - **Codex 사이드패널 플러그인**(ChatGPT 앱의 Codex 스레드 옆에서 Quiet 자체를 연다 — 문서·데이터 표·보드를 같은 파일로 편집, 문단·표 행·도형을 고르고 **Ask Codex**로 위치와 함께 인용): `codex plugin marketplace add s1dashu/quiet-md` → `codex plugin add quiet@quiet`
  - **Claude Code 플러그인**: `claude plugin marketplace add s1dashu/quiet-md` → `claude plugin install quiet@quiet` (도구; 패널은 MCP Apps를 렌더하는 호스트에서). 첫 패널은 서명된 웹 빌드(약 30MB)를 버전당 한 번 내려받는다.
  - 에이전트에게 설치를 맡기는 안내 문서: `docs/AGENT_INSTALL.md`.
- **오늘의 계기**: 12-31 22:22 UTC **v0.2.20** 릴리스(위키링크·Finder 미리보기·느린 디스크에서 저장 대기 없음 등), 01-01 20:05~20:08 UTC 커밋(파일 URL 정규화·공유 노트 보호·Org 줄바꿈 등 수정)과 푸시. **오늘 Rust 트렌딩 5번째(+190)**. X에서는 `@jaywcjlove`(01-01 00:54 UTC)·`@Aly12138`(01-01 17:28 UTC, Codex 플러그인 언급)·작성자 `@s1dashu`(12-30 11:14 UTC)·`@joetao8877`(12-30 15:45 UTC) 등이 소개했다.

### 3-2 규모·상태 (직접 확인)

| 항목 | 값 |
|---|---|
| 스타 / 포크 / 워처 | **5,428** / 451 / 9 |
| 열린 이슈 | 186 |
| 라이선스 | **MIT** (`LICENSE`, 1,064바이트, Copyright (c) 2026 s1dashu) — 단 README가 Nucleo 아이콘(82+24개)은 MIT 제외라고 명시 |
| 기여자 | `s1dashu` **2,416커밋** · `Zhanminyue98` 45 · `gexiaosen` 29 · `Lzjin426` 13 · `Jiarui05` 9 · `ethanspiring` 9 |
| 주 언어 / 저장소 크기 | **Rust** (약 134 MB, `size` 137,707 KB) · 기본 브랜치 `main` · 토픽 없음 |
| 저장소 생성 | 2026-11-01 14:22 UTC (스냅샷 시점 62일) |
| 커밋 / 최근 커밋 | **2,620개** · 2027-01-01 20:05 UTC `2c9c7f0` *"fix(files): normalize file URLs and handle portable picture names and paths"* 외 2건 같은 시각 · 최근 푸시 01-01 20:08 UTC |
| 릴리스 | **36개** · 최신 **v0.2.20** (2026-12-31 22:22 UTC) · v0.2.19 (12-28) · v0.2.18 (12-28) |
| 오늘 트렌딩 | **Rust 5번째 +190** (08:17 KST) · 다른 목록에는 없음 |
| 오늘 X | @jaywcjlove 01-01 00:54 UTC · @Aly12138 01-01 17:28 UTC · @s1dashu 12-30 11:14 UTC · @joetao8877 12-30 15:45 UTC |
| 웹 | quiet.md HTTP 200 (08:2x KST) · GitHub Releases에 SHA-256 체크섬 |
| 아키텍처(`docs/ARCHITECTURE.md`) | 단일 프로세스 GPUI 앱, Rust 약 **90,000줄**(화이트보드 약 26,000줄 포함) · `crates/core`(`fdl_core` 약 36,000줄, GPUI 없이 `cargo test -p fdl_core`) · 루트 `quiet_md` · `crates/cli`(`quiet` 바이너리 — JSON in/out `Session` 연산, `quiet run` QuickJS, `quiet mcp` MCP 도구 2개) · `crates/pdf` · `crates/web-sync` |

- **릴리스 흐름**(README "Recent updates" 직접 확인): 0.2.2(12-05) 기기 간 동기화(beta)·Vim 모드 · 0.2.4(12-09) 탭·분할 창·댓글·Android beta · 0.2.8(12-11) 자기 Cloudflare 동기화·Codex/Claude 플러그인·Excalidraw 호환 화이트보드·템플릿 · 0.2.13(12-18) 문서·폴더 잠금 · 0.2.14(12-20) HTML 미리보기·멀티 커서 · 0.2.20(01-01) 위키링크·Finder 미리보기 등. 11-01 생성 뒤 62일 사이 릴리스 36개이고, README의 0.2.2(12-05)→0.2.20(01-01) 목록만 약 한 달에 19개다.
- **플랫폼 요구 사항**(README 직접 확인): macOS 13+(Apple Silicon 권장; Intel DMG는 0.2.17), Windows 10 1809+ x64(설치본·포터블), Linux x86_64 **실험적**(glibc 2.35+, Ubuntu 22.04+, AppImage·.deb·Arch 패키지). macOS는 `brew install --cask quiet-md`. README는 macOS 앱·DMG가 Apple 서명·공증됐다고 적고, 앱 내 업데이트는 서명 검증 후 설치한다.
- **보안·네트워크 약속**(README 직접 확인): 동기화를 켜지 않으면 **업데이트 확인·익명 일일 사용 횟수(앱과 `quiet` CLI)·충돌 보고·글꼴 다운로드** 외에는 네트워크로 나가지 않는다. `quiet telemetry off` 또는 `DO_NOT_TRACK=1`, Settings › Network & Privacy › Anonymous usage statistics로 끈다(끄면 마지막 한 번은 id 없이 보냄). 충돌 보고는 *"only where it went wrong, the version and the system, never your documents"*. 첫 화이트보드에 한/중/일 손글씨 글꼴을 내려받는다.

### 3-3 설치와 첫 사용

```sh
# 1) 데스크톱 앱
brew install --cask quiet-md                    # macOS (Apple Silicon · macOS 13+)
#   또는 quiet.md / GitHub Releases에서 macOS DMG(~18MB) · Windows 설치본(~14MB) · Linux AppImage/.deb
#   Windows: quiet-md-0.2.20-windows-x64-setup.exe (또는 portable zip)
#   Linux(실험적): chmod +x quiet-md-*.AppImage && ./quiet-md-*.AppImage

# 2) 첫 실행 — Documents의 Quiet Notes 폴더 + Getting started 안내, 기존 노트는 덮어쓰지 않음
#    Obsidian·Logseq·SiYuan·Typora·iA Writer·Markdown 폴더를 File 메뉴에서 가져오기 가능

# 3) 에이전트 연결 (Quiet 0.2.0+)
npx skills add s1dashu/quiet-md -g -y -a claude-code     # 스킬 (또는 -a codex)
quiet ls                                                 # PATH 확인
#   Codex 사이드패널:  codex plugin marketplace add s1dashu/quiet-md && codex plugin add quiet@quiet
#   Claude Code:        claude plugin marketplace add s1dashu/quiet-md && claude plugin install quiet@quiet
#   MCP 호스트 직접:    quiet mcp

# 4) 동기화 — Quiet 계정 또는 자기 Cloudflare 계정(무료 플랜, 카드 불필요)
#    Settings › Sync › Your own server › Deploy to Cloudflare (약 20초)
#    CLI: quiet sync deploy --token-stdin < token.txt && quiet sync pair
```

- **MCP·CLI 세부**(ARCHITECTURE.md·SKILL.md 직접 확인): 블록 참조에 블록 지문(`#3~k7f2`)이 붙어, 이전에 읽은 참조가 블록을 찾거나 실패한다. 문서·표·보드 변경은 명령/스크립트가 끝날 때 `Store`의 쓰기 잠금·버전·링크 재작성 단위로 **한 커밋**에 쓰고, 그 사이 파일이 디스크에서 바뀌었으면 커밋을 멈춘다. 스킬의 `references/guide.md`는 `quiet guide`로 출력된다.
- 이 글에서 Quiet을 설치해 타이핑 벤치마크를 재현하지는 않았다. 기능·명령은 README·ARCHITECTURE.md·SKILL.md·`gh api` 메타데이터·릴리스 노트·X 기준이다.

### 3-4 왜 쓸 만한가

- **"에이전트가 읽고 쓰는 노트"를 나중에 덧붙인 게 아니라 처음부터 그 전제로 만들었다.** 노트가 `.md`/`.xml`/`.excalidraw`/`.sqlite` 평문 파일이고, CLI가 앱과 같은 엔진·같은 버전·같은 링크 규칙을 쓴다. 에이전트가 파일을 직접 열어 깨뜨리는 방식보다 "읽은 뒤 바뀐 것은 덮어쓰지 않음" 같은 보호가 붙는다.
- **한 앱이 CLI·스킬·MCP·Codex/Claude 플러그인까지 나온다.** 셸이 있으면 스킬·CLI, MCP 호스트면 `quiet mcp`, ChatGPT 앱의 Codex면 사이드패널 플러그인. 같은 라이브러리를 세 가지 문으로 연다.
- **네이티브 성능을 숫자로 내건다** — 100만 자 문서에서 타이핑 P50 5.06ms(저장소 측정), macOS 18MB. Electron 노트 앱이 무거워서 옮겨 온 사람이 겨냥 대상이다.
- **동기화를 선택으로 둘 수 있다.** 계정 없이 로컬만 쓰거나, iCloud·Git로 동기화하거나, Quiet 계정, 또는 **자기 Cloudflare 계정에 무료로 self-host**. 노트가 밖으로 나가는 경로를 직접 고른다.
- **한국어를 포함한다** — 앱 UI 9개 언어(한국어 포함), `docs/readme/README.ko.md`, CJK 손글씨 글꼴.
- **업데이트가 빠르다** — 11월 1일 생성 후 62일 만에 2,620커밋·36릴리스. 오늘 Rust 트렌딩 5번째(+190)와 X 소개가 이어졌다.

### 3-5 주의점

- **베타고, 사실상 1인 유지보수다.** README: *"Quiet is in beta and changing quickly… For now we prefer issues over pull requests: our bandwidth for reviewing PRs is limited."* 커밋 2,620개 중 `s1dashu`가 2,416개다. 열린 이슈 186개. 회사·팀의 핵심 지식 베이스를 맡기기 전에는 백업(파일이니 그냥 복사)과 버전 이력을 확인한다.
- **익명 사용 통계가 기본 켜짐이다.** 앱과 `quiet` CLI가 "앱을 연 횟수 같은 카운트"를 버전·운영체제·CPU 구조·무작위 id와 함께 하루 한 번 보낸다(문서 내용은 보내지 않는다고 README). 게다가 업데이트 확인·충돌 보고(버전·시스템, 문서는 안 보냄)도 기본이다. 끄는 법: Settings › Network & Privacy › Anonymous usage statistics / Send crash reports / update check, `quiet telemetry off`, `DO_NOT_TRACK=1`(CLI).
- **라이선스가 코드 전체를 덮지 않는다.** README "License": 코드는 MIT지만 `assets/icons/`의 Nucleo 아이콘 82개와 `assets/editor-icons/` 24개는 **상용 Nucleo 라이선스**라 MIT에서 제외되고 포크에서는 교체하라고 적는다. 서드파티 코드·글꼴·에셋은 `THIRD_PARTY.md`에 따로 있다.
- **로드맵에 아직 진행 중인 것이 있다**(README Roadmap): 데이터베이스(진행 중 — 기능은 들어와 있으나 표시상 미완), Mermaid 다이어그램(진행 중), 모바일(iPhone·iPad·Android 진행 중, Android beta는 0.2.4 노트에 있음), 기기 간 동기화(진행 중 표시; 0.2.2에서 beta), 웹 클리퍼. Linux는 README가 **실험적**이라고 명시한다(Wayland의 Omarchy만 대화형 테스트).
- **Codex 사이드패널 플러그인은 ChatGPT 앱·`quiet` PATH가 필요하고, 첫 패널이 서명된 웹 빌드 약 30MB를 내려받는다.** Claude Code 패널은 MCP Apps를 렌더하는 호스트에서만 보인다(README). "스킬만 깔면 다 된다"가 아니라 CLI 설치·플러그인 설치가 따로다.
- **X의 칭찬은 제3자 요약이다.** `@jaywcjlove`가 "Notion·Obsidian·Apple Notes의 결합 같다"고, `@Aly12138`이 "Codex 플러그인으로 대화 옆에서 노트를 열고 고친다"고 적었지만 이 글에서 재현하지 않았다. 벤치마크도 저장소 자체 측정이다.

---

## 4. antithesishq/bombadil — 웹·터미널 UI는 고정 시나리오가 아니라 속성으로 두들긴다

**저장소**: https://github.com/antithesishq/bombadil · **매뉴얼**: https://antithesishq.github.io/bombadil/ · **npm**: https://www.npmjs.com/package/@antithesishq/bombadil · **분류**: agent-workflows(QA·테스트·에이전트 스킬) · **라이선스**: MIT(`LICENCE`)

### 4-1 무엇인가

- README 첫 줄: *"Property-based testing for web and terminal UIs, autonomously exploring and validating correctness properties, finding harder bugs earlier. Runs in your local developer environment, in CI, and inside Antithesis."* 만든 곳은 **Antithesis**(분산 시스템 테스트 회사).
- **무엇을 대체하나**(매뉴얼 "Why Bombadil"·"How it works" 직접 확인): Playwright·Cypress 같은 **예시 기반 테스트**는 유지비가 비싸고(코딩 에이전트가 쓴 테스트도 쉽게 깨진다), 상태 공간의 아주 작은 부분(행복 경로·회귀·에러 처리)만 검사한다. *"What about everything else — like all the stuff you or the agent didn't think about testing?"* Bombadil은 **속성 기반 테스트(property-based testing) / 퍼징**으로 상태 공간을 무작위·체계적으로 탐색한다 — "좋은 모습"을 고정 테스트 케이스로 적는 대신 **모든 경우에 성립해야 할 일반 속성**을 적어 두면, Bombadil이 예상치 못한 행동 순서·타이밍·입력을 지멋대로 시도하며 각 속성을 검사하고 위반을 보고한다.
- **동작 루프**(매뉴얼 직접 확인): ① 브라우저에서 현재 상태를 뽑고 → ② 현재 상태에 대해 모든 속성을 검사하고 위반을 기록 → ③ 상태에 따라 다음 행동을 고르고 수행 → ④ 다음 이벤트(페이지 이동·DOM 변경·타임아웃)를 기다림 → ⑤ ①로 돌아감. *"Bombadil itself decides what is an interesting event and when to capture state. You provide the properties and actions, Bombadil does the rest!"* DOM을 쓰는 것이면 무엇이든(SPA·SSR·정적 HTML) 테스트한다.
- **명세는 TypeScript/JavaScript**(npm 패키지 README 직접 확인): `@antithesishq/bombadil/browser`에서 `always`, `eventually`, `extract` 등을 가져와 속성을 내보내거나, `export * from "@antithesishq/bombadil/browser/defaults"`로 기본 속성(예: 잡히지 않은 예외 검사)과 기본 행동 생성기를 재수출한다. 도메인 전용 속성·행동을 직접 쓸 수도 있다.
- **v0.9.0의 새 기능**(릴리스 노트·CHANGELOG 직접 확인, 2026-12-17):
  - **에이전트 스킬** — `bombadil skill`로 코딩 에이전트를 안내하는 스킬 설치, `investigating-failures`·`writing-specifications` 스킬 추가(#448·#451·#452).
  - **`bombadil bidi`** — Firefox·Ladybird·Chromium을 **WebDriver BiDi**로 테스트(#561·#570). 브라우저·WebDriver 서버는 스스로 내려받지 않으므로 직접 준비한다.
  - **`bombadil external`** — RPC 프로토콜로 서드파티 드라이버 연결(#560·#564·#565).
  - **학습 행동 가중치·Quest(예정 동반 서비스)** — `--weights`로 학습된 가중치에 따라 행동 선택, `--quest-upload`로 추적을 Quest에 올려 학습, `--action-templates`·`--coverage-components` 표 출력.
  - **안정화** — `fuzz`·`terminal`·chrome-headless-shell이 더 이상 실험적이지 않음(#557·#571). 터미널 드라이버에 `Wait` 행동(#545).
  - **파괴적 변경** — `ScrollUp`/`ScrollDown`이 `Scroll`로 통합, `lastAction` 모양 변경, `--allow-url`이 행동 생성뿐 아니라 **탐색·계측 자체**도 제한(#504·#558·#429).
- **명령들**(매뉴얼.1 직접 확인): `bombadil browser test|fuzz|shrink|inspect`, `bombadil bidi test`, `bombadil trace`, `bombadil external`(RPC), `bombadil skill`. 위반이 나오면 `--reproduce=<trace>`로 같은 순서를 재현하고, `browser shrink`로 실패를 최소화하고, `browser inspect`로 추적을 열어 본다.
- **오늘의 계기**: 저장소는 2025-12-17 생성으로 1년 됐고 v0.9.0도 12-17(생성 1주년)에 나왔다. 오늘 **Rust 트렌딩 9번째(+62)** 에 올랐고, X에서 `@DavidSchargel`(12-31 17:15 UTC — *"Spock checks the design, Tear checks the code, and Bombadil explores the running site in a browser"*), `@zpthree`(01-01 15:11 UTC — 한 프로젝트를 Bombadil 속성 기반 테스트로 옮기기 시작, @syntaxfm 영상 언급), `@FReza1984`(01-01 22:16 UTC — *"Bombadil is built for the interaction sequences nobody wrote down"*)가 언급했다.

### 4-2 규모·상태 (직접 확인)

| 항목 | 값 |
|---|---|
| 스타 / 포크 / 워처 | **4,938** / 169 / 9 |
| 열린 이슈 | 36 |
| 라이선스 | **MIT** (`LICENCE`, 1,067바이트) |
| 기여자 | `owickstrom` **488커밋** · `Uzaaft` 36 · `ink7047` 6 · `aleksandar-had` 3 · `esauro` 3 · `cataladev` 2 |
| 주 언어 / 저장소 크기 | **Rust** (약 7.5 MB, `size` 7,727 KB) · 기본 브랜치 `main` |
| 토픽 | `antithesis`·`pbt`·`playwright`·`property-based-testing`·`testing`·`ui`·`web` |
| 저장소 생성 | 2025-12-17 14:47 UTC (스냅샷 시점 1년) |
| 커밋 / 최근 커밋 | **553개** · 2026-12-21 16:09 UTC `7e3056c` *"browser: avoid cloning response bodies during instrumentation (#580)"* · 최근 푸시 12-30 20:49 UTC |
| 릴리스 | **27개** · 최신 **v0.9.0** (2026-12-17 15:49 UTC) · v0.8.1 (12-04) · v0.8.0 (11-19) |
| v0.9.0 배포 자산 | `bombadil-x86_64-linux` 20.5MB · `bombadil-aarch64-darwin` 13.9MB · `bombadil-aarch64-linux` 16.1MB · `bombadil-docker-image.tar.gz` 679.6MB · `bombadil-npm-package.tar.gz` 18.6KB · 매뉴얼 716.2KB |
| npm | `@antithesishq/bombadil` **0.9.0** · MIT · 2026-02-10 생성 |
| 오늘 트렌딩 | **Rust 9번째 +62** (08:17 KST) · 다른 목록에는 없음 |
| 오늘 X | @DavidSchargel 12-31 17:15 UTC · @zpthree 01-01 15:11 UTC · @FReza1984 01-01 22:16 UTC |
| 웹 | antithesishq.github.io/bombadil/ HTTP 200 · 매뉴얼 PDF/EPUB/TXT/man 페이지 동봉 |
| 저장소 루트 | `.agents/` `.cargo/` `.github/` `.envrc` `CHANGELOG.md` `Cargo.toml` `LICENCE` `README.md` `docs/` `examples/` `flake.nix` `lib/` 등 |

- **매뉴얼의 전제**(직접 확인): *"Bombadil runs on your development machine if you're on macOS or Linux."* 로컬에서는 TypeScript 명세를 고치며 짧게 돌리고, GitHub Actions·cron으로 주 브랜치·스테이징에서 길게 돌리고, 전체 스택을 결정론적으로 극한까지 돌릴 때는 **Antithesis** 안에서 돌리라고 안내한다.

### 4-3 설치와 첫 사용

```bash
# 1) npm (프로젝트에 devDependency로 — TypeScript 타입 정의 포함)
npm install --save-dev @antithesishq/bombadil
#   package.json:  "scripts": { "test": "bombadil browser test --time-limit=1m https://your-app.example.com" }
#   npm test

# 2) 또는 단일 바이너리 (macOS arm64 · Linux x86_64)
curl -L -o bombadil https://github.com/antithesishq/bombadil/releases/download/v0.9.0/bombadil-x86_64-linux
chmod +x bombadil && mv ./bombadil ~/.local/bin/bombadil
bombadil --version
#   macOS: bombadil-aarch64-darwin (브라우저로 내려받으면 GateKeeper에 막힘)
#   Nix:   nix run github:antithesishq/bombadil/v0.9.0 -- --version
#   Docker: docker run antithesishq/bombadil:0.9.0 --version

# 3) 첫 실행
bombadil browser test --time-limit=1m https://your-app.example.com
bombadil browser test https://en.wikipedia.org --output-path my-test   # 예시
bombadil browser test https://example.com example.ts                   # 내 명세
bombadil browser inspect my-test                                       # 추적 열어 보기
bombadil browser reproduce --trace my-test http://example.com          # 재현
bombadil browser shrink --headless --trace my-test https://example.com # 실패 최소화
bombadil bidi test --browser firefox https://example.com               # WebDriver BiDi (Firefox/Ladybird/Chromium)

# 4) CI — GitHub Actions
#   - uses: antithesishq/bombadil-action@v2
#     with: { driver: browser, origin: https://your-app.example.com,
#             specification: ./bombadil/specification.ts, time-limit: 5m,
#             exit-on-violation: true, output-path: bombadil-output }

# 5) 에이전트 스킬 (v0.9.0+)
bombadil skill
```

- **명세 예시**(npm README 직접 확인):
  ```typescript
  import { always, eventually, extract } from "@antithesishq/bombadil/browser";

  const title = extract((state) =>
    state.document.querySelector("h1")?.textContent ?? ""
  );

  export const has_title = always(() => title.current.trim() !== "");
  ```
  또는 `export * from "@antithesishq/bombadil/browser/defaults";`로 기본 속성·행동을 그대로 쓴다.
- **주요 옵션**(매뉴얼 직접 확인): `--time-limit`(최대 실행 시간), `--exit-on-violation`(첫 위반에서 종료 — 개발·CI용), `--headless`, `--no-sandbox`, `--no-screenshots`, `--width`, `--reproduce <TRACE>`, `--allow-url`(없으면 출발지의 scheme·host·port 안에만 머묾; 여러 개 주면 그것들이 탐색 경계가 됨), `--weights`, `--goal`, `--quest-app`·`--quest-upload`·`--quest-url`·`--quest-auth-token`, `--coverage-components`, `--action-templates`. `browser fuzz` 쪽에는 `--time-limit-fuzz`(기본 5m)·`--time-limit-run`(기본 30s)도 있다.
- **주의**: 이 글에서 Bombadil을 설치해 실제 앱을 테스트해 보지는 않았다. 기능·명령은 매뉴얼(v0.9.0)·릴리스 노트·CHANGELOG·npm README·`gh api` 메타데이터·X 기준이다.

### 4-4 왜 쓸 만한가

- **"에이전트가 쓴 테스트는 쉽게 깨진다"는 문제와 정면으로 만난다.** 매뉴얼이 왜 예시 기반 테스트가 비싸고 한정적인지부터 설명한다 — Playwright/Cypress 스위트 유지비, 그리고 *"tests written and updated by coding agents can easily break"*. 대신 일반 속성 몇 개와 행동 생성기만 쓰면, 에이전트(또는 사람)가 생각하지 못한 순서를 기계가 탐색한다. v0.9.0에서 `bombadil skill`로 Claude Code·Codex 같은 에이전트가 명세 작성·실패 조사를 돕게 했다.
- **SPA·SSR·정적 HTML을 가리지 않는다**(매뉴얼: *"Bombadil tests anything that uses the DOM"*). 원점(origin) 하나만 주면 되고, 기본 탐색 경계는 그 origin의 scheme·host·port다. `--allow-url`로 외부 URL까지 명시적으로 열 수 있고, v0.9.0에서는 탐색·계측 자체를 제한한다.
- **재현·축소·검사 도구가 한 세트다.** 실패 추적(trace)을 `--reproduce`로 다시 돌리고, `shrink`로 최소 재현을 만들고, `inspect`·`trace`로 눈으로 본다. CI에서는 GitHub Action `@v2`·Docker·Nix로 돌린다.
- **터미널 UI도 두들긴다.** `terminal` 드라이버가 v0.9.0에서 실험적 딱지를 뗐고 `Wait` 행동이 붙었다. 브라우저 외에 CLI/TUI 앱(TUI 에이전트·터미널 도구)을 같은 방식으로 검증할 수 있다.
- **Antithesis가 뒤에 있다.** 488커밋의 주 개발자 `owickstrom`(Oskar Wickström), 릴리스 27개, 1년간 유지된 MIT 프로젝트. v0.9.0의 WebDriver BiDi·외부 드라이버 RPC·학습 가중치·에이전트 스킬은 "퍼징 도구"를 플랫폼으로 넓히려는 움직임이다.
- **오늘의 화제성**: Rust 트렌딩 9번째(+62), X 게시물 3건+(12-31~01-01). 12-11 글의 `tear`(결정론적 시뮬레이션·모델 기반 테스트)와 함께 "고정 테스트에서 탐색형 테스트로" 흐름을 보여 준다.

### 4-5 주의점

- **아직 0.9대(pre-1.0)이고 파괴적 변경이 있다.** v0.9.0 노트만 봐도 `ScrollUp`/`ScrollDown` → `Scroll` 통합, `lastAction` 모양 변경, `--allow-url` 의미 변경이 들어갔다. 명세를 쓰면 버전을 고정하고 CHANGELOG를 따라가야 한다.
- **공짜로 얻어지지 않는다 — 명세(속성·행동)를 써야 한다.** Playwright 테스트와 다른 사고방식(TypeScript, `always`/`eventually`/`extract`, 선형 시간 논리, 기본 속성 재수출)을 익혀야 하고, "무엇을 항상 참이라 볼 것인가"를 설계해야 한다. 도구가 테스트를 자동으로 만들어 주는 게 아니다.
- **로컬 개발 머신은 macOS·Linux다.** 매뉴얼이 macOS/Linux만 안내한다(Windows 로컬 실행은 문서에 없다). `bombadil bidi`는 브라우저·WebDriver 서버를 내려받지 않는다 — Firefox·Ladybird·Chromium 실행 파일과 WebDriver를 직접 준비해야 한다. 일반 `browser` 드라이버는 자체 Chromium(CDP) 계열을 쓴다(릴리스 노트: Chromium 158, chrome-headless-shell 안정화). `--no-sandbox`는 이름 그대로 샌드박스를 끄는 플래그다.
- **Antithesis·Quest는 상용 서비스의 그림자다.** README는 *"Runs … inside Antithesis"*라고 적고, 릴리스 노트는 Quest를 *"pending companion service offering"* 이라 부른다. `--quest-upload`는 추적·커버리지 블록·행동 템플릿 표를 Quest 앱으로 올려 학습시키는 선택 플래그이고, 그 외에는 기록이 로컬 파일로 남는다. 회사 정책에 따라 Quest 관련 플래그를 쓰지 않도록 한다.
- **라이선스·기여 규칙**: MIT. 단 저장소에 **Gen AI Policy**(`docs/development/gen-ai-policy.md`)가 있고 PR보다 이슈·Discord 토론을 선호한다. 문서·매뉴얼은 v0.9.0 기준이다.
- **성능·효과 수치는 없다시피 하다.** "찾기 어려운 버그를 더 일찍"은 저장소의 표어이고, 이 글에서 다른 테스트 도구와 비교 벤치마크하지 않았다. X의 칭찬(예: @FReza1984·@DavidSchargel)은 제3자 경험이다. 마이그레이션 중이라는 @zpthree 글도 사용 초기 인상이다.

---

## 5. 고르는 법

| 하고 싶은 것 | 고를 것 | 첫 행동 |
|---|---|---|
| 3D 에셋 하나를 부분만 다시 만들고 싶다(손잡이·뭉갠 손만) | **TRELLIS.3 — 가중치 승인 후** | arXiv:2612.49085·프로젝트 페이지를 읽고 `TRELLIS3_CHECKPOINT` 준비 |
| 3D 모델 추론 코드·구조를 먼저 살펴본다 | **TRELLIS.3 — 코드** | `git clone https://github.com/microsoft/TRELLIS.3` · `configs/shape.json`·`trellis3/pipelines` |
| 로컬 Gradio 데모를 띄운다(체크포인트가 있을 때) | **TRELLIS.3 — 데모** | `python app.py --checkpoint "$TRELLIS3_CHECKPOINT"` → 127.0.0.1:7860 |
| 노트를 평문 파일로 두고 에이전트에게 맡긴다 | **Quiet — 앱+CLI** | `brew install --cask quiet-md` → Settings › Agent › Install Command → `quiet ls` |
| Claude Code·Codex가 내 노트를 읽고 쓰게 한다 | **Quiet — 스킬/플러그인** | `npx skills add s1dashu/quiet-md -g -y -a claude-code` · `codex plugin add quiet@quiet` · `claude plugin install quiet@quiet` |
| MCP 호스트에서 노트를 도구로 연다 | **Quiet — MCP** | `quiet mcp` (MCP 도구 2개) |
| 동기화를 내 계정·내 서버로만 한다 | **Quiet — 셀프호스팅** | Settings › Sync › Your own server › Deploy to Cloudflare (무료 플랜) |
| 웹 UI가 생각지 못한 순서에서 깨지는지 본다 | **Bombadil — browser test** | `npm i -D @antithesishq/bombadil` → `bombadil browser test --time-limit=1m https://app` |
| 내 앱만의 속성을 적는다 | **Bombadil — 명세** | `bombadil browser test https://app ./bombadil/spec.ts` → `--exit-on-violation` |
| 실패를 최소 재현으로 줄인다 | **Bombadil — shrink/reproduce** | `bombadil browser shrink --headless --trace my-test https://app` |
| CI에서 PR마다 돌린다 | **Bombadil — GitHub Action** | `antithesishq/bombadil-action@v2` with `driver: browser` · `exit-on-violation: true` |
| 터미널 UI·CLI 앱을 두들긴다 | **Bombadil — terminal/fuzz** | `bombadil` 터미널 드라이버·`fuzz` (v0.9.0 안정화) |
| 파이어폭스·Ladybird에서 돌린다 | **Bombadil — bidi** | `bombadil bidi test --browser firefox https://app` (브라우저·드라이버 별도 준비) |
| Claude Code·Codex가 명세를 쓰고 실패를 조사하게 한다 | **Bombadil — skill** | `bombadil skill` |

- **진행 난이도 순**: Quiet 설치+앱 사용(분 단위) → Quiet 스킬 연결(분 단위) → Bombadil npm 첫 테스트(분 단위) → Bombadil 명세·CI·shrink(시간 단위) → Quiet 셀프호스팅 동기화(분 단위) → Bombadil bidi·Quest(설정 필요) → TRELLIS.3(체크포인트 승인 후, GPU 환경 세팅 필요).
- **"오늘 바로 값어치가 나오는 것"**: Quiet은 노트 폴더 하나 열고 `quiet ls` 한 줄, Bombadil은 `bombadil browser test --time-limit=1m` 한 줄. TRELLIS.3는 오늘은 코드 읽기·대기.
- **같이 쓰는 그림**: Trellis.3로 3D 에셋 초안을 잡고(가중치 공개 후) → Quiet에 작업 노트·회의록을 쌓고 에이전트가 그걸 읽어 정리 → Bombadil로 그 결과물 웹 UI나 CLI를 CI에서 속성으로 두들긴다. 셋 다 "에이전트가 같은 것을 보고 읽고 고치게 하되, 사람이 확인할 파일·속성·문맥은 남긴다"는 쪽이다.

---

## 6. 오늘 함께 떠 있었지만 뺀 것

- **islandmed/SculptForge** — **GPL-3.0**, **스타 1,002**·포크 136·열린 이슈 25, C++, `size` 413,337 KB, 2026-10-21 생성, 01-01 23:08 UTC 푸시, v0.16.27 (12-29)·v0.17.0-beta.1 (12-26), 오늘 C++ 트렌딩 1번째 +38. *"The open 3D sculpting studio. Millions of polygons with layers and micro detail, Booleans, quad remeshing, cloth simulation, posing, PBR painting, UVs and map baking, Gaussian splats, Python scripting and macros, straight to Blender and Unreal… Free on Windows, macOS and Linux. Now on Google Play."* **뺀 이유**: 매력적인 3D 조각 앱이고(ComfyUI 노드도 제공 — @SculptForgeApp 01-01 02:23 UTC, @AKhomssi 12-31 21:40 UTC) 오늘 3D 자리를 TRELLIS.3에 내줬다. 하루 증가 +38로 작고, 10월 생성으로 이 창의 신규도 아니며, GPL-3.0·Android는 7일 체험 뒤 1회 잠금 해제(데스크톱은 무료), 0.16.23 이후 신규 설치 macOS·Linux에서 Discord 상태 표시가 기본 켜짐. — `https://github.com/islandmed/SculptForge`
- **HarnessRouter/harnessrouter** — **Apache-2.0**, **스타 4,936**·포크 569·열린 이슈 62, Python, `size` 66,420 KB, 2026-08-09 생성, 01-01 22:58 UTC 푸시, v0.49.6 (01-01 22:58 UTC)·v0.49.5·v0.49.4 (당일 3개), 오늘 Python 트렌딩 15번째 +34. *"HarnessRouter Community Edition: the self-hosted, Apache-2.0 edition of the unified interface for agent harnesses. Run Codex, Claude Code, Hermes, PI, DSH, and more through one API… Implements the Unified Harness Protocol (UHP)"* **뺀 이유**: '여러 에이전트 하네스를 한 서버·한 API로 묶기' 자리는 12-21 `jcode`, 12-26 `dsh-Go`, 12-25·30의 `multica` 계열에서 반복돼 왔고 오늘 증가 +34로 작다. — `https://github.com/HarnessRouter/harnessrouter`
- **Niko1221/Strata** — **MIT**, **스타 72,853**·포크 8,206, C++, `size`?, 2026-09-24 생성, 01-01 18:37 UTC 푸시, 오늘 C++ 트렌딩 3번째 +386. *"Big AI models on any consumer hardware: one-click install for Windows / Linux / Mac. Strata inference engine supports all Intel, AMD, Nvidia and Apple hardware."* **뺀 이유**: 주간 트렌딩에서 이미 12-10·12-11에 '+8,036/+8,593'로 언급된 9월 저장소이고, 오늘 같은 로컬 추론 엔진 자리의 **mw00/MayaEngine**(MIT, 스타 4,636·포크 724, 2026-10-06 생성, 01-01 20:09 UTC 푸시, C++ 7번째 +14)과 겹친다. 오늘의 세 자리(3D 생성·노트+에이전트·UI 테스트)와도 다르다. — `https://github.com/Niko1221/Strata` · `https://github.com/mw00/MayaEngine`
- **artemnovitckii/claude-animation-skills** — **MIT**, **스타 5,017**·포크 775, HTML, 2026-11-01 생성, **마지막 푸시 2026-12-14 01:59 UTC**, 오늘 HTML 트렌딩 2번째 +130. *"Sixteen Claude Code skills that make animations for reels, no footage needed: PS2, Sims, Roblox, Anthropic, Vox, low-poly, Minecraft, Kurzgesagt and more."* **뺀 이유**: 'Claude 스킬로 릴스·애니 만들기' 자리는 12-14 글의 `mromidev/claude-animated-shorts`와 겹치고, 최근 24~48시간 푸시가 없다(12-14). — `https://github.com/artemnovitckii/claude-animation-skills`
- **toyxyz/Anime-Character-AI-Guide** — **MIT**, **스타 784**·포크 70·열린 이슈 0, HTML, `size` 102,004 KB, 2026-12-30 08:02 UTC 생성, 12-31 22:32 UTC 푸시, v1.0.0 (12-30). *"A 3D anime character modelling guide and Face Lab fitting toolkit for AI agents."* **뺀 이유**: 만 하루 반·784★이고 3D 자리는 TRELLIS.3에 줬다. 커밋 메시지에 소프트웨어는 MIT, 원본 가이드·에셋은 CC BY 4.0이라고 적혀 있다. — `https://github.com/toyxyz/Anime-Character-AI-Guide`
- **luisMDev/game-mechanics-skill** — 라이선스 **없음**(API `license: none`), **스타 674**·포크 50, `size` 13 KB, 2026-12-30 01:21 UTC 생성, 12-31 11:12 UTC 푸시. *"Claude Code skill with 20 game design mechanics that make games fun, transcribed from a post by @gognaa"* **뺀 이유**: 라이선스 파일이 없고(재배포 조건 불명) 만 이틀·674★이다. — `https://github.com/luisMDev/game-mechanics-skill`
- **koalabrezo/ValEngine** — **GPL-3.0**, **스타 697**·포크 197·열린 이슈 30, C++, `size` 2,437 KB, **2027-01-01 03:20 UTC 생성**, v1.14.02 (01-01 09:07 UTC), 01-01 23:23 UTC 푸시. *"Free, open-source, fan-made VALORANT trainer with its own engine."* **뺀 이유**: 만 하루 된 팬메이드 트레이너. — `https://github.com/koalabrezo/ValEngine`
- **ai-forever/Kandinsky3D** — **Apache-2.0**, **스타 494**·포크 45·열린 이슈 14, Python, 2026-12-29 23:02 UTC 생성, 12-30 10:10 UTC 푸시. *"Image-to-3D Generation with PBR Materials."* **뺀 이유**: 12-29 생성·3일 된 494★ 저장소이고 3D 생성 자리는 TRELLIS.3에 줬다. — `https://github.com/ai-forever/Kandinsky3D`
- **hyp3rclaw/crayon-humans** — **Apache-2.0**, **스타 173**, JavaScript, 2027-01-01 생성. *"Open-source 3D character creator & animation editor in the browser — zero install, 2,113+ animations, cloth sim…"* **뺀 이유**: 만 하루·173★. — `https://github.com/hyp3rclaw/crayon-humans`
- **anomalyco/darkline** — **Apache-2.0**, **스타 2,408**, Rust, 2026-12-02 생성, 01-01 22:32 UTC 푸시. *"Darkline: a free, native PDF reader and editor."* X `@_jakeCodes`(01-01 18:03 UTC)는 "92개 CLI 명령과 로컬 MCP 서버의 도구로 에이전트가 PDF를 수정·병합·OCR한다"고 소개. **뺀 이유**: 오늘 트렌딩 목록에는 없고, 12-30 글에서 다룬 `anomalyco/blood`(스타 35,584, MIT, C)와 같은 Anomaly 조직의 최근 행렬(`bleed`·`switchblade`·`transfuse`·`blood-*` 등은 앞선 글들에서 Blood 생태계로 제외)이다. — `https://github.com/anomalyco/darkline`
- **eamodio/code-review-skill** — **MIT**, **스타 45**·포크 3, Python, `size` 76 KB, 2026-12-31 05:44 UTC 생성, 12-31 06:38 UTC 푸시. *"Multi-angle /code-review agent skill and Antigravity plugin modeled on Claude Code's built-in /code-review"*. X `@onchainnotes_`(01-01 23:01 UTC)가 소개. **뺀 이유**: 45★로 작고 하루 됐다. — `https://github.com/eamodio/code-review-skill`
- **mankidev/antialgorithm** — **MIT**, **스타 2,819**·포크 193, Python, 2026-11-14 생성, 12-31 18:56 UTC 푸시. *"Agent skill that steers the model away from its first, most average pick in creative work: names, ideas, logo, posters, UI."* X `@mugen_drift`(01-01 23:17 UTC)가 2,785★로 소개. **뺀 이유**: 'AI 티·뻔한 첫 답 제거' 스킬 자리는 12-01 `taste-skill`·12-04 `unslop`·12-31 제외 `unslop-dashboard`로 이미 붐빈다. — `https://github.com/mankidev/antialgorithm`
- **wy51ai/edulab** — **Apache-2.0**, **스타 2,816**·포크 597, JavaScript, 2026-06-04 생성, **마지막 푸시 2026-11-27**, X `@dongps88`(01-01 23:18 UTC)가 Three.js 3D 교과서·영상 생성 스킬로 소개. **뺀 이유**: 최근 푸시가 11-27로 24~48시간 변화가 아니고 교육 전용이다. — `https://github.com/wy51ai/edulab`
- **farrashaykar/not-just-x** — **MIT**, **스타 1,203**·포크 199, JavaScript, 2026-12-28 생성, 01-01 10:35 UTC 푸시. *"Anti-slop and humanizer skill for every medium: English and Indonesian, with beta Mandarin, Japanese, Korean and French."* **뺀 이유**: anti-slop 자리 겹침(위와 같음). — `https://github.com/farrashaykar/not-just-x`
- **andrew-babo/gflow4ai** — MIT, 스타 **2,172**·포크 69, TypeScript, 2026-12-29 09:47 UTC 생성, 01-01 05:46 UTC 푸시. *"GFlow for AI Agents — a free, open-source Windows studio that lets Claude, ChatGPT, Cursor or any MCP/REST agent create images and…"* **뺀 이유**: 12-30 6절에서 이미 뺀 후보(만들어진 지 하루). — `https://github.com/andrew-babo/gflow4ai`
- **zhinea/tinydroid** — 스타 5,305·Rust·2026-12-28 생성. **뺀 이유**: 12-30 6절에서 이미 뺀 후보(한 프로세스 안드로이드 에뮬레이터). — `https://github.com/zhinea/tinydroid`
- **kingcharleslzy-ai/dsh-purge** — MIT, **스타 23,925**·포크 6,668, JavaScript, 2026-10-16 생성, 01-01 19:06 UTC 푸시, 오늘 JS 트렌딩 2번째 +234. *"dsh-purge Community · DeepSeek Harness 社区维护版"* **뺀 이유**: 12-26 글의 `dsh-Go`·DeepSeek Harness 클라이언트 계열 커뮤니티 빌드다. — `https://github.com/kingcharleslzy-ai/dsh-purge`
- **PavelDoGreat/WebGL-Fluid-Simulation**(+40, 오래된 표준) · **dgreenheck/ez-tree**(MIT, 스타 2,007, 2024-04-22 생성, 2026-07-16 푸시, +38 — three.js 절차적 나무 생성기) · **DuarteSantos8/openGym**(AGPL-3.0, 28,506★, 헬스 트래커, +103) · **decolua/9router**(MIT, 33,859★, 2026-01-05 생성, 12-31 08:46 푸시, +40 — 무료 모델 라우팅, 12-26·28 제외 계열과 겹침) · **truelockmc/streambert**(GPL-3.0, 7,771★, 영화 스트리밍 Electron 앱, +39) · **FortoGraphy/prism-download-manager**(MIT, 8,831★·포크 464, Rust, 2026-10-15 생성, 01-01 14:31 UTC 푸시, Rust 8번째 +225 — IDM 대체 다운로드 매니저, 개발 도구 아님) · **Kaos599/Maglev**(GPL-3.0, 2,274★·포크 124, TypeScript, 2026-11-01 생성, 01-01 23:02 UTC 푸시, TS 10번째 +97 — Android 토렌트·영상 다운로더) · **koala73/worldmonitor**(AGPL-3.0, 96,752★·포크 14,829, TypeScript, 2026-01-08 생성, 01-01 20:23 UTC 푸시, TS 11번째 +94 — 실시간 세계 정세 대시보드·MCP; 개발 도구 아님·1년 된 저장소) · **paper-design/shaders**(Apache-2.0, 4,380★, 2024-10-09 생성, **2026-12-18 푸시**, +17 — 제로 의존성 캔버스 셰이더) · **AprilNEA/OpenLogi**(Apache-2.0, 28,278★, 2026-05-24 생성, 01-01 17:48 UTC 푸시, Rust 16번째 +78 — Logitech Options+ 대체) · **Tencent/WeKnora**(40,708★, 라이선스 NOASSERTION, Go 10번째 +272 — 2025년 LLM 지식 플랫폼) · **TecharoHQ/anubis**·**GetStream/Agents**·**googleapis/mcp-toolbox**·**prometheus**·**grafana**·**sing-box**·**Xray-core**·**ntfy** 등 표준·인프라 도구 — 개발 도구 자리와 다르거나 이미 다룬 것으로 거름.
- **오늘 만든 지 하루~이틀 된 저장소들(12-30~01-01 생성, 익명 GitHub 검색 `created:>2026-12-30 stars:>40`에서)** — **Momentumicompact/Lossless-Scaling-Desktop**(1,150★, 라이선스 없음, HTML — 유료 앱과 같은 이름이고 01-01 6절에도 같은 이름의 다른 저장소가 제외 목록에 올랐다) · **yasirnoori/unslop-dashboard**(1,081★, MIT — 12-31 6절 제외) · **achimala/superdream**(821★, Swift, NOASSERTION — iOS 에뮬레이터) · **di404/lvdou-tts**(458★, MIT — 89KB 중국어 TTS) · **KinGao294/voicedive**(446★, Swift, NOASSERTION — macOS 음성 제어, 12-24 `freefall` 계열) · **ogentoai/bloodstat**(431★)·**harshabuddala/bloodytube**(373★)·**pstpn/bloody**(364★)·**anomalyco/blood-sound**(348★) — Blood 생태계 신작들 · **7shdcd77cb-ship-it/awesome-free-ai-apis**(376★ — 목록) · **anton-shuravin/anticancer-molecules-72**(415★ — 개발 도구 아님) · **52Lxcloud/luci-theme-lxinwrt**(322★ — OpenWrt 테마) · **kaoticon/qlens**(309★, 라이선스 NOASSERTION) · **Clementine5555/GTA-6-PC**(293★ — 라이선스 없음) · **chayanforyou/OpenScanner**(285★ — Android/iOS 문서 스캐너) · **981773252/tesla-usb-autoinstall**(246★ — 테슬라 설치 도구) · **Cafekery/Coffee**(238★, 라이선스 NOASSERTION — Rust UI 프레임워크) · **hitrich/prodspan**(173★ — 12-31 6절에서 뺀 PostHog 대체) · **exoharness/firecracker-macos**(162★, Apache-2.0, Rust — Apple Silicon에서 Firecracker를 macOS 프로세스로) · **chenhonggang-dev/astra-playbook**(156★, MIT — Claude Code 스킬) · **zfi2/segfuck**(155★, GPL-3.0 — "decompilers hate this one simple trick") · **wenfengwang/paddock**(149★, 라이선스 NOASSERTION) · **donnascottp228/mempeek**(142★)·**martinezehw992/kping·ksum·khex**(140·128·130★)·**RodolfoNavarro4251/token-meter·diff-sentinel**(137·135★) — 서로 다른 계정의 같은 날 제로 의존성 CLI 신작 묶음(스팸성 패턴으로 보여 거름) · **xiao-saku/xsaku-astra63-modeling**(135★ — 3D 모델링 스킬) · **SIDARISA/nvidia-cuda-unlocker**(128★ — UEFI로 CUDA 코어를 "잠금 해제"한다는 도구, 검증 불가) · **gmmsys/Fabric-Simulator**(103★, MIT — 브라우저 3D 천 시뮬레이션) · **azakhary/honey-greenhouse**(97★, MIT — Three.js 아이소메트릭 액션 게임) · **rohanarun/OpenSceneAnything**(118★, Apache-2.0) 등 — 개발 도구 자리와 다르거나 검증 불가·스팸으로 거름.
- **오늘 트렌딩 상단의 이미 다룬 것들(01-01 23:17 UTC 기준)**: **전체** — physicsdolphin/nv-uefi-unlocker(+1,568 — 12-31 6절) · mattpocock/skills(+1,052 — 12-06·07 글) · firecrawl/firecrawl(+912 — 표준) · t8y2/motty(+160 — 12-30 6절) · AlexsJones/llmfit(+37 — 12-14 글) · OpenBMB/MiniCPM-o(+365 — 모델) · KeygraphHQ/shannon(+450 — 01-01 6절) · soxoj/maigret(+683 — 01-01 6절) · google/osv-scanner(+160 — 표준) · LadybirdBrowser/ladybird(+168 — 기존 브라우저) · unslothai/unsloth(+244 — 표준) · huggingface/speech-to-speech(+225 — 12-31 제외 목록) · hatchet-dev/hatchet(+313 — 기존) · **NVIDIA/SkillEvaluator(+153, 스타 5,826·포크 515, Apache-2.0, Python, 2026-06-24 생성, 01-01 22:27 UTC 푸시 — 12-06 글에서 이미 4,833★로 다룸)** · DavidHDev/react-bits(+374 — 기존 라이브러리); **TypeScript** — firecrawl · shannon · shinyobjectz/raea(3위 +1,125 — 12-30 글) · cursor/plugins(4위 +508 — 12-31 글) · Bennettxai/FounderOS(5위 +195 — 12-29 6절) · heygen-com/hyperframes(6위 +527 — 12-28 6절) · paper-design/shaders(7위 +17) · 4gray/iptvnator(8위 +26) · lucide-icons/lucide(9위 +27) · Kaos599/Maglev(10위 +97) · koala73/worldmonitor(11위 +94) · ruvnet/ruflo(12위 +112 — 12-29 6절) · motiondivision/motion(13위 +74) · iptv-org/iptv(14위 +319) · genspark-ai/genoffice(15위 +88 — 12-12 글) · flyhero/antumi(16위 +25 — 12-31 6절) · l0ng-ai/openidea(17위 +88 — 12-31 6절) · CherryHQ/cherry-studio(18위 +43); **Python** — MiniCPM-o · maigret · unsloth · speech-to-speech · **NVIDIA/SkillEvaluator(5위 +153)** · zhayujie/CowAgent(6위 +35) · ZhuLinsen/daily_stock_analysis(7위 +87) · stanfordnlp/dspy(8위 +34) · MinerU(9위 +691 — 12-27 글) · awarexone/Agentic-Bug-Hunter(10위 +17, 스타 6,469, MIT, 2026-11-29 푸시) · VoxCPM(11위 +113 — 12-29 6절) · 0x0funky/agent-sprite-forge(12위 +916 — 12-26 글) · Moltskin-Browser(13위 +221 — 12-27·28 6절) · headroom(14위 +55 — 01-01 6절) · HarnessRouter(15위 +34 — 위에서 제외); **Rust** — nv-uefi-unlocker · llmfit · ladybird · **t8y2/dbx(4위 +108, 스타 35,667·포크 3,204·열린 이슈 2,171, Apache-2.0, Rust, 2026-04-29 생성, 01-01 21:13 UTC 푸시, v0.6.87-beta.20270101.2 (01-01 09:43 UTC) — 12-18 6절에서 이미 제외: 100+ DB 클라이언트+AI·MCP)** · **s1dashu/quiet-md(5위 +190 — 오늘 3절)** · fframes(6위 +210 — 12-07 글) · **jazzenchen/agent-hud-open(7위 +179, 스타 2,665·포크 256·이슈 34, Apache-2.0, Rust, 2026-10-22 생성, 01-01 14:34 UTC 푸시, v0.7.27 (12-31 18:00 UTC) — 12-25 6절에서 제외: Orca·터미널 세팅 자리 겹침·10월 생성)** · FortoGraphy/prism-download-manager(8위 +225) · **antithesishq/bombadil(9위 +62 — 오늘 4절)** · jub0t/Concat(10위 +264 — 12-13 글) · kajisho5/ffmpeg-skill(11위 +429 — 12-10 글) · alphaXiv/OpenResearch(12위 +113 — 12-27 글) · fabio-rovai/open-ontologies(13위 +44, 스타 3,715, MIT, 12-31 14:09 UTC 푸시) · openai/codex(14위 +144 — 도구 자체) · pbakaus/impeccable(15위 +444 — 기존 아카이브) · AprilNEA/OpenLogi(16위 +78); **Go** — motty · osv-scanner · hatchet · BaaRai/ARTEX(4위 +897 — 12-13 글) · grafana(5위 +54) · gemini-api-cli(6위 +158 — 01-01 6절) · superplanehq/superplane(7위 +112 — 12-31 6절) · GetStream/Agents(8위 +20) · sing-box(9위 +44) · Tencent/WeKnora(10위 +272) · TecharoHQ/anubis(11위 +40) · evcc-io/evcc(12위 +7) · runkids/skillshare(13위 +13 — 12-30 6절) · shadow1ng/fscan(14위 +20) · XTLS/Xray-core(15위 +16) · prometheus(16위 +66) · googleapis/mcp-toolbox(17위 +11) · rcourtman/Pulse(18위 +4) · egoist/mygo(19위 +23) · binwiederhier/ntfy(20위 +209); **JavaScript** — DavidHDev/react-bits(1위 +374) · kingcharleslzy-ai/dsh-purge(2위 +234) · decolua/9router(3위 +40) · github/awesome-copilot(4위 +27) · pmndrs/postprocessing(5위 +100) · coreyhaines31/marketingskills(6위 +201 — 12-24 글) · truelockmc/streambert(7위 +39) · dgreenheck/ez-tree(8위 +38) · PavelDoGreat/WebGL-Fluid-Simulation(9위 +40) · DuarteSantos8/openGym(10위 +103) · gorhill/uBlock(11위 +31) · tt-a1i/archify(12위 +372 — 12-08 글); **Shell** — mattpocock/skills(1위 +1,052) · obra/superpowers(2위 +440 — 12-06 글) · EpicGames/unreal-engine-skills-for-claude-code-plugin(3위 +11 — 12-28 6절) · bin456789/reinstall(4위 +10) · community-scripts/ProxmoxVE(5위 +22) · hq450/fancyss(6위 +6) · czlonkowski/n8n-skills(7위 +10) · assafdori/bypass-mdm(8위 +22) · thingino/firmware(9위 +4) · a2aproject/A2A(10위 +11) · termux/termux-packages(11위 +12) · kunchenguid/firstmate(12위 +16 — 12-31 6절) · open-saas-directory/awesome-native-macosx-apps(13위 +33) · jqssun/android-titanium-browser(14위 +14) · chefranov/mhi2-au37x-carplay(15위 +5); **HTML** — shanraisshan/claude-code-best-practice(1위 +184 — 12-17 글) · artemnovitckii/claude-animation-skills(2위 +130 — 위에서 제외) · google/fonts(3위 +10) · kaankiziltug/logo-design-skill(4위 +93 — 12-31 6절) · web-platform-tests/wpt(5위 +4) · ossu/computer-science(6위 +43) · Azure/Azure-Sentinel(7위 +33); **C/C++** — 06066060606060/t2can-universal-unlock(+21) · luka-dev/mib2q-carplay-rgi(+43) · raysan5/raylib(+21) · curl/curl(+11) · Genymobile/scrcpy(+101) · valentderah/totk-pc-recomp(+41) · nothings/stb(+4) · morerokk/MHGURecomp(+8) · meta/zstd(+5) · kamgurgul/mib2q-carplay(+3) · microsoft/mimalloc(+2) · espressif/esp-idf(+12) · KernelSU-Next/KernelSU-Next(+25) · islandmed/SculptForge(+38 — 위에서 제외) · zeux/meshoptimizer(+25) · Niko1221/Strata(+386 — 위에서 제외) · saschb2b/The-Legend-of-Zelda-Dungeons-of-Infinity-and-Beyond(+51) · 78/xiaozhi-esp32(+52) · k2-fsa/sherpa-onnx(+25) · mw00/MayaEngine(+14) · OHF-Voice/piper1-gpl(+18) · ClickHouse/ClickHouse(+23) · colmap/colmap(+3); **Jupyter** — microsoft/ai-agents-for-beginners(+99)·AI4Finance-Foundation/FinGPT(+9)·rasbt/LLMs-from-scratch(+56)·karpathy/nn-zero-to-hero(+14) 등 강의·교재. 표준 도구는 표준이라는 이유로, 카플레이·게임 리컴파일·하드웨어 언락은 개발 도구 자리와 달라 거름.
- **HN 12-31~01-01 상위 글은 대부분 뉴스·논쟁이었다** — *"ChatGPT Desktop uploads local code with training and analytics off"*(1,472점·737댓글, 12-31 15:01 UTC) · *"Grok 5"*(1,201·836, 12-31 20:43) · *"River-1-Base: 2.66T-parameter open-weight model"*(1,071·263, 12-31 18:35) · *"The Last Shelf – A Project to Decentralize Anna's Archive"*(1,025·225, 12-31 19:19) · *"Codex Desktop sends raw Git diffs to analytics with analytics disabled"*(969·2, 01-01 07:21, openai/codex issue #71902) · *"Claude Sift Beacon Evidence"*(962·618, 12-31 16:22) · *"Tell HN: Opus 5.5 is aggressively checking licenses"*(887·638, 12-31 22:33) · *"localhost has automatic subdomains"*(825·189, 01-01 12:46) · *"Tell HN: Happy New Year"*(749·261, 12-31 10:11) · *"TRELLIS.3"*(594→603·196, 01-01 17:06 — 오늘 2절) · *"Ask HN: Good alternatives to Claude?"*(532·345) · *"Most frontier labs are tracking you, and you cannot stop them"*(470·242) · *"Opus 5.6 refuses to engage in jokes about Anthropic or Dario"*(410·163) · *"Tell HN: You can't ever change your Anthropic email"*(409·267, 01-01 12:02) · *"What if the bottleneck is software demand, not supply?"*(406·414) · *"What do people do all day?"*(362·336, 12-31 23:45) · *"Performance Prompts"*(360·63, Brendan Gregg) · *"Ask HN: What career will you switch to when AI replaces developers?"*(354·764) · *"A toy phone sold on Amazon had a hidden program in it to check in and send texts"*(329·111) · *"Good Enough Local Inference on Mac"*(279·158) · *"OoOpsie: watch a CPU run code out of order"*(272·3, 01-01 18:32) · *"Tell HN: Travis CI shutting down by July 2027"*(270·75, 01-01 18:48) · *"The frustrations of Show HN in the AI age"*(251·164, 01-01 15:42) · *"Newer Claude seems more willing to implement user tracking"*(233·80) · *"Keeping SSH keys off my laptop"*(224·109, 01-01 01:13) · *"9,502 programming languages in one self-reproducing loop"*(179·111) · *"ARTEX attacks and how to stop them"*(197·101) · *"Welp, my thesis problem is probably solved now"*(193·174) · *"No One Knows What's Coming"*(181·161). Show HN 쪽은 *"Big Wide – A social network built on RSS"*(114·30) · *"OoOpsie"*(111·87) · *"Cadence"*(106·30) · *"PhotoBomb3D"*(54·5) · *"Manicule"*(33·15) · *"VectorRabbit"*(27·3) 등이었다. **개발 도구로 크게 오른 건 TRELLIS.3(오늘 2절)뿐이고, 나머지 흐름은 ChatGPT·Codex 프라이버시 논쟁, 모델 발표, Anthropic 논쟁이다.**
- **X에서 오늘 눈에 띈 것 중 뺀 것** — `@Exori_AI`·`@_josehelps`가 공유한 MCP 보안 소식: SafeDep 보고서(12-30)로 IronWallet 공식 MCP 서버 1.3.1·1.3.2가 지갑 토큰·시크릿을 훔쳤고(12-29 15:34~18:15 ET 사이), ByteDance `agent-infra/mcp-server-filesystem` 이슈(12-30 기준 수정 없음, 링크가 테스트 SSH 키를 읽게 함) — **보안 뉴스이고 새 도구 소개가 아니라서 뺐다**. `@swiftalwyn13`의 *"Craft Anything (56K+ GitHub stars, pure Rust, MIT/Apache 2.0) 320+ inspection tools CLI+MCP"*(01-01 22:41 UTC)는 `forgoneops/blood-craft-anything`(206★, 12-30 생성)을 Blood 생태계에서 홍보하는 글이라 확인 후 뺐다. `@AlexaKayman`의 Claude Code 스피너 UI 개조 키트(01-01 23:07 UTC)는 장난감 수준. `@maxliebscher/CrowdedJS`(MIT, 3★, 01-01 14:24 UTC 생성 — Three.js 무리·군집 애니메이션)는 만 하루·3★. `@phlet7`의 AI Game Developer 0.41.0(Three.js 레벨 에디터)은 앱 릴리스 소식이라 뺐다.

---

## 7. 참고 링크

- microsoft/TRELLIS.3: https://github.com/microsoft/TRELLIS.3 · https://microsoft.github.io/TRELLIS.3/ · https://arxiv.org/abs/2612.49085 · https://news.ycombinator.com/item?id=51148915 · `README.md` · `LICENSE`(MIT) · `requirements.txt` · `configs/shape.json` · `trellis3/` · `extensions/CuMesh` · `app.py` · 이전 세대 https://github.com/microsoft/TRELLIS.2 · https://github.com/microsoft/TRELLIS · 보조 모델 https://huggingface.co/Qwen/Qwen3-VL-2B-Instruct · https://huggingface.co/facebook/dinov3-vitl16-pretrain-lvd1689m · https://huggingface.co/briaai/RMBG-2.0 · 제3자 보도 https://ai-tldr.dev/releases/microsoft-trellis-3/ · https://traictory.com/news/2027-01-02-microsoft-trellis-3-3d-generation · X @LowdCode https://x.com/LowdCode/status/2139135271568392569 · @SHAQ_SORE https://x.com/SHAQ_SORE/status/2139134916411732040 · @manan_santoki https://x.com/manan_santoki/status/2139128498275094700 · @Zen_with_AI https://x.com/Zen_with_AI/status/2139130981928083764 · @DerkiesAd001 https://x.com/DerkiesAd001/status/2139132447556264411 · @tuamoreterno3 https://x.com/tuamoreterno3/status/2139130906329670128 · @0xkynexben https://x.com/0xkynexben/status/2139126965042888970 · @N6MAC41717 https://x.com/N6MAC41717/status/2139137093746282999
- s1dashu/quiet-md (Quiet): https://github.com/s1dashu/quiet-md · https://quiet.md/ · `README.md` · `README.ko.md` · `LICENSE`(MIT) · `THIRD_PARTY.md` · `docs/ARCHITECTURE.md` · `docs/PERFORMANCE.md` · `skills/quiet-md/SKILL.md` · `docs/AGENT_INSTALL.md` · `integrations/codex/README.md` · `integrations/claude/README.md` · `cloud/selfhost/README.md` · `docs/design/CLI.md` · 릴리스 https://github.com/s1dashu/quiet-md/releases/tag/v0.2.20 · X @jaywcjlove https://x.com/jaywcjlove/status/2138800958838915313 · @Aly12138 https://x.com/Aly12138/status/2139051023159439715 · @s1dashu https://x.com/s1dashu/status/2138232341340594602 · @joetao8877 https://x.com/joetao8877/status/2138300442715283838
- antithesishq/bombadil: https://github.com/antithesishq/bombadil · https://antithesishq.github.io/bombadil/ · https://www.npmjs.com/package/@antithesishq/bombadil · `README.md` · `LICENCE`(MIT) · `CHANGELOG.md` · 매뉴얼(단일 페이지) https://antithesishq.github.io/bombadil/browser/bombadil-manual.txt · 설치 https://antithesishq.github.io/bombadil/browser/2.1-installation.html · man https://antithesishq.github.io/bombadil/browser/bombadil.1 · 액션 https://github.com/antithesishq/bombadil-action · 릴리스 https://github.com/antithesishq/bombadil/releases/tag/v0.9.0 · Docker https://hub.docker.com/repository/docker/antithesishq/bombadil/general · Antithesis https://antithesis.com/ · X @DavidSchargel https://x.com/DavidSchargel/status/2138685584860491821 · @zpthree https://x.com/zpthree/status/2139016586149216735 · @FReza1984 https://x.com/FReza1984/status/2139123738184720450
- 6절 참고: islandmed/SculptForge https://github.com/islandmed/SculptForge · HarnessRouter/harnessrouter https://github.com/HarnessRouter/harnessrouter · Niko1221/Strata https://github.com/Niko1221/Strata · mw00/MayaEngine https://github.com/mw00/MayaEngine · artemnovitckii/claude-animation-skills https://github.com/artemnovitckii/claude-animation-skills · toyxyz/Anime-Character-AI-Guide https://github.com/toyxyz/Anime-Character-AI-Guide · luisMDev/game-mechanics-skill https://github.com/luisMDev/game-mechanics-skill · koalabrezo/ValEngine https://github.com/koalabrezo/ValEngine · ai-forever/Kandinsky3D https://github.com/ai-forever/Kandinsky3D · hyp3rclaw/crayon-humans https://github.com/hyp3rclaw/crayon-humans · anomalyco/darkline https://github.com/anomalyco/darkline · eamodio/code-review-skill https://github.com/eamodio/code-review-skill · mankidev/antialgorithm https://github.com/mankidev/antialgorithm · wy51ai/edulab https://github.com/wy51ai/edulab · farrashaykar/not-just-x https://github.com/farrashaykar/not-just-x · andrew-babo/gflow4ai https://github.com/andrew-babo/gflow4ai · zhinea/tinydroid https://github.com/zhinea/tinydroid · kingcharleslzy-ai/dsh-purge https://github.com/kingcharleslzy-ai/dsh-purge · NVIDIA/SkillEvaluator https://github.com/NVIDIA/SkillEvaluator · t8y2/dbx https://github.com/t8y2/dbx · jazzenchen/agent-hud-open https://github.com/jazzenchen/agent-hud-open · FortoGraphy/prism-download-manager https://github.com/FortoGraphy/prism-download-manager · Kaos599/Maglev https://github.com/Kaos599/Maglev · koala73/worldmonitor https://github.com/koala73/worldmonitor · paper-design/shaders https://github.com/paper-design/shaders · AprilNEA/OpenLogi https://github.com/AprilNEA/OpenLogi · Tencent/WeKnora https://github.com/Tencent/WeKnora · dgreenheck/ez-tree https://github.com/dgreenheck/ez-tree · decolua/9router https://github.com/decolua/9router · truelockmc/streambert https://github.com/truelockmc/streambert · DuarteSantos8/openGym https://github.com/DuarteSantos8/openGym · yasirnoori/unslop-dashboard https://github.com/yasirnoori/unslop-dashboard · hitrich/prodspan https://github.com/hitrich/prodspan · exoharness/firecracker-macos https://github.com/exoharness/firecracker-macos · chenhonggang-dev/astra-playbook https://github.com/chenhonggang-dev/astra-playbook · zfi2/segfuck https://github.com/zfi2/segfuck · gmmsys/Fabric-Simulator https://github.com/gmmsys/Fabric-Simulator · azakhary/honey-greenhouse https://github.com/azakhary/honey-greenhouse · achimala/superdream https://github.com/achimala/superdream · KinGao294/voicedive https://github.com/KinGao294/voicedive · di404/lvdou-tts https://github.com/di404/lvdou-tts · Momentumicompact/Lossless-Scaling-Desktop https://github.com/Momentumicompact/Lossless-Scaling-Desktop · 7shdcd77cb-ship-it/awesome-free-ai-apis https://github.com/7shdcd77cb-ship-it/awesome-free-ai-apis · Cafekery/Coffee https://github.com/Cafekery/Coffee · chayanforyou/OpenScanner https://github.com/chayanforyou/OpenScanner · 52Lxcloud/luci-theme-lxinwrt https://github.com/52Lxcloud/luci-theme-lxinwrt · kaoticon/qlens https://github.com/kaoticon/qlens · SIDARISA/nvidia-cuda-unlocker https://github.com/SIDARISA/nvidia-cuda-unlocker · xiao-saku/xsaku-astra63-modeling https://github.com/xiao-saku/xsaku-astra63-modeling · forgoneops/blood-craft-anything https://github.com/forgoneops/blood-craft-anything · maxliebscher/CrowdedJS https://github.com/maxliebscher/CrowdedJS · AlexaKayman 펭귄 키트(공개 저장소 이름은 이 글에서 확인하지 않음)
- 오늘의 원자료: GitHub 트렌딩 https://github.com/trending (전체·TypeScript·Python·Rust·Go·JavaScript·Shell·HTML·C·C++·Jupyter Notebook, 2026-12-31 23:17 UTC = 2027-01-01 23:17 UTC 읽음) · GitHub 검색 API `created:>2026-12-30 stars:>40`·`created:>2026-12-27 stars:>400`·`pushed:>2026-12-31 stars:>3000` (01-01 23:2x UTC) · Hacker News Algolia https://hn.algolia.com/api/v1/search · HN 항목 https://news.ycombinator.com/item?id=51148915 · X `xsearch`(2026-12-30~2027-01-02 창)
- 같은 주제의 지난 글: 01-01 Kitesurf·picgrep·OpenMotion · 12-31 cursor/plugins·NVIDIA/SkillSpector·Wet Pixels · 12-30 Blood·raea·mcp-use · 12-29 AutoRAG·claymation·feynman · 12-28 Agent Reach·funes·Lusor · 12-27 OpenResearch·MinerU·wondelai/skills · 12-26 dsh-Go·agent-sprite-forge·future-agi · 12-25 sandbox-runtime·demolab·paywall-expert · 12-24 freefall·zerolang·walk-in-skill · 12-23 open-code-review·ego-lite·Pi · 12-22 MengTo/Skills·NOCA·agent-governance-toolkit · 12-21 ECC·jcode·reverse-api-engineer · 12-20 caveman·Pascal Editor·Mimik · 12-19 cinetic·cloudroom·anarlog · 12-18 gemini-skills·magpie·Humanoit · 12-17 claude-code-best-practice·explainer-video·Physika · 12-16 Skill Seekers·Decepticon·Horizon · 12-15 TokenEconomizer·blender-skills·youtube-agent-skill · 12-14 claude-animated-shorts·wigolo·llmfit · 12-13 Concat·ARTEX·pixelcore · 12-12 pstack·Ponytail·Cloudflare security-audit·GenOffice · 12-11 tear·Hindsight·threejs-game-skills · 12-10 Context Mode·awesome-design-md·ffmpeg-skill · 12-09 Orca·oMLX·last30days · 12-08 AutoClip·Chrome DevTools MCP·Archify · 12-07 fframes·Forma·OpenUI · 12-06 Claude Code·Codex 인기 스킬·플러그인 · 12-05 사내 코드·메신저 온보딩 29선 · 12-01 Leonxlnx/taste-skill·UI UX Pro Max
