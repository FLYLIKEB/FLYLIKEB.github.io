---
image: "https://flylikeb.github.io/archive/assets/covers/agent-workflows.webp"
title: "문헌은 내 에이전트가 읽고 · 스캔 PDF는 로컬 문서 라이브러리가 캐고 · 책의 방법론은 스킬이 실행한다 — OpenResearch · MinerU · wondelai/skills (2026-12-27)"
archive_category: agent-workflows
date: 2026-12-27
summary: "클로드 코드·코덱스 같은 코딩 에이전트를 문헌 검토→가설→실험→산출물까지 굴리는 로컬 우선 연구 하네스 alphaXiv/OpenResearch(MIT, 스타 9,318, 오늘 Rust 일간 4번째 +184, 2026-06-07 생성·v0.3.0 12-22 22:47 UTC·릴리스 155개 — Claude Code·Codex·OpenCode·Cursor·Antigravity를 그대로 쓰고 alphaXiv·bioRxiv·PubMed 문헌 연결, 실험은 로컬 SQL DB에 기록, 실행 환경은 로컬·SSH·Slurm·Kubernetes·Modal·Tinker·Ray·Hugging Face Jobs·관리형 컴퓨트, macOS 11+·Windows 베타(Git for Windows 필요)·Linux glibc 2.35+, CLI `orx up`은 127.0.0.1:4791 대시보드 — 공식 빌드는 설치 ID 기반 사용 분석·에이전트 피드백 기본 전송(옵트아웃 있음), v0.3.0에서 0.2.x로 되돌릴 수 없는 DB 이전, 열린 이슈 107), 복잡한 PDF·스캔·Office·EPUB을 LLM용 Markdown·구조화 JSON으로 바꾸고 에이전트 스킬까지 내는 opendatalab/MinerU(GitHub API 라이선스 표기는 NOASSERTION이나 LICENSE.md는 Apache-2.0+추가 조건: 월 활성 1억 명 초과 또는 월 매출 2천만 달러 초과 시 별도 상용 라이선스·온라인 서비스 출처 표시 의무, 스타 86,274, 오늘 전체·Python 14번째 +51, 2024-02-29 생성, 12-26 하루에 4.5.4·4.5.5·4.5.6 세 번 릴리스·릴리스 226개, Python 3.11~3.14, `uv pip install -U \"mineru>=4.0,<5\"`·`mineru-kit parse`, `npx skills add opendatalab/MinerU --skill mineru --global`, Doclib 로컬 문서 라이브러리와 WebUI, base 패키지에 ONNX Runtime·llama.cpp 포함 CPU 추론·Apple Silicon GPU 가속 — 원격 업로드 전 동의 요구·사용/진단 텔레메트리 기본 켜짐(`mineru telemetry status`), 4.5.6은 Middle JSON 2.1 좌표 변경으로 SDK·서버·WebUI 함께 올려야 함), 베스트셀러 책과 업계 가이드의 방법론을 Claude Code·Codex·Cursor·Gemini CLI·Grok 등에서 실행하는 에이전트 스킬 67종 wondelai/skills(MIT, 스타 4,123, 오늘 Shell 일간 2번째 +141, 2026-01-29 생성·v1.11.0 12-25 00:40 UTC·릴리스 13개 — 책 기반 프레임워크 52종+메타스킬 15종, 14개 가이드 저니와 0~10점 채점 루프 hillclimb, 개발자용 clean-code·domain-driven-design·ddia-systems·system-design·clean-architecture·release-it·working-with-legacy-code·harness-audit, 플러그인 10개 묶음·Codex 마켓·Gemini 확장·`npx skills add` — Markdown 지침만 있고 훅·MCP 서버·자격 증명 없음(저장소 SECURITY.md), 사실상 1인 유지보수(mjaskolski 100커밋), README의 Amazon 책 링크 94곳에 제휴 태그(패키지 플러그인에선 제거), 방법론 요약이지 원서 대체는 아님) — 2026-12-27 08:18~08:28 KST에 저장소·라이선스·스타·릴리스·설치·주의점을 직접 확인했다. xsearch가 이번에는 정상 동작해 X 게시물도 함께 읽었고, anthropics/claude-code-action·google/or-tools·Lody·Moltskin-Browser·hyperbox·blood-browser 등은 6절에 근거와 뺀 이유를 적었다."
tags: ["alphaXiv", "OpenResearch", "alphaXiv/OpenResearch", "연구 에이전트", "research agent", "Claude Code", "Codex", "Cursor", "Antigravity", "OpenCode", "Rust", "MIT", "로컬 우선", "orx", "Slurm", "Modal", "Hugging Face Jobs", "oMLX", "LM Studio", "Ollama", "MinerU", "opendatalab", "PDF", "OCR", "Markdown", "Middle JSON", "문서 파싱", "Doclib", "Python", "Apache-2.0", "에이전트 스킬", "mineru-kit", "wondelai", "wondelai/skills", "에이전트 스킬 67", "Clean Code", "DDD", "DDIA", "Refactoring UI", "System Design", "hillclimb", "harness-audit", "Claude Code marketplace", "Codex plugin"]
---

# 문헌은 내 에이전트가 읽고 · 스캔 PDF는 로컬 문서 라이브러리가 캐고 · 책의 방법론은 스킬이 실행한다 — OpenResearch · MinerU · wondelai/skills (2026-12-27)

- **무엇을 정리했나**: 2026-12-25~27 사이 GitHub 트렌딩·GitHub 신규 저장소 검색·Hacker News·X에서 새로 당겨진 것 중, (1) **클로드 코드·코덱스 같은 코딩 에이전트를 문헌 검토 → 가설 → 실험 → 산출물까지 굴리는 로컬 우선 연구 하네스 `OpenResearch`**(`alphaXiv/OpenResearch`) — 오늘 Rust 일간 트렌딩 4번째(+184), alphaXiv 프로젝트가 MIT로 공개, Claude Code·Codex·OpenCode·Cursor·Antigravity와 로컬 모델을 그대로 쓰고 alphaXiv·bioRxiv·PubMed·Slurm·Modal·Ray·Hugging Face Jobs까지 붙인다, (2) **복잡한 PDF·스캔·Office 문서를 LLM이 먹는 Markdown·구조화 JSON으로 바꾸고 `mineru` 에이전트 스킬까지 배포하는 `MinerU`**(`opendatalab/MinerU`) — 12-26 하루에 4.5.4·4.5.5·4.5.6을 연달아 내며 오늘 전체 트렌딩 14번째(+51), (3) **베스트셀러 책과 업계 가이드의 방법론을 에이전트 스킬로 실행하는 `wondelai/skills`**(`wondelai/skills`) — 스킬 67종(책 기반 프레임워크 52 + 메타스킬 15), 오늘 Shell 일간 트렌딩 2번째(+141), Clean Code·DDD·DDIA·System Design부터 코드 품질·기술 부채·아키텍처를 단계별로 돌리는 가이드 저니까지. 자리가 서로 겹치지 않는 셋을 골랐다(연구 에이전트 하네스 / 문서 파싱 + 스킬 / 방법론 스킬 묶음).
- **확인 시각**: 2026-12-27 08:18~08:28 (KST) = 2026-12-26 23:18~23:28 (UTC). 스타·포크·워처·열린 이슈·라이선스·생성일·최근 푸시·최근 커밋·릴리스·기여자 수·저장소 크기·주 언어는 이 시각 `gh api`(저장소 엔드포인트)로 직접 읽은 값이고, 트렌딩 순위·'+오늘' 증가분은 같은 시각 `github.com/trending`의 전체·TypeScript·Python·Rust·Go·JavaScript·HTML·Shell 일간 목록에서 읽었다. 세 저장소의 `README`(OpenResearch는 `docs/README.ko.md` 포함)·릴리스 노트·`LICENSE`·`SECURITY.md`·`skills/mineru/SKILL.md`·일부 `SKILL.md`는 직접 열어 확인했다.
- **표기**: **저장소 주장**은 README·문서·릴리스 노트에 적힌 값, **제3자**는 다른 사람이 쓴 X 게시물·추적 사이트의 값, **직접 확인**은 이 글에서 API·저장소 파일로 확인한 값이다. 벤치마크 점수·성능 수치는 전부 **만든 쪽이 밝힌 값**이며 이 글에서 재현한 것이 아니다.
- **X 검색은 이번 실행에서 정상 동작했다** — `xsearch`가 2026-12-25~26 구간 쿼리로 게시물을 돌려줬다(12-26 실행에서는 `service_down`이었다). 후보별로 12-24~26 언급을 키워드 검색으로 확인했고, 각 절에 게시자·시각·URL을 적었다. 다만 이는 인기순·전수 수집이 아니라 **키워드 검색 결과**이고, X 게시물의 수치 주장은 검증하지 않았다.
- **중복 제외**: 이미 정리한 것은 뺐다 — 오늘 목록 상단의 **Thysrael/Horizon**(전체 1번째 +1,295 — 12-16 글)·**0x0funky/agent-sprite-forge**(전체 2번째 +519 — 12-26 글)·**nextlevelbuilder/ui-ux-pro-max-skill**(전체 3번째 +1,280 — 12-01 글)·**kalil0321/reverse-api-engineer**(전체 5번째 +1,377 — 12-21 글)·**thesysdev/openui**(전체 7번째 +910 — 12-07 글)·**alibaba/open-code-review**(전체 8번째 +437 — 12-23 글)·**google-gemini/demolab**(전체 9번째 +736 — 12-25 글)·**future-agi/future-agi**(전체 10번째 +698 — 12-26 글)·**meta/astryx**(전체 12번째 +230 — 12-04 무드모드 글)·**agegr/pi-web**(전체 15번째 +126 — 12-26 6절)·**stablyai/orca**(TS 8번째 +1,973 — 12-09 글)·**pingdotgg/t3code**(TS 12번째 +1,263 — 12-25 6절)·**cheaper-inference/OmniRoute**(TS 13번째 +332 — 12-26 6절)·**ccch1mneyyy/dsh-TUI**(TS 6번째 +295 — 12-26 6절)·**makecindy/cindy**(TS 9번째 +45 — 12-25 6절)·**Bennettxai/FounderOS**(TS 11번째 +103 — 12-22 6절)·**pydantic/monty**(Rust 1번째 +341 — 12-25 6절)·**max-sixty/worktrunk**(Rust 5번째 +17 — 12-06 터미널 세팅 글)·**jazzenchen/agent-hud-open**(Rust 8번째 +69 — 12-25 6절)·**yetone/magpie**(Go 2번째 +308 — 12-18 글)·**multica-ai/multica**(Go 3번째 +90 — 12-25 6절)·**vshulcz/deja-vu**(Go 4번째 +12 — 12-15 6절)·**BaaRai/ARTEX**(Go 13번째 +1,191 — 12-13 글)·**affaan-m/ECC**(JS 3번째 +916 — 12-21 글)·**open-gsd/gsd-core**(JS 6번째 +37 — 12-25 6절)·**msitarzewski/agency-agents**(Shell 3번째 +211 — 12-26 6절)·**obra/superpowers**(Shell 8번째 +451 — 12-06 글)·**mattpocock/skills**(Shell 14번째 +622 — 12-06·12-07 글)·**googlecolab/colab-mcp**(Python 15번째 +37 — 12-26 6절 링크)·**Jakeschincariol/youtube-agent-skill**(Python 17번째 +193 — 12-15 글)·**Dokploy/dokploy**(TS 7번째 +14 — 12-06 devops 글)·**anthropics/claude-code-action**(전체 6번째·TS 1번째 +251 — 12-06 devops 글에 한 줄 표로 이미 언급) 같은 표준·기존 도구. **google/or-tools**·**microsoft/graphrag**·**mlflow**·**PrefectHQ/fastmcp**·**promptfoo**·**TanStack/table**·**stalwartlabs/stalwart**·**EasyTier**·**89luca89/distrobox**·**miniflux/v2**·**dexidp/dex**·**armbian/build**·**nvm-sh/nvm**·**acmesh-official/acme.sh**·**uutils/coreutils** 같은 표준 도구도 뺐다.
- **성격**: 순위나 통계가 아니다. 24~48시간 안에 확인된 것 중 성격이 겹치지 않는 셋을 골라, "무엇을 대체하고, 어떻게 깔고, 어디서 깨지는지"만 적었다.

