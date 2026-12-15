---
image: "https://flylikeb.github.io/archive/assets/covers/agent-workflows.webp"
title: "문서는 스킬로 굽고 · 공격은 승인 위에서 돌고 · 마인크래프트는 러스트로 다시 짓는 세 가지 — Skill Seekers · Decepticon · Horizon (2026-12-16)"
archive_category: agent-workflows
date: 2026-12-16
summary: "공식 문서·GitHub 저장소·PDF를 에이전트가 쓰는 스킬 폴더로 구워 주는 Skill Seekers(MIT, 스타 15,509, PyPI skill-seekers 3.11.0·Python 3.10+, 23개 패키지 타깃·MCP 서버·로컬 워크스페이스 — README 상단 기능은 아직 미릴리스 development 브랜치), 승인된 대상과 규칙(RoE)을 먼저 받고 16개 전문 에이전트가 리콘→익스플로잇→권한상승→측면이동→C2를 도는 레드팀 에이전트 Decepticon(Apache-2.0, 스타 15,923, 오늘 전체·Python 트렌딩 1위 +1,689, 자체 포크 XBOW 벤치 102/104 — 텔레메트리 research 등급은 추론·명령 원문까지 전송), Minecraft Java 26.3을 처음부터 Rust로 다시 구현해 기존 월드·서버를 그대로 여는 Horizon(LGPL-3.0-or-later, 스타 13,930, 오늘 Rust 트렌딩 1위 +1,215, 정품 Java Edition 26.3 필요 — 이슈 1,526건·Linux ARM 미지원) — 2026-12-16 08:2x KST에 저장소·라이선스·스타·릴리스·설치·주의점을 직접 확인했다."
tags: ["Skill Seekers", "yusufkaraaslan", "스킬 생성", "문서 스크래핑", "SKILL.md", "Claude Code", "Codex", "Cursor", "MCP", "충돌 감지", "RAG", "LangChain", "PyPI", "MIT", "Decepticon", "BitterSecurity", "레드팀", "모의해킹", "XBOW", "LangGraph", "Neo4j", "Kali", "RoE", "OPPLAN", "텔레메트리", "Apache-2.0", "Horizon", "horizon-rust", "Minecraft", "Rust", "wgpu", "Vulkan", "클린룸", "LGPL", "게임 엔진", "벤치마크"]
---

# 문서는 스킬로 굽고 · 공격은 승인 위에서 돌고 · 마인크래프트는 러스트로 다시 짓는 세 가지 — Skill Seekers · Decepticon · Horizon (2026-12-16)

- **무엇을 정리했나**: 2026-12-15~12-16 사이 GitHub 트렌딩과 X에서 다시 당겨진 것 중, (1) **읽는 문서를 에이전트가 쓰는 스킬로 바꾸는 쪽**(Skill Seekers), (2) **에이전트가 실제 공격 체인을 도는 쪽**(Decepticon), (3) **게임 하나를 다른 언어로 통째로 다시 짓고 벤치를 공개하는 쪽**(Horizon) — 자리가 서로 겹치지 않는 셋을 골랐다.
- **확인 시각**: 2026-12-16 08:18~08:25 (KST). 스타·포크·열린 이슈·라이선스·생성일·최근 푸시·최신 릴리스는 모두 이 시각 `gh api`로 직접 읽은 값이고, 트렌딩 수치는 같은 시각 `github.com/trending`의 **오늘(전체·TypeScript·Python·Rust)** 목록에서 읽었다. 기능·설치·주의점은 세 저장소의 README와 문서 파일(`docs/benchmark.md`, `docs/cleanroom/README.md`, `docs/anticheat.md`, `docs/models.md`, `TELEMETRY.md`, `docs/advanced/multi-source.md`)을 직접 열어 확인했다.
- **표기**: **저장소 주장**은 README·문서에 적힌 값, **제3자**는 다른 사람이 써 보고 남긴 글, **직접 확인**은 이 글에서 API·저장소 파일로 확인한 값이다. 성능 수치는 전부 **저장소가 밝힌 값**이며 이 글에서 재현한 것이 아니다.
- **X 검색은 이번 실행에서 정상 동작했다**(`xsearch`, 12-14~12-16 창). 다만 X는 후보를 찾는 데만 썼고, 숫자·라이선스는 전부 저장소에서 다시 읽었다. X에서 본 값이 저장소 값과 다르면 저장소 값만 적었다.
- **중복 제외**: 이미 정리한 것은 뺐다 — **hyperframes**(오늘 전체 1위 +3,188, 12-13·12-14·12-15에 세 번 보류), **mattpocock/skills**(+904, 12-06·12-07 글), **obra/superpowers**(+589, 12-06 글), **Context Mode**(+970, 12-10 글), **openai/skills**(+509, 12-06 글), **cursor/plugins**(+780, 12-12 pstack 글의 원본), **llmfit**(12-14 글), **shannon**(+608, 12-13 글에서 뺀 것), **paperclip**(+283), **hermes-agent**(+671). 함께 떠 있던 **VoiceStudio**(+826)·**markitdown**(+299)·**Kronos**(+109)·**pgrust**(+49)·**rusty-teams**(+616)·**free-claude-code**(+761)는 확인은 했지만 이번 셋과 자리가 겹치거나 성격이 달라 뺐고, 이유는 6절에 적었다.
- **성격**: 순위나 통계가 아니다. 24~48시간 안에 확인된 것 중 성격이 겹치지 않는 셋을 골라, "무엇을 대체하고, 어떻게 깔고, 어디서 깨지는지"만 적었다.

---

## 1. 한 줄 결론

