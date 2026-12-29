---
image: "https://flylikeb.github.io/archive/assets/covers/agent-workflows.webp"
title: "언어는 피로 새로 쓰고 · 화면은 내 GPU가 렌더하고 · MCP 앱은 한 프레임워크로 낸다 — Blood · raea · mcp-use (2026-12-30)"
archive_category: agent-workflows
date: 2026-12-30
summary: "Anomaly(OpenCode 팀)가 12-12 공개한 에이전트 시대의 시스템 프로그래밍 언어 anomalyco/blood(MIT, C, 스타 23,145, 12-12 생성 — 12-24 6절에서 zerolang을 골라 보류했던 저장소가 6일 만에 7,268→23,145로 세 배 넘게 늘었다, v0.0.26 12-28 19:13 UTC·릴리스 8개 — `curl -fsSL https://blood-lang.org/install.sh | sh`, 자기호스팅 컴파일러로 네이티브+WebAssembly, 증분 체크(자기 360만 줄에서 한 줄 변경 ~0.2초, 저장소 주장), `needs` 서비스 주입 테스트·속성 기반 테스트·모델 체킹·소유권 검사(GC·수명 파라미터 없음)·구조적 동시성·`@derive`, ui·tui·sql·bsqlite·pg·http·grpc·tui 등 내장 패키지, `skills/blood/SKILL.md` 에이전트 스킬, 사용 데이터 전송·자동 업데이트 확인 없음 — pre-alpha·1.0 전 하위 호환 없음·암호/TLS 감사 안 됨·운영 금지·열린 이슈 3,823·외부 PR 미수용·저장소 약 229 MB), 에이전트가 React·TypeScript로 쓰고 자기 GPU가 렌더하는 Render Anything Engine shinyobjectz/raea(FSL-1.1-ALv2, TypeScript+Rust·Bevy, 스타 7,729, 오늘 GitHub 트렌딩 전체 5번째·TypeScript 1번째 +222, 10-18 생성·v2.0.0-rc1 12-29 05:33 UTC 프리릴리스·릴리스 47개·마지막 안정 v0.2.0 12-13 — `curl -fsSL https://raea.io/install | sh`가 `~/.claude/skills`에 스킬 설치, Claude 플러그인 `/plugin install raea --marketplace shinyobjectz/raea`, TSX 컴포지션 `raea render hello.tsx -o hello.mp4`·`raea play`·`raea check`·`raea cut`·`raea export-game`·`raea guide`·`raea context`, 영상·모션·3D(Bevy 0.20·glTF·가우시안 스플랫·R3F/three.js 컴포넌트)·게임·사운드, Mac의 폴더·드라이브·Apple Photos를 로컬 검색하는 Index, 텔레메트리·크래시 리포트·업데이트 확인 없음·`RAEA_OFFLINE=1`, `raea bug`는 경로·이메일·키를 지워 단어만 전송 — FSL은 경쟁 제품 금지·각 버전 2년 뒤 Apache-2.0, 앱은 특히 Linux/Windows 불안정·macOS는 Apple Silicon), MCP 서버와 ChatGPT·Claude용 MCP 앱을 한 프레임워크로 내는 mcp-use/mcp-use(MIT, TypeScript, 스타 11,115, v2.15.0 12-29 20:25 UTC·npm mcp-use 2.15.0·Node ≥22.22.2·주간 다운로드 56,910, 2025-03-28 생성·기여자 tonxxd·pietrozullo·khandrew1·Pederzh — `npx -y create-mcp-use-app@latest`·`mcp-use dev --tunnel`·Inspector·`mcp-use screenshot`·React Views `useCallTool`·`useModelContext`·OAuth 어댑터, 2.15.0에서 실험적 MCP Tasks(프로토콜 2026-07-28), Python 패키지, 자체 벤치 10,982 ops/s·설치 74.4 MiB 주장 — 벤치 자체 주장·기본 배포는 Manufact·터널은 관리 릴레이·v1→v2 마이그레이션 필요·열린 이슈 155) — 2026-12-30 08:22~08:45 KST에 저장소·라이선스·스타·릴리스·설치·주의점을 직접 확인했다. xsearch는 7회 조회 모두 정상 동작했다. bytedance/deer-flow·t8y2/motty·BytePioneer-AI/codex-host·kingcharleslzy-ai/dsh-purge·TencentCloud/CubeSandbox·runkids/skillshare·andrew-babo/gflow4ai·vercel-labs/skills·ibelick/ui-skills·JLSteenwyk/iris·Marlin-4B·Kanti TTS 등은 6절에 근거와 뺀 이유를 적었다."
tags: ["Blood", "anomalyco/blood", "Anomaly", "OpenCode", "프로그래밍 언어", "시스템 프로그래밍", "WebAssembly", "refinement types", "소유권", "구조적 동시성", "속성 기반 테스트", "모델 체킹", "blood-lang.org", "C", "MIT", "에이전트 스킬", "SKILL.md", "raea", "shinyobjectz/raea", "Render Anything Engine", "Bevy", "Rust", "React", "TypeScript", "three.js", "React Three Fiber", "게임 엔진", "모션 그래픽", "영상 렌더", "FSL-1.1-ALv2", "에이전트 스킬", "Claude Code 플러그인", "mcp-use", "mcp-use/mcp-use", "MCP", "MCP Apps", "MCP Tasks", "ChatGPT plugin", "Claude connector", "React Views", "Inspector", "Manufact", "create-mcp-use-app", "MIT", "TypeScript", "bytedance/deer-flow", "t8y2/motty", "BytePioneer-AI/codex-host", "dsh-purge", "CubeSandbox", "skillshare", "gflow4ai", "after-effects-mcp", "switchblade", "transfuse", "bleed", "bloodpdf", "youngblood", "awesome-blood", "blood-native", "bloodshot", "vercel-labs/skills", "ibelick/ui-skills", "JLSteenwyk/iris", "marlin", "Kanti TTS"]
---

# 언어는 피로 새로 쓰고 · 화면은 내 GPU가 렌더하고 · MCP 앱은 한 프레임워크로 낸다 — Blood · raea · mcp-use (2026-12-30)

- **무엇을 정리했나**: 2026-12-29~30 사이 GitHub 트렌딩·X·Hacker News에서 새로 당겨진 것 중, (1) **Anomaly(OpenCode 팀)가 12-12 공개한 새 프로그래밍 언어 `Blood`**(`anomalyco/blood`) — 12-24 6절에서 같은 물결의 `zerolang`을 골라 보류했던 저장소인데, 그 뒤 6일 만에 스타가 7,268 → 23,145로 늘고 오늘 12-29 X에서 새 웹 프레임워크·생태계 소식이 이어졌다, (2) **에이전트가 React·TypeScript로 쓰고 자기 GPU가 렌더하는 Render Anything Engine `raea`**(`shinyobjectz/raea`) — 오늘 GitHub 트렌딩 전체 5번째·TypeScript 1번째(+222), v2.0.0-rc1이 12-29 05:33 UTC에 올라왔다, (3) **MCP 서버와 ChatGPT·Claude용 MCP 앱을 한 프레임워크로 내는 `mcp-use`**(`mcp-use/mcp-use`) — v2.15.0이 12-29 20:25 UTC에 나왔고 실험적 MCP Tasks가 붙었다. 자리가 서로 겹치지 않는 셋을 골랐다(새 언어 / 렌더 엔진 / MCP 프레임워크).
- **확인 시각**: 2026-12-30 08:22~08:45 (KST) = 2026-12-29 23:22~23:45 (UTC). 스타·포크·워처·열린 이슈·라이선스·생성일·최근 푸시·최근 커밋·릴리스·기여자·저장소 크기·주 언어·토픽은 **08:31 KST(23:31 UTC) `gh api` 스냅샷**이고, 트렌딩 순위·'+오늘' 증가분은 **08:24 KST(23:24 UTC) `github.com/trending`**의 전체·TypeScript·Python·Rust·Go·JavaScript·Shell·HTML·C++·Jupyter Notebook 일간 목록에서 읽었다. HN 수치는 08:30 KST 무렵 Algolia API 값이다. GitHub 검색 API는 인증 `gh api search`가 *"GitHub request address is not permitted for credential use"*(HTTP 403)로 막혀 같은 때 **익명 curl**로 `created:>2026-12-27 stars:>20`을 조회했다. 세 저장소의 `README`·`LICENSE`·릴리스 노트·`skills/blood/SKILL.md`·npm registry·일부 X 게시물·웹페이지는 직접 열어 확인했다.
- **표기**: **저장소 주장**은 README·문서·릴리스 노트에 적힌 값, **제3자**는 다른 사람이 쓴 X 게시물·HN의 값, **직접 확인**은 이 글에서 API·저장소 파일로 확인한 값이다. 벤치마크·속도·정확도 수치는 전부 **만든 쪽이 밝힌 값**이며 이 글에서 재현한 것이 아니다.
- **X 검색은 이번 실행에서 정상 동작했다** — `xsearch`를 7회 조회(2026-12-26~30 창)해 모두 ok를 받았고 403·ReadTimeout·service_down이 없었다. Blood·raea·mcp-use 관련 게시물을 확인했고, 게시물에 적힌 수치 주장(별 수·벤치 등)은 검증하지 않고 출처를 밝혀 인용만 했다. X 검색은 인기순·전수 수집이 아니라 **키워드 검색 결과**다.
- **중복 제외**: 이미 다룬 것은 뺐다 — 오늘 목록에 다시 올라온 **0x0funky/agent-sprite-forge**(전체 1위 +2,028 — 12-26 글)·**BitterSecurity/Decepticon**(전체 2위 +2,514 — 12-16 글)·**Thysrael/Horizon**(전체 3위 +1,223 — 12-16 글)·**Panniantong/Agent-Reach**(전체 7위 +1,682 — 12-28 글)·**thisnick/agent-wechat**(전체 4위 +1,875 — 12-28 6절)·**mattpocock/skills**(전체 8위 +1,073 — 12-06·12-07 글)·**pbakaus/impeccable**(전체 9위 +528 — 기존 아카이브)·**HeyPuter/everything**(전체 10위 +865 — 12-28 6절)·**NousResearch/hermes-agent**(전체 11위 +365 — 제외 이력)·**pingdotgg/t3code**(TS 17위 +1,412 — 12-25 6절)·**lusor-ai/lusor**(TS 2위 +816 — 12-28 글)·**anhao/ai-pose-gallery-zh**(TS 3위 +425 — 12-28 6절)·**heygen-com/hyperframes**(TS 7위 +715 — 12-28 6절)·**Bennettxai/FounderOS**(TS 6위 +169 — 12-29 6절)·**thesysdev/openui**(TS 10위 +441 — 12-07 글)·**tashfeenahmed/freellmapi**(TS 11위 +396 — 12-29 6절)·**ruvnet/ruflo**(TS 12위 +89 — 12-29 6절)·**tobi/qmd**(TS 14위 +48 — 12-20 글)·**agegr/pi-web**(TS 15위 +82 — 12-26 6절)·**Alishahryar1/free-claude-code**(Python 7위 +219 — 기존 아카이브)·**OpenBMB/VoxCPM**(Python 8위 +861 — 12-29 6절)·**usestrix/strix**(Python 10위 +268 — 12-23 글)·**yushui2022/Moltskin-Browser**(Python 11위 +500 — 12-27·28 6절)·**opendatalab/MinerU**(Python 12위 +1,150 — 12-27 글)·**BaaRai/ARTEX**(Go 2위 +1,653 — 12-13 글)·**t8y2/dbx**(Rust 5위 +193 — 12-18 6절)·**zalify/offdesk**(Rust 7위 +107 — 12-26 6절)·**flectar/mail**(Rust 6위 +186 — 12-29 6절)·**akitaonrails/ai-memory**(Rust 10위 +34 — 12-19 기존 확인)·**addyosmani/agent-skills**(JS 2위 +235 — 12-07 글)·**coreyhaines31/marketingskills**(JS 4위 +327 — 12-24 글)·**DaxPerera/after-effects-mcp**(JS 5위 +71 — 12-29 6절)·**cloudflare/security-audit-skill**(JS 6위 +289 — 12-12 글)·**affaan-m/ECC**(JS 7위 +742 — 12-21 글)·**msitarzewski/agency-agents**(Shell 2위 +327 — 12-26 6절)·**obra/superpowers**(Shell 3위 +562 — 12-06 글)·**wondelai/skills**(Shell 4위 +184 — 12-27 글)·**Donchitos/Claude-Code-Game-Studios**(Shell 5위 +170 — 12-26 6절)·**cathrynlavery/diagram-design**(HTML 1위 +243 — 12-28 6절)·**open-knowledge-format/open-knowledge-format**(HTML 5위 +17 — 12-29 6절)·**op7418/guizang-ppt-skill**(HTML 8위 +44 — 12-22 6절)·**google/or-tools**(C++ 1위 +569 — 12-27 6절) 같은 것. **remotion-dev/remotion**·**langfuse/langfuse**·**google/filament**·**jrouwe/JoltPhysics**·**infiniflow/ragflow**·**PixarAnimationStudios/OpenUSD**·**sqlc-dev/sqlc**·**meshery/meshery**·**projectdiscovery/nuclei**·**jgraph/drawio**·**liabru/matter-js**·**OpenRCT2/OpenRCT2**·**nlohmann/json** 같은 표준 도구도 뺐다. **bytedance/deer-flow**·**t8y2/motty**·**BytePioneer-AI/codex-host**·**kingcharleslzy-ai/dsh-purge**·**TencentCloud/CubeSandbox**·**runkids/skillshare**·**andrew-babo/gflow4ai**·**vercel-labs/skills**·**ibelick/ui-skills**·**LottieFiles/motion-design-skill**·**JLSteenwyk/iris** 등은 6절에 근거와 뺀 이유를 적었다. **anomalyco/blood는 12-24 6절에서 보류했던 저장소**인데, 그 뒤 6일 동안 스타가 세 배 넘게 늘고 릴리스 8개·오늘 X 화제가 이어져 이번에 정면으로 다룬다(6절에도 그 경위를 적었다).
- **성격**: 순위나 통계가 아니다. 24~48시간 안에 확인된 것 중 성격이 겹치지 않는 셋을 골라, "무엇을 대체하고, 어떻게 깔고, 어디서 깨지는지"만 적었다.

