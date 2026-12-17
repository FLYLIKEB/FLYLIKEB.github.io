---
image: "https://flylikeb.github.io/archive/assets/covers/agent-workflows.webp"
title: "Gemini는 공식 스킬로 API를 가르치고 · 여러 AI 구독은 한 풀에 묶고 · 3D 캐릭터는 브라우저에서 빚는 세 가지 — gemini-skills · magpie · Humanoit (2026-12-18)"
archive_category: agent-workflows
date: 2026-12-18
summary: "Gemini API·SDK·모델 상호작용을 스킬 6종으로 정리해 Claude Code·Codex·Cursor·Antigravity에 붙이는 Google 공식 저장소 google-gemini/gemini-skills(Apache-2.0, 스타 5,926, plugin.json 2.15.0, 12-17 2.15.0 갱신과 함께 오늘 전체·Python 트렌딩 +242 — Google 자체 평가 87%/96%, 다만 '공식 지원 제품 아님' 고지), Claude·ChatGPT·Copilot·GLM·Kimi 구독부터 API 키·로컬 모델까지 127.0.0.1:3425 로컬 게이트웨이 하나로 모아 어떤 에이전트든 쓰게 하고 할당량이 떨어지면 다음 계정으로 넘기는 yetone/magpie(MIT, 스타 49,882, 오늘 Go 트렌딩 +407, 최신 v0.1.6651 — 기본으로 에이전트 로그인 파일·키체인을 읽고 하루 1회 사용 통계 전송, 이슈 7,131건 열림·PR 불가), 브라우저에서 얼굴·몸 조형, 가닥 단위 머리, 패턴 재봉·천 시뮬레이션, 리깅·GLB/OBJ 수출까지 하는 오픈소스 3D 캐릭터 에디터 azakhary/humanoit(MIT, 스타 1,576, 2026-12-15 공개 후 이틀, 12-17 야간 커밋 — Companion 필수·첫 설정 최대 약 186 MB(제3자 정리 440 MB)·Chrome/Edge, 캐릭터·리그 자산은 MIT 아닌 별도 약관) — 2026-12-18 08:16~08:25 KST에 저장소·라이선스·스타·릴리스·설치·주의점을 직접 확인했다."
tags: ["gemini-skills", "google-gemini", "Gemini API", "Agent Skills", "Claude Code", "Codex", "Cursor", "Antigravity", "Apache-2.0", "magpie", "yetone", "LLM gateway", "구독 풀링", "라우팅", "MIT", "Go", "Humanoit", "azakhary", "3D 캐릭터", "Three.js", "Blender", "의상 시뮬레이션", "헤어 그루밍", "리깅", "GLB", "MCP", "MIT", "오픈소스"]
---

# Gemini는 공식 스킬로 API를 가르치고 · 여러 AI 구독은 한 풀에 묶고 · 3D 캐릭터는 브라우저에서 빚는 세 가지 — gemini-skills · magpie · Humanoit (2026-12-18)

- **무엇을 정리했나**: 2026-12-17~18 GitHub 트렌딩과 X에서 다시 당겨진 것 중, (1) **모델이 모르는 최신 API를 공식 스킬로 채우는 쪽**(google-gemini/gemini-skills), (2) **여러 AI 구독·키를 한 풀에 묶어 아무 에이전트나 쓰게 하는 로컬 게이트웨이 쪽**(yetone/magpie), (3) **브라우저에서 3D 캐릭터를 조형·드레싱·리깅하는 에디터 쪽**(azakhary/humanoit) — 자리가 서로 겹치지 않는 셋을 골랐다.
- **확인 시각**: 2026-12-18 08:16~08:25 (KST) = 2026-12-17 23:16~23:25 (UTC). 스타·포크·열린 이슈·워처·라이선스·생성일·최근 푸시·최근 커밋·릴리스·기여자 수는 이 시각 `gh api`로 직접 읽은 값이고, 트렌딩 항목·스타 증가분은 같은 시각 `github.com/trending`의 전체·TypeScript·Python·Rust·Go·JavaScript 목록에서 읽었다. 기능·설치·주의점은 세 저장소의 README와 `plugin.json`·`SKILL.md`·`docs/`를 직접 열어 확인했다.
- **표기**: **저장소 주장**은 README·문서에 적힌 값, **제3자**는 다른 사람이 써서 남긴 X 게시물·기사·블로그, **직접 확인**은 이 글에서 API·저장소 파일로 확인한 값이다. 평가 수치·성능 수치는 전부 **저장소·Google이 밝힌 값**이며 이 글에서 재현한 것이 아니다.
- **X 검색은 이번 실행에서 정상 동작했다**(`xsearch`, 12-16~12-18 창). X는 후보를 찾는 데만 썼고, 숫자·라이선스는 전부 저장소에서 다시 읽었다. X에서 본 값이 저장소 값과 다르면 저장소 값만 적었다.
- **중복 제외**: 이미 정리한 것은 뺐다 — **openai/plugins**(오늘 전체 1위 +1,238, 12-06 글)·**mattpocock/skills**(+1,341, 12-06·12-07 글)·**shanraisshan/claude-code-best-practice**(+1,270, 12-17 글)·**obra/superpowers**(+576, 12-06 글)·**BitterSecurity/Decepticon**(+1,432, 12-16 글)·**horizon-rust/horizon**(+644, 12-16 글)·**addyosmani/agent-skills**(+229, 12-07 글)·**heygen-com/hyperframes**(+1,633, 12-13부터 다섯 번째 보류)·**mksglu/context-mode**(12-10 글)·**Leonxlnx/taste-skill**(12-17 글 언급)·**aquasecurity/trivy**(+366)·**commaai/openpilot**(+264)·**gofiber**(+388)·**Zaneris/passenger**(+388, 12-17 글에서 뺀 것). 함께 떠 있던 **LearnPrompt/carl-3d-ppt**·**t8y2/dbx**·**openartifactsai/open-artifacts**·**morluto/rea**·**sun168567/cc-desk-tunnel** 등은 확인은 했지만 이번 셋과 자리가 겹치거나 성격이 달라 뺐고, 이유는 6절에 적었다.
- **성격**: 순위나 통계가 아니다. 24~48시간 안에 확인된 것 중 성격이 겹치지 않는 셋을 골라, "무엇을 대체하고, 어떻게 깔고, 어디서 깨지는지"만 적었다.

---

## 1. 한 줄 결론

- 셋은 서로 다른 자리에 놓인다. **gemini-skills는 모델에게 가르치는 자리**(최신 Gemini API·SDK를 스킬 폴더로 붙여 코딩 에이전트가 옛 SDK를 쓰지 않게 함), **magpie는 여러 구독을 쓰는 자리**(Claude·ChatGPT·Copilot·GLM·Kimi 플랜과 키를 로컬 게이트웨이 하나로 묶어 어느 에이전트에서든 쓰고, 할당량이 떨어지면 다음 계정으로 넘김), **Humanoit은 3D 캐릭터를 만드는 자리**(브라우저에서 얼굴·몸 조형, 가닥 머리, 의상 패턴·천 시뮬레이션, 리깅과 GLB/OBJ 수출).
- **라이선스는 셋 다 MIT 또는 Apache-2.0로 깔끔하지만, 자산·구독 쪽 조건이 섞여 있다.** gemini-skills는 **Apache-2.0**(스킬 문서·스크립트). magpie는 **MIT**(앱·게이트웨이 코드, 스폰서 링크·하루 1회 통계는 별도). Humanoit은 **원 코드·문서·피부 텍스처 3장만 MIT**이고 **캐릭터 모델·리그·아트워크·제3자 자산은 MIT 밖**(Unreal Engine 퍼블리셔 약관, SAFE-Hair는 내부 비상업 연구 한정 등)이다.
- **"값을 치르는 자리"가 셋 다 다르다.** gemini-skills는 **읽는 시간과 Gemini API 사용료**(스킬 자체는 무료, API 부르면 과금). magpie는 **내 구독 계정·키와 그 약관**(앱은 무료·약 50 MB, 대신 구독 로그인·키체인을 기본으로 읽음), Humanoit은 **로컬 Companion과 첫 설정 다운로드 약 186 MB 이상 + GPU·CPU**(README 기준 편집기 파일 최대 약 186 MB에 설치 프로그램·누락 도구가 더해지고, 제3자 정리에는 첫 설정 약 440 MB).
- **"오늘 뜬 것"의 근거가 셋 다 다르다.** gemini-skills는 **오늘 GitHub 전체 트렌딩 목록(+242)과 Python 트렌딩 목록**에 직접 보인다. magpie는 **오늘 Go 트렌딩 목록(+407)** 에 보인다. Humanoit은 **GitHub 트렌딩 목록에는 안 보이고**, 2026-12-15 16:09 UTC에 만들어진 지 이틀 된 저장소로 X 게시물 여러 건(12-17 20:59~23:10 UTC)·Codrops 기사(12-16)·유튜브 데모(12-17)로 번진 쪽이다.
- **"오늘 바로 해 볼 수 있는 것"은 gemini-skills**다. `npx skills add google-gemini/gemini-skills --skill gemini-api-dev` 한 줄이면 되고(Claude Code는 `/plugin marketplace add`), Gemini API 키가 이미 있으면 바로 효과를 본다. magpie는 설치(약 50 MB) 뒤 구독 로그인이 필요하고, Humanoit은 Node 22.12+와 Companion 설치, 첫 파일 다운로드를 먼저 지나야 첫 캐릭터가 보인다.
- **유지보수 온도**: gemini-skills는 저장소 생성 2026-02-06이고 12-17 2.15.0 갱신 커밋이 들어왔다. magpie는 2026-09-23 생성에 릴리스가 하루에도 여러 번 올라온다(최신 v0.1.6651, 12-17 19:34 UTC). Humanoit은 12-15 생성 첫 이틀에 커밋이 몰려 있다(최근 커밋 12-17 22:02 UTC). 셋 다 "지금 상태를 그대로 받아 쓴다"는 전제로 봐야 한다.