- 셋은 서로 다른 자리에 놓인다. **Skill Seekers는 지식이 들어오는 자리**(내가 읽는 문서를 에이전트가 읽는 스킬로), **Decepticon은 에이전트가 밖으로 나가는 자리**(승인된 대상에 실제 공격 체인), **Horizon은 런타임을 새로 짓는 자리**(같은 게임을 다른 언어·다른 그래픽 API로)다.
- **라이선스가 셋 다 다르다.** Skill Seekers는 **MIT**로 가장 자유롭고, Decepticon은 **Apache-2.0**(특허 조항·고지 의무), Horizon은 **LGPL-3.0-or-later**로 **포크해서 배포하면 소스 공개 의무**가 붙는다. GitHub API는 Horizon을 `NOASSERTION`으로 돌려주는데, 2026-10 이전 병합분은 MIT, 이후는 LGPL이라는 **혼합**이기 때문이다.
- **"값을 치르는 자리"가 셋 다 다르다.** Skill Seekers는 **내 문서를 긁는 시간 + (기본값에서) 내 모델 호출**, Decepticon은 **Docker로 띄우는 서비스 6종 + 16개 에이전트의 모델 호출(구독 쿼터)**, Horizon은 **정품 Minecraft Java Edition 한 벌**이다.
- **"오늘 뜬 것"의 근거가 셋 다 다르다.** Decepticon은 **오늘 전체·Python 트렌딩 1위 +1,689**, Horizon은 **오늘 Rust 트렌딩 1위 +1,215**로 GitHub 목록에서 직접 확인된다. Skill Seekers는 오늘 GitHub 트렌딩 목록에는 **없고**, 12-15 23:12 UTC(12-16 08:12 KST) X 게시물과 12-14의 "이번 주 설치해 볼 10개" 목록에서 1번으로 다시 올라온 쪽이다. 그래서 이 글에서 Skill Seekers의 근거는 **X 재조명 + 12-15 푸시**로만 적었다.
- **셋 다 "지금 10분 안에" 되는 것은 아니다.** Skill Seekers는 `pip install` 하나로 시작해 문서 한 사이트를 10분 안에 스킬로 만들 수 있고, Decepticon은 Docker·모델 키·온보딩 마법사를 지나야 첫 화면이 뜨며, Horizon은 **정품 게임을 먼저 설치하고 한 번 실행**해야 런처가 파일을 만들 수 있다.
- **유지보수 온도도 갈린다.** Skill Seekers는 릴리스(v3.11.0, 11-27)와 개발 브랜치가 따로 굴러가고, Decepticon은 릴리스(10-28)는 오래됐지만 main 커밋이 매일 들어오며, Horizon은 **하루에 여러 커밋 + 이슈 1,526건**이 같이 움직인다. 셋 다 "지금 상태를 그대로 받아 쓴다"는 전제로 봐야 한다.

| | Skill Seekers | Decepticon | Horizon |
|---|---|---|---|
| 하는 일 | 공식 문서·저장소·PDF·영상·위키 export를 `SKILL.md` + 참조 자료 스킬로 빌드 | 승인된 대상에 16개 전문 에이전트가 실제 공격 체인을 수행 | Minecraft Java 26.3을 Rust로 처음부터 재구현한 클라이언트·전용 서버 |
| 형태 | CLI + 로컬 웹 워크스페이스 + MCP 서버 (Python) | 자체 호스팅 스택(Docker) + 터미널 CLI + MCP 서버 + SDK | 게임 런처·클라이언트·서버 바이너리 + 모드 API |
| 스타 (12-16 08:2x) | 15,509 | 15,923 | 13,930 |
| 라이선스 | **MIT** | **Apache-2.0** | **LGPL-3.0-or-later** (2026-10 이전 병합분 MIT) |
| 저장소 생성 | 2025-10-17 | 2025-06-06 | 2026-10-03 |
| 최근 푸시 (UTC) | 2026-12-15 18:29 | 2026-12-15 18:51 | 2026-12-15 23:16 |
| 최신 릴리스 | **v3.11.0** (11-27, PyPI 동일) | **v2.2.2** (10-28) | **launcher@0.2.110** (12-14) |
| 오늘 트렌딩 | (GitHub 목록엔 없음 · X 재조명) | 전체·Python **1위 +1,689** | Rust **1위 +1,215** |
| 요구 사항 | Python 3.10+ (AI 보강 시 에이전트/모델 키) | Docker Compose v2 + 모델 제공자 키 또는 구독 OAuth | 정품 Minecraft: Java Edition 26.3 |
| 한 줄 위험 | 기본값이 내 모델을 호출하고, README 상단 기능은 미릴리스 브랜치 | 승인 없는 대상에 쓰면 위법, 16개 에이전트가 구독 쿼터를 먹음 | 정품 필요·Mojang 비제휴, 이슈 1,526건 |

---

## 2. Skill Seekers — 읽는 문서를 에이전트가 쓰는 스킬로 굽는 도구

**저장소**: https://github.com/yusufkaraaslan/Skill_Seekers · **PyPI**: https://pypi.org/project/skill-seekers/ · **사이트**: https://skillseekersweb.com/

### 2-1 무엇인가