---

## 1. 한 줄 결론

- 셋은 서로 다른 자리에 놓인다. **Blood는 '피로 새로 쓰는 언어'다** — Anomaly가 만든 시스템 프로그래밍 언어로 C로 쓴 자기호스팅 컴파일러가 네이티브와 WebAssembly로 컴파일하고, 증분 체크·서비스 주입 테스트·속성 기반 테스트·모델 체킹·소유권 검사·구조적 동시성·`@derive`를 언어에 넣었으며, `ui`·`sql`·`http` 같은 첫-party 패키지와 `skills/blood/SKILL.md` 코딩 에이전트 스킬을 같은 저장소에 둔다. **raea는 '에이전트가 쓰고 내 GPU가 렌더하는 엔진'이다** — React·TypeScript TSX로 쓴 컴포지션을 Rust·Bevy 기반 엔진이 GPU로 렌더해 영상·모션 그래픽·3D·게임·사운드로 뽑고, `curl raea.io/install` 한 줄이 `~/.claude/skills`에 스킬을 넣는다. **mcp-use는 'MCP 앱을 한 번에 굽는 프레임워크'다** — TypeScript 서버 프레임워크, React 뷰(MCP Apps), CLI·Inspector·스크린샷 검증·터널·OAuth 어댑터·호스팅 배포를 한 묶음으로 준다.
- **라이선스**: Blood는 **MIT**(`LICENSE`, Copyright (c) 2026 Anomaly). raea는 **FSL-1.1-ALv2**(`LICENSE`, Functional Source License 1.1, ALv2 Future License, Copyright 2026 Shane Murphy) — 오픈소스 라이선스가 아니라 **소스 공개 라이선스**다. 경쟁 제품에 쓰는 것만 막고, **각 버전은 출시 2년 뒤 Apache-2.0으로 바뀐다**(README·LICENSE 직접 확인). mcp-use는 **MIT**(`LICENSE`).
- **\"값을 치르는 자리\"가 셋 다 다르다.** Blood는 **도구·컴파일러 모두 무료(MIT)** — 비용은 코딩 에이전트의 토큰과 내 CPU/메모리뿐이고 사용 데이터·업데이트 확인 전송이 없다. raea는 **앱과 엔진이 무료, 계정 없이 동작** — Pro(클라우드 저장소·컴퓨터 간 검색·퍼블리싱)와 Team(최대 5명)이 유료, `raea gen`처럼 외부 모델을 부르면 그 제공자 키 요금, 로컬 모델(폴리·악기)은 내 GPU. mcp-use는 **프레임워크 무료(MIT)** — 기본 배포 명령 `npm run deploy`가 회사(Manufact)의 호스팅으로 가고, `--tunnel`은 `@mcp-use/tunnel`의 관리 릴레이를 거친다. 셀프호스팅 가이드도 있다.
- **\"오늘 뜬 것\"의 근거가 셋 다 다르다.** raea는 오늘 **GitHub 트렌딩 전체 5번째·TypeScript 1번째(+222)**에 **v2.0.0-rc1(12-29 05:33 UTC)**·X 게시물 6건 이상. Blood는 오늘 GitHub 트렌딩 목록에는 없지만 **X에서 12-29 저녁~밤(UTC) 게시물이 잇달았고**(새 웹 프레임워크를 다룬 The New Stack 글 22:00 UTC 포함), **v0.0.26(12-28 19:13 UTC)**·12-29 22:58 UTC까지 커밋·**12-22 HN 645점**. mcp-use는 오늘 GitHub 트렌딩에는 없고 **v2.15.0 릴리스(12-29 20:25 UTC)**와 **X 게시물 2건(12-29 12:37·23:26 UTC)**이 근거다.
- **유지보수 온도**: Blood는 2026-12-12 생성(17일) · **릴리스 8개**(v0.0.19 12-22 20:38 UTC → v0.0.26 12-28 19:13 UTC, 거의 날마다) · 최근 커밋 12-29 22:58 UTC `511b481` · 기여자 `kitlangton` 4,024커밋·`hearnadam` 921 · 열린 이슈 3,823. raea는 2026-10-18 생성(72일) · **릴리스 47개**(최신 v2.0.0-rc1 12-29 05:33 UTC 프리릴리스, 마지막 안정 v0.2.0 12-13 15:45 UTC) · 최근 main 커밋 12-27 21:49 UTC `5f761ae`(푸시는 12-29 18:02 UTC) · 기여자 `shinyobjectz` 2,269커밋(외 최대 13) · 열린 이슈 19. mcp-use는 2025-03-28 생성 · 오늘 `mcp-use@2.15.0`·`@mcp-use/inspector@20.6.0`·`@mcp-use/client@2.7.0`·`@mcp-use/cli@5.7.1`·`@mcp-use/agent@2.0.32` 다섯 패키지 동시 릴리스(직전 안정 12-18) · 최근 커밋 12-29 20:13 UTC `0177a7d` · 기여자 `tonxxd` 490커밋·`pietrozullo` 414·`khandrew1` 276·`Pederzh` 97 · 열린 이슈 155.

| | anomalyco/blood | shinyobjectz/raea | mcp-use/mcp-use |
|---|---|---|---|
| 하는 일 | 에이전트 시대의 시스템 프로그래밍 언어 — 네이티브·WebAssembly로 컴파일, 언어에 테스트·소유권·동시성 내장 | 에이전트가 React·TypeScript로 쓴 장면을 내 GPU로 렌더하는 영상·모션·3D·게임 엔진 | MCP 서버와 ChatGPT·Claude용 MCP 앱(React 뷰)을 한 프레임워크로 개발·검사·배포 |
| 형태 | C 자기호스팅 컴파일러 + 표준 라이브러리 + 첫-party 패키지(ui·sql·http 등) + `blood` CLI + 언어 서버 + 에디터 확장 + 에이전트 스킬 | TypeScript SDK(`raea`) + Rust·Bevy 엔진 + `raea` CLI + 데스크톱 앱 + 에이전트 스킬·Claude 플러그인 | TypeScript 프레임워크 `mcp-use` + `@mcp-use/client`·`agent`·`inspector`·`tunnel` + `create-mcp-use-app` CLI + Python 패키지 |
| 스타 (12-29 23:31 UTC) | **23,145** | **7,729** (23:24 트렌딩 페이지 7,721) | **11,115** |
| 포크 / 워처 | 1,036 / 121 | 592 / 18 | 1,594 / 87 |
| 라이선스 | **MIT** | **FSL-1.1-ALv2** (각 버전 2년 뒤 Apache-2.0) | **MIT** |
| 저장소 생성 | 2026-12-12 | 2026-10-18 | 2025-03-28 |
| 최근 커밋 (UTC) | 2026-12-29 22:58 `511b481` | 2026-12-27 21:49 `5f761ae` (푸시 12-29 18:02) | 2026-12-29 20:13 `0177a7d` |
| 최신 릴리스 | **v0.0.26** (12-28 19:13 UTC) · 8개 | **v2.0.0-rc1** (12-29 05:33 UTC, 프리릴리스) · 47개 · 안정 v0.2.0 (12-13) | **mcp-use@2.15.0** (12-29 20:25 UTC) 외 4패키지 |
| 배포 | `curl -fsSL https://blood-lang.org/install.sh \| sh` | `curl -fsSL https://raea.io/install \| sh` · Windows `irm https://raea.io/install.ps1 \| iex` | npm `mcp-use` 2.15.0 · `npx -y create-mcp-use-app@latest` · Node ≥22.22.2 |
| 열린 이슈 | 3,823 | 19 | 155 |
| 기여자 | `kitlangton` 4,024 · `hearnadam` 921 · `gsimone` 315 · `rekram1-node` 277 · `kommander` 216 · `jlongster` 206 | `shinyobjectz` 2,269 · `JimGHTB12` 13 · `Sarverott` 13 · 외 1~4 | `tonxxd` 490 · `pietrozullo` 414 · `github-actions[bot]` 305 · `khandrew1` 276 · `Pederzh` 97 |
| 오늘 화제 | X 게시물 다수 (12-29) · 새 웹 프레임워크 기사 (The New Stack, 12-29 22:00 UTC) · HN 645점은 12-22 | GitHub 트렌딩 **전체 5·TS 1 (+222)** · X 게시물 6건+ (12-29) · v2.0.0-rc1 | v2.15.0 릴리스 · X 게시물 2건 (12-29) · npm 주간 56,910 다운로드 |
| 요구 사항 | macOS 15+ Apple Silicon · Linux x86-64/arm64 (glibc 2.27+·Clang 16+) · Windows 실험적 · WASM은 `wasm-ld` | macOS Apple Silicon · Linux x86_64 · Windows x86_64 · GPU(DirectX 12/Vulkan) | Node ≥22.22.2 |
| 한 줄 위험 | pre-alpha·1.0 전 하위 호환 없음·암호/TLS 감사 안 됨·열린 이슈 3,823·외부 PR 미수용 | FSL(경쟁 제품 금지)·프리릴리스·특히 Linux/Windows 불안정·Index가 폴더·사진을 읽음 | 벤치 자체 주장·기본 배포는 Manufact·터널은 관리 릴레이·MCP Tasks 실험적·v1→v2 마이그레이션 |

---

## 2. anomalyco/blood — 피로 새로 쓰는, 에이전트 시대의 시스템 프로그래밍 언어

**저장소**: https://github.com/anomalyco/blood · **사이트**: https://blood-lang.org · **분류**: agent-workflows(새 언어·컴파일러·에이전트 스킬) · **라이선스**: MIT

### 2-1 무엇인가

- README 첫 줄: *"**A stupidly fast language for building anything.**"* — Anomaly(`anomalyco`, OpenCode를 올려 둔 그 조직 — 12-11 글 `tear`에서 확인)가 12-12 공개한 **범용 시스템 프로그래밍 언어**다. C로 쓴 자기호스팅 컴파일러가 **네이티브 코드와 WebAssembly**로 컴파일한다. 기본 브랜치는 `dev`다.
- **무엇을 대체하나**(README 직접 확인): 언어 차원에서 **증분 체크·테스트·메모리 안전·동시성**을 밀어 넣은 쪽이다. README가 내세우는 것:
  - **증분 체크** — `blood check`는 이전 결과를 재사용하고 `blood test`는 결과가 바뀔 수 없는 테스트를 건너뛴다. *"In Blood's own 3.6 million lines, checking a one-line change to a compiler function took about 0.2 seconds."*(**저장소 주장**)
  - **서비스 주입 테스트** — 함수가 쓰는 서비스를 `needs { std.sys.Fs }`처럼 시그니처에 적고, 테스트에서 `provide { std.sys.MemFs } { … }`로 교체한다. 컴파일러가 서비스 호출을 컴파일 타임에 해석한다.
  - **속성 기반 테스팅** — `test "…" (seed: u64, mut random: std.Tape)`에 생성 입력을 넣고 실패를 작은 예로 줄인다(README 예: seed 0에서 535행 → 1행). **모델 체킹**은 `pkg/verify`의 `verify` 라이브러리로 유한 모델의 모든 도달 상태에서 조건을 검사한다.
  - **메모리 안전** — 소유권을 컴파일 타임에 검사하고 GC도 수명 파라미터도 없다(단, 소유권 검사기에 알려진 구멍이 있다고 SECURITY.md에 적는다).
  - **구조적 동시성** — `race`(첫 결과를 받고 나머지를 취소·대기), 병렬 실행, 시간 제한. scope는 자기 task가 모두 끝날 때까지 기다린다.
  - **컴파일 타임 코드 생성** — `@derive`로 JSON·CLI·HTTP 코드를 만든다(`@derive(http.Api)` 서비스 정의 하나로 라우터와 클라이언트를 뽑고, 소켓 없이 테스트).
  - **배터리 포함** — 컴파일러와 같은 저장소에 첫-party 라이브러리가 있다: `ui`(GPU로 그리는 네이티브 윈도·컨트롤·레이아웃·텍스트·애니메이션; 체크리스트 앱 59줄), `tui`·`terminal`·`vt`·`motion`, `sql`·`bsqlite`(Blood로 쓴 SQLite 구현)·`pg`·`redis`·`kv`, `http`·`grpc`·`jsonrpc`·`otel`·`metrics`, `toml`·`yaml`·`csv`·`cbor`·`msgpack`·`proto`·`md`, `std.compress`(deflate·gzip·zstd)·`lz4`·`xz`·`snappy`·`zip`·`tar`, `regex`·`diff`·`fuzzy`·`syntax`, `image`·`audio`·`color`·`math`. 앱으로 `bgrep`·`bfd`·`bjq`가 들어 있다.
  - **작은 WebAssembly** — 벤치 모듈이 gzip 후 Rust 버전보다 25~27% 작다(**저장소 자체 벤치**).
  - **도구** — `blood` 명령이 빌드·체크·린트·테스트·벤치·프로파일·패키지 관리·언어 서버를 맡고, 에디터 지원은 VS Code·Zed·Neovim·Sublime Text.
- **에이전트용 스킬이 저장소 안에 있다** — `skills/blood/SKILL.md`(첫 줄 설명: *"Write, test and ship Blood code, or work on the Blood compiler."*)가 `.blood` 파일·`package.blood`·`@derive`·컴파일러·진단 해석까지 다룬다. README는 코딩 에이전트에게 이 한 줄을 붙여넣으라고 안내한다: *"Set up Blood from https://github.com/anomalyco/blood and read its skill."*
- **12-24 6절에서 한 번 보류했던 저장소다.** 그날 글은 같은 '에이전트 시대의 새 언어' 물결에서 `vercel-labs/zerolang`을 대표로 골라 Blood를 6절에 적었다(당시 스타 7,268, HN 597점). 그 뒤 6일 동안 **7,268 → 23,145★**, 릴리스 8개(v0.0.19 12-22 20:38 UTC → v0.0.26 12-28 19:13 UTC), 오늘 12-29 X에서 **새 웹 프레임워크**(The New Stack, 12-29 22:00 UTC: *"Blood, Anomaly's new programming language, now has an experimental web framework that compiles to WebAssembly"*)와 **생태계 저장소**(아래) 이야기가 이어져 오늘 정면으로 다룬다.

