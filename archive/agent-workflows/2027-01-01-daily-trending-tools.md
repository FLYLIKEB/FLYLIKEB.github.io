---
image: "https://flylikeb.github.io/archive/assets/covers/agent-workflows.webp"
title: "브라우저는 Workers 안에서 돌고 · 사진은 ripgrep처럼 찾고 · 모션그래픽은 에이전트가 짓는다 — Kitesurf · picgrep · OpenMotion (2027-01-01)"
archive_category: agent-workflows
date: 2027-01-01
summary: "Cloudflare가 Workers 위에만 올린 에이전트용 브라우저 엔진 cloudflare/kitesurf(Apache-2.0, TypeScript·Rust→WASM, 스타 3,376·포크 213·열린 이슈 63, 2026-09-30 저장소 생성·11-12~13 Apache-2.0 오픈소스, 오늘 GitHub TypeScript 트렌딩 12번째 +172, 최근 커밋 12-30 15:48 UTC e743efc — Chrome 없이 HTML 파싱·CSS·페이지 JS·스크린샷, CDP로 Puppeteer·Playwright 연결, Docker 이미지 ghcr.io/cloudflare/kitesurf linux/amd64·arm64·유휴 ~350 MiB·페이지 후 ~550 MiB, 로컬 pnpm run dev 127.0.0.1:8787, Cloudflare 배포는 Dynamic Workers 때문에 Workers Paid 플랜 필요, 엔진에 인증 없음·로컬 workerd는 강화 샌드박스 아님·workers.dev URL 기본 공개, Blitz·Stylo·Boa·Linebender·Krilla 위에 빌드, 12-04 체인지로그 WPT 1,574,685/1,739,334 통과 주장 — 8월 공개·11월 오픈소스였고 12-29~31 X 게시물과 트렌딩으로 다시 떠올랐다), 12-29 18:36 UTC 만들어져 이틀 만에 릴리스 10개(v0.1.0→v0.3.4)를 낸 이미지용 ripgrep sunmodza/picgrep(MIT, Rust, 스타 299·포크 9·열린 이슈 1, 12-31 09:46 UTC 커밋 9d15c8a, 12-31 07:55 UTC Show HN 201점·39댓글, 12-31 X 게시물 6건+ — `picgrep -r` 물체 수·위치·제외·OCR 정규식·CLIP·중복 검색, 100% 로컬·읽기 전용·텔레메트리 없음 주장, ONNX Runtime 1.20.1 동봉·35개 모델 팩·11개 번들·MCP 도구 9개·에이전트 스킬, 자체 벤치 AgenticBench-V1 F1 0.953·토큰 3.2배 절감 주장, 일부 팩 AGPL-3.0·비상업 라이선스, 작성자 1인·커밋 72개·claude 공동 커밋 7개, curl|sh 설치), Claude Motion·CapCut의 오픈소스 대안을 표방하는 에이전트 영상 스튜디오 nexu-io/openmotion(Apache-2.0, TypeScript, 스타 21,872·포크 2,207·열린 이슈 180, 2026-05-11 생성·최신 릴리스 v0.2.1 11-21·최근 커밋 12-29 02:40 UTC 7390abc, 오늘 TypeScript 트렌딩 10번째 +105, 12-31 X 게시물 다수·12-29 게시물 21.4k — 참조 영상→Motion.md로 샷·전환·타이밍 분해→HTML 장면 재구성→Studio 타임라인 편집→Chromium·FFmpeg MP4 렌더, 300+ Motion.md 가이드·로컬 에이전트 22종·Cloud MCP OAuth 2.1·npx skills add nexu-io/openmotion·BYOK(fal.ai·Atlas Cloud 등), 소스 실행은 Node.js 26.11.1·Chrome/Chromium·FFmpeg/FFprobe 필요(package.json engines는 >=22.18.0)·저장소 ~1 GB·기본 경로는 OpenDesign Cloud·부모 저장소 nexu-io/open-design 114,256★) — 2027-01-01 08:19~08:33 KST에 저장소·라이선스·스타·트렌딩·릴리스·커밋·README·HN·X를 직접 확인했다. xsearch는 여러 질의에서 정상 동작했고 한 번 묶음 호출이 60초 제한에 걸렸다. KeygraphHQ/shannon·headroomlabs-ai/headroom·google-gemini/gemini-api-cli·anomalyco/bleed·s-kris/transfuse·matt-quant-heads-io/spool·colombo-77/Trapman 등은 6절에 근거와 뺀 이유를 적었다."
tags: ["cloudflare/kitesurf", "Kitesurf", "Cloudflare Workers", "브라우저 엔진", "CDP", "Chrome DevTools Protocol", "Puppeteer", "Playwright", "Dynamic Workers", "workerd", "Blitz", "Stylo", "Boa", "Apache-2.0", "sunmodza/picgrep", "picgrep", "ripgrep", "이미지 검색", "OCR", "CLIP", "ONNX", "MCP", "에이전트 스킬", "Claude Code", "Codex", "Gemini CLI", "Rust", "MIT", "nexu-io/openmotion", "OpenMotion", "Claude Motion", "CapCut", "Motion.md", "모션그래픽", "HTML 영상", "FFmpeg", "HyperFrames", "OpenDesign", "BYOK", "에이전트 영상", "TypeScript", "KeygraphHQ/shannon", "headroomlabs-ai/headroom", "google-gemini/gemini-api-cli", "anomalyco/bleed", "s-kris/transfuse", "spool", "Trapman", "cancut", "unslop-dashboard", "prodspan", "bloodstat", "bloodlathe"]
---

# 브라우저는 Workers 안에서 돌고 · 사진은 ripgrep처럼 찾고 · 모션그래픽은 에이전트가 짓는다 — Kitesurf · picgrep · OpenMotion (2027-01-01)

- **무엇을 정리했나**: 2026-12-31(UTC)~2027-01-01(KST) 사이 GitHub 트렌딩·X·Hacker News에서 새로 당겨진 것 중 성격이 겹치지 않는 셋을 골랐다. (1) **Cloudflare가 Workers 위에만 올린 에이전트용 브라우저 엔진 `cloudflare/kitesurf`** — 오늘 GitHub TypeScript 트렌딩 12번째(+172, 스타 3,376)이고 12-29~31 X 게시물이 이어졌다. 다만 **8월에 공개되고 11-12~13에 Apache-2.0으로 오픈소스된 프로젝트가 오늘 다시 떠오른 것**이라, '오늘 처음 나왔다'고 적지 않는다. (2) **12-29 18:36 UTC 만들어져 이틀 만에 릴리스 10개(v0.1.0→v0.3.4)를 낸 이미지용 ripgrep `sunmodza/picgrep`** — 12-31 07:55 UTC Show HN 201점·39댓글, 같은 날 X 게시물 6건+, 스타 299. (3) **Claude Motion·CapCut의 오픈소스 대안을 표방하는 에이전트 영상 스튜디오 `nexu-io/openmotion`** — 오늘 TypeScript 트렌딩 10번째(+105, 스타 21,872)이고 12-31 X 게시물이 중국어·일본어·영어로 몰렸다. 자리는 서로 겹치지 않는다(에이전트용 브라우저 / 로컬 이미지 검색 CLI·스킬·MCP / 에이전트 영상 제작).
- **확인 시각**: 2027-01-01 08:19~08:33 (KST) = 2026-12-31 23:19~23:33 (UTC). 스타·포크·워처·열린 이슈·라이선스·생성일·최근 푸시·릴리스·커밋·기여자·저장소 크기·주 언어·토픽은 **08:32 KST(23:32 UTC) `gh api` 스냅샷**이고, 트렌딩 순위·'+오늘' 증가분은 **08:19~08:20 KST(23:19~23:20 UTC) `github.com/trending`**의 전체·TypeScript·Python·Rust·Go·JavaScript·Shell·HTML·C·C++·Jupyter Notebook 일간 목록에서 읽었다. HN 수치는 Algolia API(08:2x KST), X 게시물은 `xsearch`(2026-12-29~2027-01-01 창), 릴리스·커밋·README·LICENSE·`package.json`은 `gh api`로 직접 열었다. Cloudflare 블로그·체인지로그·InfoQ·Anthropic 도움말은 `web_search`/`web_fetch`로 확인했다.
- **표기**: **저장소 주장**은 README·문서·릴리스 노트에 적힌 값(벤치마크 포함), **제3자**는 다른 사람이 쓴 X 게시물·HN·기사의 값, **직접 확인**은 이 글에서 API·저장소 파일·라이브 페이지로 확인한 값이다. 벤치마크 수치는 전부 만든 쪽이 밝힌 값이며 이 글에서 재현하지 않았다.
- **X 검색은 이번 실행에서 정상 동작했다** — `xsearch`를 2026-12-29~2027-01-01 창으로 7번 조회해 모두 ok를 받았고 403·service_down이 없었다. 다만 시도 하나(질의 4개를 묶은 셸 호출)는 60초 제한에 걸려 끊겼고, 같은 질의를 따로 보낸 호출은 정상 응답했다. X 검색은 인기순·전수 수집이 아니라 **키워드 검색 결과**다.
- **중복 제외**: 이미 다룬 것은 뺐다 — 오늘 트렌딩에 다시 올라온 **0x0funky/agent-sprite-forge**(전체 1위 +1,251 — 12-26 글)·**mattpocock/skills**(전체 2위 +1,482 — 12-06·07 글)·**opendatalab/MinerU**(전체 4위 +971 — 12-27 글)·**firecrawl/firecrawl**(전체 6위 +1,192 — 표준)·**shinyobjectz/raea**(전체 7위 +430 — 12-30 글)·**bytedance/deer-flow**(전체 9위 +403 — 12-30 6절)·**physicsdolphin/nv-uefi-unlocker**(전체 10위 +1,777 — 12-31 6절)·**cursor/plugins**(TS 5위 +2,121 — 12-31 글)·**Bennettxai/FounderOS**(TS 4위 +217 — 12-29 6절)·**l0ng-ai/openidea**(TS 8위 +219 — 12-31 6절)·**ruvnet/ruflo**(TS 13위 +134 — 12-29 6절)·**morluto/rea**(TS 15위 +1,408 — 12-28 6절)·**BitterSecurity/Decepticon**(Python 1위 +1,524 — 12-16 글)·**yushui2022/Moltskin-Browser**(+586 — 12-27·28 6절)·**NousResearch/hermes-agent**(+676 — 제외 이력)·**OpenBMB/VoxCPM**(+767 — 12-29 6절)·**pbakaus/impeccable**(Rust 3위 +980 — 기존 아카이브)·**longbridge/nsh**(+96 — 12-31 6절)·**jub0t/Concat**(+425 — 12-13 글)·**thtbee/nectarlink**(+128 — 12-31 6절)·**dmtrKovalenko/fframes**(+220 — 12-07 글)·**BaaRai/ARTEX**(Go 2위 +1,354 — 12-13 글)·**runkids/skillshare**(+24 — 12-30 6절)·**t8y2/motty**(+304 — 12-30 6절)·**multica-ai/multica**(+156 — 12-25 6절)·**cloudflare/security-audit-skill**(JS 1위 +202 — 12-12 글)·**coreyhaines31/marketingskills**(+717 — 12-24 글)·**HeyPuter/everything**(+515 — 12-28 6절)·**Leonxlnx/taste-skill**(+520 — 12-01 글)·**citrolabs/ego-lite**(+178 — 12-23 글)·**Donchitos/Claude-Code-Game-Studios**(+131 — 12-26 6절)·**obra/superpowers**(Shell 2위 +662 — 12-06 글)·**wondelai/skills**(12-27 글)·**kaankiziltug/logo-design-skill**(+113 — 12-31 6절)·**cathrynlavery/diagram-design**(+144 — 12-28 6절)·**mvanhorn/last30days-skill**(+200 — 12-09 글 `last30days`) 같은 것. **KeygraphHQ/shannon**·**headroomlabs-ai/headroom**·**google-gemini/gemini-api-cli**·**MakazhanAlpamys/Soup**·**soxoj/maigret** 등 오늘 목록의 오래된 저장소와 **anomalyco/bleed**·**s-kris/transfuse**·**matt-quant-heads-io/spool**·**colombo-77/Trapman**·**thumanggors/cancut** 등은 6절에 근거와 뺀 이유를 적었다.
- **성격**: 순위나 통계가 아니다. 24~48시간 안에 확인된 것 중 성격이 겹치지 않는 셋을 골라, "무엇을 대체하고, 어떻게 깔고, 어디서 깨지는지"만 적었다.

---

## 1. 한 줄 결론