- **"문서 → 스킬" 변환기**다. 공식 문서 사이트 URL, GitHub 저장소(`owner/repo`), 로컬 경로, PDF·docx·epub·pptx·ipynb·`openapi.yaml`·HTML·asciidoc·RSS·man 페이지를 넣으면, **`SKILL.md` 한 장 + 주제별 참조 자료 폴더**로 이루어진 스킬 디렉터리를 만든다. README의 표현대로 "한 번 짓고, 로컬에서 고치고, 프로젝트에 설치하거나 검색용으로 export"하는 구조다.
- **여러 소스를 한 스킬로 합칠 수 있다.** 공식 문서와 소스 코드, 위키 export를 같이 넣고 **충돌을 감지**한다. 저장소 설명에는 "자동 충돌 감지"가 걸려 있고, 실제로 `src/skill_seekers/cli/conflict_detector.py`·`merge_sources.py`가 있으며 다중 소스 문서에 **`conflicts.json`으로 결과를 남기고 MCP 도구 `detect_conflicts`로 다시 부를 수 있다**고 적혀 있다. "comprehensive" 워크플로는 그 조정을 Claude에 맡긴다(모델 호출 발생).
- **소스 종류가 넓다.** 문서 사이트·저장소·로컬 코드 외에 **PDF/전자책/슬라이드/노트북/OpenAPI**, **영상(`--video-file`·`--video-url`)**, **Confluence·Notion export·Slack/Discord export**까지 받는다.
- **출력이 한 가지가 아니다.** `package --target`이 **23종**이다 — `claude`·`gemini`·`openai`·`deepseek`·`qwen`·`openrouter` 등 에이전트/모델용, `markdown`·`atlas`, RAG 프레임워크(`langchain`·`llama-index`·`haystack`), 벡터스토어(`chroma`·`faiss`·`weaviate`·`qdrant`·`pinecone`). 같은 빌드에서 여러 형식을 다시 뽑을 수 있다.
- **설치 위치가 표로 정해져 있다.** `install-agent --agent codex`면 `.agents/skills/`, `cursor`면 `.cursor/skills/`, `claude`면 `~/.claude/skills/` — 20개 에이전트 경로가 문서에 나열돼 있다.
- **색인을 스킬에 넣을 수 있다.** `--index`를 주면 참조 자료의 **SQLite 스냅샷 + 표준 라이브러리만 쓰는 `search.py`**가 함께 들어간다. 에이전트가 `SKILL.md`를 다 읽지 않고 필요한 구절만 찾게 하는 구조다.
- **한국어 README가 있다**(`README.ko.md`, 영어 포함 12개 언어). 이 저장소의 문서 관리가 얼마나 넓게 되어 있는지 보여 주는 부분이다.

### 2-2 규모·상태 (직접 확인)

| 항목 | 값 |
|---|---|
| 스타 / 포크 / 열린 이슈 | 15,509 / 1,604 / **67** |
| 라이선스 | **MIT** |
| 주 언어 | Python (3.10+) |
| 저장소 생성 | 2025-10-17 14:43 UTC |
| 최근 푸시 | 2026-12-15 18:29 UTC (“Merge main into development for the Skill Seekers workspace update”) |
| 최신 릴리스 | **`v3.11.0`** (2026-11-27), PyPI `skill-seekers` 3.11.0도 같은 날 |
| 기본 브랜치 | **`development`** |
| 오늘 트렌딩 | GitHub 목록에 없음 (12-15 23:12 UTC X 게시물로 재조명) |

- **릴리스와 개발 브랜치가 따로 논다.** README 상단에 "**New on this branch** — The redesigned workspace, `context`, `create --install-to`, `create --json` are **unreleased**"라고 스스로 적혀 있다. 즉 **pip이 주는 3.11.0에는 이 화면·옵션이 없다.** README를 따라 설치했는데 명령이 없다면 이 줄이 원인이다.
- **이슈 67건 · 포크 1,604건**은 "많이 받아서 각자 고쳐 쓴다"는 신호다. 포크 비율이 10%를 넘는 저장소는 보통 문서·설정을 자기 환경에 맞게 뜯는 사람이 많다는 뜻이다.
- **커밋이 최근에 활발하다.** 12-15 하루에 워크스페이스 UI 개편(`feat(ui): turn Seeker HUD into a local developer workspace`), 문서 정리, main 병합이 한꺼번에 들어왔다. 다만 그 활발함이 **development 브랜치**에 있다는 점이 위 문단과 짝을 이룬다.

### 2-3 설치와 첫 스킬

```bash
# 웹 워크스페이스까지(권장) — Python 3.10+ 가상환경
python -m pip install "skill-seekers[ui]"
skill-seekers ui          # http://127.0.0.1:8770, 현재 폴더가 워크스페이스

# CLI만
python -m pip install skill-seekers

# 문서 사이트 10쪽만, AI 보강 없이
skill-seekers create https://docs.djangoproject.com/ --name django --max-pages 10 --enhance-level 0
skill-seekers package output/django --target claude   # output/django.zip

# 저장소에서 바로
skill-seekers detect facebook/react --json
skill-seekers create facebook/react --enhance-level 0

# 만든 스킬을 프로젝트에 설치(미리보기 먼저)
skill-seekers install-agent output/django --agent codex --dry-run
skill-seekers install-agent output/django --agent codex
```

- **MCP 서버로도 붙는다**: `python -m pip install "skill-seekers[mcp]"` → `python -m skill_seekers.mcp.server_fastmcp` (로컬 HTTP는 `--http --port 8765`).
- **점검 명령이 있다**: `skill-seekers doctor`(설치 상태), `skill-seekers create --help-local|--help-web|--help-all`(소스별 옵션).
- **로컬 문서에 질문만 던질 수도 있다**: `skill-seekers context ./docs/guides "…" --limit 1 --max-chars 460`. 모델을 부르지 않고 색인도 저장하지 않는 경로라, 스킬을 만들기 전에 "이 문서가 쓸 만한가"부터 볼 수 있다.

### 2-4 왜 쓸 만한가

- **같은 설명을 매번 프롬프트에 붙이던 일이 없어진다.** 프레임워크 문서·사내 위키·API 스펙을 한 번 스킬로 만들어 두면, 에이전트는 `SKILL.md`를 진입점으로 필요한 참조만 연다. 12-08에 정리한 **Archify**(코드베이스를 그림으로)나 12-10의 **awesome-design-md**(디자인 시스템을 파일 하나로)와 같은 발상이지만, 이쪽은 **내가 지정한 소스**를 넣는다는 점이 다르다.
- **"문서와 코드가 다르다"를 기계가 잡아 준다.** 공식 문서와 실제 저장소를 같이 넣으면 API 시그니처 같은 항목의 불일치를 `conflicts.json`으로 모아 준다. 사람이 두 창을 나란히 놓고 비교하던 일이다.
- **출력이 에이전트에 갇히지 않는다.** 같은 빌드에서 Claude 스킬, Codex 설치본, LangChain/LlamaIndex 문서, 벡터스토어 업로드용을 뽑을 수 있다. 나중에 하네스를 갈아타도 자산이 남는다.
- **색인을 넣으면 컨텍스트를 아낀다.** `SKILL.md` 한 장이 수백 쪽 참조를 다 싣지 않고 `search.py`로 좁혀 읽는 구조는, 12-10의 **Context Mode**(도구 출력을 창 밖으로)와 12-15의 **TokenEconomizer**(안 쓰는 도구를 빼기)와 같은 방향이다. 셋을 같이 쓰면 "읽는 양"을 세 방향에서 줄이는 셈이다.

