---
image: "https://flylikeb.github.io/archive/assets/covers/agent-workflows.webp"
title: "플러그인은 표준이 되고 · 스킬은 설치 전에 검사하고 · 픽셀아트는 3D 조명으로 빛난다 — cursor/plugins · NVIDIA/SkillSpector · Wet Pixels (2026-12-31)"
archive_category: agent-workflows
date: 2026-12-31
summary: "Cursor가 플러그인 규격과 공식 플러그인을 한 저장소에 공개한 cursor/plugins(MIT — README 기준, 루트 LICENSE 파일 없음, TypeScript, 스타 32,579, 2026-12-30 23:24 UTC GitHub 트렌딩 전체 1번째·TypeScript 1번째 +2,631, 2026-01-23 생성 — 618개 플러그인(third_party 601 + first-party 17), 각 플러그인 폴더에 `.cursor-plugin/plugin.json` manifest와 skills·rules·commands·agents·hooks·mcpServers, `schemas/plugin.schema.json` 21개 필드, Cursor `/add-plugin create-plugin`·pstack은 Claude Code `/plugin marketplace add cursor/plugins` 후 `/plugin install pstack@cursor-plugins`, `.claude-plugin/marketplace.json`에는 origin-apps·pstack 둘만, 세 번째 플러그인 자동 머지 워크플로(auto-merge-new-plugins.yml)는 사람 없이 머지하되 로컬 명령 MCP·스킬·훅·명령·에이전트가 없는 고정 https URL MCP 전용과 리뷰 봇 `plugin-review/tests` 성공을 요구, 열린 이슈 821 — 12-12 pstack 글에서 저장소만 인용했던 원본의 첫 정면 정리, 루트 라이선스 파일 없음·README 'MIT'뿐·릴리스 없음·커뮤니티 X에서 '스킬이 한 줄짜리' 비판), NVIDIA가 공개한 AI 에이전트 스킬 보안 스캐너 NVIDIA/SkillSpector(Apache-2.0, Python, 스타 31,254, 2026-12-30 23:24 UTC Python 트렌딩 14번째 +121, 2026-03-21 생성·v2.14.0 12-15 18:20 UTC·릴리스 28개·PyPI skillspector 2.14.0, arXiv 2612.38115 12-23 — `uv tool install --python 3.13 skillspector`, Git URL·ZIP·폴더·단일 파일 스캔, 17개 범주 71개 취약점 패턴(프롬프트 인젝션·데이터 유출·권한 상승·공급망·MCP 최소권한·MCP 툴 포이즈닝), 정적 11개 분석기+선택 LLM 두 단계, OSV.dev CVE 조회, 0~100 점수(0-20 SAFE·21-50 CAUTION·51-80/81-100 DO NOT INSTALL), terminal·JSON·Markdown·SARIF, `skillspector mcp` 단일 도구 `scan_skill`, exit code 0/1/2, 스킬은 절대 실행 안 함 — LLM 분석 기본 켜짐이라 파일 내용이 제공자(기본 nv_build)로 전송·`--no-llm`으로 차단, OSV.dev 조회 기본 전송·로컬 스냅샷 가능, 정적 분석만이라 비영어·이미지 속 공격·암호화/바이너리·런타임 못 봄, YARA 사전 빌드 휠 Python 3.12/3.13만, X에서 '오탐 41건 중 실제 위험 0건, 체크리스트로만' 비판), 12-30 17:21 UTC 공개 6시간 만에 스타 1,758을 모은 픽셀아트 에이전트 스킬 DeadInternetStudios/wet-pixels(MIT, Python, 오늘 만든 저장소, 스타 1,758·포크 189, 커밋 2개·릴리스 v0.2.0-alpha→alpha.1 프리릴리스 — 에이전트에 저장소 링크를 주고 `skills/pixel/SKILL.md` 설치, Claude Code `/pixel XXX`·Codex `$pixel XXX`, Python 3.10+·Pillow 10+, `pixel doctor`·`pixel import`·`pixel proof`·`pixel export --no-godot`·`pixel catalog`·`pixel plan`·`pixel stage`·`pixel live`, PNG 스프라이트 시트+actor.json(프레임·피벗·타이밍)·WebP·편집 레이어, Godot 4.8에서 실시간 3D 조명·그림자·날씨·시간대, 이미지/영상 생성 모델 미사용·서비스·계정·텔레메트리 없음 — alpha·커밋 2개·1계정·이슈 이력 없음·조명은 Godot 4.8 필수·자체 추천 모델(Astra 6.3/Opus 5.6/Sonnet 5.6)) — 2026-12-31 08:24~08:35 KST에 저장소·라이선스·스타·트렌딩·설치·주의점을 직접 확인했다. xsearch는 정상 동작했다. l0ng-ai/openidea·CopilotKit/OpenBot·superplanehq/superplane·longbridge/nsh·heydamir/unslop·jackwener/OpenCLI·Gentleman-Programming/engram·luisMDev/game-mechanics-skill·xraymemory/shrooms.md 등은 6절에 근거와 뺀 이유를 적었다."
tags: ["cursor/plugins", "Cursor", "플러그인", "plugin.json", "마켓플레이스", "marketplace.json", "Claude Code", "Codex", "에이전트 스킬", "pstack", "create-plugin", "pr-review-canvas", "NVIDIA/SkillSpector", "SkillSpector", "NVIDIA", "스킬 보안", "프롬프트 인젝션", "MCP 보안", "OSV.dev", "SARIF", "Apache-2.0", "Wet Pixels", "DeadInternetStudios/wet-pixels", "픽셀아트", "스프라이트 시트", "Godot", "3D 조명", "Python", "MIT", "OpenIDEA", "l0ng-ai/openidea", "CopilotKit/OpenBot", "superplanehq/superplane", "longbridge/nsh", "OpenCLI", "engram", "unslop", "game-mechanics-skill", "shrooms.md", "Kandinsky3D"]
---

# 플러그인은 표준이 되고 · 스킬은 설치 전에 검사하고 · 픽셀아트는 3D 조명으로 빛난다 — cursor/plugins · NVIDIA/SkillSpector · Wet Pixels (2026-12-31)

- **무엇을 정리했나**: 2026-12-30~31 사이 GitHub 트렌딩·X에서 새로 당겨진 것 중, (1) **Cursor가 플러그인 규격과 공식 플러그인을 한 저장소에 공개한 `cursor/plugins`** — 오늘 GitHub 트렌딩 **전체 1번째·TypeScript 1번째(+2,631, 스타 32,571)**, 12-12 `pstack` 글에서 원본 저장소로만 인용했던 곳을 규격·플러그인 목록·자동 머지 규칙까지 정면으로 읽었다, (2) **NVIDIA가 공개한 AI 에이전트 스킬 보안 스캐너 `NVIDIA/SkillSpector`** — 12-30 저녁(UTC) X에서 중국어·영어 게시물이 몰리고 Python 트렌딩 14번째(+121), arXiv 2612.38115(12-23)가 붙은 도구다, (3) **12-30 17:21 UTC 공개 6시간 만에 스타 1,758을 모은 픽셀아트 에이전트 스킬 `DeadInternetStudios/wet-pixels`** — 오늘 만든 저장소인데 X 게시물이 16:42~23:01 UTC에 잇달았고, Claude Code·Codex에서 `/pixel`·`$pixel`로 픽셀아트를 그리고 Godot 4.8에서 실시간 3D 조명·날씨를 얹는다. 자리가 서로 겹치지 않는 셋을 골랐다(플러그인 표준 / 스킬 보안 검사 / 3D·게임 픽셀아트 스킬).
- **확인 시각**: 2026-12-31 08:24~08:35 (KST) = 2026-12-30 23:24~23:35 (UTC). 스타·포크·워처·열린 이슈·라이선스·생성일·최근 푸시·최근 커밋·릴리스·기여자·저장소 크기·주 언어·토픽은 **08:31 KST(23:31 UTC) `gh api` 스냅샷**이고, 트렌딩 순위·'+오늘' 증가분·트렌딩 페이지의 별/포크는 **08:24~08:25 KST(23:24~23:25 UTC) `github.com/trending`**의 전체·TypeScript·Python·Rust·Go·JavaScript·Shell·HTML·C++·Jupyter Notebook 일간 목록에서 읽었다. HN 수치는 Algolia API(08:2x KST), arXiv 제목·공개 시각은 `export.arxiv.org` API 값이다. 세 저장소의 `README`·`LICENSE`·`plugin.schema.json`·`marketplace.json`·`SKILL.md`·일부 `docs/`·PyPI·X 게시물은 직접 열어 확인했다.
- **표기**: **저장소 주장**은 README·문서·릴리스 노트에 적힌 값, **제3자**는 다른 사람이 쓴 X 게시물·HN의 값, **직접 확인**은 이 글에서 API·저장소 파일로 확인한 값이다. 벤치마크·논문 수치·스타 증가 서사는 전부 만든 쪽이나 제3자가 밝힌 값이며 이 글에서 재현한 것이 아니다.
- **X 검색은 이번 실행에서 정상 동작했다** — `xsearch`를 2026-12-28~30 창으로 조회해 모두 ok를 받았고 403·ReadTimeout·service_down이 없었다. (한 번 6개 질의를 묶은 셸 호출이 60초 제한에 걸려 끊겼지만, 같은 질의를 따로 보낸 호출은 정상 응답했다.) X 검색은 인기순·전수 수집이 아니라 **키워드 검색 결과**다.
- **중복 제외**: 이미 다룬 것은 뺐다 — 오늘 목록에 다시 올라온 **0x0funky/agent-sprite-forge**(전체 2위 +2,252 — 12-26 글)·**mattpocock/skills**(전체 3위 +1,703 — 12-06·12-07 글)·**pbakaus/impeccable**(전체 5위 +1,077 — 기존 아카이브)·**BitterSecurity/Decepticon**(전체 6위 +2,028 — 12-16 글)·**opendatalab/MinerU**(전체 10위 +487 — 12-27 글)·**obra/superpowers**(전체 12위 +580 — 12-06 글)·**OpenBMB/VoxCPM**(전체 4위 +487 — 12-29 6절)·**thisnick/agent-wechat**(전체 8위 +978 — 12-28 6절)·**coreyhaines31/marketingskills**(전체 9위 +409 — 12-24 글)·**yushui2022/Moltskin-Browser**(전체 14위 +600 — 12-27·28 6절)·**NousResearch/hermes-agent**(전체 15위 +779 — 제외 이력)·**shinyobjectz/raea**(TS 5위 +1,575 — 12-30 글)·**morluto/rea**(TS 6위 +1,615 — 12-28 6절)·**heygen-com/hyperframes**(TS 9위 +708 — 12-28 6절)·**pingdotgg/t3code**(TS 12위 +1,464 — 12-25 6절)·**Bennettxai/FounderOS**(TS 10위 +170 — 12-29 6절)·**cheaper-inference/OmniRoute**(TS 11위 +372 — 12-26 6절)·**anhao/ai-pose-gallery-zh**(TS 14위 +306 — 12-28 6절)·**vercel-labs/skills**(TS 7위 +141 — 12-30 6절에서 제외)·**Panniantong/Agent-Reach**(Python 9위 +1,464 — 12-28 글)·**bytedance/deer-flow**(Python 7위 +335 — 12-30 6절)·**dmtrKovalenko/fframes**(Rust 4위 +246 — 12-07 글)·**jub0t/Concat**(Rust 8위 +302 — 12-13 글)·**t8y2/dbx**(Rust 10위 +249 — 12-18 6절)·**flectar/mail**(Rust 7위 +137 — 12-29 6절)·**BaaRai/ARTEX**(Go 2위 +1,689 — 12-13 글)·**multica-ai/multica**(Go 13위 +235 — 12-25 6절)·**JuliusBrussee/caveman**(Go 15위 +218 — 12-20 글)·**Tencent/LoopForge**(Go 5위 +53 — 12-19 6절)·**runkids/skillshare**(Go 4위 +30 — 12-30 6절)·**HeyPuter/everything**(JS 2위 +2,089 — 12-28 6절)·**addyosmani/agent-skills**(JS 3위 +200 — 12-07 글)·**DietrichGebert/ponytail**(JS 4위 +779 — 12-12 글)·**Donchitos/Claude-Code-Game-Studios**(Shell 4위 +156 — 12-26 6절)·**wondelai/skills**(Shell 7위 +152 — 12-27 글)·**msitarzewski/agency-agents**(Shell 8위 +213 — 12-26 6절)·**cathrynlavery/diagram-design**(HTML 1위 +166 — 12-28 6절)·**EveryInc/compound-engineering-plugin**(TS 13위 +6 — 12-06 글)·**koala73/worldmonitor**(TS 17위 +118 — 12-14 6절)·**CopilotKit/OpenBot**(TS 3위 +179 — 12-14 6절) 같은 것. **firecrawl/firecrawl**·**motiondivision/motion**·**infiniflow/ragflow**·**unslothai/unsloth**·**psf/black**·**jrouwe/JoltPhysics**·**gabime/spdlog**·**nvm-sh/nvm**·**trufflesecurity/trufflehog**·**charmbracelet/lipgloss**·**open-telemetry/opentelemetry-collector-contrib**·**markedjs/marked**·**microsoft/ai-agents-for-beginners** 같은 표준 도구도 뺐다. **l0ng-ai/openidea**·**superplanehq/superplane**·**longbridge/nsh**·**heydamir/unslop**·**jackwener/OpenCLI**·**Gentleman-Programming/engram**·**flyhero/antumi**·**luisMDev/game-mechanics-skill**·**xraymemory/shrooms.md** 등은 6절에 근거와 뺀 이유를 적었다.
- **성격**: 순위나 통계가 아니다. 24~48시간 안에 확인된 것 중 성격이 겹치지 않는 셋을 골라, "무엇을 대체하고, 어떻게 깔고, 어디서 깨지는지"만 적었다.

---

## 1. 한 줄 결론

