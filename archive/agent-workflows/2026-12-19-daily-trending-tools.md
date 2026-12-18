---
image: "https://flylikeb.github.io/archive/assets/covers/agent-workflows.webp"
title: "영상은 스킬이 연출하고 · 에이전트는 클라우드로 옮기고 · 회의록은 내 맥에만 남기는 세 가지 — cinetic · cloudroom · anarlog (2026-12-19)"
archive_category: agent-workflows
date: 2026-12-19
summary: "브리프 한 줄로 론칭 필름·모션 그래픽을 만들고 컷·소리·수출까지 검수하게 하는 Claude Code·Codex용 모션 디자인 스킬 Leonxlnx/cinetic v3(MIT, 스타 3,966, 오늘 전체·TypeScript 트렌딩 +768, 12-16 v3.0.0 — Remotion 킷은 Node 22+와 Remotion 자체 라이선스(3인 초과 회사는 유료), 음원 기록은 별도 약관), Claude Code·Codex·Pi 등을 격리된 클라우드 샌드박스에서 돌리고 실행 중인 세션을 맥과 클라우드 사이로 옮기는 Apache-2.0 데스크톱 앱 davidondrej/cloudroom(스타 2,758, 오늘 TS 트렌딩 +94, 12-18 gui-v209 — 클라우드 크레딧 무료 1,000 소진 후 유료(Pro $50/월부터), 에이전트는 승인 프롬프트 없이 돌고 앱 사용 통계 전송), 봇 없이 기기 소리로 받아 적고 로컬 SQLite에 저장하며 로컬 MCP·CLI로 에이전트가 회의록을 읽게 하는 Granola 오픈소스 대안 fastrepl/anarlog(MIT·엔터프라이즈 별도, 스타 10,539, 12-18 desktop_v2.0.20 — 2.0.20부터 마이크 자동 녹음 카운트다운·자동 요약 기본 켜짐, SOC 2 등 인증 없음·선택 클라우드는 미국) — 2026-12-19 08:24~08:40 KST에 저장소·라이선스·스타·릴리스·설치·주의점을 직접 확인했다."
tags: ["cinetic", "Leonxlnx", "모션 디자인", "론칭 필름", "Remotion", "Claude Code", "Codex", "플러그인", "에이전트 스킬", "MIT", "cloudroom", "davidondrej", "클라우드 에이전트", "샌드박스", "Teleport", "Apache-2.0", "Rust", "anarlog", "fastrepl", "Hyprnote", "회의록", "Granola 대안", "로컬 우선", "SQLite", "MCP", "GPUI"]
---

# 영상은 스킬이 연출하고 · 에이전트는 클라우드로 옮기고 · 회의록은 내 맥에만 남기는 세 가지 — cinetic · cloudroom · anarlog (2026-12-19)

- **무엇을 정리했나**: 2026-12-18~19 GitHub 트렌딩과 X에서 다시 당겨진 것 중, (1) **코딩 에이전트에게 모션 디자인을 가르치는 스킬 쪽**(Leonxlnx/cinetic), (2) **여러 코딩 에이전트 CLI를 클라우드 샌드박스에서 돌리고 세션을 맥↔클라우드로 옮기는 쪽**(davidondrej/cloudroom), (3) **봇 없이 기기 소리로 받아 적는 로컬 우선 회의록 쪽**(fastrepl/anarlog) — 자리가 서로 겹치지 않는 셋을 골랐다.
- **확인 시각**: 2026-12-19 08:24~08:40 (KST) = 2026-12-18 23:24~23:40 (UTC). 스타·포크·열린 이슈·구독(워처)·라이선스·생성일·최근 푸시·최근 커밋·릴리스·기여자 수는 이 시각 `gh api`로 직접 읽은 값이고, 트렌딩 항목·'오늘' 증가분은 같은 시각 `github.com/trending`의 전체·TypeScript·Rust·Python·Go·JavaScript 등 일간 목록에서 읽었다. 기능·설치·주의점은 세 저장소의 README와 문서·매니페스트·릴리스 노트를 직접 열어 확인했다. 웹 가격·약관은 `cloudroom.dev/pricing`·`remotion.dev/license`를 같은 시각 읽었다.
- **표기**: **저장소 주장**은 README·문서·릴리스 노트에 적힌 값, **제3자**는 다른 사람이 써서 남긴 X 게시물·기사, **직접 확인**은 이 글에서 API·저장소 파일로 확인한 값이다. 성능 수치는 전부 **저장소가 밝힌 값**이며 이 글에서 재현한 것이 아니다.
- **X 검색은 이번 실행에서 정상 동작했다**(`xsearch`, 12-16~12-20 창). X는 후보를 찾고 반응을 보는 데만 썼고, 숫자·라이선스는 전부 저장소에서 다시 읽었다. X에서 본 값이 저장소 값과 다르면 저장소 값만 적었다.
- **중복 제외**: 이미 정리한 것은 뺐다 — **mattpocock/skills**(오늘 전체 +1,242, 12-06·12-07 글)·**openai/plugins**(+1,117, 12-06 글)·**shanraisshan/claude-code-best-practice**(+1,179, 12-17 글)·**obra/superpowers**(+715, 12-06 글)·**google-gemini/gemini-skills**(+711, 어제 12-18 글)·**stablyai/orca**(TS +2,868, 12-09 글)·**pbakaus/impeccable**(Rust +429, 12-06 글 언급)·**garrytan/gstack**(+235, 12-06 글 언급)·**Nutlope/hallmark**(CSS +258, 12-04 글)·**yetone/magpie**(Go +341, 12-18 글)·**azakhary/humanoit**(12-18 글)·**aquasecurity/trivy**(+320)·**commaai/openpilot**(+715)·**anomalyco/opencode**(+406)·**gofiber/fiber**(+246). 같은 작성자 Leonxlnx의 **taste-skill**은 12-01 글에서 다뤘지만, **cinetic은 별도 저장소**(모션 디자인 스킬)라 새로 다룬다. 함께 떠 있던 **antirez/ds4**·**YishenTu/claudian**·**monid-ai/monid**·**lexmount/moli**·**Tencent/LoopForge**·**ranxianglei/billion-context**·**cloudflare/cloudflare-os** 등은 확인은 했지만 이번 셋과 자리가 겹치거나 성격이 달라 뺐고, 이유는 6절에 적었다.
- **성격**: 순위나 통계가 아니다. 24~48시간 안에 확인된 것 중 성격이 겹치지 않는 셋을 골라, "무엇을 대체하고, 어떻게 깔고, 어디서 깨지는지"만 적었다.

---

## 1. 한 줄 결론

- 셋은 서로 다른 자리에 놓인다. **cinetic은 영상을 만드는 자리**(브리프를 주면 코딩 에이전트가 대본·모션·음악·효과를 짜고 렌더·검수까지 해서 영화와 고칠 수 있는 소스를 같이 냄), **cloudroom은 에이전트를 돌리는 자리**(Claude Code·Codex·Pi 같은 CLI를 격리된 클라우드 샌드박스에서 각자 Git 브랜치로 돌리고, 실행 중인 세션을 맥과 클라우드 사이로 옮김), **anarlog는 회의를 남기는 자리**(봇을 회의에 들이지 않고 기기 소리를 받아 적어 로컬 SQLite에 저장하고, CLI·로컬 MCP로 에이전트가 회의록을 읽게 함).
- **라이선스는 셋 다 깔끔하지만, 딸린 조건이 있다.** cinetic은 **MIT**(스킬·스크립트·문서)지만 함께 들어 있는 **Cinetic 2 Remotion 킷은 Remotion 4**에 기대고, Remotion은 **개인과 3인 이하 회사만 무료**다(그 이상은 Company License). Studio가 부르는 **음원 기록은 각자 약관**이고 론칭 필름·제3자 자산은 스킬 패키지와 별도다. cloudroom은 **Apache-2.0**(데스크톱 GUI는 BB 기반, `NOTICE`에 MIT 고지). anarlog는 **커뮤니티 앱이 MIT**, `enterprise/` 아래는 **상용 라이선스**다(`LICENSING.md`).
- **"값을 치르는 자리"가 셋 다 다르다.** cinetic은 **무료**지만 렌더할 **로컬 도구(Python 3.10+·FFmpeg, Remotion 킷은 Node 22+·Chromium)** 와 GPU·시간을 쓴다. cloudroom은 **로컬 스레드는 무료**이고 **클라우드 샌드박스는 Cloud Credits** — 무료 플랜은 **일회성 1,000 크레딧(약 10시간 분량)** 이고 그 뒤로는 Pro **$50/월**부터다(AI 사용료는 내 Claude·Codex 구독에 남는다). anarlog는 **로컬 기록·로컬 전사·로컬 요약이면 무료·계정 없이** 되고, 호스팅 AI·암호화 CloudSync·공유는 **Pro**다.
- **"오늘 뜬 것"의 근거가 셋 다 다르다.** cinetic은 **오늘 GitHub 전체·TypeScript 트렌딩 목록에 +768**로 보이고, X에서도 12-18 하루에 소개 게시물이 여러 건 붙었다. cloudroom은 **오늘 TypeScript 트렌딩 목록에 +94**. anarlog는 **오늘 Rust 트렌딩 목록에 +16**으로 증가 폭은 작지만, X에서 12-18 하루에 한국어·중국어·영어 게시물 여러 건이 돌았다(이름을 Hyprnote에서 anarlog로 바꾸고 2.0을 GPUI로 다시 쓴 것과 12-18 21:54 UTC 2.0.20 릴리스가 방아쇠로 보인다).
- **"오늘 바로 해 볼 수 있는 것"은 cinetic**이다. `npx skills add Leonxlnx/cinetic --skill cinetic-studio` 한 줄이면 스킬이 들어오고, Python 3.10+와 FFmpeg(libx264·ffprobe)가 이미 있으면 바로 첫 브리프를 넣어 볼 수 있다. 다만 첫 결과가 쓸 만한 영화가 되려면 렌더 시간과 음원 약관 확인이 필요하다. cloudroom은 앱 설치(맥 dmg 약 232 MB) 뒤 Claude·Codex 로그인이 필요하고, 클라우드 스레드에는 크레딧이 든다. anarlog는 macOS 15+면 `brew install --cask anarlog`로 깔리고 첫 녹음부터 로컬에서 돌지만, 라이브 온디바이스 전사는 **지원되는 Apple Silicon 맥**에서만 된다.
- **유지보수 온도**: cinetic은 저장소 생성 2026-09-28, v1.5.1(11-04)→v2.0.0(11-29)→**v3.0.0(12-16)** 로 빠르게 갈아엎고 12-16에 최근 커밋이 멈춰 있다(3일 차). cloudroom은 2026-09-17 생성 후 **이틀에 앱 릴리스 4개**(v206 12-17 00:37 → v207 → v208 → v209 12-18 21:02 UTC)가 나올 만큼 매일 돈다. anarlog는 2024-12-09 생성, 커밋 2년 차에 매일 릴리스(12-13 .15 → 12-18 .20)를 낸다. cloudroom·anarlog는 "지금 받는 버전을 고정해서" 쓰는 전제로 봐야 한다.