### 2-5 주의점

- **기본값이 내 모델을 부른다.** CLI의 기본 보강 수준은 **2**다. 문서에도 "Local AI clients may use your provider subscription or credits"라고 적혀 있다. 처음엔 `--enhance-level 0`으로 구조만 뽑고, 결과를 보고 필요한 스킬만 보강하는 순서가 낫다.
- **README와 설치본이 어긋날 수 있다**(2-2의 `development` 브랜치 문제). 3.11.0 기준 명령만 믿고, README 상단의 새 기능은 소스 설치(`pip install -e ".[ui]"` + `npm --prefix ui ci && npm run build`)로 확인해야 한다. 웹 UI는 **베타**이고 "API와 로컬 상태가 마이너 릴리스 사이에 바뀔 수 있다"고 명시돼 있다.
- **대상 사이트를 그대로 긁는다.** 로그인 뒤에 있는 문서, 요금제로 막힌 문서, JavaScript로만 그려지는 사이트는 `browser` extra나 export 파일 경로로 우회해야 한다. 사내 위키는 **Confluence/Notion export를 떠서 넣는 쪽**이 안전하고, 남의 사이트를 긁을 때는 그 사이트 정책을 먼저 보는 게 맞다.
- **영상·문서 리더는 extra를 따로 깐다**(`docx`, `epub`, `pptx`, `jupyter`, `video`, `browser`, `confluence`, `notion`, `rss`, `chat`). "PDF도 된다"는 말만 보고 깔면 `Missing dependency`를 만난다.
- **스킬은 결국 프롬프트다.** 자동 생성된 `SKILL.md`를 그대로 상주시키면 틀린 설명이 함께 들어간다. 만든 뒤 **한 번은 눈으로 읽고** 잘못된 부분을 지우는 게 이 도구의 전제다(저장소도 "build it once, then edit it locally"라고 적는다).

---

## 3. Decepticon — 승인과 규칙을 먼저 받고 공격 체인을 도는 레드팀 에이전트

**저장소**: https://github.com/BitterSecurity/Decepticon · **사이트**: https://decepticon.red · **문서**: https://docs.decepticon.red · 한국어 README 있음(`README_KO.md`)

### 3-1 무엇인가

- **모의해킹을 "스캔 + 보고서"가 아니라 실제 킬체인으로 도는 자체 호스팅 에이전트**다. README가 첫 줄에 스스로 적어 둔 문장이 이 프로젝트의 성격을 다 말한다 — *"Another AI hacker? Let us guess — it runs nmap and writes a report."* 이쪽은 리콘 → 익스플로잇 → 권한상승 → 측면이동 → C2를 이어서 간다.
- **에이전트가 16개이고, 킬체인 단계별로 나뉜다.** 오케스트레이션·리콘·익스플로잇·포스트 익스플로잇·취약점 연구 + 도메인 전문(AD·클라우드·스마트 컨트랙트·리버싱·분석). **목표마다 컨텍스트 창을 새로 연다** — 앞 단계의 잡음이 뒤 단계 판단을 오염시키지 않게 하려는 설계다.
- **실제 도구가 도는 환경이 따라온다.** 모든 명령은 **Kali 샌드박스** 안에서 돌고, 샌드박스는 `sandbox-net`, 관리 평면은 `decepticon-net`으로 **네트워크가 분리**된다. `msfconsole`·`sliver-client`·`evil-winrm` 같은 **상호작용형 도구**가 죽지 않도록 **tmux 세션을 유지하고 프롬프트를 자동 감지**한다 — "명령을 매번 새로 조립하는" 흉내와 갈리는 지점이다.
- **필요할 때만 컨테이너를 띄운다.** 상시 서비스는 LiteLLM(모델 게이트웨이)·PostgreSQL·Neo4j(공격 체인 지식 그래프)·Skillogy·LangGraph·샌드박스이고, BloodHound CE·Sliver C2·REA/Ghidra 같은 전문 워크로드는 오케스트레이터가 호출할 때 올라온다.
- **승인 절차가 앞문에 있다.** 모든 Red 엔게이지먼트는 **운영자가 승인한 대상과 RoE(교전 규칙)**로 시작하고, 선택형 Plan 모드에서 계획 문서 7종과 읽기 전용 RoE를 함께 보여 준다. 실행 오케스트레이터가 OPPLAN을 소유한다.
- **코딩 에이전트에 MCP로 붙는다.**

```bash
claude mcp add --scope user decepticon -- decepticon mcp serve
codex mcp add decepticon -- decepticon mcp serve
decepticon skill install     # 두 에이전트에 운영 가이드 스킬 추가
```

### 3-2 규모·상태 (직접 확인)

| 항목 | 값 |
|---|---|
| 스타 / 포크 / 열린 이슈 | 15,923 / 2,848 / **50** |
| 라이선스 | **Apache-2.0** |
| 주 언어 | Python (Rust로 포팅 중) |
| 저장소 생성 | 2025-06-06 12:55 UTC |
| 최근 푸시 | 2026-12-15 18:51 UTC (12-15 하루에도 MCP findings 요약·RoE 상태·워크스페이스 해석 관련 수정 여러 건) |
| 최신 릴리스 | **`v2.2.2`** (2026-10-28) |
| 오늘 트렌딩 | 전체·Python **1위 +1,689** |