- 셋은 서로 다른 자리에 놓인다. **Kitesurf는 '에이전트에게 브라우저를 빌려주는 엔진'이다** — Chromium 컨테이너 없이 Cloudflare Workers(V8 isolate + WebAssembly) 안에서 HTML 파싱·CSS·페이지 JavaScript·스크린샷을 처리하고, **Chrome DevTools Protocol(CDP)** 로 말하니 Puppeteer·Playwright를 그대로 붙인다. **picgrep은 '에이전트 눈앞의 사진 폴더에 grep을 거는 도구'다** — `cat{2} on sofa -dog`처럼 물체 수·위치·제외·OCR 정규식·CLIP 의미 검색을 로컬 ONNX로 돌리고, CLI·에이전트 스킬·MCP 서버로 같은 검색을 노출한다. **OpenMotion은 '참조 영상을 HTML 장면으로 다시 지어 타임라인에서 고치는 영상 스튜디오'다** — Claude Motion·CapCut의 오픈소스 대안을 표방하며, 샷 순서·전환·타이밍을 `Motion.md`로 적고 로컬 에이전트(Claude Code·Codex 등 22종)가 HTML을 쓰면 Studio에서 편집해 Chromium·FFmpeg로 MP4를 뽑는다.
- **라이선스**: 셋 다 오픈소스다. Kitesurf **Apache-2.0**(`LICENSE`, 루트), picgrep **MIT**(`LICENSE`, 루트), OpenMotion **Apache-2.0**(루트 `LICENSE`와 `studio/LICENSE` 둘 다 Apache 2.0 텍스트, 11,358바이트·10,763바이트 직접 확인). 다만 picgrep이 내려받는 **모델 팩 일부는 AGPL-3.0·비상업·Research-Only**이고(README `[COMMERCIAL-SAFE]`/`[NON-COMMERCIAL/RESTRICTED]` 표시), OpenMotion의 템플릿·미디어·폰트는 각자 라이선스를 유지한다. Kitesurf가 쓰는 Blitz·Stylo(MPL-2.0)·Boa·Linebender·Krilla도 각자 라이선스(README·NOTICE).
- **"값을 치르는 자리"가 셋 다 다르다.** Kitesurf는 **엔진은 무료** — 다만 Cloudflare에 배포해 쓰려면 페이지마다 isolate를 만드는 **Dynamic Workers가 Workers Paid 플랜**이라 유료이고, 로컬 Docker는 무료·계정 불필요다. picgrep은 **도구·기본 모델 무료** — 비용은 CPU·메모리(CLIP 1,000장에 약 263 MB, 캐시 후 18 MB — 저장소 주장)와 모델 다운로드다. OpenMotion은 **소프트웨어는 무료, 렌더도 무료** — 다만 이미지·영상·음악·TTS 생성은 **BYOK(자기 API 키)** 로 fal.ai·Atlas Cloud 등에 과금되고, 편하게 쓰는 기본 경로는 계정·OAuth가 필요한 **OpenDesign Cloud**다.
- **"오늘 뜬 것"의 근거가 셋 다 다르다.** Kitesurf는 **GitHub TS 트렌딩 12번째(+172)** 와 12-29~31 X 게시물 10건+(영어·일본어·중국어, 12-31에는 실제 스크린샷 시도 후기까지) — 다만 **신제품이 아니라 8월 공개·11월 오픈소스 저장소의 재점화**다. picgrep은 **12-31 07:55 UTC Show HN 201점·39댓글**과 같은 날 X 게시물 6건+, 생성 이틀 만의 릴리스 10개다. OpenMotion은 **TS 트렌딩 10번째(+105)** 와 12-31 X 게시물 9건+(중국어·일본어·영어) — 저장소는 5월 생성, 릴리스는 11월이 마지막이다.
- **유지보수 온도**: Kitesurf는 2026-09-30 저장소 생성(92일) · **GitHub Releases 0개**(날짜 태그 `2026.12.7`(커밋 12-17)·`once2-json`/`memory-map-3`(12-25) 등) · 최근 커밋 12-30 15:48 UTC `e743efc` · 푸시 12-31 23:15 UTC · 기여자 `BernardoPe` 519커밋·`ruifigueira` 402·`LuisDuarte1` 133·`celso` 4·`vincentkoc` 3 · 열린 이슈 63. picgrep은 2026-12-29 18:36 UTC 생성(약 2.2일) · **릴리스 10개**(v0.1.0 12-29 19:47 UTC → v0.3.4 12-31 05:56 UTC) · 최근 커밋 12-31 09:46 UTC `9d15c8a` · 기여자 `sunmodza` 72·`claude` 7·`github-actions[bot]` 6 · 열린 이슈 1. OpenMotion은 2026-05-11 생성(234일) · **릴리스 4개**(v0.1.0 11-17 → v0.2.1 11-21) · 최근 커밋 12-29 02:40 UTC `7390abc` · 기여자 `open-design-crew[bot]` 364·`luogao` 64·`Awek-015` 46·`huihui-crypto` 42·`pftom` 41 · 열린 이슈 180.

| | cloudflare/kitesurf | sunmodza/picgrep | nexu-io/openmotion |
|---|---|---|---|
| 하는 일 | Workers 위에서만 도는 에이전트용 브라우저 엔진(HTML·CSS·JS·스크린샷, CDP) | 로컬 사진 폴더를 물체 수·위치·OCR·CLIP·중복으로 검색하는 CLI + 에이전트 스킬 + MCP | 참조 영상을 Motion.md로 분해해 HTML 장면으로 다시 짓고 Studio에서 편집해 MP4로 뽑는 에이전트 영상 스튜디오 |
| 형태 | TypeScript + Rust→WASM, Bazel, pnpm, Docker 이미지, kitesurf-cli | Rust 단일 바이너리 + ONNX Runtime 1.20.1 + 모델 팩 35종 + MCP 서버 + 스킬 | TypeScript(studio 포함), Node 서비스, MCP 서버, Skill 6종, 템플릿 라이브러리, 데스크톱 앱(README) |
| 스타 (12-31 23:32 UTC) | **3,376** | **299** | **21,872** |
| 포크 / 워처 | 213 / 15 | 9 / 1 | 2,207 / 63 |
| 라이선스 | **Apache-2.0** | **MIT** (모델 팩 일부 AGPL-3.0·NC·Research-Only) | **Apache-2.0** (루트·studio 둘 다) |
| 저장소 생성 | 2026-09-30 08:51 UTC | **2026-12-29 18:36 UTC** | 2026-05-11 09:40 UTC |
| 최근 커밋 (UTC) | 2026-12-30 15:48 `e743efc` (푸시 12-31 23:15) | **2026-12-31 09:46 `9d15c8a`** | 2026-12-29 02:40 `7390abc` |
| 최신 릴리스 | 없음(GitHub Releases 0) · 태그 `2026.12.7` 등 | **v0.3.4** (12-31 05:56 UTC) · 10개 | v0.2.1 (11-21 10:30 UTC) · 4개 |
| 배포·설치 | `pnpm run dev`(127.0.0.1:8787) · `docker run … ghcr.io/cloudflare/kitesurf` · `pnpm run deploy` | `curl -fsSL https://sunmodza.github.io/picgrep/install.sh \| sh` · Homebrew·Scoop·Cargo·Docker · `npx skills add sunmodza/picgrep` · `picgrep mcp` | `npx skills add nexu-io/openmotion --skill openmotion` · Cloud MCP(OAuth 2.1) · 소스: Node.js 26.11.1 + Chrome + FFmpeg |
| 오늘 화제 | TS 트렌딩 **12 (+172)** · X 게시물 10건+ (12-29~31) · HN 신규 글은 소액 | **Show HN 201점·39댓글** (12-31 07:55 UTC) · X 게시물 6건+ (12-31) · 이틀 만에 릴리스 10개 | TS 트렌딩 **10 (+105)** · X 게시물 9건+ (12-31 중심) |
| 열린 이슈 | 63 | 1 | 180 |
| 요구 사항 | Bazelisk·Node 22+·pnpm 9.15.4 · 클라우드 배포는 Workers Paid 플랜 | macOS/Linux/Windows · 설치 시 ONNX Runtime·스타터 모델 자동 설치(끄기 가능) | 소스: Node.js 26.11.1(package.json engines >=22.18.0)·Chrome/Chromium·FFmpeg · 클라우드: 계정 |
| 한 줄 위험 | 실험적(beta)·인증 없음·로컬 workerd는 강화 샌드박스 아님·오늘 신제품 아님 | 만 2일 된 1인 저장소·자체 벤치·curl\|sh·에이전트가 모델 팩을 설치할 수 있는 MCP 도구 | 기본 경로가 클라우드·저장소 ~1 GB·MCP 이름 수가 README에서 23/18로 엇갈림·desktop-v 릴리스가 API에 안 보임 |

---

## 2. cloudflare/kitesurf — Workers 위에서만 도는 에이전트용 브라우저 엔진

**저장소**: https://github.com/cloudflare/kitesurf · **사이트**: https://kitesurf.dev/ · **블로그**: https://blog.cloudflare.com/kitesurf/ (2026-08-06) · https://blog.cloudflare.com/kitesurf-open-source/ (2026-11-13) · **분류**: agent-workflows(에이전트용 브라우저·CDP·Workers) · **라이선스**: Apache-2.0

### 2-1 무엇인가

- 저장소 설명: *"Kitesurf is an experimental browser engine that runs on Cloudflare Workers."* README 첫 줄: *"Kitesurf is an experimental browser engine that runs on Cloudflare Workers. It parses HTML, applies CSS, runs page JavaScript, and renders screenshots without Chrome or a browser container."* — **Chromium 프로세스도 컨테이너도 없이**, Cloudflare Workers 안에서 페이지를 파싱·레이아웃·페인트하고 스크린샷을 만드는 **에이전트 전용 브라우저 엔진**이다.
- **무엇을 대체하나**(README·Cloudflare 블로그 직접 확인): AI 에이전트가 웹페이지를 읽고 캡처하려고 지금까지는 머신마다 헤드리스 Chromium 컨테이너를 띄웠다. Chromium은 사람을 위해 만들어 탭·확장·동기화·60fps 스크롤에 비용을 쓰지만 에이전트에게 필요한 것은 토큰 수·컨텍스트·확장성·비용이다(블로그). Kitesurf는 그 자리를 **Workers의 V8 isolate + WebAssembly** 위의 엔진으로 바꾼다. Cloudflare 블로그(8월)에 따르면 목표는 "Chromium보다 CPU·메모리를 덜 쓰면서 Cloudflare의 글로벌 Workers 네트워크에서 필요할 때 확장"하는 것이다.
- **CDP로 말한다**(README 직접 확인): Kitesurf는 **Chrome DevTools Protocol**을 구현한다. *"Kitesurf speaks the Chrome DevTools Protocol (CDP), so you can use it with CDP clients such as Puppeteer."* README의 예시는 `puppeteer-core`의 `browserWSEndpoint: "ws://127.0.0.1:8787/devtools/browser"`와 Playwright의 `chromium.connectOverCDP("ws://127.0.0.1:8787/devtools/browser")`다. HTTP 디스커버리는 `http://127.0.0.1:8787/json/version`. Chrome DevTools 프런트엔드로 페이지를 열어 볼 수도 있고, `chrome://inspect`에 `127.0.0.1:8787`을 등록하는 방법도 README에 적혀 있다.
- **안쪽**(README "Technology stack" 직접 확인): Rust 프로젝트들을 WebAssembly로 컴파일해 얹는다 — **Blitz**(DioxusLabs, HTML 파싱·DOM·레이아웃·페인팅, `MIT OR Apache-2.0`), **Stylo**(Servo, CSS 파싱·캐스케이드·계산 스타일, `MPL-2.0`), **Boa**(Workers에서 JS를 못 돌리는 마지막 수단으로 WASM 안에서 페이지 JS 실행, `Unlicense OR MIT`), Linebender의 **Parley·Vello·Kurbo·Peniko**(텍스트 레이아웃·2D 그래픽, `Apache-2.0 OR MIT`), **Krilla**(PDF 출력, `MIT OR Apache-2.0`). 저장소에는 Rust 패치 시리즈(`scripts/patches/`)가 들어 있고 Bazel이 직접 적용한다.
- **구성**(README "Packages" 직접 확인): `engine`(Cloudflare Worker + CDP 서버) · `page-script`(페이지 DOM·JS 런타임) · `page-renderer`(기록된 페이지 씬 렌더러) · `dom-shim`(페이지 워커 안의 DOM API) · `core`(Rust 레이아웃·페인트·JS 엔진) · `renderer-core`(Rust 씬 래스터라이저) · `scene-host-wasm`(터미널 클라이언트용 로컬 래스터라이저) · `kitesurf-cli`(터미널 클라이언트). 블로그(11월)는 세 덩어리로 정리한다 — Engine(세션·연결), PageScript(페이지·JS), PageRenderer(그리기).
- **오늘의 맥락 — 신제품이 아니다.** Cloudflare 블로그는 **2026-08-06** *"Introducing Kitesurf: The agent-first browser that runs in V8 isolates on Cloudflare Workers"*로 처음 소개했고(HN 8-07 221점·63댓글), **2026-11-12 체인지로그·11-13 블로그**로 Apache-2.0 오픈소스를 알렸다(HN 11-13·11-14·11-16 소액, InfoQ 12-02 기사). 저장소는 그보다 앞선 2026-09-30에 만들어졌다. 오늘의 계기는 **12-29~31 X 게시물**(12-30 `@CatKingAC`·`@chessxyz`·`@shimesaba_type0` 요약, 12-31 `@peri_scope_ai`의 스크린샷 시도 후기 등)과 **12-31 GitHub TypeScript 트렌딩 12번째(+172)** 다. 즉 '8월 발표·11월 오픈소스를 12월 말에 다시 읽는' 흐름이고, 새 커밋은 12-30 15:48 UTC `e743efc`(page-script: let the custom elements ES5 adapter install)가 마지막이다.

### 2-2 규모·상태 (직접 확인)

| 항목 | 값 |
|---|---|
| 스타 / 포크 / 워처 | **3,376** / 213 / 15 |
| 열린 이슈 | 63 |
| 라이선스 | **Apache-2.0** (`LICENSE`, GitHub API `Apache-2.0`) |
| 기여자 | `BernardoPe` **519커밋** · `ruifigueira` 402 · `LuisDuarte1` 133 · `celso` 4 · `vincentkoc` 3 |
| 주 언어 / 저장소 크기 | **TypeScript**(약 110 MB, `size` 112,944 KB) · 기본 브랜치 `main` · 토픽 `agents`·`browser-automation` |
| 저장소 생성 | 2026-09-30 08:51 UTC |
| 최근 커밋 / 최근 푸시 | **2026-12-30 15:48 UTC** `e743efc` *"page-script: let the custom elements ES5 adapter install"* / 2026-12-31 23:15 UTC |
| 최근 커밋 (앞 6건) | 12-30 `e743efc` custom elements ES5 adapter · 12-18 `8ff319c` wpt: restore 15s timeout on editing/run/forwarddelete.html · 12-18 `4e545ff` patches(parley): spacing gaps·unsafe summary breaks · 12-18 `eb1a064` patches(blitz-dom): bump pseudo epoch · 12-18 `bedd4e6` patches: restore parley shaping series · 12-18 `4091397` core: drop unmeasured streaming ASCII, deferred SVG, sticky cache |
| 릴리스 / 태그 | **GitHub Releases 0개** · 태그 `2026.12.7`(커밋 12-17 13:00 UTC)·`once2-json`·`memory-map-3`(12-25)·`2026.12.6`(12-01) 등 날짜·실험 태그 |
| 오늘 트렌딩 | **TypeScript 12번째 +172** (08:19 KST) · 전체 목록에는 없음 |
| 블로그·기사 | blog.cloudflare.com/kitesurf (2026-08-06) · blog.cloudflare.com/kitesurf-open-source (2026-11-13) · developers.cloudflare.com 체인지로그 11-12 오픈소스·12-04 업데이트 · InfoQ 2026-12-02 |
| WPT(Cloudflare 주장) | 12-04 체인지로그: *"Kitesurf now passes 1,574,685 of 1,739,334 Web Platform Tests (WPT) subtests."* |
| 오늘 X | 12-30 `@CatKingAC`·`@chessxyz`·`@shimesaba_type0`·`@flaviocopes`·grok 답글 등 8건, 12-31 `@peri_scope_ai`·`@suchagreatthing`·`@CharlieQ001` 등 |