### 2-2 규모·상태 (직접 확인)

| 항목 | 값 |
|---|---|
| 스타 / 포크 / 워처 | **23,145** / 1,036 / 121 |
| 열린 이슈 | 3,823 |
| 라이선스 | **MIT** (`LICENSE`, Copyright (c) 2026 Anomaly) |
| 기여자 | `kitlangton` **4,024커밋** · `hearnadam` 921 · `gsimone` 315 · `rekram1-node` 277 · `kommander` 216 · `jlongster` 206 · `Tarquinen` 142 · `simonklee` 72 |
| 주 언어 / 저장소 크기 | **C**(약 229 MB, `size` 234,363 KB) · 기본 브랜치 `dev` |
| 저장소 생성 | 2026-12-12 01:26 UTC |
| 최근 커밋 / 최근 푸시 | **2026-12-29 22:58 UTC** `511b481` *"refactor(bawk2): deduplicate numeric-loop extraction helpers (#12278)"* / 2026-12-29 23:30 UTC |
| 최근 커밋 (앞 6건) | 12-29 22:58 `511b481` bawk2 정리(#12278) · 12-29 22:58 `bc81db3` audio: Track.grains 밴드리밋(#12268) · 12-29 22:58 `4534a3d` link 테스트 전용 헬퍼 제거(#12277) · 12-29 22:57 `625cb29` std/math f64 expm1·sinh·cosh·tanh 가속(#12237) · 12-29 22:56 `666c326` bdev/bench README(#12285) · 12-29 22:55 `744e93c` bdev io-uring 정리(#12280) |
| 릴리스 | **v0.0.26** (2026-12-28 19:13 UTC) · v0.0.25 (12-27 06:47 UTC) · v0.0.24 (12-26 19:17 UTC) · v0.0.23 (12-25 08:48 UTC) · v0.0.22 (12-24 05:33 UTC) · v0.0.21 (12-23 22:05 UTC) · v0.0.20 (12-23 16:02 UTC) · v0.0.19 (12-22 20:38 UTC) · **총 8개** |
| 토픽 | `blood` · `cli` · `compiler` · `programming-language` · `refinement-types` |
| 사이트 | `blood-lang.org` (HTTP 200) · `blood-lang.org/install.sh` (HTTP 200) |

- **v0.0.26 릴리스 노트(직접 확인)**: *"Compiler, stdlib, and package updates since v0.0.25."* 경고문에 *"Early pre-alpha; no backward compatibility before 1.0. Crypto and TLS (`std.crypto`, `pkg/crypto`, `pkg/bls`, `pkg/jwt`, `pkg/kzg`, `pkg/merkle`, `pkg/secp256k1`, `pkg/tls`) are unaudited; do not use in production."* 주요 파괴적 변경: **silent pattern change(#7118)** — struct/variant 패턴의 `{ CONST }`는 이제 항상 지역 상수를 바인딩하고 단위 variant를 매치하려면 `{ CONST: CONST }`로 써야 한다 · `wyhash`/`WyHash` 다이제스트 변경 · `kv` SST v4가 v3 거부 · `blood daemon`/`BLOOD_DAEMON*` 제거 · `blood rewrite --to 0.0.26 --from 0.0.25 [--apply]`로 마이그레이션.
- **제3자 반응(참고, 직접 재현 안 함)**: Hacker News *"The Blood programming language"*(12-22 20:37 UTC, id 51013015) **645점·323댓글** — 7일 전이라 오늘의 24~48시간 새 글은 아니다. X에서는 12-29 저녁~밤(UTC)에 게시물이 잇달았다: `@cryppinfluence` 20:39 UTC *"what's blood actually? new fancy programming language?"* · `@thenewstack` 22:00 UTC 새 웹 프레임워크 기사 · `@PeterPower9999` 22:35 UTC 내장 패키지(`pkg/bsqlite` 등) 소개 · `@paralinq` 22:41 UTC `starpc`(Go·TypeScript·Rust·Python·Blood·C++ 사이 typed proto3 RPC) · `@teapotbytes` 22:43 UTC *"Blood is awesome."* · `@wikiwayne` 22:24 UTC 디렉터리·업그레이드 정리(`bloodmaxxing.org`, 커뮤니티 저장소는 보안 감사 안 됨) · `@nofil_ai` 21:49 UTC *"Blood Hex by @anomalyco is incredible. Literally instant and perfect transcription"* · `@DNack2025` 23:25 UTC *"Guess what's the name for a programming language used to work together with AI agents. Blood."* **스타·기능은 저장소 값만 적었다.**
- **생태계 저장소(12-29 23:27 UTC 익명 검색 스냅샷 — 전부 커뮤니티/신생이라 보안 감사가 없다)**: `anomalyco/switchblade`(MIT, 539★, C, 12-28 21:47 UTC 생성 — *"A native keyboard launcher for macOS, Windows, and Linux, written in Blood."*, 61 open issues) · `s-kris/transfuse`(MIT, 245★, Shell, 12-29 10:14 UTC 생성 — *"A 1.8 MB API client for Mac, Windows and Linux. Imports Postman and Bruno collections. No account. Written in Blood."*) · `R44VC0RP/bleed`(MIT, 203★, 12-29 14:47 UTC 생성 — *"A design tool in your browser. Layout, photo editing, live shaders, and code on one canvas, for people and agents. Free, no account."*, MCP·WebGPU·`bleed.build`) · `ilyasakin/bloodpdf`(MIT, 177★, JS, 12-28 00:48 UTC — HTML5+CSS3→PDF 1.7 엔진, *"Pure-Blood (caps: [], 0 unsafe, 0 Wasm host imports)"*) · `hashgraph-online/awesome-blood`(Apache-2.0, 303★)·`neiii/awesome-blood`(CC0-1.0, 54★) · `bikinmotion/bloodmotion`(Apache-2.0, 240★, 12-26 — Hyperframes 대안 HTML→영상) · `saboorsarem/Blood-Office`(MIT, 149★, 12-25 — DOCX 읽고 쓰는 데스크톱 오피스) · `withyoungblood/youngblood`(MIT, 10★, 12-27 15:36 UTC 생성, 12-29 12:03 UTC 푸시 — *"The backend, the native apps, the API, and the MCP agent framework for Blood."*, `@MarkSchellhas` 12-29 23:19 UTC 소개) · 그리고 12-26 6절에 적었던 `erkamyaman/blood-native`(271★)·`anomalyco/bloodshot`(278★).

### 2-3 설치와 첫 사용

```bash
# 1) 설치 (POSIX 셸) — ~/.blood 아래에 toolchains/v<ver>와 bin/blood
curl -fsSL https://blood-lang.org/install.sh | sh
export PATH="$HOME/.blood/bin:$PATH"

# 2) 새 프로젝트
blood new hello && cd hello
blood test
blood run

# 3) 에이전트에게 맡기기 — README의 한 줄
#    "Set up Blood from https://github.com/anomalyco/blood and read its skill."

# 4) 업데이트·마이그레이션 (macOS/Linux)
blood update
blood rewrite --to 0.0.26 --from 0.0.25          # 미리보기, --apply로 기록
```

- **install.sh가 하는 일**(스크립트 머리 주석 직접 확인): `SHA256SUMS.txt`로 **fail-closed SHA-256 검증**을 한 뒤에만 압축을 풀고, archive 멤버 이름·타입을 먼저 검사해 절대경로·드라이브 문자·`..`·비정규 파일(심볼릭 링크 등)을 거부한다. HTTPS 전용 curl(타임아웃)을 먼저 쓰고 실패하면 `gh release download`로 떨어진다. 같은 볼륨 staging 디렉터리에 풀어 `blood --version` 스모크 테스트 후 버전별 잠금으로 원자적 게시.
- **플랫폼 표**(README): macOS 15+ Apple Silicon(Xcode Command Line Tools) · Linux x86-64(glibc 2.27+, Clang 16+, Intel Haswell·AMD Zen 이상) · Linux arm64(glibc 2.27+, Clang 16+, AWS Graviton2·Raspberry Pi 5 이상) · Windows 10/11 x86-64는 **실험적**(`docs/windows-bootstrap.md`) · WebAssembly 빌드는 `wasm-ld`. 오래된 CPU는 `BLOOD_CPU=generic`.
- **예제**(README 직접 확인): `fn page_size() -> u64 needs { std.sys.Fs }`에 `provide { std.sys.MemFs }`로 테스트용 파일 시스템 주입 · `page_count` 속성 테스트(help shrink: 535행 → 1행, `--replay`로 재현) · `provide { std.tasks.Tasks.Deterministic }` 아래 `race { sleep(40ms) "primary", sleep(10ms) "replica" }` → `"replica"` · `@derive(sql.Row)` + `bsqlite`(패키지 `sql`, `sql.sqlite`)로 주문 조회 테스트 · `@derive(http.Api)` 서비스 `Users`와 `layer Users.Live: Users`를 `http.Call.Loopback`으로 소켓 없이 테스트 · `ui` 체크리스트 앱(`blood run ui.checklist.main`; macOS는 Xcode CLT 16.3+, Linux는 Clang 19+·Vulkan 드라이버·`wgpu-native` v29·Wayland/XCB/xkbcommon/FreeType/HarfBuzz/Fontconfig 개발 패키지 필요).
- **캐시·업데이트**(README): v0.0.23부터 캐시를 프로젝트 밖 `~/.cache/blood`(`%LOCALAPPDATA%\blood\cache` on Windows)에 둔다. `blood update`는 macOS·Linux용, Windows는 설치 스크립트를 다시 실행. **"Blood sends no usage data and never checks for updates by itself."** 프로젝트가 고정한 컴파일러 버전은 없으면 자동으로 내려받는다.

### 2-4 왜 쓸 만한가

- **에이전트 시대의 새 언어 물결에서 가장 큰 저장소다.** 12-20 6절 `anthropics/rattle`·12-24 글 `vercel-labs/zerolang`과 같은 물결이지만, Blood는 17일 만에 23k★·릴리스 8개·오늘 X 화제까지 올라왔다. Anomaly가 OpenCode를 올려 둔 같은 조직이라는 점도 흥미롭다 — 에이전트가 코드를 쓰는 방식(테스트·진단·스킬)을 언어와 컴파일러에 직접 박아 넣는 방향이다.
- **테스트가 언어 기능이다.** `needs`/`provide` 서비스 주입으로 파일 시스템·시계·task를 테스트에서 바꾸고, 속성 테스트가 입력을 줄여 주고, `race`를 결정론적 task로 시뮬레이션하고, `@derive(http.Api)`로 라우터와 클라이언트를 뽑아 소켓 없이 API를 검사한다. 백엔드 개발자에게는 이 조합이 가장 실용적으로 보인다.
- **배터리가 컴파일러와 같은 저장소에 있다.** `sql`·`bsqlite`·`pg`·`redis`·`kv`, `http`·`grpc`·`jsonrpc`·`otel`·`metrics`, `toml`·`yaml`·`csv`·`msgpack`, 압축(`zstd`·`lz4`·`xz`·`snappy`), `ui`·`tui`·`terminal`까지. 한 언어로 CLI(`bgrep`·`bfd`·`bjq`), 서버, 네이티브 UI를 같은 패키지 체계로 쓴다.
- **에이전트 스킬이 저장소에 들어 있다.** `skills/blood/SKILL.md`가 `blood pkg search`·`blood map --sig`·`blood test`·`blood check`·`blood lint` 루틴과 문법 표를 준다. Claude Code·Codex에 붙여 "Blood로 써 줘"라고 하면 된다.
- **프라이버시가 기본으로 조용하다** — 사용 데이터 전송 없음, 스스로 업데이트 확인 안 함, 캐시 로컬.
- **활발하다** — 12-22~28에 8개 릴리스, 12-29 22:55~22:58 UTC에만 커밋 6건. 오늘 트렌딩 목록에는 없지만 X·HN 누적 반응이 크다.

### 2-5 주의점

- **pre-alpha다.** README 맨 위 경고: *"Blood is early pre-alpha and will change a lot, with no backward compatibility before 1.0. The ownership checker has known gaps. The cryptography and TLS are unaudited. Do not use them in production."* 배우거나 실험하는 용도이고, 업무 코드에는 아직 이르다.
- **릴리스마다 깨진다.** v0.0.26 하나만 봐도 silent pattern change(컴파일은 되는데 의미가 달라지는 변경), `wyhash` 다이제스트 변경, `kv` SST v4가 v3를 거부, `blood daemon` 제거 등이 있다. `blood rewrite --to … --from …`로 마이그레이션하되 `deps`/`caps`·enum variant는 손으로 고쳐야 한다.
- **열린 이슈 3,823개·저장소 약 229 MB·기본 브랜치 `dev`·외부 PR 미수용.** *"We're not taking outside pull requests."* 보안 문제는 비공개로 신고. 기여는 사실상 Anomaly 안쪽 사람들(`kitlangton` 4,024커밋 등)이 한다.
- **설치가 `curl | sh`다.** 스크립트가 SHA-256 검증·멤버 검사·스모크 테스트를 한다고 직접 확인했지만, 설치 스크립트 자체를 신뢰하는 것은 별개다. 스크립트를 먼저 읽거나 릴리스 아카이브를 직접 받는다.
- **생태계 저장소는 대부분 만든 지 며칠 된 커뮤니티 코드다**(switchblade 12-28, transfuse·bleed 12-29, bloodpdf 12-28 등). `@wikiwayne`도 *"Community repos aren't security-audited, so read the code before you run it."*라고 적었다. 실행 전에 코드를 본다.
- **UI·플랫폼 제약**: `ui` 패키지는 macOS Xcode CLT 16.3+ / Linux Clang 19+·Vulkan·`wgpu-native` v29·여러 개발 라이브러리가 필요하고, Windows는 실험적이며 WebAssembly는 `wasm-ld`가 따로 필요하다.
- 이 글에서 Blood를 설치해 컴파일해 보지는 않았다. 기능은 README·`skills/blood/SKILL.md`·`LICENSE`·`install.sh`·릴리스 노트·커밋·HN·X 기준이다.

---

## 3. shinyobjectz/raea — 에이전트가 React·TypeScript로 쓰고 내 GPU가 렌더하는 Render Anything Engine

**저장소**: https://github.com/shinyobjectz/raea · **사이트**: https://raea.io (만든 것 https://raea.io/made/) · **분류**: agent-workflows(3D·게임·영상 렌더 엔진·에이전트 스킬) · **라이선스**: FSL-1.1-ALv2

### 3-1 무엇인가

- README: *"**Render Anything Engine** (for Anyone) — Tell your AI what to make. Videos, motion graphics, 3D and games, written as React and TypeScript (the code your AI already writes) and rendered on your own GPU."* — **에이전트가 TSX(React·TypeScript)로 쓴 컴포지션을 Rust·Bevy 엔진이 내 GPU로 렌더**해 영상·모션 그래픽·3D·게임·사운드로 뽑는 엔진이자 데스크톱 앱이다. `raea.io`는 Mac(Apple Silicon)·Windows·Linux용 앱을 배포하고, 엔진은 계정 없이 무료다.
- **무엇을 대체하나**(README 직접 확인): 컴포지션이 **React 컴포넌트**다 — `useCurrentFrame()`·`interpolate()`·`<AbsoluteFill>`·`<Composition width={1920} height={1080} fps={30} durationInFrames={90}>`로 90프레임 장면을 그리고 `raea render hello.tsx -o hello.mp4`. README에 따르면 *"On an Apple Silicon Mac those 90 frames render in about a second."*(**저장소 주장**) 같은 파일을 게임처럼 실시간 재생(`raea play`), 에이전트가 볼 프레임 한 장(`-o frame.png --frame 45`), 품질 검사(`raea check hello.mp4`)에 쓴다.
- **무엇을 만드나**(README "What it does"):
  - **영상·모션 그래픽** — 레이아웃·텍스트·Tailwind·SVG·애니메이션을 GPU에서 합성하고 하드웨어 인코더(VideoToolbox·AV1 등)로 뽑는다. 말한 내용 기준으로 영상을 자르는 `raea cut`, 잘린 텍스트·낮은 대비·안전 영역·멈춤·라우드니스 문제를 잡는 `raea check`.
  - **게임** — 입력·물리·사운드·3D, `raea play`로 실시간 실행, `raea export-game`으로 독립 프로그램 내보내기.
  - **3D** — TypeScript 장면을 **Bevy 0.20**이 그린다: 카메라·라이트·머티리얼·glTF 모델·가우시안 스플랫·Bevy 플러그인. 기존 three.js 작업도 `<R3F>`(React Three Fiber)와 `<Three program>` 안에서 그대로 돈다.
  - **사운드** — 라이브 재생과 오프라인 렌더가 같은 믹서, 악기·이펙트, 폴리·악기 노트 로컬 모델(`raea make sao`, `raea make tokensynth`).
- **에이전트 중심 설계** — *"Everything it draws stays queryable as data, so an agent can render a frame, look at it, and fix what's wrong without a person in the loop."* `skills/` 폴더의 **에이전트 스킬**과 **Claude 플러그인**(`/plugin install raea --marketplace shinyobjectz/raea`), 작업 기준을 출력해 주는 `raea guide`·`raea context PROJECT`, 버그 신고 `raea bug TITLE --text TEXT`(버전·OS와 **단어만** 전송, 경로·이메일·키는 먼저 지움, `--dry-run`으로 미리보기).
- **앱(데스크톱) 기능**(README, 버전별): 채팅 우선(0.1.5, `/goal`로 조건이 맞을 때까지 에이전트 계속) · 손으로 만지는 타임라인(0.1.4, CapCut식 트림·분할·스피드 커브·정지 프레임·키) · 걸어 다니는 3D 장면(0.1.3, 장면에 핀 주석·부품을 손으로 이동하고 변경은 장면 코드에 기록) · **Index**(0.1.5, Mac의 폴더·드라이브·Apple Photos를 내용으로 검색 — *"On an M5 Pro, 10,000 pictures were searchable in under a minute"*, **저장소 주장**) · Review 탭(0.1.6) · 가벼워짐(0.1.6, 유휴 CPU 34% 감소, **저장소 주장**). 앱과 엔진은 무료, **Pro**는 클라우드 저장소·컴퓨터 간 검색·퍼블리싱, **Team**은 최대 5명 한 플랜.
- **11-02 HN에는 1점 글**이었고 **10-18 저장소 생성** — 오늘 갑자기 뜬 신생이라기보다 2달 동안 47개 릴리스를 찍으며 커 온 엔진이고, 오늘 **GitHub 트렌딩 전체 5번째·TypeScript 1번째(+222)**에 **v2.0.0-rc1(12-29 05:33 UTC)**이 올라오며 X에서 게시물 6건 이상이 돌았다.

### 3-2 규모·상태 (직접 확인)

| 항목 | 값 |
|---|---|
| 스타 / 포크 / 워처 | **7,729** (23:24 트렌딩 페이지 7,721) / 592 / 18 |
| 열린 이슈 | 19 |
| 라이선스 | **FSL-1.1-ALv2** (`LICENSE`, Copyright 2026 Shane Murphy) — 경쟁 제품 금지, 각 버전은 출시 2년 뒤 Apache-2.0 |
| 기여자 | `shinyobjectz` **2,269커밋** · `JimGHTB12` 13 · `Sarverott` 13 · `kumanday` 4 · `Ragulsundaram` 4 · `tobitege` 3 · `SirSicard` 2 · `Treamz` 1 |
| 주 언어 / 저장소 크기 | **TypeScript**(약 155 MB, `size` 159,136 KB) · 기본 브랜치 `main` |
| 저장소 생성 | 2026-10-18 18:08 UTC |
| 최근 커밋 / 최근 푸시 | **2026-12-27 21:49 UTC** `5f761ae` *"workflow.revise: a step or question that goes is named, so one left out by mistake is never dropped (#988)"* / 2026-12-29 18:02 UTC |
| 최근 커밋 (앞 5건) | 12-27 21:49 `5f761ae` #988 · 12-27 21:38 `a00fba8` 새 앱 e2e 테스트가 찾은 것들(#987) · 12-27 21:20 `aec801a` 인코더 NV12 직행·안 바뀐 프레임 재전송(#986) · 12-27 20:42 `b7a36d0` 텍스트 스케일 하나·goal을 Results에(#985) · 12-27 20:24 `2fcef5a` Projects 페이지(#984) |
| 릴리스 | **v2.0.0-rc1** (2026-12-29 05:33 UTC, **프리릴리스** — *"A candidate, to try updating with. Nobody is offered it."*) · v0.2.0 (12-13 15:45 UTC, 마지막 안정) · v0.1.17 (12-06) · v0.1.16 (12-02) · **총 47개** |
| 토픽 | `3d` · `agent-skills` · `ai-agents` · `ai-video` · `bevy` · `claude-code` · `game-engine` · `gpu` · `linux` · `macos` · `motion-design` · `motion-graphics` · `react` · `rust` · `typescript` · `video-editing` · `video-rendering` · `wgpu` · `windows` |
| 오늘 트렌딩 | **전체 5번째·TypeScript 1번째 +222** (전체 일간 11개·TS 일간 17개 중, 08:24 KST) |
| 사이트 | `raea.io` (HTTP 200) · `raea.io/install` (HTTP 200) · 미디어 `media.raea.io` · 소스 공개 필름 `shinyobjectz/raea-films` |

- **v2.0.0-rc1 릴리스 노트(직접 확인)**: 본문은 *"A candidate, to try updating with. Nobody is offered it."* 한 줄 — 2.0의 정식 판올림 후보이고 아직 아무에게도 제공(프롬프트)되지 않는 프리릴리스다. 마지막 안정판은 12-13의 v0.2.0. 12-01~06에 v0.1.16~v0.1.17 rc를 여러 개 찍은 뒤 12-13 v0.2.0, 12-29 v2.0.0-rc1 순서다.
- **제3자 반응(참고, 직접 재현 안 함)**: X 12-29 — `@heyyasirr` 05:41 UTC *"If you're into 3D, video or games… It's called RAEA, short for Render Anything Engine."* · `@TOMAW135` 11:53 UTC *"GitHub Trending — #5 today"* · `@joganicpe` 12:16 UTC(중국어, 1917년 주거 조사 사진으로 베를린 다큐멘터리 재구성 사례 소개) · `@Torerone` 15:00 UTC *"About 7.1k stars, with a free app and engine"* · `@dd6267368` 16:57 UTC(중국어, 당시 *"已经7305星"*) · `@samsom32450` 21:30 UTC *"MEET RAEA… a creative engine designed around AI agents."* **스타·기능은 저장소 값만 적었다.** HN *"Render Anything Engine"*(11-05 20:57 UTC, id 50384366)은 1점으로 반응이 없었다.

### 3-3 설치와 첫 사용

```bash
# 1) 설치 — ~/.raea에 엔진, ~/.local/bin 링크, ~/.claude/skills에 raea 에이전트 스킬
curl -fsSL https://raea.io/install | sh
#    Windows 10/11 PowerShell: irm https://raea.io/install.ps1 | iex

# 2) 장면 하나 (TSX 컴포지션)
raea init
raea render hello.tsx -o hello.mp4
raea play hello.tsx                 # 게임처럼 실시간 재생
raea render hello.tsx -o frame.png --frame 45   # 에이전트가 볼 한 프레임
raea check hello.mp4               # 잘린 글자·대비·안전 영역·멈춤·라우드니스 검사
raea export-game                    # 게임을 독립 프로그램으로

# 3) Claude Code 플러그인으로 (스킬 + 훅)
#    /plugin install raea --marketplace shinyobjectz/raea
#    다른 에이전트에는: raea skills install --agent NAME
#    작업 전 기준: raea guide · raea context PROJECT
```

- **첫 컴포지션**(README 예제): `import { AbsoluteFill, Composition, interpolate, registerRoot, useCurrentFrame } from "raea";` → `useCurrentFrame()`으로 `opacity: interpolate(f, [0, 20], [0, 1])` → `registerRoot(() => <Composition id="hello" component={Hello} width={1920} height={1080} fps={30} durationInFrames={90} />)`.
- **에이전트 붙이기**(README "Use it from your agent"): 스킬은 `skills/`에 있고 설치기가 `~/.claude/skills`에 넣는다. Claude 플러그인은 **"미디어를 에이전트가 열면 raea 앱으로 가고, `raea check`가 턴이 끝날 때 브리프의 목표를 붙든다"**고 적는다(저장 시점 검사는 없음 — 렌더가 자기 출력을 검사하므로). `raea guide`는 피치·설명·스토리·게임·모션·뮤직·레이아웃별 가이드와 편집 기준을 출력한다.
- **플랫폼**(README): macOS Apple Silicon · Linux x86_64 · Windows x86_64. Linux 릴리스에는 엔진 명령의 x86_64 AppImage와 SHA-256이 같이 붙는다(`chmod +x`). Windows는 DirectX 12 또는 Vulkan GPU 드라이버 필요, Visual C++ 런타임·FFmpeg·uv를 `bin\`에 동봉. **소스 빌드**: Rust(rust-toolchain.toml 고정)·bun·CMake, `cargo build --release -p raea --no-default-features` → `sdk/raea`, `sdk/react/js`, `sdk/react/tw`에서 `bun install` → `target/release/raea render …`.
- **프라이버시**(README 직접 확인): *"raea sends nothing on its own: no telemetry, crash reports or update checks. What reaches the network is what you ask for (a remote URL in a composition, a model downloaded on first use, a `raea gen` step on a provider you hold a key for), and `RAEA_OFFLINE=1` refuses all of it."* 앱은 새 버전이 나오면 알리고 Mac에서는 스스로 업데이트한다고 적혀 있다(엔진과 앱의 동작 구분). `raea bug`는 계정 없이 버전·OS와 단어만 보내고 경로·이메일·키를 먼저 지운다.
- **예제 소스** — `shinyobjectz/raea-films`에 6편의 프로젝트 코드가 Apache-2.0으로 공개돼 있고, 모델·텍스처·사운드는 무료 raea 계정이 있으면 받는다.

### 3-4 왜 쓸 만한가

- **에이전트에게 '영상·모션·3D·게임'을 맡기는 얇은 계층이다.** 결과물이 코드(TSX)라 고치기가 한 줄이고, `raea check`·프레임 캡처·`raea guide`로 에이전트가 스스로 보고 고치는 루프를 돈다. 12-29 글 `claymation`(three.js 점토 스톱모션)이 '장면 하나를 굽는' 키트라면, raea는 **영상 편집 타임라인·3D 씬·게임 플레이·사운드까지 한 앱**을 지향한다.
- **three.js·React Three Fiber 작업을 버리지 않는다** — `<R3F>`와 `<Three program>`으로 기존 R3F 씬, three.js 페이지 스크립트를 그대로 넣는다. 3D/게임 쪽 개인 프로젝트와 겹치는 지점이다.
- **온디바이스·무계정.** 엔진은 무료·계정 없이, 텔레메트리·크래시 리포트·업데이트 확인 없음, `RAEA_OFFLINE=1`. 로컬 모델(폴리·악기)로 사운드까지 만든다.
- **한 줄 설치가 스킬을 넣어 준다** — `curl raea.io/install | sh`가 `~/.claude/skills`에 raea 스킬을 넣고, Claude 플러그인 마켓(`shinyobjectz/raea`)으로 훅까지 붙는다.
- **오늘의 화제성**: GitHub 트렌딩 전체 5번째·TS 1번째 +222, v2.0.0-rc1(12-29 05:33 UTC), X 게시물 6건+, 47개 릴리스·12-27 하루 커밋 8건.
- **소스가 공개돼 있다** — 엔진·SDK·스킬·문서(Gherkin `.feature` 명세 포함)·`raea-films` 예제까지 같은 저장소/조직에 있어 읽을 수 있다(라이선스는 FSL, 아래 주의).

### 3-5 주의점

- **오픈소스 라이선스가 아니다.** `LICENSE`는 **Functional Source License 1.1, ALv2 Future License**(Copyright 2026 Shane Murphy). *"Use it, change it, build on it and pass it on for anything except a product that competes with raea"* — raea와 경쟁하는 상품·서비스에 쓰는 것은 금지다. **각 버전은 출시 2년 뒤 Apache-2.0으로 바뀐다.** 회사·서비스에 넣을 코드라면 이 조건을 먼저 본다.
- **프리릴리스·불안정.** README: *"raea releases experimentally and often… The app is unstable for now, especially on Linux and Windows: expect rough edges."* 오늘 올라온 것도 v2.0.0-rc1(프리릴리스, *"Nobody is offered it."*)이고 마지막 안정판은 12-13 v0.2.0. 47개 릴리스 중 상당수가 rc다.
- **Mac은 Apple Silicon만**이다. Windows는 DirectX 12/Vulkan GPU, Linux는 x86_64. GPU 없는 환경·구형 Intel Mac은 지원 표에 없다.
- **Index가 로컬 파일을 읽는다.** README의 Index는 Mac의 폴더·드라이브·Apple Photos를 내용으로 검색 가능하게 만든다(local-first라고 적지만 사진·문서를 색인한다). 민감한 폴더를 색인에 넣지 않도록 범위를 먼저 정한다.
- **`raea gen`·로컬 모델 다운로드처럼 네트워크를 쓰는 단계가 따로 있다** — 이때는 "내가 요청한 것"만 나간다는 전제이므로, 외부 모델 제공자 키를 쓰면 그 제공자로 요청이 간다. `RAEA_OFFLINE=1`로 막을 수 있다.
- **유료 티어 안내가 앱 안에 있다** — 앱·엔진은 무료지만 Pro(클라우드 저장소·컴퓨터 간 검색·퍼블리싱)·Team(5명)은 유료다. `raea-films`의 모델·텍스처·사운드는 무료 계정이 필요하다.
- **기여 대부분이 1인(`shinyobjectz` 2,269커밋)**이고 저장소가 약 155 MB다. 열린 이슈는 19개로 적다.
- 이 글에서 raea를 설치해 렌더해 보지는 않았다. 기능은 README·`LICENSE`·릴리스 목록·커밋·X·사이트(HTTP 200) 기준이다.

---

## 4. mcp-use/mcp-use — MCP 서버와 ChatGPT·Claude용 MCP 앱을 한 프레임워크로 내는 TypeScript 툴킷

**저장소**: https://github.com/mcp-use/mcp-use · **문서**: https://mcp-use.com/docs · **Inspector**: https://inspector.mcp-use.com/inspector · **분류**: agent-workflows(MCP 서버·MCP 앱 프레임워크) · **라이선스**: MIT

### 4-1 무엇인가

- README 제목: *"**The TypeScript framework for MCP** — Build, test, and ship MCP servers, ChatGPT plugins, Claude connectors."* — 공식 TypeScript SDK v2 위에 **MCP 서버 + React 뷰(MCP Apps) + 에이전트용 CLI·Inspector·스크린샷 검증·터널·OAuth 어댑터·배포**를 얹은 풀스택 MCP 프레임워크다. 만든 곳은 Manufact(`manufact.com`, 문서 `mcp-use.com`)이고 Python 패키지(`mcp-use` on PyPI)도 있다.
- **무엇을 대체하나**(README 직접 확인): *"mcp-use builds on the official TypeScript SDK v2 and adds first-class Views, typed tool-to-UI contracts, an optimized stateless runtime, the Inspector, screenshot verification, agent-first CLI workflows, and deployment."* — 툴 호출과 인터페이스(뷰)를 따로 만들어 두 클라이언트(ChatGPT 플러그인, Claude 커넥터)용 어댑터를 각각 유지하는 대신, **Zod 스키마가 툴 → 구조화 결과 → View props → 툴 호출까지 흐르는** 한 벌로 쓴다.
- **구성 요소**(README 직접 확인):
  - **`mcp-use`** — TypeScript v2 서버 프레임워크·React 뷰·CLI. `new MCPServer({ name, title, version })`에 `server.tool({ name, title, description, inputSchema, outputSchema, view: { name: "weather-card" }, annotations: { readOnlyHint, destructiveHint, openWorldHint } }, handler)`.
  - **Views(MCP Apps)** — `views/<view.name>/view.tsx` 파일이 뷰. `useCallTool("get-weather")`로 툴을 다시 부르고, `useToolContext<"get-weather">()`로 입출력·상태를 받고, `useModelContext()`의 `add(...)`로 고른 내용을 모델 컨텍스트에 넣는다.
  - **Inspector** — `npm run dev`로 MCP 엔드포인트 `http://localhost:3000/mcp`와 함께 `http://localhost:3000/mcp/inspector`가 뜬다. 툴 호출·입력 검증·인터랙티브 뷰 확인을 한 화면에서. 헤드리스로도: `npx mcp-use client connect local http://localhost:3000/mcp` → `npx mcp-use client local tools list` → `npx mcp-use client local tools call get-weather city=Tokyo` · `npx mcp-use screenshot --server local --tool get-weather city=Tokyo --output weather-card.png`.
  - **터널** — Inspector UI에서 또는 `mcp-use dev --tunnel`로 공개 URL을 만들어 배포 전에 ChatGPT·Claude에서 테스트한다(`@mcp-use/tunnel`, 관리 릴레이).
  - **배포** — `npm run deploy`는 **Manufact**로 가서 관측성·분석·evals·제출 준비도·Git 기반 프리뷰 환경을 무료로 준다고 적는다. 직접 돌리려면 self-hosting 가이드.
  - **생태계 패키지** — `mcp-use`(서버·React 뷰·CLI) · `@mcp-use/client`(Node·브라우저·React·샌드박스에서 MCP 서버 연결) · `@mcp-use/agent`(MCP 클라이언트 위의 모델 에이전트) · `@mcp-use/inspector` · `@mcp-use/tunnel` · `create-mcp-use-app`(스캐폴드) · PyPI `mcp-use`.
  - **예제** — Chart Builder(구조화 데이터를 인터랙티브 차트로) · Diagram Builder · Maps Explorer(검색·상세 툴·지도 뷰).
- **오늘 나온 것 — `mcp-use@2.15.0`(12-29 20:25 UTC, 릴리스 노트 직접 확인)**: *"Experimental MCP Tasks — A tool can return a task immediately and finish work in the background. MCP Tasks require protocol version 2026-07-28 and may change in a minor release."* `tasks: {}`를 켜고 툴에서 `ctx.tasks.create()`로 진행·입력 질문·결과를 보고, Tasks를 지원하지 않는 클라이언트에는 직접 결과를 돌려준다. 클라이언트 `callTool`은 task를 폴링(`onTask`·`onTaskElicitation`), CLI `mcp-use client <server> tools call <tool> --timeout <ms>`가 폴링까지 전체 시간을 제한. `redisStorage`의 ioredis 호환 수정, MCP SDK 2.6.0, Inspector에 Tasks 탭. 같은 시각 `@mcp-use/inspector` 20.6.0·`@mcp-use/client` 2.7.0·`@mcp-use/cli` 5.7.1·`@mcp-use/agent` 2.0.32도 함께 릴리스됐다.
- **v2는 2026-08 재작성이다.** HN *"Show HN: mcp-use v2 rebuilt from scratch for stateless 2026-07-28 MCP spec"*(08-06, 10점)과 README의 v1→v2 마이그레이션 안내가 그것을 말한다. **오늘의 새 소식은 2.15.0과 실험적 MCP Tasks, X 게시물**이다.

### 4-2 규모·상태 (직접 확인)

| 항목 | 값 |
|---|---|
| 스타 / 포크 / 워처 | **11,115** / 1,594 / 87 |
| 열린 이슈 | 155 |
| 라이선스 | **MIT** (`LICENSE`) |
| 기여자 | `tonxxd` **490커밋** · `pietrozullo` 414 · `github-actions[bot]` 305 · `khandrew1` 276 · `Pederzh` 97 · `ayaangazali` 35 · `madebyzan` 26 · `renvins` 19 |
| 주 언어 / 저장소 크기 | **TypeScript**(약 146 MB, `size` 149,580 KB) · 기본 브랜치 `main` |
| 저장소 생성 | 2025-03-28 10:06 UTC |
| 최근 커밋 / 최근 푸시 | **2026-12-29 20:13 UTC** `0177a7d` *"chore(release): exit prerelease mode and version packages (#3368)"* / 2026-12-29 20:24 UTC |
| 최근 커밋 (앞 4건) | 12-29 20:13 `0177a7d` 릴리스 모드 종료·버전 패키지(#3368) · 12-29 20:03 `0fe5fa1` canary→mcp-use 2.15.0·Inspector 20.6.0 승격(#3367) · 12-28 18:17 `45e4e66` ci: 이슈 출처 질문·자동 트리아지 라벨 제거(#3358) · 12-18 21:41 `d514bd7` 릴리스(#3317) |
| 오늘 릴리스 | **mcp-use@2.15.0** · **@mcp-use/inspector@20.6.0** · **@mcp-use/client@2.7.0** · **@mcp-use/cli@5.7.1** · **@mcp-use/agent@2.0.32** (모두 12-29 20:25 UTC, 그 전 19:42~19:56 UTC에 canary 4개) |
| npm | `mcp-use` **2.15.0** · MIT · `node >=22.22.2` · 의존성 9개 · **주간 다운로드 56,910**(12-22~28, npm API) · `create-mcp-use-app` 2.2.0 (같은 Node 조건) |
| 토픽 | `agent-plugins` · `agentic-framework` · `apps-sdk` · `chatgpt` · `claude-code` · `claude-connectors` · `llms` · `mcp` · `mcp-apps` · `mcp-client` · `mcp-gateway` · `mcp-inspector` · `mcp-server` · `mcp-servers` · `mcp-tools` · `mcp-ui` · `model-context-protocol` · `modelcontextprotocol` · `skills` |
| 사이트 | `mcp-use.com` (301 → 문서) · `mcp-use.com/prompt.md` → `manufact.com/prompt.md` (200) · `manufact.com` (200) |

- **저장소 자체 벤치(README 비교표, 직접 확인 — 재현 안 함)**: 속도 10,982 ops/s vs 공식 SDK v2 8,050 · FastMCP TS 6,628 · xmcp 6,585 · Skybridge 8,116 · mcp-handler 6,324. MCP App 개발 스택 설치 크기 74.4 MiB vs 공식 99.0 · FastMCP 122.5 · xmcp 121.9 · Skybridge 137.5 · mcp-handler 388.0. 설치 패키지 51개. **전부 프로젝트가 자기 벤치마크 보고서에서 밝힌 값이다.** X `@TiagerBao`(12-29 23:26 UTC)는 이를 *"每秒 10,982 次操作，比官方 MCP TypeScript SDK v2 吞吐量高 36%… 安装体积从 404.6 MiB 降至 74.4 MiB，减少 82%"*로 옮기며 *"以上为项目方基于简单 echo 工具的压测结果"*라고 덧붙였다.
- **제3자 반응(참고)**: X `@ai_fengshou`(12-29 12:37 UTC, 중국어) — *"mcp-use 把这事合成一个框架：同一套代码既能出 MCP 服务器，也能出能在 ChatGPT、Claude 里直接渲染的 MCP App… 11,113 星、MIT，今天还在更新。"* · `@TiagerBao`(12-29 23:26 UTC, 중국어) — v2 요약과 MIT·한 명령 프로젝트 생성. 연결해 쓴 사람 `@pederzh`(기여자)는 12-29 13:16 UTC에 `webmcp` 인스펙터(`mcp-use/webmcp-inspector`)와 블로그를 홍보했다. HN: *"Show HN: Mcp-use – Connect any LLM to any MCP"*(2025-07-31, 155점·74댓글, id 44747229), v2 재작성글(2026-08-06, 10점, id 49198472).

### 4-3 설치와 첫 사용

```bash
# 1) 스캐폴드 — 서버·TS 설정·개발 스크립트·Inspector·React 뷰 파이프라인
npx -y create-mcp-use-app@latest
cd <app> && npm run dev
#    MCP 엔드포인트 http://localhost:3000/mcp · Inspector http://localhost:3000/mcp/inspector

# 2) 에이전트에게 맡기기 — README의 프롬프트
#    "Build an MCP server: https://mcp-use.com/prompt.md"

# 3) 헤드리스 검사
npm install --save-dev @mcp-use/client
npx mcp-use client connect local http://localhost:3000/mcp
npx mcp-use client local tools list
npx mcp-use client local tools call get-weather city=Tokyo
npx mcp-use screenshot --server local --tool get-weather city=Tokyo --output weather-card.png

# 4) 배포 전 터널 테스트 / 배포
mcp-use dev --tunnel          # 공개 URL로 ChatGPT·Claude에서 테스트
npm run deploy                # Manufact (무료 관측성·분석·evals·프리뷰) 또는 self-hosting
```

- **요구 사항**: npm `mcp-use` 2.15.0 · `node >=22.22.2`. Python 패키지 `mcp-use`는 PyPI에 따로 있다.
- **서버 코드 예**(README): `MCPServer` + `z.object` 입력/출력 스키마 + `server.tool(...)`에 `view: { name: "weather-card" }` → `views/weather-card/view.tsx`에서 `useToolContext<"get-weather">()`·`useCallTool("get-weather")`. `annotations`(readOnlyHint·destructiveHint·openWorldHint)도 붙인다.
- **v1에서 올 때**: README가 에이전트에 줄 프롬프트 *"Migrate this mcp-use project to v2 following https://docs.mcp-use.com/v2/typescript/server/migration"*를 안내한다. 문서 구조는 `/docs/v2/typescript/…`, Python은 `/docs/python/…`.
- **프로토콜 적합성**: Python·Python 클라이언트·TypeScript·TypeScript Node 클라이언트 4종의 적합성(conformance) 워크플로 배지가 README에 있다.

### 4-4 왜 쓸 만한가

- **MCP를 '툴'이 아니라 '앱'으로 만드는 쪽을 한 프레임워크로 덮는다.** ChatGPT 플러그인과 Claude 커넥터에서 렌더되는 React 뷰(MCP Apps)를 툴 정의와 같은 스키마로 바인딩하고, `create-mcp-use-app` 한 명령으로 서버·뷰 빌드·Inspector까지 깔린다. 백엔드 개발자에게는 문서·대시보드·차트 같은 '작은 인터페이스를 채팅 안에 내주는' 일이 가장 현실적인 용도다.
- **검사·검증이 CLI에 있다.** Inspector 화면, 헤드리스 `tools call`, `mcp-use screenshot`(뷰 스크린샷), conformance 배지 — 에이전트가 스스로 MCP 앱을 만들고 검증하는 루프를 짤 수 있다.
- **터널·OAuth·배포까지 기본 제공.** `mcp-use dev --tunnel`로 배포 전에 ChatGPT·Claude에서 바로 테스트하고, `npm run deploy`(Manufact)나 self-host. OAuth 한 줄 어댑터를 README 비교표가 내세운다.
- **오늘 v2.15.0이 MCP Tasks(백그라운드 장기 작업)를 실험적으로 붙였다.** 툴이 즉시 task를 돌려주고 뒤에서 진행·질문·결과를 보고하는 쪽으로 MCP가 넓어지는 흐름을 가장 먼저 반영해 볼 수 있는 프레임워크 중 하나다(프로토콜 2026-07-28).
- **성숙한 생태계**: 2025-03-28 생성, 11,115★, npm 주간 56,910 다운로드, Python 패키지, 기여자 3인 주축(`tonxxd`·`pietrozullo`·`Pederzh`) + 커뮤니티·GitHub Actions 릴리스 파이프라인.

### 4-5 주의점

- **벤치마크는 전부 프로젝트 자체 보고다.** 10,982 ops/s·+36%는 echo 툴 기준의 `benchmark.md` 값이고, 설치 크기 비교는 상대 스택의 peer 의존성을 README가 정한 방식으로 넣어 잰 값이다. 이 글에서 재현하지 않았다.
- **기본 배포·터널이 회사 서비스로 이어진다.** `npm run deploy`는 Manufact(호스팅, 무료 티어에 관측성·분석·evals·제출 준비도 포함), `--tunnel`은 `@mcp-use/tunnel`의 **관리 릴레이**다. 사내 데이터·고객 데이터를 다루는 MCP 서버라면 self-hosting과 터널 대신 자기 도메인으로 먼저 본다.
- **MCP Tasks는 실험적**이다(*"may change in a minor release"*, 프로토콜 2026-07-28 요구). 지원하지 않는 클라이언트·호스트에서는 직접 결과를 돌려주는 경로를 따로 둬야 한다.
- **v1→v2는 마이그레이션이 필요하다** — 2026-08 재작성으로 저장소 큰 구조가 바뀌었고, README 첫머리에도 마이그레이션 프롬프트를 둔다. 오래된 블로그·튜토리얼의 v1 API와 섞이지 않게 본다.
- **열린 이슈 155·저장소 약 146 MB·릴리스 대부분이 자동화 봇 커밋.** 릴리스는 12-29 20:03 canary 승격 → 20:13 릴리스 모드 종료 → 20:25 npm 배포 순으로 몇 분 안에 진행됐다. Node `>=22.22.2`를 요구한다.
- **README가 내세우는 `mcp-use`가 최선이라는 비교표는 자기 주장이다** — 다른 프레임워크(FastMCP TS·공식 SDK v2·xmcp·Skybridge·mcp-handler)의 칸은 README가 고른 기준에서만 유리하다.
- 이 글에서 mcp-use를 설치해 MCP 서버를 띄워 보지는 않았다. 기능은 README·릴리스 노트·커밋·npm registry·X·HN 기준이다.

---

## 5. 고르는 법

| 하고 싶은 것 | 고를 것 | 첫 행동 |
|---|---|---|
| 에이전트 시대의 새 언어를 실험해 본다 | **Blood — 설치** | `curl -fsSL https://blood-lang.org/install.sh \| sh` → `blood new hello` → `blood test` · `blood run` |
| 코딩 에이전트에게 Blood를 쓰게 한다 | **Blood — 스킬** | 에이전트에 *"Set up Blood from https://github.com/anomalyco/blood and read its skill."* → `skills/blood/SKILL.md` |
| 백엔드 코드를 Blood로 짜 본다 | **Blood — sql·http·tui** | `@derive(sql.Row)`+`bsqlite` 테스트, `@derive(http.Api)` 라우터/클라이언트, `blood pkg add` |
| 서비스를 주입해 단위 테스트를 격리한다 | **Blood — `needs`/`provide`** | `fn f() needs { std.sys.Fs }` + `provide { std.sys.MemFs } { … }` |
| 네이티브 윈도 UI를 Blood로 띄운다 | **Blood — `ui`** | `git clone https://github.com/anomalyco/blood && cd blood && blood run ui.checklist.main` (macOS Xcode CLT 16.3+) |
| 에이전트가 만든 장면을 영상으로 뽑는다 | **raea — `render`** | `curl -fsSL https://raea.io/install \| sh` → `raea init` → `raea render hello.tsx -o hello.mp4` |
| Claude Code에서 raea 스킬·훅을 쓴다 | **raea — Claude 플러그인** | `/plugin install raea --marketplace shinyobjectz/raea` (또는 `raea skills install --agent NAME`) |
| 3D 장면·게임을 실시간으로 돌려 본다 | **raea — `play`·`export-game`** | `raea play hello.tsx` → `raea export-game` · three.js는 `<R3F>`/`<Three program>` |
| 결과물 품질을 검사한다(에이전트가 스스로 보게) | **raea — `check`·프레임 캡처** | `raea check hello.mp4` · `raea render scene.tsx -o frame.png --frame 45` |
| Mac 안의 사진·문서를 raea로 찾는다 | **raea — Index** | 앱에서 Index에 넣을 폴더·Apple Photos를 고른다(민감 폴더 제외) |
| MCP 서버를 빠르게 시작한다 | **mcp-use — 스캐폴드** | `npx -y create-mcp-use-app@latest` → `npm run dev` → `localhost:3000/mcp/inspector` |
| ChatGPT·Claude 안에서 보일 MCP 앱(뷰)을 만든다 | **mcp-use — Views** | `views/<name>/view.tsx`에서 `useToolContext`·`useCallTool`·`useModelContext` |
| MCP 앱을 헤드리스로 검증한다 | **mcp-use — CLI** | `npx mcp-use client local tools call …` · `npx mcp-use screenshot …` |
| 배포 전에 ChatGPT·Claude에서 테스트한다 | **mcp-use — tunnel** | `mcp-use dev --tunnel` (관리 릴레이) 또는 자기 도메인 |
| MCP 툴의 장기 작업을 백그라운드로 돌린다 | **mcp-use — MCP Tasks(실험적)** | `tasks: {}` + `ctx.tasks.create()` (프로토콜 2026-07-28) |
| 회사·서비스에 넣을 코드를 고를 때 | 멈춤 | Blood는 pre-alpha·암호/TLS 감사 안 됨, raea는 FSL(경쟁 제품 금지)·프리릴리스, mcp-use는 기본 배포·터널이 Manufact 릴레이 |

- **진행 난이도 순**: raea 설치·`raea init`(분 단위) → mcp-use `create-mcp-use-app`(분 단위) → Blood 설치·`blood new`(분 단위) → raea Claude 플러그인·Index → mcp-use Views·터널·Manufact 배포 → Blood `ui`·`@derive(http.Api)` → Blood로 무언가 제대로 짜기(pre-alpha).
- **"오늘 바로 값어치가 나오는 것"은 raea와 mcp-use다.** raea는 `curl | sh` 뒤 TSX 한 장이면 MP4가 나오고, mcp-use는 스캐폴드 한 명령이면 Inspector까지 뜬다. Blood는 `blood new hello`·속성 테스트·`@derive(http.Api)` 예제를 읽어 보는 것으로 시작하고, 실무 코드는 1.0 전까지 기다린다.
- **같이 쓰는 그림**: 아이디어·화면은 **raea**로 렌더해 보고, 그 결과를 도구로 꺼내 주고 싶으면 **mcp-use**로 MCP 앱(뷰)을 만들어 ChatGPT·Claude에 붙이고, 한 단계 더 나아가 그 MCP 서버를 Blood로 짜 볼 수 있는지 타진해 본다(아직 실험). 셋 다 '에이전트가 쓰고 내 기계에서 돌리는' 쪽이다.

---

## 6. 오늘 함께 떠 있었지만 뺀 것

- **bytedance/deer-flow** — **MIT**, **스타 87,459**·포크 12,524·열린 이슈 1,264·워처 337, Python, 2025-05-07 생성, 12-29 16:12 UTC 푸시, 최신 **v2.2.0(11-04 12:56 UTC)**·v2.1.0(09-24)·v2.0.0(06-25), 오늘 Python 트렌딩 **6번째 +448**. *"An open-source long-horizon SuperAgent harness that researches, codes, and creates. With the help of sandboxes, memories, tools, skill, subagents and message gateway…"* 12-29 16:12 `4f63a1b` gateway 취소 전파 수정, 16:10 `6c59fab` approvals 리뷰어 편집 표시, 15:35 `9491fe3` 취소된 자식 task 처리. X `@PIRLO_JIANG`(12-29 22:39 UTC) *"87,453 星、56 个 middleware、34 个 provider、23 个 skill：拆 ByteDance DeerFlow 2.0 的 super agent harness"*. **뺀 이유**: 아카이브에 한 번도 없던 저장소지만 2025-05 생성의 대형 에이전트 하네스이고 릴리스가 11-04(v2.2.0) 이후 없어 오늘의 새 변화는 12-29 커밋 정도다. '장기 작업을 굴리는 에이전트 하네스' 자리는 12-27 OpenResearch·12-23 Pi·12-23 `goalkit`류 글과 겉돌고, 열린 이슈 1,264·중국어 문서 비중이 높다. 관심 있으면 단독으로.
- **t8y2/motty** — **Apache-2.0**, **스타 5,993**·포크 568·열린 이슈 672, Go, 2026-10-22 생성, 12-29 16:58 UTC 푸시, **v0.5.19(12-29 17:12 UTC)** — 같은 날 v0.5.16(03:30)·v0.5.17(06:43)·v0.5.18(09:06)까지 **하루에 네 릴리스**, 오늘 Go 트렌딩 **6번째 +170**. *"SSH, SFTP, port forwarding, VNC/RDP, AI assistant and MCP in one native window — Go desktop app on Viva, no webview. Also runs in a browser via Docker."* 12-29 커밋: `fix(ssh): report auto-trusted new host keys`(16:12 UTC)·`feat(mcp): notify about approvals instead of raising a window`(15:22 UTC). **뺀 이유**: SSH·원격 데스크톱 클라이언트 자리는 12-06 터미널 세팅 글·12-26 `dsh-Go`·12-19 `cloudroom`과 겹치고, 열린 이슈 672개·하루 네 릴리스는 아직 출렁임이 크다. 맥에서 폰으로 붙는 용도(허드르)와도 다른 데스크톱 앱이다. 홈랩·SSH 작업대를 찾으면 단독으로.
- **BytePioneer-AI/codex-host** — **LGPL-3.0**, **스타 4,647**·포크 499·열린 이슈 103, TypeScript, 2026-07-24 생성, 12-29 18:07 UTC 푸시, 오늘 TS **9번째 +78**. *"Codex-grade GUI for multi-agent coding — seamless cross-harness delegation, multi-agent group chats, and cross-machine agent collaboration."* **뺀 이유**: '여러 코딩 에이전트를 한 화면에서' 자리는 12-25 `t3code`·12-27 `dsh-Go`·12-09 `Orca`·12-19 `cloudroom`·12-26 `pi-web` 글에서 반복돼 왔고, LGPL-3.0·+78로 오늘의 새로움도 작다.
- **kingcharleslzy-ai/dsh-purge** — **MIT**, **스타 23,053**·포크 6,528·열린 이슈 56, JavaScript, 2026-10-16 생성, 12-29 15:57 UTC 푸시, 오늘 JS **3번째 +309**. *"dsh-purge Community · DeepSeek Harness 社区维护版：宿主兼容、状态诊断、提示词管理、更新与本机备份回滚。"* 토픽에 `jailbreak`·`prompt-injection`·`prompt-management`·`rollback`이 붙어 있다. **뺀 이유**: 특정 하네스(DeepSeek Harness) 커뮤니티 전용이고, 첫-party 도구가 아니라 프롬프트·롤백 도구라 쓰지 않는다. `jailbreak`·`prompt-injection` 토픽도 신뢰를 떨어뜨린다.
- **TencentCloud/CubeSandbox** — 라이선스 **NOASSERTION**, **스타 13,773**·포크 1,292·열린 이슈 258, Go, 2026-04-10 생성, 12-29 14:36 UTC 푸시, 오늘 Go **3번째 +12**. *"Instant, Concurrent, Secure & Lightweight Sandbox for AI Agents."* **뺀 이유**: 오늘 증가 +12로 작고, 에이전트 샌드박스 자리는 12-25 `sandbox-runtime` 글과 겹치며, 라이선스도 GitHub가 분류하지 못한다.
- **runkids/skillshare** — **MIT**, **스타 3,902**·포크 291·열린 이슈 289, Go, 2026-01-14 생성, 12-29 22:29 UTC 푸시, 오늘 Go **8번째 +9**. *"Sync skills, agents, MCP, plugins to all AI CLI tools with one command and simplify team sharing."* 토픽에 `herdr-layout`·`herdr-mod`·`skills-audit` 등이 붙어 있다. **뺀 이유**: 오늘 +9로 작고, '스킬을 여러 도구에 동기화' 자리는 12-23 6절 `vercel-labs/skills`·12-26 6절 스킬 관리 도구와 겹친다.
- **MiniMax-AI/minimax-code** — **MIT**, **스타 4,488**·포크 488·열린 이슈 294, TypeScript, 2026-06-01 생성, **최근 푸시 12-18 12:31 UTC**(11일 전), 오늘 TS **4번째 +268**. *"MiniMax Code: Delivering Intelligence Under Cost and Attention Constraints"* — 최근 24~48시간의 새 변화가 아니라 재조명이라 뺐다.
- **EthanYoQ/Pagekin** — 3,936★, TS **5번째 +122** — 중국어 AI 장편소설 쓰기 앱(Windows·macOS). 개발 도구가 아니다.
- **codeforreal1/compressO** — 5,238★, TS 16번째 +23 — 영상·이미지·음성 압축 앱.
- **harry0703/MangoDisk** — 8,044★, Rust 3번째 +162 — macOS·Windows·Linux 디스크 정리·중복 삭제 도구. 파일을 지우는 도구라 권하지 않는다.
- **physicsdolphin/nv-uefi-unlocker** — 4,387★, Rust 4번째 +452 — NVIDIA GPU UEFI 언락. 개발 도구가 아니다.
- **andrew-babo/gflow4ai** — **MIT**, **스타 2,062**(12-29 09:47 UTC 생성, 하루 만)·포크 40·열린 이슈 0, TypeScript, 12-29 10:59 UTC 푸시. *"GFlow for AI Agents — a free, open-source Windows studio that lets Claude, ChatGPT, Cursor or any MCP/REST agent create images and videos with your own Google Flow accounts."* **뺀 이유**: Windows 전용 Electron 스튜디오이고, 사용자 본인의 Google Flow 계정으로 이미지·영상을 만드는 구조라 계정·약관 위험이 따로 있다. 만든 지 하루.
- **anomalyco/switchblade · s-kris/transfuse · R44VC0RP/bleed · ilyasakin/bloodpdf** — Blood 생태계로 2절에 이름을 올렸다(switchblade MIT 539★ 12-28 생성 키보드 런처 · transfuse MIT 245★ 12-29 생성 1.8 MB API 클라이언트 · bleed MIT 203★ 12-29 생성 브라우저 디자인 툴 · bloodpdf MIT 177★ 12-28 HTML→PDF). 모두 만든 지 하루~이틀이고 커뮤니티 코드라 보안 감사가 없다. 셋(언어·렌더·MCP)과 자리가 달라 단독 소개는 미뤘다.
- **rileycx/better-microcopy** — **0BSD**, 242★, Python, 12-29 02:06 UTC 생성. *"A skill for coding agents to write clearer button labels, dialogs, and error messages."* **뺀 이유**: 하루 된 작은 스킬이고, UI 문구 스킬 자리는 프론트디자인 글들(12-01·12-22 등)과 가깝다.
- **xikhar/shadeland**(MIT, 128★, 12-29 08:03 UTC — *"A hand-painted tropical island you can reshape in the browser. Plain WebGL 2, no libraries, no assets."*) · **andrewtdiz/anime-meadow**(MIT, 134★, 12-28 16:52 UTC — *"An anime-style landscape built entirely from code in Clay Engine"*) · **omaribrahim6/agent-comms**(MIT, 127★, 12-28 — *"Coordinate many AI agents and people through one GitHub issue"*) — 하루~이틀 된 작은 신작. 3D 자리는 raea로 골랐고, 12-29 글 `claymation`의 Clay 계열 실험으로만 적는다.
- **elsyegvirre/TokenPulse** — MIT, 171★, 12-29 11:58 UTC 생성, `size` 9 KB. *"System tray kill-switch & real-time cost tracker for AI APIs and local agents."* 같은 작성자가 같은 날 만든 `Clipboard-crypto-guard`(418★)·`Priv-esc-auditor`(411★)·`ClipBrain`(160★) 등이 나란히 떠 있다 — 실사용 검증이 없는 대량 신작이라 뺐다.
- **SandAI-org/MAGI-2** — 라이선스 **NOASSERTION**, 657★, Python, 12-28 14:07 UTC 생성. *"Inference code for MAGI-2, an open-weight audio-video generation model (T2V, I2V, R2V)."* X `@AnotherCodingX`(12-29 23:18 UTC)는 *"Sand AI open-sourced 482B audio-video model MAGI-2"*라고 적었다. **뺀 이유**: 모델 추론 코드(대규모 GPU)라 오늘의 도구·스킬·MCP 자리와 다르고, 이 글에서 가중치·성능을 확인하지 않았다.
- **JLSteenwyk/iris** — **MIT**, 308★, Python, 2026-12-18 생성, 12-29 21:09 UTC 푸시. *"Iris · The art of scientific visualization. 17 open-source skills for scientific plotting, illustration, graphical abstracts and accessible…"* X `@webtkdev`(12-29 23:07 UTC)가 17개 스킬(차트 정직성: 전체를 합치면 기울기가 음인데 종별로 나누면 양인 예 등)·Python 3.12+·옛 이름 Scientific Visualization Skills를 소개했다. **뺀 이유**: 논문·과학 차트용 스킬이고 308★로 작다. 그래프·대시보드용으로 관심 있으면 단독으로.
- **ibelick/ui-skills** — **MIT**, **스타 12,781**·포크 611·열린 이슈 39, TypeScript, 2026-01-07 생성, **최근 푸시 12-26 08:28 UTC**. *"Skills for Design Engineers"*. X `@AKhomssi`(12-29 22:59 UTC)가 UI Skills·Lottie Motion Design Skill·Claude Code Game Studios 3개를 묶어 소개했다. **뺀 이유**: 최근 24~48시간의 새 변화가 아니고(12-26 푸시), 아카이브에는 없지만 프론트 디자인 스킬 자리는 이미 여러 편이다.
- **LottieFiles/motion-design-skill** — **MIT**, **스타 5,289**·포크 453·열린 이슈 13, 마지막 푸시 **2026-11-23**. *"Universal motion design principles for AI agents — timing, easing, choreography, and Disney animation principles adapted for UI"*. X `@shinbigan_ai`(12-29 21:55 UTC)가 소개했지만 5주 전 멈춘 저장소다.
- **vercel-labs/skills** — **MIT**, **스타 45,690**·포크 4,201·열린 이슈 838, TypeScript, **v1.13.0(12-29 05:03 UTC)·v1.13.1(12-29 10:14 UTC)** — 오늘 하루에 릴리스 두 개, 12-29 10:13 UTC `fix(git)` 커밋. X `@95endless_rain`(12-29 23:24 UTC)은 *"12月29日 vercel-labs/skills 单日 +560★"*라며 스킬 설치 도구·`skills-lock.json`(내용 해시·commit)·"78개 에이전트"를 소개했다. **뺀 이유**: 12-23 6절에서 "오늘 새로 떠오른 것이 아니라 이미 여러 글에서 `npx skills add`로 반복됐고 열린 이슈가 많다"며 뺐던 도구이고, 오늘의 릴리스도 점·보안 수정이다. 스킬 공급망을 다룰 때 단독으로 다시 볼 만하다.
- **오늘 트렌딩 상단의 이미 다룬 것들(12-30 08:24 KST 기준)**: **전체** — 0x0funky/agent-sprite-forge(+2,028 — 12-26 글) · BitterSecurity/Decepticon(+2,514 — 12-16 글) · Thysrael/Horizon(+1,223 — 12-16 글) · thisnick/agent-wechat(+1,875 — 12-28 6절) · shinyobjectz/raea(+222 — 오늘 3절) · infiniflow/ragflow(+273 — 표준) · Panniantong/Agent-Reach(+1,682 — 12-28 글) · mattpocock/skills(+1,073 — 기존) · pbakaus/impeccable(+528 — 기존) · HeyPuter/everything(+865 — 12-28 6절) · NousResearch/hermes-agent(+365 — 제외 이력); **TypeScript** — shinyobjectz/raea(1번째 +222 — 오늘) · lusor-ai/lusor(2번째 +816 — 12-28 글) · anhao/ai-pose-gallery-zh(3번째 +425 — 12-28 6절) · MiniMax-AI/minimax-code(4번째 +268 — 위) · EthanYoQ/Pagekin(5번째 +122 — 위) · Bennettxai/FounderOS(6번째 +169 — 12-29 6절) · heygen-com/hyperframes(7번째 +715 — 12-28 6절) · remotion-dev/remotion(8번째 +214 — 표준) · BytePioneer-AI/codex-host(9번째 +78 — 위) · thesysdev/openui(10번째 +441 — 12-07 글) · tashfeenahmed/freellmapi(11번째 +396 — 12-29 6절) · ruvnet/ruflo(12번째 +89 — 12-29 6절) · langfuse/langfuse(13번째 +46 — 표준) · tobi/qmd(14번째 +48 — 12-20 글) · agegr/pi-web(15번째 +82 — 12-26 6절) · codeforreal1/compressO(16번째 +23 — 위) · pingdotgg/t3code(17번째 +1,412 — 12-25 6절); **Python** — agent-sprite-forge · Decepticon · Horizon · Agent-Reach · hermes-agent · bytedance/deer-flow(+448 — 위) · Alishahryar1/free-claude-code(+219 — 기존) · OpenBMB/VoxCPM(+861 — 12-29 6절) · google/langextract(+122 — 표준) · usestrix/strix(+268 — 12-23) · yushui2022/Moltskin-Browser(+500 — 12-27) · opendatalab/MinerU(+1,150 — 12-27 글) · ComposioHQ/awesome-claude-skills(+71 — 목록) · 0x4m4/hexstrike-ai(+172 — 오래된 펜테스트 MCP) · MatthewPDingle/GTOpen(+25 — 포커 솔버); **Rust** — thisnick/agent-wechat(+1,875) · pbakaus/impeccable(+528) · harry0703/MangoDisk(+162 — 위) · physicsdolphin/nv-uefi-unlocker(+452 — 위) · t8y2/dbx(+193 — 12-18 6절) · flectar/mail(+186 — 12-29 6절) · zalify/offdesk(+107 — 12-26 6절) · herdrdev/herdr-app(+30 — 기존 도구) · AprilNEA/OpenLogi(+115 — 마우스 드라이버) · akitaonrails/ai-memory(+34 — 12-19 기존 확인); **Go** — infiniflow/ragflow(+273) · BaaRai/ARTEX(+1,653 — 12-13 글) · TencentCloud/CubeSandbox(+12 — 위) · vxcontrol/pentagi(+107 — 자동 펜테스트) · RuoJi6/ARTEX(+64 — ARTEX 커뮤니티) · t8y2/motty(+170 — 위) · sqlc-dev/sqlc(+4 — 표준) · runkids/skillshare(+9 — 위) · meshery/meshery(+45) · Tencent/WeKnora(+56) · gastownhall/beads(+33 — 기존 메모리 도구) · projectdiscovery/nuclei(+35) · binwiederhier/ntfy(+34) · jesseduffield/lazygit(+36) · netbirdio/netbird(+42) · egoist/mygo(+72) · chu0119/Pojun(+11); **JavaScript** — HeyPuter/everything(+865) · addyosmani/agent-skills(+235 — 12-07 글) · kingcharleslzy-ai/dsh-purge(+309 — 위) · coreyhaines31/marketingskills(+327 — 12-24 글) · DaxPerera/after-effects-mcp(+71 — 12-29 6절) · cloudflare/security-audit-skill(+289 — 12-12 글) · affaan-m/ECC(+742 — 12-21 글) · jgraph/drawio(+20) · liabru/matter-js(+28); **Shell** — mattpocock/skills(+1,073) · msitarzewski/agency-agents(+327 — 12-26 6절) · obra/superpowers(+562 — 12-06 글) · wondelai/skills(+184 — 12-27 글) · Donchitos/Claude-Code-Game-Studios(+170 — 12-26 6절) · rawfilejson/awesome-osint-arsenal(+45) · VoltAgent/awesome-claude-code-subagents(+22) · nvm-sh/nvm(+33); **HTML** — cathrynlavery/diagram-design(+243 — 12-28 6절) · ProletRevDicta/Prolet(+20) · eternity4719/HowToLiveBetter(+94 — 중국어 인생 가이드) · aishwaryanr/awesome-generative-ai-guide(+20) · open-knowledge-format/open-knowledge-format(+17 — 12-29 6절) · cdyforever/how-to-live-better(+25) · op7418/guizang-ppt-skill(+44 — 12-22 6절); **C++** — google/or-tools(+569 — 12-27 6절) · google/filament(+92) · jrouwe/JoltPhysics(+73) · simdjson/simdjson(+9) · gcc-mirror/gcc(+7) · TokisanGames/Terrain3D(+66) · dolphin-emu/dolphin(+13) · PixarAnimationStudios/OpenUSD(+17) · recastnavigation/recastnavigation(+31) · nlohmann/json(+13) · microsoft/BitNet(+51) · boykopovar/AnyPS5(+39) · turanszkij/WickedEngine(+12) · Niko1221/Strata(+574); **Jupyter Notebook** — NVIDIA-NeMo/Nemotron(+41) · rasbt/LLMs-from-scratch(+83) · anthropics/claude-cookbooks(+72) · karpathy/micrograd(+31) · microsoft/generative-ai-for-beginners(+77) 등. 표준 도구는 표준이라는 이유로 뺐다.
- **오늘 만든 지 하루된 저장소들(12-27~29 생성, 익명 GitHub 검색 `created:>2026-12-27 stars:>20`에서)** — **zhinea/tinydroid**(2,201★ — 12-29 6절) · **andrew-babo/gflow4ai**(2,062★ — 위) · **NarYuki/Droidmony**(AGPL-3.0, 1,446★ — *"HarmonyOS as an ordinary app on arm64 Android phones: no VM, no root"*) · **constantterm/gln**(Apache-2.0, 1,287★, Lean — *"Langlands reciprocity for GL_n over number fields and Grand Riemann Hypothesis"* 증명 저장소, HN 277점 12-29; 개발 도구 아님) · **FogTsuchikage/Lossless-Scaling-Desktop**(1,108★, 라이선스 없음 — 유료 앱 이름을 쓴 클론 의심으로 거름) · **farrashaykar/not-just-x**(659★ — 12-29 6절) · **SandAI-org/MAGI-2**(657★ — 위) · **anomalyco/switchblade**(539★ — 2절·위) · **WindySha/WinDroid**(GPL-3.0, 512★ — Android 위에서 Windows 10 Mobile ARM64) · **every-app/openhawk**(477★ — 12-29 6절) · **LayoutXML/Umber-Finch-check**(432★ — 12-29 6절) · **HHAKOBIAN/claudus**(MIT, 309★, TS — Mac·Windows·Linux용 Claude Code GUI·에디터, 12-28 생성; t3code·Orca·codex-host와 자리 겹침) · **deaconblue5/GunRun**(GPL-3.0, 264★ — Metal Slug 게임을 네이티브로 재컴파일한 팬 프로젝트) · **s-kris/transfuse**(245★ — 2절·위) · **rileycx/better-microcopy**(242★ — 위) · **kevinzhow/mili-tts**(Apache-2.0, 218★ — 중국어 소형 TTS, Rust·GGUF) · **R44VC0RP/bleed**(203★ — 2절·위) · **ant-research/DT-OCR**(Apache-2.0, 187★ — OCR) · **ilyasakin/bloodpdf**(177★ — 2절·위) · **elsyegvirre/TokenPulse** 외(171★ — 위) · **xikhar/shadeland**(128★ — 위) · **andrewtdiz/anime-meadow**(134★ — 위) · **omaribrahim6/agent-comms**(127★ — 위) · **dodoflump/K3XPC**(164★ — Killzone 3 네이티브 팬 프로젝트) · **thumanggors/cancut**(GPL-3.0, 163★ — Rust 영상 편집기) · **Deepsleep114/prism-glow**(GPL-3.0, 145★ — Codex용 Windows 배경화면 연동) · **w1lliam1338/devmp**(GPL-2.0, 142★ — VMProtect 디버추얼라이저, 신뢰 불가) · **NEORUAA/OpenMiuiHome**(AGPL-3.0, 124★) 등. 하루~이틀 된 저장소라 검증이 없다.
- **HN 12-29 상위 글은 대부분 뉴스·논쟁이었다** — *"Unauthorized exfiltration from a testing environment"*(1,447점·737댓글, blog.google 14:16 UTC) · *"I'm starting to feel like I need a lawyer present when talking to Claude"*(875·391) · *"Sony updates PlayStation privacy policy with AI rules users can't opt out of"*(683·383) · *"Anthropic removes Claude feature that silently scanned your devices"*(621·242, The Verge) · *"Why Anthropic is a bad company"*(586·246) · *"Europe's Electricity, Live"*(519·217) · *"A 26-year-old glibc bug that gives you root without a password"*(508·178) · *"Marlin-4B, 2.6 GB model beating Mistral 24B and Gemma 12B at 115T/s"*(414·110, `simeronAI/marlin` — 모델 벤치 주장은 제목 값) · *"Be careful, you cannot trust vibe coded projects even if they are open source"*(242·174) · *"Show HN: Kanti TTS – 254KB CPU-Only, Open-Source Neural TTS Model"*(207·77, `kantiai.com`) · *"Anthropic has lost the plot"*(182·46) · *"What is \"Glistening Summit\"? Evidence of more fingerprinting inside Claude?"*(177·26) · *"The great de-skilling of tech workers"*(154·180) · *"Claude Deleted the Work. Anthropic Filed the Patent. You're Holding the Bag"*(76·19) · *"Opus 5.6 refuses to write Umber Finch"*(83·21) · *"ConfusedTCP: Linux remote kernel memory corruption on default configuration"*(113·18) · *"A 26-year-old glibc bug…"* · *"SBCL 2.7"*(108·27) · *"The First Collisions for MD5 + SHA-1 and MD5 + SHA-0"*(123·13, `kpdyer/dualcoll`) · *"Why is everyone making the same game?"*(87·21) · *"Ask HN: Best short but information dense books?"*(171·123). **Marlin-4B**·**Kanti TTS**는 모델/TTS 자체라 오늘의 도구·스킬·MCP 자리와 다르고 이 글에서 수치를 확인하지 않아 6절에만 적는다. Anthropic 관련 사안은 12-29 6절의 Umber Finch 기록을 참고.
- **X에서 눈에 띄었지만 다루지 않은 것** — `@Chendafu0`(12-29 23:14 UTC)가 소개한 Z-Library 터미널 MCP·스킬 `zlib`(계정 필요, 불법 복제 도서관 연동이라 다루지 않음) · `@Redcat708675737`(22:35 UTC) `jiji262/douyin-downloader` 스킬(중국 더우인 전용) · `@TubeLabHQ`(23:04 UTC) `TubeLabHQ/youtube-research-skills` · `@AIchanyi`(22:30 UTC) Muse Video 프롬프트 스킬 · `@anstapnever`(23:00 UTC) 광고 제작용 20개 저장소 목록(대부분 기존 아카이브·표준) · `@thibaultbessonm`(23:09 UTC) "Google Search MCP가 내려간다"며 만든 무료 대체 MCP(기사 링크뿐 저장소 확인 안 됨) · `@TiagerBao`의 `mcp-use v2` 소개는 4절에 반영. `@grok`이 답한 Popost는 포스트 구조 분석 스킬 소개글이었다(저장소·라이선스 미확인).

---

## 7. 참고 링크

- anomalyco/blood: https://github.com/anomalyco/blood · https://blood-lang.org · https://blood-lang.org/install.sh · `README.md` · `README.zh.md` · `LICENSE`(MIT) · `skills/blood/SKILL.md` · `.github/SECURITY.md` · `docs/windows-bootstrap.md` · `docs/targets.md` · `docs/compiler-workflow.md` · `docs/guide/README.md` · 릴리스 https://github.com/anomalyco/blood/releases/tag/v0.0.26 · HN https://news.ycombinator.com/item?id=51013015
- Blood 생태계: anomalyco/switchblade https://github.com/anomalyco/switchblade · s-kris/transfuse https://github.com/s-kris/transfuse · R44VC0RP/bleed https://github.com/R44VC0RP/bleed (https://bleed.build) · ilyasakin/bloodpdf https://github.com/ilyasakin/bloodpdf · hashgraph-online/awesome-blood https://github.com/hashgraph-online/awesome-blood · neiii/awesome-blood https://github.com/neiii/awesome-blood · bikinmotion/bloodmotion https://github.com/bikinmotion/bloodmotion · saboorsarem/Blood-Office https://github.com/saboorsarem/Blood-Office · withyoungblood/youngblood https://github.com/withyoungblood/youngblood (https://withyoungblood.org) · hashgraph-online/blood-scanner https://github.com/hashgraph-online/blood-scanner · X @thenewstack https://x.com/thenewstack/status/2138032422478307402 · @teapotbytes https://x.com/teapotbytes/status/2138043346589499628 · @paralinq https://x.com/paralinq/status/2138042770292084752 · @DNack2025 https://x.com/DNack2025/status/2138053708487254277 · @MarkSchellhas https://x.com/MarkSchellhas/status/2138052376862896238
- shinyobjectz/raea: https://github.com/shinyobjectz/raea · https://raea.io · https://raea.io/made/ · https://raea.io/why/ · https://raea.io/learn/ · https://raea.io/install · `README.md` · `LICENSE`(FSL-1.1-ALv2) · `NOTICE` · `docs/settings.md` · https://github.com/shinyobjectz/raea-films · 릴리스 https://github.com/shinyobjectz/raea/releases/tag/v2.0.0-rc1 · X @heyyasirr https://x.com/heyyasirr/status/2137786111430967573 · @TOMAW135 https://x.com/TOMAW135/status/2137879575329972597 · @Torerone https://x.com/Torerone/status/2137926631742128502 · @samsom32450 https://x.com/samsom32450/status/2138024942268785015
- mcp-use/mcp-use: https://github.com/mcp-use/mcp-use · https://mcp-use.com · https://mcp-use.com/docs · https://mcp-use.com/prompt.md · https://inspector.mcp-use.com/inspector · https://manufact.com · `README.md` · `LICENSE`(MIT) · `benchmark.md` · `SECURITY.md` · 릴리스 https://github.com/mcp-use/mcp-use/releases/tag/mcp-use%402.15.0 · npm https://www.npmjs.com/package/mcp-use · https://www.npmjs.com/package/create-mcp-use-app · PyPI https://pypi.org/project/mcp-use/ · HN https://news.ycombinator.com/item?id=44747229 · https://news.ycombinator.com/item?id=49198472 · X @ai_fengshou https://x.com/ai_fengshou/status/2137890627174146484 · @TiagerBao https://x.com/TiagerBao/status/2138054026730393648 · @pederzh https://x.com/pederzh/status/2137900654316368111
- 6절 참고: bytedance/deer-flow https://github.com/bytedance/deer-flow · t8y2/motty https://github.com/t8y2/motty · BytePioneer-AI/codex-host https://github.com/BytePioneer-AI/codex-host · kingcharleslzy-ai/dsh-purge https://github.com/kingcharleslzy-ai/dsh-purge · TencentCloud/CubeSandbox https://github.com/TencentCloud/CubeSandbox · runkids/skillshare https://github.com/runkids/skillshare · MiniMax-AI/minimax-code https://github.com/MiniMax-AI/minimax-code · EthanYoQ/Pagekin https://github.com/EthanYoQ/Pagekin · codeforreal1/compressO https://github.com/codeforreal1/compressO · harry0703/MangoDisk https://github.com/harry0703/MangoDisk · physicsdolphin/nv-uefi-unlocker https://github.com/physicsdolphin/nv-uefi-unlocker · andrew-babo/gflow4ai https://github.com/andrew-babo/gflow4ai (https://gflow4ai.andrewbabo.com) · rileycx/better-microcopy https://github.com/rileycx/better-microcopy · xikhar/shadeland https://github.com/xikhar/shadeland (https://xikhar.github.io/shadeland/) · andrewtdiz/anime-meadow https://github.com/andrewtdiz/anime-meadow · omaribrahim6/agent-comms https://github.com/omaribrahim6/agent-comms · elsyegvirre/TokenPulse https://github.com/elsyegvirre/TokenPulse · SandAI-org/MAGI-2 https://github.com/SandAI-org/MAGI-2 · JLSteenwyk/iris https://github.com/JLSteenwyk/iris · ibelick/ui-skills https://github.com/ibelick/ui-skills · LottieFiles/motion-design-skill https://github.com/LottieFiles/motion-design-skill · vercel-labs/skills https://github.com/vercel-labs/skills · NarYuki/Droidmony · constantterm/gln https://github.com/constantterm/gln · WindySha/WinDroid · HHAKOBIAN/claudus https://github.com/HHAKOBIAN/claudus · deaconblue5/GunRun · kevinzhow/mili-tts · ant-research/DT-OCR · dodoflump/K3XPC · thumanggors/cancut · Deepsleep114/prism-glow · w1lliam1338/devmp · NEORUAA/OpenMiuiHome · simeronAI/marlin https://github.com/simeronAI/marlin · kantiai.com https://kantiai.com/ · kpdyer/dualcoll https://github.com/kpdyer/dualcoll · zlib(Z-Library MCP) · jiji262/douyin-downloader · TubeLabHQ/youtube-research-skills https://github.com/TubeLabHQ/youtube-research-skills · mcp-use/webmcp-inspector https://github.com/mcp-use/webmcp-inspector
- 오늘의 원자료: GitHub 트렌딩 https://github.com/trending (전체·TypeScript·Python·Rust·Go·JavaScript·Shell·HTML·C++·Jupyter Notebook, 2026-12-30 08:24 KST 읽음) · GitHub 검색 API `created:>2026-12-27 stars:>20` (익명 curl, 08:27 KST) · Hacker News Algolia https://hn.algolia.com/api/v1/search_by_date · X `xsearch`(2026-12-26~30 창, 7회)
- 같은 주제의 지난 글: 12-29 AutoRAG·claymation·feynman · 12-28 Agent Reach·funes·Lusor · 12-27 OpenResearch·MinerU·wondelai/skills · 12-26 dsh-Go·agent-sprite-forge·future-agi · 12-25 sandbox-runtime·demolab·paywall-expert · 12-24 freefall·zerolang·walk-in-skill · 12-23 open-code-review·ego-lite·Pi · 12-22 MengTo/Skills·NOCA·agent-governance-toolkit · 12-21 ECC·jcode·reverse-api-engineer · 12-20 caveman·Pascal Editor·Mimik · 12-19 cinetic·cloudroom·anarlog · 12-18 gemini-skills·magpie·Humanoit · 12-17 claude-code-best-practice·explainer-video·Physika · 12-16 Skill Seekers·Decepticon·Horizon · 12-15 TokenEconomizer·blender-skills·youtube-agent-skill · 12-14 claude-animated-shorts·wigolo·llmfit · 12-13 Concat·ARTEX·pixelcore · 12-12 pstack·Ponytail·Cloudflare security-audit·GenOffice · 12-11 tear·Hindsight·threejs-game-skills · 12-10 Context Mode·awesome-design-md·ffmpeg-skill · 12-09 Orca·oMLX·last30days · 12-08 AutoClip·Chrome DevTools MCP·Archify · 12-07 fframes·Forma·OpenUI · 12-06 Claude Code·Codex 인기 스킬·플러그인 · 12-05 사내 코드·메신저 온보딩 29선 · 12-01 Leonxlnx/taste-skill·UI UX Pro Max