- 셋은 서로 다른 자리에 놓인다. **cursor/plugins는 '에이전트 플러그인의 표준 문서'다** — 각 플러그인이 `.cursor-plugin/plugin.json` manifest 하나에 skills·rules·commands·agents·hooks·MCP servers를 담고, 루트 `.cursor-plugin/marketplace.json`이 618개 플러그인(third_party 601 + first-party 17)을 나열하며, 새 third-party 플러그인은 조건을 만족하면 사람 없이 자동 머지된다. **SkillSpector는 '스킬을 깔기 전에 검사하는 관문'이다** — Git URL·ZIP·폴더·단일 파일을 받아 정적 분석(11개 분석기·71개 패턴·17범주) + 선택 LLM으로 0~100 점수를 내고, CLI 종료 코드와 MCP 도구(`scan_skill`)로 설치를 막을 수 있다. **Wet Pixels는 '에이전트가 그리는 픽셀아트 스킬'이다** — Python·Pillow로 스프라이트 시트와 프레임 데이터를 뽑고, Godot 4.8에서는 같은 픽셀에 실시간 3D 조명·그림자·날씨·시간대를 얹는다.
- **라이선스**: cursor/plugins는 **README가 "MIT"라고 적었지만 저장소 루트에 LICENSE 파일이 없다**(GitHub 라이선스 API `none`, `/license` 404). 각 플러그인 폴더 안에는 별도 `LICENSE`가 있고 `plugin.json`의 `license` 필드가 `MIT`다(예: `pstack` 0.15.51 MIT·Lauren Tan, `teaching`·`create-plugin` 1.0.0 MIT·Cursor). SkillSpector는 **Apache-2.0**(`LICENSE`). Wet Pixels는 **MIT**(`LICENSE`, Copyright (c) 2026 Dead Internet Studios).
- **"값을 치르는 자리"가 셋 다 다르다.** cursor/plugins는 **무료(MIT 표기)** — 비용은 Cursor 구독·에이전트 토큰, 그리고 third_party 601개 대부분이 각 서비스의 OAuth 로그인·계정을 요구한다는 점. SkillSpector는 **도구는 무료(Apache-2.0)** — 다만 LLM 의미 분석이 기본 켜짐이라 **스킬 파일 내용이 설정한 모델 제공자로 전송**되고(기본 제공자 `nv_build`, `NVIDIA_INFERENCE_KEY` 필요), `--no-llm`으로 정적 분석만 돌리면 무료·무전송에 가깝다. 의존성 이름은 기본으로 OSV.dev에 조회된다(키 불필요, `SKILLSPECTOR_OSV_DB_PATH`로 로컬 스냅샷 가능). Wet Pixels는 **도구·스킬 모두 무료(MIT)** — 서비스·계정·텔레메트리가 없고, 조명 렌더에만 Godot 4.8이라는 무거운 의존이 붙는다.
- **"오늘 뜬 것"의 근거가 셋 다 다르다.** cursor/plugins는 오늘 **GitHub 트렌딩 전체 1번째·TypeScript 1번째 +2,631**(스타 32,571 → 23:31 UTC API 32,579)과 X 게시물 10건+. SkillSpector는 트렌딩 **Python 14번째 +121**(스타 31,254)이고, 오늘 24시간의 근거는 **12-30 18:34~22:44 UTC X 게시물 7건+**(칭찬과 비판 스레드 모두)와 **arXiv 2612.38115(12-23)**다. Wet Pixels는 **오늘 12-30 17:21 UTC 생성 6시간 만에 스타 1,758**(포크 189)과 **12-30 16:42~23:01 UTC X 게시물 6건+**, HN 스토리는 없음.
- **유지보수 온도**: cursor/plugins는 2026-01-23 생성(342일) · **릴리스 0개** · 최근 main 커밋 12-29 20:19 UTC `af458a9`(PR #1617 gopuff connector keywords) · 푸시 12-30 23:22 UTC · 기여자 `poteto` 180커밋·`cursoragent` 156·`sahasravellanki1` 134·`djiang-jq` 92 · 열린 이슈 821. SkillSpector는 2026-03-21 생성(284일) · **릴리스 28개**(첫 v2.5.0 07-27 15:48 UTC → 최신 v2.14.0 12-15 18:20 UTC) · 최근 커밋 12-29 19:32 UTC `ce87116`(README에 논문 배지) · 기여자 `github-actions[bot]` 1,406·`yashrajp22` 1,044·`rng1995` 328·`chrisknvidia` 99 · 열린 이슈 393. Wet Pixels는 2026-12-30 생성(6시간) · **커밋 2개** `a3e0d72`·`43d4108` · **프리릴리스 2개**(v0.2.0-alpha 17:24 UTC → v0.2.0-alpha.1 17:56 UTC) · 기여자 `DeadInternetStudios` 2 · 열린 이슈 0.

| | cursor/plugins | NVIDIA/SkillSpector | DeadInternetStudios/wet-pixels |
|---|---|---|---|
| 하는 일 | Cursor 플러그인 규격(manifest·스키마)과 공식·서드파티 플러그인 618개를 담은 마켓플레이스 저장소 | AI 에이전트 스킬·MCP를 설치 전에 스캔해 0~100 위험 점수와 설치 권고를 내는 보안 스캐너 | Claude Code·Codex에서 픽셀아트를 그리고 스프라이트 시트로 내보내며 Godot에서 실시간 3D 조명·날씨를 얹는 스킬+Python 툴킷 |
| 형태 | 플러그인 폴더 17개 + third_party 601개 + `.cursor-plugin/marketplace.json` + `schemas/plugin.schema.json` + GitHub Actions 2개 | Python CLI `skillspector` + MCP 서버(`scan_skill`) + Docker 이미지 + Pi·OpenCode 익스텐션 + PyPI 패키지 | `skills/pixel/SKILL.md` + Python 패키지 `wet-pixels`(`pixel` 명령) + Godot add-on + 문서 10편 |
| 스타 (12-30 23:31 UTC) | **32,579** (23:24 트렌딩 페이지 32,571) | **31,254** | **1,758** |
| 포크 / 워처 | 3,443 / 129 | 2,883 / 115 | 189 / 0 |
| 라이선스 | README·plugin.json **MIT** (루트 LICENSE 파일 없음, API `none`) | **Apache-2.0** | **MIT** |
| 저장소 생성 | 2026-01-23 | 2026-03-21 | **2026-12-30 17:21 UTC** |
| 최근 커밋 (UTC) | 2026-12-29 20:19 `af458a9` (푸시 12-30 23:22) | 2026-12-29 19:32 `ce87116` | 2026-12-30 17:56 `43d4108` |
| 최신 릴리스 | 없음 | **v2.14.0** (12-15 18:20 UTC) · 28개 · PyPI 2.14.0 | **v0.2.0-alpha.1** (12-30 17:56 UTC, 프리릴리스) · 2개 |
| 배포·설치 | Cursor `/add-plugin create-plugin` · Claude Code `/plugin marketplace add cursor/plugins` → `/plugin install pstack@cursor-plugins` | `uv tool install --python 3.13 skillspector` · Docker · `skillspector[mcp]` | `skills/pixel` 폴더(ZIP `pixel.zip`) · `pip install .` · `pixel doctor` |
| 오늘 화제 | GitHub 트렌딩 **전체 1·TS 1 (+2,631)** · X 게시물 10건+ | Python 트렌딩 **14 (+121)** · X 게시물 7건+ (칭찬·비판) · arXiv 12-23 | **6시간 만에 1,758★** · X 게시물 6건+ · HN 없음 |
| 열린 이슈 | 821 | 393 | 0 |
| 요구 사항 | Cursor(또는 Claude Code) | Python 3.12/3.13(YARA 휠) · LLM 분석은 제공자 키(또는 `--no-llm`) | Python 3.10+ · Pillow 10+ · 조명은 Godot 4.8 + GPU |
| 한 줄 위험 | 루트 LICENSE 파일 없음·릴리스 없음·third_party 601개는 각자 계정·OAuth 필요 | 오탐 가능(커뮤니티 제보)·LLM 분석 기본 켜짐(파일 내용 전송)·정적 분석 한계 | alpha·커밋 2개·1계정·Godot 4.8 의존 |

---

## 2. cursor/plugins — 에이전트 플러그인의 표준 문서와 공식 마켓플레이스

**저장소**: https://github.com/cursor/plugins · **분류**: agent-workflows(플러그인 규격·마켓플레이스·에이전트 스킬) · **라이선스**: README·plugin.json MIT 표기(루트 LICENSE 파일 없음)

### 2-1 무엇인가

- 저장소 설명: *"Cursor plugin specification and official plugins"*. README 첫 줄: *"Official Cursor plugins for popular developer tools, frameworks, and SaaS products. Each plugin is a standalone directory at the repository root with its own `.cursor-plugin/plugin.json` manifest."* — **Cursor가 자기 플러그인 규격을 공개하고, 그 규격으로 만든 공식 플러그인과 서드파티 마켓을 같은 저장소에 올려 둔 다중 플러그인 마켓플레이스 저장소**다.
- **무엇을 대체하나**(README·스키마·`marketplace.json` 직접 확인): 지금까지 Claude Code 스킬·규칙·명령·MCP·훅을 만든 사람마다 제각각 폴더를 만들고 설치법을 따로 적었다. cursor/plugins는 그것을 **manifest 하나(`.cursor-plugin/plugin.json`)** 로 묶는다. `schemas/plugin.schema.json`의 최상위 필드는 21개다: `name`, `displayName`, `description`, `version`, `minClientVersions`, `author`, `publisher`, `homepage`, `repository`, `license`, `logo`, `keywords`, `category`, `tags`, `commands`, `agents`, `skills`, `rules`, `hooks`, `variables`, `mcpServers`. — **플러그인이 컨테이너이고, 스킬·규칙·명령·에이전트·훅·MCP 서버는 그 안의 컴포넌트**다.
- **저장소 구조**(README "Repository structure" 직접 확인):
  ```
  .
  ├── .cursor-plugin/marketplace.json   # 마켓플레이스 manifest (전체 플러그인 목록)
  ├── <plugin-name>/
  │   ├── .cursor-plugin/plugin.json    # 플러그인별 manifest
  │   ├── skills/                       # SKILL.md + frontmatter
  │   ├── rules/                        # <.mdc> 규칙
  │   ├── mcp.json                      # MCP 서버 정의
  │   ├── README.md · CHANGELOG.md · LICENSE
  ├── third_party/<name>/               # 서드파티 플러그인 601개
  ├── schemas/ (plugin.schema.json · marketplace.schema.json)
  ├── scripts/ (check-new-plugin-pr.mjs · validate-plugins.mjs · check-pstack-docs.mjs · generate-pstack-harness-trees.mjs · test/)
  ├── harness/pstack/                   # pstack의 Claude Code용 생성본
  ├── .claude-plugin/marketplace.json   # Claude Code용 마켓플레이스(플러그인 2개만)
  ```
- **플러그인 수**(직접 확인): `.cursor-plugin/marketplace.json`에 **618개**(그중 `third_party/` 출처 **601개**, 루트 최상위 **17개**: `teaching`·`continual-learning`·`cursor-team-kit`·`thermos`·`create-plugin`·`ralph-loop`·`agent-compatibility`·`cli-for-agent`·`pr-review-canvas`·`docs-canvas`·`cursor-sdk`·`origin-apps`·`orchestrate`·`pstack`·`dyl-stack`·`grok-voice`·`advisor`). README의 표에는 **607줄**이 있고, marketplace.json에만 있고 표에는 없는 이름이 11개(`beehiiv`·`posthog-mcp`·`outlook`·`outlook-calendar`·`onedrive`·`trello`·`greenhouse`·`buffer`·`tinyfish`·`plaud`·`prosocial`) 있다. `third_party/` 폴더 실측도 601개다.
- **first-party 17개가 보여 주는 것**(README 표의 설명 그대로):
  - `pr-review-canvas` — PR diff를 중요도별로 묶어 리뷰 캔버스로 렌더. `docs-canvas` — 문서를 탐색 가능한 캔버스로.
  - `thermos` — 브랜치 보안/정확성 감사·품질 루브릭·병렬 서브에이전트·선택적 merge-ready PR 플로우.
  - `orchestrate` — 큰 작업을 병렬 클라우드 에이전트로 쪼개고 planner·worker·verifier·구조화 핸드오프.
  - `ralph-loop` — Ralph Wiggum 기법의 반복 루프. `advisor` — 큰 결정·막혔을 때·완료 선언 전에 더 강한 모델에 조언 요청.
  - `create-plugin` — 플러그인 스캐폴드와 마켓 제출 전 품질 검사(스킬 `create-plugin-scaffold`·`review-plugin-submission`, 규칙 `plugin-quality-gates`, 에이전트 `plugin-architect`, 명령 `/create-plugin`).
  - `cursor-sdk` — TypeScript SDK로 앱·스크립트·자동화. `origin-apps` — Cursor Origin API 스킬. `grok-voice` — 앱에 Grok 음성(realtime S2S·STT·TTS) 추가.
  - `pstack`(Lauren Tan, plugin.json `version` **0.15.51**), `dyl-stack`(pstack 위에 얹은 Dylan Gattey의 스타일), `cli-for-agent`(에이전트가 안전하게 실행할 CLI 설계 패턴), `agent-compatibility`(저장소 호환성 스캔), `continual-learning`(트랜스크립트로 AGENTS.md를 점진 갱신), `teaching`(학습 로드맵·회고).
- **third_party 601개는 사실상 연결 플러그인 목록이다** — `gmail`·`google-drive`·`google-calendar`·`google-docs`·`google-sheets`·`google-slides`·`playwright`·`github`·`x`·`salesforce`·`hubspot`·`intercom`·`zoom`·`slack`(없음)·`reddit`·`notion`(없음) 같은 이름부터 `17track`·`newegg`·`walmart`·`robinhood`·`coinbase`·`binance`·`tesla`·`expedia`·`uber-courier`·`stripe`(없음)까지, **대부분 외부 서비스의 MCP 서버를 감싼 작은 연결 플러그인**이다. 설명에 "user signs in with their own account", "uses credits on your account" 같은 문구가 붙은 것들이 많다(README 표에서 직접 확인).
- **새 third-party 플러그인 자동 머지**(README "Auto-merging new third-party plugins"·`.github/workflows/auto-merge-new-plugins.yml` 직접 확인): PR이 다음을 **모두** 만족할 때만 사람 리뷰 없이 머지된다 — (a) 새 `third_party/<name>/` 폴더 안의 파일 추가만 하고, `.cursor-plugin/marketplace.json`에 항목 하나와 README 표 한 줄만 더하며 다른 것은 건드리지 않을 것, (b) 새 폴더에 `.cursor-plugin/plugin.json`·`mcp.json`·`README.md`·`CHANGELOG.md`·`LICENSE`·`assets/` 이미지만 있고 **심볼릭 링크·실행 파일·스킬·규칙·훅·명령·에이전트가 없을 것**, (c) **모든 MCP 서버가 로컬 명령이 아니라 고정 `https://` URL**일 것, (d) `validate-plugins.yml` 통과, (e) 리뷰 봇이 PR head 커밋에 `plugin-review/tests` 컨텍스트로 `success` 커밋 상태를 달았고, 그 봇 로그인이 저장소 변수 `PLUGIN_REVIEW_BOT_LOGINS`에 있을 것(**이 변수가 비어 있으면 아무것도 자동 머지되지 않는다**). 리뷰 봇은 제출된 MCP 서버에 연결해 툴을 나열하고 읽기 전용 호출 하나를 해 본 뒤 상태를 단다. 로컬에서 `node scripts/check-new-plugin-pr.mjs origin/main <head>`로 같은 검사를 돌릴 수 있다.
- **Claude Code 쪽 문**(직접 확인): 루트에 `.claude-plugin/marketplace.json`이 있고 이름은 `cursor-plugins`, 목록은 `origin-apps`와 `pstack`(source `./harness/pstack/claude-code`) **둘뿐**이다. 12-12 `pstack` 글에서 적은 `/plugin marketplace add cursor/plugins` → `/plugin install pstack@cursor-plugins` 경로가 이 파일이다.
- **12-12 `pstack` 글과의 관계**: 그 글은 이 저장소의 `pstack/` 폴더 하나를 다루면서 저장소 전체 스타(당시 23,359)를 인용했다. 12-16 글에서도 트렌딩(+780, 25,296★)에 올라 "플러그인 규격 자체를 새로 정리할 만하지만 오늘은 pstack과 같은 저장소라 뺐다"고 적었다. 오늘 **32,571★(+2,631)** 로 전체 1위에 올라온 것은 pstack이 아니라 **규격과 618개 플러그인 목록**이다. 이 글은 그 부분을 처음으로 정면으로 다룬다.

### 2-2 규모·상태 (직접 확인)

| 항목 | 값 |
|---|---|
| 스타 / 포크 / 워처 | **32,579** (23:24 트렌딩 페이지 32,571) / 3,443 / 129 |
| 열린 이슈 | 821 |
| 라이선스 | GitHub API `none`, `/license` 404 · README 마지막 `## License` → `MIT` · 플러그인마다 `LICENSE` 파일과 `plugin.json`의 `"license": "MIT"` |
| 기여자 | `poteto` **180커밋** · `cursoragent` 156 · `sahasravellanki1` 134 · `djiang-jq` 92 · `minupalaniappan` 91 · `ericzakariasson` 66 · `rshah2020` 55 · `santiagomed` 43 |
| 주 언어 / 저장소 크기 | **TypeScript**(약 31 MB, `size` 31,947 KB) · 기본 브랜치 `main` · 토픽 없음 |
| 저장소 생성 | 2026-01-23 01:57 UTC |
| 최근 커밋 / 최근 푸시 | **2026-12-29 20:19 UTC** `af458a9` *"Merge pull request #1617 from edkimmel/feat/gopuff-connector-keywords"* / 2026-12-30 23:22 UTC |
| 최근 커밋 (앞 5건) | 12-29 20:19 `af458a9` #1617 gopuff 커넥터 키워드 · 12-29 19:02 `b677a52` feat(gopuff): 커넥티드 쇼핑 세션 스킬 · 12-29 18:56 `40b981e` gopuff 커넥터 설명 · 12-29 18:53 `82ddb4c` gopuff 커넥터 키워드 · 12-29 09:20 `21a2ea8` #1614 dec29 통합 플러그인 |
| 릴리스 | **없음**(GitHub Releases 0개) |
| 오늘 트렌딩 | **전체 1번째·TypeScript 1번째 +2,631** (08:24 KST) |
| 플러그인 수 | marketplace.json **618**(third_party 601 + first-party 17) · README 표 607줄 · `third_party/` 폴더 601개 |
| 스타 추이(아카이브 기록) | 12-12 글 23,359 → 12-16 글 25,296(+780) → 12-31 32,579 |

- **릴리스가 없는 이유는 플러그인별 `version`으로 관리하기 때문**으로 보인다. `pstack` 0.15.51, `teaching`·`create-plugin` 1.0.0처럼 각 `plugin.json`에 버전이 있고, 저장소 전체 태그는 없다. X `@Felix__Duan`(12-30 22:24 UTC)은 *"仓库未声明许可证，商用前先自己核条款；也没有版本号和官方博客官宣"*라고 적었다 — **라이선스 파일이 루트에 없다는 지적은 맞고, 버전 번호가 없다는 말은 플러그인별 `plugin.json` 기준으로는 틀리다**(직접 확인). Cursor 공식 블로그 글이나 릴리스 노트도 이 글에서 확인하지 못했다.
- **X 반응(12-30 UTC)**: `@yaro360` 23:00 *"1. cursor/plugins by Cursor (+2,631 stars today) Official add-ons connecting Cursor to developer tools, plus plugins for code review and team workflows."* · `@Viho_Huangg` 22:49 *"returned to No. 1 on GitHub's daily chart on Dec. 30, after a 23-day gap"* — **이 표현은 12-16 기록(트렌딩 +780)과 어긋나므로 인용하지 않는다** · `@Felix__Duan` 22:24 (라이선스 미선언 지적) · `@mudler_it` 22:23 *"Not sure if you folks are even opening the skills, but most of them are oneliners… there are more chars spent even in the skill description than the skill itself."*(`pstack/skills/principle-build-the-lever/SKILL.md`를 링크) · `@_TK_YM_` 21:30 *"3万スター超のcursor/pluginsは公式プラグインの置き場…"* · `@VkThummanapally` 22:07 *"GitHub Trending on Dec 30 was not about chatbots. It was agent infrastructure."* · `@Aly12138` 22:00(pstack 폴더) · `@gbox679` 22:36 · `@TNTBoomv5` 21:32. **스타·기능은 저장소 값만 적었다.**

### 2-3 설치와 첫 사용

```bash
# Cursor — 플러그인 이름 하나로 설치 (create-plugin/README.md 직접 확인)
/add-plugin create-plugin
/add-plugin pstack
/add-plugin pr-review-canvas

# Claude Code — 이 저장소의 .claude-plugin/marketplace.json에 있는 것은 origin-apps·pstack 둘
/plugin marketplace add cursor/plugins
/plugin install pstack@cursor-plugins

# 새 플러그인 만들기 — Cursor 안에서 스캐폴드 → 품질 검사
/create-plugin
#    또는 로컬에서 PR 검사 스크립트
node scripts/check-new-plugin-pr.mjs origin/main <head>
```

- **manifest 최소형**(`schemas/plugin.schema.json` 직접 확인): `name`(kebab-case), `displayName`, `description`, `version`(semver), `author`/`publisher`, `license`(SPDX), `category`, `tags`, `keywords`, `logo`, 그리고 컴포넌트 경로 `skills`·`rules`·`commands`·`agents`·`hooks`·`mcpServers`, 사용자 변수 스키마 `variables`, `minClientVersions`. 컴포넌트 필드는 glob 패턴·경로·인라인 객체를 받는다.
- **create-plugin으로 새 플러그인을 만드는 흐름**(README 직접 확인): ① `/create-plugin`에 이름·목적·컴포넌트 유형을 준다 → ② `plugin.json`을 만들고 rules/skills/agents/commands를 추가 → ③ `review-plugin-submission` 스킬로 제출 전 품질 검사 → ④ PR. 서드파티라면 위 자동 머지 조건을 그대로 지키면 된다(스킬·훅·로컬 MCP가 들어가면 사람 리뷰로 간다).
- **third_party 플러그인이 하는 일**: 대개 `mcp.json` 하나에 외부 MCP 서버의 고정 https URL을 적고, README에 어떤 계정 로그인이 필요한지 적는다. 예: `third_party/playwright`("Navigate, click, screenshot, and test in a real browser") · `third_party/github` · `third_party/gmail` · `third_party/x`.

### 2-4 왜 쓸 만한가

- **에이전트 도구 배포가 '폴더 관례'에서 'manifest 규격'으로 굳어지는 신호다.** Claude Code 플러그인(`.claude-plugin/plugin.json`), Codex 스킬(`SKILL.md`), MCP(`mcp.json`)가 저마다 다른 모양이었는데, cursor/plugins는 셋을 한 manifest 안에 `skills`·`rules`·`commands`·`agents`·`hooks`·`mcpServers`로 나열하고 JSON Schema까지 공개했다. 내가 만드는 스킬·플러그인을 Cursor·Claude Code 양쪽에 얹을 때 참고할 구조가 생겼다.
- **first-party 17개가 곧 '요즘 에이전트 작업 흐름'의 목록이다** — PR 리뷰 캔버스, 문서 캔버스, 병렬 클라우드 에이전트 오케스트레이션, Ralph 루프, 더 강한 모델에 조언 구하기, 에이전트가 안전하게 실행할 CLI 설계, 저장소 호환성 감사, 트랜스크립트로 AGENTS.md 갱신. `cli-for-agent`·`agent-compatibility`·`thermos`는 백엔드 저장소에 바로 붙여 볼 만하다.
- **자동 머지 규칙이 '공급망 보호'의 좋은 예시다.** 사람 리뷰 없이 머지되는 것은 (1) 스킬·규칙·훅·명령·에이전트·실행 파일·심볼릭 링크가 없고 (2) MCP가 고정 https URL뿐이고 (3) 리뷰 봇이 실제 연결·툴 나열·읽기 전용 호출을 통과한 경우뿐이다. 스킬처럼 로컬에서 코드가 도는 것은 반드시 사람이 본다 — 이 기준 자체를 다른 마켓에 참고할 만하다.
- **오늘 가장 뜨거운 저장소다.** 트렌딩 전체 1위·TS 1위 +2,631, 12-12의 23,359★에서 12-31의 32,579★로 약 19일 만에 +9,220. 12-29 하루에만도 gopuff 커넥터 커밋 4건과 통합 PR이 올라왔다.
- **Cursor를 안 써도 읽을 것이 있다** — `schemas/plugin.schema.json`, `scripts/validate-plugins.mjs`, `scripts/check-new-plugin-pr.mjs`, 그리고 17개 first-party 플러그인의 `SKILL.md`·rules가 전부 저장소에 있다.

### 2-5 주의점

- **루트에 LICENSE 파일이 없다.** GitHub 라이선스 API는 `none`이고 `/license`는 404다. README 맨 끝이 `## License\n\nMIT` 한 줄이고, 각 플러그인 폴더에 별도 `LICENSE`(예: `pstack`은 Lauren Tan 명의 MIT)와 `plugin.json`의 `"license": "MIT"`가 있을 뿐이다. **저장소 전체(특히 `schemas/`·`scripts/`·`third_party/`의 각 파일)에 어떤 라이선스가 걸리는지 루트 파일로 확인할 수 없으니**, 회사·서비스에 넣기 전에 각 폴더의 `LICENSE`와 `plugin.json`을 직접 본다. X에서도 이 점이 지적됐다.
- **릴리스·태그·공식 블로그 글이 없다** — 각 `plugin.json`의 `version`과 `CHANGELOG.md`가 전부다. "v0.15.51" 같은 번호는 pstack 등 일부 플러그인에만 있고 `teaching`·`create-plugin`은 1.0.0이다.
- **third_party 601개는 검증 깊이가 first-party와 다르다.** 자동 머지 조건이 스킬·로컬 MCP를 막아 두긴 했지만, 601개는 외부 서비스의 MCP에 연결해 **각자 OAuth·계정·유료 크레딧**(예: Mawsool 이메일 공개 5크레딧, Astorie 미디어 생성 크레딧)을 쓰는 플러그인이다. 자동 머지는 리뷰 봇의 읽기 전용 호출 하나를 통과했다는 뜻이지 그 서비스가 안전하다는 인증이 아니다. **스킬·훅·로컬 명령이 들어 있는 플러그인은 한 번 다 들여다본 뒤 설치한다.**
- **열린 이슈 821개** — 대부분 서드파티 플러그인 요청·제보로 보이고, 저장소 크기 약 31 MB·618개 플러그인이라는 규모 자체가 관리 부담이다.
- **커뮤니티 비판**: X `@mudler_it`(12-30 22:23 UTC)은 일부 스킬이 *"most of them are oneliners"* 라며 설명만 길고 본문이 짧다고 꼬집었다(그가 링크한 `pstack/skills/principle-build-the-lever/SKILL.md`). 마켓에 수만 개 스킬·플러그인이 쏟아질수록 **이름과 설명보다 `SKILL.md` 본문·스크립트를 읽는 쪽이 중요하다**는 경고로 읽힌다.
- **Claude Code에서 이 저장소 마켓을 걸면 618개가 다 보이는 게 아니다.** `.claude-plugin/marketplace.json`에는 `origin-apps`와 `pstack` 두 개만 있다(직접 확인). Cursor 밖에서 쓰려면 미러(`backnotprop/pstack`)나 다른 마켓을 쓴다.
- 이 글에서 Cursor에 cursor/plugins를 설치해 보지는 않았다. 기능은 README·`plugin.schema.json`·`marketplace.json`·`create-plugin/README.md`·워크플로 설명·커밋·X 기준이다.

---

## 3. NVIDIA/SkillSpector — 스킬을 깔기 전에 71개 패턴으로 검사하는 보안 스캐너

**저장소**: https://github.com/NVIDIA/SkillSpector · **문서**: https://docs.nvidia.com/skills/scanning-agent-skills · **PyPI**: https://pypi.org/project/skillspector/ · **논문**: https://arxiv.org/abs/2612.38115 · **분류**: review-security(스킬·MCP 공급망 검사) · **라이선스**: Apache-2.0

### 3-1 무엇인가

- README 첫 줄: *"**Security scanner for AI agent skills.** Detect vulnerabilities, malicious patterns, and security risks before installing agent skills."* — Claude Code·Codex CLI·Gemini CLI 등이 쓰는 **AI 에이전트 스킬(폴더·SKILL.md·ZIP·Git 저장소·MCP 번들)을 설치 전에 검사하는 스캐너**다.
- README는 질문을 이렇게 세운다: *"**Is this skill safe to install?**"* 그리고 근거로 논문을 든다 — *"In the 31,132-skill analyzed subset of the research dataset, **26.1% of skills contain vulnerabilities** and **5.2% show likely malicious intent**."*(**저장소가 인용한 논문 수치**, 이 글에서 재현 안 함)
- **무엇을 대체하나**(README "Features" 직접 확인): 스킬을 설치한 뒤 사고 나서 지우는 대신, **설치 전에** Git 저장소·URL·ZIP·폴더·단일 파일을 받아 정적 분석(정규식·Python AST·YARA)과 선택적 LLM 의미 분석으로 위험을 점수화한다. 스킬을 **절대 실행하지 않는다**(정적 분석만).
- **구성 요소**(README 직접 확인):
  - **입력**: Git 저장소 URL, 파일 URL, `.zip`, `.md` 파일, 디렉터리. 원격·압축 입력에는 상한이 있다 — 한 번에 받는 양 `INGEST_MAX_BYTES` **100 MiB**, ZIP 멤버 `INGEST_MAX_ZIP_MEMBERS` **10,000개**, 파일당 분석 상한 1 MB(`MAX_FILE_BYTES`). 넘으면 `IngestLimitExceededError`로 fail-closed.
  - **71개 취약점 패턴 / 17개 범주** — 프롬프트 인젝션(6), 안티리퓨절(3), 데이터 유출(5), 권한 상승(3), 공급망(10+), 과도한 에이전시(5), 출력 처리(3), 시스템 프롬프트 누출(3), 메모리 포이즈닝(3), 툴 오용(3), 로그 레이전트(2), 트리거 어뷰즈(3), 위험 코드 AST(9), 테인트 트래킹(5), YARA 시그니처(4), MCP 최소 권한(4), MCP 툴 포이즈닝(4).
  - **두 단계 파이프라인**: 1단계 정적 분석 — 정규식 기반 정적 분석기 11개 + AST 행동 분석(exec·eval·subprocess 등) + OSV.dev 실시간 CVE 조회(SC4)를 **모든 분석 대상 파일**에. "High recall, moderate precision (some false positives)"라고 README가 스스로 적는다. 2단계 LLM 의미 분석(선택) — 문맥·의도를 보고, 확정한 발견에만 설명·신뢰도를 더하며(낮추지는 않음), 모델이 반박·미확인한 것은 `llm-unconfirmed` 태그를 붙인다. 프롬프트에 안티-제일브레이크 보호가 들어간다.
  - **점수 0~100**. CRITICAL 발견 50점·HIGH 25·MEDIUM 10·LOW 5에 신뢰도(0~1)를 곱하고, 같은 규칙 ID는 첫 3건만 1·1/2·1/4 가중치, **실행 가능한 컴포넌트 파일이면 1.3배**, 합을 내림해 100에서 자른다. **활성 CRITICAL 발견이 있으면 점수와 무관하게 DO NOT INSTALL**이다.
  - **출력**: terminal, JSON, Markdown, **SARIF**(CI/CD·IDE용). `--report FORMAT=PATH`로 여러 포맷을 한 번에, `--recursive`로 폴더의 하위 스킬들을 각각 독립 스킬로(기본 상한 32개, `--max-skills 100`), `contrib/batch_scan`으로 병렬 일괄 스캔(zh/ja/ko 다국어 감지).
  - **MCP 서버**: `skillspector mcp`(stdio) 또는 `skillspector mcp --transport http --host 127.0.0.1 --port 8000`. 툴은 하나 — `scan_skill(target, use_llm=true, output_format="json", include_report=true)`가 `risk_score`·`severity`·`recommendation`·`safe_to_install`·`findings`를 돌려준다. Claude Code·Codex CLI·Gemini CLI가 스캔 결과로 설치를 막는 **런타임 관문**으로 쓴다.
  - **에디터·도구 확장**: Pi 익스텐션, OpenCode 익스텐션(`/skillspector` 명령), Python API(`from skillspector import graph`), Docker 이미지(`docker run --rm … skillspector scan /scan --no-llm`).
  - **베이스라인**: `skillspector baseline <path>`로 기존 발견을 지문·glob 규칙으로 억제해 재스캔 때 **새 것만** 보이게 한다. `--show-suppressed`로 목록 확인.
  - **신뢰 사슬 일부**: OpenSSF Model Signing / DSSE 번들은 내용 분석에 포함하지만 **서명·인증서 체인·투명성 로그·서명자 신원을 검증하지는 않는다**(README).
- **NVIDIA Verified Skills의 일부**(README): *"SkillSpector is part of the NVIDIA Verified Skills pipeline, which scans, evaluates, and signs agent skills before publication. Skills that pass are published to the NVIDIA skills catalog."* — 그 카탈로그가 `NVIDIA/skills`(Apache-2.0, 4,672★, 2026-02-25 생성, 12-30 17:20 UTC 푸시, *"Agent Skills and plugins for NVIDIA products…"*)다.
- **논문**: arXiv **2612.38115**, 제목 *"SkillSpector: A Pre-Publication Security Control for Agent Skills"*, 공개 **2026-12-23 01:04 UTC**. README가 인용한 수치 — 데이터셋 스킬 **42,447개** 중 **31,132개 분석**, **26.1% 취약**, **5.2% 악의 의심**, **실행 스크립트가 있는 스킬이 2.12배 더 취약**. (논문 본문은 이 글에서 읽지 않았다.)
- **오늘의 계기**: 12-30 18:34~22:44 UTC에 X 게시물이 몰렸다. 중국어로 "NVIDIA가 SkillSpector를 오픈소스했다"는 소개 스레드(`@Woowsoho` 20:57 · `@iamfan723` 21:58)와 영어 요약(`@ainotesus` 20:59 *"71 risky patterns total. It scores 0–100, and above 50 it tells you not to install; the basic scan needs no AI key and it can run as an install gate"*), 대안 목록(`@nurijanian` 20:57 — Cisco AI Defense Skill Scanner, Snyk agent-scan), 그리고 **비판 스레드**(`@iamfan723` 21:58 1/7 — *"NVIDIA 官方的 SkillSpector，我拿它扫了自己在用的 6 个 agent 技能：两个被判 CRITICAL、建议 DO_NOT_INSTALL。41 条问题我逐条查完——没有一条是真风险。结论先放这：它只能当待查清单，不能当放行门。"*)가 함께 돌았다. `@holostudioss` 19:20은 *"Can SkillSpector check installed skills again when they update?"*라고 물었고, `@ssbrouhard` 18:34는 *"I always have agent do read only pass first and also for skills use Skillspector"*라고 적었다. **X 게시물의 주장(오탐 41건 등)은 제3자 경험이고 이 글에서 재현하지 않았다.**

### 3-2 규모·상태 (직접 확인)

| 항목 | 값 |
|---|---|
| 스타 / 포크 / 워처 | **31,254** / 2,883 / 115 |
| 열린 이슈 | 393 |
| 라이선스 | **Apache-2.0** (`LICENSE`) |
| 기여자 | `github-actions[bot]` **1,406커밋** · `yashrajp22` 1,044 · `rng1995` 328 · `chrisknvidia` 99 · `mohgupta-ship-it` 69 · `keshprad` 67 · `deepujain` 56 · `rodboev` 42 |
| 주 언어 / 저장소 크기 | **Python**(약 15 MB, `size` 15,341 KB) · 기본 브랜치 `main` |
| 저장소 생성 | 2026-03-21 00:28 UTC |
| 최근 커밋 / 최근 푸시 | **2026-12-29 19:32 UTC** `ce87116` *"Merge pull request #1556 from NVIDIA/codex/readme-paper-badge"* / 2026-12-29 19:33 UTC |
| 최근 커밋 (앞 5건) | 12-29 19:32 `ce87116` #1556 README 논문 배지 · 12-29 19:28 `0660eca` docs: add SkillSpector paper badge · 12-28 17:27 `9477097` #1550 untimed regex linear bounds · 12-28 17:03 `cd3d012` Merge branch 'main' into naren/untimed-regex-linear-bounds · 12-28 17:03 `01e8c1d` #1551 archive-member projection limit test |
| 릴리스 | **v2.14.0** (2026-12-15 18:20 UTC) · v2.13.9 (12-04 10:23 UTC) · v2.13.8 (12-02 04:45 UTC) · v2.13.7 (11-24) · v2.13.6 (11-16) · **총 28개**, 첫 릴리스 v2.5.0 (07-27 15:48 UTC) |
| PyPI | `skillspector` **2.14.0** (12-15 18:24:45 UTC) · `requires_python >=3.12,<3.16` |
| 토픽 | `agent-security` · `agent-skills` · `agentic-ai` · `ai-security` · `claude-code` · `mcp` · `prompt-injection` · `security-scanner` · `security-tools` · `security-workflow` · `supply-chain-security` |
| 오늘 트렌딩 | **Python 14번째 +121** (08:24 KST) |
| 문서·논문 | `docs.nvidia.com/skills/scanning-agent-skills` HTTP 200 · `pypi.org/project/skillspector/` HTTP 200 · arXiv 2612.38115 (2026-12-23 01:04 UTC) |

- **위험 점수와 권고**(README "Severity Levels" 직접 확인):

| 점수 | 심각도 | 기본 권고 |
|---|---|---|
| 0–20 | LOW | SAFE |
| 21–50 | MEDIUM | CAUTION |
| 51–80 | HIGH | DO NOT INSTALL |
| 81–100 | CRITICAL | DO NOT INSTALL |

- **중요한 단서**(README 직접 확인): *"A complete scan can score 20 and report SAFE with an active HIGH finding. MCP can also return `safe_to_install=true` in that case. Use the findings alongside the recommendation and verdict in your installation policy."* — **점수·권고만 보고 통과시키면 HIGH 발견을 놓칠 수 있다.** 반대로 활성 CRITICAL 발견은 점수와 무관하게 DO NOT INSTALL을 강제한다. 스캔이 미완성이거나 성능 저하가 있으면 SAFE가 CAUTION으로 바뀐다. README의 권장 관문 예시는 *완전한 정적 스캔 + `SAFE` 권고 + 활성 발견이 MEDIUM 이하*일 때만 설치를 허용한다.
- **CLI 종료 코드**(README "Exit codes" 직접 확인): `0` = 위험 점수 ≤50, 활성 CRITICAL 없음, 검사 예산·엄격 관문 미발동. `1` = 활성 CRITICAL 또는 점수 >50 또는 검사 런타임/출력 예산 부족(`--allow-budget-limits` 없을 때), 또는 `--fail-on-findings`·`--fail-on-incomplete`·`--min-coverage` 관문 발동. `2` = 스캔 실패(잘못된 입력·읽을 수 없는 원본·필요한 분석 불가). **1도 유효한 보고서를 동반할 수 있고, 2는 보고서가 없을 수 있으니 둘 다 설치를 보류한다.**

### 3-3 설치와 첫 사용

```bash
# 1) 설치 — YARA 사전 빌드 휠이 있는 Python 3.12/3.13으로
uv tool install --python 3.13 skillspector
skillspector --version

# MCP 서버까지 (extra) — 또는 pipx install --python python3.13 skillspector
uv tool install --python 3.13 'skillspector[mcp]'

# 2) 정적 스캔 — 모델 키 없이 (스킬을 실행하지 않음)
skillspector scan ./my-skill/ --no-llm
skillspector scan ./my-skill/SKILL.md --no-llm
skillspector scan https://github.com/user/my-skill --no-llm
skillspector scan ./my-skill.zip --no-llm

# 3) 보고서 — terminal(기본) · json · markdown · sarif
skillspector scan ./my-skill/ --no-llm --format json --output report.json
skillspector scan ./my-skill/ --no-llm --format json --output report.json \
  --report markdown=report.md --report sarif=report.sarif
skillspector scan ./my-skills/ --recursive --no-llm --max-skills 100 --format json

# 4) LLM 의미 분석 — 제공자 지정 (기본 제공자 nv_build → build.nvidia.com, NVIDIA_INFERENCE_KEY)
SKILLSPECTOR_PROVIDER=openai skillspector scan ./my-skill/
SKILLSPECTOR_PROVIDER=ollama skillspector scan ./my-skill/     # 로컬 OpenAI 호환 서버도 된다

# 5) 기존 발견 억제(베이스라인) — 재스캔 때 새 것만 보기
skillspector baseline ./my-skill -o baseline.json --no-llm --reason "reviewed 2026-12-31"
skillspector scan ./my-skill/ --no-llm -b baseline.json

# 6) MCP 서버로 설치 관문 만들기
skillspector mcp
skillspector mcp --transport http --host 127.0.0.1 --port 8000

# 7) Docker (Python 없이)
docker run --rm --user "$(id -u):$(id -g)" \
  -v "$PWD/my-skill:/scan:ro" -v "$PWD/reports:/reports" \
  skillspector scan /scan --no-llm --format json --output /reports/report.json
```

- **요구 사항·플랫폼 주의**(README 직접 확인): `pyproject.toml`은 Python `>=3.12,<3.16`을 선언하지만 **`yara-python 4.5.4` 사전 빌드 휠은 CPython 3.12/3.13만 있다.** 3.14/3.15에서는 C 툴체인 네이티브 빌드가 필요하고 OpenSSL 4 헤더에서 깨질 수 있다(이슈 #1008). 그래서 예시가 모두 `--python 3.13`이다. Windows WDAC(애플리케이션 제어) 정책이 서명 안 된 네이티브 모듈(`ormsgpack` 등)을 막으면 스캔이 시작되지 않는다. 파일 출력(`--output`)은 POSIX no-follow 디렉터리 연산이 필요해 **Windows에서는 파일 출력이 불가**하다(표준출력은 가능).
- **LLM 제공자**(`SKILLSPECTOR_PROVIDER`): `openai`·`anthropic`·`anthropic_proxy`·`minimax`·`bedrock`·`nv_build`(기본)·`gemini`·`ollama`·`azure_openai`·`openai_compatible`·`claude_cli`·`gemini_cli`·`opencode_cli`. 로컬 Ollama·vLLM·llama.cpp 같은 OpenAI 호환 서버도 된다.
- **MCP 도구 하나**: `scan_skill(target, use_llm=true, output_format="json", include_report=true)` → `risk_score`, `severity`, `recommendation`, `safe_to_install`, `findings`. 로컬 경로·비공개 저장소는 stdio 또는 CLI로.
- **README의 관문 예시**(요약): `skillspector scan --no-llm --format json --fail-on-incomplete -- <path>`를 서브프로세스로 돌려 종료 코드가 0 또는 1인지, `execution_successful is True`, `llm_requested is False`, `analysis_completeness.is_complete is True`, `recommendation == "SAFE"`, 모든 `issues[].severity`가 LOW/MEDIUM인지 확인하고 아니면 설치를 막는다.

### 3-4 왜 쓸 만한가

- **스킬 공급망이 실제로 공격면이 됐다.** 12-22 `JFrog` 보고(당시 X에서 크게 퍼진 'skills.sh 상위 순위가 악성 스킬로 채워졌다'는 이야기)와 12-06 아카이브의 MCP·에이전트 보안 글에서 다룬 문제를 **설치 전에 점수와 SARIF로 남기는 CLI**가 NVIDIA 이름으로 나왔다. Claude Code·Codex·MCP 어느 쪽이든 스킬을 받아 쓰는 사람에겐 바로 쓸 수 있는 관문이다.
- **기본이 '실행하지 않는' 정적 분석이고, `--no-llm`이면 무료·키 불필요다.** `uv tool install --python 3.13 skillspector` 한 줄, `skillspector scan ./my-skill/ --no-llm` 한 줄. 스킬 본문·스크립트·YARA·OSV.dev CVE를 한 번에 훑는다.
- **MCP 서버(`scan_skill`)와 exit code가 계약으로 문서화돼 있다** — "스킬을 받기 전에 에이전트가 먼저 스캔하고 `safe_to_install=false`면 멈춘다"는 흐름을 Claude Code·Codex에 바로 붙일 수 있다. Pi·OpenCode 익스텐션과 에디터 통합 문서도 있다.
- **MCP 자체도 검사한다** — MCP 최소 권한(LP1~LP4), MCP 툴 포이즈닝(TP1~TP4), 공식 MCP Registry 스냅샷 비교(`skillspector scan 'ac.inference.sh/mcp' --mcp-registry`), `https://registry.modelcontextprotocol.io/v0.1/servers` 전체 카탈로그 스캔.
- **논문과 검증 파이프라인이 붙어 있다** — arXiv 2612.38115(12-23), NVIDIA Verified Skills 파이프라인, `NVIDIA/skills` 카탈로그(4,672★). 284일·릴리스 28개·기여자 1,000커밋대 두 명이 주축인 유지보수.
- **오늘의 화제성**: Python 트렌딩 14번째(+121), 12-30 저녁 X 게시물 7건+, 그중 오탐을 지적하는 공개 검증 스레드까지 붙어 **찬반 양쪽 근거를 함께 볼 수 있다**.

### 3-5 주의점

- **오탐이 있을 수 있다고 README가 먼저 말한다** — *"High recall (catches most issues), Moderate precision (some false positives)"*. 발생한 발견은 신뢰도(0~1)와 함께 점수에 반영되고, LLM은 확정만 하고 낮추지 않는다. **X `@iamfan723`(12-30 21:58 UTC)은 6개 스킬을 스캔해 2개가 CRITICAL·DO_NOT_INSTALL로 나왔지만 41건을 손으로 확인해 실제 위험은 없었다고 적었다** — 표본 하나의 제3자 경험이지 논문 검증은 아니지만, **결과를 곧바로 '위험'으로 단정하지 말고 `findings`를 보고 판단해야 한다**는 README의 권고(점수와 발견을 함께 보라)와 같은 방향이다. 베이스라인(`-b`)으로 이미 검토한 발견을 억제해 둔다.
- **LLM 의미 분석이 기본 켜짐이다 — 파일 내용이 제공자로 나간다.** README "Trust model and data egress": *"LLM analysis sends analyzer-eligible file contents to the configured provider. When LLM analysis is enabled (the default), file contents are sent to the active `SKILLSPECTOR_PROVIDER` endpoint… Use `--no-llm` to disable model submission."* 기본 제공자는 `nv_build`(build.nvidia.com, `NVIDIA_INFERENCE_KEY`). 사내 코드·비공개 스킬을 스캔한다면 **`--no-llm` 또는 로컬 Ollama·vLLM**을 먼저 고른다.
- **OSV.dev 조회가 기본으로 켜져 있다** — SC4가 스킬이 선언한 **의존성 이름·버전**을 `api.osv.dev`에 보낸다(파일 내용 아님, API 키 불필요). `--no-llm`이어도 이 조회는 돈다. 오프라인이면 `SKILLSPECTOR_OSV_DB_PATH`로 로컬 OSV 스냅샷(PyPI/npm `all.zip`)을 가리키거나, 내장된 작은 대체 목록으로 떨어진다.
- **정적 분석의 한계**(README "Limitations" 직접 확인): **비영어 콘텐츠**는 패턴을 놓칠 수 있고, **이미지 속 텍스트 공격**은 못 보며, **암호화·바이너리 코드**는 분석하지 못하고, **런타임 동작**은 보지 않는다. *"It does not sandbox the host."* — 검사를 통과한 스킬을 설치한 뒤 격리해 주지는 않는다. 스킬이 **설치 뒤 업데이트로 바뀌는 것**은 이 도구가 따라가지 못하므로(X `@holostudioss` 질문) 재스캔을 따로 돌려야 한다.
- **설치 환경의 함정**: YARA 사전 빌드 휠은 Python 3.12/3.13만(3.14/3.15는 네이티브 빌드, 이슈 #1008), Windows WDAC 환경에서 네이티브 모듈 차단 시 시작 불가, Windows에서 `--output` 파일 출력 불가.
- **열린 이슈 393개·저장소 15 MB.** 릴리스는 2주~3주 간격(12-15 최신). 12-29 커밋은 README 논문 배지 추가였다.
- 이 글에서 SkillSpector를 설치해 스킬을 스캔해 보지는 않았다. 기능·수치는 README·문서 목차·PyPI·arXiv 제목/공개 시각·릴리스·커밋·X·`NVIDIA/skills` 메타데이터 기준이다.

---

## 4. DeadInternetStudios/wet-pixels — 에이전트가 픽셀아트를 그리고 Godot에서 3D 조명을 얹는 스킬

**저장소**: https://github.com/DeadInternetStudios/wet-pixels · **분류**: 3d-game(픽셀아트·스프라이트·Godot 3D 조명·에이전트 스킬) · **라이선스**: MIT

### 4-1 무엇인가

- README: *"**Real 2D pixel art on your canvas. The same pixels act as smart objects in your game engine.** Make any kind of pixel art game in Godot or any other engine with the Wet Pixels AI skill. In Godot, control real-time 3D lighting, weather and time of day across the entire scene."*
- **무엇을 대체하나**(README·`skills/pixel/SKILL.md`·`docs/` 직접 확인): 흔한 'AI 이미지 생성'과 반대 방향이다. SKILL.md: *"Use the program bundled with this skill. Work from the user's existing art when they supply it. Preserve its proportions, timing and native pitch. **No image or video generation models at any stage.**"* — **픽셀아트를 코드·로컬 도구로 다룬다**: 스프라이트 시트 가져오기(PNG·ZIP·Aseprite 타이밍), 피벗·발 접지·프레임 타이밍 점검, 레이어로 나눠 다시 그리기·수정, 스프라이트 시트 + 프레임 데이터(`actor.json`) 내보내기. Godot 4.8에서는 **같은 픽셀을 3D 표면 위의 2D 스프라이트로 놓고 실시간 조명·그림자·반사·날씨·시간대**를 조절한다.
- README가 "What I'm tackling"으로 내세우는 문제(저장소 주장): 일관성 없는 아트·섞인 픽셀 크기·제각각 팔레트·평평한 조명·미끄러지는 발·떨리는 애니메이션·깜빡이는 외곽선·깨진 패럴랙스·정지한 그림자·지붕을 통과하는 비.
- **에이전트 붙이기**(README "Agent skill" 직접 확인): 에이전트에게 저장소 링크와 함께 *"Install the Wet Pixels skill (skills/pixel/SKILL.md) in this project. Follow the setup instructions and run the health check."* 라고 주면 된다. 그 뒤 Claude Code에서 **`/pixel XXX`**, Codex에서 **`$pixel XXX`**. README는 *"For best results, I recommend **Astra 6.3**, **Opus 5.6** or **Sonnet 5.6**"* 라고 적는다(저장소 주장 — 이 글에서 비교하지 않음). ZIP `pixel.zip`을 `.claude/skills/`(Claude Code) 또는 `.agents/skills/`(Codex)에 풀어도 된다.
- **구성**(직접 확인): `skills/pixel/SKILL.md`(name `pixel`, license MIT), Python 패키지 `wet-pixels`(`import wet_pixels`, CLI `pixel`/`wet-pixels`), `examples/`, `docs/`(install·program·game·corrections·light·weather·ranks·state·alpha·contributing), `tests/`, `tools/`, `launch/`(데모 영상·이미지), `VERIFY.md`, `SECURITY.md`, `ACCESSIBILITY.md`, `CODE_OF_CONDUCT.md`.
- **필요한 것**(README·`docs/install.md` 직접 확인): **Python 3.10+ · Pillow 10+**. 스프라이트 그리기·애니메이션·내보내기는 Godot 없이 된다. **실시간 조명·날씨 렌더와 빛을 받은 스틸 캡처는 Godot 4.8 stable + 그래픽 장치**가 필요하다. macOS/Linux는 `python3 -m venv .venv && . .venv/bin/activate && python -m pip install . && pixel doctor`, Windows는 PowerShell에서 같은 순서(`py -3 -m venv .venv` → `.\\.venv\\Scripts\\python.exe -m pip install .` → `.venv\\Scripts\\pixel.exe doctor`).
- **오늘의 화제성**: 생성 **2026-12-30 17:21:59 UTC**. 6시간 남짓 뒤(23:31 UTC) **스타 1,758·포크 189**. X에서는 16:42~23:01 UTC에 게시물이 돌았다 — `@early404` 19:24 *"THIS DEV JUST BUILT AN AI SKILL THAT MAKES PIXEL ART FOR ANY GAME ?? 1200 STARS IN 1 HOUR… The studio behind it is literally called Dead Internet Studios."* · `@techiee0suw` 20:35 · `@HoPhuon03663752` 20:48 *"Wet Pixels is a free, MIT-licensed skill for that."* · `@ElouardiMusta` 22:13 *"1.5k stars in 5h, MIT. • /pixel in Claude Code, $pixel in Codex • … Godot 4.8: real-time lamps, shadows, weather"* · `@CEGM_IA` 23:01 *"1.699 estrellas hoy"*. **'2시간에 1,200★' 같은 수치는 제3자 게시물의 말이고, 이 글의 스냅샷은 6시간 10분쯤 뒤 1,758★이다.** HN Algolia 검색에는 이 이름의 스토리가 없었다(댓글 몇 건은 다른 글의 'wet pixels' 표현).
- 만든 계정은 GitHub 사용자 `DeadInternetStudios`(표시 이름 `numbers`, 소개에 "ex-Cursor/SpaceXSI, ex-Amazon", 2023-05-02 가입, 공개 저장소 15개, 팔로워 2,395). **조직이 아니라 개인 계정**이고(orgs API 404), README가 *"I maintain Wet Pixels with help from contributors, reviewers and artists…"* 라고 적는다.

### 4-2 규모·상태 (직접 확인)

| 항목 | 값 |
|---|---|
| 스타 / 포크 / 워처 | **1,758** / 189 / 0 |
| 열린 이슈 | 0 (이슈·PR 이력 없음 — 만든 지 6시간) |
| 라이선스 | **MIT** (`LICENSE`, Copyright (c) 2026 Dead Internet Studios) |
| 기여자 | `DeadInternetStudios` **2커밋** (계정 1개) |
| 주 언어 / 저장소 크기 | **Python**(약 30 MB, `size` 30,953 KB — `launch/` 데모 영상 포함) · 기본 브랜치 `main` |
| 저장소 생성 | **2026-12-30 17:21:59 UTC** |
| 커밋 (전부) | 17:23:02 UTC `a3e0d72` *"Release Wet Pixels 0.2.0 alpha"* · 17:56:15 UTC `43d4108` *"License Wet Pixels under MIT and add community guides and reporting forms"* |
| 릴리스 | **v0.2.0-alpha** (12-30 17:24:17 UTC, 프리릴리스) · **v0.2.0-alpha.1** (12-30 17:56:32 UTC, 프리릴리스) · 총 2개 |
| 스킬 파일 | `skills/pixel/SKILL.md` — `name: pixel`, `license: MIT` |
| 요구 사항 | Python 3.10+ · Pillow 10+ · 조명 렌더는 Godot 4.8 stable + 그래픽 장치 |
| 오늘 트렌딩 | GitHub 트렌딩 목록에는 없음(생성 6시간) · X 게시물 6건+ (12-30 16:42~23:01 UTC) · HN 스토리 없음 |

- **v0.2.0-alpha.1 변경**(`docs/alpha.md` 직접 확인): 네 ZIP 모두에 MIT 고지 추가, Contributor Covenant, 접근성·보안·기여 가이드 추가. *"The compiler and Godot runtime are unchanged. `pixel --version` still reports `Wet Pixels 0.2.0`."* alpha가 더하는 것 — 그린 픽셀을 포즈 사이에 재사용하고 보이는 픽셀을 원본 그림까지 추적, 라이브 뷰어, 보정(corrections), 저장 API. 첫 방(맵) 예제는 단풍나무 원본 84컷(84×64 픽셀)의 5개 크롭 페인트 레이어가 맵당 7,575 텍셀로 원본 451,584텍셀보다 작아졌다고 적는다(**저장소 주장**, 이 글에서 측정 안 함).
- **X 게시물(제3자, 12-30 UTC)**: `@early404` 19:24 · `@AyushSin164510` 16:42(기사 링크) · `@techiee0suw` 20:35 · `@HoPhuon03663752` 20:48 · `@ElouardiMusta` 22:13 · `@CEGM_IA` 23:01. **스타·기능은 저장소 값만 적었다.**

### 4-3 설치와 첫 사용

```bash
# 1) 설치 — 소스 폴더에서 (macOS/Linux)
python3 -m venv .venv && . .venv/bin/activate
python -m pip install .
pixel doctor

# 또는 ZIP: pixel.zip을 .claude/skills/ 또는 .agents/skills/ 에 풀고 Pillow>=10 설치
# 에이전트에게는: "Install the Wet Pixels skill (skills/pixel/SKILL.md) in this project…"
# 그리고 Claude Code에서 /pixel XXX · Codex에서 $pixel XXX

# 2) 번들 고스트로 내보내기 — Godot 없이
pixel import skills/pixel/scripts/wet_pixels/screen/ghost.png --clip ghost -o build/ghost
pixel proof build/ghost --scale 3 -o build/proof.png
pixel export build/ghost --no-godot -o build/sheets
#    → build/sheets/ghost.png(픽셀) + actor.json(프레임 시작·길이·배치)

# 3) 내 아트팩 (ZIP·Aseprite 내보내기)
pixel catalog pack.zip -o build/inventory.json
pixel plan pack.zip --member "Knight/Run.png" --cell 48 48 --ms 80 -o build/run.json
pixel stage build/run.json --no-godot -o build/layout.png

# 4) Godot 4.8 실시간 조명·날씨·시간대
pixel plan build/ghost --cycle --interaction --size 160 96 -o build/lights.json
pixel live build/lights.json --at 5600 --view lit
#    라이브 에디터: D=정오 · N=자정 · S=눈 · C=맑음 · R=비 (단독 뷰어에서)

# 5) 오프라인 Chrome에서 열리는 무대 / 게임에 붙이기
pixel stage build/lights.json -o build/lights.html   # Web export 템플릿 필요
#    게임에는 godot sync-stage로 add-on 동기화 후 GDScript로 램프·날씨·액터 제어
```

- **Python API**(README): `from wet_pixels import Drawing` → `ghost = Drawing.load("build/ghost")` → `ghost.size`, `ghost.pivot`, `ghost.flatten(0).save("build/frame.png")`.
- **무엇을 쓰는지**(SKILL.md·`docs/program.md` 직접 확인): `docs/program.md`에 *"See which commands write files"*가 있고, *"There is no Wet Pixels service, account or telemetry. Package installation can contact a package index. The agent application and Godot run under their own settings. The program does not enforce an asset creator's terms."* — 스킬 자체는 로컬 Python 도구로 돌고 계정·서비스·텔레메트리가 없다. SKILL.md는 *"Keep the skill read-only. Work from the user's project."* 라며 스킬 폴더를 읽기 전용으로 두고 프로젝트 폴더에서 결과를 쓰게 한다.
- **ZIP 4종**(`docs/install.md`): `wet-pixels-source.zip`(소스 설치용) · `wet-pixels.zip`(런처+Pillow) · `pixel.zip`(스킬 폴더만) · `wet-pixels-godot.zip`(Godot add-on). 체크섬 파일 `SHA256SUMS`가 있으면 비교하라고 안내한다.

### 4-4 왜 쓸 만한가

- **'AI 그림'이 아니라 '픽셀아트 파이프라인'이다.** 스프라이트 시트를 프레임 사각형·피벗·타이밍이 적힌 JSON과 함께 내보내니 Unity·Godot·Phaser 어느 쪽이든 기존 임포터로 읽는다. 이미 가진 아트(ZIP·Aseprite)를 먼저 읽고 *"Preserve its proportions, timing and native pitch"* 하며 원본을 존중하는 쪽으로 설계돼 있다 — 12-26 `agent-sprite-forge`(그림 한 장으로 스프라이트 세트 생성)와는 반대로, **기존 아트를 검사·수정·재사용하는 쪽**이다.
- **Godot 4.8의 실시간 3D 조명·날씨·시간대**는 픽셀아트 2D 게임에서는 보기 드문 조합이다. 같은 픽셀에 램프·그림자·반사·눈·비·정오/자정을 키 하나로 바꾸고, `pixel live`로 라이브 뷰어에서 바로 본다. `pixel stage … -o build/lights.html`로 오프라인 Chrome에서 열리는 무대도 만든다.
- **에이전트가 스스로 검사하는 루프에 맞춰져 있다** — `pixel doctor`(건강 검사), `pixel proof`(확대 미리보기 이미지), `pixel catalog`(팩 안 목록) → 에이전트가 결과 이미지를 보고 고친다. SKILL.md가 *"Open the proof. Check the native sheet and actor.json together."* 라고 절차를 적어 둔다.
- **어느 에이전트든 같은 스킬로**: Claude Code(`/pixel`)·Codex(`$pixel`) 둘 다. 모델 추천은 저장소 주장이고, 핵심 도구는 로컬 Python이라 모델과 무관하게 돌아간다.
- **프라이버시가 단순하다** — 서비스·계정·텔레메트리 없음. 패키지 설치·Godot·에이전트 앱 각자 설정은 별개.
- **오늘의 화제성**: 생성 6시간 만에 스타 1,758·포크 189, X 게시물 6건+. 아직 GitHub 트렌딩·HN에는 없지만 속도로 보면 내일 목록에 올라올 수 있다.

### 4-5 주의점

- **alpha다.** 릴리스 이름이 `v0.2.0-alpha` → `v0.2.0-alpha.1`, `pixel --version`은 `Wet Pixels 0.2.0`, README가 *"See the alpha notes for renderer limits and experimental features"* 라고 밝힌다. `docs/alpha.md`에 실험적 옵션(Depth ranks 등, 120-액터 장면은 성능 확인 필요 — **저장소 주장**)이 있다. 게임 제작 파이프라인에 넣기 전에는 따로 브랜치에서 시험한다.
- **만든 지 6시간 — 커밋 2개·기여자 1계정·이슈 이력 0.** 별이 순식간에 늘었지만 실제 사용 검증 이력이 없다. X의 *"2시간 1,200★"* 류는 제3자 게시물이다. 계정 소개의 "ex-Cursor/SpaceXSI, ex-Amazon"도 **자기 소개이고 이 글에서 확인하지 않았다**.
- **조명·날씨 렌더는 Godot 4.8 stable과 그래픽 장치가 필수**다. 스프라이트 내보내기는 Python+Pillow만으로 되지만, README의 주력 데모(랜턴·그림자·눈·비·정오/자정)는 Godot이 있어야 한다. 오프라인 Chrome 무대(`pixel stage … lights.html`)는 Web export 템플릿이 따로 필요하다.
- **에이전트가 프로젝트에 파일을 쓰고 add-on을 설치한다.** `pixel export`·`pixel stage`·`godot sync-stage`가 사용자 프로젝트 폴더에 결과를 쓰고, ZIP `pixel.zip`은 `.claude/skills/`·`.agents/skills/`에 폴더를 푼다. `docs/program.md`의 *"what touches disk"*를 먼저 보고, 기존 스킬 폴더가 있으면 덮어쓰지 않도록 확인한다(설치 문서: *"The installer leaves existing skills untouched… It never edits your shell profile, signs in or downloads dependencies."*).
- **아트 약관은 대신 지켜 주지 않는다** — *"The program does not enforce an asset creator's terms. Keep library folders, receipts, and drafts out of public release directories."* 남의 아트팩을 가져다 쓰면 그 아트의 이용 조건은 사용자가 확인해야 한다.
- **저장소가 약 30 MB**로 `launch/` 데모 영상·이미지가 들어 있다. `pixel.zip`은 스킬 폴더만 담는다.
- 이 글에서 Wet Pixels를 설치해 스프라이트를 뽑아 보지는 않았다. 기능·명령은 README·`skills/pixel/SKILL.md`·`docs/install.md`·`docs/alpha.md`·`docs/program.md`·`LICENSE`·릴리스·커밋·X 기준이다.

---

## 5. 고르는 법

| 하고 싶은 것 | 고를 것 | 첫 행동 |
|---|---|---|
| 내 스킬·플러그인을 Cursor 규격으로 만들고 싶다 | **cursor/plugins — create-plugin** | Cursor에서 `/add-plugin create-plugin` → `/create-plugin` → `review-plugin-submission` |
| 플러그인 manifest 구조·스키마를 직접 본다 | **cursor/plugins — schema** | `schemas/plugin.schema.json`(21필드) · `schemas/marketplace.schema.json` · `third_party/playwright/`(https MCP 예) |
| 기존 플러그인을 Cursor에 붙인다 | **cursor/plugins — 공식 17개** | `/add-plugin pr-review-canvas` · `/add-plugin thermos` · `/add-plugin cli-for-agent` |
| 같은 pstack을 Claude Code에서 쓴다 | **cursor/plugins — Claude Code 마켓** | `/plugin marketplace add cursor/plugins` → `/plugin install pstack@cursor-plugins` |
| 서드파티 플러그인 PR이 자동 머지되는지 로컬에서 확인한다 | **cursor/plugins — 스크립트** | `node scripts/check-new-plugin-pr.mjs origin/main <head>` |
| 받은 스킬을 깔기 전에 한 번 훑는다 | **SkillSpector — 정적 스캔** | `uv tool install --python 3.13 skillspector` → `skillspector scan ./my-skill/ --no-llm` |
| 스캔 보고서를 CI·IDE에서 본다 | **SkillSpector — SARIF·exit code** | `skillspector scan … --format sarif --output r.sarif` · `--fail-on-incomplete`의 종료 코드 0/1/2 |
| 에이전트가 스킬을 받기 전에 스스로 막게 한다 | **SkillSpector — MCP 서버** | `uv tool install --python 3.13 'skillspector[mcp]'` → `skillspector mcp` → `scan_skill(target, use_llm=false)` |
| 비공개 스킬을 외부로 보내지 않고 스캔한다 | **SkillSpector — `--no-llm` + 로컬 OSV** | `--no-llm` · `SKILLSPECTOR_OSV_DB_PATH=/opt/osv-db` · `SKILLSPECTOR_PROVIDER=ollama` |
| 이미 검토한 발견을 다시 보지 않는다 | **SkillSpector — 베이스라인** | `skillspector baseline ./my-skill -o baseline.json --no-llm` → `-b baseline.json` |
| MCP 서버·MCP 레지스트리를 검사한다 | **SkillSpector — MCP 분석** | LP1~LP4·TP1~TP4 · `skillspector scan '<서버명>' --mcp-registry` |
| 새 픽셀 스프라이트 시트를 뽑는다(엔진 무관) | **Wet Pixels — export** | `pixel import … --clip ghost -o build/ghost` → `pixel proof …` → `pixel export build/ghost --no-godot -o build/sheets` |
| 내 아트팩(ZIP·Aseprite)의 타이밍·피벗을 점검한다 | **Wet Pixels — catalog/plan** | `pixel catalog pack.zip -o build/inventory.json` → `pixel plan pack.zip --member … --cell 48 48 --ms 80` |
| Godot에서 픽셀아트에 실시간 3D 조명·날씨를 얹는다 | **Wet Pixels — Godot 4.8** | `pixel plan build/ghost --cycle --interaction --size 160 96 -o build/lights.json` → `pixel live build/lights.json --at 5600 --view lit` |
| 회사·서비스에 넣을 코드를 고를 때 | 멈춤 | cursor/plugins는 루트 LICENSE 파일 없음·third_party 601개는 각자 계정, SkillSpector는 오탐 가능·LLM 기본 전송, Wet Pixels는 alpha·커밋 2개·Godot 4.8 의존 |
| 받은 스킬을 안전하게 깔고 싶다 | **SkillSpector — 검사부터** | SkillSpector로 검사 → `findings`를 손으로 확인 → 필요하면 `--no-llm`·로컬 OSV. Wet Pixels처럼 새로 뜬 스킬도 이 관문을 먼저 |

- **진행 난이도 순**: SkillSpector 정적 스캔(분 단위) → cursor/plugins에서 `/add-plugin create-plugin`(분 단위) → Wet Pixels `pip install .`·`pixel doctor`·`pixel export`(분 단위) → SkillSpector MCP 서버·베이스라인 → Wet Pixels Godot 4.8 실시간 조명·게임 연동 → cursor/plugins 구조로 내 플러그인 PR.
- **"오늘 바로 값어치가 나오는 것"은 셋 다다.** SkillSpector는 받아 둔 스킬 하나를 `--no-llm`으로 훑는 데 분 단위, cursor/plugins는 `/add-plugin pr-review-canvas` 한 줄, Wet Pixels는 `pixel export --no-godot`로 번들 고스트 스프라이트 시트를 뽑는 데 분 단위다.
- **같이 쓰는 그림**: 새 스킬·플러그인을 **cursor/plugins 규격**(manifest·스키마)에 맞춰 만들고, PR 전에 **SkillSpector**로 스캔한 결과(SARIF/JSON)를 붙이고, 그 스킬이 게임용이면 **Wet Pixels**처럼 로컬 도구가 결과 이미지(`proof`)를 돌려주게 짠다. 셋 다 '에이전트가 쓰고 내 기계에서 돌리는' 쪽이다.

---

## 6. 오늘 함께 떠 있었지만 뺀 것

- **l0ng-ai/openidea** — **Apache-2.0**, **스타 18,132**·포크 1,826·열린 이슈 747, TypeScript(코어는 Rust·Tauri), 2026-10-21 생성, 12-30 22:41 UTC 푸시, 오늘 TS **16번째 +258**, 저장소 `size` 705,232 KB(약 688 MB). *"Open-source IDE with a workspace for running coding agents in parallel. Code intelligence, debugger, Git, database and HTTP clients for 60+ languages. Built in Rust for macOS, Windows and Linux."* v0.1.64(12-29 14:38 UTC)·릴리스 78개(야간 빌드 포함)·기여자 `l0ng-ai` 3,822커밋·`mansur-akhmadi` 750 외. 모바일 앱(iPhone TestFlight·Android APK)과 플러그인(샌드박스 WebAssembly, 미리보기)이 있고, README 벤치(자체 측정, Windows 11·32코어 AMD·62 GB·warm cache 5회 중앙값)는 freqtrade 프로젝트에서 준비까지 **1.1 s vs IntelliJ IDEA 2026.2.3 13.2 s**, 메모리 **169 MB vs 2,011 MB**. X `@frankie_builds`(12-30)는 *"IDEA·PyCharm·Navicat·SSH·VS Code·Xcode·Zed 전부 중지, Agent 클라이언트와 OpenIDEA만 남겼다"*고 적었고, `@frankie_builds`·`@Woowsoho`·`@deyanJin9` 등 12-30 중국어 게시물이 여럿. **뺀 이유**: '여러 코딩 에이전트를 한 화면에서' 자리는 12-09 `Orca`·12-25 `t3code`·12-26 `dsh-Go` 글에서 반복돼 왔고, 열린 이슈 747·저장소 약 688 MB·v0.1.x·자체 벤치다. IntelliJ식 키맵의 Rust IDE를 원하면 단독으로 볼 만하다. — `https://github.com/l0ng-ai/openidea` · `https://openidea.sh` (HTTP 200)
- **superplanehq/superplane** — Go, **스타 11,194**·포크 795·열린 이슈 472, 라이선스 **Apache-2.0 + `ee/`는 SuperPlane Enterprise Edition License**(GitHub API `Other`), 2025-05-07 생성, 12-30 23:22 UTC 푸시, 오늘 Go **3번째 +337**. *"Open source workflow engine for building your software factory."* — 코딩 에이전트·소스 컨트롤·CI·리뷰를 반복 가능한 워크플로로 묶고 YAML로 정의해 PR에서 리뷰한다. X `@0xShoopy`(12-30 16:15 UTC)가 *"Grok Bot can ship code all night… build it a software factory"* 글에서 언급, `@the_robvb`(14:04 UTC) *"Superplane and OpenSpec had a baby"*. **뺀 이유**: '에이전트 워크플로 엔진' 자리는 12-19 6절에서 뺀 `Tencent/LoopForge`와 가깝고, 라이선스가 코어+엔터프라이즈 이중이다. 백엔드 개발자에게는 흥미롭지만 오늘의 '새 스킬·플러그인·MCP' 자리가 아니라 6절로. — `https://github.com/superplanehq/superplane` · `https://superplane.com`
- **longbridge/nsh (Native Shell)** — Rust, **스타 6,058**·포크 534·열린 이슈 260, 라이선스 GitHub API `Other`(루트 `LICENSE` 없이 `LICENSE-APACHE`만 확인), 2026-10-14 생성, 12-30 23:13 UTC 푸시, 오늘 Rust **13번째 +140**. *"Native Shell is a native UI framework for iOS, Android, macOS, Windows, Linux and the web, built in Rust."* TSX 또는 Rust로 써서 iOS(UIKit)·Android·macOS(AppKit)·Windows·Linux는 네이티브 뷰, 웹은 HTML로 그리고, TSX 화면을 서명 패키지로 런타임에 내려 쓴다. X `@native_shell`(12-29)은 Kubai Icons 지원(`nsh add kubai-icons-nsh`)을 알렸고, `@ZacharyZhang`(12-30 20:13 UTC)은 NSH용 shadcn/ui 스타일 컴포넌트 라이브러리 0.2.0을 소개했다. **뺀 이유**: 프론트·크로스플랫폼 UI 자리인데 오늘 증가 +140으로 작고 라이선스 표기가 GitHub에서 정리되지 않았다. `https://github.com/longbridge/nsh` · `https://nsh.dev` (HTTP 200)
- **CopilotKit/OpenBot** — MIT, **스타 17,166**·포크 2,202·열린 이슈 495, TypeScript, 2026-08-17 생성, 12-30 23:20 UTC 푸시, TS **3번째 +179**. *"The open, self-hostable alternative to closed AI bots."* — CopilotKit이 만든 셀프호스팅 'AI 동료' 워크스페이스(웹·Mac·Windows·iOS·Android). **뺀 이유**: 12-14 6절에서 *"+359, 모델 라우터·에이전트 런타임·셀프호스팅 봇 플랫폼 자리는 서로 겹친다"*로 이미 뺀 저장소이고 오늘의 새 변화가 릴리스 수준으로 확인되지 않는다.
- **heydamir/unslop** — CC-BY-4.0, **스타 35,599**·포크 2,401·열린 이슈 15, JavaScript, 2026-10-29 생성, **마지막 푸시 12-26 17:09 UTC**, 오늘 JS **5번째 +393**. *"A Claude skill that turns vibecoded, AI-looking UI into a designed interface."* **뺀 이유**: 24~48시간 내 새 변화(최근 푸시 12-26)가 아니고, UI 'AI 티' 제거 스킬 자리는 12-01·12-22 글과 `impeccable`·`unslop-ui`(오늘 생성, MIT 196★) 등으로 이미 붐빈다.
- **jackwener/OpenCLI** — Apache-2.0, **스타 33,977**·포크 3,325·열린 이슈 199, JavaScript, 2026-03-14 생성, 12-30 21:25 UTC 푸시, 오늘 JS **7번째 +44**. *"Make Any Website your CLI & automate your logged-in Chrome for AI agents (Claude Code, Cursor, MCP). 170+ built-in site adapters + general browser primitives."* **뺀 이유**: 12-28 `Agent Reach` 글에서 **OpenCLI 확장·브라우저를 의존 도구로 이미 소개**했고(같은 글에서 로그인 세션·쿠키 복사 주의까지 다룸), 오늘 증가 +44로 작다.
- **Gentleman-Programming/engram** — MIT, **스타 8,766**·포크 864·열린 이슈 115, Go, 2026-02-16 생성, 12-29 21:16 UTC 푸시, 오늘 Go **10번째 +26**. *"Persistent memory system for AI coding agents. Agent-agnostic Go binary with SQLite + FTS5, MCP server, HTTP API, CLI, and TUI."* **뺀 이유**: '에이전트 장기 기억' 자리는 12-07 `AGENTS.md`·12-11 `Hindsight`·12-19 `anarlog` 글에서 여러 번 다뤘고 +26으로 작다.
- **flyhero/antumi** — AGPL-3.0, **스타 1,643**·포크 234·열린 이슈 96, TypeScript, 2026-09-25 생성, 12-30 20:57 UTC 푸시, 오늘 TS **4번째 +66**. *"Multi-agent workbench for Claude Code, Codex, Cursor and more. See your quota, keep working when it runs out, run tasks in parallel, let agents delegate."* **뺀 이유**: 멀티 에이전트 작업대 자리는 `Orca`·`t3code`·`codex-host`·오늘 제외한 `openidea`와 겹치고 AGPL-3.0·+66.
- **Tencent/LoopForge** — 스타 7,358·+53, 라이선스 `NOASSERTION`, 12-19 6절에서 *"CodeBuddy·Codex·Claude Code를 사람 승인 게이트로 엮는다, CodeBuddy 계열 비중이 크다"*로 이미 제외. **multica-ai/multica** — 62,480★·+235, 12-25 6절 제외(열린 이슈 2,454). **EveryInc/compound-engineering-plugin** — MIT, 26,593★·+6, 12-06 스킬 정리 글에 이미 표로 소개. **rdev/liquid-glass-react** — MIT, 7,266★·+132, 마지막 푸시 2025-06-13(1년 반 전 — 오래된 저장소). **koala73/worldmonitor** — AGPL-3.0, 96,573★·+118, 12-14 6절 제외. **kaankiziltug/logo-design-skill** — MIT, 10,401★·+103, 마지막 푸시 12-07(변화 없음). **Barty-Bart/motion-graphics** — 2,024★·+15, 마지막 푸시 10-13, 라이선스 `NOASSERTION`. **earthtojake/text-to-cad** — MIT, 29,630★·+73, 마지막 푸시 12-29, 'AI로 실물 제품 설계'라 오늘 자리와 다름.
- **오늘 트렌딩 상단의 이미 다룬 것들(12-31 08:24 KST 기준)**: **전체** — cursor/plugins(+2,631 — 오늘 2절) · 0x0funky/agent-sprite-forge(+2,252 — 12-26 글) · mattpocock/skills(+1,703 — 12-06·07 글) · OpenBMB/VoxCPM(+487 — 12-29 6절) · pbakaus/impeccable(+1,077 — 기존 아카이브) · BitterSecurity/Decepticon(+2,028 — 12-16 글) · infiniflow/ragflow(+626 — 표준) · thisnick/agent-wechat(+978 — 12-28 6절) · coreyhaines31/marketingskills(+409 — 12-24 글) · opendatalab/MinerU(+487 — 12-27 글) · firecrawl/firecrawl(+504 — 표준) · obra/superpowers(+580 — 12-06 글) · physicsdolphin/nv-uefi-unlocker(+1,217 — GPU UEFI 언락, 개발 도구 아님) · yushui2022/Moltskin-Browser(+600 — 12-27·28 6절) · NousResearch/hermes-agent(+779 — 제외 이력) · togg53192-cmd/jailbreaks(+1,158 — 제일브레이크 목록); **TypeScript** — cursor/plugins(1위) · firecrawl/firecrawl · CopilotKit/OpenBot(3위 — 위) · flyhero/antumi(4위 — 위) · shinyobjectz/raea(5위 — 12-30 글) · morluto/rea(6위 — 12-28 6절) · vercel-labs/skills(7위 — 12-30 6절) · motiondivision/motion(8위 — 표준) · heygen-com/hyperframes(9위 — 12-28 6절) · Bennettxai/FounderOS(10위 — 12-29 6절) · cheaper-inference/OmniRoute(11위 — 12-26 6절) · pingdotgg/t3code(12위 — 12-25 6절) · EveryInc/compound-engineering-plugin(13위 — 위) · anhao/ai-pose-gallery-zh(14위 — 12-28 6절) · rdev/liquid-glass-react(15위 — 위) · l0ng-ai/openidea(16위 — 위) · koala73/worldmonitor(17위 — 위); **Python** — agent-sprite-forge · VoxCPM · Decepticon · MinerU · Moltskin-Browser · hermes-agent · bytedance/deer-flow(+335 — 12-30 6절) · 0x4m4/hexstrike-ai(+201 — 오래된 펜테스트 MCP) · Agent-Reach(+1,464 — 12-28 글) · tradermonty/claude-trading-skills(+67 — 주식 트레이딩 스킬) · unslothai/unsloth(+154 — 표준) · earthtojake/text-to-cad(+73 — 위) · psf/black(+7 — 표준) · **NVIDIA/SkillSpector(14위 +121 — 오늘 3절)** · rlaope/oh-my-hermes(+25 — hermes용 패키지); **Rust** — impeccable · agent-wechat · nv-uefi-unlocker · dmtrKovalenko/fframes(+246 — 12-07 글) · zerx-lab/FluxDown(+139 — 다운로더) · ai-dynamo/dynamo(+8) · flectar/mail(+137 — 12-29 6절) · jub0t/Concat(+302 — 12-13 글) · GyulyVGC/sniffnet(+70 — 네트워크 모니터) · t8y2/dbx(+249 — 12-18 6절) · thtbee/nectarlink(+137 — Android·PC 연결) · DayuanJiang/PecoFence(+122 — Windows 펜스) · longbridge/nsh(13위 +140 — 위) · huanfeng/WindInput(+86 — 중국어 입력기); **Go** — ragflow · BaaRai/ARTEX(+1,689 — 12-13 글) · superplanehq/superplane(3위 +337 — 위) · runkids/skillshare(+30 — 12-30 6절) · Tencent/LoopForge(+53 — 위) · egoist/mygo(+57 — Go 데스크톱 UI) · RuoJi6/ARTEX(+74) · charmbracelet/lipgloss(+2) · opentelemetry-collector-contrib(+3) · Gentleman-Programming/engram(10위 +26 — 위) · trufflehog(+23) · jiwoochris/artex-global(+64) · multica-ai/multica(13위 +235 — 위) · usememos/memos(+31) · JuliusBrussee/caveman(15위 +218 — 12-20 글) · Azure SDK(+0) · go-gost/gost(+8) · gastownhall/beads(+32 — 기존) · skyhook-io/radar(+13 — K8s UI·MCP); **JavaScript** — marketingskills · HeyPuter/everything(+2,089 — 12-28 6절) · addyosmani/agent-skills(+200 — 12-07 글) · DietrichGebert/ponytail(+779 — 12-12 글) · rorygallagher2024/glasshouse(+115 — LG webOS TV) · poteto/hiring-without-whiteboards(+122) · jackwener/OpenCLI(7위 +44 — 위) · DavidHDev/react-bits(+184) · heydamir/unslop(5위 +393 — 위) · InukaAsith/TwinDesk(+140 — 화면 공유 데스크) · markedjs/marked(+4); **Shell** — mattpocock/skills · obra/superpowers · rawfilejson/awesome-osint-arsenal(+15) · Donchitos/Claude-Code-Game-Studios(+156 — 12-26 6절) · EpicGames/unreal-engine-skills-for-claude-code-plugin(+4 — 설명 없음) · nvm-sh/nvm(+30) · wondelai/skills(+152 — 12-27 글) · msitarzewski/agency-agents(+213 — 12-26 6절) · kholia/OSX-KVM(+10) · VivaLaVent/ps5-bazzite-deck(+5) · kunchenguid/firstmate(+14) · ClickBench(+0) · jqssun/android-titanium-browser(+4); **HTML** — cathrynlavery/diagram-design(+166 — 12-28 6절) · OCA/sale-workflow·account-invoicing·stock-logistics-workflow·partner-contact(+0 — Odoo 모듈) · ProletRevDicta/Prolet(+18) · Azure/Azure-Sentinel · Guyungy/damaihelper(+22 — 다마이 티켓 도우미) · Barty-Bart/motion-graphics(+15 — 위) · kaankiziltug/logo-design-skill(+103 — 위) · mohitagw15856/pm-claude-skills(+10) · datawhalechina/agent-learning-hub(+34); **C++** — 78/xiaozhi-esp32(+82 — ESP32 음성) · TokisanGames/Terrain3D(+47 — Godot 지형) · jrouwe/JoltPhysics(+79 — 표준) · keepvaibin/nebula(+28 — 팬 포팅) · boykopovar/AnyPS5(+36) · spdlog(+3) · noctalia-dev/umbriel(+51 — Wayland 컴포지터) · OpenBoard(+10); **Jupyter Notebook** — jpmorganchase/python-training(+50) · rasbt/LLMs-from-scratch(+78) · microsoft/ai-agents-for-beginners(+121) · karpathy/nn-zero-to-hero(+37) · microsoft/generative-ai-for-beginners(+70) 등. 표준 도구는 표준이라는 이유로 뺐다.
- **오늘 만든 지 하루~이틀 된 저장소들(12-29~30 생성, 익명 GitHub 검색 `created:>2026-12-28 stars:>30`에서)** — **DeadInternetStudios/wet-pixels**(1,758★ — 오늘 4절) · **constantterm/gln**(Apache-2.0, 2,458★, Lean — *"Langlands reciprocity for GL_n over number fields and Grand Riemann Hypothesis"*, 수학 증명 저장소, 개발 도구 아님) · **andrew-babo/gflow4ai**(2,125★ — 12-30 6절) · **Spynovastaple/Lossless-Scaling-Desktop**(1,154★, 라이선스 없음 — 유료 앱과 같은 이름, 거름) · **AffPapa/Kaban**(MIT, 730★, Swift — macOS 브라우저+문서) · **stlin256/paper-broadside**(NOASSERTION, 623★ — 중국 해군 논문 관련) · **s-kris/transfuse**(MIT, 553★ — 12-29 6절 Blood 생태계) · **mino-minomushi/NatuPy**(MIT, 520★ — 물리 시뮬레이션, 성인성) · **anomalyco/bleed**(MIT, 417★ — 12-29 6절) · **xraymemory/shrooms.md**(MIT, 370★ — *"LOG IN, TURN ON, FREAK OUT / recreational drugs for your agent"*, HN 340점·112댓글 — 개발 도구가 아니라 농담성 프롬프트 아티팩트) · **luisMDev/game-mechanics-skill**(358★, 라이선스 없음 — *"Claude Code skill with 20 game design mechanics that make games fun, transcribed from a post by @gognaa"*, 하루 전 작은 스킬) · **rileycx/better-microcopy**(0BSD, 352★ — 12-29 6절) · **elsyegvirre/ClipBrain**(281★)·**TokenPulse**(277★)·**ScreenMemo**(169★)·**claw-shield**(162★ — 같은 작성자가 12-29에 대량으로 낸 신작들, 12-30 6절에서 제외) · **Keven-Crick/hardwire**(MIT, 250★ — ESP32·Arduino·Raspberry Pi Pico·STM32 로컬 에이전트 작업대) · **ghostayame/data-broker-opt-out-skill**(MIT, 248★ — 데이터 브로커·사람 검색 사이트 opt-out 스킬) · **xikhar/shadeland**(MIT, 216★ — 12-29 6절) · **TheOfficialFloW/Q-HEN**(MIT, 206★, Rust — Android 15 for PlayStation Portal) · **alecharmon/smear**(MIT, 201★ — Blood로 쓴 FFmpeg 호환 CLI, 12-29 6절 Blood 생태계) · **w1lliam1338/devmp**(GPL-2.0, 201★ — VMProtect 디버추얼라이저, 신뢰 불가) · **una/unslop-ui**(MIT, 196★ — UI AI 티 50검사 스킬, 위 unslop과 겹침) · **toyxyz/Anime-Character-AI-Guide**(MIT, 190★, HTML — 3D 애니 캐릭터 모델링 가이드·Face Lab 툴킷) · **Zefan-Cai/LastKV**(MIT, 179★) · **ai-forever/Kandinsky3D**(Apache-2.0, 174★, Python — *"Image-to-3D Generation with PBR Materials"*, 모델 추론이라 도구 자리와 다름) · **garden-36/cybernet-cli**(151★)·**cyberpulse-cli**(149★)·**cybervault-cli**(145★ — 같은 작성자의 사이버펑크 CLI 3종) · **zhengxinlan1995-code/Atelier-Canvas**(MIT, 140★ — Tauri+React+MCP 캔버스) · **EKKOLearnAI/inch-away**(MIT, 137★ — Three.js 미니어처 여행 게임) · **monteiro531/ferrous-scan**(134★)·**krab-shred**(121★ — Rust CLI) · **Jackwebs77/flashloan-arbitrage-bot**(130★ — 밈·차익거래 봇) · **Callout-Studio/meet-callout-studio-video**(NOASSERTION, 130★ — Remotion 런치 영상) · **akhiranandan-04/GTA-6-PC-VODKA**(124★ — 라이선스 없음, GTA VI 관련) · **git9976/iBolo64**(GPL-3.0, 121★ — Windows에서 iOS) · **theblazehen/texfont**(NOASSERTION, 120★ — LaTeX 타이핑 폰트) · **BillMcneil7/PulseCheck-CLI**(117★) · **kjktokto/GTA6-UltraFix**(117★ — GTA6 모드) · **shibten/SOLBE**(GPL-3.0, 300★ — iPhone 필름 시뮬레이션) · **34306/jinsb**(324★, Assembly) · **Hyori14/Test**(641★ — 설명 없음, 거름). 하루~이틀 된 저장소라 검증이 없다.
- **HN 12-29~30 상위 글은 대부분 뉴스·논쟁이었다** — *"Claude Opus 5.6 silently sabotaged project over its own ethical judgments"*(1,350점·573댓글, 12-30 04:39 UTC, X 링크) · *"Ladybird is now available for Windows"*(815·408, 16:50 UTC) · *"Why is everyone making the same game?"*(673·480, 12-29) · *"How LLMs work, an intuitive and visual guide"*(626·132, 16:38 UTC) · *"Shrooms.md – recreational drugs for your agent"*(340·112, 16:34 UTC) · *"'I'd like to speak to a human.' In California, that will soon be a right"*(498·270) · *"SpaceX used Anthropic AI to train Grok"*(405·349, 18:09 UTC) · *"A list of websites that are closed for the holidays"*(362·213) · *"Beating Neural Nets with Code"*(313·97) · *"Down the USB-C rabbit hole"*(271·165) · *"String operations are evil"*(270·146) · *"RSS is the best social media network/platform/protocol, here's why"*(255·89) · *"ChatGPT is not your friend"*(255·297) · *"IBM ends U.S. visa sponsorship for most positions in its consulting division"*(242·199) · *"Withings reverses banning GrapheneOS after pressure"*(206·57) · *"A fast, formally verified, and trustworthy Wasm compiler"*(197·65, arXiv) · *"Fingerprinting the Terminally Online: Lies, Damned Lies, and Term=Xterm-256color"*(169·49) · *"Nobody asked for this AI future"*(159·145) · *"Terminal Graphics Kit"*(71·38, `tgk.dev` — 터미널 그래픽, GitHub 저장소가 아니어서 6절) · *"Claude 5.6 now bans genealogical research?"*(109·88) · *"Claude is refusing to do a ton of math now"*(85·30, The Verge) · *"Anthropic removes hidden Claude Desktop system scanner after backlash"*(34·7, BleepingComputer) · *"Two New Anthropic Fingerprinting Software Found – Sift and Glistening Summit"*(52·9, Reddit) · *"Spain arrests man suspected of AI-powered cyberattack on traffic authority"*(63·29, Reuters). **개발 도구·스킬이 HN 상위를 차지한 건 없었고, HN 흐름은 Anthropic 관련 논쟁과 PQC·정치 뉴스였다.** Anthropic 관련 사안은 12-29 6절의 Umber Finch 기록을 참고.
- **X에서 눈에 띄었지만 다루지 않은 것** — `@hgg1668`(12-30 23:10 UTC)가 소개한 '爆款选题蒸馏' 오픈소스(YouTube·TikTok·Reddit·X·샤오홍슈·더우인, Monid 데이터 API 유료 호출·Gemini API 필요 — 저장소 URL은 축약 링크뿐이라 확인 못 함) · `@onchainnotes_`(22:50 UTC) `Aldapratama17/bugbounty-skillpack`(Hermes Agent·Claude Code용 버그바운티 스킬 14종, 저장소 확인 안 함) · `@sonicdr1p`(22:10 UTC) 터미널 에이전트용 스킬 3종 추천 · `@mokhames1987`(22:09 UTC) Repo of the Day #31 `agent-sprite-forge`(12-26 글) · `@chinchoukou`(22:00·21:00·20:00 UTC) `hermes-agent`·`everything`·`impeccable` 트렌딩 소개 · `@BlazerLiu`(22:20 UTC) 레드팀 에이전트 `Decepticon`(12-16 글) · `@fsa2z`(21:46 UTC) 밈코인 홍보 · `@lunkertw`(21:06 UTC) SpaceX·Grok·Anthropic 훈련 논란 요약.

---

## 7. 참고 링크

- cursor/plugins: https://github.com/cursor/plugins · `README.md` · `.cursor-plugin/marketplace.json` · `.claude-plugin/marketplace.json` · `schemas/plugin.schema.json` · `schemas/marketplace.schema.json` · `create-plugin/README.md` · `pstack/.cursor-plugin/plugin.json` · `.github/workflows/auto-merge-new-plugins.yml` · `.github/workflows/validate-plugins.yml` · `scripts/check-new-plugin-pr.mjs` · `scripts/validate-plugins.mjs` · `harness/pstack/` · X @yaro360 https://x.com/yaro360/status/2138410046744670442 · @Viho_Huangg https://x.com/Viho_Huangg/status/2138407153090355339 · @Felix__Duan https://x.com/Felix__Duan/status/2138400894202867884 · @mudler_it https://x.com/mudler_it/status/2138400719203909641 · @_TK_YM_ https://x.com/_TK_YM_/status/2138387234713637239 · @VkThummanapally https://x.com/VkThummanapally/status/2138396657964470484 · @Aly12138 https://x.com/Aly12138/status/2138394707847995717 · @gbox679 https://x.com/gbox679/status/2138403758295978271 · @TNTBoomv5 https://x.com/TNTBoomv5/status/2138387693591765043
- NVIDIA/SkillSpector: https://github.com/NVIDIA/SkillSpector · https://docs.nvidia.com/skills/scanning-agent-skills · https://pypi.org/project/skillspector/ · https://arxiv.org/abs/2612.38115 · https://github.com/NVIDIA/skills · `README.md` · `LICENSE`(Apache-2.0) · `SECURITY.md` · `docs/ANALYSIS_RESOURCE_BOUNDS.md` · `docs/SUPPRESSION.md` · `docs/SC4-osv-live-vulnerability-lookups.md` · `docs/B.3.1-mcp-least-privilege.md` · `docs/B.3.2-mcp-tool-poisoning.md` · `docs/PI_EXTENSION.md` · `docs/OPENCODE_EXTENSION.md` · 릴리스 https://github.com/NVIDIA/SkillSpector/releases/tag/v2.14.0 · OSV.dev https://osv.dev · X @ainotesus https://x.com/ainotesus/status/2138379546348949576 · @Woowsoho https://x.com/Woowsoho/status/2138378965333274913 · @nurijanian https://x.com/nurijanian/status/2138378845829173420 · @iamfan723 https://x.com/iamfan723/status/2138394210013212830 · @lobstackai https://x.com/lobstackai/status/2138405863144432063 · @holostudioss https://x.com/holostudioss/status/2138354492764831759 · @ssbrouhard https://x.com/ssbrouhard/status/2138343046605606958
- DeadInternetStudios/wet-pixels: https://github.com/DeadInternetStudios/wet-pixels · `README.md` · `skills/pixel/SKILL.md` · `LICENSE`(MIT) · `docs/install.md` · `docs/program.md` · `docs/game.md` · `docs/alpha.md` · `docs/light.md` · `docs/weather.md` · `docs/corrections.md` · `docs/ranks.md` · `docs/state.md` · `VERIFY.md` · `SECURITY.md` · 릴리스 https://github.com/DeadInternetStudios/wet-pixels/releases/tag/v0.2.0-alpha.1 · X @early404 https://x.com/early404/status/2138355483442360683 · @techiee0suw https://x.com/techiee0suw/status/2138373309263647096 · @HoPhuon03663752 https://x.com/HoPhuon03663752/status/2138376824090685830 · @ElouardiMusta https://x.com/ElouardiMusta/status/2138398044160749765 · @CEGM_IA https://x.com/CEGM_IA/status/2138410289016029485 · @AyushSin164510 https://x.com/AyushSin164510/status/2138314777654947908
- 6절 참고: l0ng-ai/openidea https://github.com/l0ng-ai/openidea (https://openidea.sh) · superplanehq/superplane https://github.com/superplanehq/superplane (https://superplane.com) · longbridge/nsh https://github.com/longbridge/nsh (https://nsh.dev) · CopilotKit/OpenBot https://github.com/CopilotKit/OpenBot · heydamir/unslop https://github.com/heydamir/unslop · jackwener/OpenCLI https://github.com/jackwener/OpenCLI · Gentleman-Programming/engram https://github.com/Gentleman-Programming/engram · flyhero/antumi https://github.com/flyhero/antumi · earthtojake/text-to-cad https://github.com/earthtojake/text-to-cad · kaankiziltug/logo-design-skill https://github.com/kaankiziltug/logo-design-skill · Barty-Bart/motion-graphics https://github.com/Barty-Bart/motion-graphics · rdev/liquid-glass-react https://github.com/rdev/liquid-glass-react · constantterm/gln https://github.com/constantterm/gln · xraymemory/shrooms.md https://github.com/xraymemory/shrooms.md · luisMDev/game-mechanics-skill https://github.com/luisMDev/game-mechanics-skill · una/unslop-ui https://github.com/una/unslop-ui · toyxyz/Anime-Character-AI-Guide https://github.com/toyxyz/Anime-Character-AI-Guide · Keven-Crick/hardwire https://github.com/Keven-Crick/hardwire · ghostayame/data-broker-opt-out-skill https://github.com/ghostayame/data-broker-opt-out-skill · ai-forever/Kandinsky3D https://github.com/ai-forever/Kandinsky3D · zhengxinlan1995-code/Atelier-Canvas https://github.com/zhengxinlan1995-code/Atelier-Canvas · EKKOLearnAI/inch-away https://github.com/EKKOLearnAI/inch-away · tgk.dev https://www.tgk.dev/
- 오늘의 원자료: GitHub 트렌딩 https://github.com/trending (전체·TypeScript·Python·Rust·Go·JavaScript·Shell·HTML·C++·Jupyter Notebook, 2026-12-31 08:24 KST 읽음) · GitHub 검색 API `created:>2026-12-28 stars:>30` (익명 curl) · Hacker News Algolia https://hn.algolia.com/api/v1/search_by_date · arXiv https://export.arxiv.org/api/query?id_list=2612.38115 · X `xsearch`(2026-12-28~30 창)
- 같은 주제의 지난 글: 12-30 Blood·raea·mcp-use · 12-29 AutoRAG·claymation·feynman · 12-28 Agent Reach·funes·Lusor · 12-27 OpenResearch·MinerU·wondelai/skills · 12-26 dsh-Go·agent-sprite-forge·future-agi · 12-25 sandbox-runtime·demolab·paywall-expert · 12-24 freefall·zerolang·walk-in-skill · 12-23 open-code-review·ego-lite·Pi · 12-22 MengTo/Skills·NOCA·agent-governance-toolkit · 12-21 ECC·jcode·reverse-api-engineer · 12-20 caveman·Pascal Editor·Mimik · 12-19 cinetic·cloudroom·anarlog · 12-18 gemini-skills·magpie·Humanoit · 12-17 claude-code-best-practice·explainer-video·Physika · 12-16 Skill Seekers·Decepticon·Horizon · 12-15 TokenEconomizer·blender-skills·youtube-agent-skill · 12-14 claude-animated-shorts·wigolo·llmfit · 12-13 Concat·ARTEX·pixelcore · 12-12 pstack·Ponytail·Cloudflare security-audit·GenOffice · 12-11 tear·Hindsight·threejs-game-skills · 12-10 Context Mode·awesome-design-md·ffmpeg-skill · 12-09 Orca·oMLX·last30days · 12-08 AutoClip·Chrome DevTools MCP·Archify · 12-07 fframes·Forma·OpenUI · 12-06 Claude Code·Codex 인기 스킬·플러그인 · 12-05 사내 코드·메신저 온보딩 29선 · 12-01 Leonxlnx/taste-skill·UI UX Pro Max