- **12-04 체인지로그가 밝힌 최근 변화**(Cloudflare 문서 직접 확인): WebMCP 최신 스펙(툴 이벤트 `toolactivated`/`toolcancel`, `document.modelContext.waitForToolsUntil()`, CDP 클라이언트에 툴 힌트 전달), **커스텀 엘리먼트** 업그레이드(섀도 트리 포함), 렌더링 — CSS `filter`·`backdrop-filter`·`background-clip: text`·`-webkit-text-fill-color`·`text-shadow`, `:hover`, `<picture>`/`sizes`, CSS grid·`corner-shape`·`clip-path`·3D 변환·인라인 SVG, 다크 모드(`Emulation.setEmulatedMedia`), Playwright `storageState`를 읽는 `Kitesurf.setStorageState`, `localStorage` 동기화·`DOMStorage`, 뒤로/앞으로 가기 스크롤 복원, 폼 `<select>` 키보드, 웹폰트 — **한국어 텍스트 렌더링**, PDF 검색 가능 텍스트(아랍어·중국어·일본어·한국어·합자·RTL), 메모리 절감.
- **8월 블로그가 말한 한계**(직접 확인): *"If you need to play video, render WebGL, negotiate a bot-challenge handshake with real TLS fingerprints, or start a ten-minute authenticated session that requires persistent state — Kitesurf isn't yet the right option. Just use Browser Run's default, which is powered by Chromium."* — 오늘 X에서도 `@suchagreatthing`(12-31 19:37 UTC)이 *"beta… Cloudflare recommends Chromium for persistent authenticated sessions"*라고 요약했고, `@peri_scope_ai`(12-31 22:20 UTC)는 `kitesurf.dev`에 사이트를 넣어 스크린샷을 눌러 봤더니 *"Amazon, Etsy, Expedia, Yelp, Zara and Tripadvisor didn't load for us either… can't do bot checks yet"*라고 적었다(**제3자 시도, 이 글에서 재현 안 함**).
- **X의 수치 주장은 제3자·벤더 발표**(직접 확인): `@CatKingAC`(12-30 20:53 UTC)은 *"uses 3 to 7x less CPU and memory than Chromium"*라고, `@shimesaba_type0`(12-30 04:12 UTC)은 8월 발표 기사 요약으로 *"CPU 소비 약 3~4분의 1, 메모리 약 5~7분의 1… 처리 완료까지 실시간은 1.7~1.8배"*라고 적었다. **이 글에서 측정하지 않았고, 12-30 HN에 올라온 제3자 벤치마크 글**(`gainflow-ai/real-web-browser-benchmark`, 3점 · 12-27 `pawelmiech.com` 글, 1점)도 이 글에서 검증하지 않았다.

### 2-3 설치와 첫 사용

```bash
# 1) 로컬 — Bazelisk(bazel), Node 22+, pnpm 9.15.4 필요 (macOS는 Apple 개발 도구·SDK, Linux는 g++)
git clone https://github.com/cloudflare/kitesurf.git && cd kitesurf
pnpm install --frozen-lockfile
pnpm run dev            # 첫 빌드는 Rust 코어·벤더 크레이트 컴파일로 오래 걸림
# → http://127.0.0.1:8787/health 로 확인 · 다른 포트는 KITESURF_PORT=8799
#   내비게이션마다 페이지 isolate를 새로 띄움 → --no-flush-liftoff-code V8 플래그 기본

# 2) Docker — workerd만으로 돌고 Cloudflare 계정 불필요(CI·Playwright/Puppeteer E2E용)
docker run --rm -p 127.0.0.1:8787:8787 ghcr.io/cloudflare/kitesurf
#   linux/amd64·arm64 태그 릴리스 · 시작 1초 이내 · 유휴 ~350 MiB, 페이지 후 ~550 MiB
#   DevTools 프런트엔드 포함(~50 MB, 11 MB 압축) · Dockerfile에 DEVTOOLS=0으로 제외
#   이미지 기본 KITESURF_NATIVE_EVAL=1 (V8 eval) · Cloudflare에서는 boa 인터프리터(느림)
#   KITESURF_ALLOW_PRIVATE_NETWORK=1 은 신뢰하는 페이지에만

# 3) Puppeteer-core / Playwright로 붙기
#   puppeteer.connect({ browserWSEndpoint: "ws://127.0.0.1:8787/devtools/browser" })
#   chromium.connectOverCDP("ws://127.0.0.1:8787/devtools/browser")
#   HTTP 디스커버리: http://127.0.0.1:8787/json/version
#   DevTools: Chrome에서 http://127.0.0.1:8787/?url=https://example.com 열기

# 4) Cloudflare 계정에 배포 — Workers Paid 플랜(Dynamic Workers) 필요
pnpm run deploy
#   배포 직후엔 인증이 없다 → Cloudflare Access(Zero Trust)를 즉시 앞에 세운다
#   workers.dev URL은 기본 공개이고 이름이 kitesurf.<your-subdomain>.workers.dev 로 예측 가능
#   CDP 클라이언트를 Access 뒤로 붙이려면 Access 서비스 토큰(CF-Access-Client-Id/Secret) 헤더
```

- **요구 사항·주의**(README 직접 확인): `Bazelisk`가 `bazel`로 설치돼 있어야 하고, 빌드가 Bazel·Rust 툴체인·wasm-bindgen·binaryen을 스스로 내려받는다. Node 22 이상, pnpm 9.15.4 고정. Rust는 벤더 크레이트 패치를 고칠 때만 필요. **로컬에서도 `workerd`가 강화 샌드박스가 아니다** — README 경고: *"Do not open untrusted sites with a local Kitesurf. This includes the Docker image."* 그리고 *"The engine also has no authentication. Do not publish its port on a public network."*

### 2-4 왜 쓸 만한가

- **에이전트가 쓰는 브라우저를 '컨테이너'에서 'Worker'로 옮기는 기준점이다.** CDP를 그대로 말하니 기존 Puppeteer·Playwright 코드를 거의 그대로 붙인다 — README의 Playwright 예시는 `connectOverCDP` 한 줄, Puppeteer는 `browserWSEndpoint` 한 줄이다. 백엔드에서 스크린샷·HTML 추출·PDF 생성 같은 원샷 작업을 에이전트나 CI에 붙일 때, Chromium 이미지(수백 MB~수 GB) 대신 Docker 이미지 하나(DevTools 포함 ~50 MB가 그 안에 들고, 엔진 자체는 ~350 MiB 유휴)로 끝난다.
- **CI에서 돌리는 데 Cloudflare 계정이 필요 없다** — Docker 이미지는 `workerd` 위에서 로컬로 돌고, `/health`가 응답하는 엔진은 1초 안에 뜬다. `docker/examples/`에는 Playwright·Puppeteer 테스트 스위트와 Compose 파일, GitHub Actions 잡이 들어 있다.
- **오픈소스 조각들의 조합을 읽을 수 있다.** HTML/DOM/레이아웃은 Blitz, CSS는 Stylo, JS는 Boa(또는 Dynamic Workers의 V8), 텍스트·2D는 Linebender(Parley·Vello·Kurbo·Peniko), PDF는 Krilla. "브라우저 엔진을 WASM으로 Workers에 올리면 어떤 부품이 필요한가"의 실제 예시다.
- **한국어가 12-04 업데이트에서 들어왔다** — *"Korean text now renders"*, PDF 검색 가능 텍스트에 한국어 포함. 한국어 페이지 스크린샷·PDF 추출을 Kitesurf로 해 볼 수 있는 상태다(직접 Render는 이 글에서 실행하지 않음).
- **Cloudflare가 직접 운영하는 저장소다.** 5명 기여자 중 3명이 400~500커밋(내부 팀으로 보임), 저장소 크기 110 MB, 12-30까지 커밋, 12-31 23:15 UTC 푸시. 실험이라고 스스로 밝히지만 법인 이름을 건 저장소다.
- **오늘의 화제성**: TypeScript 트렌딩 12번째(+172), 12-29~31 X 게시물 10건+. 12-31에는 `kitesurf.dev` 데모를 직접 만져 본 후기(일부 사이트 로드 실패)와 "일회성 스크린샷·추출은 Kitesurf, 로그인 유지 장기 세션은 Chromium"이라는 요약이 붙었다.

### 2-5 주의점

- **오늘 새로 나온 도구가 아니다.** 2026-08-06 Cloudflare 블로그로 발표, 2026-11-12~13 Apache-2.0 오픈소스, InfoQ 12-02 기사. 오늘의 근거는 12-29~31 X 게시물과 트렌딩이고, 최근 기능 변화는 12-04 체인지로그(WPT 1,574,685/1,739,334 통과 주장, 한국어 렌더링, 커스텀 엘리먼트, CSS 필터 등)와 12-30 커밋이다. **"8월의 낡은 뉴스"가 아니라 "11~12월 오픈소스 이후의 업데이트를 12월 말에 다시 읽은 것"으로 봐야 한다.**
- **실험적(beta)이고 Chrome이 아니다.** README: *"Kitesurf provides a CDP endpoint, not a full Chrome implementation. Some Chrome DevTools features do not work yet."* Cloudflare 블로그가 못 한다고 밝힌 것 — **비디오 재생, WebGL, 실제 TLS 지문이 필요한 봇 챌린지, 10분짜리 인증 세션의 지속 상태**. X의 실제 시도에서도 Amazon·Etsy·Expedia·Yelp·Zara·Tripadvisor가 로드되지 않았다는 제3자 후기가 있다. 로그인·결제·복잡한 SPA는 Chromium(Browser Run 기본값)을 쓴다.
- **Cloudflare에 올리면 돈이 든다.** 페이지마다 별도 isolate를 만드는 **Dynamic Workers는 Workers Paid 플랜**에만 있다(README·체인지로그). 로컬 Docker는 무료지만, 클라우드에서 스크린샷을 대량으로 뽑으면 CPU 시간·Dynamic Workers 사용료가 계정에 붙는다.
- **인증이 없다 — 배포 직후가 가장 위험하다.** README 경고 그대로: URL을 아는 사람은 DevTools로 웹을 돌아다니고, Puppeteer를 붙이고, **내 Cloudflare 계정에서 나가는 요청**을 보내고, 내가 내는 CPU·Dynamic Workers를 쓸 수 있다. `workers.dev` URL은 기본 공개이고 이름이 예측 가능하다. 배포 즉시 Cloudflare Access를 앞에 세우고, 그 전에 계정 전체에 Access를 켜 두라고 README가 적는다. 버전 URL(`versions upload`)도 공개될 수 있어 함께 막아야 한다.
- **로컬·Docker는 보안 경계가 아니다.** README: `workerd`는 *"not a hardened sandbox"* 이고 컨테이너가 그것을 바꿔 주지 않는다. 신뢰하지 않는 사이트를 로컬 Kitesurf로 열지 않는다. 기본은 비공개·루프백 요청 차단이지만 `KITESURF_ALLOW_PRIVATE_NETWORK=1`은 신뢰하는 페이지에만.
- **빌드가 무겁다.** Bazel + Rust → WASM 빌드라 첫 `pnpm run dev`/`docker build`가 오래 걸리고, Docker 이미지에 DevTools를 넣으면 250 MB를 더 내려받는다(빌드 캐시). 저장소 자체가 110 MB. Windows 호스트는 README 요구 사항에 없다(macOS·Linux).
- **릴리스가 없다.** GitHub Releases 0개, 버전 태그 대신 날짜 태그(`2026.12.7`이 커밋 12-17)와 실험 태그(`once2-json`, `memory-map-3`)다. 도입 전에 커밋 해시를 고정하거나 Docker 이미지 다이제스트를 박아 둔다.
- **X의 '3~7배 적은 CPU·메모리'는 벤더 발표 수치다.** Cloudflare 블로그의 자사 측정이고, 같은 요약이 실시간은 Chromium보다 1.7~1.8배 느리다고도 적었다(제3자 요약). 이 글에서 측정하지 않았다.
- 이 글에서 Kitesurf를 설치해 스크린샷을 뽑아 보지는 않았다. 기능·명령은 README·LICENSE·`gh api` 메타데이터·Cloudflare 블로그·체인지로그·InfoQ·X 게시물 기준이다.

---

## 3. sunmodza/picgrep — 이미지 폴더에 ripgrep을 건다: 물체 수·위치·OCR·CLIP을 로컬에서

**저장소**: https://github.com/sunmodza/picgrep · **사이트**: https://sunmodza.github.io/picgrep/ · **HN**: https://news.ycombinator.com/item?id=51129845 · **분류**: agent-workflows(로컬 이미지 검색 CLI·에이전트 스킬·MCP) · **라이선스**: MIT

### 3-1 무엇인가

- README 첫 줄: *"`ripgrep` for local images — built for terminals, CI, and AI coding agents. Count objects · Check spatial layout · Match OCR text · Filter exclusions · Find duplicates · Search with CLIP. **100% local · Offline-ready · Read-only · Zero telemetry**"*
- **무엇을 대체하나**(README 직접 확인): 에이전트에게 스크린샷 폴더·UI diff·사진 데이터셋을 보여주려고 이미지를 50장, 100장씩 Vision 모델에 넣으면 이미지 한도와 토큰을 태운다. picgrep은 **먼저 로컬에서 거른다** — 조건에 맞는 파일 경로나 JSON을 돌려주거나, 라벨 붙은 **컨택트 시트 한 장**으로 묶어 준다. README의 예시가 그대로 제품 설명이다:
  ```bash
  picgrep -r "cat{2} on sofa -dog" ./photos                       # 고양이 2마리 + 소파 + 개 없음
  picgrep -r -l '-dark text:/Error 500/ @top' ./screenshots        # 밝은 화면 상단에 Error 500
  picgrep -r '-blur person text:/INV-\d+/' ./invoices              # 흐리지 않고 사람+청구서 번호
  picgrep -r --top 10 '-blur clip:"wild animals in nature" -person' ./photos
  picgrep -r --similar ./ref.jpg --top 10 ./photos                 # 비슷한 사진(모델 없이)
  picgrep -r --limit 16 --contact-sheet review.jpg '-blur text:/INV-\d+/' ./invoices
  ```