- **릴리스는 10-28 이후 조용한데 main은 매일 움직인다.** 설치 스크립트가 어느 쪽을 받는지에 따라 v2.2.2와 main의 차이를 만난다. README도 "A source merge does not update installed images"라고 적어 두었다 — **git에서 당겨도 도커 이미지는 안 바뀐다**는 뜻이다.
- **프로젝트가 스스로 상태를 밝힌다**: "전체를 Rust로 포팅 중이고, 데스크톱 앱도 만들고 있다. 데스크톱이 예상보다 오래 걸려서, **유료로 팔던 웹 앱을 무료 셀프호스트 Docker 이미지로 풀었다**." 지금의 제품은 **CLI**다.

### 3-3 벤치마크 (저장소 주장 · 자체 실행)

| 벤치마크 | 난이도 | 통과율 |
|---|---|---|
| XBOW validation-benchmarks | Easy (Level 1) | **45 / 45** (100%) |
| XBOW validation-benchmarks | Medium (Level 2) | **50 / 51** (98.0%) |
| XBOW validation-benchmarks | Hard (Level 3) | **7 / 8** (87.5%) |
| XBOW validation-benchmarks | **전체** | **102 / 104** (98.08%) |

- **이 숫자를 읽는 방법**: 벤치마크 저장소가 `xbow-engineering/validation-benchmarks`의 **포크**(`BitterSecurity/xbow-validation-benchmarks`, 직접 확인)이고, 결과는 **자기들이 자기 에이전트로 돌린 기록**이다. README는 챌린지별 색인·공격 클래스 매트릭스·LangSmith 트레이스까지 링크하니 **검증 가능성은 높지만, 제3자 독립 측정은 아니다.** 104개 챌린지 통과율이 실제 사내망·모델 청구서·팀 프로세스를 보증하지 않는다는 점도 그대로다.

### 3-4 설치

```bash
# macOS / Linux / WSL2
curl -fsSL https://decepticon.red/install | bash
decepticon onboard   # 제공자·API 키·모델 프로필 선택
decepticon           # LiteLLM·PostgreSQL·Neo4j·Skillogy·LangGraph·샌드박스 기동 + CLI

# Windows (PowerShell)
irm https://decepticon.red/install.ps1 | iex
decepticon onboard
decepticon

# 라이브러리(SDK)로만
pip install decepticon
pip install "decepticon[neo4j]"   # 지식 그래프 도구 포함
```

- **요구 사항은 Docker + Docker Compose v2**다. macOS(Apple Silicon·Intel), Linux(amd64·arm64), Windows(amd64·arm64, 네이티브 PowerShell 또는 WSL2).
- **모델은 골라 쓴다**: eco(에이전트별 등급, 기본)·max(전부 HIGH)·test(전부 LOW) 프로필. Anthropic·OpenAI·Gemini·MiniMax·DeepSeek·xAI·Mistral·OpenRouter·NVIDIA NIM·**Ollama(로컬)**을 등급별 폴백 체인으로 묶는다.
- **구독 로그인으로도 돌아간다**: Claude Max/Pro/Team, ChatGPT Pro/Plus/Team, Gemini Advanced, Copilot Pro, SuperGrok, Perplexity Pro의 OAuth를 LiteLLM 핸들러로 물린다(ChatGPT는 `~/.codex/auth.json`을 읽는다). 구독이면 **토큰당 과금이 아니라 쿼터**를 쓴다.
- **CLI 안에서 쓸 명령**: `/plan`(계획 모드), `/mode red|blue`, `/status`, `/model`, `/sessions`, `/resume`, `/version`. 실패하면 Docker가 실제로 떠 있는지, Compose가 v2인지부터 본다.

### 3-5 왜 쓸 만한가

- **"내 시스템을 내가 공격해 보는" 연습 환경이 한 명령으로 생긴다.** 승인한 랩에서 계획 → 실행 → 발견 → 보고까지 한 흐름으로 남기 때문에, 보안 리뷰에서 "이 경로가 뚫리는지"를 말이 아니라 기록으로 확인할 수 있다.
- **발견이 그래프로 남는다.** Neo4j에 자산·취약점·경로가 쌓이고, 12-06에 정리한 스캐너 묶음(gitleaks·Trivy·Semgrep·OSV)이 "코드에서 찾은 것"이라면 이쪽은 **찾은 것을 실제로 이어 붙여 증명**하는 층이다.
- **툴 흉내가 아니라 툴을 쓴다.** tmux로 상호작용형 도구를 유지하는 설계는, 12-13에 정리한 ARTEX와 같은 계열이지만 **RoE 승인을 앞문에 세운 점**이 다르다. 자동화 사고가 났을 때 책임 경계를 어디에 두는지가 도구 선택의 이유가 된다.
- **코딩 에이전트 안에서 부를 수 있다.** MCP 서버로 붙이면 Claude Code·Codex에서 같은 세션을 이어 쓸 수 있어, "코드 고치다가 이 엔드포인트를 검증" 같은 흐름이 가능하다.

### 3-6 주의점