| | gemini-skills | magpie | Humanoit |
|---|---|---|---|
| 하는 일 | Gemini API·SDK·Live·RAG·영상·3D 월드 스킬 6종 | 여러 AI 구독·키·로컬 모델을 로컬 게이트웨이 하나로 묶어 모든 에이전트에 제공 | 브라우저에서 3D 캐릭터 조형·머리·의상·리깅·수출 |
| 형태 | 에이전트 스킬 저장소(Markdown + 참조 문서) · 플러그인 매니페스트 | Go 데스크톱 앱(메뉴바·창·TUI·웹 UI·CLI) + 로컬 게이트웨이 `127.0.0.1:3425` | 웹 에디터(Three.js) + 로컬 Companion + 로컬 MCP 서버 + 스킬 |
| 스타 (12-18 08:2x) | 5,926 | 49,882 | 1,576 |
| 라이선스 | **Apache-2.0** | **MIT** | **원 코드·문서·피부 텍스처 3장만 MIT** (모델·리그·아트워크 제외) |
| 저장소 생성 | 2026-02-06 | 2026-09-23 | **2026-12-15** |
| 최근 푸시 (UTC) | 2026-12-17 10:10 | 2026-12-17 20:45 | 2026-12-17 22:02 |
| 최신 릴리스 | 없음 (`plugin.json` **2.15.0**) | **v0.1.6651** (12-17 19:34 UTC, 자산 31개 · 별도 `magpie-releases` 저장소) | 없음 (`package.json` 0.1.0) |
| 오늘 트렌딩 | 전체·Python 목록 **+242** | Go 목록 **+407** | 목록엔 없음 · X 게시물 다수(12-17) · Codrops(12-16) |
| 요구 사항 | 코딩 에이전트(Claude Code·Codex·Cursor·Antigravity) · Gemini API 키 | macOS·Windows·Linux(Docker·Termux 포함) · 구독 로그인 또는 API 키 | Chrome/Edge 데스크톱 · Companion 필수 · Node 22.12+ · 첫 설정 약 186 MB+ |
| 한 줄 위험 | Google **공식 지원 제품 아님** 고지 · 모델이 스킬을 안 불러오면 효과 없음 | 기본으로 에이전트 로그인 파일·키체인을 읽고 하루 1회 사용 통계 전송 · 열린 이슈 7,131건 · PR 불가 | 자산 약관이 코드 라이선스와 다름 · 첫 설정 무겁다 · "working architecture preview" |

---

## 2. gemini-skills — Gemini API를 "공식 스킬"로 가르치는 저장소

**저장소**: https://github.com/google-gemini/gemini-skills · **분류**: agent-workflows

### 2-1 무엇인가

- **Gemini API·SDK·모델 상호작용을 다루는 스킬 6종을 모은 Google의 공개 저장소**다. README 첫 문장은 *"A library of skills for the Gemini API, SDK and model interactions."* — 취지는 이렇게 적혀 있다: LLM은 학습 시점에 지식이 고정돼 있어 새 SDK·새 파라미터·새 모델을 모르고, 그 빈칸을 가벼운 **Agent Skills**(SKILL.md 묶음)로 채우겠다는 것.
- **스킬 목록은 여섯이다**(README 표·`skills/` 디렉터리 직접 확인):
  - `gemini-api-dev` — Gemini API(Interactions API·Decisions API) 앱 개발용. 텍스트·멀티턴·스트리밍·함수 호출·구조화 출력, 캘리브레이션 결정(`gemini-decision-2`), 이미지 생성·편집(`gemini-nano-banana-3`), 음악(`lyria-4`), 음성 인식(`gemini-transcribe-1`), TTS·Voice Design·Voice Replication, 관리형 에이전트, Deep Research, 폐기된 모델 가드레일, Python·TypeScript SDK. `SKILL.md`에는 **"이 규칙은 네 학습 데이터를 덮어쓴다"** 는 문단 아래 현재 모델 목록(예: `gemini-4-carbon`·`gemini-4-neon`·`gemini-4-hydrogen`·`gemini-3.5-flash-lite`), 현재 SDK(`google-genai` ≥ 3.8.0, `@google/genai` ≥ 3.8.0), `v1beta`가 필요한 기능 목록, `google-generativeai`·`@google/generative-ai`는 폐기됐다는 경고가 들어 있다(직접 확인).
  - `gemini-api-cli` — 셸에서 `gemini-api` CLI로 텍스트·이미지·TTS·음악·영상 생성, 파일·YouTube 분석, 전사, Deep Research, Antigravity 샌드박스, `--jq`/`--body` 스크립트.
  - `gemini-embeddings-rag` — `gemini-embedding-2`·`gemini-embedding-001`, 검색 설계, 벡터 스토어, File Search 스토어, 메타데이터 필터, 인용.
  - `gemini-live-api-dev` — 실시간 양방향 오디오·영상 스트리밍(Gemini Live 1·Live Duplex 1, Live Interactions API의 WebRTC·WebSocket), 임시 인증 토큰, VAD, 재연결, 라이브 번역·전사.
  - `gemini-omni-flash-api` — `gemini-omni-1.2-flash` 영상 생성·편집, 첫/끝 프레임 전환, 영상 연장.
  - `genie-4-live-world` — Genie 4(`models/genie-4`)로 실시간 인터랙티브 3D/영상 월드 생성·시뮬레이션 앱을 만드는 스킬(WebRTC·WebSocket, `world_setup`, 키보드 `user_action` 제어).
- **에이전트별 플러그인 매니페스트가 같이 들어 있다**(직접 확인): 루트 `plugin.json`(name `gemini-skills`, version **2.15.0**, author Google, license Apache-2.0), `.claude-plugin/marketplace.json`·`plugin.json`, `.codex-plugin/plugin.json`, `.cursor-plugin/plugin.json`, `.agents/plugins`. README는 Antigravity에는 **기본 번들**로 들어 있다고 적는다.
- **README에 옮겨진 주의**: `vertex-ai-api-dev` 스킬은 `google/skills` 저장소의 `skills/cloud/gemini-api`로 이동했다. 저장소 맨 아래 고지는 *"This is not an officially supported Google product. This project is not eligible for the Google Open Source Software Vulnerability Rewards Program."* — **Google이 만들었지만 공식 지원 제품이 아니고 버그바운티 대상도 아니다**고 스스로 밝힌다.

### 2-2 규모·상태 (직접 확인)

| 항목 | 값 |
|---|---|
| 스타 / 포크 / 열린 이슈 / 워처 | 5,926 / 641 / **21** / 62 |
| 라이선스 | **Apache-2.0** |
| 기여자 수 | **20명** (`contributors` API) |
| 주 언어 / 저장소 크기 | Python · `size` 534 KB (매우 가벼움) |
| 저장소 생성 | 2026-02-06 04:17 UTC |
| 최근 푸시 | 2026-12-17 10:10 UTC — `Merge pull request #119 from google-gemini/fix/embeddings-rag-yaml` |
| 최근 커밋 (앞 5건) | 12-17 10:10 PR #119 머지 · 10:01 `fix(gemini-embeddings-rag): quote YAML frontmatter description` · 09:58 PR #109 머지 · 09:44 `fix(gemini-embeddings-rag): narrow TS content type and clarify 001 normalization` · 09:43 `feat(gemini-embeddings-rag)` 머지 중 **2.15.0 범프** |
| 릴리스 | GitHub Releases 없음 (`plugin.json`·marketplace 2.15.0만) |
| 오늘 트렌딩 | 전체 목록·Python 목록에 **+242** (08:2x KST 목록) |