| | cinetic | cloudroom | anarlog |
|---|---|---|---|
| 하는 일 | 코딩 에이전트가 론칭 필름·모션 그래픽을 기획·제작·검수 | 여러 에이전트 CLI를 격리된 클라우드 샌드박스에서 돌리고 로컬↔클라우드 세션 이동 | 봇 없는 로컬 우선 AI 회의록 + CLI·로컬 MCP |
| 형태 | 에이전트 스킬 + Claude Code·Codex 플러그인 (Python 도구 12개 + Remotion 킷) | 데스크톱 앱(맥·리눅스·윈도) + Rust 코어(셀프호스트 가능) + 호스팅 클라우드 | Rust/GPUI 데스크톱 앱 + CLI·MCP 서버 |
| 스타 (12-19 08:2x) | 3,966 | 2,758 | 10,539 |
| 라이선스 | **MIT** (Remotion 킷은 Remotion 4 라이선스, 음원은 별도) | **Apache-2.0** (GUI 기반 BB는 `NOTICE`에 MIT) | **MIT** (`enterprise/`는 상용) |
| 저장소 생성 | 2026-09-28 | 2026-09-17 | 2024-12-09 (Hyprnote→char→anarlog) |
| 최근 커밋 (UTC) | 2026-12-16 09:24 | 2026-12-18 20:26 | 2026-12-18 22:09 |
| 최신 릴리스 | **v3.0.0** (12-16 15:27 UTC, 자산 7개) | **gui-v209** (12-18 21:02 UTC) · core 0.1.166 | **desktop_v2.0.20** (12-18 21:54 UTC, 자산 14개) |
| 오늘 트렌딩 | 전체·TypeScript 목록 **+768** | TypeScript 목록 **+94** | Rust 목록 **+16** |
| 요구 사항 | Python 3.10+·FFmpeg(libx264·ffprobe), 전체 도구는 pip 5개; Remotion 킷은 Node 22+·ffmpeg 6+ | Apple Silicon 맥(macOS 13+)·Linux x64·Windows 11 (윈도는 Git for Windows 필요) | macOS 15+ (인텔·애플 실리콘), 리눅스·윈도는 베타; 라이브 온디바이스는 지원 Apple Silicon 맥 |
| 한 줄 위험 | Remotion 킷 라이선스(3인 초과 회사 유료)·음원 별도 약관·렌더 부하 | 클라우드 크레딧 소진 후 유료·**승인 프롬프트 없는 실행**·기본 사용 통계 | 자동 녹음 카운트다운·자동 요약 기본 켜짐·SOC 2 등 인증 없음·선택 클라우드 미국 |

---

## 2. cinetic — 코딩 에이전트에게 론칭 필름과 모션 디자인을 가르치는 스킬

**저장소**: https://github.com/Leonxlnx/cinetic · **분류**: agent-workflows · **작성자**: Leonxlnx (X에선 제3자 게시물이 @LexnLin으로 표기 — 이 글에서 확인한 것은 GitHub 계정 `Leonxlnx`뿐)

### 2-1 무엇인가

- **브리프 하나로 론칭 필름·제품 업데이트·기능 데모·비주얼 아티클·키네틱 타이포그래피·VFX를 만들게 하는 "모션 디자인 스킬"** 이다. README 첫 문단: *"Cinetic v3 is a motion design skill for coding agents. Give your agent a brief for a launch, a feature demo, a product update or an explainer. Cinetic Studio helps it write the script, animate the artwork, cut to music and check the export. You get the film and the code to change it."* — 결과물이 영상 파일로 끝나지 않고 **고칠 수 있는 프로젝트(코드)** 로 같이 나온다는 점이 이 저장소의 문장이다.
- **v3(Studio)의 구성**(`skills/cinetic-studio/` 직접 확인):
  - `SKILL.md` **15,238 B** — 대본·연출·타입·타이밍·사운드·검수 규칙을 담은 본문.
  - `references/` 6개 파일 합계 **약 215 KB** — `tools.md` 66,951 B(도구 사용법), `catalog.json` 49,635 B, `launch.md` 35,236 B(론칭 연출), `type-and-vfx.md` 33,827 B, `directing.md` 18,676 B, `effects.md` 10,901 B(합성 효과 8종·페이스 리뷰).
  - `scripts/` Python 12개 — `stage.py` 49,016 B, `review.py` 45,385 B, `study.py` 37,569 B, `kinetic.py` 33,380 B, `lettering.py` 25,505 B, `fx.py` 20,946 B, `motion.py` 20,791 B, `listen.py` 18,520 B, `rhythm.py` 18,453 B, `sound.py` 14,541 B, `fx_preview.py` 8,785 B, `tempo.py` 6,820 B.
  - `assets/` HTML 4개(`script.html`·`pair.html`·`listen.html`·`review.html`) — 대본 리허설, 두 컷 나란히 비교, 같은 화면에 소리 비교(리스닝 룸), 수출본 검수 화면.
  - `agents/openai.yaml`, `LICENSE.txt`(MIT).
- **v3가 하는 일을 SKILL.md 첫 화면에서 직접 확인**: 기본 산출은 **1920×1080 60p**, 세로가 필요하면 처음부터 세로로 구성. 열린 브리프면 기능 하나 16~22초, 업데이트 20~28초, 론칭 22~32초, 비주얼 아티클 25~38초를 제안하고 길면 늘리기보다 근거를 새로 붙이라 한다. "무음으로 봐도 요점이 읽히게" 하고, 첫 2초에 그 제품만 보여 줄 수 있는 변화를 두며, 컷 전후로 **한 단어의 기준선을 유지**하고, **컷의 가장 느린 구간을 tempo 리뷰로 찾아** 고치고, **수출 파일을 디코딩해 프레임 수·타임스탬프·색·오디오 레벨(웹 기준 −15~−14 LUFS, −1 dBTP 아래)** 을 검사하라고 적혀 있다. 예시 하나: 론칭 필름 00:46에서 코드의 `ink = "Cobalt"`를 `"Coral"`로 바꾸면 같은 컷의 잉크 색이 바뀐다(`examples/jump`, 팔레트 3종).
- **에이전트별 설치 경로가 다 있다**: 루트 `plugin.json`(agent-plugins.org 스키마 1.0.0, version **3.0.0**, MIT), `.claude-plugin/plugin.json`·`.claude-plugin/marketplace.json`(Claude Code), `.agents/plugins/marketplace.json`(Codex), `skills/cinetic-studio/agents/openai.yaml`. 저장소 안에는 새 Studio(`skills/cinetic-studio`)와 **옛 Cinetic 2 Remotion 킷**(`skills/cinetic`, `kit/` — remotion 4.0.545, react 19.3.1, three 0.186.0 등)이 같이 들어 있고, 새 영화에는 Studio를 쓰고 기존 React·Remotion 프로젝트는 `cinetic`을 계속 쓰라고 안내한다.
- **검증 장치가 저장소 안에 있다**: `evals/studio.py`(44,808 B)·`evals/evals.json`(19,036 B)·`evals/test_plugins.py` 등이 있고 README는 `python evals/studio.py`로 Studio의 합성·레터링·오디오 비교·인코딩·수출 검수를 격리 사본에서 시험한다고 적는다. CHANGELOG 첫머리에는 0.1.0~0.5.0 개발 버전마다 `evals/evals.json` 브리프로 돌려 발견을 다음 버전 규칙으로 넣었다고 적혀 있다(저장소 주장).

### 2-2 규모·상태 (직접 확인)