- **질의 문법**(README "Query Syntax" 직접 확인): 개체 수 `cat?`(0–1)·`cat+`(1+)·`cat{2}`·`cat{1,3}`·`cat{2,}`, 논리 `|`·AND·`-dog` 제외, 위치 `on`·`in`·`inside`·`near`·`left-of`·`right-of`·`above`·`below`, 화면 영역 `@top`·`@bottom`·`@left`·`@right`·`@center`·`@top-left`·`@bottom-right`, 품질·색 `-blur`·`-dark`·`overexposed`·`landscape`·`hd`·`red mug`, OCR `text:"Error 500"`·`text:/INV-\d+/`, 세그멘테이션·포즈·깊이 `sky~0.3`·`hands_up`·`smiling:person`·`shallow_depth`·`high_quality~0.8`, CLIP/SigLIP 2 `clip:"..."`(100+ 언어), 모델·신뢰도 `yolo:orange`·`factory:box`·`person~0.75`. 플래그는 `-r`·`-l`·`-0`·`-c`·`-v`·`--json`/`--jsonl`·`--limit`·`--top`·`--similar`·`--contact-sheet`·`--explain`·`-p`·`-i`(TUI), 종료 코드 `0` 찾음·`1` 없음·`2` 오류. 형식은 JPEG·PNG·WebP·BMP·TIFF·GIF·PNM·HEIC/HEIF + Camera RAW 16종(DNG·CR2·CR3·NEF·ARW·ORF·RAF·RW2 등).
- **빠른 순서로 거른다**(README "Fast by Design" 직접 확인): 값싼 검사(흐림·어두움 등)를 먼저 하고, 결과가 정해진 이미지에서는 무거운 모델(객체 검출·OCR)을 건너뛴다. 검출 결과를 로컬에 캐시해 반복 질의·임계값 조정은 밀리초에 끝난다고 주장한다.
- **모델 팩**(README "Model Packs & Custom Models" 직접 확인): **35개 검증 팩·11개 번들·11개 Rust ONNX 러너**. 내장(0 MB) `core/quality`·`core/color`, 객체 검출 `yolo/coco-nano`(3.5 MB)~`yolo/coco-l`·`detr/rtdetr-v2`·`detr/rfdetr`, 세그멘테이션 `seg/mediapipe-selfie`(462 KB, Apache-2.0)·`seg/segformer`(NVIDIA-NonCommercial), 포즈 `pose/movenet`(8.9 MB, Apache-2.0)·`pose/yolo`(AGPL-3.0)·`face/yolo`(AGPL-3.0), OCR `ocr/english`·`ocr/rapid`·`ocr/server`, `doc/layout`(Apache-2.0), `plate/anpr`(MIT), 깊이 `depth/anything-v2`, `score/image-quality`, `tags/wd14`, `embed/dinov2`, `safety/nsfw`, `forensics/ai-detect`·`deepfake`, `clip/open`(CLIP ViT-B/32, MIT), `clip/siglip2`(다국어 SigLIP 2, Apache-2.0, 태국어·영어·중국어·일본어·한국어), `grounding/dino`, `ollama/vision`, `vllm/*`. Hugging Face 또는 로컬 `.onnx`를 `picgrep pack add … --from hf://owner/repo/model.onnx --role detector --classes …`로 추가할 수 있고, `picgrep pack validate --all`이 검증한다.
- **에이전트에 붙이는 세 가지 문**(README "Connect to Your Agent in One Command" 직접 확인): ① **에이전트 스킬** — `npx skills add sunmodza/picgrep`(Claude Code·Codex·Gemini CLI·Pi·Cursor·OpenCode 등 20+), Claude Code `/plugin install picgrep --marketplace sunmodza/picgrep`(Skill + MCP), `gemini extensions install https://github.com/sunmodza/picgrep`, `pi install git:github.com/sunmodza/picgrep`, Codex `$skill-installer https://github.com/sunmodza/picgrep`. ② **MCP 서버**(공식 MCP Registry `io.github.sunmodza/picgrep`, Glama MCP 등재) — `{ "command": "picgrep", "args": ["mcp"] }`, 도구 9개: `picgrep_search`·`picgrep_contact_sheet`·`picgrep_packs`·`picgrep_install`·`picgrep_add_pack`·`picgrep_plan`·`picgrep_explain`·`picgrep_models`·`picgrep_vocab`. ③ **CLI 직접** — `--json`/`--jsonl`·종료 코드.
- **오프라인 샌드박스**(README): 밖에서 `picgrep setup --with-clip`으로 모델을 미리 받아 두고 안에서 `--no-auto-install`을 주면 네트워크 호출 없이 돈다.
- **오늘의 계기 — 만 이틀 된 저장소다.** 2026-12-29 18:36 UTC 생성, 첫 릴리스 v0.1.0이 12-29 19:47 UTC, 이후 **12-30에 6개(v0.1.1·v0.2.1·v0.2.2·v0.2.3·v0.3.0·v0.3.1), 12-31에 3개(v0.3.2·v0.3.3·v0.3.4) — 합쳐 10개 릴리스**가 이틀 사이에 나왔다. **12-31 07:55 UTC Show HN**(작성자 `sunmodza`)이 201점·39댓글, 같은 날 14:14~20:30 UTC에 X 게시물 6건+가 돌았다(`@ZharaLabs` 실제 테스트 후기, `@xutadi`, `@betterhn20`·`@betterhn50` HN 봇, `@ElouardiMusta`, `@zyvre_ic`).

### 3-2 규모·상태 (직접 확인)