- **2.15.0 갱신이 오늘 트렌딩의 방아쇠로 보인다.** 12-17 오전(UTC)에 `gemini-embeddings-rag` 스킬 추가·수정 PR(#109·#119)이 연달아 들어와 2.15.0을 찍었고, 같은 날 22:40~23:14 UTC X에 소개 게시물 3건이 붙었다 — @GitHubGPT(5907★·포크 640으로 표기), @yaro360(전체 5위 +242로 소개), @KOF97AI(2.15.0·Apache-2.0·스킬 6종·87%/96% 요약). 우리가 직접 읽은 값은 스타 5,926·포크 641로 X와 맞는다.
- **저장소 자체는 10개월 됐다**(2026-02-06 생성). 새로 생긴 것이 아니라 "2.15.0으로 갱신되며 오늘 다시 올라온" 쪽이다.
- **제3자 집계**: skills.sh 페이지는 "8 skills, 66.7K total installs"(`gemini-api-dev` 32.0K, `gemini-live-api-dev` 12.8K, `gemini-interactions-api` 12.3K, `gemini-api-cli` 4.2K 등), skill-sets.md는 "Installs 50k+, Trending 1"로 적는다(검색 스니펫 기준 — 직접 API로 재지는 않았다).

### 2-3 설치

```sh
# Vercel skills CLI — 목록 보기 / 한 개만 깔기
npx skills add google-gemini/gemini-skills --list
npx skills add google-gemini/gemini-skills --skill gemini-api-dev

# Context7 skills CLI
npx ctx7 skills install /google-gemini/gemini-skills
npx ctx7 skills install /google-gemini/gemini-skills gemini-api-dev

# Claude Code — 플러그인 마켓으로 등록 후 설치
/plugin marketplace add google-gemini/gemini-skills
/plugin install gemini-skills@gemini-skills

# OpenAI Codex — 마켓 소스 추가 후 설치
codex plugin marketplace add https://github.com/google-gemini/gemini-skills
codex plugin add gemini-skills@gemini-skills

# Cursor
/add-plugin google-gemini/gemini-skills

# Antigravity — 번들로 들어 있거나 직접 설치
agy plugin install https://github.com/google-gemini/gemini-skills
```

- Google AI Studio 문서(`aistudio.google.com/docs/coding-agents.md`)가 Gemini API MCP와 스킬을 함께 세팅하는 방법을 안내한다고 README가 링크한다. 스킬은 시작 시 YAML 프론트매터(`name`·`description`)만 읽고, 관련 질문이 나오면 `SKILL.md` 전문을 불러오며, 세부 파라미터·예제는 `references/` 문서나 `aistudio.google.com/docs` 라이브 문서를 읽는다(AI Studio 가이드의 3단계 설명).

### 2-4 왜 쓸 만한가

- **"모른다"는 실패 유형을 정면으로 겨눈다.** 코딩 에이전트는 학습 시점의 SDK로 코드를 쓰기 쉽다. `gemini-api-dev`의 `SKILL.md`는 현재 모델·SDK 버전·`v1beta` 함정·폐기 SDK를 첫 화면에 표로 박아 두고, `references/migration.md`에 옛 `google-generativeai`/`generate_content`에서 Interactions API로 넘어가는 체크리스트와 diff가 있다. 새 프로젝트든 오래된 코드 마이그레이션이든 바로 걸리게 된다.
- **Claude Code·Codex·Cursor·Antigravity를 모두 커버한다.** 플러그인 매니페스트와 `npx skills add`·`ctx7`·`agy` 설치 경로를 다 갖췄다. Claude Code나 Codex에서 Gemini API를 부르는 스크립트를 쓸 때 "이 모델 이름이 아직 있나?"를 묻지 않아도 되게 만드는 쪽이다.
- **Gemini를 안 써도 참고가 된다.** "SDK 메인테이너가 자기 API를 에이전트 스킬로 내보내는 방식"의 공식 본보기다. 앞서 정리한 리버스 프롬프팅(12-07)·claude-code-best-practice(12-17)·스킬 모음 저장소(12-06·12-07)와 같은 줄에 놓고 내 라이브러리·사내 API용 스킬을 만들 때 템플릿으로 볼 수 있다.
- **스킬 6종 중 4종이 참조 문서나 스크립트를 동반한다**(직접 확인: `skills/` 아래 각 폴더 내용). `gemini-api-dev`·`gemini-embeddings-rag`·`gemini-live-api-dev`는 `references/`를, `gemini-omni-flash-api`는 `scripts/`를 갖고, `gemini-api-cli`·`genie-4-live-world`는 `SKILL.md` 하나다. 단순 규칙 나열을 넘어 실행·조회에 쓸 세부 자료가 붙어 있다는 뜻이다.
- **Genie 4·Omni Flash 스킬은 3D/영상 쪽에도 닿는다.** 실시간 인터랙티브 3D/영상 월드(`genie-4-live-world`), 영상 생성·편집(`gemini-omni-flash-api`)은 3D·게임·콘텐츠 실험을 하는 사람에게 지금 시점의 API 사용법을 알려 주는 드문 문서다.

### 2-5 주의점

- **Google "공식 지원 제품"이 아니다.** README 말미에 명시돼 있다 — Google이 관리하지만 정식 지원 제품이 아니고, Google OSS 취약점 포상금 프로그램 대상도 아니다. 프로덕션 의존 전에 이 문구를 알고 있어야 한다.
- **평가 수치는 Google 자체 측정이고, 무엇을 쟀는지가 좁다.** README의 **87%(Gemini 3 Flash)·96%(Gemini 3.1 Pro)** 는 Google 개발자 블로그(2026-03-25, Philipp Schmid·Mark McDonald)의 자체 하네스 결과를 인용한 것이다. 블로그에 따르면 **117개 프롬프트**로 Python/TypeScript 코드를 생성해 측정했고, **구 SDK를 쓰면 실패**로 처리했다. 스킬 없는 기준선은 Gemini 3.0 Pro·Flash 6.8%, 3.1 Pro 28%로 낮았고, 2.5 계열은 "훨씬 못 미치는" 개선만 있었다. 가장 낮은 카테고리는 SDK Usage 95%였고, 실패 중에는 Gemini 2.0 모델을 명시적으로 요청한 프롬프트도 있었다. 즉 **"새 SDK를 모르는 문제"를 줄인 수치**이지 코딩 능력 일반이 96%라는 뜻은 아니다.
- **스킬은 에이전트가 불러 줘야 효과가 있다.** 블로그도 Vercel의 `AGENTS.md` 연구(지시를 항상 프롬프트에 넣으면 스킬보다 나을 수 있다는 결과)와 문서 MCP 서버 탐색을 언급한다. 스킬을 깔아도 에이전트가 호출을 건너뛰면 옛 SDK가 나올 수 있다.
- **저장소는 가볍지만(534 KB) 스킬 내용이 자주 바뀐다.** 최신 커밋이 12-17에 2.15.0 범프와 embeddings-rag 수정으로 몰려 있다. 모델명·가격·`v1beta` 기능은 API 자체가 바뀌면 낡는다 — `plugin.json`·릴리스 태그가 없어 설치 후 버전 확인은 커밋을 봐야 한다.
- **`vertex-ai-api-dev`는 이 저장소에 없다.** `google/skills`의 `skills/cloud/gemini-api`로 옮겨졌고, Vertex AI 관련 자료를 찾으면 다른 저장소로 가야 한다.
- **열린 이슈 21건·기여자 20명.** 활발하지만 큰 커뮤니티 저장소는 아니다. Gemini API 유료 쪽(예: `lyria-4`·`gemini-nano-banana-3`·Genie 4 상태 등)은 스킬에 적힌 모델·요금 안내를 실제 API 문서와 다시 대조하는 게 안전하다.

---

## 3. magpie — 여러 AI 구독 플랜을 한 풀에 묶어 어떤 에이전트든 쓰게 하는 로컬 게이트웨이

**저장소**: https://github.com/yetone/magpie · **사이트**: https://usemagpie.ai · **릴리스**: https://github.com/yetone/magpie-releases · **만든 사람**: yetone (GitHub `yetone` — `alma-releases`·`magpie-releases`·`cumora` 등을 둔 계정)

### 3-1 무엇인가

- **내가 돈 내는 모든 AI 플랜을 하나의 풀에 넣고, 어떤 에이전트든 그 안의 모델을 쓰게 만드는 데스크톱 앱 + 로컬 LLM 게이트웨이**다. README 첫 문장이 *"All your plans, one pool. Any agent."* — 예시가 그대로 카피라이트다: **"Claude Code on your ChatGPT Pro. Codex on your Claude Max. Claude Desktop on your GLM Coding Plan."** 한 구독이 한 에이전트에 묶여 있던 것을 풀고, 한도가 떨어지면 다음 계정·다음 플랜이 이어받아 에이전트는 오류를 보지 못한다는 것.
- **구조는 로컬 게이트웨이 하나다.** `127.0.0.1:3425`에서 **OpenAI Chat Completions, OpenAI Responses, Anthropic Messages, Google Gemini** 네 API를 말하고, 서로 번역한다(스트리밍·도구 호출·추론 포함). Codex는 Responses만, Claude Code는 Messages만 말하는데, 각자 다른 벤더 모델을 쓸 수 있는 이유다. `OPENAI_BASE_URL`·`ANTHROPIC_BASE_URL`·`GOOGLE_GEMINI_BASE_URL`을 이 주소로 돌리면 base URL을 받는 어떤 클라이언트든 붙는다(README·llms.txt 직접 확인).
- **풀에 들어가는 것**(README "Is magpie for you?"·"Subscriptions"·"Providers"):
  - **구독 로그인**: Claude(로컬 `claude` 바이너리를 몰고 도구를 MCP로 브리지), Codex/ChatGPT(플랜 모델을 다른 에이전트에서), GitHub Copilot, Gemini(Code Assist), Antigravity(`agy` CLI 경유), Grok(SuperGrok), npm의 OpenCode auth 플러그인·pi 패키지.
  - **키로 파는 코딩 플랜**: GLM, Kimi Code, Volcengine, Bailian, StepFun 등과 종량제 키.
  - **프리셋 목록**: Anthropic·OpenAI·Google Gemini·Vertex AI·Bedrock·DeepSeek·Kimi·Zhipu GLM·MiniMax·Qwen·Baidu·Tencent Cloud·Volcengine·Mistral·Groq·xAI·OpenRouter·Ollama·LM Studio 등과 임의의 OpenAI/Anthropic 호환 URL.
- **라우팅 그룹**: 여러 모델·계정을 한 이름(`group/daily-coding`)으로 묶고 요청마다 고른다 — `smart`(할당량 남은 구독 중 곧 갱신되는 쪽), `order`(순서대로), `rotate`(턴마다), `usage`(덜 쓴 쪽), `pace`(주간 남은 양 대비 시간당). 대화는 답한 계정에 유지하고, **intent routing**은 작은 모델이 새 턴마다 테스트는 강한 모델로·간단 질문은 싼 모델로 보내게 한다. **Daily warm-up**은 Claude·ChatGPT 계정의 5시간 창을 원하는 시각에 시작해 준다(README).
- **프라이버시 마스킹**: **기본은 꺼져 있고** 켜면 API 키·개인키·토큰·이메일·카드·신분 번호(체크섬이 맞는 것)를 내 컴퓨터에서 `{{API_KEY_…}}` 같은 자리표시자로 바꿔 보내고 응답에서 되돌린다. 스트리밍 텍스트·도구 호출 인자까지. 원하면 로컬 모델(약 1.6 GB, CPU)로 이름·주소·비밀번호까지 찾는다. 값은 메모리에만 두고 디스크에 쓰지 않는다. 켜 놓고 마스킹이 실패하면 요청을 503으로 막는다(README).
- **그 밖에**: Library(지시·MCP 서버·스킬·서브에이전트를 한 번 써서 각 에이전트 파일로 씀), MCP 웹 검색(어느 모델에든 `web_search`·`web_fetch`), 이미지·영상 도구, **Remote magpie**(노트북이 데스크톱의 프로바이더·계정·그룹을 씀), 로컬 네트워크 공유(게이트웨이 키별 일·주·월 토큰·비용 한도), Docker(`ghcr.io/yetone/magpie`), 사용량·비용·세션·맥락 페이지, Sync(WebDAV·S3·암호화 GitHub 백업), 에이전트 버전 확인·업데이트, WSL.
- **지원 에이전트가 매우 많다**: Claude Code·Claude Desktop·Codex·Gemini CLI·Antigravity CLI·OpenCode·Cursor CLI·Copilot CLI·Zed·VS Code Chat·JetBrains·Goose·Cline·Qwen Code·Kimi Code·Droid·AionUi·Cherry Studio 등 README 표에 수십~백 개 이름이 나열돼 있고, 설치된 것만 보여 준다.

### 3-2 규모·상태 (직접 확인)

| 항목 | 값 |
|---|---|
| 스타 / 포크 / 열린 이슈 / 워처 | **49,882** / 4,697 / **7,131** / 61 |
| 이슈 · PR | 저장소 API `open_issues_count` **7,131** · 검색 API로는 열린 이슈 7,120·닫힌 이슈 2,837, PR 570건 |
| 라이선스 | **MIT** |
| 기여자 수 | API 100명 페이지 상한(100명 이상) |
| 주 언어 / 저장소 크기 | Go · `size` 578,092 KB — 약 **578 MB** |
| 저장소 생성 | 2026-09-23 16:22 UTC (약 3개월) |
| 최근 푸시 / 최근 커밋 | 2026-12-17 20:45 UTC / 18:55 UTC `gui: a pick puts away pages in use that it leaves out` |
| 최근 커밋 (앞 5건) | 18:55 GUI · 12:33 사이드바 그룹 이름 · 03:47 Library 스킬 접기 정리·라우터 필터 · 03:05 게이트웨이 SSE 헤더 · 02:42 GUI 애니메이션 취소 — 모두 12-17 |
| 릴리스 | **v0.1.6651** (2026-12-17 19:34 UTC, 자산 **31개**) — `yetone/magpie-releases` 저장소(스타 463)에서 배포 |
| 오늘 트렌딩 | Go 목록에 **+407** (08:2x KST 목록) |

- **하루가 다르게 릴리스가 나온다.** 버전 번호가 `v0.1.6651`인 것에서 보듯 커밋·배포가 매우 잦고, 최신 릴리스가 이 글을 쓰기 몇 시간 전(12-17 19:34 UTC)에 올라왔다. 릴리스 저장소는 따로 두고 본 저장소는 코드·이슈용이다.
- **이슈 7,131건 열림 vs 2,837건 닫힘.** 열린 이슈가 압도적으로 많다. 다만 X에서 `@magpie_router`라는 계정이 공개 요청·피드백에 중국어로 답하는 모습이 보이고(12-17 10:27~12:52 UTC 게시물 여러 건), 이슈 트래커를 질문·요청·회귀 보고에 넓게 쓰는 운영으로 보인다. **버그 7천 건으로 단정할 수 없으나, 보고가 그만큼 많이 쌓여 있다는 사실 자체는 알아야 한다.**
- **직접 확인한 최근 이슈 예**: X @fly3nn(12-17 13:08 UTC)이 인용한 #10308·#9899(내장 카탈로그가 0.172.0에 머묾), #10187(`tool_mode: "code_mode_only"` 미전달로 tool_search 반복) 등 — 최신 모델 대응이 빠르지만 그만큼 이슈도 빠르게 생긴다. 이 이슈들의 현재 상태는 직접 열어 확인하지 않았다.

### 3-3 설치와 첫 설정

```sh
# 1) 설치 — 웹사이트(usemagpie.ai)에서 내려받거나, 스크립트(설치 스크립트를 셸에 파이프)
curl -fsSL https://usemagpie.ai/install.sh | sh

# 2) 또는 Go / Docker / Nix
go install github.com/yetone/magpie@latest
docker run ghcr.io/yetone/magpie          # 서버·NAS에서 웹 UI로 관리
nix profile install github:yetone/magpie-releases

# 3) CLI로 프로바이더 추가·모델 고르기
magpie provider add deepseek sk-…          # 프리셋은 키만 넣으면 됨
magpie claude deepseek/deepseek-v4-pro     # Claude Code를 DeepSeek 모델로
magpie codex moonshot/kimi-k2.5            # Codex를 Kimi 모델로
magpie group add "Opus anywhere" models=claude/claude-opus-5-5,copilot/claude-opus-5.5 routing=smart
magpie claude group/opus-anywhere          # 구독 사이 페일오버
magpie quota                               # 플랜마다 남은 양
magpie save work && magpie use work        # 프로필
```

- 설치 후 **Providers → Add provider**에서 프리셋을 고르고 키를 붙이거나 구독으로 로그인하고, **Agents** 페이지에서 에이전트별 모델을 고르면 새 세션부터 그 모델로 돈다. 에이전트 설정 파일은 원자적으로 다시 쓰고 주석·순서·서식은 보존한다(README).
- macOS 앱은 약 **50 MB**에 시스템 WebView를 쓴다(Electron 없음). Mac 빌드는 서명·공증되고, 릴리스 파일마다 GitHub Actions 빌드 증명(`gh attestation verify <file> -R yetone/magpie-releases`)이 붙는다. 제거 스크립트는 `install.sh … --uninstall`이고, 에이전트 설정을 원래대로 되돌린 뒤 설치한 것을 지운다(설정 `~/.config/magpie`는 `--purge`를 붙여야 지워짐).
- 사이트 `usemagpie.ai`와 `install.sh`는 200 응답을 확인했다.

### 3-4 왜 쓸 만한가

- **"플랜은 샀는데 그 에이전트에서만 쓴다"는 낭비를 없앤다.** Claude 구독만 있는데 Codex를 쓰고 싶거나, ChatGPT Plus·Copilot 좌석·GLM 코딩 플랜이 섞여 있는 사람이 각 에이전트 설정 파일을 손으로 고치지 않아도 되게 만든다. README의 자기 기준도 분명하다 — **"에이전트 하나를 벤더 플랜 그대로 하나만 쓴다면 필요 없다."**
- **할당량 한도가 걸려도 멈추지 않게 만든다.** 라우팅 그룹의 `smart`/`pace`/`order`/`rotate`/`usage`와 다중 계정 페일오버, 할당량 창 갱신 시각에 맞춘 warm-up은 한 계정의 5시간·주간 한도에 부딪혀 작업이 끊기는 문제를 직접 겨눈다. Codex·Claude Code를 오래 돌리는 사람에게 실질적인 차이다.
- **로컬 게이트웨이가 API 번역기라 다른 도구에도 재사용된다.** Codex는 Responses만, Claude Code는 Messages만 말해 다른 벤더 모델을 쓰기 어려운데, magpie가 네 API 사이를 번역한다(스트리밍·도구 호출·추론 포함). base URL 설정이 있는 스크립트·앱이면 무엇이든 붙는다.
- **시크릿 마스킹은 사내 코드·`.env`를 에이전트가 읽는 상황에 맞다.** 기본은 꺼져 있지만 켜면 키·토큰·이메일·카드·신분 번호가 벤더에 나가기 전에 자리표시자로 바뀌고 응답·도구 호출 인자에서 되돌아온다 — 12-06 원격 서버 글·보안 글에서 다룬 "에이전트에 비밀을 먹이지 않기"와 같은 문제의식이다. 마스킹 내역을 Insights에서 요청별로 볼 수 있다.
- **MIT·Go 단일 바이너리 계열이라 셀프호스팅이 가능하다.** Docker 이미지·TUI·CLI·웹 UI를 함께 제공하고 `ghcr.io/yetone/magpie`로 서버·NAS에 올려 Remote magpie로 노트북에서 쓸 수 있다. mac은 Electron 없이 약 50 MB로 가볍다.
- **에이전트별 설정을 한 번에 관리하는 Library**와 MCP 웹 검색·이미지 도구까지 "여러 에이전트를 돌려 쓰는 사람의 공통 설정면"으로 묶어 두었다는 게 다른 라우터와의 차이다.

### 3-5 주의점

- **기본으로 에이전트 로그인 파일과 키체인을 읽는다.** README가 직접 밝힌다: Claude Code·Codex의 로그인 파일, Keychain을 읽어 구독 계정을 찾는다. 원치 않으면 **Settings → Privacy → Subscription accounts**를 끄거나 `magpie accounts discovery off`, 한 번만 피하려면 `MAGPIE_NO_ACCOUNTS=1`(키체인만 피하려면 `MAGPIE_NO_KEYCHAIN=1`). 명시적으로 끄기 전까지 켜져 있는 기본값이라는 점을 먼저 알아야 한다.
- **하루에 한 번 사용 통계를 보낸다.** README에 따르면 릴리스된 magpie는 하루 1회 무작위 id·버전·OS·쓰는 에이전트·프로바이더·모델(직접 추가한 건 `custom`), 설치한 플러그인·MCP 서버·공유 라우팅 그룹 id, 제휴 파트너 노출·클릭 횟수를 `usemagpie.ai`로 보낸다(이름·URL·계정·키·프롬프트·사용량은 안 보낸다고 적는다). **Settings → Privacy** 또는 `DO_NOT_TRACK=1`로 끌 수 있다. 파트너 링크는 `usemagpie.ai/go/…`를 거쳐 클릭이 집계되고, README에는 Kimi 후원과 WandAPI·AIGoCode·ModelGo·x6.ai·ccodes 스폰서 로고가 있다.
- **구독을 다른 벤더의 에이전트에서 쓰는 것이 각 벤더 약관에 걸리는지는 이 글에서 확인하지 않았다.** README는 "Claude Code on your ChatGPT Pro"처럼 쓰라고 안내하지만, 각 구독의 이용약관이 그런 사용을 허용하는지·계정 위험이 있는지는 각자 확인해야 한다. 회사 계정·업무용 구독에 붙이는 건 특히 먼저 약관을 봐야 한다.
- **저장소가 약 578 MB이고 이슈가 7천 건 넘게 열려 있다.** 앱 자체는 약 50 MB로 가볍지만 소스 저장소 크기는 크다. `v0.1.6651`처럼 0.x이고 릴리스가 하루에도 여러 번 나오니, "지금 받아 쓴다"는 전제로 보고 한 번에 고정한 버전을 쓰는 게 낫다.
- **PR을 받지 않는다.** README는 *"This repository doesn't take pull requests. Only maintainers can open them"* 라고 밝히고, 피드백은 Discord로 받는다(in-house 기능·수정 요청과 회귀 보고가 Discord·이슈에 몰린다). 회사 코드에 손을 대야 하면 유지보수가 막혀 있다는 점을 감안해야 한다.
- **`curl … | sh` 설치 스크립트**다. Mac은 서명·공증과 빌드 증명이 붙지만 설치 스크립트를 읽고 돌리는 습관이 필요하고, `go install`·Docker·사이트 다운로드 등 다른 길도 있다.
- **벤더 공식 도구가 아니다.** 플랜을 우회·풀링하는 구조상 각 프로바이더의 ToS·계정 정지·할당량 정책 변동에 영향을 받을 수 있다. 마스킹도 "켜 놓으면" 효과이고 기본은 꺼져 있다.

---

## 4. Humanoit — 브라우저에서 3D 캐릭터를 빚고 옷 입히고 리깅해 내보내는 에디터

**저장소**: https://github.com/azakhary/humanoit · **에디터**: https://humanoit.dev/ · **만든 사람**: Avetis Zakharyan (@azakhary) · **데모 영상**: 유튜브 1:16 (2026-12-17)

### 4-1 무엇인가

- **브라우저 안에서 3D 캐릭터의 몸·얼굴·머리·의상을 한 프로젝트로 만들고, 움직이고, GLB/OBJ로 내보내는 오픈소스 에디터**다. README는 스스로를 이렇게 설명한다: *"Think of the body and face controls in MetaHuman Creator, the strand grooming tools in Ornatrix and the pattern-based clothing design in Marvelous Designer. Humanoit brings these workflows together in one open-source 3D editor."*
- **주요 작업 네 가지**(README·`docs/editor.md`·Codrops 정리):
  - **몸·얼굴 조형** — 키를 고정하고 다른 치수를 바꾸면 몸이 따라 피팅된다(`Body → Params`, `F`로 프레이밍, `Alt`+드래그 회전). `Face → Sculpt`에서 랜드마크 마커를 켜고 코끝 등을 끌어 조형하고, `Shift`+드래그로 깊이를 바꾸며, `Expression → Smile`로 결과를 확인한다.
  - **가닥 단위 머리 그루밍** — `Hair → Hairstyle`에서 헤어스타일을 고르고, `Edit hairstyle → Edit`에서 `Strands → Tint`로 빗질·자르기·부분 염색(틴트 브러시로 한 가닥씩).
  - **의상 패턴·재봉·천 시뮬레이션** — `Clothing → Library`에서 스웨터·주름 스커트 등을 넣고, `Outfit → Pattern`에서 2D 패널을 고치고, 패널을 꿰매 천이 몸에 흐르는 모양을 시뮬레이션한다. `Material → Dye`로 색을 바꾼다.
  - **애니메이션·리깅·수출** — `Animation → Library`에서 `Idle` 클립을 재생하고 `Keep this frame`으로 포즈를 프로젝트에 저장. `Pose → Rigging`에서 리그를 만들고(`Portable · 4 weights`는 표준 Three.js 재생용), `Export`에서 결과를 꺼낸다.
- **내보내기 형식**(README 표): 편집 가능한 프로젝트 `.humanoit`, 현재 포즈·의상이 입혀진 **리그 모델 GLB**, 클립을 고른 **애니메이션 리그 GLB**, 포즈된 **OBJ**, 치수 **CSV**, 뷰포트 **PNG**, 얼굴·몸 **머티리얼 맵 PNG**.
- **에이전트 연동이 들어 있다**: 로컬 **MCP 서버**(`mcp/server.mjs`, stdio)와 **스킬**(`skills/humanoit-clothing/SKILL.md`, `mcp/SKILL.md`). `Settings → Integrations → AI assistant (MCP)`에서 `Enable MCP`를 누르면 탭이 **5분짜리 짝맞춤 코드**를 만들고, 로컬 AI 클라이언트가 `humanoit_pair`를 불러 루프백(기본 포트 5867, 바쁘면 15867·25867)으로 붙는다. 문서 도구 표에는 `humanoit_pair`·`humanoit_inspect`·`humanoit_open_panel`·`humanoit_set_hair_color`·`humanoit_set_garment_color` 다섯이 있고, 편집 제어를 허용하면 컨트롤 읽기·쓰기(`humanoit_list_controls`·`humanoit_set_controls`)와 뷰포트 캡처(`humanoit_capture`, 트립틱 등)·치수 측정(`humanoit_measurements`)으로 얼굴·몸을 조정하는 흐름이 적혀 있다. **세션은 매번 검사 전용(inspect only)으로 시작**하고 "Allow editor control"을 따로 켜야 편집이 된다.
- **요구 사항**: 데스크톱 **Chrome 또는 Edge**, **Humanoit Companion**(같은 컴퓨터에서 도는 별도 프로그램 — 캐릭터 파일을 준비하고 천 시뮬레이션 같은 선택 도구를 돌림)이 **첫 캐릭터부터 필수**다. 저장소에서 직접 돌리려면 **Node.js 22.12+** 로 `npm ci && npm run dev` → `localhost:5848/editor`. 첫 설정은 **최대 약 186 MB의 편집기 파일 + 설치 프로그램·누락 도구**를 내려받는다(README). **AI 계정은 필요 없다.**
- **공개 경위**: 저장소 생성이 **2026-12-15 16:09 UTC**. 만든 사람 @azakhary가 12-16~17에 X·Codrops·유튜브로 "MIT로 전면 오픈소스로 공개했다"고 알렸고(YouTube 설명: *"Made with GPT 6.3 Astra, Three.js and Nvidia NeDO simulations on Apple silicon"*), 12-17 밤(UTC) X 게시물이 여러 건 돌았다. 문서상 상태는 스스로 **"working architecture preview"** 라고 적어 두었다.

### 4-2 규모·상태 (직접 확인)

| 항목 | 값 |
|---|---|
| 스타 / 포크 / 열린 이슈 / 워처 | **1,576** / 216 / **5** / 11 |
| 라이선스 | 저장소 API **MIT** — 단 원 코드·문서·피부 텍스처 3장만(4-5절) |
| 기여자 수 | 6명 (API) |
| 주 언어 / 저장소 크기 | JavaScript · `size` 15,592 KB — 약 15.6 MB |
| 저장소 생성 | **2026-12-15 16:09 UTC** (이틀 차) |
| 최근 푸시 / 최근 커밋 | 2026-12-17 22:02 UTC / 22:02 `Offer a Companion update when face or rig setup rejects the package revision` |
| 최근 커밋 (앞 5건) | 12-17 22:02 Companion 업데이트 안내 · 20:43 README를 눈 움직임 데모 영상으로 교체 · 17:36 PR #1(`codex/studio-feedback`) 머지 · 17:31 export·패키지·프로젝트 변경 조율 · 17:00 패키지 워커 업그레이드 |
| 릴리스 | GitHub Releases 없음 (`package.json` `humanoit-editor` 0.1.0) |
| 홈페이지 | https://humanoit.dev/ — HTTP 200 |
| 오늘 트렌딩 | GitHub 트렌딩 목록엔 없음 · **X 게시물 다수(12-17 20:59~23:10 UTC)** · Codrops(12-16) · 유튜브 데모(12-17 20:40 UTC) |

- **이틀에 스타 1,576·포크 216.** 스타가 하루 만에 1,300을 넘겼다는 X 게시물(@Ethanverse6 12-17 23:10 UTC, "两天前才建仓，已经 1300 多星")과 지금 값이 맞는다. 제3자 집계 @its_automated(20:59 UTC)는 *"entered Trending at #3 with 445K views and 9.9K saves on X"* 라고 적는다 — 이 순위·조회수는 X 측정의 자기 보고이지 이 글이 확인한 값이 아니다.
- **X 반응은 "거의 즉시 써 보기"로 붙는다**: @thestartpod(21:15 UTC, "MIT로 전면 오픈소스, 브라우저에서 인체 조형·천 시뮬레이션·머리·음성→얼굴 애니·에이전트 MCP"), @cutetoxicguy(22:00 UTC, 스레드로 얼굴 랜드마크·표현 조정 설명), @Catnologix(21:32 UTC, 후드를 끌면 천이 늘었다 돌아온다고), @deep2hole(21:34 UTC, "Companion 필수·Node 22.12+·첫 설정 최대 약 440 MB"라고 README를 요약).
- **제3자 보도**: Codrops(2026-12-16 16:48 UTC)가 "Humanoit: A 3D character editor in the browser for faces, hair and clothing"으로 소개했고, 첫 설정 다운로드를 "최대 약 440 MB"로 적었다(README의 "186 MB + 설치 프로그램·누락 도구"와 표현 차이가 있다 — 4-5절 참고).

### 4-3 설치와 첫 캐릭터

```sh
# 저장소에서 직접 (Node.js 22.12+)
git clone https://github.com/azakhary/humanoit.git
cd humanoit
npm ci
npm run dev
# → http://localhost:5848/editor (데스크톱 Chrome/Edge)
```

- 또는 홈페이지 https://humanoit.dev/에서 열고, 시작 창의 **Show command**(또는 **Copy AI instructions** — 명령을 실행할 수 있는 로컬 어시스턴트에게 맡기는 안내)로 **Companion**을 터미널·PowerShell에서 띄워 둔 뒤 **Connect → Allow connection → Download**.
- README의 첫 캐릭터 순서: `Petite` 프로젝트 → `Body → Params`에서 키 고정 후 다른 치수 조정 → `F` 프레이밍, `Alt`+드래그 회전 → `Face → Sculpt`에서 `Markers`를 켜고 코끝을 끌며 `Shift`+드래그로 깊이 → `Expression → Smile`로 확인 → `Hair → Hairstyle → Shadow Blonde · Layered Waves` → `Edit hairstyle → Edit → Strands → Tint`로 색 강조 → `Clothing → Library`에서 `Foldover sweater`·`Knife-pleated skirt` → `Outfit → Pattern` 패널 편집 → `Animation → Library → Idle` 재생.
- **Companion 없이는 캐릭터가 뜨지 않는다**(첫 캐릭터도). Companion은 캐릭터 파일을 검증·준비하고 천 베이크·음성 모델 같은 선택 도구를 돌린다. 자동 설정 대상은 macOS 14+ (Apple silicon·Intel), Windows 10+ x64, Linux x64(glibc 2.27+)다.

### 4-4 왜 쓸 만한가

- **"캐릭터 한 명을 한 프로젝트로, 브라우저 탭 하나에서" 만든다.** 얼굴 조형·가닥 머리·옷 패턴·천 시뮬레이션·포즈·리깅·수출이 한 프로젝트에 있고, 몸 치수를 바꾸면 같은 머리·의상과의 피팅을 다시 본다. 무료 오픈소스에서 MetaHuman/Ornatrix/Marvelous Designer의 작업을 한 화면에 묶은 건 드물다. 3D·게임·1인 개발 쪽에서 캐릭터 제작 파이프라인을 새로 세울 때 기준점이 된다.
- **수출이 Three.js·게임 엔진용으로 바로 맞춰져 있다.** `Rig Portable · 4 weights`는 표준 Three.js 재생용이고, 애니메이션 리그 GLB·OBJ·머티리얼 맵·치수 CSV까지 나온다. 서버·웹에 3D 캐릭터를 올리는 쪽(온보딩·미니앱·차 캐릭터 등)에 맞는 형식이다. 12-15의 blender-skills(에셋 제작 규칙)·12-17의 Physika(물리 베이크)·무드모드 디자인 글과 자리가 다르다.
- **에이전트가 에디터를 다루게 하는 MCP가 옵트인·세션 단위로 설계돼 있다.** 5분 짝맞춤 코드, Origin/Host/경로 검사, 노출 직전 HMAC, 세션마다 검사 전용으로 시작하고 "Allow editor control"을 따로 켜야 편집·캡처가 된다. 동적 연결이 필요 없고 로컬 stdio MCP로 돌아간다. "에이전트에게 3D 편집을 시키되 권한은 좁게"라는 패턴 자체가 12-17의 claude-code-best-practice 권한·샌드박스 이야기와 같은 줄이다.
- **3D 지식이 거의 없어도 결과가 나온다.** AI 계정 없이 슬라이더·마커·패턴으로 조형하고, `Animation → Library`의 `Idle`로 움직임을 확인할 수 있다. 만든 사람은 GPT 6.3 Astra와 Three.js, Apple Silicon에서 Nvidia NeDO 시뮬레이션으로 만들었다고 유튜브 설명에 적었다.
- **MIT 오픈소스 + 활발한 첫 이틀.** 커밋이 12-17 하루치만 여러 건 들어왔고(Companion 안내·README·PR #1 머지), 열린 이슈 5건. Codrops·X 여러 채널이 소개 사진으로 쓰기 좋다.

### 4-5 주의점

- **라이선스는 "코드만 MIT"다.** `LICENSES.md`가 자세히 나눈다: Humanoit 원 코드·문서·`Soft Porcelain v1` 텍스처 3장은 MIT. **모델·데이터·아트워크·미디어·제3자 자산·권리 검토 중인 자료는 MIT에서 제외**된다. 캐릭터 모델·리그·텍스처는 **Unreal Engine 퍼블리셔 약관**과 OpenRigLogic 라이선스를 따르고, Momentum Human Rig·포즈는 Apache-2.0 + Meta 고지, 얼굴·포즈 랜드마크는 MediaPipe, 해부는 BodyParts3D(CC BY 4.0)다. **내보낸 GLB에 들어 있는 자산의 약관을 따로 확인**해야 하고, 상업 배포·배포용 에셋으로 쓰기 전에 `LICENSES.md`를 읽어야 한다.
- **특히 주의할 항목들**(`LICENSES.md` 직접 확인): **사진→3D 머리 생성(SAFE-Hair)** 은 모델·참조 라이선스 때문에 **내부 비상업 연구 한정**이고 Companion이 따로 내려받는다(기존 가닥 편집은 이 모델 없이 된다). Stocking detail(일부 타사 자산)은 "배포 대기(분포 승인 대기)", After Hours textile detail은 "재배포 허가 없음"으로 적혀 있고, 천 베이크에 쓰는 NeDO Blender 통합은 **GPL-3.0-or-later**, NeDO-Metal은 Apache-2.0이다. **코드만 보고 MIT로 생각하면 자산 약관에서 걸린다.**
- **문서 스스로 "working architecture preview"** 라고 적는다(브라우저 호스팅·로컬 MCP 문서 첫 줄). "Publication is still pending the review described in LICENSES.md" — 즉 자산 공개·정리도 진행 중이다. 이틀 된 저장소이고 v0.1.0, 릴리스 태그도 없으니 "지금 받아서 실험한다"는 전제로만 봐야 한다.
- **첫 설정이 가볍지 않다.** README는 "최대 약 186 MB의 편집기 파일 + 설치 프로그램·누락 도구"라고 적고, Codrops 기사와 X 정리(@deep2hole)는 첫 설정을 "최대 약 440 MB"로 적는다. 텍스처·캐릭터 팩·변환 파일·도구를 포함하면 커질 수 있다는 뜻으로 읽힌다. **Companion을 같은 컴퓨터에서 계속 띄워 둬야 하고**, 데스크톱 Chrome/Edge가 필수다(모바일·Safari 미지원). Node 22.12+와 첫 로컬 리그·DNA 변환을 위한 Python 3.12 환경(NumPy·SciPy)을 Companion이 자동으로 준비한다.
- **MCP 도구 표는 아직 좁다.** 문서 도구 표의 다섯은 짝맞춤·검사·패널 열기·머리색·의상색이고, 얼굴·몸 조형까지 하려면 "Allow editor control"과 뷰포트 캡처를 켜는 별도 흐름이 필요하다. **클라우드 전용 AI 클라이언트는 로컬 프로세스를 띄울 수 없어 이 MCP 브리지에 못 붙는다**(로컬 MCP 클라이언트만). 브리지·Companion은 사용자 OS 권한으로 도는 로컬 프로세스라 신뢰할 수 있는 것만 연결해야 한다.
- **문서·댓글 문제는 아직 적지만, 한국어 지원 여부는 확인하지 않았다.** UI·문서는 영어 중심이고 Codrops·X 게시물은 영어·중국어·아랍어·포르투갈어다. 첫 이틀에 포크 216·기여자 6명 — 커뮤니티가 아직 얇고 유지보수 속도가 이틀치로만 보인다.

---

## 5. 고르는 법

| 하고 싶은 것 | 고를 것 | 첫 행동 |
|---|---|---|
| 내 에이전트가 Gemini API 최신 모델·SDK로 코드를 쓰게 하고 싶다 | **gemini-skills** | `npx skills add google-gemini/gemini-skills --skill gemini-api-dev` → `google-genai` ≥ 3.8.0 확인 |
| Claude·ChatGPT·Copilot·GLM·Kimi 구독·키를 섞어 쓰고 한도가 떨어지면 넘어가게 하고 싶다 | **magpie** | usemagpie.ai에서 설치 → Providers에 구독/키 추가 → Agents에서 모델 고르기 → Settings → Privacy의 계정 탐색·통계 설정 확인 |
| 3D 캐릭터를 브라우저에서 조형·의상·리깅까지 만들고 GLB로 뽑고 싶다 | **Humanoit** | 로컬 `npm ci && npm run dev` 또는 humanoit.dev → Companion 실행 → `Petite` 프로젝트 → `Body → Params` |

- **진입 난이도 순**: gemini-skills(명령 한 줄, API 키만 있으면 끝) → magpie(설치 약 50 MB + 구독 로그인 + 개인정보 기본값 확인) → Humanoit(Node 22.12+·Companion·첫 설정 약 186 MB+).
- **"오늘 바로 값어치가 나오는 것"은 gemini-skills**다. Gemini API를 한 줄이라도 부르는 코드가 있으면 바로 타이핑을 줄여 준다. magpie는 구독이 2개 이상이거나 에이전트를 2개 이상 돌릴 때부터 값을 하고, Humanoit은 주말 반나절을 잡아야 첫 GLB가 나온다.
- **회사 업무에 붙일 때**: gemini-skills(Apache-2.0)는 가장 편하다. magpie는 구독 약관·키체인·통계 설정·회사 키 금지 여부를 먼저 확인해야 하고, Humanoit은 내보낸 자산의 약관(`LICENSES.md`)을 따로 봐야 한다.
- **셋을 같이 쓰는 그림**: Gemini API로 무언가를 만들 때 gemini-skills로 최신 API를 붙이고, 여러 에이전트·구독을 오가며 그 작업을 시킬 땐 magpie로 한 풀에서 돌리며, 그 결과가 3D 캐릭터·영상이면 Humanoit(또는 12-17의 Physika)으로 만들고 내보내는 식이다. 셋 다 "판단을 대신하지 않고, 판단에 필요한 재료와 권한 경계를 붙여 주는" 쪽이다.

---

## 6. 오늘 함께 떠 있었지만 뺀 것

- **openai/plugins**(오늘 전체 1위 +1,238)·**mattpocock/skills**(+1,341)·**shanraisshan/claude-code-best-practice**(+1,270)·**obra/superpowers**(+576)·**addyosmani/agent-skills**(+229) — 이미 아카이브에 있는 스킬·플러그인 카탈로그다(12-06·12-07·12-17 글). 오늘도 다시 올라왔지만 새로 확인된 것이 없다.
- **BitterSecurity/Decepticon**(+1,432)·**horizon-rust/horizon**(+644)·**Zaneris/passenger**(+388)·**danieldaeschle/rusty-teams**(+669) — 12-16·12-17 글에서 다루거나 이유를 적고 뺀 것들. 오늘도 같은 판단이다.
- **heygen-com/hyperframes**(TS 2위 +1,633) — 12-13부터 **여섯 번째 보류**다. 영상 도구를 이달 여러 번 다뤘고, 단독 주제로 남긴다.
- **aquasecurity/trivy**(+366)·**commaai/openpilot**(+264)·**gofiber**(+388)·**temporal**(+24)·**vllm-ascend**(+157)·**apache/superset**(+32)·**mermaid-js**(+52)·**mastra**(+23)·**next.js**(+33) — 기존 인프라·프레임워크가 다시 올라온 것.
- **LearnPrompt/carl-3d-ppt**(MIT, ★89·포크 11, 2026-12-10 생성·마지막 푸시 12-13, 저장소 약 141 MB) — **PPT·강연 원고를 Three.js r187 + Blender 5.2 GLB로 100% 오프라인 단일 HTML 3D 프레젠테이션으로 구워 주는 스킬**이다. 12-16~17 X 게시물(@AlphaByPablo·@dextune·@Durobann·@plattypuus·@KOF97AI)이 여러 건 올라왔고, 온라인 데모(learnprompt.github.io/carl-3d-ppt)도 있다. 흥미롭지만 **3D 자리를 Humanoit이 가져갔고**, 별 89·마지막 푸시가 나흘 전·영어/중국어 위주·Blender 5.2+가 필요한 영화 버전의 무게(단일 HTML 약 53 MB)를 감안해 오늘은 뺐다. 다음에 단독으로 다룰 후보.
- **t8y2/dbx**(Apache-2.0, ★33,774·포크 3,041, Rust, 오늘 Rust 목록 +226, 열린 이슈 2,297) — **100+ 데이터베이스(MySQL·PostgreSQL·SQLite·Redis·MongoDB·DuckDB·SQL Server…)를 지원하는 25 MB 경량 DB 클라이언트로 데스크톱·Docker·CLI·내장 AI·MCP 서버**까지 있다. 12-17 글에서도 "Rust 4위 +191"로 뺐던 것인데, 오늘도 백엔드 개발자에게 매력적인 후보지만 내장 AI·MCP가 붙은 DB 클라이언트 자리는 오늘의 셋과 성격이 달라 남겼다. 중국어(간체) 중심 저장소인 점은 감안.
- **openartifactsai/open-artifacts**(Apache-2.0, ★1,686·포크 152, TypeScript, 12-17 22:33 UTC 푸시) — 에이전트가 슬라이드·UI 디자인·디자인 시스템·화이트보드·시트·대시보드·문서·모션을 로컬 폴더 파일로 만들고, 로컬 페이지에서 편집·코멘트·내보내기(PDF/PPTX/PNG/HTML)하며 "Send to agent"로 코멘트를 세션에 되돌리는 도구. 전신은 `JimLiu/baoyu-design`. 디자인·문서 쪽에서 좋은 후보지만 **오늘의 3선(API 스킬·게이트웨이·3D 에디터)과 자리가 달라** 뺐다. @dievokke(12-17 22:28 UTC)가 Humanoit·gemini-skills와 묶어 소개했다.
- **morluto/rea**(MIT, TypeScript, 오늘 TS 목록 +1,245) — 코딩 에이전트가 앱·게임·웹을 리버스 엔지니어링하도록 Hopper·Ghidra·IDA·Kuna 등에 연결하는 도구. **GitHub API가 돌려준 스타 502,892·포크 120,400** 은 8개월 된 저장소로서 비정상적으로 커서, 이 스타 수를 신뢰 신호로 보지 않았고 이번 셋과 성격(리버싱)도 달라 뺐다.
- **sun168567/cc-desk-tunnel**(Apache-2.0, ★1,789, +32) — 서버 한 대에서 Claude Code를 돌려 여러 컴퓨터·휴대폰·터미널에서 세션을 공유하게 하는 터널. 원격 접속 주제(12-12 Herdr 글)와 닿지만 오늘 증가 폭이 작고 세 번째 자리를 Humanoit에 내줬다. **skyhook-io/radar**(Apache-2.0, ★4,480, Go, +17)는 MCP 서버 내장 Kubernetes UI, **MemPalace/mempalace**(MIT, ★60,985, +18)는 AI 메모리 시스템 — 둘 다 확인만 하고 뺐다.
- **기타 트렌딩**: **FortoGraphy/prism-download-manager**(Rust +319)·**storytold/pdfcraft**(Rust +199)·**ardia-browser/ardia**(Rust +146)·**degenview/degenview**(Rust +26) 같은 소형 도구, **yikart/AiToEarn**(TS +215)·**vxcontrol/pentagi**(Go +91)·**elder-plinius/T3MP3ST**(TS +84)·**jaisurya-dev-art**(2D skeletal animation editor, JS +19) 같은 보안·AI 도구, **komari-monitor/komari**(Go +41)·**seaweedfs**(+25)·**Automattic/harper**(Rust +36)·**rolldown**(Rust +10)·**mermaid-js**(+52)·**maboloshi/github-chinese**(JS +182)·**clash-verge-rev**(+339)·**SparkyFitness**(+157) 같은 기존 도구, **openai/community-plugins**(+13)·**soumatheusgomes/vibe-coding-toolkit**(+6) 같은 신생 저장소는 확인만 하고 오늘 셋과 자리가 달라 뺐다.
- **X에서만 본 것**: **Freefall 0.3.0**(`github.com/walidboulanouar/freefall`, @Lann330 12-17 23:13 UTC — Skydive의 오픈소스 대체, 음성+화면 제어 마우스·키보드, MCP 내장, Windows·Linux 프리뷰; 저장소를 직접 열어 확인하지 않음)·**Karpathy의 위키 스킬 스택**(@yurshevv 12-17 23:05 UTC — Anthropic memory MCP·Karpathy wiki 스킬·Microsoft markitdown·OpenAI whisper·Obsidian skills·GraphRAG·cognee 7개 묶음; 개별 저장소 미확인)·**Claude Code MCP events·Desktop SSH 세션**(@PeiZuiYY04 12-17 23:12 UTC — 12-15 Desktop SSH 세션 일반 제공, MCP events 베타; 공식 문서 미확인)이 보였지만 저장소·문서를 직접 열지 않아 뺐다.

---

## 7. 참고 링크

- gemini-skills: https://github.com/google-gemini/gemini-skills · `plugin.json` · `.claude-plugin/marketplace.json` · `skills/gemini-api-dev/SKILL.md` · `skills/` 6종 · Google 개발자 블로그 "Closing the knowledge gap with agent skills"(2026-03-25, https://developers.googleblog.com/closing-the-knowledge-gap-with-agent-skills/) · AI Studio 가이드 "Using Gemini API skills with coding agents"(https://aistudio.google.com/learn/gemini-api-skills) · X @GitHubGPT(https://x.com/GitHubGPT/status/2133693759845961986) · X @KOF97AI(https://x.com/KOF97AI/status/2133702372040089959) · X @yaro360(https://x.com/yaro360/status/2133698921381708269) · 제3자 정리 explainx.ai(2026-12-17)
- magpie: https://github.com/yetone/magpie · https://usemagpie.ai · https://usemagpie.ai/llms.txt · https://github.com/yetone/magpie-releases/releases/tag/v0.1.6651 · `docs/reference.md` · `docs/integrating.md` · X @yetone(https://x.com/yetone/status/2133630885253825014) · X @magpie_router(https://x.com/magpie_router/status/2133509815192465468) · X @fly3nn(https://x.com/fly3nn/status/2133549775186452719) · X @li9292(https://x.com/li9292/status/2133568657858908549)
- Humanoit: https://github.com/azakhary/humanoit · https://humanoit.dev/ · `README.md` · `docs/browser-and-mcp.md` · `docs/editor.md` · `docs/packages.md` · `docs/companion.md` · `LICENSES.md` · `skills/humanoit-clothing/SKILL.md` · `mcp/SKILL.md` · `mcp/server.mjs` · Codrops(https://tympanus.net/codrops/discover/humanoit/, 2026-12-16) · YouTube 데모(https://www.youtube.com/watch?v=QbsPAXk_zOc, 2026-12-17) · X @thestartpod(https://x.com/thestartpod/status/2133672332497748478) · X @cutetoxicguy(https://x.com/cutetoxicguy/status/2133683659974815757) · X @its_automated(https://x.com/its_automated/status/2133668477814599831) · X @deep2hole(https://x.com/deep2hole/status/2133677340341219373) · X @Ethanverse6(https://x.com/Ethanverse6/status/2133701428783014216)
- 같은 주제의 지난 글: 12-17 claude-code-best-practice·explainer-video·Physika · 12-16 Skill Seekers·Decepticon·Horizon · 12-15 TokenEconomizer·blender-skills·youtube-agent-skill · 12-14 claude-animated-shorts·wigolo·llmfit · 12-13 Concat·ARTEX·pixelcore · 12-12 Ponytail·Cloudflare security-audit·GenOffice · 12-11 tear·Hindsight·threejs-game-skills · 12-10 Context Mode·awesome-design-md·ffmpeg-skill · 12-08 Lydia Hallie Claude Code 워크플로 · 12-07 fframes·Forma·OpenUI · 12-07 리버스 프롬프팅(interview-me) · 12-06 Claude Code·Codex 인기 스킬·플러그인