| 항목 | 값 |
|---|---|
| 스타 / 포크 / 열린 이슈 / 워처 | **3,966** / 272 / **10** / 6 |
| 라이선스 | **MIT** (`LICENSE`: Copyright (c) 2026 Leonxlnx) |
| 기여자 수 | **3명** (`contributors` API) |
| 주 언어 / 저장소 크기 | TypeScript · `size` 220,218 KB — 약 **215 MB**(git 히스토리·미디어 브랜치 포함; 기본 브랜치 트리의 파일 크기 합계는 **5,281,344 B ≈ 5.3 MB**) |
| 저장소 생성 | 2026-09-28 22:57 UTC |
| 최근 커밋 / 최근 푸시 | **2026-12-16 09:24 UTC** `ba59853` "Show how Cinetic makes a film and ship the Codex plugin alongside Claude Code" / 2026-12-16 16:54 UTC |
| 최근 커밋 (앞 5건) | 12-16 09:24 Codex 플러그인 동봉·필름 제작 과정 공개 · 12-16 03:42 v3 준비·편집 가능한 론칭 필름 예제 · 12-15 21:33 Studio에 효과 도구함·짧은 오픈 브리프·페이스 측정 · 12-15 04:23 프로필 정리·스테레오 추적 · 12-14 19:52 실제 제품·문장 중심 연출 |
| 릴리스 | **v3.0.0** (2026-12-16 15:27 UTC, 자산 7개: `cinetic-studio.zip`·`cinetic-studio.skill` 각 227,749 B, 론칭 필름 `cinetic-v3-launch.mp4` 94,375,303 B, `.gif` 4,984,184 B, 자막 `.vtt`, `credits.md`, `SHA256SUMS.txt`) · v2.0.0 (11-29) · v1.5.1 (11-04) |
| 매니페스트 버전 | `plugin.json`·`.claude-plugin/plugin.json` **3.0.0** |
| 오늘 트렌딩 | 전체 목록·TypeScript 목록에 **+768** (08:2x KST 목록) |

- **새로 생긴 저장소는 아니다.** 2026-09-28 생성에 v1.5.1(11-04)·v2.0.0(11-29)을 거쳐 **12-16 v3.0.0**을 냈고, 사흘 뒤인 오늘 트렌딩에 다시 올랐다. 12-18 15:19~23:00 UTC X 게시물들이 대체로 "v3·+768·3.2k stars"를 인용한다 — @yaro360(12-18 23:00 UTC)은 "+768 stars today by @LexnLin"이라 적었고, @HM42094(19:29 UTC)는 "Cinetic v3 launched Dec. 16 … outputs both a rendered video and an editable project", @AshQuant_sol(15:19 UTC)는 "TOP 2 TRENDING GITHUB REPOSITORY TODAY", @BestGithubRepos(16:01 UTC)는 "⭐ 3.2k stars"로 소개했다. 우리가 직접 읽은 값은 3,966으로 그보다 늘었다.
- **같은 작성자의 taste-skill과는 다른 저장소다.** 12-01 글에서 다룬 `Leonxlnx/taste-skill`(디자인 취향 스킬)은 오늘 JavaScript 목록에도 +574로 보이지만, cinetic은 **모션 디자인 전용**이고 라이선스·버전·규칙이 따로다.
- **X 반응은 "에이전시 없이 론칭 영상"이라는 각도로 붙는다**: @SISpotlight(19:15 UTC, MIT·브리프→모션 필름 요약), @MarceloDevBR(19:16 UTC, 포르투갈어 "스킬 하나로 모션 디자인 감독"), @JohnxxWang(17:00 UTC, "에이전시에 $5,000·3주 주지 말고"). 수치·기능은 저장소에서 다시 확인한 값만 적었다.

### 2-3 설치와 첫 필름

```sh
# 1) 스킬 하나만 (Vercel skills CLI)
npx skills add Leonxlnx/cinetic --skill cinetic-studio

# 2) Codex CLI 플러그인 (Studio + Cinetic 2 Remotion 킷)
codex plugin marketplace add Leonxlnx/cinetic
codex plugin add cinetic@cinetic

# 3) Claude Code 플러그인 (한 줄씩)
/plugin marketplace add Leonxlnx/cinetic
/plugin install cinetic@cinetic

# 4) 수동 설치 — 릴리스의 cinetic-studio.zip(또는 .skill)을 스킬 폴더에 풀기 (227,749 B짜리 동일 내용)

# 5) 로컬 렌더 도구 (영화 프로젝트의 Python 환경에)
python -m pip install numpy scipy skia-python uharfbuzz opencv-python-headless
# 전제: Python 3.10+, FFmpeg(libx264·ffprobe)
```

- **Remotion 킷(옛 Cinetic 2)을 쓰려면**: `npx skills add Leonxlnx/cinetic --skill cinetic`, 전제는 **Node 22+·ffmpeg 6+(ffprobe 포함)**, 첫 렌더 때 Remotion이 자체 헤드리스 Chromium을 내려받는다. 약한 GPU에서 렌더가 죽으면 `CINETIC_GL=swangle`(CPU), `CINETIC_CONCURRENCY`(기본 2), 긴 최종본은 `--range`로 쪼개 렌더 뒤 `mux`로 합치는 방법을 `docs/setup.md`가 안내한다.
- **첫 브리프 예시**(README): "Use $cinetic-studio to make a 20-second feature film for our translator. Show how the same invitation changes when you write to a friend instead of a new client. Deliver the movie with music, sound effects, credits and editable source." — 또는 로컬 클론에서 `python skills/cinetic-studio/scripts/fx_preview.py --sheet out/FX.png --movie out/FX.mp4`와 `python skills/cinetic-studio/scripts/tempo.py out/FX.mp4 --out out/pace.json --tail 1`로 효과 8종과 페이스 리뷰를 먼저 돌려 볼 수 있다.

### 2-4 왜 쓸 만한가

- **"예쁜 영상"이 아니라 "컷이 되는 영상"을 겨눈다.** SKILL.md는 첫 2초의 변화, 무음 가독성, 한 줄의 기준선, 컷 전후로 이어지는 요소, 음악의 어택에 맞춘 움직임, 출구 기준(짧은 컷 또는 다음 변화는 6~18프레임)까지 수치·프레임 단위로 적어 둔다. 같은 스킬을 쓰면 매번 같은 실패(죽은 시간·장식용 루프·양끝이 잘린 타이틀)를 덜 겪는다.
- **결과물이 코드·프로젝트라서 고칠 수 있다.** 영상 출력 + 편집 가능한 소스(예시 `examples/jump`·`examples/launch`·`examples/loop`)를 함께 내고, `tempo.py`로 느린 구간을 찾고, `listen.py`/`listen.html`로 같은 화면에서 두 음악을 같은 크기로 비교하고, `review.py`·`review.html`로 수출본의 프레임·타이밍·오디오를 검사한다. 12-17의 explainer-video(132개 화풍 템플릿으로 설명 영상을 굽는 스킬)와 갈리는 지점이 바로 이 "연출·검수 도구"다.
- **Claude Code·Codex·Cursor·기타 skills CLI를 한 저장소로 커버한다.** 플러그인 매니페스트와 `npx skills add` 경로가 다 있고, v3.0.0은 Codex 플러그인 동봉이 들어온 릴리스다. 론칭 필름·제품 업데이트·기능 데모·비주얼 아티클처럼 **제품을 짧게 설명하는 영상**을 만드는 1인 개발·콘텐츠 작업에 맞는다.
- **연출 규칙을 "문서"로 남겼다.** `references/launch.md`(35 KB)·`type-and-vfx.md`(34 KB)·`effects.md`(11 KB)는 영상 지식이 적은 사람이 에이전트에게 맡겨도 검토 기준을 세울 수 있게 해 두었다. 렌더러는 강제하지 않아 Python·Skia·WebGL·진짜 3D 어느 쪽이든 된다고 SKILL.md가 적는다(Studio의 로컬 도구는 Python·FFmpeg 기반).
- **v3는 "효과 8종"과 "단어를 움직이는 타입"이 새로 붙은 버전**이다(CHANGELOG 3.0.0: 하나의 폴더, 합성 도구 8종, 움직이는 타입, 소리와 그림의 동시 비교, 페이스 리뷰). 12-16 v3.0.0 릴리스에 94 MB짜리 1분 론칭 필름(`cinetic-v3-launch.mp4`)을 자산으로 올려 두어 "어디까지 나오는지"를 먼저 볼 수 있다.

### 2-5 주의점