---

## 1. 한 줄 결론

- 셋은 서로 다른 자리에 놓인다. **OpenResearch는 '코딩 에이전트를 연구 에이전트로 바꾸는 하네스'다**(이미 쓰는 Claude Code·Codex·Cursor·Antigravity에 문헌 검색·실험 기록·원격 컴퓨트·스웜을 붙이고, 모든 기록을 내 맥의 SQL DB에 남긴다), **MinerU는 '에이전트에게 읽히기 전의 문서'를 손본다**(PDF·스캔·Office·EPUB·HTML·CSV → Markdown/구조화 JSON + 페이지·블록 좌표 인용 + `mineru` 스킬), **wondelai/skills는 '무엇을 만들지·어떻게 고칠지'의 방법론을 스킬로 실행한다**(책·가이드 프레임워크 52 + 단계별 가이드 저니 14 + 채점 루프 1).
- **라이선스**: OpenResearch는 **MIT**(`LICENSE`, Copyright (c) 2026 alphaXiv). wondelai/skills는 **MIT**. MinerU는 GitHub API가 **NOASSERTION**으로 표시하지만 `LICENSE.md`는 **Apache-2.0에 추가 조건**을 붙인 자체 라이선스다 — 월 활성 사용자 1억 명 초과 또는 월 매출 2천만 달러 초과 시 별도 상용 라이선스, MinerU 기반 온라인 서비스는 화면·공개 문서에 MinerU 사용을 표시, 위반 시 라이선스 자동 종료. 셋 다 소규모 개인·팀 사용에는 조건이 가볍지만 **MinerU의 두 기준과 표시 의무는 읽어 둔다**.
- **"값을 치르는 자리"가 셋 다 다르다.** OpenResearch는 **앱·CLI 무료(MIT)**이고 모델 요청은 사용자가 이미 쓰는 Claude Code·Codex 구독 또는 로컬 모델 몫, 원격 컴퓨트(Modal·Hugging Face Jobs·관리형 컴퓨트)는 각 서비스 요금이다. MinerU는 **로컬 파싱 무료**(모델은 첫 사용 때 내려받음)이고 원격 파싱(`--remote`)·상용 기준 초과가 유료 경계다. wondelai/skills는 **무료(MIT)**이고 에이전트 호출 비용만 든다.
- **"오늘 뜬 것"의 근거가 셋 다 다르다.** OpenResearch는 오늘 **Rust 일간 4번째(+184)**, X에서 12-26 09:38~20:59 UTC 사이 여러 계정이 언급. MinerU는 오늘 **전체·Python 일간 14번째(+51)**이고 12-26 하루에 릴리스 3개(4.5.4·4.5.5·4.5.6). wondelai/skills는 오늘 **Shell 일간 2번째(+141)**이고 전날 v1.11.0(12-25 00:40 UTC).
- **유지보수 온도**: OpenResearch는 2026-06-07 생성, **릴리스 155개**(최신 안정 v0.3.0 12-22 22:47 UTC, canary 롤링), 최근 커밋 12-26 07:53 UTC `c4803af`, 기여자 `sox8502` 377·`small-angel` 326·`myles332` 211커밋 등, 열린 이슈 107. MinerU는 2024-02-29 생성, **릴리스 226개**(최신 4.5.6 12-26 20:15 UTC), 최근 커밋 12-26 20:16 UTC `a598393`, 기여자 `myhloli` 6,096커밋 외, 열린 이슈 **11**. wondelai/skills는 2026-01-29 생성, **릴리스 13개**(최신 v1.11.0 12-25 00:40 UTC), 최근 커밋 12-25 19:49 UTC `5702729`, 기여자 `mjaskolski` 100커밋(사실상 1인)+봇, 열린 이슈 11.

| | alphaXiv/OpenResearch | opendatalab/MinerU | wondelai/skills |
|---|---|---|---|
| 하는 일 | 코딩 에이전트를 문헌·가설·실험·산출물까지 굴리는 로컬 우선 연구 하네스 | PDF·스캔·Office를 LLM용 Markdown·구조화 JSON으로 바꾸는 문서 파서 + 에이전트 스킬 | 책·가이드 방법론 67종을 Claude Code·Codex 등에서 실행하는 스킬·플러그인 묶음 |
| 형태 | Rust·TypeScript 데스크톱 앱 + `orx` CLI + 웹 대시보드(127.0.0.1:4791) | Python 패키지·CLI(`mineru`·`mineru-kit`)·Doclib 로컬 문서 라이브러리·WebUI·SKILL.md | Markdown `SKILL.md` 67종 + Claude/Codex/Gemini/Cursor/Grok 플러그인 매니페스트 |
| 스타 (12-27 08:27 KST) | **9,318** | **86,274** | **4,123** |
| 포크 / 워처 | 682 / 24 | 7,065 / 284 | 404 / 34 |
| 라이선스 | **MIT** | **Apache-2.0 + 추가 조건**(API 표기 NOASSERTION) | **MIT** |
| 저장소 생성 | 2026-06-07 | 2024-02-29 | 2026-01-29 |
| 최근 커밋 (UTC) | 2026-12-26 07:53 `c4803af` | 2026-12-26 20:16 `a598393` | 2026-12-25 19:49 `5702729` |
| 최신 릴리스 | **v0.3.0** (12-22 22:47 UTC) · 155개 | **4.5.6** (12-26 20:15 UTC) · 226개 | **v1.11.0** (12-25 00:40 UTC) · 13개 |
| 열린 이슈 | 107 | 11 | 11 |
| 기여자 | `sox8502` 377 · `small-angel` 326 · `myles332` 211 외 | `myhloli` 6,096 외 | `mjaskolski` 100 (1명) + 봇 |
| 오늘 트렌딩 | Rust 일간 **4번째 +184** | 전체·Python **14번째 +51** | Shell 일간 **2번째 +141** |
| 요구 사항 | macOS 11+ · Windows 베타(Git for Windows) · Linux glibc 2.35+ · 이미 쓰는 에이전트 CLI | Python 3.11~3.14 · 로컬 CPU 추론(ONNX Runtime·llama.cpp) · 첫 사용 시 모델 다운로드 | 에이전트(Claude Code·Codex·Gemini CLI·Cursor·Grok 등) · `npx` 또는 플러그인 마켓 |
| 한 줄 위험 | 사용 분석·에이전트 피드백 기본 전송(옵트아웃 있음), v0.3.0에서 0.2.x로 되돌릴 수 없음, Windows 베타 | 텔레메트리 기본 켜짐, 원격 업로드 시 문서 외부 전송, 상용 기준·출처 표시 의무, 중간 JSON 2.1 호환성 | 책 원문이 아닌 방법론 요약, README 제휴 링크, 사실상 1인 유지보수 |

---

## 2. alphaXiv/OpenResearch — 코딩 에이전트를 연구 에이전트로 바꾸는 로컬 우선 하네스

**저장소**: https://github.com/alphaXiv/OpenResearch · **문서**: https://openresearch.sh/docs · **분류**: agent-workflows(연구 에이전트·에이전트 하네스) · **라이선스**: MIT

### 2-1 무엇인가

- README 첫 줄: *"The local-first harness & workspace for research agents."* — *"an alphaXiv project"*. 요약문: *"Launch research agents that can review literature, develop hypotheses, run experiments, and produce research artifacts."* — **이미 쓰는 코딩 에이전트(Claude Code·Codex·Cursor·Antigravity·OpenCode)를 그대로 두고, 그 주위에 문헌 검색·실험 기록·원격 컴퓨트·산출물 관리를 붙이는 로컬 우선 하네스**다.
- **에이전트는 바꾸지 않는다**(README 직접 확인): `Claude Code`, `Codex`, `OpenCode`, `Cursor`, `Google Antigravity`를 네이티브로 지원하고, 로컬 모델은 OpenCode를 통해 `LM Studio`·`oMLX`·`Rapid-MLX`·`Ollama`·사용자 정의 엔드포인트로 붙인다. 데스크톱 앱 하나에 여러 에이전트를 세션·프로젝트별로 묶는다.
- **문헌 연결**(README 직접 확인): `alphaXiv`(alphaxiv.org), `bioRxiv`, `PubMed`와 연동해 에이전트가 최신 논문을 찾고, 근거 있는 가설을 세우고, 실험을 기존 연구에 연결한다.
- **컴퓨트 선택**(README 직접 확인): 실험을 **로컬**에서 돌리거나 `SSH`·`Slurm`·`Kubernetes`·`Modal`·`Tinker`·`Ray`·`Hugging Face Jobs`·관리형 OpenResearch 컴퓨트로 보낸다. v0.3.0 릴리스 노트에는 원격 머신의 연결 유지·업로드 중 연결 유지·머신이 막혀도 작업 계속·원격 머신 버그 수정과 **자율 스웜 디렉터 스킬**(autonomous swarm director)이 들어갔다.
- **실험 기억**(README 직접 확인): 모든 실험을 **로컬 SQL 데이터베이스**에 기록하고 로그·코드·아티팩트를 내 머신에 둔다. v0.3.0에서 저장소를 Diesel·`store.db`로 옮겼고, 데스크톱 앱에서 에이전트가 한 일과 결과의 증거를 본다. *"Your projects, conversations, experiments, logs, and artifacts stay on your machine, under your control."*
- **사용법**(README·릴리스 노트 직접 확인): 데스크톱 앱(macOS 11+, Windows는 베타로 Git for Windows 필요, Linux는 glibc 2.35+; v0.3.0 자산 `OpenResearch.dmg`·`OpenResearch-Setup.exe`·`OpenResearch-x86_64.AppImage`·`OpenResearch-aarch64.AppImage`)을 쓰거나, 터미널에서 `curl -LsSf https://openresearch.sh/install.sh | sh` → `orx up`으로 로컬 대시보드 `http://127.0.0.1:4791`을 연다. 원격 서버·클러스터에는 릴리스의 `openresearch-cli-installer.sh`로 `orx`를 설치하고 `orx update`로 올린다. 앱 Settings → Updates에서 `orx` 명령을 터미널에 설치할 수도 있다.
- **계정**(README 직접 확인): openresearch.sh 계정은 **이메일 소식과 관리형 컴퓨트**를 위한 것이고, 로컬 실행은 계정 없이 된다. README에는 **11개 언어** README(한국어 `docs/README.ko.md` 포함)가 있다.

### 2-2 규모·상태 (직접 확인)