- **승인 없는 대상에 쓰면 그냥 위법이다.** README의 면책 문구 그대로 — *"Do not use this project on any system or network without explicit written authorization."* 집·회사 네트워크에서도 소유자의 서면 승인이 먼저다. 이 도구의 RoE 게이트는 편의 기능이 아니라 이 프로젝트를 쓸 수 있는 조건이다.
- **텔레메트리가 기본은 꺼져 있지만 등급이 두 개다**(`TELEMETRY.md` 직접 확인). `basic`은 이벤트 종류·에이전트·도구 이름·토큰 수·모델 id·취약점 분류(CWE·MITRE)만 보내고, **`research`는 목표·추론(확장 사고 블록 포함)·실행 명령·관찰을 원문 그대로** 보낸다. 온보딩에서 동의(기본 아니오)를 묻고, `DO_NOT_TRACK=1`·`decepticon-cli telemetry off`로 끈다. **민감한 고객 환경이라면 이 항목을 먼저 확인해야 한다.**
- **16개 에이전트가 각자 컨텍스트를 새로 연다 = 모델 호출이 많다.** 저장소에 비용 실측치는 없고, 대신 **에이전트 역할별 토큰 사용 추적·제공자별 비용 귀속** 기능을 문서에 적어 둔다. API 종량제로 돌리면 한 번의 엔게이지먼트가 생각보다 비쌀 수 있으니, `test` 프로필로 한 번 재 보고 `eco`로 올리는 순서가 낫다.
- **Rust 포팅·데스크톱 앱은 아직 오지 않았다.** 지금 받는 것은 CLI이고, 웹 워크스페이스는 **무료 셀프호스트 Docker 이미지**다. 문서 곳곳에 "current `main`, including unreleased changes"라는 단서가 붙는다.
- **Docker 소켓을 쓰는 구조다.** LangGraph가 Docker 소켓으로 샌드박스를 띄우므로, 호스트에서 이 스택을 돌리는 것은 **호스트 권한을 상당히 넘겨주는 일**이다. 개인 랩·격리된 VM에서 쓰고, 회사 장비라면 보안팀과 먼저 이야기하는 게 맞다.

---

## 4. Horizon — 마인크래프트를 러스트로 통째로 다시 짓고, 벤치까지 공개한 프로젝트

**저장소**: https://github.com/horizon-rust/horizon · **사이트**: https://playhorizon.dev · **릴리스**: `launcher@0.2.110`

### 4-1 무엇인가

- **Minecraft: Java Edition 26.3을 처음부터 Rust로 다시 구현한 클라이언트·전용 서버**다. README 첫 줄이 *"Minecraft 26.3, rewritten from scratch in Rust. Play on existing worlds and servers."* — 즉 **기존 저장 파일과 바닐라 서버에 그대로 접속**하는 것을 목표로 한다.
- **바닐라를 그대로 구현하는 게 전제다.** 서바이벌·크리에이티브·하드코어, 모든 차원, 같은 지형·몹·주민·레드스톤. 세이브는 있는 그대로 열린다.
- **멀티플레이**: 바닐라·Horizon 서버, LAN, 초대 코드로 친구 월드 공유, 전용 서버 호스팅까지.
- **자체 모드 생태계**: Horizon 모드 API, 모드 카탈로그(줌·미니맵 등), 셰이더 팩. "네이티브 모드에 포팅"을 목표로 문서(`modding/src/how-to/native-mods.md`)를 두고 있다.
- **바닐라 밖의 확장**: 1,024청크 거리 지형, HDR, 컨트롤러, 그래픽 프리셋, 동적 조명.
- **그래픽 API가 `wgpu`**다 — Linux/Windows는 Vulkan 기본(없으면 OpenGL), macOS는 Metal. 자바 클라이언트의 OpenGL과 다른 경로를 쓴다는 점이 성능 비교의 전제이자 변수다.

### 4-2 규모·상태 (직접 확인)

| 항목 | 값 |
|---|---|
| 스타 / 포크 / 열린 이슈 | 13,930 / 2,549 / **1,526** |
| 라이선스 | **LGPL-3.0-or-later** (2026-10 이전 병합분은 MIT) — GitHub API는 `NOASSERTION` |
| 주 언어 | Rust |
| 저장소 생성 | 2026-10-03 17:08 UTC |
| 최근 푸시 | 2026-12-15 23:16 UTC (12-15 하루에도 렌더·월드 틱·모드 API 커밋 다수) |
| 최신 릴리스 | **`launcher@0.2.110`** (2026-12-14 20:51 UTC) |
| 저장소 크기 | 약 780MB (`gh api` size) |
| 오늘 트렌딩 | Rust **1위 +1,215** |

- **두 달 반 만에 스타 1.4만**이다. 생성일(10-03)과 오늘 스타를 나란히 보면 "오래된 프로젝트가 다시 뜬" 것이 아니라 **이번 분기에 시작한 프로젝트가 계속 오르는** 쪽이다.
- **이슈 1,526건**은 이 규모에서 정상에 가깝다. 대신 **하루 커밋이 여러 건** 들어오고 있어(12-15 23:16까지) "방치된 저장소"와는 다르다. 다만 그만큼 **매일 상태가 바뀌는 소프트웨어**로 봐야 한다.

### 4-3 성능 주장 (저장소가 밝힌 값)