- **라이선스는 "스킬은 MIT, 딸린 것은 별도"다.** README 마지막 절: *"The Studio sound catalog links to recordings under their own terms. Check the license for each recording and include any required credits with your film. The launch film and its third-party assets are separate from the skill package."* — Studio의 **음원 카탈로그는 각 녹음의 약관**을 따르고, 론칭 필름과 제3자 자산(예: `skills/cinetic/kit/public/logos/`의 브랜드 로고와 `CREDITS.md`)은 스킬 패키지와 별도다. 상업 광고·브랜드 필름에 쓸 때는 음원·로고의 권리를 먼저 확인해야 한다.
- **Remotion 킷은 Remotion 4에 기대고, Remotion은 3인 초과 회사에 유료다.** `skills/cinetic/kit/package.json`이 `remotion`·`@remotion/cli` 등 4.0.545를 고정한다. `remotion.dev/license`(12-19 08:2x KST 읽음)는 *"Remotion is free to use for individuals and companies up to three people"* 라고 적고, 그 이상은 Company License(Remotion for Creators $25/월/시트 등)를 안내한다. **회사 4인 이상에서 Remotion 킷으로 렌더**하면 이 라이선스가 별도로 걸린다. Studio(v3)는 렌더러를 강제하지 않는다고 밝히지만, **포함된 킷을 쓰는 경우**가 문제다.
- **렌더가 공짜가 아니다.** 1080p 60p 장편은 CPU·GPU·메모리·디스크를 오래 쓴다. SKILL.md도 "웜머신 보호"(free memory·storage·GPU headroom 확인, 무거운 작업 직렬화, 작은 프루프, 세그먼트 렌더)를 지시하고 `docs/setup.md`는 약한 GPU에서 `CINETIC_GL=swangle`·분할 렌더를 권한다. 프리뷰는 절반 크기, 최종본은 한 번에 하나.
- **스킬이 무겁다 — 컨텍스트 비용.** `SKILL.md` 15 KB에 참조 문서 6개 약 215 KB(그중 `tools.md` 67 KB)·`catalog.json` 50 KB가 붙는다. 에이전트가 필요한 부분만 읽게 설계돼 있지만, 모델·요금제에 따라 긴 문서를 읽다 컨텍스트를 많이 쓴다. 오래된 `skills/cinetic`(Remotion 킷)과 새 `skills/cinetic-studio`가 같이 있어, 처음 쓰는 사람은 어느 스킬을 부르는지(`$cinetic-studio` vs `cinetic`)를 분명히 해야 한다.
- **저장소 크기와 이력.** `size` 약 **215 MB**로 크다(미디어·git 이력; 현재 트리는 5.3 MB). 94 MB짜리 론칭 필름은 릴리스 자산과 `media` 브랜치에 있다. 얕게 받고 싶으면 `--depth 1`·릴리스 zip을 쓰는 게 낫다.
- **아직 세 살(사흘)이다.** v3.0.0이 12-16에 나왔고 최근 커밋이 그날(09:24 UTC) 멈춰 있어, "오늘 뜨는 로고"가 다음 주에도 같은 모양일지는 모른다. 기여자 3명·열린 이슈 10건, 수치는 전부 README·CHANGELOG의 저장소 주장이고 이 글이 영상 품질을 재현해 보지는 않았다.

---

## 3. cloudroom — 여러 코딩 에이전트를 클라우드 샌드박스에서 돌리고, 세션을 맥과 클라우드 사이로 옮기는 앱

**저장소**: https://github.com/davidondrej/cloudroom · **사이트**: https://www.cloudroom.dev · **분류**: agent-workflows · **만든 사람**: David Ondrej (`davidondrej`)

### 3-1 무엇인가