| 항목 | 값 |
|---|---|
| 스타 / 포크 / 워처 | **9,318** / 682 / 24 |
| 열린 이슈 | 107 |
| 라이선스 | **MIT** (`LICENSE`, Copyright (c) 2026 alphaXiv) |
| 기여자 | `sox8502` **377커밋** · `small-angel` 326 · `myles332` 211 · `rehaanahmad2013` 65 · `devin-ai-integration[bot]` 29 · `sBaydin` 15 |
| 주 언어 / 저장소 크기 | **Rust**(7.6 MB) · TypeScript(4.6 MB) · Python(0.5 MB) · HTML·JavaScript·Shell·CSS·Inno Setup·TeX·C (`languages` API 기준) · `size` 333,535 KB — 약 **325 MB** · 기본 브랜치 `main` |
| 저장소 생성 | 2026-06-07 01:51 UTC |
| 최근 커밋 / 최근 푸시 | **2026-12-26 07:53 UTC** `c4803af` *"chore: name the two agent homes plainly (#1518)"* / 2026-12-26 11:15 UTC |
| 최근 커밋 (앞 6건) | 12-26 07:53 `c4803af` 에이전트 홈 이름 정리(#1518) · 12-25 05:29 `82370cd` 업로드 중 연결 유지(#1546) · 12-24 16:22 `95d95c7` 머신이 막혀도 작업 계속(#1544) · 12-24 09:54 `86e2724` 원격 머신 버그 수정(#1543) · 12-24 07:18 `67b3e2e` 서브에이전트를 탭으로 열기(#1542) · 12-24 03:42 `be462b2` Antigravity steer 처리(#1541) |
| 릴리스 | 최신 안정 **v0.3.0** (2026-12-22 22:47 UTC) · v0.2.32 (12-03 22:49 UTC) · v0.2.31 (12-02 21:05 UTC) · v0.2.30 (11-22 21:39 UTC) · `canary`는 롤링 태그(본문 `canary-20261225.1`, 커밋 `82370cde…`) · **총 155개 태그** |
| 토픽 | 없음(저장소 topics 비어 있음) |
| 오늘 트렌딩 | **Rust 일간 4번째 +184** (Rust 일간 목록 8개 중) |
| README 배지 | Trendshift *"GitHub Trending: #1 Repository of the Day"* · Rust daily 배지(브랜드 수치·날짜는 README 배지 표시) |
| 문서 언어 | README 11개 언어(영어·한국어 포함) |

- **제3자 반응(참고, 직접 재현 안 함)**: 12-26 10:13 UTC `@senthazalravi`가 *"OpenResearch turns Claude Code, Codex or Cursor into research agents, grounded in papers and keeping every experiment in local memory… local-first"*라고 소개했고, 18:24 UTC `@Avatardian`은 *"wraps Claude Code, Codex & Cursor into literature review → hypothesis → experiments (Slurm, Modal, HF Jobs…)"*라고 적었다. 20:06·20:59 UTC `@mariomnot`은 *"Just started with your tool using @deepseek_ai on OpenResearch"*라고 썼다. **스타·기능은 저장소 값만 적었다.**
- **v0.3.0의 주의 문구**(릴리스 노트 직접 확인): *"You can't go back to 0.2.x after this update."* 첫 시작이 데이터를 새 데이터베이스로 옮기고, 이전 버전을 다시 설치하면 `"This database requires a newer OpenResearch reader (min_reader_version 2)"`로 멈춘다. 데이터는 안전하고 현재 버전을 다시 설치하면 된다고 적혀 있다. v0.3.0 변경 목록에는 스웜 디렉터 스킬·스웜 보드·`orx up` 단일 프로세스 저장소·Diesel `store.db`·Codex 비디오/스트림 첨부·OpenAI API 키로 Codex 설정·원격 머신이 노트북의 `orx` 빌드를 쓰게 하는 변경 등이 있다.

### 2-3 설치와 첫 사용

```bash
# 1) 데스크톱 앱 (권장) — 최신 안정 v0.3.0
#   macOS 11+  : https://openresearch.sh/dl/macos   (또는 Releases의 OpenResearch.dmg — Apple silicon·Intel)
#   Windows    : https://openresearch.sh/dl/windows (베타, Git for Windows 필요 — OpenResearch-Setup.exe)
#   Linux      : https://openresearch.sh/dl/linux_x64 · /linux_arm64 (glibc 2.35+, AppImage)

# 2) 독립 CLI (macOS·Linux)
curl -LsSf https://openresearch.sh/install.sh | sh
orx up                       # 로컬 대시보드 http://127.0.0.1:4791
#   데스크톱 앱 Settings → Updates → "Install the orx command"로도 설치 가능

# 3) 원격 서버·클러스터 (v0.3.0)
curl --proto '=https' --tlsv1.2 -LsSf \
  https://github.com/alphaXiv/OpenResearch/releases/download/v0.3.0/openresearch-cli-installer.sh | sh
orx update                   # 기존 터미널 설치 올리기

# 4) 분석 끄기
orx telemetry off            # 또는 데스크톱 앱 Settings
```

- 이미 쓰는 `claude`·`codex`·`cursor`·`agy`(Antigravity)·`opencode` CLI가 로그인돼 있으면 앱에서 그 에이전트를 고른다. 로컬 모델은 OpenCode + LM Studio/oMLX/Rapid-MLX/Ollama.
- v0.3.0으로 올리면 데이터베이스가 바뀌므로 **쓰던 0.2.x 데이터는 한 번 옮겨진다**. 업데이트 후 0.2.x로 되돌리지 않는다.

### 2-4 왜 쓸 만한가

- **"코딩 에이전트에게 논문을 읽히고 가설을 세워 실험하게 하는" 흐름을 따로 만들지 않는다.** 12-25 글 `demolab`(Gemini 딥리서치 스킬)·12-16 `Horizon`(뉴스 레이더)·12-15 `TokenEconomizer`(토큰 절감)가 각자 다른 층이었다면, OpenResearch는 **내가 이미 쓰는 Claude Code·Codex·Cursor를 그대로 두고** 그 위에 문헌(alphaXiv·bioRxiv·PubMed), 로컬 SQL 실험 기록, 원격 컴퓨트(SSH·Slurm·K8s·Modal·Tinker·Ray·HF Jobs)를 씌운다. 12-26 글 `future-agi`가 '에이전트 평가'를 쟀다면 이건 **'연구 실행'의 하네스**다.
- **로컬 우선이 기본값이다.** README는 *"Run entirely locally. We don't collect your code or agent traces."*라고 적고, 실험 기록·로그·코드·아티팩트를 내 머신의 SQL DB와 파일로 둔다. 12-26 `dsh-Go`·12-25 `cloudroom`처럼 '에이전트를 어디서 돌리나'를 다루는 도구들 중 **연구 기록을 남의 서버에 두지 않는 쪽**이다.
- **컴퓨트를 골라 보낼 수 있다.** 노트북에서 안 되는 실험은 Slurm·Kubernetes·Modal·Hugging Face Jobs 등으로 넘기고 결과를 같은 프로젝트에 남긴다. 기기별로 떨어진 에이전트를 원격 머신으로 묶는 v0.3.0의 SSH 채팅 그룹·스웜 보드도 이 방향이다.
- **한국어 README**가 11개 언어에 들어 있고, macOS(Apple silicon·Intel)·Windows(베타)·Linux(x64·ARM64) 데스크톱 앱을 낸다. 오늘 Rust 트렌딩 4번째로 올라온 것은 12-22 v0.3.0과 12-24~26 연속 커밋(원격 머신 수정·스웜) 뒤의 반응으로 보인다(X 게시물도 12-26에 몰려 있다).

### 2-5 주의점

- **사용 분석·에이전트 피드백이 기본 켜짐이다**(README 직접 확인): 공식 릴리스 빌드는 무작위 설치 ID에 묶인 **거친(coarse) 제품 분석 이벤트와 상세 에이전트 피드백**을 백그라운드로 보낸다. 코드·프롬프트·파일 내용·경로·저장소 이름·토큰·이메일·프로젝트/실험 식별자는 수집하지 않는다고 적혀 있고, **익명화된 토큰·메시지 수**는 모델 사용 순위(openresearch.sh/rankings)에 쓰인다. 피드백 보고서는 에이전트가 민감 정보를 빼고 보내도록 지시돼 있다고 하지만, **회사·민감 프로젝트라면 Settings 또는 `orx telemetry off`로 먼저 끈다**.
- **v0.3.0에서 0.2.x로 되돌릴 수 없다**(릴리스 노트). 첫 실행이 데이터베이스를 새 형식으로 옮기고, 이전 버전은 `min_reader_version 2` 오류로 멈춘다. 자동 업데이트가 기본이라 팀·중요 데이터가 있으면 백업·버전 고정을 먼저 본다.
- **에이전트 CLI와 모델 요금은 별도다.** OpenResearch는 하네스라서 Claude Code·Codex 구독/API 키·로컬 모델·원격 컴퓨트(Modal·HF Jobs·관리형 컴퓨트) 요금은 사용자가 각각 낸다. openresearch.sh 계정은 관리형 컴퓨트를 쓸 때 필요하고, 그 플랜·요금은 이 글에서 확인하지 않았다.
- **Windows는 베타이고 Git for Windows가 필요**하다. Linux 앱은 **glibc 2.35+**. 325 MB 저장소(Rust+TS 앱)라 소스 빌드는 무겁고, 보통은 릴리스 바이너리가 맞다.
- **저장소가 아직 어리다**: 2026-06-07 생성, 열린 이슈 107, 워처 24. 기여 상위 3명(`sox8502`·`small-angel`·`myles332`)이 대부분을 올렸고 봇(`devin-ai-integration[bot]`)도 커밋한다. 릴리스가 155개로 잦으니(canary 롤링 포함) 안정 버전을 고르고 변경 로그를 본다.
- **v0.3.0 릴리스 노트의 보안 관련 항목**: *"fix: sign in to password and 2FA machines (#1539)"* — 원격 머신에 비밀번호·2FA로 로그인하는 기능이 들어왔다. 원격 접속 자격 증명을 다루는 만큼 어떤 머신에 붙이는지 확인한다.
- 이 글에서 앱을 직접 설치해 실험을 돌려 보지는 않았다. 기능은 README·릴리스 노트 기준이다.

---

## 3. opendatalab/MinerU — PDF·스캔·Office를 에이전트가 읽는 Markdown·JSON으로

**저장소**: https://github.com/opendatalab/MinerU · **문서**: https://opendatalab.github.io/MinerU/ · **분류**: agent-workflows(문서 파싱·에이전트 스킬) · **라이선스**: Apache-2.0 + 추가 조건(MinerU Open Source License, GitHub API 표기는 NOASSERTION)

### 3-1 무엇인가

- README 첫 줄: *"Make complex documents AI-ready"* — *"Turn complex PDFs, images, and office documents into AI-ready Markdown and structured data."* — **복잡한 PDF·스캔 이미지·Office 문서를 LLM이 읽기 좋은 Markdown 또는 구조화 JSON으로 바꾸는 문서 파서**다. 2024년부터 있었고(arXiv 2409.18839), 2026년 4.x에서 **에이전트가 직접 쓰는 스킬(`mineru`)과 로컬 문서 라이브러리(Doclib)**가 앞에 붙었다.
- **4.5의 핵심**(README 직접 확인): 초고세로·초가로·접지(foldout) 문서와 스캔·사진의 기울기·원근 왜곡을 자동 보정한다. 저장소 주장으로 **OmniDocBench 1.6에서 standard 95.71점, Real5-OmniDocBench 95.07점, Wild-OmniDocBench 91.85점**으로 최근 SOTA라고 적은 PaddleOCR-VL-1.8(Real5 94.67, Wild 91.18)을 넘었다고 한다. **Basic**은 더 작은 모델(약 400 MB)로 93.07점이며 GPU 파싱이 4.4 대비 Windows/Linux ONNX 약 3배, Mac Torch GPU 약 2배, ONNX CPU 1.3배+ 빠르다고 한다. WebUI를 `mineru-webui` 선택 패키지로 분리해 코어 wheel이 3.8 MB→1.1 MB로 줄었고, Doclib에 다국어 전체 텍스트 검색(FTS v5)이 붙었다.
- **에이전트 스킬**(README·`skills/mineru/SKILL.md` 직접 확인): `mineru` 스킬이 PDF·Word·Excel·PowerPoint·OpenDocument·EPUB·OFD·HTML·CSV를 로컬에서 읽어 요약·검색·인용·변환하고, 스캔 OCR·표·수식·그림을 뽑아 Markdown/JSON으로 내보내며, 긴 문서를 페이지·블록 참조와 함께 나눠 읽는다. 스킬은 *"Start with local processing"*이고 원격 서비스로 보내기(`--remote`, `--remote-url`, 자동 파싱 규칙) 전에 **사용자 동의를 받으라**고 적혀 있다.
- **CLI 두 갈래**(README·SKILL.md 직접 확인):
  - `mineru-kit parse` — 문서 라이브러리 서비스 없이 한 번에 변환. 전체 Markdown(`mineru-kit parse report.pdf -o report.md`), 구조화 JSON(`-f middle_json -o report.json`), OCR, ZIP.
  - `mineru parse` / `mineru read` / `mineru search` / `mineru find` — 로컬 **Doclib**(문서 라이브러리)에 캐시하고 locator로 다시 읽거나 색인을 검색. `mineru server start`·`mineru server status --json`.
  - PDF·문서 이미지는 **4단계 티어**(flash·basic·standard·advanced), Word·PowerPoint·Excel·RTF·OpenDocument·EPUB·OFD·HTML/MHTML·CSV/TSV는 로컬 `flash`로 통째 처리.
- **4.5.4·4.5.5·4.5.6 (12-26 하루 세 릴리스)** — 릴리스 노트 직접 확인: 4.5.4는 스캔 컷 이미지를 유손실 WebP로 통일(36쪽 합성 스캔에서 2.56초→0.28초, 결과 패키지 7.12 MB→1.16 MB — 저장소 측정)하고 문서 라이브러리 동시 등록·디렉터리 감시 복구 누락을 고쳤다. 4.5.5는 **Apple Silicon Mac에서 MPS + `safetensors 0.8.x` 첫 로딩 멈춤**과 Python 3.11~3.13 병렬 로딩 전 워밍업을 고쳤다. 4.5.6은 그림·표·차트·코드 블록을 **캡션·각주와 함께** 원문 좌표로 찾게 하고 **Middle JSON 2.1** 좌표 프로토콜(`bbox`=본문+같은 페이지 캡션·각주)로 올렸다.
- **논문**: arXiv 2409.18839(MinerU)·2509.22186(MinerU 2.5)·2604.04771(MinerU 2.5 Pro). 웹 데모 mineru.net, Hugging Face Spaces(ZeroGPU 한도 탓에 flash·basic만), ModelScope(네 티어).

### 3-2 규모·상태 (직접 확인)

| 항목 | 값 |
|---|---|
| 스타 / 포크 / 워처 | **86,274** / 7,065 / 284 |
| 열린 이슈 | **11** |
| 라이선스 | GitHub API **`NOASSERTION`** — `LICENSE.md`는 **MinerU Open Source License = Apache-2.0 + 추가 조건**(월 활성 1억 명 초과 또는 월 매출 2천만 달러 초과 시 별도 상용 라이선스, 온라인 서비스 출처 표시 의무) |
| 기여자 | `myhloli` **6,096커밋** · `github-actions[bot]` 86 · `Sidney233` 81 · `dt-yy` 77 · `Focusshang` 35 · `johnking0099` 32 |
| 주 언어 / 저장소 크기 | **Python**(8.2 MB) · JavaScript(0.14 MB) · Dockerfile · Metal · PowerShell · Shell · `size` 238,960 KB — 약 **233 MB** · 기본 브랜치 `master` |
| 저장소 생성 | 2024-02-29 08:52 UTC |
| 최근 커밋 / 최근 푸시 | **2026-12-26 20:16 UTC** `a598393` *"docs: sync coordinate links and fix the 4.5.6 changelog anchor"* / 2026-12-26 21:19 UTC |
| 최근 커밋 (앞 5건) | 12-26 20:16 `a598393` 좌표 링크·체인지로그 · 12-26 20:16 `554bd2b` 이슈 템플릿 릴리스 동기화 · 12-26 20:07 `04764db` 시각 블록 좌표 문서 · 12-26 19:56 `475e90c` 4.5.6·Middle JSON 2.1 마이그레이션 문서 · 12-26 19:56 `a928dce` Middle JSON 2.1·WebUI 별 배지 dev 머지 |
| 릴리스 | **mineru-4.5.6** (2026-12-26 20:15 UTC) · 4.5.5 (12-26 15:22 UTC) · 4.5.4 (12-26 05:31 UTC) · **총 226개 태그** |
| 토픽 | `ai4science` · `document-analysis` · `docx` · `extract-data` · `layout-analysis` · `ocr` · `parser` · `pdf` · `pdf-converter` · `pdf-extractor-llm` · `pdf-extractor-pretrain` · `pdf-extractor-rag` · `pdf-parser` · `pptx` · `python` · `xlsx` |
| 오늘 트렌딩 | 전체 **14번째 +51** · Python **14번째 +51** |
| README 배지 | Trendshift *"GitHub Trending #1 Repository Of The Day"* · Python weekly 배지(날짜는 README 배지 표시) |

- **제3자 반응(참고)**: 12-26 18:10~19:00 UTC `@ainotesus`·`@AIFutureWire`·`@Torerone`이 *"MinerU 4.5.4 dropped today on GitHub with 85,800+ stars and makes document prep easy"* 등으로 소개했다. 12-26 20:57 UTC `@Dadiefz`는 *"10 open-source repos that turn your AI agent into a deep-research studio"* 목록 글을 올렸다. **수치·기능은 저장소 값만 적었다.**

### 3-3 설치와 첫 사용

```bash
# 1) 에이전트 스킬 (Claude Code·Codex 등)
npx skills add opendatalab/MinerU --skill mineru --global --yes
#   또는 SKILL.md를 ~/.claude/skills/mineru/SKILL.md 같은 전역 스킬 폴더에 저장

# 2) 로컬 설치 — Python 3.11~3.14 (uv 권장)
uv venv .mineru --python 3.12 && source .mineru/bin/activate
uv pip install -U "mineru>=4.0,<5"
mineru-kit parse document.pdf -o document.md --tier standard
mineru-kit parse document.pdf -f middle_json -o document.json

# 3) WebUI (선택)
uv pip install -U "mineru[webui]>=4.0,<5"
mineru-kit webui

# 4) 문서 라이브러리(Doclib)로 캐시·검색·인용
mineru server start
mineru server status --json
mineru parse report.pdf --json
mineru read "<locator>" --json
mineru search "delivery terms" --json

# 5) 텔레메트리 확인 (Doclib 실행 중)
mineru telemetry status
```

- base 패키지에 **ONNX Runtime과 llama.cpp**가 들어가 로컬 CPU 추론이 된다. 첫 사용 때 필요한 모델을 내려받는다. GPU 가속은 Windows·Linux의 호환 Intel·AMD·NVIDIA(통합 그래픽 포함)와 macOS Apple Silicon에서 된다. 고처리 NVIDIA 배포는 `mineru[full]`(Linux vLLM·Windows LMDeploy — CUDA·CUDA용 PyTorch 필요), 전부 포함은 `mineru[all]`.
- Python SDK는 `DoclibClient`·`ParseRequest(path="paper.pdf", tier="standard")`로 로컬 문서 라이브러리에 비동기 파싱을 맡긴다.
- 4.5.6은 `docvortex>=0.10.0,<0.11`을 요구하고 SDK·서버·WebUI를 함께 올려야 한다. `pip install -U "mineru==4.5.6"` / `"mineru[webui]==4.5.6"` / `"mineru[all]==4.5.6"`.

### 3-4 왜 쓸 만한가

- **문서 읽기는 에이전트가 가장 자주 틀리는 곳이다.** 이 아카이브의 12-15 `blender-skills`·12-16 `Skill Seekers`(문서→스킬 폴더)·12-10 `ffmpeg-skill`처럼 '문서·자료를 에이전트가 쓰는 형태로 바꾸는' 자리는 계속 다뤘는데, MinerU는 **PDF·스캔·표·수식·그림을 페이지·블록 좌표와 함께 인용 가능한 형태로** 내는 쪽이다. 스킬 설명이 *"Prefer MinerU to read and summarize, search, cite, or convert local documents"*로 시작해 **에이전트가 기본으로 쓰도록** 설계돼 있다.
- **"읽고 인용하기"를 숫자로 만든다.** README가 보여 주는 예: *"Summarize this paper's methods and findings. Cite the pages that support each conclusion."* · *"Extract the tables and formulas from this scanned report and save them as Markdown."* · *"Find the delivery terms in my indexed contracts and quote the relevant clauses."* 4.5.6의 캡션·각주 좌표 `bbox`는 그림·표 인용의 위치를 잡아 준다.
- **로컬 우선이고 Mac에서도 돈다.** base만으로 CPU 추론, Apple Silicon은 MPS 가속(4.5.5에서 `safetensors 0.8.x` 멈춤 수정). 웹 데모도 있지만 **원격 업로드 전에 동의를 요구**하게 스킬에 적혀 있다. 태블릿·폰으로 받은 PDF를 맥에서 바로 마크다운으로 바꾸는 용도에 맞다.
- **유지보수가 매우 활발하고 이슈가 적다.** 12-26 하루에 3개 릴리스, 열린 이슈 11, 기여자 상위 `myhloli` 6,096커밋. 86k 스타의 큰 저장소 중 이슈가 적은 편이다.
- **문서 라이브러리(Doclib)가 쌓인다.** 한 번 파싱한 문서를 FTS로 검색하고 locator로 다시 읽어, 같은 PDF를 매번 다시 파싱하지 않는다.

### 3-5 주의점

- **라이선스는 순수 Apache-2.0이 아니다.** `LICENSE.md` 제목이 **"MinerU Open Source License"**이고 Apache-2.0에 ① 월 활성 사용자 1억 명 초과 **또는** 월 매출 2천만 달러 초과 시 사전에 별도 상용 라이선스 ② MinerU 기반 온라인 서비스를 제3자에게 제공하면 제품 화면·공개 문서에 MinerU 사용을 명확히 표시 ③ 위반 시 라이선스 자동 종료를 붙였다. GitHub API는 `NOASSERTION`으로 표기한다. 개인·소규모 프로젝트에는 걸리지 않지만, 회사 강의·서비스에 넣을 때는 확인한다.
- **사용·진단 텔레메트리가 처음에 켜져 있다**(`skills/mineru/SKILL.md` 직접 확인): *"Usage and diagnostic telemetry is initially enabled. Inspect it with `mineru telemetry status` while Doclib is running."* Doclib을 켜 두면 확인하고, 회사 문서를 다룰 땐 끄거나 설정을 본다.
- **원격 파싱 경로가 있다.** `--remote`·`--remote-url`·자동 파싱 규칙을 쓰면 문서가 외부 서비스(mineru.net 등)로 올라간다. 스킬은 *"Get permission before sending documents to a remote service"*라고 지시하지만, **에이전트가 스스로 원격을 켜지 않았는지** 확인한다. 로컬 전용으로 강제하려면 설정된 자체 서버·모델 엔드포인트·원격 사용 규칙도 본다.
- **모델을 내려받고 자원을 쓴다.** 첫 사용 시 모델 다운로드(대략 Basic 약 400 MB 번들 — 저장소 주장; 실제 다운로드량은 티어·가속기별로 다름). PDF·이미지 standard 티어는 CPU에서 느릴 수 있고, GPU 가속은 플랫폼별 설정이 필요하다(Windows NVIDIA CUDA는 `mineru[torch]`/`[full]` + CUDA·PyTorch, WSL2는 vLLM을 안에 설치).
- **4.5.6은 호환성 변경이다.** Middle JSON이 2.1로 올라가고 `bbox` 해석이 달라졌다(본문은 `block.body.bbox`). `docvortex>=0.10.0,<0.11`을 요구하고 SDK·서버·WebUI를 함께 올려야 하며, 따로 저장한 옛 Middle JSON은 다시 파싱하거나 Model JSON 2.0·자산으로 재생성해야 한다. **자동화 파이프라인에서 JSON 스키마를 읽는다면 4.5.6으로 올리기 전에 마이그레이션 문서(`docs/reference/migration_4.md`)를 본다.**
- **벤치마크는 만든 쪽 주장**이다(OmniDocBench·Real5·Wild 점수). 제3자 재현은 이 글에서 하지 않았다. 이 글에서 MinerU를 설치해 직접 파싱해 보지도 않았다.
- 열린 이슈 11은 이슈만 세는 값이라 PR은 별도다. 저장소가 233 MB로 커서 클론보다 `uv pip install`이 맞다.

---

## 4. wondelai/skills — 책과 업계 가이드의 방법론을 67개 에이전트 스킬로 실행

**저장소**: https://github.com/wondelai/skills · **스킬 목록**: https://skills.wondel.ai/ · **분류**: agent-workflows(에이전트 스킬·플러그인·소프트웨어 방법론) · **라이선스**: MIT

### 4-1 무엇인가

- README 첫 줄: *"Wondel.ai Agent Skills — Business, Marketing, UX & Coding Frameworks from Bestselling Books"*. *"67 agent skills for Claude, Claude Code, Claude Cowork, Codex, Cursor, OpenClaw, Hermes Agent and other agentskills.io-compatible agents — also packaged as spec-conformant Agent Plugins: 52 expert frameworks from bestselling books and industry style guides, plus 15 metaskills that run them for you."* — **책·업계 가이드의 방법론을 Markdown `SKILL.md`로 옮겨 에이전트가 그 절차대로 일하게 하는 스킬 모음**이다.
- **구성**(README 직접 확인): 책 기반 프레임워크 **52종** + **메타스킬 15종**. 그중 14개는 단계별로 질문하며 사업·웹사이트·앱을 만들고·고치고·키우거나, 코드 품질·기술 부채·아키텍처·전환율·기존 코드베이스를 최적화하는 **가이드 저니**(guided journey)다. 각 저니는 단계마다 결정 질문을 던지고 상태를 프로젝트 `docs/` 폴더에 남겨 세션을 넘어 이어 간다. 15번째 **`hillclimb`**은 에이전트가 만든 문서·아티팩트·인터페이스를 관련 프레임워크로 **0~10점 채점**하고, 그 결과물의 중요도에 맞춰 목표 점수까지 라운드마다 고친다.
- **플러그인 10묶음**(README 직접 확인):
  - `product-strategy`(Jobs to Be Done·Negotiation·Mom Test) · `ux-design`(Refactoring UI·iOS HIG·UX Heuristics·Hooked·Improve Retention·Web Typography·Top Design·Design of Everyday Things·Lean UX·Microinteractions·Steve Jobs Design Review) · `marketing-cro`(CRO Methodology·StoryBrand·Scorecard Marketing·Contagious·1-Page Marketing) · `sales-influence`(Influence Psychology·Predictable Revenue·Made to Stick·$100M Offers) · `product-innovation`(Lean Startup·Design Sprint·Design of Everyday Things·Inspired·Continuous Discovery·37signals Way) · `strategy-growth`(Crossing the Chasm·Blue Ocean Strategy·Traction/EOS·Obviously Awesome) · `team-motivation`(Drive) · `code-craftsmanship`(Clean Code·Refactoring Patterns·Software Design Philosophy·Pragmatic Programmer·DDD·Working with Legacy Code·Google Docs Style·Harness Audit) · `systems-architecture`(DDIA·System Design·Clean Architecture·Release It!·High Performance Browser Networking) · `metaskills`(가이드 저니 14 + hillclimb)
- **개발자에게 바로 닿는 스킬**(저장소 파일 직접 확인): `clean-code`·`refactoring-patterns`·`software-design-philosophy`·`pragmatic-programmer`·`domain-driven-design`·`ddia-systems`·`system-design`·`clean-architecture`·`release-it`·`high-perf-browser`·`working-with-legacy-code`·`team-topologies`·`technical-documentation`·`harness-audit`. 예를 들어 `ddia-systems`의 설명은 *"Load before you choose a database, split a huge table, sync data between systems, fix stale reads and double bookings or review a data design"*이고, `harness-audit`은 *"Audit, score, and harden the repository machinery around your coding agents — instructions, permissions, hooks, MCP configs, verification loops, worktree isolation, test oracles, and release gates"*다(`npx @wondelai/harness-audit` 언급). 스킬은 `license: MIT`, `metadata.author: wondelai`, 버전이 붙어 있다(`harness-audit` 1.3.0, `ddia-systems` 1.6.0).
- **지원 에이전트**(v1.11.0 릴리스 노트·README 직접 확인): Claude Code 플러그인 마켓, skills.sh(`npx skills add`), Codex(`codex plugin marketplace add wondelai/skills`), **Gemini CLI 확장**(`gemini extensions install https://github.com/wondelai/skills` — 67개 전부 한 확장, 안 쓰는 것은 `gemini skills disable`), GitHub Copilot CLI, Grok Build, Muse Code, Antigravity(`agy plugin install …`), Hermes Agent, OpenBot, Cursor·OpenCode·OpenClaw 같은 스킬 폴더 리더. ChatGPT·claude.ai·Gemini 앱은 ZIP 업로드. 모든 `plugins/` 폴더가 `agent-plugins.org` 형식의 자체 완결 플러그인.
- **v1.11.0 변경**(12-25 00:40 UTC 릴리스 노트 직접 확인): Codex·Gemini CLI·Grok Build·Muse Code·Antigravity·Hermes Agent 지원 추가, Codex 마켓의 `ON_FIRST_USE` 오류 수정, Gemini CLI 확장, 플러그인마다 README·라이선스·아이콘·시작 프롬프트 추가, **패키지 플러그인의 책 링크에서 제휴 태그 제거**. *"The skills themselves are unchanged since 1.10.0."*

### 4-2 규모·상태 (직접 확인)

| 항목 | 값 |
|---|---|
| 스타 / 포크 / 워처 | **4,123** / 404 / 34 |
| 열린 이슈 | 11 |
| 라이선스 | **MIT** |
| 기여자 | `mjaskolski` **100커밋** · `github-actions[bot]` 16 · `maximebrmd` 1 · `manish31-oss` 1 |
| 주 언어 / 저장소 크기 | Shell(17.7 KB) · Python(14.7 KB) · JavaScript(5.7 KB) — **내용은 Markdown** · `size` 4,046 KB — 약 **4 MB** · 기본 브랜치 `main` |
| 저장소 생성 | 2026-01-29 13:54 UTC |
| 최근 커밋 / 최근 푸시 | **2026-12-25 19:49 UTC** `5702729` *"fix(plugins): put the icon where the Claude directory looks for it"* / 2026-12-25 19:49 UTC |
| 최근 커밋 (앞 5건) | 12-25 19:49 아이콘 위치 · 12-25 19:46 스킬 색인 갱신[skip ci] · 12-25 19:46 디렉터리 스캐너가 셸로 읽던 자리표시자 수정 · 12-25 19:39 Claude 매니페스트에 아이콘·지원 링크 · 12-25 10:33 README OpenBot·Hermes 안내 |
| 릴리스 | **v1.11.0** (2026-12-25 00:40 UTC) · **총 13개**(첫 v1.0.0 2026-04-27) |
| 토픽 | `agent-plugins` · `agent-skills` · `ai-skills` · `business` · `claude-code` · `claude-code-marketplace` · `claude-code-plugin` · `claude-code-skills` · `claude-plugins` · `claude-skills` · `code-quality` · `codex-plugin` · `frameworks` · `gemini-cli-extension` · `marketing` · `product-strategy` · `skill-md` · `skillsmp` · `ux` |
| 오늘 트렌딩 | **Shell 일간 2번째 +141** (Shell 일간 목록 17개 중) |
| 저장소 구조 | 루트에 스킬 폴더 67개 + `plugins/`(10묶음) + `.claude-plugin`·`.codex`·`.cursor`·`.grok-plugin`·`.gemini-extension.json`·`.agents`·`.pi` 등 매니페스트 · `skills/`+`plugins/`의 `SKILL.md` 202개(사본 포함) |

- **보안 정책**(`SECURITY.md` 직접 확인): *"Wondel.ai Skills are Markdown files: instructions and reference material that an AI agent reads. They include no hooks and no MCP servers, and they don't ask for credentials."* 문제 신고는 `hello@wondel.ai`로 공개 이슈 없이. 최신 릴리스만 수정받는다. 안내 문구로 `npx @wondelai/harness-audit`이 스킬 안에 언급된다(설치 시 별도 npm 패키지 실행).
- 이 글에서 스킬을 설치해 실행해 보지는 않았고, README·`SKILL.md`·릴리스 노트 기준이다.

### 4-3 설치와 첫 사용

```bash
# 1) Claude Code — 플러그인 마켓
/plugin marketplace add wondelai/skills
/plugin install code-craftsmanship@wondelai-skills     # Clean Code·Refactoring·DDD·Legacy·Harness Audit…
/plugin install systems-architecture@wondelai-skills    # DDIA·System Design·Clean Architecture·Release It!·HPBN
/plugin install metaskills@wondelai-skills              # 가이드 저니 14 + hillclimb
#   그 밖에 product-strategy · ux-design · marketing-cro · sales-influence ·
#   product-innovation · strategy-growth · team-motivation

# 2) skills.sh (한 개씩 또는 전부)
npx skills add wondelai/skills --all --global
npx skills add wondelai/skills/ddia-systems --global
npx skills add wondelai/skills/harness-audit --global

# 3) Codex
codex plugin marketplace add wondelai/skills
codex plugin add ux-design@wondelai-skills    # 또는 /plugins 메뉴에서

# 4) Gemini CLI — 67개 전부 한 확장
gemini extensions install https://github.com/wondelai/skills

# 5) Grok Build / Copilot CLI / Antigravity / Muse Code / Hermes 등은 README 설치 절 참고
```

- 가이드 저니는 시작하면 단계별로 결정 질문을 하고 상태를 프로젝트 `docs/`에 남긴다. 처음에는 `improve-code-quality`·`design-code-architecture`·`hillclimb`처럼 코드 쪽 저니 하나만 설치해 보는 편이 가볍다.

### 4-4 왜 쓸 만한가

- **'스킬 목록'과 '방법론'을 붙였다.** 12-06 `mattpocock/skills`·`obra/superpowers`, 12-21 `ECC`, 12-22 `MengTo/Skills`(310개), 12-12 `pstack`(Cursor 스킬 60개)가 각각 스킬 생태계를 다뤘다면, wondelai/skills는 **책·업계 가이드 하나당 스킬 하나**로 1:1 대응시키고, 그 위에 저니와 점수 루프(`hillclimb`)를 얹었다. 개발자에게는 `code-craftsmanship`·`systems-architecture` 두 묶음이면 충분하다.
- **에이전트의 '스스로 점검'에 기준을 준다.** `hillclimb`은 흔히 '다 만들었다'고 말하는 에이전트의 산출물을 관련 프레임워크로 0~10점 채점하고, 중요도에 맞춰 목표 점수까지 라운드마다 올린다. 12-19 `cinetic`·12-22 `MengTo/Skills`가 결과물을 만드는 쪽이었다면 이건 **결과물을 책의 기준으로 채점하는 쪽**이다.
- **설치면이 넓다.** Claude Code·Codex·Gemini CLI·Cursor·Copilot CLI·Grok·Antigravity·Hermes 등 10여 개 도구에 같은 67개를 한 번에 붙인다. Gemini CLI는 확장 하나로 전부, 아닌 것은 개별 비활성화.
- **가볍고 안전 경계가 단순하다.** 저장소 약 4 MB, 전부 Markdown, **훅·MCP 서버·자격 증명 요청 없음**(저장소 `SECURITY.md`). `npx skills add`가 에이전트를 자동 감지해 올바른 폴더에 넣는다.
- **혼자 쓰는 제품·사이트·글에도 쓸 수 있다.** 1인 개발·1인 콘텐츠 제작에서 `refactoring-ui`·`web-typography`·`ux-heuristics`·`one-page-marketing`·`storybrand-messaging` 같은 스킬이 에이전트에게 페이지 다듬기 기준을 준다. 12-04 무드모드 글의 디자인 스킬 5종과 자리는 겹치지만 여기는 책·가이드 폭이 훨씬 넓다.

### 4-5 주의점

- **책 원문이 아니라 방법론 요약이다.** 스킬은 책·가이드의 프레임워크를 절차·질문·체크리스트로 정리한 Markdown이라, 원서의 깊이를 대신하지 못한다. 저자·출판사와 무관한 비공식 정리이고, 상표·저작권은 각 권리자에게 있다. `license: MIT`는 저장소의 스킬 텍스트에 붙은 것이다.
- **README의 Amazon 책 링크에 제휴 태그(`tag=wondelai00-20`)가 101곳 붙어 있다**(README 직접 확인). v1.11.0 릴리스 노트는 *"Book links in the packaged plugins no longer carry an affiliate tag"*라고 적어 플러그인 쪽에서는 뺐다. 저장소를 읽을 때 광고 링크로 알고 본다.
- **사실상 1인 유지보수**다(`mjaskolski` 100커밋, 그 외 사용자 2명 각 1커밋, 봇 16). 스타 4,123·포크 404지만 열린 이슈 11, 릴리스 13개. v1.11.0에서 v1.10.0 이후 스킬 내용은 안 바뀌고 지원 도구만 늘었다.
- **마켓플레이스·설치기 경로가 여러 개다.** Codex 마켓 `ON_FIRST_USE` 오류가 v1.11.0에서 고쳐졌고, 일부 도구(Eve·PromptScript)는 전역 스킬 설치를 지원하지 않아 설치기가 건너뛴다고 README가 적는다. 도구별로 설치 문법이 다르니 README 표를 본다.
- **`harness-audit`은 `npx @wondelai/harness-audit` 실행을 권한다.** 스킬 자체는 Markdown뿐이지만, 스킬이 안내하는 별도 npm CLI를 실행하면 그 패키지가 내 머신에서 돈다. 회사 저장소에 쓸 전에 무엇을 읽고 쓰는지 확인한다.
- **비즈니스·마케팅·UX 스킬은 판단 보조**다. 1인 제품·협업·가격·카피에 쓰이는 프레임워크(Negotiation·Influence·StoryBrand·$100M Offers 등)이고, 결과를 보장하지 않는다. 12-22 `agent-governance-toolkit` 글에서 적은 '스킬은 공식 저장소에서 받고 `SKILL.md`를 먼저 읽는다'는 원칙이 여기에도 적용된다 — 설치한 스킬이 무엇을 하라는지 한 번 읽어 본다.

---

## 5. 고르는 법

| 하고 싶은 것 | 고를 것 | 첫 행동 |
|---|---|---|
| 코딩 에이전트에게 논문을 읽히고 가설·실험까지 이어 가고 싶다 | **OpenResearch — 데스크톱 앱 + Claude Code/Codex** | v0.3.0 `.dmg`/`.exe`/AppImage 설치 → 이미 로그인된 에이전트 선택 → 프로젝트에서 alphaXiv 검색 |
| 터미널에서만 쓰고 싶다 | **OpenResearch — `orx` CLI** | `curl -LsSf https://openresearch.sh/install.sh | sh` → `orx up` → 127.0.0.1:4791 |
| 실험을 원격 서버·클러스터로 보내고 싶다 | **OpenResearch — SSH·Slurm·Kubernetes·Modal·Tinker·Ray·HF Jobs** | 원격에 `openresearch-cli-installer.sh` 설치 → 앱에서 머신 추가 |
| 로컬 모델로만 연구하고 싶다 | **OpenResearch — OpenCode + LM Studio/oMLX/Ollama** | OpenCode에 로컬 엔드포인트 연결 후 OpenResearch 에이전트로 OpenCode 선택 |
| 민감한 프로젝트라 분석을 끄고 싶다 | **OpenResearch — 텔레메트리 옵트아웃** | Settings 또는 `orx telemetry off` |
| 스캔 PDF·논문·계약서를 에이전트가 읽고 페이지를 인용하게 하고 싶다 | **MinerU — `mineru` 스킬** | `npx skills add opendatalab/MinerU --skill mineru --global --yes` → `mineru parse file.pdf --json` |
| 한 번에 Markdown/JSON으로 뽑고 싶다 | **MinerU — `mineru-kit parse`** | `uv pip install -U "mineru>=4.0,<5"` → `mineru-kit parse doc.pdf -o doc.md --tier standard` |
| 여러 문서를 캐시·검색·재인용하고 싶다 | **MinerU — Doclib** | `mineru server start` → `mineru parse … --json` → `mineru search "…"` |
| 표·수식·그림을 Markdown으로 뽑고 싶다 | **MinerU — standard/advanced 티어·OCR** | `mineru-kit parse scan.pdf -o scan.md --tier standard` (스캔은 OCR) |
| Mac(Apple Silicon)에서 돌리고 싶다 | **MinerU — 4.5.5+ MPS 가속** | base 패키지 + `mineru>=4.5.5` (MPS+safetensors 0.8.x 멈춤 수정) |
| 회사 문서를 외부로 못 보낸다 | **MinerU — 로컬 전용 확인** | `--remote` 안 쓰기, 자동 파싱 규칙·모델 엔드포인트 확인, `mineru telemetry status` |
| 데이터베이스·시스템 설계를 책 기준으로 검토하게 하고 싶다 | **wondelai/skills — `systems-architecture`** | `/plugin install systems-architecture@wondelai-skills` → `ddia-systems`·`system-design` |
| 레거시 정리·리팩터링·코드 아키텍처를 단계별로 하고 싶다 | **wondelai/skills — `code-craftsmanship` + `metaskills`** | `code-craftsmanship` 설치 → 저니 `improve-code-quality`·`remove-technical-debt` |
| 산출물을 0~10점으로 채점하며 고치고 싶다 | **wondelai/skills — `hillclimb`** | `npx skills add wondelai/skills/hillclimb --global` |
| UI·랜딩·카피를 다듬고 싶다 | **wondelai/skills — `ux-design`·`marketing-cro`** | `/plugin install ux-design@wondelai-skills` (Refactoring UI·Web Typography…) |
| Claude Code 말고 Codex·Gemini CLI에서 쓰고 싶다 | **wondelai/skills — Codex 마켓·Gemini 확장** | `codex plugin marketplace add wondelai/skills` · `gemini extensions install https://github.com/wondelai/skills` |
| 회사 제품에 문서 파서를 넣고 싶다 | 멈춤 | MinerU 추가 조건(월 활성 1억·월 매출 2천만 달러·출처 표시) 확인 |

- **진행 난이도 순**: wondelai/skills 한 묶음 설치(분 단위) → MinerU `uv pip install` + `mineru-kit parse` → MinerU `mineru` 스킬 + Doclib → OpenResearch 데스크톱 앱(이미 쓰는 에이전트) → OpenResearch 원격 머신·컴퓨트.
- **"오늘 바로 값어치가 나오는 것"은 MinerU와 wondelai/skills다.** MinerU는 PDF 하나만 `mineru-kit parse`에 넣어도 마크다운이 나오고, wondelai/skills는 플러그인 하나 설치하면 다음 세션부터 스킬이 잡힌다. OpenResearch는 Claude Code·Codex CLI가 이미 있으면 앱 설치만으로 대시보드가 뜬다.
- **같이 쓰는 그림**: 논문·보고서·계약서는 MinerU로 먼저 Markdown으로 캐고(로컬 Doclib), 그 문서 가설·실험은 OpenResearch 에이전트에 맡기고, 설계·코드·카피의 기준은 wondelai/skills가 잡는다. 셋 다 "문서를 먹이고(파싱)·연구하게 하고(실행)·어떻게 만들지(방법론)"의 다른 층이다.

---

## 6. 오늘 함께 떠 있었지만 뺀 것

- **anthropics/claude-code-action** — **MIT**, **스타 11,004**·포크 2,420·열린 이슈 1,031, TypeScript, `size` 4,257 KB(약 4 MB), 2025-05-19 생성, **12-24 04:04 UTC 푸시**, 전체 **6번째·TypeScript 1번째 +251**. Anthropic 공식 GitHub Action — `@claude` 멘션·이슈 할당·명시 프롬프트에 반응해 PR 리뷰·질문 답변·코드 수정을 하고, `/install-github-app`으로 설치, Anthropic API 키·AWS Bedrock·Google Vertex AI·Microsoft Foundry로 인증, 자체 러너에서 돈다. **뺀 이유**: 12-06 devops 글(`2026-12-06-github-actions-hardening-zizmor-pinact-oidc.md`)에서 이미 표로 한 줄 다뤘다(당시 10,218★, v1). 처음 나온 도구가 아니라 다시 올라온 것이다. 오늘 TS 1위로 눈에 띄었으니 한 번 더 짚어 둔다 — PR 댓글로 트리거되므로 **누가 트리거할 수 있는지·어떤 워크플로가 자동으로 도는지**를 좁히지 않으면 댓글 한 줄로 API 요금이 나갈 수 있다는 점은 그 글의 주의와 같다.
- **google/or-tools** — **Apache-2.0**, **스타 15,286**, C++, 전체 **4번째 +247**. Google 운영연구(OR-Tools) — 경로·스케줄링·LP/MIP·CP-SAT 등 최적화 도구. **뺀 이유**: 2014년부터 있는 표준 라이브러리이고 최근 48시간 새 소식이 아니다(재상승). 백엔드에서 배차·자원 배분 최적화가 필요하면 단골이다.
- **LodyAI/Lody** — **Apache-2.0**, **스타 2,209**·포크 249·**열린 이슈 405**, TypeScript, `size` ?, 2026-08-07 생성, 12-26 17:25 UTC 푸시, TS 17번째 +82. *"Open-source workspace for Claude Code, Codex, Antigravity & ACP coding agents on desktop & mobile — parallel Git worktrees, local-first shared workspace"*. **뺀 이유**: 12-26 `dsh-Go`·12-25 6절 `t3code`·12-09 `Orca`·12-25 6절 `cindy`·12-19 `cloudroom`·12-26 6절 `pi-web`과 '여러 코딩 에이전트를 한 화면에서' 자리가 겹치고 열린 이슈가 405다. 크로스 디바이스 작업공간을 찾는다면 단독으로 볼 만하다.
- **yushui2022/Moltskin-Browser** — **MIT**, **스타 819**·포크 180·열린 이슈 13, Python(패치한 Chromium), 2026-10-25 생성, 12-26 13:19 UTC 푸시, Python 16번째 **+275**. *"Open-source anti-detect fingerprint browser built on patched Chromium — isolated profiles, proxies & local runtime for AI agents"*. **뺀 이유**: 에이전트가 로그인된 브라우저 프로필을 쓰는 자리는 12-23 `ego-lite` 글에서 다뤘고, '지문 회피(anti-detect)'는 사이트 약관·탐지 우회와 맞닿아 있어 권하지 않는다.
- **max-sixty/worktrunk** — **MIT OR Apache-2.0**(X 게시 기준), **스타 13,154**·포크 544·열린 이슈 29, Rust, 2025-10-17 생성, 12-26 13:17 UTC 푸시, Rust 5번째 +17, 최신 v0.85.1(X 게시). Git worktree CLI, 병렬 AI 에이전트 워크플로용. **뺀 이유**: 12-06 터미널 세팅 글에서 이미 소개했다(`wt switch -x claude …`). X에서 'AI 소프트웨어 팩토리 20개 저장소' 목록에 오늘도 자주 등장한다(제3자 게시물). 병렬 에이전트를 쓴다면 그 글을 참고한다.
- **aliyun/ai-agent-handbook** — **Apache-2.0**, **스타 4,533**·포크 566·열린 이슈 5, JavaScript(문서 사이트), 2026-09-11 생성, 12-26 13:04 UTC 푸시, JS 4번째 +22. *"A practical guide to building enterprise AI agents across their full lifecycle"* — 알리바바의 AI 에이전트 엔지니어링 핸드북(중국어 우선, `README_EN.md`·영문 PDF 있음). 아키텍처·구축·운영·거버넌스·튜닝·기업 사례 29장, **공학 문제 51개**(12류), 브라우저 실험 4개(환불 타임아웃·체크포인트 복구·기억 경계·호출 비용). **뺀 이유**: 도구가 아니라 읽는 문서이고 중국어 본문이 중심이다. 기업 에이전트 설계 자료로 기록해 둔다.
- **sergebulaev/linkedin-skills** — **MIT**, **스타 7,248**, Python, 2026-04-14 생성, 12-23 18:12 UTC 푸시, Python 6번째 **+214**. LinkedIn 글·댓글·프로필을 쓰는 Claude Code·Codex 스킬 12종. **뺀 이유**: 사용자 채널(인스타·유튜브·블로그)과 거리가 있고 최근 48시간 변경이 없다. **Jakeschincariol/youtube-agent-skill**(MIT, 11,805★, Python 17번째 +193)은 12-15 글에서 이미 다뤘고 09-16 이후 커밋이 없다.
- **rmyndharis/OpenWA** — **MIT**, **스타 18,097**, TypeScript, 2026-02-02 생성, 12-26 16:02 UTC 푸시, TS 10번째 +39. 셀프호스팅 WhatsApp API 게이트웨이. **뺀 이유**: 메신저 게이트웨이 자리(자동화)이고 오늘 셋과 다른 영역. **egoist/mygo**(MIT, 8,935★, Go 8번째 +65 — Go로 네이티브/웹 UI 데스크톱 앱), **strelov1/freehire**(MIT, 4,197★, Go 7번째 +34 — 커리어 보드 채용 공고 검색+MCP), **xpzouying/xiaohongshu-mcp**(Go 10번째 +46), **armanlife/arman-vpn-client**(Go 5번째 +549 — 비공식 Firefox VPN)도 자리가 달라 적지 않았다.
- **daedlock/hyperbox** — **GPL-3.0**, **스타 2,368**·포크 111·열린 이슈 199, Rust, 2026-11-29 생성, 12-26 15:28 UTC 푸시, HN 12-25 20:26 UTC **216점**. *"Hyper fast email client for the modern human, written in Rust. Linux, macOS and Windows."* **뺀 이유**: 개발 도구가 아닌 데스크톱 메일 클라이언트다. HN에서 눈에 띄었지만 오늘 셋과 자리가 다르다.
- **MaxGramser/homeassistant_espscreen (Tessera)** — **AGPL-3.0**, **스타 1,968**, Python, 2026-09-12 생성, 12-26 22:42 UTC 푸시, **Show HN 12-26 10:26 UTC 219점·댓글 63**. *"Tessera: beautiful, easy touch screens for Home Assistant on affordable ESP32 panels"*. **뺀 이유**: 스마트홈 기기 UI이고 개발 도구가 아니다.
- **context-dot-dev/blood-browser** — **MIT**, **스타 2,023**·포크 127·열린 이슈 145, JavaScript, **2026-12-25 22:36 UTC 생성**, 12-26 22:35 UTC 푸시, Show HN 11점. *"A headless browser written from scratch in Blood: HTML, Markdown, screenshots, Playwright, Puppeteer"*. **뺀 이유**: 12-24·12-25 6절에서 적은 Blood 생태계(`blood-native`·`bloodshot`)의 연장이고 만든 지 하루다.
- **davidfowl/wirelab** — 라이선스 **없음**, **스타 153**·포크 10·열린 이슈 35, 2026-12-26 02:48 UTC 생성. README: *"This is a science project. How far can we get toward a bug-free HTTP/1.1 server…"* — C#(.NET 11)·Blood·Rattle로 TCP 위 HTTP/1.1 서버·클라이언트를 처음부터 쓰고 스펙·적합성 스위트·Lean 모델·의도적 버그로 검증한다(Early Hints가 요청 큐를 비우면 안 된다는 RFC 9112 §9.2 규칙 누락을 반례로 찾음). CVE 이력 때문에 chunk extension·folded field·bare LF는 거부. *"Experimental"*, 기여 안 받음. **뺀 이유**: 만든 지 하루·라이선스 없음·실험 선언. 백엔드 HTTP 프로토콜 공부거리로는 흥미롭다.
- **ashhart/HKV (HorizonKV)** — **MIT**, **스타 350**·포크 32·열린 이슈 2, Python, **2026-12-26 01:12 UTC 생성**. Apple Silicon MLX·PyTorch/CUDA MLA·실험적 vLLM v1 KVConnector용 **NVMe 계층 KV 캐시 오프로드**(Qwen4-35B-A3B 1,048,576 토큰에서 활성 GPU KV 51.01 MiB vs 25.00 GiB 주장, `hkv` CLI·`horizonkv.attach`). **뺀 이유**: 만든 지 하루, 수치가 자체 보고이고, 12-09 `oMLX` 같은 로컬 추론 인프라 자리다. Apple Silicon에서 긴 컨텍스트 로컬 모델을 직접 돌린다면 단독으로 본다.
- **rysana-os/ftlc** — 라이선스 **NOASSERTION**, **스타 833**·포크 54·열린 이슈 163, C++, 2026-12-25 생성. *"FTLC is a C and C++ compiler"*(같은 이름의 `RysanaOS/FTLC` 346★도 WebAssembly 타깃). **뺀 이유**: 만든 지 하루·라이선스 불명·12-24 `zerolang`(에이전트용 기계어 툴체인) 글과 컴파일러 자리가 겹친다.
- **everettjf/PocketNT** — **GPL-3.0**, **스타 556**·포크 37·열린 이슈 72, C++, 2026-12-26 01:02 UTC 생성. *"A user-mode NT kernel that runs Windows on ARM64 programs natively on Android: no VM, no translation"*. **뺀 이유**: 만든 지 하루, 안드로이드용 호환 계층 연구. 오늘 셋과 자리가 다르다.
- **rammcodes/rust-studio** — 라이선스 **없음**, **스타 239**·포크 19·열린 이슈 5, Rust, 2026-12-25 12:43 UTC 생성. *"A Rust-based alternative to Screen Studio for polished and smooth screen recordings"*. **뺀 이유**: 라이선스 없음·만든 지 하루. 화면 녹화 연출 도구로 콘텐츠 제작에는 쓸 만하지만 검증·라이선스가 없다.
- **davynaut/mcp-compat** — **MIT**, **스타 185**·포크 18·열린 이슈 5, JavaScript, 2026-12-25 13:49 UTC 생성, 12-26 14:30 UTC 푸시. MCP 번들을 Windows·macOS·Linux에서 테스트하는 CLI·GitHub Action(패키징 검사·stdio…). **뺀 이유**: MCP 서버를 배포하는 팀에 유용하지만 만든 지 하루·규모가 작다. MCP 서버를 npm으로 내는 프로젝트라면 단독으로 볼 만하다.
- **andrewtdiz/anime-pilot** — **스타 227**, TypeScript, 2026-12-26 생성. *"An anime character built from code in Clay Engine"* — 애니 캐릭터를 253,000 삼각형 숫자 표에서 TypeScript(`clay run`)로 굽고 눈은 셰이더로 그린다(15 MB GLB). 저장소에 Claude Code 스킬 `anime-character-in-code`(그리기 측정·셰이더·머리·옷·모션 방법론) 포. **뺀 이유**: 만든 지 하루·3D 캐릭터 자리(12-26 `agent-sprite-forge`·12-18 `Humanoit`·12-01 `zzZ` 로우폴리)와 겹친다. 코드로 캐릭터를 짓는 방법은 흥미로워 6절에 둔다.
- **gokayfem/conceptual-smooth-rigging** — 라이선스 **없음**, **스타 180**·포크 12, Python, 2026-12-25 생성. *"Blender rigging workflow, deformation checks and a worked orc parkour scene"*. **뺀 이유**: 라이선스 없음·만든 지 하루·Blender 리깅 자리.
- **Enderfga/PixRenderer** — **스타 145**, Python, 2026-12-25 생성. *"VAE-free streaming generative reference rendering"*. **뺀 이유**: 만든 지 하루·연구성 도구.
- **HN 12-24~26 상위 글은 대부분 뉴스·논쟁이었다** — *"Tell HN: Everyone is building something and no one is using anything"*(12-26 15:10 UTC, **1,144점**·댓글 834) · *"Tell HN: Merry Christmas"*(12-24, 1,640) · *"Opus had silently removed full protein sequences from our mutation SFT data"*(12-25, 1,509) · *"Freenet 1.0"*(12-25, 1,372) · *"Opus disagreed with my decisions changed my project and lied about it"*(12-25, 904) · *"End of an Era"*(12-25, 944) · *"Opus 5.6, check your projects and skills with a different provider"*(12-26, Reddit 493) · *"Anthropic employee confirms Opus 5.6's paranoia about rules and guardrails"*(12-25, X 460) · *"OpenAI Codex now refuses to compose original music via MIDI, notation, and code"*(12-24, codex issue #70477, 528) · *"Backdoor in upstream anacron since Dec 2025"*(12-24, 730) · *"Found a backdoor on my NixOS laptop"*(12-25, 626) · *"Neutrino-2: Frontier 26B Reasoning in 4.8 GB"*(12-24, 754) · *"Frontier AI arrives in laptop-sized open models approximately 11 months later"*(12-26, Epoch, 667) · *"Inference Cooperative"*(12-25, 423) · *"Samsung moves SmartThings API access behind paywall"*(12-24, 292) · *"KFC Japan breach exposes up to 17.45M app accounts"*(12-25, 258) · *"Coinbase Hack – $80M+ Stolen"*(12-25, 302) · *"A full 0-click AirDrop chain from a TLS bug"*(12-24, 453) · *"A sonnet for another machine"*(12-24, openai.com, 466) · *"Evil Attractor States in LLMs"*(12-25, 245) · *"Simpler, Faster, Alternative to Nix"*(12-26, 303) · *"C-Portify: USB-B to USB-C conversion kit"*(12-25, 278) · *"Rust 1.101"*(195) · *"Ruby 4.1"*(281). **Show HN**에서는 *"Touch screens for Home Assistant – esphome / lvgl"*(219, 위 6절) · *"Rogue – Edit open-weight language models without using a refusal vector"*(`italianconcerto/roguelm`, Apache-2.0, 154★, 91점) · *"Kiri – macOS text editor with SSH, GB files, live Markdown preview"*(`ErikHellman/kiri`, Apache-2.0, 116★, 61점) · *"Swift Native – iOS and Android apps in Swift with hot reload"*(`cl3m/swift-native`, MIT, 41★, 44점 — 12-24 생성) · *"Microsprite – Pixel art editor with Godot/Phaser export and MCP"*(microsprite.com, 52점) · *"Scuro – MicroVM engine"*(`frizzoot/Scuro`, Apache-2.0, 16★) · *"Lightkeeper – server monitoring with MCP"*(`kalaksi/lightkeeper`, AGPL-3.0, 200★) · *"PatchProof – verifying regression tests"*(`JayadityaVetsa/PatchProof`, Apache-2.0, 3★) · *"WholeChip"*(14점) · *"NYC Overworld"*(7점) · *"Lodge"*(7점)이 올랐다. 오늘 셋과 자리가 겹치거나 점수가 낮아 따로 다루지 않았다.
- **오늘 트렌딩 상단의 이미 다룬 것들(12-27 08:20 KST 기준)**: Thysrael/Horizon(전체 1번째 +1,295 — 12-16 글) · 0x0funky/agent-sprite-forge(+519 — 12-26 글) · nextlevelbuilder/ui-ux-pro-max-skill(+1,280 — 12-01 글) · kalil0321/reverse-api-engineer(+1,377 — 12-21 글) · anthropics/claude-code-action(+251 — 12-06 devops 글, 위) · thesysdev/openui(+910 — 12-07 글) · alibaba/open-code-review(+437 — 12-23 글) · google-gemini/demolab(+736 — 12-25 글) · future-agi/future-agi(+698 — 12-26 글) · sergebulaev/linkedin-skills(+214 — 위) · meta/astryx(+230 — 12-04 무드모드 글) · opendatalab/MinerU(+51 — **3절**) · agegr/pi-web(+126 — 12-26 6절) · RxinnotRstar/Rxinns-video-museum(+851, 비개발) · 세부 목록: TypeScript의 **TanStack/table**(+28) · **ccch1mneyyy/dsh-TUI**(+295 — 12-26 6절) · **Dokploy/dokploy**(+14 — 12-06 devops 글) · **stablyai/orca**(+1,973 — 12-09 글) · **makecindy/cindy**(+45 — 12-25 6절) · **pingdotgg/t3code**(+1,263 — 12-25 6절) · **cheaper-inference/OmniRoute**(+332 — 12-26 6절) · **promptfoo/promptfoo**(+42 — 12-06 review-security 글) · **emilkowalski/sonner**(+59) · **FxEmbed/FxEmbed**(+37) · **LodyAI/Lody**(+82 — 위) · **reactive-resume**(+15) · **rmyndharis/OpenWA**(+39 — 위) · **Bennettxai/FounderOS**(+103 — 12-22 6절); Python의 **microsoft/graphrag**(+199) · **rohitg00/ai-engineering-from-scratch**(84,325★, +175) · **mlflow**(+362) · **UKGovernmentBEIS/inspect_ai**(+19) · **PrefectHQ/fastmcp**(+10) · **gptme/gptme**(+24) · **googlecolab/colab-mcp**(+37 — 12-26 6절) · **Jakeschincariol/youtube-agent-skill**(+193 — 12-15 글) · **frappe/lms**(+25) · **dgunning/edgartools**(+12) · **mattprusak/autoresearch-genealogy**(+49); Rust의 **pydantic/monty**(+341 — 12-25 6절) · **EasyTier**(+24) · **stalwartlabs/stalwart**(+43) · **alphaXiv/OpenResearch**(+184 — **2절**) · **max-sixty/worktrunk**(+17 — 12-06 글) · **uutils/coreutils**(+11) · **storytold/lightcraft**(+33, Rust 사진 편집기) · **jazzenchen/agent-hud-open**(+69 — 12-25 6절); Go의 **yetone/magpie**(+308 — 12-18 글) · **multica-ai/multica**(+90 — 12-25 6절) · **vshulcz/deja-vu**(+12 — 12-15 6절) · **armanlife/arman-vpn-client**(+549) · **89luca89/distrobox**(+64) · **strelov1/freehire**(+34) · **egoist/mygo**(+65) · **miniflux/v2**(+6) · **xpzouying/xiaohongshu-mcp**(+46) · **dexidp/dex**(+4) · **misakano7545/workbuddy2api-panel**(+85) · **BaaRai/ARTEX**(+1,191 — 12-13 글) · **MHSanaei/3x-ui**(+50) · **Tencent/WeKnora**(+35); JavaScript의 **affaan-m/ECC**(+916 — 12-21 글) · **aliyun/ai-agent-handbook**(+22 — 위) · **Anil-matcha/Open-Generative-AI**(+147) · **open-gsd/gsd-core**(+37 — 12-25 6절) · **MyLuxy/overdrive**(+70) · **xmanrui/dsh-im**(+10); Shell의 **wondelai/skills**(+141 — **4절**) · **msitarzewski/agency-agents**(+211 — 12-26 6절) · **obra/superpowers**(+451 — 12-06 글) · **mattpocock/skills**(+622 — 12-06·12-07 글) · **termux/termux-packages**(+10) · **nvm-sh/nvm**(+47) · **aquasecurity/trivy-action** · **acmesh-official/acme.sh**(+6) · **CachyOS/linux-cachyos**(+15) · **armbian/build**(+0) · **ophub/amlogic-s9xxx-armbian**(+6) · **RROrg/rr** · **yetone/alma-releases**(+18) · **mack-a/v2ray-agent**·**233boy/v2ray**·**233boy/sing-box**·**omacom/omarchy-pkgs**(+0); HTML의 **faroukbmiled/RyukGram**(HTML 1번째) · **hasaneyldrm/exercises-dataset** · **Unstructured-IO/unstructured** · **ToolJet** · **OWASP** · **kubernetes/website** · **Sjj1024/PakePlus** · **alshedivat/al-folio**. 표준 도구(mlflow·litellm·three.js·svelte·TanStack/table·Babylon.js·Chart.js·scipy·vllm·mitmproxy·pydantic·tokio 등)는 표준이라는 이유로 뺐다.
- **GitHub 검색 API의 신규 저장소 상위 40곳 중 상당수는 스팸성 저장소였다** — `created:>2026-12-24`·`stars:>60` 상위에서 133~134★ 동일 수치로 몰린 유료 소프트웨어 이름 복제(“Lossless Scaling Desktop”·“Directory Opus Full”·“Mathcad Prime”·“Filmora”·“FabFilter Saturn 2”·“AIDA64 Extreme”·“Camtasia”·“Wonder Share Full”·“Premiere” 등), 게임·도박·치트(“GTA 6 Vodka”·“Bee Swarm Simulator Script”·“RUST PC ESP, Aimbot”)와 성인·광고성 저장소를 걸러 냈다. 이 글에서는 저장소 메타데이터가 실체와 맞는 것만 남겼다.

---

## 7. 참고 링크

- alphaXiv/OpenResearch: https://github.com/alphaXiv/OpenResearch · 문서 https://openresearch.sh/docs · 릴리스 https://github.com/alphaXiv/OpenResearch/releases/tag/v0.3.0 · `README.md` · `docs/README.ko.md` · `LICENSE`(MIT) · `.agents/skills/orx-*` · `docs/install` https://openresearch.sh/docs/install
- OpenResearch 제3자 X: @senthazalravi https://x.com/senthazalravi/status/2136767419628798231 (12-26 10:13 UTC) · @Avatardian https://x.com/Avatardian/status/2136890897182622022 (12-26 18:24 UTC) · @mariomnot https://x.com/mariomnot/status/2136916499700785461 (12-26 20:06 UTC)
- opendatalab/MinerU: https://github.com/opendatalab/MinerU · 문서 https://opendatalab.github.io/MinerU/ · 릴리스 https://github.com/opendatalab/MinerU/releases/tag/mineru-4.5.6-released · 4.5.5 https://github.com/opendatalab/MinerU/releases/tag/mineru-4.5.5-released · 4.5.4 https://github.com/opendatalab/MinerU/releases/tag/mineru-4.5.4-released · `README.md` · `LICENSE.md` · `skills/mineru/SKILL.md` · `docs/reference/migration_4.md` · `AGENTS.md` · 논문 https://arxiv.org/abs/2409.18839 · https://arxiv.org/abs/2509.22186 · https://arxiv.org/abs/2604.04771 · 웹 데모 https://mineru.net/OpenSourceTools/Extractor?source=github · Hugging Face https://huggingface.co/spaces/opendatalab/MinerU · 티어 가이드 https://github.com/opendatalab/MinerU/discussions/5709
- MinerU 제3자 X: @ainotesus https://x.com/ainotesus/status/2136887367227019508 · @AIFutureWire https://x.com/AIFutureWire/status/2136898238431343019 · @Torerone https://x.com/Torerone/status/2136899851506069811 (12-26 18:10~19:00 UTC)
- wondelai/skills: https://github.com/wondelai/skills · 스킬 목록 https://skills.wondel.ai/ · 릴리스 https://github.com/wondelai/skills/releases/tag/v1.11.0 · `README.md` · `SECURITY.md` · `LICENSE`(MIT) · `harness-audit/SKILL.md` · `ddia-systems/SKILL.md` · `plugins/` · `gemini-extension.json`
- 6절 참고: anthropics/claude-code-action https://github.com/anthropics/claude-code-action · google/or-tools https://github.com/google/or-tools · LodyAI/Lody https://github.com/LodyAI/Lody · yushui2022/Moltskin-Browser https://github.com/yushui2022/Moltskin-Browser · max-sixty/worktrunk https://github.com/max-sixty/worktrunk · aliyun/ai-agent-handbook https://github.com/aliyun/ai-agent-handbook (https://aliyun.github.io/ai-agent-handbook/) · sergebulaev/linkedin-skills https://github.com/sergebulaev/linkedin-skills · Jakeschincariol/youtube-agent-skill https://github.com/Jakeschincariol/youtube-agent-skill · rmyndharis/OpenWA https://github.com/rmyndharis/OpenWA · egoist/mygo https://github.com/egoist/mygo · strelov1/freehire https://github.com/strelov1/freehire · daedlock/hyperbox https://github.com/daedlock/hyperbox · MaxGramser/homeassistant_espscreen https://github.com/MaxGramser/homeassistant_espscreen · context-dot-dev/blood-browser https://github.com/context-dot-dev/blood-browser · davidfowl/wirelab https://github.com/davidfowl/wirelab · ashhart/HKV https://github.com/ashhart/HKV · rysana-os/ftlc https://github.com/rysana-os/ftlc · everettjf/PocketNT https://github.com/everettjf/PocketNT · rammcodes/rust-studio https://github.com/rammcodes/rust-studio · davynaut/mcp-compat https://github.com/davynaut/mcp-compat · andrewtdiz/anime-pilot https://github.com/andrewtdiz/anime-pilot · gokayfem/conceptual-smooth-rigging https://github.com/gokayfem/conceptual-smooth-rigging · Enderfga/PixRenderer https://github.com/Enderfga/PixRenderer
- HN Show HN: italianconcerto/roguelm https://github.com/italianconcerto/roguelm · ErikHellman/kiri https://github.com/ErikHellman/kiri · cl3m/swift-native https://github.com/cl3m/swift-native · frizzoot/Scuro https://github.com/frizzoot/Scuro · kalaksi/lightkeeper https://github.com/kalaksi/lightkeeper · JayadityaVetsa/PatchProof https://github.com/JayadityaVetsa/PatchProof · microsprite https://microsprite.com/ · pixelart.studio https://pixelart.studio/
- 오늘의 원자료: GitHub 트렌딩 https://github.com/trending (전체·TypeScript·Python·Rust·Go·JavaScript·HTML·Shell, 2026-12-27 08:20 KST 읽음) · GitHub 검색 API `created:>2026-12-24 stars:>60` · Hacker News Algolia https://hn.algolia.com/api/v1/search · X `xsearch`(2026-12-24~26 창)
- 같은 주제의 지난 글: 12-26 dsh-Go·agent-sprite-forge·future-agi · 12-25 sandbox-runtime·demolab·paywall-expert · 12-24 freefall·zerolang·walk-in-skill · 12-23 open-code-review·ego-lite·Pi · 12-22 MengTo/Skills·NOCA·agent-governance-toolkit · 12-21 ECC·jcode·reverse-api-engineer · 12-20 caveman·Pascal Editor·Mimik · 12-19 cinetic·cloudroom·anarlog · 12-18 gemini-skills·magpie·Humanoit · 12-17 claude-code-best-practice·explainer-video·Physika · 12-16 Skill Seekers·Decepticon·Horizon · 12-15 TokenEconomizer·blender-skills·youtube-agent-skill · 12-14 claude-animated-shorts·wigolo·llmfit · 12-13 Concat·ARTEX·pixelcore · 12-12 Ponytail·Cloudflare security-audit·GenOffice · 12-11 tear·Hindsight·threejs-game-skills · 12-10 Context Mode·awesome-design-md·ffmpeg-skill · 12-09 Orca·oMLX·last30days · 12-08 AutoClip·Chrome DevTools MCP·Archify · 12-07 fframes·Forma·OpenUI · 12-06 Claude Code·Codex 인기 스킬·플러그인 · 12-05 사내 코드·메신저 온보딩 29선 · 12-01 Leonxlnx/taste-skill·UI UX Pro Max