| 항목 | 값 |
|---|---|
| 스타 / 포크 / 워처 | **299** / 9 / 1 |
| 열린 이슈 | 1 |
| 라이선스 | **MIT** (`LICENSE`, GitHub API `MIT`) |
| 기여자 | `sunmodza` **72커밋** · `claude` 7 · `github-actions[bot]` 6 |
| 주 언어 / 저장소 크기 | **Rust**(약 5.4 MB, `size` 5,416 KB) · 기본 브랜치 `main` |
| 토픽 | `agent-skills`·`ai-agents`·`claude-code`·`cli`·`clip`·`computer-vision`·`dataset-curation`·`developer-tools`·`gemini-cli-extension`·`grep`·`image-search`·`mcp`·`mcp-server`·`model-context-protocol`·`ocr`·`onnx`·`playwright`·`rust`·`semantic-search`·`yolo` |
| 저장소 생성 | **2026-12-29 18:36:56 UTC** (스냅샷 시점 약 2.2일) |
| 최근 커밋 / 최근 푸시 | **2026-12-31 09:46 UTC** `9d15c8a` *"chore(seo): add lastmod to sitemap.xml…"* / 2026-12-31 09:46 UTC |
| 최근 커밋 (앞 5건) | 12-31 09:46 `9d15c8a` sitemap lastmod · 12-31 09:40 `6d6a7cc` 사이트 버전 배지 자동 동기화·Search Console 메타 · 12-31 08:38 `b3509ae` 1280x640 소셜 프리뷰 PNG · 12-31 06:48 `bbc50db` #8 사이트 버전 배지 · 12-31 06:47 `548b423` 사이트 헤더에 v0.3.4 표시 |
| 릴리스 | **v0.3.4** (12-31 05:56 UTC) · v0.3.3 (05:23) · v0.3.2 (04:58) · v0.3.1 (12-30 16:10) · v0.3.0 (15:18) · v0.2.3 (15:06) · v0.2.2 (14:27) · v0.2.1 (12:01) · v0.1.1 (12-30 08:35) · v0.1.0 (12-29 19:47) — **총 10개** |
| v0.3.4 변경(릴리스 노트) | Homebrew 설치 수정·Homebrew/Scoop 최신 유지(#5) · 같은 네임스페이스를 여러 팩이 공유할 때 하나를 고르는 DSL 수정(#6). 모든 아카이브에 ONNX Runtime v1.20.1과 `THIRD_PARTY_NOTICES.txt` 동봉, `PICGREP_NO_STARTER=1`(바이너리만)·`--no-auto-install`/`PICGREP_OFFLINE=1` |
| HN | **Show HN 51129845 · 201점 · 39댓글 · 2026-12-31 07:55:34 UTC** *"Show HN: Picgrep – ripgrep for images: cat{2} on sofa -dog, OCR, CLIP"* (작성자 sunmodza) |
| 오늘 X | 12-31 14:14~20:30 UTC 6건+ (`@ZharaLabs`·`@xutadi`·`@betterhn20`·`@betterhn50`·`@ElouardiMusta`·`@zyvre_ic`) · GitHub 트렌딩 목록엔 없음 |
| 웹 | sunmodza.github.io/picgrep/ HTTP 200 (08:2x KST) · MCP Registry 등재·Glama MCP 등재(README) |

- **저장소 구성**(`contents` 직접 확인): `.agents/`·`.claude-plugin/`·`claude-plugin/`·`skills/`(에이전트 스킬 자산), `crates/`(Rust), `docs/`, `registry/`, `website/`, `benchmarks/`, `packaging/`, `Formula/`(Homebrew), `Dockerfile`, `gemini-extension.json`, `glama.json`, `server.json`, `PRIVACY.md`, `SECURITY.md`, `CITATION.cff`, `LICENSE`.
- **자체 벤치마크 — 저장소 주장**(README "Real Coding Agent Results (AgenticBench-V1)" 직접 확인): 수정하지 않은 `@mariozechner/pi-coding-agent`로 3개 랩(Claude Haiku 5.5, GPT-6 Luna, Qwen4 35B), 모델×arm×과제당 1회 **총 45회 실측**, 똑같은 Python/PIL 도구를 모든 arm에 둔 블라인드 셔플 폴더, `picgrep v0.2.1` vs `rclip v5.1.6`. 결과 표(주장) — picgrep 스킬: 정확도 F1 **0.953**(모든 모델에서 1위)·통과율 100%·총 토큰 **1.61M**(3.2배 적음)·연 이미지 **50장**(7.8배 적음)·비용 **$0.087**(1.8배 쌈)·평균 45.2초. rclip 스킬: 0.918·3.93M·270장·$0.128·66.5초. 바닐라 에이전트: 0.787·5.09M·390장·$0.154·83.6초. 제외 질의에서 picgrep이 **26.5배 적은 토큰**으로 0장을 열었다는 문장도 있다. **벤치마크는 v0.2.1 기준이고 지금은 v0.3.4이며, 이 글에서 재현하지 않았다.**
- **대조 벤치마크 — 저장소 주장**(README "Benchmarks" 직접 확인): CPU만 있는 Intel Core Ultra 7 270K Plus, `picgrep v0.2.1` vs `rclip v5.1.6` vs `czkawka 12.0.2`. 예: 객체 계수 `person{2}` F1 0.667·34 ms(캐시) vs rclip 0.300·245 ms, 제외 필터 `person -car -bus -truck` F1 0.946·57 ms vs 0.630·267 ms, UI 스크린샷 OCR+위치 `-dark text:/Error 500/ @top` F1 1.000·54 ms vs 0.500·244 ms, 비슷한 사진 `--similar` F1 1.000·55 ms(29 MB) vs 0.833·1.16 s(414 MB). 1,000장 CLIP은 picgrep 15.54 s(263 MB) vs rclip 14.41 s(490 MB)로 rclip이 약 7% 빠르다고 README가 먼저 적었다.

### 3-3 설치와 첫 사용

```bash
# 1) 한 줄 설치 — ONNX Runtime과 스타터 모델을 함께 설치 (macOS / Linux)
curl -fsSL https://sunmodza.github.io/picgrep/install.sh | sh
#   Windows PowerShell: irm https://sunmodza.github.io/picgrep/install.ps1 | iex
#   끄기: PICGREP_NO_STARTER=1(바이너리만) · 설치 뒤 picgrep update(버전 확인은 --check)

# 2) 패키지 매니저
brew tap sunmodza/picgrep https://github.com/sunmodza/picgrep && brew install sunmodza/picgrep/picgrep
scoop install https://raw.githubusercontent.com/sunmodza/picgrep/main/packaging/scoop/picgrep.json
cargo binstall picgrep-cli     # 또는 cargo install --git https://github.com/sunmodza/picgrep picgrep-cli
docker run -i --rm -v "$PWD:/data:ro" ghcr.io/sunmodza/picgrep:latest

# 3) 첫 질의
picgrep -r "cat{2} on sofa -dog" ./photos
picgrep -r -l '-dark text:/Error 500/ @top' ./screenshots
picgrep -r --limit 16 --contact-sheet review.jpg '-blur person text:/INV-\d+/' ./invoices
picgrep -r --explain 'clip:"tea ceremony" -person' ./photos   # 실제 실행 전 계획 보기

# 4) 에이전트에 연결
npx skills add sunmodza/picgrep                     # 스킬(20+ 에이전트)
# Claude Code: /plugin install picgrep --marketplace sunmodza/picgrep  (Skill + MCP)
# MCP stdio:   "mcpServers": { "picgrep": { "command": "picgrep", "args": ["mcp"] } }

# 5) 모델 팩 — 상업적으로 안전한 것만 강제
picgrep pack list                 # [COMMERCIAL-SAFE] / [NON-COMMERCIAL/RESTRICTED] 배지
picgrep pack info <id>
picgrep --commercial-only ...     # MIT/Apache-2.0 모델만

# 6) 오프라인 샌드박스
picgrep setup --with-clip        # 밖에서 미리 모델 받기
picgrep -r --no-auto-install ... # 안에서는 네트워크 호출 없이
```

- **프라이버시 약속**(`PRIVACY.md` 직접 확인): 데이터 유출 *"Never"* — 이미지 디코딩·품질/색 휴리스틱·ONNX 추론(YOLO·RapidOCR·CLIP)·퍼셉추얼 해시·SQLite WAL 캐시가 전부 로컬 CPU/GPU에서 돈다. 텔레메트리·크래시 리포트·분석 없음. 대상 이미지 디렉터리는 **읽기 전용**이고, 쓰는 곳은 자기 상태 디렉터리(`PICGREP_HOME`, 기본 `~/.picgrep/`)와 명시적으로 지정한 출력 파일뿐. 네트워크는 **모델 가중치를 설치·업데이트할 때만**(`picgrep setup`·`picgrep install`·첫 실행 스타터 자동 설치)이고 `PICGREP_OFFLINE=1`/`--no-auto-install`로 끌 수 있다. 에이전트로 부를 때는 도구 출력(경로·JSON·컨택트 시트)만 에이전트 컨텍스트로 들어간다.

### 3-4 왜 쓸 만한가

- **에이전트의 이미지 비용을 먼저 줄이는 자리에 정확히 놓인다.** 12-10 `Context Mode`(도구 출력을 로컬 SQLite에 쌓고 필요한 조각만 반환)와 같은 문제의식의 이미지 판이다 — "모델에 넣기 전에 로컬에서 거른다". 스크린샷 QA(예: 밝은 화면 상단의 `Error 500`), 청구서·영수증 정리(`text:/INV-\d+/`), 사진 데이터셋 큐레이션(`-blur person`), 비슷한 사진 중복 정리(`--similar`)처럼 **폴더째 보는 작업**에 바로 쓴다.
- **한 도구가 CLI·스킬·MCP로 같은 질의를 노출한다.** 셸이 있는 에이전트는 스킬·CLI로, 없는 클라이언트는 MCP stdio로 붙는다. MCP Registry(`io.github.sunmodza/picgrep`)와 Glama MCP에 올라가 있고 도구 9개가 `search`·`contact_sheet`·`packs`·`plan`·`explain`·`models`·`vocab`처럼 읽기·계획·설명으로 나뉜다.
- **질의 언어가 '에이전트가 짜기 쉬운' 모양이다.** `cat{2}`·`-dog`·`@top`·`text:/…/`·`clip:"…"`를 한 줄에 섞는다. ripgrep을 쓰던 손 그대로 사진에 적용한다.
- **단일 Rust 바이너리 + 자동 모델 설치.** `curl|sh` 한 번으로 ONNX Runtime 1.20.1과 스타터 묶음을 깔고 `picgrep update`로 SHA-256을 검증하며 교체한다(README·릴리스 노트). Docker 이미지도 있다.
- **모델 라이선스를 팩 단위로 표시한다** — `[COMMERCIAL-SAFE]` / `[NON-COMMERCIAL/RESTRICTED]`, `--commercial-only` 강제. 상업 프로젝트에서 "어떤 모델을 쓰는지"를 통제할 수 있게 해 둔 점은 다른 모델 묶음 도구보다 낫다.
- **첫날부터 반응이 실제로 붙었다** — Show HN 201점·39댓글, 이틀 만에 릴리스 10개, X 게시물 6건+. README의 설치는 Homebrew·Scoop·Cargo·Docker·MCP Registry·Glama·Gemini 확장·Claude Code 플러그인까지 미리 깔려 있다.

### 3-5 주의점

- **만 2.2일 된 저장소다.** 2026-12-29 18:36 UTC 생성, 기여자 `sunmodza` 1인(72커밋)과 `claude`(7커밋, AI 공동 작성자 표기)·`github-actions[bot]`(6커밋). 이슈 1개, 포크 9개. 실사용 검증 이력이 거의 없다.
- **벤치마크는 전부 저장소 자체 주장이다.** AgenticBench-V1은 45회 실측(모델×arm×과제당 1회)이고, 대조 벤치마크도 CPU 한 대에서 `picgrep v0.2.1`로 측정한 값이다. 지금 버전은 v0.3.4다. 이 글에서 재현하지 않았고 제3자 재현도 확인하지 않았다.
- **제3자 후기는 엇갈린다.** `@ZharaLabs`(12-31 14:14 UTC)는 *"README search found 3 of 24 error screenshots on my Linux box. Adding one character to the regex raised that to 17, with zero false positives"*라고 적었다 — **표본 하나의 제3자 경험이고 이 글에서 재현하지 않았다**. 모델 검출은 오탐·미탐이 있으니 결과를 그대로 믿지 말고 컨택트 시트로 눈으로 확인한다.
- **설치가 `curl|sh` / `irm|iex`다.** 릴리스 노트는 SHA-256 검증과 ONNX Runtime 동봉을 말하지만, 회사·민감 환경에서는 스크립트를 먼저 읽거나 Homebrew·Cargo·Docker·바이너리 직접 다운로드로 우회한다. 첫 실행에 스타터 모델을 자동으로 내려받으므로(`PICGREP_NO_STARTER=1`로 끄기) 폐쇄망은 미리 `picgrep setup --with-clip` 후 `--no-auto-install`.
- **모델 팩 라이선스가 섞여 있다.** `pose/yolo`·`face/yolo`·`safety/fire-smoke`는 **AGPL-3.0**, `seg/segformer`는 NVIDIA **NonCommercial**, `face/arcface`는 **Research-Only**. 번들 `cctv`·`moderation`·`portraits`·`pro`·`vision-pro`에 이런 팩이 들어 있다. 상업·회사 작업이면 `[COMMERCIAL-SAFE]` 팩만 쓰거나 `--commercial-only`를 건다.
- **에이전트가 모델을 설치할 수 있는 MCP 도구가 있다.** MCP 도구 목록에 `picgrep_install`·`picgrep_add_pack`이 있다 — 에이전트가 승인 없이 모델을 내려받거나 팩을 추가하지 않게 클라이언트 승인 규칙을 걸어 둔다. `picgrep plan`·`--explain`으로 실행 계획을 먼저 본다.
- **리소스**: CLIP은 1,000장에 약 263 MB, 캐시 후 18 MB(저장소 주장). 첫 모델 다운로드에 수백 MB를 받을 수 있고, 저장소에는 `website/`·`benchmarks/` 자산이 들어 있다.
- **GitHub 트렌딩·HN 상위 개발 도구가 아니다** — HN Show HN 201점은 좋은 성적이지만 이 글 시점(12-31 23:20 UTC) GitHub 트렌딩 목록에는 없다.
- 이 글에서 picgrep을 설치해 이미지를 검색해 보지는 않았다. 기능·수치는 README·PRIVACY.md·릴리스 노트·`gh api` 메타데이터·HN·X 기준이다.

---

## 4. nexu-io/openmotion — 참조 영상을 HTML 장면으로 다시 짓는 에이전트 영상 스튜디오

**저장소**: https://github.com/nexu-io/openmotion · **사이트**: https://open-design.ai/motion/ · **부모 저장소**: https://github.com/nexu-io/open-design · **분류**: agent-workflows(에이전트 영상 제작·Motion.md·MCP·스킬) · **라이선스**: Apache-2.0

### 4-1 무엇인가

- README 첫 줄: *"**The open-source Claude Motion & CapCut alternative**"*. 요약: *"OpenMotion is a **full-stack agentic video** studio and an **open-source alternative to Claude Motion and CapCut**. Upload a reference video or paste a social video link to **recreate it with your own brand kit and copy**."*
- **무엇을 대체하나**(README 직접 확인): Claude Motion은 Anthropic의 애니메이션 아티팩트 제품으로 2026-10-08 베타, **2026-12-17 정식 출시(GA)**, **Team·Enterprise 플랜 전용**이다(Anthropic 도움말·체인지로그 직접 확인). OpenMotion은 그 자리와 CapCut(편집)을 합쳐, **참조 영상 한 편을 받아 샷 순서·전환·타이밍·소리 지점을 `Motion.md`로 적고, 로컬 에이전트가 HTML 장면을 다시 지어, Studio 타임라인에서 고친 뒤 MP4로 뽑는** 흐름을 오픈소스·BYOK로 하겠다고 한다.
- **동작 흐름**(README "From a reference clip to an editable remake" 직접 확인): ① **분해** — 참조의 샷 순서·전환·사운드 큐를 `Motion.md`에 기록하고 바꿀 것을 표시 ② **재구성** — 에이전트가 브랜드 키트·카피·비주얼로 HTML 장면을 다시 쓰고 Studio의 편집 가능한 타임라인에 배치 ③ **비교** — 원본과 리메이크의 같은 순간을 보며 타이밍·움직임·소리 조정 ④ **내보내기** — MP4 렌더, HTML 소스와 미디어 보관, 공유하려면 `Motion.md`·미리보기·재배포 가능한 에셋 포함.
- **Motion.md**(README 직접 확인): *"a Markdown format for shot order, timing, transitions and the assets you can replace."* `Brand Kit` 섹션에 정체성·보이스·승인된 제품 사실을, `Design` 섹션은 별도 `DESIGN.md`를 참조할 수 있다. README는 **"300+ Motion.md guides"** 를 온라인 라이브러리(open-design.ai/templates/)에서 브랜드·용도·영상 유형으로 찾는다고 주장한다. 공유용 `Motion Package v0.2` 초안(`docs/motion-package-spec.md`)과 패키지 도구도 있다.
- **에이전트 22종**(README "agent wall" 직접 확인): WorkBuddy, Codex CLI, Claude Code, OpenCode, Hermes, Antigravity, Gemini CLI, Grok Build, Kimi CLI, Cursor Agent, Qwen Code, Qoder CLI, GitHub Copilot, Pi, Kiro CLI, Kilo, Mistral Vibe, DeepSeek TUI, Reasonix, Aider, Devin, Trae CLI. 이 중 WorkBuddy·Codex·Claude Code·DeepSeek Harness는 설치 안내가 따로 있고 나머지는 공용 MCP·CLI 설정을 쓴다.
- **붙이는 문**(README "Install in your agent" 직접 확인):
  ```sh
  npx skills add nexu-io/openmotion --skill openmotion   # 메인 스킬 (지침만 복사, 런타임·MCP 등록 안 함)
  # 에이전트에게: "Use OpenMotion to connect Cloud MCP, then help me make a video."
  # → 호스팅 Streamable HTTP /mcp에 OAuth 2.1로 연결 (로컬 런타임 설치 없이)
  # 특화 스킬: openmotion-recreate · openmotion-template-to-video · openmotion-director
  #            openmotion-video-to-template · openmotion-production
  # 로컬 소스: git … clone --depth 1 … && npm ci && npm run build:studio && npm start
  #            MCP stdio: node --experimental-strip-types /absolute/openmotion/mcp.ts
  #            (env MOTION_DATA_DIR=/absolute/openmotion-data)
  ```
  README는 ChatGPT 마켓플레이스 원클릭 설치(chatgpt.com/plugins/…), macOS(Apple Silicon·Intel)·Windows(x64) 서명·공증 데스크톱 앱(`OpenDesign`), 호스팅 **OpenDesign Cloud**(Node.js·FFmpeg·API 키 없이 브라우저에서)도 안내한다.
- **BYOK 모델 목록**(README "Model wall" 직접 확인): fal.ai를 Model Settings에서 연결하면 GPT Image 2.6·Nano Banana 2.1·FLUX.3·Seedance 2.5·Kling 4.0·Wan 3.0·Eleven v4 카탈로그가 보인다고 적는다. 표의 예시는 Codex Image, Nano Banana 2(Atlas Cloud), FLUX Schnell(fal.ai), Seedance 2.0(Atlas Cloud), Wan 2.2(fal.ai), Suno v4(Atlas Cloud), Kokoro(fal.ai). *"OpenMotion charges no software subscription or per-render fee for this local workflow."* 제공자 자격 증명은 워크스페이스에 두고 프로젝트 파일 밖에 둔다.
- **기술 스택**(README "Technical guide" 직접 확인): CI에서 **Node.js 26.11.1**, 네이티브 HTTP, TypeScript 실행, 로컬 파일/JSON. 렌더·미디어는 **Chromium, Puppeteer Core, FFmpeg, FFprobe**. 소스 기반 미리보기·내보내기도 Chrome/Chromium·FFmpeg/FFprobe가 필요하다. **HyperFrames 프로젝트 ZIP 가져오기**를 지원한다(*"Import a HyperFrames project ZIP into OpenMotion to continue editing its composition and local assets"* — 12-28 6절에서 다룬 `heygen-com/hyperframes`와 이어진다). `.codex-plugin/plugin.json`이 `skills/`와 `.mcp.json`을 읽어 루트 `mcp.ts`를 띄운다.
- **MCP 도구 수가 README에서 엇갈린다**(직접 확인): 한 문단은 *"The **twenty-three public MCP names** (including one asset compatibility alias, the read-only OpenGame catalog `opendesign_catalog` and four Design Studio HTML tools)"*, 다른 문단은 *"The public phase-one MCP surface contains **eighteen names**: nine project tools, two template catalog tools, two Skill library tools…"* 라고 적는다. 도구 이름은 `openmotion_list_templates`·`openmotion_get_template`·`openmotion_create_project` 등 `openmotion_*`이고, 예시로 `openmotion_media_use`·`openmotion_assets_use`(`openmotion_assets` 호환)가 있다.
- **부모 프로젝트**: `nexu-io/open-design` — Apache-2.0, **스타 114,256**, 2026-04-28 생성, 12-31 18:04 UTC 푸시. *"The 1st Collaborative AI Design Agent Workspace. Local-first and open source. Create motion, prototypes, websites, apps, dashboards, presentations, images, and videos with your team and AI agents."* OpenMotion은 이 팀의 모션 갈래다.
- **오늘의 계기**: **12-31 GitHub TypeScript 트렌딩 10번째(+105)**. 같은 날 X 게시물 9건+(중국어 `@Curingieul`·`@lnglnghi25230`, 일본어 `@michey0495`, 영어 `@Torerone`·`@aitrendings`, `@leungpat`·`@lunkertw` 등)이 돌았고, 12-29 `@0xjada1`은 *"21.4k GitHub stars, Apache-2.0. catch: bring your own agent + API keys"*라고 소개했다. 다만 **저장소는 2026-05-11 생성, 마지막 릴리스는 2026-11-21 v0.2.1**, 마지막 커밋은 12-29 02:40 UTC다. README의 스타 배지도 `9.5k (2026-11-09)`에 멈춰 있다.

### 4-2 규모·상태 (직접 확인)

| 항목 | 값 |
|---|---|
| 스타 / 포크 / 워처 | **21,872** / 2,207 / 63 |
| 열린 이슈 | 180 |
| 라이선스 | **Apache-2.0** (`LICENSE` 11,358바이트) · `studio/LICENSE`도 Apache 2.0 텍스트(10,763바이트) |
| 기여자 | `open-design-crew[bot]` **364커밋** · `luogao` 64 · `Awek-015` 46 · `huihui-crypto` 42 · `pftom` 41 · `joeylee12629-star` 39 · `mason6662333` 38 · `DeryFerd` 31 · `lefarcen` 30 · `Q-baobao` 30 |
| 주 언어 / 저장소 크기 | **TypeScript**(약 1.0 GB, `size` 1,006,048 KB) · 기본 브랜치 `main` |
| 저장소 생성 | 2026-05-11 09:40 UTC |
| 최근 커밋 / 최근 푸시 | **2026-12-29 02:40 UTC** `7390abc` *"fix(design): only accept preview bridge messages from the parent frame (#1260)"* / 2026-12-31 04:39 UTC |
| 최근 커밋 (앞 5건) | 12-29 `7390abc` preview bridge 부모 프레임 메시지만 수락 · 12-29 `9dedcf4` test(security): 프로젝트 경로·아카이브 항목 검증 · 12-28 `899e28d` Feishu 그룹 링크 갱신 · 12-28 `9f0202d` 레거시 데스크톱 설치 보호·파일럿 업데이트 피드 · 12-28 `66e1a39` 마운트된 Studio를 stable desktop에서 열기·네이티브 접근 제한 |
| 릴리스 / 태그 | **v0.2.1** (11-21 10:30 UTC) · v0.2.0 (11-20 13:45) · v0.1.1 (11-18 11:32) · v0.1.0 (11-17 09:12) — **총 4개**. 태그에 `v0.6.8-test.21`도 있음. README는 `desktop-v*` 릴리스를 안내하지만 Releases API에는 위 4개만 보임(직접 확인) |
| `package.json` | `name: openmotion`, `version: 0.0.1`, `engines.node: >=22.18.0` · 스크립트 `dev`·`start`·`build:studio`·`mcp`·`verify:export` 등 |
| 오늘 트렌딩 | **TypeScript 10번째 +105** (08:19 KST) · 전체 목록에는 없음 |
| 오늘 X | 12-31 09:07~15:22 UTC 9건+ (중국어·일본어·영어) · 12-29 `@0xjada1` *"21.4k stars"* |
| 웹 | open-design.ai/motion/ HTTP 200 (08:2x KST) |

- **보안 커밋이 최근에 붙었다**(직접 확인): 12-29 `9dedcf4` — *"test(security): cover project path containment and archive entry validation (#1390)"*, 12-29 `7390abc` — *"fix(design): only accept preview bridge messages from the parent frame (#1260)"*, 12-28 `66e1a39` — *"Open mounted Studio in stable desktop and restrict native access (#1464)"*. 프로젝트 가져오기(ZIP)·미리보기 브리지·네이티브 접근에서 보안 수정이 12-28~29에 이어졌다.
- **저장소 크기**: `size` 1,006,048 KB(약 1 GB). README는 *"Full reference videos and optional template archives download through Git LFS only when requested"* 라며 클론 예시에 `-c filter.lfs.process= -c filter.lfs.smudge= -c filter.lfs.required=false --depth 1 --single-branch` 를 붙인다(`docs/repository-storage.md`).
- **X의 제3자 관찰**(재현 안 함): `@Torerone`(12-31 15:00 UTC) — *"OpenMotion lets you take a reference video and rebuild it with your own branding … open-source video studio on GitHub's TypeScript trending list today, and it has about 21.8k stars."* · `@michey0495`(12-31 09:36 UTC, 일본어) — HTML로 모션그래픽을 쓰고 브라우저에서 고쳐 MP4로 내보내며, `openmotion_edit_project`로 부분 수정·버전 번호 대조로 오래된 지시의 덮어쓰기 방지, `openmotion_restore_version`으로 이후 이력 남기고 이전 판 복원, Studio는 React, 렌더는 Hyperframes 0.9.7이라고 적었다(**제3자 정리, README는 HyperFrames 프로젝트 ZIP 가져오기를 언급**). `@lnglnghi25230`(12-31 09:07 UTC, 중국어) — *"OpenMotion直接用HTML写视频… Apache 2.0开源，两万一千多星"*.

### 4-3 설치와 첫 사용

```sh
# 1) 가장 가벼운 길 — 클라우드 (Node.js·FFmpeg·API 키 없음)
#    open-design.ai/studio/motion 에서 hosted Super Agent로 직접 만들기

# 2) 에이전트에 붙이기 — Cloud MCP (OAuth 2.1, 호스팅 /mcp)
npx skills add nexu-io/openmotion --skill openmotion
#    그다음 에이전트에게: "Use OpenMotion to connect Cloud MCP, then help me make a video."
#    또는 지침 복사: https://github.com/nexu-io/openmotion/blob/main/docs/install.md

# 3) 소스에서 로컬 실행 — Node.js 26.11.1 · Chrome/Chromium · FFmpeg/FFprobe
git -c filter.lfs.process= -c filter.lfs.smudge= -c filter.lfs.required=false \
  clone --depth 1 --single-branch --branch main https://github.com/nexu-io/openmotion.git
cd openmotion && npm ci && npm run build:studio && npm start
#    출력된 studioUrl/previewUrl 열고 Template library → Recreate template
#    프로젝트·자격 증명은 체크아웃 밖에 둔다 (MOTION_DATA_DIR이 워크스페이스 지정)

# 4) 수동 MCP (stdio)
#    "mcpServers": { "openmotion": { "command": "/absolute/path/to/node",
#      "args": ["--experimental-strip-types", "/absolute/openmotion/mcp.ts"],
#      "env": { "MOTION_DATA_DIR": "/absolute/openmotion-data" } } }
npm run mcp

# 5) 참조 영상 리메이크 예시 프롬프트
#    "Use OpenMotion to reverse-engineer the attached reference for our brand.
#     Study: the opening hook, shot order, typography, transitions and sound cues."
```

- **에이전트가 붙었는지 확인**(README): 시작 뒤 템플릿 라이브러리를 먼저 열고, `Recreate template`/`Open and edit`를 고르면 독립된 편집 가능 복사본이 만들어진다. MCP 도구가 없거나 연결이 실패하면 `docs/npm-installation.md#missing-mcp-tools-or-a-failed-connection`의 진단 안내를 보라고 적는다.

### 4-4 왜 쓸 만한가

- **'영상 생성 모델'이 아니라 '코드로 쓴 영상'이다.** Claude Motion과 같은 계열 — HTML/CSS/JS 장면을 에이전트가 쓰고, 타임라인에서 단어 하나·숫자 하나·타이밍을 고친다. 결과물의 HTML 소스와 `Motion.md`를 남기니 같은 브랜드로 다음 영상을 만들 때 재사용한다. 릴스·카드뉴스·숏폼을 만드는 사람에게는 "참고 영상 한 편을 내 브랜드로 다시 짓는" 작업이 바로 붙는다.
- **Claude Motion은 Team·Enterprise 전용 유료 플랜에 묶여 있다(12-17 GA).** OpenMotion은 Apache-2.0에 BYOA(내 에이전트)·BYOK(내 키)로 같은 문제를 풀겠다고 하고, 로컬 클론·렌더에는 구독료·렌더당 요금이 없다. 개인 개발·1인 크리에이터가 쓸 수 있는 오픈소스 대안이다.
- **에이전트 22종과 MCP·스킬·CLI를 한꺼번에 노출한다.** Claude Code·Codex·Gemini CLI·Cursor·Copilot·Pi·Aider 등은 공용 MCP/CLI나 Skills CLI로 붙고, `mcp.ts` 하나로 로컬 stdio, Streamable HTTP `/mcp`로 클라우드 OAuth 연결까지 있다. 스킬도 메인 1 + 특화 5개(recreate·template-to-video·director·video-to-template·production)로 나눠져 있다.
- **HyperFrames 프로젝트 ZIP을 가져올 수 있다.** 12-28 6절의 `heygen-com/hyperframes`(Composition을 HTML로 쓰는 영상 프레임워크)로 만든 프로젝트를 OpenMotion에 들여와 계속 편집하는 경로가 README에 적혀 있다 — 기존에 쓰던 도구가 있으면 갈아엎지 않아도 된다.
- **라이브러리와 생태계 규모**: 300+ Motion.md 가이드(주장), 21,872★, 포크 2,207, 부모 프로젝트 `nexu-io/open-design`은 114,256★. 최근 커밋에 보안 수정(#1390·#1260·#1464)이 들어간 것도 계속 손이 가고 있다는 신호다.
- **오늘의 화제성**: TS 트렌딩 10번째(+105), 12-31 X 게시물 9건+(중국어·일본어·영어). 12-17 Claude Motion 정식 출시 이후 "Claude Motion 대안"이라는 설명이 계속 붙는다.

### 4-5 주의점

- **기본 경로가 클라우드다.** README 맨 위 TIP은 *"No Node.js, FFmpeg, or API keys needed — use OpenMotion on OpenDesign Cloud"* 라고 호스팅을 권하고, 에이전트 연결도 기본이 호스팅 `/mcp`의 OAuth 2.1이다. 로컬 우선을 원하면 소스를 받아 Node·Chrome·FFmpeg를 직접 세팅해야 하고, 프로젝트·자격 증명이 오간다. 회사·비공개 소재는 호스팅 대신 로컬 클론으로 돌린다.
- **Node 버전이 문서마다 다르다.** `package.json` `engines.node`와 README 배지는 **>=22.18.0**인데, 소스 실행 절차는 **Node.js 26.11.1**을 못박고 있고 *"Source-based preview and export also need Chrome/Chromium and FFmpeg/FFprobe"* 라고 적는다. 버전을 맞추지 않으면 빌드가 깨질 수 있다.
- **저장소가 약 1 GB다.** 클론 예시가 Git LFS 필터를 끄고 `--depth 1`을 붙이는 이유다. 참조 영상·템플릿 아카이브는 요청할 때만 LFS로 받는다고 한다.
- **README의 MCP 도구 수가 엇갈린다** — 한 곳은 23개, 다른 곳은 18개다. 도구 이름은 `openmotion_*`로 통일돼 있으니 실제 도구 목록은 `npx skills add nexu-io/openmotion --list`나 Host의 MCP 목록에서 확인한다.
- **README가 안내하는 `desktop-v*` 릴리스가 Releases API에 보이지 않는다** — API에는 v0.1.0~v0.2.1 4개뿐이다. README의 ChatGPT 마켓플레이스 링크·데스크톱 설치본은 이 글에서 열어 확인하지 않았다. 최신 릴리스가 11-21 v0.2.1이고 그 뒤 태그는 `v0.6.8-test.21`이라 릴리스 흐름이 테스트 태그와 섞여 있다.
- **커밋의 대부분이 봇 계정이다** — 기여자 1위 `open-design-crew[bot]` 364커밋, 사람 기여자 상위는 수십 커밋대. 이슈 180개 열림. 관리가 자동화에 기대고 있다.
- **BYOK는 돈이 든다** — 이미지·영상·음악·TTS는 GPT Image 2.6·Seedance 2.5·Suno·Eleven v4·fal.ai·Atlas Cloud 같은 외부 모델 계정에 과금된다. 직접 찍은 영상·이미지·음악만 쓰면 생성 API 없이 돌릴 수 있다(README).
- **부모 프로젝트·템플릿·미디어 라이선스가 섞여 있다** — 코드는 Apache-2.0이지만 *"Third-party code, templates, media and fonts retain their own licenses and attribution"* 이다. 템플릿의 참조 브랜드(OpenAI·Anthropic·Notion 등) 이름·로고를 그대로 내 영상에 쓰면 안 된다.
- **`npx skills add`만으로는 MCP가 붙지 않는다** — README: *"Installing the Skill alone copies instructions; it does not yet connect MCP."* 호스트에서 MCP 연결을 따로 하고 `/mcp`로 확인한다.
- 이 글에서 OpenMotion을 설치해 영상을 렌더해 보지는 않았다. 기능·명령은 README·LICENSE·`package.json`·`gh api` 메타데이터·Anthropic 도움말/체인지로그·X 게시물 기준이다.

---

## 5. 고르는 법

| 하고 싶은 것 | 고를 것 | 첫 행동 |
|---|---|---|
| 에이전트·CI에 웹페이지 스크린샷·HTML 추출을 붙인다(Chromium 없이) | **Kitesurf — Docker** | `docker run --rm -p 127.0.0.1:8787:8787 ghcr.io/cloudflare/kitesurf` → `chromium.connectOverCDP("ws://127.0.0.1:8787/devtools/browser")` |
| Puppeteer·Playwright 코드를 그대로 Kitesurf로 돌린다 | **Kitesurf — CDP** | `browserWSEndpoint: "ws://127.0.0.1:8787/devtools/browser"` · `/json/version` |
| Kitesurf를 로컬에서 고쳐 빌드한다 | **Kitesurf — 소스** | Bazelisk·Node 22+·pnpm 9.15.4 → `pnpm install --frozen-lockfile && pnpm run dev` |
| Kitesurf를 내 Cloudflare 계정에 올린다 | **Kitesurf — deploy** | Workers Paid 플랜 확인 → `pnpm run deploy` → **즉시 Cloudflare Access** |
| 로그인 유지·WebGL·비디오가 필요한 작업 | 멈춤 — Kitesurf 아님 | Cloudflare Browser Run 기본(Chromium)을 쓴다 |
| 스크린샷 폴더에서 에러 화면·특정 UI만 찾는다 | **picgrep — OCR·위치** | `picgrep -r -l '-dark text:/Error 500/ @top' ./screenshots` |
| 사진에서 "고양이 2마리, 개 없음" 같은 조건으로 찾는다 | **picgrep — 개체·제외** | `picgrep -r "cat{2} on sofa -dog" ./photos` |
| 에이전트가 이미지 폴더를 헤매지 않게 한다 | **picgrep — 스킬/MCP** | `npx skills add sunmodza/picgrep` · MCP `picgrep mcp` |
| 에이전트에 컨택트 시트 한 장만 넘긴다 | **picgrep — contact sheet** | `picgrep -r --limit 16 --contact-sheet review.jpg '…' ./dir` |
| 받은 모델을 상업용으로만 제한한다 | **picgrep — commercial-only** | `picgrep pack list` → `--commercial-only` |
| 비슷한 사진·중복을 모델 없이 찾는다 | **picgrep — similar** | `picgrep -r --similar ./ref.jpg --top 10 ./photos` |
| 참조 영상을 내 브랜드로 다시 짓는다 | **OpenMotion — recreate** | `npx skills add nexu-io/openmotion --skill openmotion` → Cloud MCP 연결 → `openmotion-recreate` |
| 참조 영상 없이 원본 모션그래픽을 만든다 | **OpenMotion — director** | `openmotion-director` 스킬 · 템플릿 라이브러리 `Recreate template` |
| 템플릿을 내 영상으로 바꾼다 | **OpenMotion — template-to-video** | `openmotion-template-to-video` 스킬 |
| HyperFrames로 만든 프로젝트를 이어서 편집한다 | **OpenMotion — import** | `All projects → Import projects`에 HyperFrames ZIP |
| 설치 없이 브라우저에서 바로 만든다 | **OpenMotion — Cloud** | open-design.ai/studio/motion |
| 회사·비공개 소재로 돌린다 | **OpenMotion — 로컬 소스** | Node 26.11.1·Chrome·FFmpeg → `npm ci && npm run build:studio && npm start` |
| 받은 스킬을 안전하게 깔고 싶다 | **SkillSpector — 검사부터** | 12-31 글: `skillspector scan ./skill --no-llm` → findings 확인 |

- **진행 난이도 순**: picgrep `curl|sh` + 첫 질의(분 단위) → Kitesurf Docker 한 줄(분 단위) → OpenMotion Cloud(분 단위) → picgrep MCP·오프라인 모드·커스텀 팩 → OpenMotion 소스 로컬 실행(Node·Chrome·FFmpeg) → Kitesurf 소스 빌드(Bazel) → Kitesurf Cloudflare 배포+Access → OpenMotion 스킬·템플릿 기여.
- **"오늘 바로 값어치가 나오는 것"**: picgrep은 스크린샷 폴더 하나에 `-dark text:/Error 500/ @top` 한 줄, Kitesurf는 Docker 이미지에 Playwright `connectOverCDP` 한 줄, OpenMotion은 Cloud에서 템플릿 하나 `Recreate template`.
- **같이 쓰는 그림**: 회귀 테스트 스크린샷을 **Kitesurf**로 뽑고 → **picgrep**으로 "어두운 화면에 Error 500이 상단에 있는 것"만 골라 → 그 결과를 컨택트 시트로 리뷰. 영상 쪽은 **OpenMotion**으로 참조를 내 브랜드로 다시 짓고, 결과 MP4·이미지 자산을 다시 picgrep으로 검수한다. 셋 다 '모델에 넣기 전에 내 기계·내 Worker에서 먼저 거르고 만든다'는 쪽이다.

---

## 6. 오늘 함께 떠 있었지만 뺀 것

- **KeygraphHQ/shannon** — AGPL-3.0, **스타 55,984**·포크 6,607·열린 이슈 31, TypeScript, 2025-09-27 생성, 12-30 20:22 UTC 푸시, 오늘 TS 트렌딩 **1번째 +178**. *"Shannon is an AI pentester for web applications and APIs. It analyzes your source code, identifies attack vectors, and executes real exploits to prove vulnerabilities before they reach production."* **뺀 이유**: 12-14·15·16 글에서 이미 '자리 겹침·규모'로 뺀 저장소이고(12-16 기록 스타 54,440→오늘 55,984), 오늘의 새 변화가 확인되지 않는다. — `https://github.com/KeygraphHQ/shannon`
- **headroomlabs-ai/headroom** — Apache-2.0, **스타 82,864**·포크 6,604·열린 이슈 377, Python, 2026-01-07 생성, 12-31 19:43 UTC 푸시, 오늘 Python 트렌딩 **13번째 +61**. *"Compress tool outputs, logs, files, and RAG chunks before they reach the LLM. 20% fewer tokens for coding agents, 60-95% fewer tokens for JSON, same answers. Library, proxy, MCP server."* **뺀 이유**: 12-19·20 글에서 이미 '토큰 압축' 자리(12-20 `Caveman`·12-10 `Context Mode`)와 겹친다고 뺀 후보이고, 오늘은 +61로 작다. — `https://github.com/headroomlabs-ai/headroom`
- **google-gemini/gemini-api-cli** — Apache-2.0, **스타 6,300**·포크 468·열린 이슈 72, Go, 2026-04-29 생성, **마지막 푸시 12-23 20:38 UTC**, 오늘 Go 트렌딩 **5번째 +192**. *"An (experimental) CLI for the Gemini API"*. **뺀 이유**: 12-21 글에서 이미 '뺀 후보'로 기록돼 있고(당시 +74), 24~48시간 내 새 푸시가 아니다(12-23). — `https://github.com/google-gemini/gemini-api-cli`
- **MakazhanAlpamys/Soup** — Apache-2.0, **스타 11,497**·포크 1,896·열린 이슈 295, Python, 2026-02-20 생성, **마지막 푸시 12-25 21:00 UTC**, 오늘 Python 트렌딩 +36. *"Fine-tune LLMs from one YAML. Layer streaming trains an 8B model on a 4 GB laptop GPU."* **뺀 이유**: 최근 24~48시간 변화가 없고(12-25), 오늘 증가 +36. — `https://github.com/MakazhanAlpamys/Soup`
- **soxoj/maigret** — Python, **스타(오늘 목록 기준 미확인)·+134**, 오늘 전체 트렌딩 5번째. *"🕵️‍♂️ Collect a dossier on a person by username from 30K websites"* — 사용자 이름으로 30,000개 사이트를 훑는 OSINT 도구. **뺀 이유**: 새로 나온 도구가 아니고(사람 조사용 OSINT), 개발 도구 자리와 다르다. — `https://github.com/soxoj/maigret`
- **anomalyco/bleed** — MIT, **스타 960**·포크 59·열린 이슈 21, 2026-12-29 14:47 UTC 생성, 12-31 20:51 UTC 푸시. *"A design tool in your browser. Layout, photo editing, live shaders, and code on one canvas, for people and agents. Free, no account."* (Blood·WebAssembly·WebGPU, MCP). **뺀 이유**: 12-29·30·31 6절에서 이미 뺀 후보(Blood 생태계·디자인 도구 자리 겹침). — `https://github.com/anomalyco/bleed`
- **anomalyco/switchblade** — MIT, **스타 1,106**, C, 2026-12-28 21:47 UTC 생성. *"A native keyboard launcher for macOS, Windows, and Linux, written in Blood."* **뺀 이유**: 12-30 6절에서 이미 뺀 후보(Blood 생태계). — `https://github.com/anomalyco/switchblade`
- **s-kris/transfuse** — MIT, **스타 725**, Python, 2026-12-29 생성. *"A 1.9 MB API client for Mac, Windows and Linux. Imports Postman and Bruno collections. No account. Written in Blood."* **뺀 이유**: 12-30·31 6절에서 이미 뺀 후보(Blood 생태계). — `https://github.com/s-kris/transfuse`
- **matt-quant-heads-io/spool** — MIT, **스타 313**·포크 36·열린 이슈 7, Python(Rust 미들웨어), 2026-12-29 17:20 UTC 생성, 12-31 14:09 UTC 푸시. *"Spool is open-source Rust middleware for running AI agent swarms. Define a task in Python and switch protocols in YAML."* **뺀 이유**: 만 이틀 된 313★ 저장소이고 '멀티 에이전트 오케스트레이션' 자리는 12-21 `jcode`·12-26 `future-agi`·12-25 `multica`에서 반복돼 왔다. — `https://github.com/matt-quant-heads-io/spool`
- **colombo-77/Trapman** — Apache-2.0, **스타 1,306**·JavaScript, 2026-12-28 20:59 UTC 생성, 12-31 21:07 UTC 푸시. *"Endless honeypot maze for AI attack agents."* **뺀 이유**: AI 공격 에이전트를 속이는 허니팟 미로 — 흥미롭지만 지금 쓰는 개발 도구 자리(브라우저·이미지 검색·영상)가 아니고, 12-31 HN `ARTEX attacks and how to stop them`(178점)과 함께 보안 논쟁 쪽이다. — `https://github.com/colombo-77/Trapman`
- **thumanggors/cancut** — GPL-3.0, **스타 652**, Rust, 2026-12-28 04:40 UTC 생성, 12-31 19:58 UTC 푸시. *"Editor video open source untuk Windows dan Android, tanpa watermark \| Free video editor in Rust"*. **뺀 이유**: 'CapCut 대안' 자리는 12-13 `Concat` 글이 있고 오늘 `OpenMotion`과 겹친다. Windows·Android 전용. — `https://github.com/thumanggors/cancut`
- **yasirnoori/unslop-dashboard** — MIT, **스타 307**, CSS, 2026-12-31 07:01 UTC 생성. *"A Claude skill that turns a vibecoded dashboard into one that looks designed."* **뺀 이유**: UI 'AI 티' 제거 스킬 자리는 12-01 글·`impeccable`·`unslop`으로 이미 붐비고, 만 하루·307★이다. — `https://github.com/yasirnoori/unslop-dashboard`
- **hitrich/prodspan** — Apache-2.0, **스타 174**·포크 0·열린 이슈 0, TypeScript, **2026-12-31 11:09 UTC 생성**. *"Self-hosted product analytics for tracing customer feedback, releases and revenue risk to what you build next."* (ClickHouse·PostgreSQL) **뺀 이유**: 만 하루 안 된 저장소라 검증이 없고, 12-29 6절의 PostHog 대안 `openhawk` 자리와 겹친다. — `https://github.com/hitrich/prodspan`
- **ogentoai/bloodstat** — MIT, **스타 166**, JavaScript, 2026-12-31 01:14 UTC 생성. *"The PostHog alternative that is one program and a 2 MB download… Written in Blood."* **뺀 이유**: 하루 된 Blood 생태계 프로젝트. — `https://github.com/ogentoai/bloodstat`
- **Sstobo/bloodlathe** — MIT, **스타 243**, JavaScript, 2026-12-30 17:38 UTC 생성. *"A Blood language pipeline that converts images to 3d models with skeletons and procedural animation."* **뺀 이유**: Blood 생태계·만 하루. — `https://github.com/Sstobo/bloodlathe`
- **KarimElHannouti/IZANAGI** — 라이선스 `NOASSERTION`, **스타 109**, Python, 2026-12-30 10:18 UTC 생성. *"Turn a video of an animal or a person into a rigged, animated character in Maya."* **뺀 이유**: Maya 필수·109★·라이선스 불명. — `https://github.com/KarimElHannouti/IZANAGI`
- **Accio-org/SkyCUA** — Apache-2.0, **스타 148**, Python, 2026-12-30 15:14 UTC 생성. *"SkyCUA | Real-time computer use — act fast, think when needed."* **뺀 이유**: 컴퓨터 사용 에이전트 자리는 12-24 `freefall`·12-22 `NOCA`·12-26 제외 `skycua` 계열로 반복. — `https://github.com/Accio-org/SkyCUA`
- **Cafekery/Coffee** — 라이선스 `NOASSERTION`, **스타 100**, Rust, 2026-12-31 02:13 UTC 생성. *"A Rust UI framework for macOS and iOS."* · **jasonkneen/chadcn** — MIT, **스타 129**, C++, 2026-12-30 19:39 UTC 생성. *"Native and web UI in C++ with Qt 6 and WebAssembly."* **뺀 이유**: 둘 다 만 하루·100명대 초반. — `https://github.com/Cafekery/Coffee` · `https://github.com/jasonkneen/chadcn`
- **Zefan-Cai/LastKV** — MIT, **스타 722**, Python, 2026-12-30 04:50 UTC 생성. 설명(`description`)이 비어 있고 README 요지를 확인하지 못했다 — 확인되지 않은 것은 적지 않고 거른다. — `https://github.com/Zefan-Cai/LastKV`
- **DavidBellamy/claude-sift-beacon-evidence** — 라이선스 없음, **스타 480**, 2026-12-31 04:38 UTC 생성. HN 12-31에 두 번 올라 **1,334점(2댓글)·555점(520댓글)** — Anthropic Claude Desktop의 Sift·Glistening Summit·Umber Finch 관련 증거 저장소다(12-29 6절 Umber Finch 기록 참고). **뺀 이유**: 개발 도구가 아니라 조사 자료이고, 내용은 이 글에서 검증하지 않았다. — `https://github.com/DavidBellamy/claude-sift-beacon-evidence`
- **fr4gout/glide**(MIT, 188★, Windows 커서) · **MURAD135/TinyPaws**(176★, Windows 데스크톱 펫) · **Spynovastaple/Lossless-Scaling-Desktop**(1,155★, 라이선스 없음 — 유료 앱과 같은 이름) · **34306/jinsb**(921★, 라이선스 없음, "random injection tool") · **indahcajames65/wan-video-cost-comparison**(863★, 라이선스 없음, 스팸성 HTML) · **garden-36/cybernet-cli·cyberpulse-cli·cybervault-cli**(같은 작성자 3종) · **monteiro531/ferrous-scan·krab-shred**, **martinezehw992/kping·ksum·khex**, **BillMcneil7/PulseCheck-CLI·PortSentry·CryoSnap**(같은 작성자의 같은 날 신작들) — 개발 도구 자리와 다르거나 스팸·검증 불가로 거름.
- **오늘 트렌딩 상단의 이미 다룬 것들(12-31 23:19~23:20 UTC 기준)**: **전체** — 0x0funky/agent-sprite-forge(+1,251 — 12-26 글) · mattpocock/skills(+1,482 — 12-06·07 글) · **KeygraphHQ/shannon**(1위 +178 — 위) · opendatalab/MinerU(+971 — 12-27 글) · soxoj/maigret(+134 — 위) · firecrawl/firecrawl(+1,192 — 표준) · shinyobjectz/raea(+430 — 12-30 글) · hatchet-dev/hatchet(+22 — 오래된 워크플로 엔진) · bytedance/deer-flow(+403 — 12-30 6절) · physicsdolphin/nv-uefi-unlocker(+1,777 — 12-31 6절) · OpenBMB/MiniCPM-o(+208 — 모델 저장소); **TypeScript** — shannon · firecrawl · raea · Bennettxai/FounderOS(4위 +217 — 12-29 6절) · cursor/plugins(5위 +2,121 — 12-31 글) · motiondivision/motion(6위 +107 — 표준) · withastro/astro(7위 +45 — 표준) · l0ng-ai/openidea(8위 +219 — 12-31 6절) · nocobase/nocobase(9위 +23 — 기존) · **nexu-io/openmotion(10위 +105 — 오늘 4절)** · EthanYoQ/Pagekin(11위 +108 — 중국어 AI 소설 작성 앱) · **cloudflare/kitesurf(12위 +172 — 오늘 2절)** · ruvnet/ruflo(13위 +134 — 12-29 6절) · mastra-ai/mastra(14위 +13 — 기존) · morluto/rea(15위 +1,408 — 12-28 6절); **Python** — agent-sprite-forge · MinerU · maigret · deer-flow · MiniCPM-o · Soup(6위 +36 — 위) · Moltskin-Browser(7위 +586 — 12-27·28 6절) · ZhuLinsen/daily_stock_analysis(8위 +243 — 주식 분석) · huggingface/speech-to-speech(9위 +214 — 음성 에이전트) · hermes-agent(10위 +676 — 제외 이력) · VoxCPM(11위 +767 — 12-29 6절) · Decepticon(12위 +1,524 — 12-16 글) · headroom(13위 +61 — 위) · unsloth(+334 — 표준) · last30days-skill(15위 +200 — 12-09 글) · Akkudoktor-EOS/EOS(+15); **Rust** — nv-uefi-unlocker · LadybirdBrowser/ladybird(+265 — 기존 브라우저) · pbakaus/impeccable(+980 — 기존 아카이브) · longbridge/nsh(+96 — 12-31 6절) · jub0t/Concat(+425 — 12-13 글) · thtbee/nectarlink(+128 — 12-31 6절) · dmtrKovalenko/fframes(+220 — 12-07 글) · harry0703/MangoDisk(8위 +163 — 디스크 정리) · storytold/gridcraft(+34 — Rust 스프레드시트); **Go** — hatchet · BaaRai/ARTEX(+1,354 — 12-13 글) · jiwoochris/artex-global(+33) · meshery/meshery(+30) · runkids/skillshare(+24 — 12-30 6절) · **google-gemini/gemini-api-cli(5위 +192 — 위)** · infiniflow/ragflow(+467 — 표준) · google/osv-scanner(+310 — 표준 취약점 스캐너) · t8y2/motty(+304 — 12-30 6절) · pingcap/tidb · binwiederhier/ntfy(+40) · RuoJi6/ARTEX(+68) · Silo-Server/silo-server(+14) · multica-ai/multica(+156 — 12-25 6절) · AlexxIT/go2rtc · gateway-api · gogs · loft-sh/vcluster · henrygd/beszel(+45) · go-gost/gost; **JavaScript** — cloudflare/security-audit-skill(+202 — 12-12 글) · poteto/hiring-without-whiteboards(+120) · Ebony-Vinyl/dsh-our-free-model(+505 — 170+ 모델 무료 라우팅 게이트웨이, 12-26·12-28 제외 계열과 겹침) · coreyhaines31/marketingskills(+717 — 12-24 글) · HeyPuter/everything(+515 — 12-28 6절) · decolua/9router(+37) · schlagmichdoch/PairDrop(+9) · Leonxlnx/taste-skill(+520 — 12-01 글) · bilawalsidhu/gods-eye-view(+204 — 확인 안 함) · citrolabs/ego-lite(+178 — 12-23 글) · louislam/uptime-kuma(+56); **Shell** — mattpocock/skills · obra/superpowers(+662 — 12-06 글) · open-saas-directory/awesome-native-macosx-apps(+48) · czlonkowski/n8n-skills(+7) · kunchenguid/firstmate(+18 — 12-31 6절) · nvm-sh/nvm · omacom/omarchy(+41) · bin456789/reinstall(+40) · pyenv/pyenv · assafdori/bypass-mdm(+17) · a2aproject/A2A · ophub/amlogic-s9xxx-armbian · Donchitos/Claude-Code-Game-Studios(+131 — 12-26 6절) · tw93/Mole(+80); **HTML** — kaankiziltug/logo-design-skill(+113 — 12-31 6절) · OWASP/Top10 · cathrynlavery/diagram-design(+144 — 12-28 6절) · home-assistant.io · PKUanonym/REKCARC-TSC-UHT · uiverse-io/galaxy(+14); **C/C++** — FreeRTOS·valkey·armory3d/armory(+26)·obs-studio(+90)·opa334/Dopamine·FRRouting·tmux·redis·zlib·Genymobile/scrcpy(+147) · lemonade-sdk/lemonade(+14)·opencv·apache/arrow·alibaba/MNN·OrcaSlicer·nlohmann/json·78/xiaozhi-esp32(+83)·Evil-M5Project·cross-platform-llm-client·AI-on-the-edge-device·ESP32Marauder·jesdga95/basalt(6위 +219 — 확인 안 함); **Jupyter** — microsoft/ai-agents-for-beginners(+90)·karpathy/nn-zero-to-hero(+47)·anthropics/claude-cookbooks(+45) 등. 표준 도구는 표준이라는 이유로 뺐다.
- **HN 12-30~31 상위 글은 대부분 뉴스·논쟁이었다** — *"ChatGPT Desktop uploads local code with training and analytics off"*(1,240점·443댓글, 12-31 15:01 UTC) · *"Claude Sift Beacon Evidence"*(1,334·2 및 555·520, 12-31) · *"Grok 5"*(500·353, 20:43 UTC) · *"Anthropic replaced the spyware Umber Finch with another: Glistening Summit"*(596·157) · *"Tell HN: Happy New Year"*(675·239, 10:11 UTC) · *"Most frontier labs are tracking you, and you cannot stop them"*(420·207) · *"OpenAI Lost More Money in 3 Months…"*(245·250) · *"Every new Democrat in the House has campaign money from people at Anthropic"*(297·170) · *"River-1-Base: 2.66T-parameter open-weight model"*(424·92) · *"Opus 5.6 refuses to engage in jokes about Anthropic or Dario"*(230·99) · *"US enacts first law banning prediction market contracts tied to war, terrorism"*(392·248) · *"Niri 26.12 Released"*(166·77) · *"Home Assistant, beyond the light switch"*(133·79) · *"Nimony 6.0.0 – The final evolution of Nim"*(136·37) · *"'Good Enough' Local Inference on Mac"*(235·143) · *"9,502 programming languages in one self-reproducing loop"*(152·100) · *"Performance Prompts"*(290·51 — Brendan Gregg 블로그) · *"Please Do Not Install Code Generated by LLMs into GNU Packages"*(99·107, gnu.org) · *"Computer, Please"*(331·110, computerplease.dev) · *"Anchorsort: Simple Stable In-Place O(n log n) Sorting"*(79·13) · *"Packages.ubuntu.com certificate expired on 12/30/2026"*(123·62) · *"ARTEX attacks and how to stop them"*(178·96) · *"Google treated consent as a 'speed bump'…"*(92·33) · *"Withings reverses banning GrapheneOS after pressure"*(206·57, 12-30) · *"RSS is the modern web…"*(473·207, 12-30) · *"Terminal Graphics Kit"*(212·117, 12-30, tgk.dev — 12-31 6절에서 이미 뺌) · *"Nobody asked for this AI future"*(200·229, 12-30) · *"Cryptographic Algorithm Transitions"*(694·435) · *"Running Windows NT on a PlayStation 2"*(114·90) · *"When models prefer what humans strongly reject"* arXiv(134·48) · *"Two disjoint Riemann Hypothesis proofs in constantterm/gln"*(106·66). **개발 도구로 HN 상위에 오른 건 12-31 `Show HN: Picgrep`(201·39 — 오늘 3절)뿐이고, 나머지 흐름은 Anthropic 프라이버시 논쟁·모델 발표·정치 뉴스다.**

---

## 7. 참고 링크

- cloudflare/kitesurf: https://github.com/cloudflare/kitesurf · https://kitesurf.dev/ · https://blog.cloudflare.com/kitesurf/ (2026-08-06) · https://blog.cloudflare.com/kitesurf-open-source/ (2026-11-13) · https://developers.cloudflare.com/changelog/post/2026-11-12-kitesurf-open-source/ · https://developers.cloudflare.com/changelog/post/2026-12-04-kitesurf-updates/ · https://www.infoq.com/news/2026/12/cloudflare-kitesurf-open-source/ · `README.md` · `LICENSE`(Apache-2.0) · `NOTICE` · `docker/` · `packages/` · 이미지 https://ghcr.io/cloudflare/kitesurf · HN 49208393 https://news.ycombinator.com/item?id=49208393 · HN 50495105 https://news.ycombinator.com/item?id=50495105 · HN 51119271 https://news.ycombinator.com/item?id=51119271 · X @CatKingAC https://x.com/CatKingAC/status/2138378044595208568 · @chessxyz https://x.com/chessxyz/status/2138139015304081471 · @shimesaba_type0 https://x.com/shimesaba_type0/status/2138125984528474209 · @flaviocopes https://x.com/flaviocopes/status/2138318959560790297 · @grok https://x.com/grok/status/2138232948029522103 · @grok https://x.com/grok/status/2138203383118938621 · @grok https://x.com/grok/status/2138047049287209344 · @peri_scope_ai https://x.com/peri_scope_ai/status/2138762221568029065 · @suchagreatthing https://x.com/suchagreatthing/status/2138721252638413257 · @CharlieQ001 https://x.com/CharlieQ001/status/2138703856338907231
- sunmodza/picgrep: https://github.com/sunmodza/picgrep · https://sunmodza.github.io/picgrep/ · https://news.ycombinator.com/item?id=51129845 · MCP Registry https://registry.modelcontextprotocol.io/v0/servers?search=io.github.sunmodza/picgrep · Glama https://glama.ai/mcp/servers/sunmodza/picgrep · `README.md` · `PRIVACY.md` · `SECURITY.md` · `LICENSE`(MIT) · `docs/PACKS.md` · `docs/AGENTIC_BENCHMARK.md` · `docs/COMPARISON.md` · `docs/BENCHMARKS.md` · `docs/ARCHITECTURE.md` · 릴리스 https://github.com/sunmodza/picgrep/releases/tag/v0.3.4 · X @ZharaLabs https://x.com/ZharaLabs/status/2138639848240304435 · @xutadi https://x.com/xutadi/status/2138674880254001231 · @zyvre_ic https://x.com/zyvre_ic/status/2138723170014138781 · @betterhn20 https://x.com/betterhn20/status/2138719916584845374 · @ElouardiMusta https://x.com/ElouardiMusta/status/2138726813278883869 · @betterhn50 https://x.com/betterhn50/status/2138734471369138317
- nexu-io/openmotion: https://github.com/nexu-io/openmotion · https://open-design.ai/motion/ · https://open-design.ai/templates/ · https://github.com/nexu-io/open-design · `README.md` · `LICENSE` · `studio/LICENSE`(Apache-2.0) · `package.json` · `docs/install.md` · `docs/agent-adapters.md` · `docs/motion-md.md` · `docs/motion-package-spec.md` · `docs/repository-storage.md` · `skills/openmotion/SKILL.md` · 릴리스 https://github.com/nexu-io/openmotion/releases/tag/v0.2.1 · Claude Motion GA https://claude.com/changelog/claude-motion-is-now-generally-available · Claude Motion 베타 https://claude.com/changelog/claude-dashboards-and-motion-beta · Anthropic 도움말 https://support.claude.com/en/articles/17454997-get-started-with-claude-motion.md · X @0xjada1 https://x.com/0xjada1/status/2137877132713848982 · @lnglnghi25230 https://x.com/lnglnghi25230/status/2138562617639919903 · @michey0495 https://x.com/michey0495/status/2138569858988326996 · @michey0495 https://x.com/michey0495/status/2138569861433565335 · @Curingieul https://x.com/Curingieul/status/2138627978699624713 · @Curingieul https://x.com/Curingieul/status/2138627976090808333 · @aitrendings https://x.com/aitrendings/status/2138636520630239742 · @Torerone https://x.com/Torerone/status/2138651499769323713 · @lunkertw https://x.com/lunkertw/status/2138655175241781709 · @leungpat https://x.com/leungpat/status/2138657072145469716
- 6절 참고: KeygraphHQ/shannon https://github.com/KeygraphHQ/shannon · headroomlabs-ai/headroom https://github.com/headroomlabs-ai/headroom · google-gemini/gemini-api-cli https://github.com/google-gemini/gemini-api-cli · MakazhanAlpamys/Soup https://github.com/MakazhanAlpamys/Soup · soxoj/maigret https://github.com/soxoj/maigret · anomalyco/bleed https://github.com/anomalyco/bleed · anomalyco/switchblade https://github.com/anomalyco/switchblade · s-kris/transfuse https://github.com/s-kris/transfuse · matt-quant-heads-io/spool https://github.com/matt-quant-heads-io/spool · colombo-77/Trapman https://github.com/colombo-77/Trapman · thumanggors/cancut https://github.com/thumanggors/cancut · yasirnoori/unslop-dashboard https://github.com/yasirnoori/unslop-dashboard · hitrich/prodspan https://github.com/hitrich/prodspan · ogentoai/bloodstat https://github.com/ogentoai/bloodstat · Sstobo/bloodlathe https://github.com/Sstobo/bloodlathe · KarimElHannouti/IZANAGI https://github.com/KarimElHannouti/IZANAGI · Accio-org/SkyCUA https://github.com/Accio-org/SkyCUA · Cafekery/Coffee https://github.com/Cafekery/Coffee · jasonkneen/chadcn https://github.com/jasonkneen/chadcn · Zefan-Cai/LastKV https://github.com/Zefan-Cai/LastKV · DavidBellamy/claude-sift-beacon-evidence https://github.com/DavidBellamy/claude-sift-beacon-evidence · fr4gout/glide https://github.com/fr4gout/glide · MURAD135/TinyPaws https://github.com/MURAD135/TinyPaws · Accio-org/SkyCUA · tgk.dev https://www.tgk.dev/ · computerplease.dev https://computerplease.dev/
- 오늘의 원자료: GitHub 트렌딩 https://github.com/trending (전체·TypeScript·Python·Rust·Go·JavaScript·Shell·HTML·C·C++·Jupyter Notebook, 2026-12-31 23:19~23:20 UTC 읽음) · GitHub 검색 API `created:>2026-12-29 stars:>80`·`created:>2026-12-27 stars:>200` (gh api, 12-31 23:2x UTC) · Hacker News Algolia https://hn.algolia.com/api/v1/search_by_date · X `xsearch`(2026-12-29~2027-01-01 창)
- 같은 주제의 지난 글: 12-31 cursor/plugins·SkillSpector·Wet Pixels · 12-30 Blood·raea·mcp-use · 12-29 AutoRAG·claymation·feynman · 12-28 Agent Reach·funes·Lusor · 12-27 OpenResearch·MinerU·wondelai/skills · 12-26 dsh-Go·agent-sprite-forge·future-agi · 12-25 sandbox-runtime·demolab·paywall-expert · 12-24 freefall·zerolang·walk-in-skill · 12-23 open-code-review·ego-lite·Pi · 12-22 MengTo/Skills·NOCA·agent-governance-toolkit · 12-21 ECC·jcode·reverse-api-engineer · 12-20 caveman·Pascal Editor·Mimik · 12-19 cinetic·cloudroom·anarlog · 12-18 gemini-skills·magpie·Humanoit · 12-17 claude-code-best-practice·explainer-video·Physika · 12-16 Skill Seekers·Decepticon·Horizon · 12-15 TokenEconomizer·blender-skills·youtube-agent-skill · 12-14 claude-animated-shorts·wigolo·llmfit · 12-13 Concat·ARTEX·pixelcore · 12-12 pstack·Ponytail·Cloudflare security-audit·GenOffice · 12-11 tear·Hindsight·threejs-game-skills · 12-10 Context Mode·awesome-design-md·ffmpeg-skill · 12-09 Orca·oMLX·last30days · 12-08 AutoClip·Chrome DevTools MCP·Archify · 12-07 fframes·Forma·OpenUI · 12-06 Claude Code·Codex 인기 스킬·플러그인 · 12-05 사내 코드·메신저 온보딩 29선 · 12-01 Leonxlnx/taste-skill·UI UX Pro Max