- **Claude Code·Codex·Pi·OpenCode 같은 "에이전트 하네스"를 격리된 클라우드 샌드박스에서 각자 Git 브랜치로 돌리고, 실행 중인 세션을 맥과 클라우드 사이로 옮기게 하는 데스크톱 앱 + Rust 코어**다. README 첫 문장: *"Cloudroom runs any coding agent harness in the cloud. Claude Code, Codex, Pi, OpenCode, and others run as their own CLIs, each in an isolated sandbox with its own Git branch. A running session can move between your Mac and the cloud."*
- **나누는 방식**(README): 하네스는 자기 에이전트 루프·도구·로그인을 그대로 갖고, **Cloudroom core(Rust 서비스)** 가 샌드박스·프로세스·큐·기록·복구를 맡는다. README는 *"7 harnesses run this way today, over 4 native protocols"* 라고 적는다. `core/docs/harnesses.md`에 어댑터 절이 있는 이름은 **Claude Code, Codex, Pi, Cursor(구현 프리뷰), OpenCode, OpenClaw, Droid, Kimi Code, Antigravity, Agent Zero, omp** 다 — README의 "7개"가 어느 7개인지는 문서가 일일이 표로 밝히지 않는다. 사이트의 클라우드 목록에는 Claude Code·Codex·Cursor·OpenCode·Pi·Hermes·Devin·Droid·fx·OpenClaw가 올라 있지만, 이 글에서 각각의 구현 수준을 확인한 것은 문서에 절이 있는 것들뿐이다.
- **Teleport**: core가 하네스의 **네이티브 세션 기록**을 그대로 보관해서, 실행 중인 세션을 얼려(freeze) 기록을 옮겨 반대편에서 같은 채팅·모델·강도(effort)로 이어 돌린다(README·v209 릴리스 노트). v209에는 **"컴퓨터가 자고 있어도 Cloud 스레드가 필요할 때는 비용 없이 기다렸다가 깨어나면 스스로 이어 간다"** 는 변경이 들어왔다.
- **구성**: 이 저장소에 `gui/`(데스크톱 앱 — [get-bb/bb](https://github.com/get-bb/bb) 기반), `core/`(Rust 1.89+ 서비스 — 샌드박스·큐·기록·복구), `skills/`(모든 Cloudroom 에이전트에 딸리는 스킬: `deepapi`·`browser-harness`·`create-loop`·`risky-changes`·`malware-scan`·`self-archive`·`storage`·`hosting`·`file-tree`·`adr-verbatim`·`decisions`·`setup-help` 등), 문서(`core/docs/`의 `api.md`·`harnesses.md`·`session-lifecycle.md`·`storage.md`·`observability.md`·`dashboard.md`)가 들어 있다.
- **로그인 처리**(`harnesses.md` 직접 확인): Claude는 **Connect Claude** 로 Anthropic 브라우저 로그인을 승인한 뒤 일회용 코드를 연결 패널에 넣으면 core가 네이티브 CLI에 넘겨 VM에서 토큰을 교환·갱신한다("토큰은 GUI나 core API를 거치지 않는다"). Codex는 공식 **device-code** 흐름이고, ChatGPT 보안 설정에서 device-code 로그인이 필요할 수 있으며, 파일로 된 ChatGPT 로그인을 가져오는 `codex_auth_import`(64 KiB 이하)도 있다. Pi는 첫 실행 설정에 동의해야 맥의 `~/.pi/agent/auth.json` 프로바이더를 동기화한다. Cursor는 키를 `.cursor/cloudroom-api-key`에 비공개 저장하고 자식 프로세스에만 `CURSOR_API_KEY`로 넘긴다.
- **Command Guard**: 새 Codex·Pi·Claude 실행에는 셸 명령 가드가 **기본으로** 붙는다(루트·홈 삭제, 디스크 와이프, fork 폭탄 등 차단; 세션 생성 시 `command_guard_enabled: false`로 끔). 문서 스스로 *"regex-based accident prevention, not a sandbox"* 라고 못 박는다.

### 3-2 규모·상태 (직접 확인)

| 항목 | 값 |
|---|---|
| 스타 / 포크 / 열린 이슈 / 워처 | **2,758** / 421 / **131** / 18 |
| 라이선스 | **Apache-2.0** (`NOTICE`에 기반 GUI BB의 MIT 고지) |
| 기여자 수 | **4명** (`contributors` API) |
| 주 언어 / 저장소 크기 | TypeScript · `size` 57,312 KB — 약 **56 MB** |
| 저장소 생성 | 2026-09-17 18:56 UTC (약 3개월) |
| 최근 커밋 / 최근 푸시 | **2026-12-18 20:26 UTC** `92aaba9` "Publish GUI v209 and core 0.1.166" / 2026-12-18 21:02 UTC |
| 최근 릴리스 | **gui-v209** (2026-12-18 21:02 UTC, 자산 11개: `Cloudroom-v209-arm64.dmg` 242,802,678 B ≈ 232 MB, `arm64.zip` 237,480,933 B, `x64.exe` 157,927,256 B, `x86_64.AppImage` 175,785,864 B, blockmap·yml·`SHA256SUMS.txt`) · **core-v0.1.166** (12-18 20:35 UTC) · gui-v208 (12-17 23:40 UTC) · gui-v207 (12-17 12:50 UTC) · gui-v206 (12-17 00:37 UTC) |
| 오늘 트렌딩 | TypeScript 목록에 **+94** (08:2x KST 목록) |
| 홈페이지 | https://www.cloudroom.dev — HTTP 200 ("Free and open source. No account needed.") |

- **이틀에 앱 릴리스 4개**. v206(12-17 00:37 UTC)→v209(12-18 21:02 UTC)로 커밋 메시지가 전부 "Publish GUI v… and core 0.1.…"다. 0.1.x 번호와 맞물려 "지금 받는 버전을 고정한다"는 전제가 필요하다.
- **X 반응**: 작성자 @DavidOndrej1(12-17 14:23 UTC)가 "Download Cloudroom for free"로 공개했고, 12-18 21:07 UTC 중국어 AI 라운드업(@lunkertw)이 "GitHub 今日 … davidondrej/cloudroom (+94)"로 올렸으며, @shenge13993(23:21 UTC)은 "맥과 클라우드 사이에서 세션을 옮긴다(Teleport), 자체 호스팅 지원, 2,757성"으로 요약했다. @jack226RE(15:37 UTC)는 "CloudRoom(무료 계정)을 CLI로 붙여 쓴다"고 적는다.
- **사이트 수치**: 사이트 첫 화면은 자신을 "오픈소스 클라우드 에이전트"로 소개하고, "같은 개발자의 4주간 GitHub 기여가 84% 늘었다"는 자체 측정 문구·"Red Hat·McKinsey·EY·NTT DATA·Luma Labs" 로고를 띄운다. **이 수치들은 회사가 사이트에 적은 값**이고 이 글이 확인한 것이 아니다.

### 3-3 설치와 첫 스레드

```sh
# 1) 데스크톱 앱 — Releases에서 받는다 (macOS Apple Silicon: v209 arm64.dmg, 서명·공증됨)
#    Linux x64: AppImage(실행 권한 부여, FUSE 오류 시 libfuse2t64) / Windows 11 x64: exe(사용자 설치, Git for Windows 필요, 아직 미서명)

# 2) core를 직접 호스팅하려면 (Ubuntu 24.04)
curl -fsSL https://cloudroom.dev/install.sh -o install.sh
sudo bash install.sh
#  → 앱에서 서버 URL과 토큰으로 연결 (core/docs/setup.md)

# 3) 소스에서 빌드 (core는 Rust 1.89+)
cd core && cargo build --locked --release && cargo test --locked --all-targets
```

- 앱을 열고 **Connect Claude**(브라우저 승인 → 일회용 코드를 연결 패널에 입력) 또는 **Connect Codex**(device-code)로 로그인하면, 로컬 스레드(내 프로젝트 폴더·worktree)는 무료로, 클라우드 스레드는 크레딧으로 돌린다. CLI(`room-cli`)로도 login·provider 설정을 할 수 있다.
- 지원 플랫폼은 **Apple Silicon 맥(macOS 13+)·Linux x64·Windows 11(x64)**(README·릴리스 노트). Windows exe는 아직 서명되지 않아 SmartScreen이 뜨면 "More info → Run anyway"를 안내하고, macOS dmg는 Apple 서명·공증됐다고 릴리스 노트에 적혀 있다.

### 3-4 왜 쓸 만한가

- **"에이전트가 한 터미널에 묶이고 컴퓨터가 자면 멈춘다"는 문제를 직접 겨눈다.** README의 동기: Claude Code on the web은 Claude Code만, Codex cloud는 Codex만 돌린다. Cloudroom은 하네스를 그대로 둔 채 샌드박스·큐·기록·복구를 떼어 맡아, **여러 하네스를 같은 방식으로** 굴리고 세션을 다른 컴퓨터로 옮긴다.
- **실험적 선택지가 아니라 "자체 호스팅 + 공개 API"로 열려 있다.** `core/`는 Rust 단일 서비스이고 HTTP API·세션 수명주기·저장소·관측성 문서가 공개돼 있다. 호스팅(cloudroom.dev)이 싫으면 Ubuntu 24.04 서버 한 대에 같은 core를 설치해 앱의 서버 URL·토큰으로 붙는다. 회사 코드에 쓸 때 이 선택지가 큰 차이다.
- **로그인·키가 GUI를 지나가지 않는다.** Claude 토큰은 VM의 네이티브 CLI가 보관·갱신하고 GUI·core API는 상태만 본다. Codex·Pi·Cursor도 각각 device-code·동기화·비공개 키 파일로 분리돼 있다. 셀프호스트에서 API는 HTTPS 뒤에 둘 때까지 localhost에만 듣고 모든 요청에 비밀 토큰이 필요하다(README Security).
- **에이전트가 딸고 가는 스킬 세트가 있다.** `skills/`에 deepapi(웹 검색·스크래핑·이메일·SEO 등), browser-harness, create-loop, risky-changes, malware-scan, self-archive, storage, hosting 등이 들어 있다. "클라우드 샌드박스 안에서 스스로 헤매지 않게" 미리 붙여 둔 기본기다.
- **요금 구조가 이해하기 쉽다.** 로컬 스레드·로컬 worktree·무제한 로컬 에이전트는 **무료**, 클라우드만 **Cloud Credits** — 무료 플랜은 **1,000 크레딧(일회성, 약 10시간 분량)**, Pro **$50/월**(매달 55,000+10% 크레딧, 동시 에이전트 5→50, 활성 루프 2→20, 보관 7일→1년), Super $150/월, Ultra $500/월. "AI 사용료는 내 Claude·Codex 구독에 남고 Cloudroom은 AI에 마크업을 붙이지 않는다"고 사이트가 적는다(12-19 08:2x KST 읽음).

### 3-5 주의점

- **클라우드가 무료가 아니다.** 무료 1,000 크레딧은 **일회성**이고 "에이전트 작업 1시간당 약 100 크레딧"이 사이트의 기준이라 약 10시간이면 바닥난다. 그 뒤 클라우드 스레드는 Pro **$50/월**부터다. 클라우드의 AI 토큰은 내 구독·키에서 나가지만, 크레딧은 그와 별도로 샌드박스 컴퓨터 값이다. 셀프호스트 core를 직접 서버에 올리면 호스팅 요금은 없어지지만 서버·설치·업데이트는 본인 몫이다.
- **에이전트가 승인 프롬프트 없이 돈다.** README Security: *"Agents run without approval prompts, so give each trusted user their own machine."* 기본 Command Guard는 정규식 기반 사고 방지일 뿐 샌드박스가 아니라고 `harnesses.md`가 스스로 말한다. 신뢰할 수 없는 저장소·프롬프트를 클라우드 스레드에 넣으면 명령이 그대로 실행될 수 있다.
- **기본으로 앱 사용 통계를 보낸다.** README: 앱 시작 횟수, 스레드·메시지 수, 토큰 합계, 플러그인 사용, 정제한 오류를 Cloudroom에 보내고 프롬프트·코드·파일은 보내지 않는다고 적는다. 끄려면 **Settings → General → Privacy & diagnostics**, `CLOUDROOM_TELEMETRY=false`, `DO_NOT_TRACK=1`. `pnpm dev` 개발 실행은 아무것도 보내지 않는다고 한다. 이벤트 목록은 `gui/apps/server/src/services/system/telemetry.ts`에 있다고 README가 밝힌다(이 글에서 파일을 직접 열어 대조하지는 않았다).
- **어카운트·구독을 클라우드에서 쓰는 것의 약관은 각자 확인해야 한다.** 사이트는 "이미 내는 Claude Pro/Max·ChatGPT Plus/Pro 구독을 그대로 쓴다"고 안내하지만, 각 벤더의 이용약관이 자동화 샌드박스에서의 사용을 허용하는지·계정 리스크가 있는지는 이 글에서 확인하지 않았다. 회사 계정·업무용 구독에 붙이기 전에는 특히 먼저 봐야 한다.
- **얇은 팀과 잦은 릴리스.** 기여자 4명, 열린 이슈 131건, 생성 3개월 차에 앱 릴리스가 이틀에 4개. Windows 빌드는 아직 서명 전이고 Linux는 Ubuntu 24.04+·현행 Arch 기준이다. 맥도 **Apple Silicon만** 지원(인텔 맥 미지원)이다. 2,758 스타로 이미 커뮤니티가 붙었지만, 회사 인프라에 넣는다면 버전을 고정하고 업데이트 노트를 읽는 게 안전하다.
- **README의 "7개 하네스"가 어느 7개인지는 문서에 표로 없다.** 문서 절과 사이트 목록에 이름이 더 많아(OpenCode·OpenClaw·Droid·Kimi Code·Antigravity·Agent Zero·omp·Hermes·Devin·fx 등) "무엇이 실제로 어디까지 완성됐는지"는 어댑터별 시험 상태를 따로 봐야 한다. Cursor는 문서 제목부터 "implementation preview"다.

---

## 4. anarlog — 봇 없이 기기 소리로 받아 적는 로컬 우선 회의록, 그리고 로컬 MCP

**저장소**: https://github.com/fastrepl/anarlog · **사이트**: https://anarlog.so · **분류**: agent-workflows · **만든 곳**: fastrepl (이전 이름 Hyprnote, 잠깐 char를 거쳐 anarlog)

### 4-1 무엇인가

- **회의에 봇을 들이지 않고 기기 소리를 받아 적어, 전사·요약·검색을 로컬 우선으로 하는 오픈소스 회의 메모장**이다. README: *"anarlog is an open-source alternative to Granola. It takes notes in your meetings without sending a bot to join the call: it listens to your device audio, can transcribe on your machine, and keeps your notes in a local SQLite database."*
- **무엇이 어디서 도나**(README 표 직접 확인): 오디오 캡처·녹음은 **내 기기**, 전사는 **온디바이스 모델·로컬 서버·내가 고른 프로바이더**(Anarlog Cloud는 선택), 노트·전사 저장은 **로컬 SQLite + 로컬 파일**, 요약·채팅은 **로컬 모델·내 API 키·선택적 Anarlog Cloud(미국)**, 동기화는 **Pro 없으면 로컬만**(Pro는 CloudSync가 기본 켜짐, 암호화 설정이 끝나면 시작, Settings → Notes and sync에서 끔).
- **핵심 기능**(README·2.0.20 변경 노트): 봇 없이 기기 오디오 캡처, 온디바이스 라이브 전사(**Soniqo·Apple Speech — 지원되는 Apple Silicon 맥**) 또는 **Whisper 배치 전사**(Apple Silicon·Windows·Linux; x86-64는 AVX2·FMA·F16C·BMI2 필요), Ollama·LM Studio 같은 OpenAI 호환 로컬 서버로 요약·채팅, Markdown 내보내기, 회의 노트·전사·참석자·폴더, 통화 감지(Teams 헬퍼 프로세스·화면 공유 포함), 마이크 받아쓰기(dictation), 다국어(2.0.20에서 러시아어 완역, 한국어 등 비라틴 문자 타임스탬프 이동 크래시 수정).
- **Anarlog 2.0은 UI를 GPUI(Rust)로 다시 쓴 버전**이다(README "Anarlog 2.0: rebuilt in GPUI"). README가 밝힌 macOS 측정(1.4.35 → 2.0): 노트 5,000개 목록 **콜드 런치 4,404.8 ms → 248.7 ms**, 유휴 메모리(창 표시) **985.1 MiB → 52.2 MiB**(저장소 주장, 리눅스·윈도 결과와 주의점은 블로그에 있다고 함). 같은 로컬 SQLite를 그대로 쓴다.
- **CLI 겸 로컬 MCP 서버**: `anarlog` 실행 파일 하나가 CLI이자 로컬 MCP 서버다. **데스크톱 앱의 로컬 DB를 읽어** 에이전트가 클라우드 계정 없이 회의록을 검색·열람한다. 설치 경로는 **Settings → Integrations → Advanced → CLI & MCP**(직접 다운로드 빌드), Mac App Store 빌드에는 없어 `cargo install --locked --path apps/cli`로 직접 빌드해야 한다. MCP 연결(stdio):

```json
{ "mcpServers": { "anarlog": { "command": "anarlog", "args": ["mcp"] } } }
```

  README: *"The local server opens no port and sends no meeting data to Anarlog's servers."* 저장소에는 `skills/anarlog`(CLI·MCP용 공개 에이전트 스킬)도 있다.
- **12-18 21:54 UTC 2.0.20의 새 기능**(README·`packages/changelog/content/desktop/2.0.20.md`): 다른 앱이 마이크를 쓰기 시작하면 "녹음을 깜빡했나요?" 묻고 **5초 카운트다운 뒤 녹음을 시작**(기본 켜짐; Settings → Meetings → Recording → "Record calls automatically in new notes"로 끔), **Scaleway**(자체 API 키, `api.scaleway.ai`)·**Zoom Scribe**(Zoom AI Services API 키) 프로바이더 추가, **"Summarize meetings automatically"(자동 요약) 스위치 신설 — 기본 켜짐**.

### 4-2 규모·상태 (직접 확인)

| 항목 | 값 |
|---|---|
| 스타 / 포크 / 열린 이슈 / 워처 | **10,539** / 884 / **22** / 36 |
| 라이선스 | **MIT** (커뮤니티 앱; `enterprise/**`는 상용 — `LICENSING.md`) |
| 기여자 수 | **30명** (`contributors` API) |
| 주 언어 / 저장소 크기 | Rust · `size` 962,438 KB — 약 **940 MB** |
| 저장소 생성 | 2024-12-09 02:51 UTC (약 2년; Hyprnote → char → anarlog) |
| 최근 커밋 / 최근 푸시 | **2026-12-18 22:09 UTC** `a1a15e7` "chore(packaging): publish Linux packages for 2.0.20" / 2026-12-18 22:14 UTC |
| 최근 커밋 (앞 5건) | 12-18 22:09 리눅스 패키지 배포 · 18:17 desktop 2.0.20 준비 · 18:16 녹음 중 Scaleway 업로드 고지 수정 · 15:53 토스트 모서리·헤더(#8994) · 03:08 녹음 안 된 노트의 카운트다운 제안(#8970) · 02:20 EU 회의록의 미국 CLOUD Act 적용 설명(#8993) |
| 최근 릴리스 | **desktop_v2.0.20** (2026-12-18 21:54 UTC, 자산 14개: macOS aarch64/x86_64 dmg, Linux aarch64/x86_64 AppImage·deb, Windows x64 setup exe + 각 sha256) · desktop_v2.0.19 (12-17 12:59 UTC) · .18 (12-16) · .17 (12-15) · .16 (12-14) · .15 (12-13) |
| 오늘 트렌딩 | Rust 목록에 **+16** (08:2x KST 목록) |
| 홈페이지 | https://anarlog.so — HTTP 200 · https://anarlog.so/download — HTTP 200 |

- **증가 폭은 작았지만 반응은 넓었다.** 12-18 16:11~23:00 UTC X에 게시물이 여러 건 올라왔다: @Lann330(16:11 UTC, "봇 없음·Rust 2.0·CLI 겸 로컬 MCP"), @ll685998568638(18:08 UTC, 2.0 GPUI 수치), @ieddysun(18:51 UTC, 중국어 "봇 없는 로컬 회의록"), @FReza1984(21:08 UTC), @1Vil0p(22:30 UTC, 한국어 "통화에 봇 0명"), @GitHubGPT(22:39 UTC, "⭐ 10,525 🍴 883"), @yaro360(23:00 UTC, "+16 stars today"). 12-18 하루에 이름을 anarlog로 바꾸고 2.0.20을 낸 것이 겹쳤다.
- **이름 이력**: Hyprnote → 잠깐 char → anarlog. `github.com/fastrepl/hyprnote`는 지금도 anarlog로 200 리다이렉트된다. fastrepl은 별도로 AI 할 일 메모장 char.com을 운영한다고 README가 적는다.
- **저장소는 열려 있지만 GitHub Issues·Discussions는 꺼 두었다**(README). 버그·요청은 Discord(`anarlog.so/discord`)로 받고, 외부 PR은 환영한다.

### 4-3 설치와 첫 회의

```sh
# macOS 15+ (Apple Silicon·Intel)
brew install --cask anarlog
# 또는 anarlog.so/download 의 DMG / GitHub Releases + SHA-256 체크섬

# Linux (베타): 서명된 APT 저장소(Debian·Ubuntu), AppImage/.deb, Arch PKGBUILD
# Windows 11 x64 (베타): 설치 파일 또는 Microsoft Store
```

- 첫 실행에서 녹음 시작 → **Settings → AI**에서 전사·요약 경로를 고른다(온디바이스 모델·로컬 서버·내 API 키·Anarlog Cloud 중 선택). CLI·MCP를 쓰려면 **Settings → Integrations → Advanced → CLI & MCP**에서 `anarlog`를 설치하거나 소스에서 `cargo install --locked --path apps/cli`.
- 소스에서 개발·빌드: Node 22+·pnpm 11.1.1·Rust(`rust-toolchain.toml`)·process-compose 1.122.0+, Apple Silicon은 Xcode의 Metal Toolchain 컴포넌트 필요. `pnpm install --frozen-lockfile` → `pnpm dev:desktop`(또는 `pnpm dev:web`).

### 4-4 왜 쓸 만한가

- **"봇이 회의에 들어오는" 불편함과 "회의록이 클라우드에만 있는" 문제를 한 번에 피한다.** 참가자 목록에 아무것도 뜨지 않고, 노트·전사·녹음이 로컬 SQLite와 로컬 파일에 남아 Export Markdown도 된다. 봇 없는 지향은 Granola도 같지만, anarlog는 **소스가 MIT로 공개**되고 **로컬 전사·로컬 요약**(온디바이스·Ollama·LM Studio)이 선택지로 있다. README의 비교표도 Granola·Otter가 앞선 부분(Otter Notetaker가 내가 안 온 통화에 참석, Granola의 공유 워크스페이스, 두 회사의 SOC 2 Type II)을 먼저 인정한 뒤 anarlog의 자리를 적는다.
- **에이전트와 바로 이어진다.** `anarlog mcp`가 로컬 DB를 stdio로 읽고, 포트를 열거나 Anarlog 서버로 회의 데이터를 보내지 않는다(README). "지난주 그 고객 통화에서 뭐라고 했나"를 클라우드 계정 없이 코딩 에이전트에게 물을 수 있는 구조라, 12-11 Hindsight·12-10 Context Mode 같은 "에이전트 기억" 글과 같은 줄에 놓인다.
- **2.0의 GPUI 재작성이 체감을 바꿨다**(저장소 주장): 콜드 런치 4.4초→0.25초, 유휴 메모리 985 MiB→52 MiB. Tauri+시스템 WebView를 버리고 네이티브 Rust UI로 간 것이라, 매일 여는 회의록 앱에서 차이가 크게 나는 항목이다.
- **기능이 회의록 하나에 그치지 않는다.** 통화 감지·자동 녹음 카운트다운·마이크 받아쓰기(dictation)·화자 라벨 편집·폴더·공유 링크·알림 음/조합·타임스탬프 이동까지 들어가 있고, 프로바이더도 온디바이스(Soniqo·Apple Speech·Whisper)부터 Soniox 6·Deepgram Nova 3·ElevenLabs Scribe v3·AssemblyAI STT 3.7·Gemini 3.5 Transcribe·Amazon Bedrock·Scaleway·Zoom Scribe까지 넓다. 요약은 BYO 키·로컬 서버·Anarlog Cloud(최신 Claude Sonnet 별칭을 OpenRouter로) 중 고른다.
- **모노레포가 플랫폼 전체를 덮는다**: `apps/desktop-gpui`(Rust), `apps/cli`(CLI·MCP), `apps/mobile`(iOS·Android 소스), `apps/watch/apple`(watchOS), `crates/*`(오디오 캡처·전사·화자 분리·저장), `skills/anarlog`(에이전트 스킬). 주말에 iOS 알림이나 모바일 연동을 붙이려는 사람에게는 이 구조 자체가 참고가 된다.

### 4-5 주의점

- **2.0.20의 새 기본값 두 개가 "기본 켜짐"이다.** ① **마이크를 다른 앱이 쓰기 시작하면 5초 뒤 자동으로 녹음을 시작**한다(이전에 녹음 안 된 노트를 보고 있을 때). 설정에서 끄면 된다. ② **자동 요약이 기본 켜짐**. 변경 노트는 이렇게 경고한다: *"If your transcription runs in the cloud, through Anarlog or a provider you set up, audio from a recording the countdown starts is sent there just as if you'd clicked Record."* — 클라우드 전사를 쓰는 사람은 이 기본값을 먼저 확인해야 한다.
- **개인정보 보장 수준은 "로컬"을 고를 때 나온다.** Pro는 **CloudSync가 기본 켜짐**(설정에서 끔). Anarlog Cloud(호스팅 AI·동기화·공유)는 **미국**에서 돌고, README 스스로 *"anarlog claims no SOC 2, ISO 27001, or HIPAA, and its optional cloud runs in the US"* 라고 적는다. 12-18 커밋에는 "EU 회의록이 미국 CLOUD Act 사정권에 남는 경우를 설명"이라는 항목도 있다. 회사 기밀이 오가는 회의라면 온디바이스 전사·로컬 요약·CloudSync 끄기를 먼저 세팅해야 한다.
- **앱 분석은 PostHog, 크래시는 Sentry.** `apps/desktop-gpui/src/telemetry/EVENTS.md`에 따르면 이벤트는 **"Share usage data"가 켜져 있을 때만** PostHog로 가고, 전사·노트·오디오 내용, 회의 제목, 참석자 이름, 이메일, 파일 경로, 원시 오류 문구는 싣지 않는다고 적는다(허용 목록 밖의 속성은 클라이언트가 버리고 CI가 막는다고 함). Sentry는 "crash reporting is on"일 때 짝 이벤트 id가 붙는다. 기본 값이 켜짐인지는 이 글이 확인하지 않았다.
- **라이선스는 "커뮤니티 앱만 MIT"다.** `LICENSING.md`: `enterprise/**`는 **Anarlog Enterprise Commercial License**·Fastrepl과의 서면 계약이고, 나머지는 MIT. "enterprise 소스가 공개돼 있다고 MIT나 오픈소스가 되는 것이 아니다"라고 저장소가 직접 적는다. 기업용 고객 호스팅·관리·정책 기능이 필요하면 별도 계약이라는 뜻이다.
- **플랫폼 요구가 높다.** macOS **15 이상**. 라이브 온디바이스 전사(Soniqo·Apple Speech)는 **지원되는 Apple Silicon 맥**에서만 되고, Whisper 배치는 배치(비실시간)로 돈다. Intel 맥은 로컬 전사 서버나 외부 프로바이더를 골라야 한다. 리눅스·윈도는 베타다.
- **GitHub Issues·Discussions가 꺼져 있다.** 버그·기능 요청은 Discord로 받는다. 문제를 추적하거나 PR 협업을 하려는 사람은 이 창구가 없다는 점을 감안해야 한다.
- **저장소 크기 약 940 MB.** 모바일·웹·데스크톱·크레이트가 한 모노레포라 크다. 얕은 클론을 쓰는 게 낫다. 2.0.20 문서 날짜는 2026-12-19로, 이 글이 쓰는 시각과 하루 차이다.

---

## 5. 고르는 법

| 하고 싶은 것 | 고를 것 | 첫 행동 |
|---|---|---|
| 코딩 에이전트에게 론칭 필름·모션 그래픽·제품 데모를 만들게 하고 컷·소리·수출까지 검수하고 싶다 | **cinetic** | `npx skills add Leonxlnx/cinetic --skill cinetic-studio` → Python 3.10+·FFmpeg 확인 → `$cinetic-studio`로 브리프 |
| Claude Code·Codex를 클라우드 샌드박스에서 여러 개 돌리고, 맥이 자거나 다른 컴퓨터에서도 세션을 이어 가고 싶다 | **cloudroom** | cloudroom.dev 또는 Releases에서 앱 설치 → Connect Claude/Codex → 로컬 스레드로 먼저, 클라우드는 1,000 크레딧 확인 후 |
| 회의록을 봇 없이·로컬에 남기고, 코딩 에이전트가 지난 회의를 검색하게 하고 싶다 | **anarlog** | `brew install --cask anarlog` → Settings → AI에서 온디바이스/로컬 경로 확인 → Settings → Integrations에서 CLI·MCP 설치 |
| 회사 노트북에서 서버를 직접 돌리고 싶다 | **cloudroom 셀프호스트** | Ubuntu 24.04에 `install.sh` → 앱에 서버 URL·토큰 연결 → API는 HTTPS 뒤에 |
| 내 구독을 여러 클라우드/로컬 모델로 열어 두고 싶다 | (어제 글) **magpie** | 12-18 글 참고 |

- **진입 난이도 순**: cinetic(명령 한 줄, Python·FFmpeg만 있으면 첫 효과·페이스 리뷰까지) → anarlog(설치 후brew 한 줄, 첫 녹음부터 로컬에서) → cloudroom(앱 + 구독 로그인 + 크레딧·샌드박스 이해).
- **"오늘 바로 값어치가 나오는 것"은 cinetic**이다. 제품·앱·기능 업데이트를 짧은 영상으로 소개할 일이 한 번이라도 있으면 첫 브리프로 바로 쓸 수 있다. 다만 **Remotion 킷으로 렌더하거나 4인 이상 회사에서 쓸 때는 Remotion 라이선스**를, 음악을 넣을 때는 **음원 약관**을 먼저 챙겨야 한다.
- **회사 업무에 붙일 때**: anarlog(커뮤니티 앱 MIT)는 로컬 경로로만 쓰면 조건이 단순하지만 SOC 2 등 인증이 없다는 점은 따로 봐야 한다. cloudroom은 Apache-2.0으로 셀프호스트가 가능하지만 **승인 프롬프트 없는 실행·기본 사용 통계·구독 약관**을 먼저 확인해야 한다. cinetic은 코드 라이선스(MIT)와 별개로 Remotion·음원·로고 권리를 확인해야 한다.
- **셋을 같이 쓰는 그림**: 클라우드 스레드(cloudroom)에서 에이전트가 만든 결과를 cinetic으로 30초 론칭 필름으로 굽고, 회의에서 정한 결정은 anarlog에 남아 로컬 MCP로 에이전트가 다시 읽는 식이다. 셋 다 "판단을 대신하지 않고, 판단에 필요한 재료·권한 경계·검수 기준을 붙여 주는" 쪽이다.

---

## 6. 오늘 함께 떠 있었지만 뺀 것

- **이미 다룬 저장소가 오늘 트렌딩 상단을 채웠다**: **mattpocock/skills**(전체 +1,242)·**openai/plugins**(+1,117)·**shanraisshan/claude-code-best-practice**(+1,179)·**obra/superpowers**(+715)·**google-gemini/gemini-skills**(+711)·**stablyai/orca**(TS +2,868)·**pbakaus/impeccable**(Rust +429)·**garrytan/gstack**(+235)·**Nutlope/hallmark**(CSS +258)·**yetone/magpie**(Go +341) — 12-04~12-18 글에서 다룬 것들이다.
- **commaai/openpilot**(+715)·**anomalyco/opencode**(Rust +406)·**aquasecurity/trivy**(Go +320)·**gofiber/fiber**(+246)·**trycua/cua**(Rust +139, MIT·스타 36,335, 컴퓨터 사용 에이전트 드라이버)·**unitycatalog/unitycatalog**(Java +112, Apache-2.0·스타 3,992)·**yikart/AiToEarn**(TS +497, MIT·스타 30,298)·**danieldaeschle/rusty-teams**(Rust +315, MIT·스타 3,250 — MS Teams 데스크톱 클라이언트)·**maboloshi/github-chinese**(JS +157)·**vllm-project/vllm-ascend**(+30)·**NVIDIA/physicsnemo**(+37) — 기존 저장소·프레임워크가 다시 올라온 것.
- **antirez/ds4 — DwarfStar**(MIT, **스타 24,717**·포크 2,438, C, 2026-05-06 생성, 12-18 18:00 UTC 푸시, 오늘 C 목록 +42, 열린 이슈 932) — Redis를 만든 Salvatore Sanfilippo의 **DeepSeek V4 Flash·V4.1 Flash·GLM 5.x·Mistral 5·Qwen3.8 등의 로컬 추론 엔진**(Metal 우선, CUDA·ROCm; DeepSeek·GLM은 96 GB 이상 또는 SSD 스트리밍, Qwen Flash Next는 64 GB부터). 포함된 코딩 에이전트(ds4-agent)까지 12-18에 활발히 커밋됐다. 좋은 후보지만 12-09 oMLX·12-14 llmfit으로 **로컬 모델 실행 자리**를 이미 다뤘고, 세 번째 자리는 성격이 더 다른 anarlog에 내줬다. 다음에 단독으로 다룰 후보.
- **YishenTu/claudian**(MIT, 스타 16,324·포크 1,146, TypeScript, 12-18 12:55 UTC 푸시, 오늘 TS 목록 +11) — **Obsidian 볼트 안에 Claude Code·Codex·Grok Build·Antigravity CLI·OpenCode 등을 심는 Obsidian 플러그인**(볼트가 에이전트의 작업 폴더, 인라인 편집·위젯·세션 간 메시지·MCP). 완성도가 높지만 X 반응은 claudian 자체보다 "Obsidian + Claude Code" 일반론이었고, 오늘 셋(cinetic·cloudroom·anarlog)과 자리가 겹치지 않아 뺐다.
- **monid-ai/monid**(MIT, 스타 6,211·포크 847, TypeScript, 12-18 07:50 UTC 푸시, 오늘 TS 목록 +52, 열린 이슈 256) — **"에이전트 도구용 OpenRouter"**: 베이스 URL 하나·키 하나로 72개 이상 프로바이더의 2,000+ 도구(웹 검색·스크래핑·인물/회사·소셜·시장·영상·이미지·음성)를 부르고, 호출마다 `discover`가 가격·건강·p50/p95로 고른다. 어제 magpie와 비슷한 "게이트웨이" 자리라 뺐다.
- **lexmount/moli**(Apache-2.0, 스타 25,285·포크 746, Rust, 12-18 23:11 UTC 푸시, 오늘 Rust 목록 +37, 열린 이슈 1,264) — **에이전트용 헤드리스 브라우저**("Lite, Fast, High-Compatibility"). 12-08 Chrome DevTools MCP·12-14 wigolo와 자리가 겹치고 열린 이슈가 많아 뺐다.
- **ranxianglei/billion-context**(라이선스 `NOASSERTION`, 스타 9,534·포크 788, TypeScript, 12-18 23:15 UTC 푸시, 오늘 TS 목록 +47, 열린 이슈 2,131) — 한 세션을 수십억 토큰까지 이어 가게 하는 **컨텍스트 압축 플러그인**. 12-10 Context Mode·12-15 TokenEconomizer와 자리가 겹친다.
- **Tencent/LoopForge**(라이선스 `NOASSERTION`, 스타 6,930·포크 985, Go, 12-18 12:07 UTC 푸시, 오늘 Go 목록 +68, 열린 이슈 684) — CodeBuddy·Codex·Claude Code를 스크립트와 **사람 승인 게이트**로 엮어 돌리는 셀프호스트 워크플로. cloudroom과 비슷한 방향(에이전트 오케스트레이션)이라 셋에 넣지 않았다.
- **cloudflare/cloudflare-os**(Apache-2.0, 스타 12,099·포크 1,526, TypeScript, 12-18 23:16 UTC 푸시, 오늘 TS 목록 +24, 열린 이슈 274) — Cloudflare Workers 위의 **에이전트 워크스페이스**(문서·앱·에이전트). 12-06 DevOps 글에서 다룬 Cloudflare 도구와 겹치고, 이 글에선 저장소 설명 이상을 열어 보지 않아 뺐다. **awslabs/aidlc-workflows**(MIT-0, 스타 6,631, TypeScript, 12-18 22:46 UTC 푸시, +22)·**cloudflare/skills**(Apache-2.0, 스타 3,737, +24)·**MengTo/Skills**(MIT, 스타 10,884, HTML +81, 12-17 푸시 — 디자이너·빌더용 스킬 모음)도 확인만 하고 뺐다.
- **akitaonrails/ai-memory**(MIT, 스타 17,130·포크 1,350, Rust, 12-17 01:32 UTC 푸시, 오늘 Rust 목록 +39) — 코딩 CLI용 장기 기억·에이전트 간 인수인계. 12-11 Hindsight·12-07 업무일지 글로 이미 다룬 자리. **digitalsamba/agent-video-toolkit**(MIT, 스타 3,075·포크 530, Python, 12-18 23:21 UTC 푸시, Python 목록 +11) — 코딩 에이전트로 대본·보이스오버·음악·클립·렌더를 하는 툴킷이지만 오늘 증가 폭이 작고 cinetic과 영상 자리가 겹친다.
- **Wei-Shaw/sub2api**(LGPL-3.0, 스타 47,734·포크 10,411, Go, 12-18 22:13 UTC 푸시, 오늘 Go 목록 +75, 열린 이슈 4,108) — Claude·OpenAI·Gemini·Grok 구독을 한 중계로 묶는 중국어권 프로젝트. 12-18 magpie와 같은 "구독 풀링" 자리다. **0x4m4/hexstrike-ai**(MIT, 스타 15,292, Python, +521)는 150+ 보안 도구를 부르는 MCP 서버지만 마지막 푸시가 2026-08-03이라 오늘의 새것이 아니다. **robbietilton/Compositor**(MIT, 스타 19,280, Swift +28 — 맥용 포토샵 대안)·**mg-chao/snow-shot**(NOASSERTION, 스타 8,956, C++ +49 — 캡처·녹화)·**google-ai-edge/LiteRT-LM**(Apache-2.0, 스타 7,151, +18)·**getopenpost/openpost**(AGPL-3.0, 스타 1,163, +34 — 소셜 게시 예약)·**agentscope-ai/AgentTeams**(Apache-2.0, 스타 6,356, +8)도 확인만 하고 오늘 셋과 자리가 달라 뺐다.
- **X에서만 본 것**(저장소·공식 문서를 직접 열지 않아 뺐다): **Raycast Agents**(Mac용 별도 앱, ChatGPT·Claude 구독에 연결 — @willkerms 12-18 23:19 UTC)·**kepano의 Obsidian skills**(@danikkk_wqs·@3301nzt 12-16, "58.8K stars"라고 주장)·**GPT-Live-1.2·Gemini Helium·GPT-6.3 Astra Direct Mode** 같은 모델 소식(@n_route12·@peaks2314·@lunkertw 12-18)은 제품·모델 소식이라 오늘의 도구 셋에서 뺐다.

---

## 7. 참고 링크

- cinetic: https://github.com/Leonxlnx/cinetic · https://github.com/Leonxlnx/cinetic/releases/tag/v3.0.0 · `README.md` · `plugin.json` · `.claude-plugin/plugin.json` · `.agents/plugins/marketplace.json` · `skills/cinetic-studio/SKILL.md` · `skills/cinetic-studio/references/{tools,launch,type-and-vfx,effects,directing}.md` · `skills/cinetic/SKILL.md` · `skills/cinetic/kit/package.json` · `docs/setup.md` · `docs/studio.md` · `CHANGELOG.md` · `evals/studio.py` · `examples/jump` · `examples/launch` · `examples/loop` · Remotion 라이선스 https://www.remotion.dev/license
- cinetic X: @yaro360(https://x.com/yaro360/status/2134061277999730968) · @HM42094(https://x.com/HM42094/status/2134008089687069009) · @SISpotlight(https://x.com/SISpotlight/status/2134004646263869803) · @MarceloDevBR(https://x.com/MarceloDevBR/status/2134004931803709829) · @JohnxxWang(https://x.com/JohnxxWang/status/2133970630047674620) · @BestGithubRepos(https://x.com/BestGithubRepos/status/2133955946481070241) · @AshQuant_sol(https://x.com/AshQuant_sol/status/2133945320002224332)
- cloudroom: https://github.com/davidondrej/cloudroom · https://www.cloudroom.dev · https://www.cloudroom.dev/pricing · https://github.com/davidondrej/cloudroom/releases/tag/gui-v209 · `README.md` · `core/docs/harnesses.md` · `core/docs/api.md` · `core/docs/session-lifecycle.md` · `core/docs/storage.md` · `skills/*/SKILL.md` · `NOTICE`
- cloudroom X: @DavidOndrej1(https://x.com/DavidOndrej1/status/2133568673365262620) · @lunkertw(https://x.com/lunkertw/status/2134032838064496897) · @shenge13993(https://x.com/shenge13993/status/2134066557605015885) · @jack226RE(https://x.com/jack226RE/status/2133949772499431576)
- anarlog: https://github.com/fastrepl/anarlog · https://anarlog.so · https://anarlog.so/download · https://github.com/fastrepl/anarlog/releases/tag/desktop_v2.0.20 · `README.md` · `LICENSING.md` · `docs/models-and-providers.mdx` · `packages/changelog/content/desktop/2.0.20.md` · `apps/desktop-gpui/src/telemetry/EVENTS.md` · `skills/anarlog`
- anarlog X: @GitHubGPT(https://x.com/GitHubGPT/status/2134055955151175969) · @1Vil0p(https://x.com/1Vil0p/status/2134053613010067760) · @ieddysun(https://x.com/ieddysun/status/2133998480746263037) · @ll685998568638(https://x.com/ll685998568638/status/2133987777855541340) · @Lann330(https://x.com/Lann330/status/2133958413675897210) · @FReza1984(https://x.com/FReza1984/status/2134033083133579502) · @yaro360(https://x.com/yaro360/status/2134061282189820009) · @ainotesus(https://x.com/ainotesus/status/2133988259592110149)
- 같은 주제의 지난 글: 12-18 gemini-skills·magpie·Humanoit · 12-17 claude-code-best-practice·explainer-video·Physika · 12-16 Skill Seekers·Decepticon·Horizon · 12-15 TokenEconomizer·blender-skills·youtube-agent-skill · 12-14 claude-animated-shorts·wigolo·llmfit · 12-13 Concat·ARTEX·pixelcore · 12-12 Ponytail·Cloudflare security-audit·GenOffice · 12-11 tear·Hindsight·threejs-game-skills · 12-10 Context Mode·awesome-design-md·ffmpeg-skill · 12-09 Orca·oMLX·last30days · 12-08 AutoClip·Chrome DevTools MCP·Archify · 12-07 fframes·Forma·OpenUI · 12-06 Claude Code·Codex 인기 스킬·플러그인 · 12-01 Leonxlnx/taste-skill