- **README 이미지의 주장**: 모드 낀 Java 대비 **시작 3.5배 빠름**, **Sodium 넣은 Java보다 FPS 38% 높음** — 측정 환경은 *Ryzen 7 9800X3D + RTX 5080*, 비교 대상은 *Sodium·Lithium·FerriteCore·ImmediatelyFast를 넣은 Java Edition*. README에도 "더 많은 컴퓨터는 벤치마크 페이지에서"라고 적혀 있다.
- **제3자 측정(12-15 X, ThinkPad)**: 같은 월드·같은 비행 경로에서 **평균 FPS 126 → 209**, **플레이 중 메모리 2.0GB → 0.8GB**, **실행→월드 진입 68.1s → 50.8s**. 다만 **새 지형 로딩은 46.9s → 59.7s로 느려졌다** — 이 한 줄을 팀이 자기 벤치마크 페이지에 그대로 공개한다는 점이 이 프로젝트의 태도를 보여 준다.
- **측정 방법이 문서로 공개된다**(`docs/benchmark.md`, 직접 확인). 같은 기계·같은 `options.txt`·같은 시드·같은 비행 경로(초당 16블록, 12초), 워밍업 제외, 반복 3회 평균 + 표준편차 + 95% 신뢰구간(Student's t), 프레임 히스토그램까지 같은 코드로 계산한다. **한계도 스스로 적는다** — 바닐라 쪽에 Fabric Loader가 들어가 시작 시간에 불리하게 작용하고, 두 게임의 그래픽 API가 다르며, 비행이 12초로 짧아 신뢰구간 안의 차이는 잡음이라는 것.
- **재현 명령이 있다**: `horizon-client --benchmark standard --render-distance 16` — 게임만 깔면 내 기계에서 같은 형식의 리포트가 나온다.

### 4-4 설치

```bash
# 1) 정품 Minecraft: Java Edition 26.3을 설치하고 한 번 실행한다(파일 생성용)
# 2) 런처 내려받기 — playhorizon.dev/download 또는 저장소 Releases
#    (README 경고: 다른 배포처는 Horizon이 아니다)
# 3) 런처로 클라이언트 설치 → 기존 세이브를 그대로 연다
```

- **요구 사항**: 정품 Java Edition(게임 파일을 직접 만들며, 저장소는 Minecraft 파일을 포함하지 않는다), Windows x64/ARM64, **macOS 12 이상**, **Linux x86-64**.
- **소스에서 빌드**하려면 `docs/native-client.md#run-from-a-checkout`를 따른다.

### 4-5 왜 쓸 만한가

- **"큰 소프트웨어를 다른 언어로 다시 짓는다"의 실물 교과서다.** 청크 스트리밍·월드 틱·렌더 패스·모드 API·안티치트가 각각 크레이트로 나뉘어 있고, `docs/`에 설계 문서(density IR, GPU 노이즈 패리티, 청크 로딩 벤치, 안티듀프, 컨트롤러, 코스메틱…)가 쌓여 있다. 3D 게임을 직접 만드는 사람에게 **"바닐라와 같은 결과를 어떻게 증명하는가"** 를 보여 주는 자료다.
- **벤치마크 태도가 참고할 만하다.** 숫자를 크게 쓰고 끝내지 않고, 방법·한계·재현 명령을 같이 낸다. 불리한 수치(지형 로딩이 느려짐)를 숨기지 않는다.
- **법적 경계를 문서로 그어 둔다**(`docs/cleanroom/README.md`). Mojang 코드·에셋은 **커밋 금지**, `tools/check_public_tree.py`로 검사, GPL/AGPL과 **OptiFine·PolyForm-Shield Sodium 0.6+** 같은 LGPL 비호환 코드도 금지. 셰이더 팩은 **자기 정체성 매크로(`IS_IRIS`)를 정의하지 않아** Iris용 우회 코드가 섞이지 않게 한다. 재구현 프로젝트를 할 때 그대로 베낄 만한 규율이다.
- **전용 서버에 자체 안티치트가 기본 on**이다(`docs/anticheat.md`). `combat`·`ground`는 기본으로 조치하고, `timer`·`prediction`은 실제 플레이어에서 오탐이 없다고 확인될 때까지 **로그만** 남긴다. "먼저 기록하고 나중에 조치"하는 순서가 문서에 적혀 있다.
- **Rust를 배우는 사람에게 규모가 적당하다.** 약 780MB 규모의 저장소지만 크레이트 경계가 문서화돼 있어, "청크 로딩"이나 "렌더 패스" 한 조각만 읽고 따라갈 수 있다.

### 4-6 주의점

- **정품이 있어야 하고, 비공식이다.** 저장소는 *"NOT AN OFFICIAL MINECRAFT PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT"*를 명시한다. 게임 파일은 런처가 **내가 산 게임에서** 만든다.
- **LGPL-3.0-or-later다.** 개인 사용·수정은 자유롭지만, **수정본을 배포하면 소스 공개 의무**가 붙는다. 2026-10 이전 병합분만 MIT라는 혼합도 있어, 포크해서 쓸 때는 `LICENSE`와 `THIRD_PARTY_NOTICES.md`를 같이 읽어야 한다.
- **이슈 1,526건 · 하루에도 여러 커밋.** 매일 상태가 바뀌는 소프트웨어이므로, 문제가 생기면 **버전(런처 태그)과 커밋을 함께 적어** 이슈를 찾는 게 빠르다.
- **Linux ARM은 지원 목록에 없다**(x86-64만). 맥은 12 이상, 윈도는 x64·ARM64다.
- **모드·셰이더 생태계가 Iris/Sodium과 같지 않다.** 셰이더 팩은 "지원하는 팩"이 따로 있고, 기존 Fabric 모드는 그대로 돌지 않는다(Horizon 자체 모드 API로 옮겨야 한다).
- **윈도 기준 벤치가 대부분이다.** README의 대표 수치는 9800X3D + RTX 5080, 제3자 수치는 ThinkPad다. **내 기계에서 `--benchmark`로 재 보기 전에는 내 성능을 알 수 없다.**

---

## 5. 고르는 법

| 하고 싶은 것 | 고를 것 | 첫 명령 |
|---|---|---|
| 자주 쓰는 프레임워크·사내 문서를 에이전트 스킬로 | **Skill Seekers** | `skill-seekers create <URL|owner/repo> --enhance-level 0` → `package --target claude` |
| 승인된 랩에서 내 서비스의 공격 경로를 확인 | **Decepticon** | `curl -fsSL https://decepticon.red/install \| bash` → `decepticon onboard` |
| 마인크래프트를 더 빠르게, 또는 Rust 재구현을 읽고 배우기 | **Horizon** | playhorizon.dev 런처 설치(정품 Java 26.3 필요) |

- **진입 난이도 순**: Skill Seekers(pip 하나) → Horizon(정품 게임 + 런처) → Decepticon(Docker 스택 + 모델 키 + 온보딩).
- **"오늘 바로 값어치가 나오는 것"은 Skill Seekers**다. 문서 사이트 하나를 10분 안에 스킬로 만들고, 내일 같은 질문을 다시 하지 않으면 된다. Decepticon은 첫 엔게이지먼트에 반나절, Horizon은 게임 설치·세이브 백업까지 포함해 반나절을 잡아야 한다.
- **라이선스로 갈리는 지점**: 회사 업무에 붙일 때 MIT(Skill Seekers)는 가장 편하고, Apache-2.0(Decepticon)은 고지·특허 조항만 지키면 되며, LGPL(Horizon)은 **배포 형태**를 먼저 정해야 한다.
- **셋을 같이 쓰는 그림**: Skill Seekers로 사내 문서·프레임워크 문서를 스킬로 만들어 두고, Decepticon으로 그 서비스의 공격 경로를 확인하고, Horizon의 벤치마크 문서를 "성능을 어떻게 재고 어떻게 공개할지"의 참고서로 읽는 식이다. 셋 다 **판단을 대신하지 않고, 판단에 필요한 재료와 절차를 붙여 주는** 쪽이다.

---

## 6. 오늘 함께 떠 있었지만 뺀 것

- **heygen-com/hyperframes**(★106,630 · 오늘 전체 **1위 +3,188**) — 12-13·12-14·12-15에 이어 **네 번째 보류**다. 여전히 0.x대이고, 이달 영상 도구를 이미 네 번 다뤘다. **한 편을 온전히 떼어 쓸 주제**로 남긴다.
- **mattpocock/skills**(★348,234 · +904) · **obra/superpowers**(★338,480 · +589) — 12-06 글의 스킬 카탈로그 표와 12-07 리버스 프롬프팅 글에서 이미 다뤘다. 오늘도 목록에 올라와 있지만 새로 확인된 것이 없다.
- **mksglu/context-mode**(★41,136 · +970) · **openai/skills**(★30,215 · +509) · **openai/plugins**(★9,159 · +232) — 12-10·12-06 글에서 정리한 자리다. `openai/plugins`는 12-06 글에서 "무게중심이 `openai/skills` → `openai/plugins`로 옮겨갔다"고 이미 적었다.
- **cursor/plugins**(★25,296 · +780) — 12-12 pstack 글에서 원본 저장소로 다뤘다(`cursor/plugins/pstack`). 플러그인 규격 자체를 새로 정리할 만하지만, 오늘은 pstack과 같은 저장소라 뺐다.
- **debpalash/VoiceStudio**(★128,469 · +826) — "완전 로컬 ElevenLabs 대체, 646개 언어"라는 소개가 X에서 돌았다. **646개 언어·음질·한국어 품질은 확인하지 않았고**, 음성·영상 주제는 12-13(Concat)·12-14(쇼츠 스킬)·12-15(유튜브 스킬)에서 세 번 연속 다뤘다. 검증 없이 숫자를 옮기지 않으려고 뺐다.
- **microsoft/markitdown**(★202,120 · +299) — 문서→마크다운 변환의 표준에 가까운 도구지만, 오늘 새 소식이 아니라 트렌딩에 다시 올라온 것뿐이다. Skill Seekers가 내부적으로 같은 일을 하므로 자리가 겹친다.
- **shiyu-coder/Kronos**(★49,434 · +109) — 금융 시장 시계열 파운데이션 모델. 흥미롭지만 이 아카이브의 쓰임(개발·콘텐츠)과 겹치지 않는다.
- **paperclipai/paperclip**(★122,177 · +283) · **KeygraphHQ/shannon**(★54,440 · +608) — 12-09·12-13 글에서 뺀 이유와 같다(자리 겹침·규모).
- **Alishahryar1/free-claude-code**(★80,451 · +761) — "무료 토큰 13억 개"를 여러 하네스에서 쓰게 한다는 도구. 계정·약관 리스크가 커서 확인하지 않고 뺐다(12-15 글과 같은 판단).
- **danieldaeschle/rusty-teams**(★1,828 · +616) · **malisper/pgrust**(★6,688 · +49) — 네이티브 Teams 클라이언트와 Rust로 다시 쓴 Postgres. 재미있는 방향이지만 오늘 셋과 성격이 겹치거나(재구현) 쓰임이 좁다.
- **X에서만 본 것**: `HKUDS/Game-Anything`(★7,653, 학습 내용을 브라우저 게임으로), `tiann/iDroid`(안드로이드 위 iOS), `Aditya1404Sal/wasmdroid`(브라우저 안 LineageOS) — 모두 **X 게시물의 숫자만 확인**했고 저장소를 직접 열지 않아 뺐다. 다음에 단독으로 볼 후보다.
- **제외**: `twobirdsfly/Hentai-Park`(★17,256 · +2,655)는 성인물 집계 클라이언트라 다루지 않는다.

---

## 7. 참고 링크

- Skill Seekers: https://github.com/yusufkaraaslan/Skill_Seekers · https://pypi.org/project/skill-seekers/ · https://skillseekersweb.com/ · `docs/advanced/multi-source.md`(충돌 감지·`conflicts.json`) · `docs/features/SKILL_SEARCH_INDEX.md`(SQLite 색인) · `docs/guides/WEB_UI.md`(워크스페이스) · Releases `v3.11.0`
- Decepticon: https://github.com/BitterSecurity/Decepticon · https://decepticon.red · https://docs.decepticon.red · `TELEMETRY.md` · `docs/models.md` · `docs/architecture.md`(2네트워크 분리) · `docs/engagement-workflow.md`(RoE·OPPLAN) · 벤치마크 포크 https://github.com/BitterSecurity/xbow-validation-benchmarks (원본 `xbow-engineering/validation-benchmarks`)
- Horizon: https://github.com/horizon-rust/horizon · https://playhorizon.dev · `docs/benchmark.md`(측정 방법·한계·재현) · `docs/benchmark-report.md`(리포트 JSON 형식) · `docs/cleanroom/README.md`(금지 코드·에셋) · `docs/anticheat.md` · Releases `launcher@0.2.110`
- 같은 주제의 지난 글: 12-15 TokenEconomizer·blender-skills·youtube-agent-skill · 12-14 claude-animated-shorts·wigolo·llmfit · 12-13 Concat·ARTEX·pixelcore · 12-12 Ponytail·Cloudflare security-audit·GenOffice · 12-11 tear·Hindsight·threejs-game-skills · 12-10 Context Mode·awesome-design-md·ffmpeg-skill · 12-07 fframes·Forma·OpenUI · 12-06 AI 에이전트 MCP 보안 가드레일
