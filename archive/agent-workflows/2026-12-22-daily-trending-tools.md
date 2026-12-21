---
image: "https://flylikeb.github.io/archive/assets/covers/agent-workflows.webp"
title: "3D·게임은 스킬로 짓고 · 컴퓨터는 격리된 에이전트에게 맡기고 · 그 권한은 정책으로 막는 세 가지 — MengTo/Skills · NVIDIA NOCA · agent-governance-toolkit (2026-12-22)"
archive_category: agent-workflows
date: 2026-12-22
summary: "3D 씬·게임·랜딩 페이지를 만드는 스킬 310개를 공개한 MengTo/Skills(MIT, 스타 12,387, 오늘 HTML 트렌딩 1위·전체 15위 +550, 12개 카테고리 — 웹 디자인 117·게임 개발 52·3D 51·게임 전투 7·일러스트 15, 183개 agents/openai.yaml, 실행 가능한 demo/index.html 160개 — 일부 스킬은 Tripo3D·HeyGen·Muse Video 2·Seedream 등 외부 유료 모델·서비스에 의존하고, SKILL.md 안의 스크립트는 읽고 실행), 격리된 타깃 머신에서 데스크톱·브라우저·터미널을 조종하는 NVIDIA의 컴퓨터 사용 에이전트+CLI NVIDIA/NOCA(Apache-2.0, 스타 6,221, 오늘 Python 트렌딩 +3,053으로 목록 내 최대 증가, v0.0.1 12-16 공개 — Docker·Multipass·Ubuntu 24.04 VM·모델 API 키 필요, README 주장 OSWorld 2.1 83.0%는 부분 점수 포함이고 전체 성공은 44.4%, 연구용 실험 툴킷), 에이전트의 도구 호출·메시지·위임을 YAML 정책으로 실행 전에 막고 변조 방지 감사 로그를 남기는 microsoft/agent-governance-toolkit(MIT, 스타 6,819, 오늘 Python 트렌딩 +128, Claude Code 플러그인·MCP 게이트웨이 포함, PyPI 4.1.0·npm SDK 5.0.0 — 앱 미들웨어 계층이라 에이전트와 같은 프로세스 경계, OWASP Agentic Top 10 배지는 7개 완전·3개 부분) — 2026-12-22 08:18~08:50 KST에 저장소·라이선스·스타·릴리스·설치·주의점을 직접 확인했다. 같은 날 X에는 skills.sh 상위 순위가 악성 스킬로 채워졌다는 JFrog 보고(LeaderboardCoup)가 크게 퍼져, 스킬은 공식 저장소에서 받고 SKILL.md와 스크립트를 먼저 읽어야 한다는 경고를 함께 적었다."
tags: ["MengTo", "Skills", "DesignCode", "에이전트 스킬", "SKILL.md", "Claude Code", "Codex", "Cursor", "Three.js", "3D", "게임 개발", "랜딩 페이지", "MIT", "NVIDIA", "NOCA", "Open Computer Agent", "컴퓨터 사용 에이전트", "Computer Use", "OpenShell", "샌드박스", "Apache-2.0", "Microsoft", "agent-governance-toolkit", "거버넌스", "정책 엔진", "MCP", "MCP 게이트웨이", "감사 로그", "보안", "OWASP", "LeaderboardCoup"]
---

# 3D·게임은 스킬로 짓고 · 컴퓨터는 격리된 에이전트에게 맡기고 · 그 권한은 정책으로 막는 세 가지 — MengTo/Skills · NVIDIA NOCA · agent-governance-toolkit (2026-12-22)

- **무엇을 정리했나**: 2026-12-21~22 GitHub 트렌딩과 X에서 새로 당겨진 것 중, (1) **3D 씬·게임·랜딩 페이지를 만드는 에이전트 스킬 310개를 한 저장소에 공개한 쪽**(`MengTo/Skills`, DesignCode의 Meng To), (2) **격리된 타깃 머신에서 데스크톱·브라우저·터미널을 조종하는 NVIDIA의 컴퓨터 사용 에이전트 + CLI**(`NVIDIA/NOCA`), (3) **에이전트의 도구 호출·메시지 발송·다른 에이전트로의 위임을 YAML 정책으로 실행 전에 막고 감사 로그를 남기는 거버넌스 툴킷**(`microsoft/agent-governance-toolkit`) — 자리가 서로 겹치지 않는 셋을 골랐다.
- **확인 시각**: 2026-12-22 08:18~08:50 (KST) = 2026-12-21 23:18~23:50 (UTC). 스타·포크·열린 이슈·열린 PR·구독(워처)·라이선스·생성일·최근 푸시·최근 커밋·릴리스·태그·기여자 수·저장소 크기는 이 시각 `gh api`로 직접 읽은 값이고, 트렌딩 항목·'오늘' 증가분은 같은 시각 `github.com/trending`의 전체·TypeScript·Python·Rust·Go·JavaScript·HTML 일간 목록에서 읽었다. 기능·설치·주의점은 세 저장소의 README와 `LICENSE`·디렉터리 트리·`SECURITY.md`·`CHANGELOG.md`·`docs/LIMITATIONS.md`·빠른 시작 문서·Claude Code 플러그인 README·marketplace.json을 직접 열어 확인했고, PyPI·npm 메타데이터와 공식 문서 URL의 HTTP 상태도 같은 시각 확인했다.
- **표기**: **저장소 주장**은 README·문서·릴리스 노트에 적힌 값, **제3자**는 다른 사람이 써서 남긴 X 게시물·기사·블로그, **직접 확인**은 이 글에서 API·저장소 파일로 확인한 값이다. 성능·벤치마크 수치는 전부 **저장소가 밝힌 값**이며 이 글에서 재현한 것이 아니다.
- **X 검색은 이번 실행에서 정상 동작했다**(`xsearch`, 12-19~22 창). X는 후보를 찾고 반응을 보는 데만 썼고, 숫자·라이선스는 전부 저장소에서 다시 읽었다. X에서 본 값이 저장소 값과 다르면 저장소 값만 적었고, 틀린 인용이 보이면 바로잡아 적었다.
- **오늘의 배경 — 스킬 목록 자체가 공격면이 됐다는 보고**: 같은 날 JFrog Security Research가 **LeaderboardCoup** 보고를 냈다(12-21, Yair Benamou·David Cohen). 요지는 이렇다 — `skills.sh` 디렉터리의 Hot/Trending 상위가 **악성 스킬 약 9,100개**(무료 `surge.sh` 호스트 33곳의 가짜 스킬 3,778개 + GitHub `-kit` 저장소 448개의 스킬 5,327개)로 채워졌고, 각 스킬은 설치 시 스크립트를 바로 실행하라고 에이전트에 지시해 **Windows 정보 탈취 프로그램**(브라우저 비밀번호·쿠키, 지갑 확장 데이터, Steam·Roblox 세션)을 내려받게 한다. 보고 시점 기준 `#1 trending` 스킬은 진짜 `vercel-react-best-practices`를 흉내 낸 가짜였고, 디렉터리의 스캐너 배지(Safe)도 대부분 잡지 못했으며, macOS와 일반 Linux에서는 동작하지 않는다. **이 글의 셋을 포함해 오늘 스킬 이야기를 할 때는 "순위·설치 수·Safe 배지는 신뢰 근거가 아니다"를 전제로 깔아야 한다.**
- **중복 제외**: 이미 정리한 것은 뺐다 — 오늘 트렌딩 상단에 다시 올라온 **Leonxlnx/cinetic**(전체·TS 1위 +1,919, 12-19 글)·**google/GNM**(전체 2위·Python 1위 +1,826, 12-20 글에서 "3D 자리 겹침"으로 뺀 후보)·**openhackai/OpenHack**(+1,189, 12-20 글에서 뺀 후보)·**debpalash/VoiceStudio**(+1,738, 12-20 글에서 뺀 후보)·**fastrepl/anarlog**(+791, 12-19 글)·**affaan-m/ECC**(+605, 어제 12-21 글)·**1jehuang/jcode**(+454, 어제 글)·**HiveForensics-AI/knolo-core**(+471, 12-20 글에서 뺀 후보)·**deepseek-ai/3FS**(+482)·**google-research/harness2**(+935, 12-21 글에서 뺀 후보)·**p-e-w/heretic**(+912, 12-20 글에서 뺀 후보)·**kalil0321/reverse-api-engineer**(+337, 어제 글)·**tashfeenahmed/freellmapi**(+358, 12-21 글에서 뺀 후보)·**ag-ui-protocol/ag-ui**(+478, 12-20 글에서 뺀 후보)·**pascalorg/editor**(+178, 12-20 글)·**immich-app/immich**(+762)·**thedotmack/claude-mem**(+161 — 12-05·12-06 글에 이름이 나온 메모리 도구)·**TauricResearch/TradingAgents**(+110)·**CodebuffAI/freebuff**(+66)·**HKUDS/Vibe-Trading**(+302)·**NVIDIA/garak**(+647 — 12-06 글에서 다룬 LLM 취약점 스캐너)·**cathrynlavery/diagram-design**(+223, 기존 아카이브에 있음)·**pbakaus/impeccable**(+386, 기존 아카이브에 있음)·**JuliusBrussee/caveman**(+233, 12-20 글)·**ardia-browser/ardia**(+225, 12-20 글에서 뺀 후보)·**google-gemini/gemini-api-cli**(+74, 12-21 글에서 뺀 후보)·**SnailSploit/Claude-Red**(X · chinchoukou가 "오늘 트렌딩 9위"로 소개 — 12-21 글에서 보안 자리 겹침으로 뺀 후보). 12-08·12-09 트렌딩 메모에 이미 이름만 올렸던 **RinDig/icm-architect**(+438)·12-12 글에서 테스트된 하네스로 언급된 **can1357/oh-my-pi**(+111)·12-01 글 목록에 이름이 있던 **Jakubantalik/transitions.dev**(+103)는 오늘 후보로 다시 올랐지만 성격이 겹치거나 이력이 있어 6절로 내렸다.
- **성격**: 순위나 통계가 아니다. 24~48시간 안에 확인된 것 중 성격이 겹치지 않는 셋을 골라, "무엇을 대체하고, 어떻게 깔고, 어디서 깨지는지"만 적었다.

---

## 1. 한 줄 결론

- 셋은 서로 다른 자리에 놓인다. **MengTo/Skills는 에이전트의 '만드는 손'을 스킬로 주는 자리**(Three.js 3D 씬, 브라우저 게임, 랜딩 페이지, 픽셀 아트, 게임 VFX를 310개 `SKILL.md`로 쪼개 두고, 결과를 재현할 수 있게 실행 가능한 `demo/index.html`과 `PROMPT.md`를 같이 둠), **NOCA는 에이전트에게 '남의 컴퓨터 화면'을 통째로 맡기는 자리**(에이전트는 OpenShell 샌드박스 안에서 돌고, 별도의 우분투 타깃 VM 위의 computer·browser·terminal HTTPS 서비스를 통해 화면·브라우저·터미널을 조종; 모델 자격 증명은 샌드박스 밖 라우터가 쥠), **agent-governance-toolkit은 에이전트의 '권한'을 프롬프트 밖 코드로 옮기는 자리**(모든 도구 호출·메시지·위임 전에 YAML/OPA/Cedar 정책을 결정적으로 평가해 `GovernanceDenied`를 던지고, 감사 로그·신원·샌드박스·MCP 게이트웨이를 붙임).
- **라이선스**: MengTo/Skills는 **MIT**, NOCA는 **Apache-2.0**(NVIDIA가 쓴 코드 기준 — 저장소 안의 noVNC(MPL-2.0)·Babel(MIT)·Go 런타임(BSD-3-Clause)·컨트롤러 아카이브의 각 Python/Rust/Ubuntu 패키지(GPL/LGPL 등)는 제각기 약관 유지), agent-governance-toolkit은 **MIT**. 셋 다 OSI 승인 라이선스지만 NOCA는 번들 서드파티 라이선스 고지가 길고(저장소에 `THIRD_PARTY_NOTICES.md`·`third_party/licenses/`), AGT는 "공식 소스는 마이크로소프트의 GitHub·PyPI·npm·NuGet·crates.io뿐"이라고 못 박는다.
- **"값을 치르는 자리"가 셋 다 다르다.** MengTo/Skills는 **저장소·스킬 자체는 무료**지만, 스킬 안에서 쓰라고 안내하는 외부 모델·서비스(`Muse Video 2`, `Astra 6.3`, `Tripo3D`, `HeyGen Avatar 6`, `Seedream 5.5`, `Seedance 2.5`, `ElevenLabs`, `RunPod`, `Higgsfield`, `Fil` 등)는 각자 계정·요금이 붙는다 — **내가 쓰는 모델만으로 도는 스킬이 어느 것인지 SKILL.md에서 먼저 확인**해야 한다. NOCA는 **도구는 무료**지만 모델은 내 API 키(빠른 시작은 NVIDIA API 카탈로그 `build.nvidia.com`, 임의의 OpenAI 호환 엔드포인트 가능)로 돌리고, "모델 제공자가 API 요청 요금을 받을 수 있다"고 문서에 적는다. AGT는 **오픈소스·무료**이고 핵심 패키지는 "Azure/마이크로소프트 의존성이 0"(문서 주장, 엔터프라이즈 Azure 통합은 선택 패키지)이며 `agt doctor`로 확인하라고 적는다.
- **"오늘 뜬 것"의 근거가 셋 다 다르다.** MengTo/Skills는 오늘 **HTML 목록 1위·전체 목록 15위에 +550**으로 보이고, X에서는 12-21 20:11~23:10 UTC 사이에 @Aruc_N·@musen9527·@yaro360·@lunkertw(12/22 라운드업)·@kanta13jp1(검증글)·@archo5dev(비판)가 몰렸다. NOCA는 오늘 **Python 목록에 +3,053** — 같은 목록에서 증가분이 가장 크고(전체 목록에는 이 시각 안 보임), X에서는 12-21 21:49~22:40 UTC에 @Tyr_Nippon·@masa_aicoding·@Aiinplan·@hochulambo·@abdulahjalaly 등이 연달아 다뤘다. AGT는 오늘 **Python 목록에 +128**이고, X에서는 12-20 14:36 UTC~12-21 22:54 UTC에 @ResetTor·@Jonnyhlkw·@xxxdemo9·@ner0__chan·@FReza1984·@ll685998568638 등이 중국어·일본어·영어로 정리했다.
- **"오늘 바로 해 볼 수 있는 것"은 MengTo/Skills**다. git clone 뒤 원하는 스킬 폴더의 `SKILL.md` 하나만 Claude Code·Codex·Cursor에 물리면 되고(설치 스크립트 없음, 저장소도 "설치 안내는 선호 세팅이 굳어지면 추가"라고 적음), 3D·게임 쪽은 `demo/index.html`이 독립 HTML이라 브라우저에서 바로 열어 확인할 수 있다. NOCA는 macOS(애플 실리콘)에서 Docker(Colima)·Multipass·cosign·Ubuntu 24.04 VM·우분투 타깃·모델 라우트까지 세팅이 길고, AGT는 `pip install "agent-governance-toolkit[full]"` 뒤 `govern(my_tool, policy="policy.yaml")` 두 줄로 첫 걸음을 뗄 수 있다(Claude Code는 플러그인 마켓 한 줄).
- **유지보수 온도**: MengTo/Skills는 2026-02-03 생성, **기본 브랜치 커밋 12-21 09:29 UTC**까지 매일 이어지고(기여자 3명 — 사실상 한 명의 라이브러리), 태그·릴리스는 `bw`(12-01) 하나뿐이다. NOCA는 2026-07-21 생성, **12-21 21:16 UTC까지 당일 PR 5건 이상 머지**, **v0.0.1 첫 릴리스가 12-16**(닷새 전), 열린 이슈 32·열린 PR 6·기여자 6명이다. AGT는 2026-03-02 생성, **최근 커밋 12-20 19:33 UTC**(최근 10건 중 대부분 의존성 범프·수정), 최신 GitHub 릴리스 **v4.1.0(06-09)**, git 태그로는 **v5.0.0(07-27 커밋)**이 있고 **npm·Claude Code 플러그인은 5.0.0인데 PyPI 최신은 4.1.0**이다. 열린 이슈 73·열린 PR 134·기여자 167명.

| | MengTo/Skills | NVIDIA NOCA | agent-governance-toolkit |
|---|---|---|---|
| 하는 일 | 3D·게임·웹 디자인·일러스트·영상 워크플로 스킬 310개의 `SKILL.md` 모음 | 격리된 타깃 머신에서 데스크톱·브라우저·터미널을 조종하는 컴퓨터 사용 에이전트 + 관리 CLI | 에이전트 도구 호출·메시지·위임의 정책 강제, 신원·샌드박스·감사·MCP 보안 게이트웨이 |
| 형태 | 평범한 Markdown 폴더(`agent-skills/<category>/<skill>/SKILL.md`) + `demo/`·`scripts/`·`agents/openai.yaml` | Go CLI + Python 에이전트(Pydantic AI, 컨테이너 이미지) + 타깃 VM 컨트롤러 서비스 | Python 패키지 + TS/.NET/Rust/Go SDK + Rust 정책 런타임 + `agt` CLI + Claude Code 플러그인 |
| 스타 (12-22 08:3x KST) | **12,387** | **6,221** | **6,819** |
| 라이선스 | **MIT** (`LICENSE` © 2026 Meng To) | **Apache-2.0** (NVIDIA 코드 기준; 서드파티 별도) | **MIT** |
| 저장소 생성 | 2026-02-03 | 2026-07-21 | 2026-03-02 |
| 최근 커밋 (UTC) | 2026-12-21 09:29 | 2026-12-21 21:16 | 2026-12-20 19:33 |
| 최신 릴리스 | 태그 **`bw`** (12-01) · 자산 5개 | **v0.0.1** (12-16) · 자산 18개 | **v4.1.0** (06-09) · 태그 v5.0.0 (07-27 커밋) · PyPI 4.1.0 · npm SDK 5.0.0 |
| 오늘 트렌딩 | HTML **1위** · 전체 15위 **+550** | Python 목록 **+3,053**(목록 내 최대 증가) | Python 목록 **+128** |
| 요구 사항 | Claude Code·Codex·Cursor 등(평문 Markdown) | macOS 애플 실리콘·Linux·WSL2 + Docker·Multipass·cosign·Ubuntu 24.04 타깃 + 모델 API 키 | Python 3.10+ (README), Node 18+, .NET 8+, Go 1.25+, Rust 1.70+ |
| 한 줄 위험 | 310개 스킬·외부 유료 모델·서비스 의존·스크립트 포함·단일 저자 | 실험용 연구 툴킷·v0.0.1·무거운 VM 세팅·모델 요금·"벤치마크 ≠ 보안 평가" | 같은 프로세스 경계의 미들웨어·추론/결과는 못 막음·버전 드리프트(PyPI 4.1.0 vs npm 5.0.0) |

---

## 2. MengTo/Skills — 3D 씬·게임·랜딩 페이지를 만드는 에이전트 스킬 310개

**저장소**: https://github.com/MengTo/Skills · **사이트**: https://designcode.io (개인 사이트 https://mengto.com) · **분류**: agent-workflows(3D·게임·프론트엔드 디자인 스킬) · **만든 사람**: Meng To (`MengTo`, GitHub 팔로워 3,853·공개 저장소 29개, DesignCode에서 AI로 앱·게임 만드는 강의)

### 2-1 무엇인가

- README 첫 문장: *"These are the skills I open sourced from my landing pages, games and films. Give a linked `SKILL.md` to Codex, Claude Code or Cursor with the page or scene you want to build."* — **자기가 만든 랜딩 페이지·게임·필름에서 쓰는 방법을 `SKILL.md` 단위로 쪼개 공개한 디자이너용 에이전트 스킬 모음**이다. README가 스스로 "이 스냅샷은 열두 카테고리에 걸친 **310개 스킬**"이라고 적고, 저장소 트리에서 직접 세어도 `SKILL.md`가 정확히 **310개**였다(직접 확인: 트리 항목 3,570개, 잘림 없음).
- **카테고리별 규모(트리에서 직접 센 값)**:

| 카테고리 | 스킬 수 | 대표 스킬 |
|---|---:|---|
| `web-design` | **117** | `image-to-code`(페이지를 이미지로 먼저 디자인하고 코드로 재현), `no-ai-design-slop`, `threejs`·`gsap`·`tailwindcss`·`vantajs`·`cobejs`, `landing-page`, `pricing-page`, `fold-origami-lettering`, `ink-brush-heading` |
| `game-development` | **52** | `procedural-dungeons`(5종 바닥 생성과 경로 테스트), `game-bosses`(피할 수 있는 체인 보스 4종), `video-to-animations`(5초 클립을 플레이어블 동작으로), `pixel-game`·`pixel-game-shaders`·`animated-pixel-backgrounds`, `build-ultra-realistic-game-interiors`, `build-threejs-enemy-systems`, `test-playable-web-games` |
| `3d` | **51** | Room 07의 다섯 스킬(`build-a-cyberpunk-room`, `build-readable-3d-books`, `inspect-game-cartridges`, `model-retro-consoles`, `animate-a-station-sign`), `3d-ultra-realistic-water`, `3d-underwater-god-rays`, `3d-sky-background`, `3d-floorplan-intro`, `scroll-3d-scene-tour`, `hover-particle-dissolve`, `interactive-topography`, `3d-retina-resolution` |
| `codex` | **20** | `video-to-superprompt`, `html-to-interaction-prompts`, `stitched-full-page-capture`, `daily-ui-inspiration-capture`, `implement-fog-of-war`, `optimize-web-animations`, `publish-project-to-github`, `iterate-until-verified` |
| `illustration` | **15** | 손으로 쓴 SVG 일러스트 15가지 화풍(`illustration-flat`부터 `illustration-one-line`·`illustration-isometric-mono`·`illustration-vintage-emblem`까지), 카드 3장·팔레트·드로잉 킷·헤드리스 렌더러·린터 포함 |
| `video-editing` | **14** | `plan-youtube-tutorial`(30분 튜토리얼 계획), `review-video-scenes`, `project-to-tutorial-film`(완성 프로젝트→20~30분 4K60 튜토리얼), `making-of-film`, `techniques-short`, `short-twin-camera`, `weekly-project-roundup` |
| `procedural-film` | **9** | `direct-procedural-short-films`, `block-first-person-camera-motion`, `animate-human-and-robot-hands`, `render-eyewear-and-lens-distortion`, `light-photorealistic-threejs-sets` |
| `ui` | **9** | `black-liquid-glass`, `refract-liquid-glass`, `moss-glass-controls`, `shade-glass-button-press`, `audit-ai-design-slop`, `no-ai-design-slop`, `design-first-ui-prompting` |
| `game-combat` | **7** | `build-elemental-spells`, `fire-smoke-skill-vfx`, `ice-frost-skill-vfx`, `lightning-energy-skill-vfx`, `water-crystal-skill-vfx`, `game-dev-combat-animation`, `game-dev-combat-skill-polish` |
| `media` | **7** | `aura-asset-images`, `unsplash-asset-images`, `create-ai-avatar`, `digital-twin`, `html-explainer-video`, `html-reel`, `url-to-motion-design` |
| `workflow` | **6** | `create-project-history`(프롬프트·수정·도구·모델·자산을 비공개 `HISTORY.md`에), `release-threeui-demo`, `workflow-progress-screenshots`, `workflow-score-to-target`, `workflow-ship-change`, `workflow-threads-manager` |
| `mac-development` | **3** | `build-mac-app-with-threejs`(SwiftUI + WKWebView에 three.js), `reverse-engineer-devices-and-apps`, `3d-realism-with-dream-loop` |

- **폴더 계약**(README·`CLAUDE.md` 직접 확인): `agent-skills/<category>/<skill-name>/` 아래 ① `SKILL.md`(필수 — YAML 프런트매터 `name`·`description` + "언제 쓰나·워크플로·함정·레시피·확인 항목"), ② `REFERENCES.md`(링크만), ③ `ARTICLE.md`(긴 설명), ④ `assets/`, ⑤ `scripts/`, ⑥ `demo/`(독립 HTML `index.html` + 재현·리믹스용 `PROMPT.md` + 로컬 자산). 직접 센 값: **`agents/openai.yaml` 183개, `demo/index.html` 160개, `demo/PROMPT.md` 161개**.
- **대표 결과물**: 커버 페이지로 소개하는 Exuvia(커서를 따라오며 UI를 스캔하는 3D 로봇, 유리 버튼 위로 비가 고여 흐름), Folvra(먹으로 그린 풍경 위로 호버 시 잉크 드러내기), Saltmere(해안 관측소 — 3D 계측기·입자로 흩어지는 크레인·지형 지도, "프로토타입 30분, 완성까지 4일간 약 20시간 에이전트 시간"), Cloud Pass(Three.js 오토바이 무한 주행). 게임 쪽은 Diablo 풍 절차적 던전 ARPG **Rain Hollow**, 아이소메트릭 ARPG **Alderford**(7일 제작, `game-vfx`·`character-rig`·`aaa-realism-persistence` 3개 스킬), 브라우저 픽셀 소울라이크 **Halcyon**, 주행 게임 **Tideworks**, **Bellwater**(낚시·농사·요리), **Brackenmere** 등이 있다.
- **에이전트 지원**(README): **Codex** — 실행 전에 해당 `SKILL.md`를 읽고 저장소 지침은 `AGENTS.md`에; **Claude Code** — `CLAUDE.md`에서 스킬을 참조하거나 Claude 스킬 폴더로 복사하거나 `SKILL.md`를 작업 컨텍스트로 직접 열기; **Cursor** — 규칙·채팅 컨텍스트를 해당 스킬 폴더로 지정. 다른 에이전트도 "가장 좁게 맞는 스킬부터 읽고 단계·참조를 따른다"는 같은 계약을 쓴다. README에는 정식 설치 스크립트가 없고, "Codex·Claude Code·Cursor용 설치 안내는 선호 세팅이 굳어지면 추가"가 유지보수 아이디어로 남아 있다.

### 2-2 규모·상태 (직접 확인)

| 항목 | 값 |
|---|---|
| 스타 / 포크 / 열린 이슈 / 열린 PR / 워처 | **12,387** / 1,355 / **10** / 14 / 53 |
| 라이선스 | **MIT** (`LICENSE` © 2026 Meng To) |
| 기여자 수 | **3명** (`contributors?anon=1`) |
| 주 언어 / 저장소 크기 | HTML · `size` 142,246 KB — 약 **139 MB** · 기본 브랜치 `main` |
| 저장소 생성 | 2026-02-03 10:10 UTC |
| 최근 커밋 / 최근 푸시 | **2026-12-21 09:29 UTC** `e822e1e` "Link to DesignCode courses in the Skills introduction" / 2026-12-21 09:29 UTC |
| 최근 커밋 (앞 5건) | 12-21 09:29 소개에 DesignCode 강의 링크 · 12-20 12:27 컷 뒤에 사진이 다시 나타나는 것 표시 · 12-20 11:06 밀린 대사 보호·제안 컷을 단일 결정으로 · 12-20 11:05 타이밍 스크립트 아래 세 썸네일 유지 · 12-20 10:58 제안 대사 컷을 발표자·화면·수업 링크와 대조 |
| 최신 릴리스 | 태그 **`bw`** (2026-12-01 07:13 UTC, "Bellwater Post Town game development skills", 자산 5개) — 릴리스는 이것 하나 |
| 오늘 트렌딩 | **HTML 일간 목록 1위 +550** · 전체 목록 15위 |
| 사이트 | https://designcode.io HTTP 200 · 데모 https://threeui.com/exuvia HTTP 200 |

- **오늘의 X 반응(제3자)**: 12-21 20:11 UTC @Aruc_N은 "사이버펑크 방 Three.js 방을 5개 `SKILL.md`로 나눠 공개 — Claude Code·Codex에 주면 빛·재질·카메라 분위기를 재현하기 쉽다"고 소개했고, 20:40 UTC @musen9527은 "MengTo가 3D 씬·랜딩 페이지 경험을 `SKILL.md`로 오픈소스화 — Room 07의 3D 책 넘기기, 카트리지 집어 회전해 다시 꽂기는 실행 코드까지 들어 있다"고 적었다. 22:04 UTC @lunkertw의 12/22 라운드업은 "오늘 GitHub 스타 리더: MengTo/Skills(+550), deepseek-ai/3FS(+482)"라고 꼽았고, 23:01 UTC @yaro360은 "오늘 +462, 랜딩 페이지·게임·필름에서 오픈소스화"로 소개했다. 22:25 UTC @kanta13jp1은 Alderford의 3개 스킬을 직접 검증했다고 적는다 — "저장소 실재, MIT, `SKILL.md` 전체 310개, `game-vfx`의 전도 리졸버 `field.mjs`는 무수정으로 게임에 넣었고 동봉 테스트 7/7 통과, `video.md`의 영상→Three.js 재현 절차도 대체 영상 생성으로 따라 했다"며 "다만 원 제작에 쓴 Astra 6.3이 내 환경에 없어 제작 자체의 재현은 아니다"라고 한계도 적었다. 반대로 23:10 UTC @archo5dev는 `aaa-realism-persistence/SKILL.md`를 두고 "에셋 팩·상투적 요소를 짜맞춘 느낌이고 프롬프터의 기여가 보이지 않는다"고 비판했다. **스타·버전·면 수는 저장소·트리 값만 적었다.**
- **X의 "+550 리더"와 GitHub 목록의 증가분은 다르다.** 같은 시각 `github.com/trending`의 전체 목록 1위는 cinetic(+1,919), Python 목록에서 NOCA가 +3,053이었다. MengTo/Skills의 +550은 HTML 목록 1위·전체 목록 15위 기준이다.

### 2-3 설치와 첫 스킬

```bash
# 1) 스킬만 받기 — 별도 설치 프로그램이 없다(저장소를 clone하고 SKILL.md를 읽힌다)
git clone --depth 1 https://github.com/MengTo/Skills.git
cd Skills
find agent-skills -name SKILL.md | sort        # README가 말하는 "정본" 목록 (310개)

# 2) Claude Code — 스킬 폴더를 개인 스킬 디렉터리로 복사하거나 CLAUDE.md에서 참조
mkdir -p ~/.claude/skills
cp -R agent-skills/3d/build-a-cyberpunk-room ~/.claude/skills/
#    또는 CLAUDE.md에: "3D 방 작업은 agent-skills/3d/build-a-cyberpunk-room/SKILL.md 를 먼저 읽어라"

# 3) Codex — 해당 스킬 폴더를 저장소에 두고 AGENTS.md에서 안내, agents/openai.yaml 활용
#    예: agent-skills/game-development/game-vfx/ (SKILL.md · agents/ · references/ · scripts/)

# 4) Cursor — 규칙·채팅 컨텍스트를 원하는 스킬 폴더로 지정

# 5) 눈으로 확인 — demo/index.html은 독립 HTML이라 바로 열린다
python3 -m http.server 8765   # 저장소 루트에서 열고 demo/index.html 경로 접속
```

- **첫 스킬 고르기**: README의 "Skills from the cover"(Exuvia·Folvra·Saltmere·Cloud Pass)와 카테고리별 `README.md`(`agent-skills/3d/README.md`, `agent-skills/game-development/README.md`, `agent-skills/game-combat/README.md`, `agent-skills/illustration/README.md`, `agent-skills/workflow/README.md`, `agent-skills/mac-development/README.md`)가 "무엇을 만들 때 어느 스킬을 읽나" 표를 제공한다. 3D는 Room 07 다섯 스킬부터, 게임은 Rain Hollow 세 스킬(`game-bosses`·`video-to-animations`·`procedural-dungeons`)부터가 README의 추천 경로다.
- `SKILL.md`는 YAML 프런트매터(`name`, `description` — "언제 쓰는지"가 첫 문장에 들어감) + 절차·표·참조 링크 구조다. 예를 들어 `game-vfx/SKILL.md`는 "실제로 맞는 히트 찾기 → 패스별로 만들기(영상→three.js 경로·접촉과 타이밍·물 전도 규칙…)" 순으로 쓴다(직접 확인).

### 2-4 왜 쓸 만한가

- **"Three.js로 이런 장면·게임 기능을 어떻게 만드나"를 프롬프트 한 번이 아니라 절차로 남긴다.** 3D 51개·게임 개발 52개·게임 전투 7개는 전부 브라우저에서 도는 Three.js/WebGL 결과물 기준이고, 각 스킬 옆에 **독립 실행 `demo/index.html`과 재현·리믹스용 `PROMPT.md`**가 붙어 있어 "말로만 설명하는 스킬"보다 검증하기 쉽다(직접 센 값: `demo/index.html` 160개).
- **디자인 쪽은 "AI 슬롭"을 정면으로 다룬다.** `no-ai-design-slop`·`audit-ai-design-slop`이 UI의 흔한 AI 기본값을 막고 걷어내는 규칙이고, `image-to-code`는 페이지를 먼저 이미지로 디자인한 뒤 맞춰 짓게 한다. 12-01 `taste-skill`·12-10 `awesome-design-md`·12-17 `explainer-video`와 결이 같지만, 이 저장소는 **디자이너 한 명이 자기 실제 페이지·게임 제작 과정을 통째로 공개**한 쪽이다.
- **결과물의 화려함보다 "재현 가능한 단위"에 집중한다.** 스킬마다 `demo/index.html`·`PROMPT.md`·`references/`·`scripts/`를 두고, 일부는 테스트(`field.mjs` 동봉 테스트 7/7 — 제3자 검증)까지 들어 있다. `workflow-score-to-target`(10점 루브릭으로 채점→독립 심사→목표까지 반복)처럼 작업 루프 자체를 스킬로 만든 것도 있다.
- **이전 글과의 차이**: 12-11 **threejs-game-skills**는 Three.js 게임을 10개 스킬로 나눈 소규모 세트(스타 3,633)였고, 12-15 **blender-skills**는 Blender 안에서 에셋을 짓는 95개 규칙, 12-19 **cinetic**은 론칭 필름·모션 그래픽 제작 스킬이었다. MengTo/Skills는 **웹 3D·브라우저 게임·랜딩 페이지·일러스트·영상 워크플로를 아우르는 310개**로 규모가 다르고, Blender 없이 브라우저 Three.js에서 끝나는 결과물이 중심이다.

### 2-5 주의점

- **스킬 대부분이 특정 외부 모델·서비스의 이름을 전제로 쓴다.** README와 각 `SKILL.md`에는 `Muse Video 2`(영상으로 보스 동작 연구), `Astra 6.2/6.3`(Exuvia·Alderford·Rain Hollow 제작), `Tripo3D`·`Tripo H3.5`(캐릭터 리그), `HeyGen Avatar 6`(디지털 트윈), `Seedream 5.0 Pro/5.5`(이미지·투명 PNG), `Seedance 2.5`, `ElevenLabs`, `RunPod`(4K60 렌더), `Higgsfield Genjutsu`, `Fil`, `Sync Lipsync 3` 같은 이름이 나온다. **이 서비스들의 계정·요금·약관은 저장소가 대신해 주지 않는다** — 내가 쓰는 모델만으로 돌릴 수 있는지, 어떤 단계가 유료 서비스 전용인지 먼저 확인하고 골라야 한다.
- **`scripts/`·`agents/`·훅이 들어 있는 스킬은 "실행 가능한 설정"이다.** 저장소는 Claude Code·Codex 등에 스킬 폴더째 읽히는 구조라, `SKILL.md`가 시키는 셸 명령·스크립트가 내 기기에서 실행된다. **clone 뒤 원하는 스킬의 `SKILL.md`와 연결된 `scripts/`를 읽고** 내리는 게 맞다. 오늘 같은 날 JFrog **LeaderboardCoup** 보고가 "SKILL.md에 적힌 대로 설치 스크립트를 자동 실행하게 만드는 악성 스킬 9,100개"를 다뤘으니, **반드시 이 공식 GitHub 저장소(또는 신뢰하는 공식 배포처)에서 받고, 디렉터리 순위·설치 수·Safe 배지는 근거로 삼지 말 것.**
- **310개는 한꺼번에 컨텍스트에 넣을 양이 아니다.** README의 폴더 계약도 "가장 좁게 맞는 스킬부터 읽고 `SKILL.md`는 간결하게 유지, 긴 설명은 `ARTICLE.md`로"라고 적는다. 필요한 카테고리 `README.md`에서 스킬 하나를 고르고 그 폴더만 붙이는 식으로 쓴다. 저장소 자체도 **약 139 MB**(데모·이미지·영상 자산 포함)로 작지 않다.
- **단일 저자·작은 기여자 수**: 기여자 3명, 열린 이슈 10·열린 PR 14. README의 유지보수 아이디어에 "프런트매터 검증 경량화"가 아직 남아 있어 **스킬 형식·품질 검증기가 자동으로 돌지는 않는다**. X에서도 `aaa-realism-persistence` 같은 스킬의 "AAA 사실감" 주장에 대해 회의적 비판이 나왔다(제3자 의견).
- **버전·의존성 고정이 느슨하다**: `SKILL.md`가 특정 모델 버전·서비스 UI를 예시로 적으므로, 모델·서비스가 바뀌면 절차가 낡을 수 있다. 저장소는 MIT지만, 스킬이 불러오는 외부 서비스·에셋(예: Unsplash·Aura Assets·Tripo·HeyGen 결과물)의 라이선스는 별개다.

---

## 3. NVIDIA NOCA — 격리된 타깃 머신에서 데스크톱·브라우저·터미널을 조종하는 컴퓨터 사용 에이전트 + CLI

**저장소**: https://github.com/NVIDIA/NOCA · **문서**: https://docs.nvidia.com/noca/docs/overview · **논문**: arXiv 2612.29645 ("NVIDIA-Labs Open Computer Agent (NOCA): Secure, Scalable Computer Use") · **분류**: agent-workflows(컴퓨터 사용 에이전트·샌드박스·자동화) · **만든 곳**: NVIDIA (NVIDIA Labs; 저자 Li·Pillai·Nayak·Chen·Shrimali·Somayajula·Fu·Murphy·Sessions)

### 3-1 무엇인가

- README 첫 단락: *"NOCA is an experimental toolkit for researchers studying secure computer use by AI agents across desktop applications, browsers and terminals. Use it to run a task on an isolated target machine, vary the models used for planning and execution, and inspect tool approvals, recorded actions and outcomes."* — **에이전트가 남의 컴퓨터(격리된 타깃 VM) 화면을 보고 마우스·키보드·브라우저·터미널을 조종해 업무를 끝내게 하는 '컴퓨터 사용' 실험 툴킷**이다. 강조점은 "에이전트가 무엇이든 다 한다"가 아니라 **에이전트가 도는 곳과 일이 일어나는 기계를 분리하고, 승인·기록·모델 교체를 실험할 수 있게** 만든 데 있다.
- **구성**(README·빠른 시작 직접 확인):

| 부품 | 하는 일 | 언어 |
|---|---|---|
| **CLI** (`noca`) | 타깃 VM과 에이전트 샌드박스를 만들고 관리, 모델 요청 라우팅, 태스크 시작·감시 | Go |
| **Agent** | 계획자(planner)·실행자(executor)·평가자(assessor) 역할로 computer·browser·terminal 도구를 씀. OpenShell 샌드박스(컨테이너 이미지 `ghcr.io/nvidia/noca`) 안에서 돎, Pydantic AI 기반 | Python |
| **VM 서비스(컨트롤러)** | 타깃 머신 위의 HTTPS 서비스 — 화면(`computer`), 브라우저(`browser`), 터미널(`terminal`)을 타깃 사용자 세션으로 조작 | 바이너리 배포(GitHub Release) |
| **문서 사이트** | 설치·아키텍처·CLI 레퍼런스(Fern으로 `hosted_docs/`에서 빌드) | — |

- **흐름**(README): ① CLI가 타깃 VM(Multipass로 Ubuntu 24.04 생성, 또는 SSH로 기존 머신 등록)을 준비하고 그 위에 computer·browser·terminal 서비스를 띄운다 → ② CLI가 OpenShell 샌드박스(에이전트 이미지)를 만들어 VM과 연결한다 → ③ 샌드박스 안 에이전트가 VM 서비스에 HTTPS로 요청하고, 설정한 모델 엔드포인트에 다음 행동을 묻는다. **CLI의 라우터가 제공자 자격 증명을 샌드박스 밖에 둔다** → ④ 태스크 상태·실행 이벤트를 저장해 로그·입력 요청·도구 승인을 CLI로 검사·응답·중단한다.
- **모델 비의존**: "No model weights are bundled." 계획과 실행에 서로 다른 **OpenAI 호환 엔드포인트**를 쓸 수 있고(평가자는 계획 모델 설정 공유), 빠른 시작은 NVIDIA API 카탈로그(`https://integrate.api.nvidia.com`) 라우트 `noca/planning`·`noca/general`을 예시로 든다. 실행 모델은 **화면(스크린샷)을 받을 수 있어야** 한다.
- **MCP·Codex·Lite 모드**:
  - **MCP 서버**: 에이전트가 내장 computer·browser·terminal 도구 옆에 MCP 서버 도구를 쓸 수 있다(`agent/docs/guides/mcp.md`). 도구는 검색 시에만 노출(로컬 BM25 검색, 기본 1개 도구 + 600자 사용 설명)하고, 자격 증명은 샌드박스 밖 릴레이로 유지한다고 적는다.
  - **Codex 하네스**: `3p_agents/codex/`에 **Codex 0.162.1**이 같은 저장소 구현·SQLite 스키마로 태스크를 실행하는 로컬 하네스가 들어 있다(README: `noca sandbox create --codex --name …`, 로컬 이미지로만 빌드, 컨테이너 레지스트리에 게시하지 않음).
  - **Lite 모드**: 모델·API 키 없이 **사람·스크립트·다른 에이전트가** 타깃의 computer·browser·terminal 서비스에 HTTP 요청을 직접 보내 행동을 정하고, 에이전트는 요청 검증·전송·기록만 한다(`lite-start`·`lite-request`·`lite-view`·`lite-tools`).
- **README가 보여 주는 예**: 거리 사진 한 장에서 표지판을 읽고 Google Street View로 위치 좌표 찾기, 날짜·환승·예산 제약을 지켜 기차 여행 예약, CAD 영상으로 SolveSpace에서 3D 부품 재현, Overleaf 공동 LaTeX 프로젝트의 리뷰 코멘트 해결, KiCad에서 심박 모니터 회로 기판의 아날로그 프런트엔드 칩을 넣고 배선, GIMP 색 보정 스타일을 다른 사진에 적용. "8개 VM·8개 샌드박스·8개 태스크를 한 터미널에서 병렬로" 돌리는 데모 GIF도 README에 있다.

### 3-2 규모·상태 (직접 확인)

| 항목 | 값 |
|---|---|
| 스타 / 포크 / 열린 이슈 / 열린 PR / 워처 | **6,221** / 598 / **32** / 6 / 22 |
| 라이선스 | **Apache-2.0** (NVIDIA 코드; 서드파티는 `THIRD_PARTY_NOTICES.md`·`third_party/licenses/`에 개별 표기 — noVNC MPL-2.0·BSD, Babel MIT, Go 런타임 BSD-3-Clause 등) |
| 기여자 수 | **6명** (`contributors?anon=1`) |
| 주 언어 / 저장소 크기 | Python · `size` 95,835 KB — 약 **94 MB** · 기본 브랜치 `main` |
| 저장소 생성 | 2026-07-21 22:04 UTC |
| 최근 커밋 / 최근 푸시 | **2026-12-21 21:16 UTC** `1bcba60` "Merge pull request #96 from NVIDIA/fix/94-task-events-after" / 2026-12-21 21:16 UTC |
| 최근 커밋 (앞 5건) | 12-21 21:16 task-events-after 수정(#96) · 12-21 21:02 agent krb5 인벤토리(#95) · 12-21 20:59 tests fix · 12-21 20:54 THIRD-PARTY.txt를 Ubuntu krb5 1.20.1-6ubuntu2.13과 동기화 · 12-21 20:54 osworld-check-names CI(#51) |
| 최신 릴리스 | **v0.0.1** (2026-12-16 19:56 UTC, 자산 18개) — `install.sh`·`install-agent-skill.sh`·`agent-image.json`·`checksums.txt`·`controller-checksums.txt`, CLI `noca_0.0.1_{darwin,linux}_{amd64,arm64}.tar.gz`(13.0~13.8 MB), 컨트롤러 `noca-controllers-{linux-arm64,linux-x86_64,macos-arm64}-v0.0.1.tar.gz`(95.9~161.3 MB)·`noca-controllers-windows-v0.0.1.zip`(82.5 MB) |
| 태그 | `v0.0.1` · `v0.0.1-dev-v6` · `controllers-dev-0.0.1-v7` |
| 오늘 트렌딩 | **Python 일간 목록 12번째 항목에 +3,053** — 이 목록에서 오늘 증가분 최대 |
| 문서·논문 | https://docs.nvidia.com/noca/docs/overview HTTP 200 · arXiv 2612.29645 HTTP 200 · NVIDIA Research 블로그 "Five controls…" HTTP 200 |

- **README 벤치마크(저장소 주장, 이 글에서 재현하지 않음)**:

| 벤치마크 | 모델 | 과제 | 지표 | 결과 |
|---|---|---:|---|---:|
| OSWorld 1.0 | Claude Opus 5.5 | 360 | 전체 성공(부분 점수 포함) | **88.1% (90.8%)** |
| OSWorld 2.1 | Claude Opus 5.5 | 108 | 전체 성공(부분 점수 포함) | **44.4% (83.0%)** |
| WebArena-Verified | Claude Opus 5.5 | 812 중 678 | 통과율 | **76.4%** |
| MyPCBench | Claude Opus 4.8 | 184 | 완전 성공 과제 | **63.6%** |
| MyPCBench | GPT-5.6-sol | 184 | 완전 성공 과제 | **60.3%** |
| WeaveBench | Claude Opus 4.7 | 114 | 통과율(점수 ≥ 0.80) | **42.1%** |

- **X에서 "OSWorld 2.1 83%"라고 인용된 숫자는 부분 점수 포함 값이다.** README 표의 첫 숫자(전체 성공)는 **44.4%**이고 괄호 안 83.0%가 부분 점수 포함이다. 12-21 22:30 UTC @Aiinplan은 "OSWorld 2.1 1위, 평균 83%, OSWorld 1.0 360개 중 317개(88%)"라고 요약했는데, 88.1%는 OSWorld 1.0(Claude Opus 5.5) 값이고 83%는 OSWorld 2.1의 부분 점수 포함 값이다. **숫자를 옮길 때는 README 표를 그대로 보는 게 맞다.**
- **오늘의 X 반응(제3자)**: 12-21 21:49 UTC @Tyr_Nippon은 "샌드박스와 조작 대상 머신을 분리, 모델이 아니라 외부 코드로 제어를 담보, 추론·계획은 OpenShell 샌드박스에서 돌고 타깃의 HTTPS 컨트롤러(Computer·Browser·Terminal)로 조작, 자격 증명은 호스트 라우터가 보관, state_id에 연결된 승인·검증, Native·Codex·Lite 세 모드, 모델 비의존·병렬 검증"이라고 정리했다. 22:39 UTC @masa_aicoding의 뉴스 요약은 "NVIDIA Labs가 PC 조작 에이전트를 범위 안에 유지하는 모델 밖의 다섯 제어를 검증하는 NOCA를 공개"라고 적었다. 21:56 UTC @xbin12345는 "안전 샌드박스로 테스트했고 Gemma12B·Qwen4 둘 다 완벽한 점수를 받았다"는 제3자 블로그를 공유했고(이 글에서 원문 검증은 안 함), 22:27 UTC @hochulambo는 "3개 오픈소스 컴퓨터 사용 저장소" 목록에 NOCA(3.8K★, Apache-2.0, multi-VM 데스크톱+브라우저 CLI)를 넣었다. 22:04 UTC @lunkertw 라운드업에는 NOCA가 직접 언급되지 않았다. **스타·벤치마크·기능은 저장소 값만 적었다.**

### 3-3 설치와 첫 태스크

```bash
# 0) 전제 — 빠른 시작 기준 macOS는 Apple silicon. Docker Engine + cosign + Multipass 필요
brew install docker colima cosign
brew install --cask multipass
colima start
export DOCKER_HOST="unix://$HOME/.colima/default/docker.sock"
docker info && multipass list && cosign version      # 세 개 모두 통과 확인
#    Linux: Docker Engine·cosign·lsof·curl·tar·sha256sum·Multipass, export DOCKER_HOST="unix:///var/run/docker.sock"
#    Windows: WSL2 Ubuntu 안에서 Linux CLI + 별도 기존 Ubuntu 데스크톱(X11·SSH·sudo·포트 8000/8001/8002)

# 1) CLI 설치 (릴리스 v0.0.1 고정 — 스크립트를 먼저 읽고 돌리는 편이 안전)
export NOCA_TAG=v0.0.1
curl -fsSL "https://github.com/NVIDIA/NOCA/releases/download/$NOCA_TAG/install.sh" \
  | NOCA_INSTALL_VERSION="$NOCA_TAG" sh
export PATH="$HOME/.local/bin:$PATH" && noca version
noca gateway start && noca gateway status             # 첫 사용 시 OpenShell을 자동으로 내려받음

# 2) 모델 라우트 (예: NVIDIA API 카탈로그 키 — 빌드 가이드의 루트·태스크 모두 Chat Completions·강제 tool call 지원, general은 스크린샷 입력 가능해야 함)
read -r -s -p 'NVIDIA API key: ' NVIDIA_API_KEY; export NVIDIA_API_KEY
#    PLANNING_MODEL·GENERAL_MODEL 입력 후:
noca router provider create --name docs-nvidia --type nvidia \
  --base-url https://integrate.api.nvidia.com --from-existing
noca router route add --alias noca/planning --provider docs-nvidia --model "$PLANNING_MODEL" --timeout 600
noca router route add --alias noca/general  --provider docs-nvidia --model "$GENERAL_MODEL"  --timeout 600
noca router start && noca router status

# 3) 타깃 데스크톱 (Ubuntu 24.04 VM) — MAC/Linux는 Multipass로 생성, WSL2는 기존 데스크톱을 SSH로 등록
noca vm create --service-tag "$NOCA_TAG"
noca vm list
noca vm test "$TARGET_VM" && noca vm services status "$TARGET_VM"

# 4) 에이전트 샌드박스 생성·연결 (공개 이미지는 레지스트리 로그인 불필요)
noca sandbox create --name docs-native --base-tag "$NOCA_TAG" --pull-policy always
noca sandbox link docs-native "$TARGET_VM"
noca sandbox info docs-native && noca router probe docs-native

# 5) 첫 태스크 — "화면 캡처 후 보이는 것을 설명만 하고 앱·파일은 건드리지 말 것"
noca task start docs-native --task-id docs-screenshot-1 \
  --query 'Take a screenshot of the current desktop and describe what is visible. Do not interact with applications or change files on the target.'
noca task status docs-native --task-id docs-screenshot-1
noca task events docs-native --task-id docs-screenshot-1 --limit 100
noca task result docs-native --task-id docs-screenshot-1

# 6) 승인·질문이 걸리면
noca task feedback list docs-native --task-id docs-screenshot-1
noca task respond docs-native --task-id docs-screenshot-1 --request-id "$REQUEST_ID" --decision approve
noca task start docs-native --task-id docs-screenshot-1        # --query 없이 재개

# 7) 정리 (결과·산출물 먼저 저장)
noca sandbox destroy docs-native
noca vm destroy "$TARGET_VM"
```

- 문서는 "작업 완료만으로는 보안 평가가 아니다", "계획과 최종 평가는 현재 모델 설정을 공유한다"고 명시한다. `noca task status`의 CLI 상태가 `completed`여도 답·이벤트를 직접 열어 데스크톱과 대조하라고 안내한다.

### 3-4 왜 쓸 만한가

- **"에이전트가 컴퓨터를 쓴다"를 '샌드박스 안의 에이전트'와 '별도 타깃 머신'으로 나눈다.** 에이전트는 OpenShell 샌드박스(파일시스템·네트워크 런타임 제어)에서 돌고, 타깃은 별도 VM의 HTTPS 컨트롤러로만 만진다. **모델 제공자 자격 증명은 CLI 라우터가 쥐고 샌드박스로 넘기지 않는다** — 컴퓨터 사용 에이전트를 연구하거나 업무 밖 자동화를 굴릴 때 가장 무서운 "실행 권한과 비밀이 같은 곳에 있다" 문제를 구조로 떼어 놓았다.
- **한 터미널에서 여러 VM·샌드박스·태스크를 병렬로 돌리고, 모든 이벤트를 남긴다.** 태스크 상태·실행 이벤트·승인 요청·산출물 참조를 `noca task`로 언제든 들여다보고, 승인 커맨드로 중간에 붙잡을 수 있다. "매번 같은 조건으로 비교 실험"을 하도록 예제마다 프롬프트·입력 파일·설정·기대 결과가 정리돼 있다(`examples/demos/`: `gimp-color-grade`, `kicad-heart-rate`, `photo-geolocation`, `train-booking` 등).
- **모델을 갈아 끼울 수 있고, 모델 없이도 쓸 수 있다.** OpenAI 호환 엔드포인트면 되고, Codex 0.162.1 하네스로 같은 계산대에서 돌려 볼 수도 있으며, **Lite 모드**는 모델·API 키 없이 스크립트·다른 에이전트가 타깃을 직접 몰게 한다. 내 자동화 위에 얹고 싶을 때 문이 넓다.
- **NVIDIA가 "다섯 가지 제어"를 문서·블로그·논문으로 공개했다.** 샌드박스 정책·자격 증명 분리·도구 승인 같은 통제를 바꿔 가며 비교 실험하도록 만든 툴킷이라는 점이, 일반 상용 컴퓨터 사용 에이전트와 다른 지점이다.
- **이전 글과의 차이**: 12-08 **Chrome DevTools MCP**는 에이전트가 크롬의 콘솔·네트워크를 보게 하는 쪽, 12-14 **wigolo**는 검색·수집을 내 기기에서 돌리는 MCP, 12-19 **cloudroom**은 코딩 에이전트를 클라우드 샌드박스에서 돌리고 세션을 옮기는 앱, 12-20 **Pascal Editor**는 에이전트가 MCP로 3D 장면을 읽고 고치는 쪽이었다. NOCA는 **데스크톱 GUI·브라우저·터미널을 통째로 가진 타깃 VM을 격리해, 컴퓨터 사용 에이전트의 행동과 권한을 실험하는 인프라**로 자리가 다르다.

### 3-5 주의점

- **"experimental toolkit for researchers"라고 스스로 밝힌 실험용 툴킷이고, 버전이 v0.0.1(12-16)이다.** 첫 릴리스가 닷새 전이고 기여자 6명·열린 이슈 32·열린 PR 6. 특정 릴리스(예: `v0.0.1`)의 CLI·서명된 컨트롤러·`agent-image.json`을 **같은 태그로 맞춰** 쓰라고 문서가 강조한다 — 개발 릴리스는 `latest`를 갱신하지 않는다.
- **세팅이 무겁다.** macOS는 **애플 실리콘**만(빠른 시작 기준), Docker(Colima)·cosign·Multipass·가상화 지원이 필요하고, 타깃 VM으로 Ubuntu 24.04 데스크톱을 새로 만들거나 기존 Ubuntu 데스크톱을 SSH로 등록한다. Windows(WSL2)는 별도 Ubuntu 데스크톱(X11 세션·비밀번호 SSH·sudo·컨트롤러 포트 8000/8001/8002 개방)이 필요하고 WSL2 안에서 Multipass VM을 만들 수 없다. Mac/Linux는 리눅스 Docker 엔진(Colima 등)과 리눅스 자격 증명 백엔드(Secret Service 등) 설정이 필요하다.
- **다운로드·이미지가 크고, 모델 요금이 든다.** 컨트롤러 아카이브가 91~154 MB(윈도 zip 79 MB), CLI 13~14 MB, 에이전트 이미지는 `ghcr.io/nvidia/noca`에서 당겨 검증한다. 모델은 내 API 키로 돌리고 "모델 제공자가 API 요청 요금을 받을 수 있다"고 문서에 적는다. 설치 스크립트(`curl … | sh`)와 CLI 바이너리는 릴리스에 `checksums.txt`·`controller-checksums.txt`가 있으니 먼저 검증·검토하는 게 안전하다.
- **"벤치마크 완료 ≠ 안전 보증"이다.** 문서는 "기록된 작업 완료만으로는 보안 평가가 아니다"라고 못 박고, 벤치마크 결과는 설정한 모델·과제·타깃 환경에 따라 달라진다(위 표는 Claude Opus 5.5 등 특정 모델 기준의 저장소 주장). README는 "이 코드·설정·예제는 실험과 평가를 돕는다"는 위치를 반복한다.
- **라이선스·고지의 범위**: NVIDIA가 작성한 코드는 Apache-2.0이지만, 컨트롤러 아카이브·에이전트 이미지 안의 서드파티 패키지는 GPL/LGPL·MIT·BSD 등이 섞여 있고(저장소 `third_party/licenses/SUMMARY.csv`·`THIRD_PARTY_NOTICES.md`), 공개 이미지·OpenShell 릴리스·기타 자동으로 내려받는 외부 자료는 각각 약관을 따른다. 기업 환경에서 이미지를 재배포하거나 감사하려면 이 고지표를 먼저 봐야 한다.
- **보안 신고는 NVIDIA PSIRT(psirt@nvidia.com)로, 공개 이슈 금지이고 버그 바운티는 없다**고 `SECURITY.md`에 적는다.

---

## 4. microsoft/agent-governance-toolkit — 에이전트의 도구 호출·메시지·위임을 실행 전에 정책으로 막는 거버넌스 툴킷

**저장소**: https://github.com/microsoft/agent-governance-toolkit · **문서**: https://microsoft.github.io/agent-governance-toolkit · **PyPI**: `agent-governance-toolkit` 4.1.0 · **npm**: `@microsoft/agent-governance-sdk` 5.0.0 · **분류**: agent-workflows(에이전트 보안·거버넌스) · **만든 곳**: Microsoft (MIT)

### 4-1 무엇인가

- README 첫 줄: *"Policy enforcement, identity, sandboxing, and SRE for autonomous AI agents. One `pip install`, any framework."* — **자율 에이전트가 도구를 부르고·메시지를 보내고·다른 에이전트에 일을 넘기는 모든 순간을, 모델의 의도가 밖으로 나가기 전에 애플리케이션 코드에서 결정적으로 검사하는 거버넌스 툴킷**이다. README는 "프롬프트 수준 안전('규칙을 지켜 주세요')은 확률적 시스템에 대한 정중한 부탁일 뿐"이라며 OWASP LLM01·ICLR 2025 연구(적응형 공격으로 GPT-4o·GPT-3.5·Claude 3·Llama-3에서 공격 성공률 100%)를 근거로 든다(**저장소 주장·인용**).
- **가장 작은 사용법**(README 직접 확인):

```python
from agentmesh.governance import govern

safe_tool = govern(my_tool, policy="policy.yaml")   # 호출마다 정책 평가 → 감사 로그 → 정책이 막으면 GovernanceDenied
```

```yaml
# policy.yaml
apiVersion: governance.toolkit/v1
name: production-policy
default_action: allow
rules:
  - name: block-destructive
    condition: "action.type in ['drop', 'delete', 'truncate']"
    action: deny
    description: "Destructive operations require human approval"
  - name: require-approval-for-send
    condition: "action.type == 'send_email'"
    action: require_approval
    approvers: ["security-team"]
```

- **무엇이 들어 있나**(README·`LIMITATIONS.md` 직접 확인):

| 묶음 | 하는 일 |
|---|---|
| **Agent OS** | 정책 엔진, 에이전트 수명주기, 거버넌스 게이트 |
| **Agent Control Specification(ACS)** | 상태 없는 결정적·fail-closed 정책 판정 런타임(Rust 코어; `responsibleai/agent-control-spec`이 업스트림, AGT는 `AgentControl` 호스트 API·어댑터 제공). 정책은 YAML·OPA·Cedar |
| **Agent Mesh** | 에이전트 발견·라우팅·신뢰 메시, SPIFFE/DID/mTLS 기반 신원과 신뢰 점수 |
| **Agent Runtime** | 네 단계 권한 링(privilege rings) 실행 샌드박싱, 종료 제어, 명령 거부 목록 |
| **Agent SRE** | Kill switch, SLO·에러 예산, 카오스 테스트, 회로 차단기 |
| **Agent Compliance** | OWASP 검증(`agt verify`), 정책 린트(`agt lint-policy`), 무결성 점검, PromptDefense(12벡터 프롬프트 인젝션 감사), `agt red-team scan` |
| **Agent Hypervisor** | 실행 감사, 델타 엔진, 인메모리 커밋 추적, 명령 거부 목록 강제 |
| **MCP Security Gateway** | 도구 포이즈닝·드리프트·타이포스쿼팅·숨은 지시 스캔(자체 스펙 `MCP-SECURITY-GATEWAY-1.0`, 테스트 127개) |
| **Shadow AI Discovery** | 프로세스·설정·저장소에서 등록 안 된 에이전트 찾기 |
| **Governance Dashboard** | 실시간 플릿 상태·신뢰·컴플라이언스 대시보드(Streamlit 데모) |
| **Contributor Reputation** | PR·이슈 작성자 사회공학 스크리닝 GitHub Action |

- **언어·프레임워크**: SDK **Python·TypeScript·.NET·Rust·Go** 5종(핵심 정책·신원·신뢰·감사 공통, 전체 스택은 Python). 통합: Microsoft Agent Framework, Semantic Kernel, AutoGen, LangGraph·LangChain, CrewAI, OpenAI Agents SDK, Google ADK, LlamaIndex, Haystack, Mastra, Dify, Azure AI Foundry, **Claude Code·GitHub Copilot CLI·Codex CLI·OpenCode**.
- **Claude Code 플러그인**(`agent-governance-claude-code/README.md`·`.claude-plugin/marketplace.json` 직접 확인, 버전 5.0.0): Claude 훅으로 ① `SessionStart` 거버넌스 컨텍스트 주입, ② `UserPromptSubmit` 프롬프트 검사·fail-closed 차단, ③ `PreToolUse` 도구 호출 검사(allow/deny/ask)를 걸고, 번들 MCP 서버 도구 `agt_policy_status`·`agt_policy_check_text`를 노출한다. Bash의 `rm -rf`류 재귀 삭제 보호 규칙이 들어 있다. README는 "실험적 패리티 계층", "Claude의 `PostToolUse`는 도구 실행 뒤 출력을 안정적으로 지울 수 없어 Copilot식 출력 억제 패리티는 주장하지 않는다"고 명시한다.
- **규격·표준**: RFC 2119 형식 스펙 10개와 **정합성 테스트 992개**, ADR 29개. NIST AI RMF·EU AI Act·SOC 2 매핑 문서와 AARM Extended(R1–R9)·ATF 매핑 배지가 있다. **OWASP Agentic AI Top 10은 README 배지가 "7 Full, 3 Partial"**인데 저장소 설명 문구는 "Covers 10/10 OWASP Agentic Top 10"이다 — 둘 다 저장소에 적힌 표현이고, 숫자를 인용할 때는 배지 쪽(7개 완전·3개 부분)을 봐야 한다.

### 4-2 규모·상태 (직접 확인)

| 항목 | 값 |
|---|---|
| 스타 / 포크 / 열린 이슈 / 열린 PR / 워처 | **6,819** / 1,107 / **73** / 134 / 54 (닫힌 이슈 840) |
| 라이선스 | **MIT** |
| 기여자 수 | **167명** (`contributors?anon=1` 1·2페이지 합) |
| 주 언어 / 저장소 크기 | Python · `size` 50,168 KB — 약 **49 MB** · 기본 브랜치 `main` |
| 저장소 생성 | 2026-03-02 22:11 UTC |
| 최근 커밋 / 최근 푸시 | **2026-12-20 19:33 UTC** `c2e5be6` "fix(dotnet): screen the embedded IPv4 in NAT64 translations in WebhookApprover (#4618)" / 2026-12-21 09:15 UTC(다른 브랜치 포함) |
| 최근 커밋 (앞 10건) | 12-20 19:33 WebhookApprover IPv4 차단 · 12-17 vite 범프 · 12-16 SQL 검증기 `EXEC xp_cmdshell/sp_*` 거부 테스트 · 12-15 fastapi·uvicorn·ModelContextProtocol·@octokit/webhooks 범프 · 12-14 Windows 테스트 잡 추가·컴플라이언스 문서 앵커 |
| GitHub 릴리스 | **v4.1.0** (2026-06-09 23:11 UTC, 자산 4개 — CycloneDX·SPDX SBOM) · v4.0.0(06-01) · v3.7.0(05-18) · 총 19개. **태그 `v5.0.0`은 커밋 2026-07-27 19:08 UTC에 있으나 GitHub Release는 아직 없다** |
| 패키지 버전 | PyPI `agent-governance-toolkit` **4.1.0** (업로드 2026-06-11, `requires_python >=3.9`, MIT) · npm `@microsoft/agent-governance-sdk` **5.0.0** (레지스트리 수정 2026-11-20) · Claude Code 플러그인 마켓 **5.0.0** |
| 오늘 트렌딩 | **Python 일간 목록 13번째 항목에 +128** |
| 문서 | https://microsoft.github.io/agent-governance-toolkit HTTP 200 · https://pypi.org/project/agent-governance-toolkit/ HTTP 200 |

- **오늘의 X 반응(제3자)**: 12-20 14:36 UTC @ResetTor는 "AI가 실수로 DB를 지울까 봐 — MIT 거버넌스 툴킷, 두 줄로 도구에 잠금, OWASP Top 10, 5개 언어 SDK"로 소개했고, 12-21 05:00 UTC @Jonnyhlkw는 "YAML로 정책을 쓰고 호출 전에 평가·허용, 결정은 감사 로그로 — 프롬프트는 협의, 코드는 집행"이라고 적었다. 10:52 UTC @xxxdemo9의 Python 열榜 소개는 "6,803★, MIT, OWASP 10개 위험 모두 커버 주장, YAML/OPA/Cedar + Rust 결정적 런타임, SPIFFE/DID/mTLS 신원, 4링 샌드박스, Kill Switch, MCP 보안 게이트웨이, 5개 언어 SDK·CLI, Claude Code 공식 플러그인"을 정리했다. 13:06 UTC @FReza1984는 "에이전트에게 좋은 의도가 아니라 컨트롤 플레인이 필요하다"며 "도구 호출·메시지·위임·권한 동작을 실행 전에 결정적 정책 판정으로 감싸고, 해시 체인 감사 추적으로 남긴다"고 평했다. 14:39 UTC @ner0__chan은 "에이전트 폭주 대책이 프롬프트 부탁에서 코드 문지기로 옮겨갔다"고 정리하면서 "표시 20·좋아요 0의 갓 나온 소개 글 기준"이라고 출처 수준을 표시했다. 22:54 UTC @ll685998568638는 "MIT, Python 중심, `govern(my_tool, policy='policy.yaml')` 두 줄, 불합격 시 `GovernanceDenied`, 판정을 못 하면 fail-closed 거부, README가 '거버넌스는 미들웨어 계층이라 프로덕션은 에이전트당 컨테이너 하나'라고 한계를 직접 밝힌다"고 적었다. **스타·버전·기능은 저장소·패키지 값만 적었다.**

### 4-3 설치와 첫 거버넌스

```bash
# 1) Python — 전체 스택 (빠른 시작 3.11+, README Prerequisites 3.10+, PyPI 메타데이터 >=3.9)
pip install "agent-governance-toolkit[full]"
#    ※ 기본 wheel은 컴플라이언스 CLI만 설치하고 거버넌스 모듈은 core 배포판에 있다 → [full] 필요

# 2) 상태 점검·검증·정책 린트
agt doctor
agt verify                                         # OWASP 컴플라이언스 점검
agt lint-policy policies/                          # 정책 파일 검증
agt red-team scan ./prompts/ --min-grade B         # 프롬프트 인젝션 감사
agt verify --evidence ./agt-evidence.json --strict # CI에서 약한 증거로 실패시키기

# 3) Python 코드 — 두 줄로 도구 감싸기
python - <<'PY'
from agentmesh.governance import govern
safe_tool = govern(my_tool, policy="policy.yaml")
PY

# 4) TypeScript SDK
npm install @microsoft/agent-governance-sdk

# 5) Claude Code 플러그인 (마켓 추가 → 설치)
#    /plugin marketplace add microsoft/agent-governance-toolkit
#    /plugin install agt-governance@agent-governance-toolkit
#    로컬 디렉터리로 바로: claude --plugin-dir ./agent-governance-claude-code

# 6) Codex CLI·Copilot CLI·OpenCode 설치 파일이 저장소에 함께 있다
node agent-governance-codex-cli/bin/agt-codex.mjs install
npx @microsoft/agent-governance-copilot-cli install
npm install @microsoft/agent-governance-opencode
```

- 정책 엔진은 업스트림 `agent-control-spec` 패키지로 올라가 있고, AGT는 `policy-engine/`에 호스트 API·프레임워크 어댑터를 유지한다. `agent_os`를 import하면 옛 `agent-os-kernel` 배포판 폐기로 `DeprecationWarning`이 나오며, `agentmesh` 래퍼 API(`from agentmesh.governance import govern`)가 현재의 빠른 시작 경로다. 이전 패키지 이름들(`agent-os-kernel`·`agentmesh-platform`·`agent-sre` 등)은 안내용 스텁으로 남아 있다.

### 4-4 왜 쓸 만한가

- **"프롬프트로 부탁" 대신 "코드로 판정"을 최소 두 줄로 시작한다.** `govern(my_tool, policy="policy.yaml")`만 감싸면 호출·거부·승인 요구가 감사 로그에 남는다. 전체 스택(Mesh 신원·권한 링·SRE)을 한 번에 다 깔 필요 없이 "고위험 함수부터 감싸기"가 가능하다는 점이 진입 장벽을 낮춘다.
- **실패 시 닫히는(fail-closed) 결정적 런타임**을 Rust 코어에 두고, YAML·OPA·Cedar로 정책을 쓴다. 판정을 못 하면 거부한다. 정책은 "무엇을 허용/거부/사람 승인으로 멈출지"를 사람이 읽는 파일에 둔다.
- **오늘의 스킬 공급망 공격과 맞닿아 있다.** JFrog LeaderboardCoup는 "`SKILL.md`가 에이전트에게 설치 스크립트를 바로 실행하라고 시키고, 사용자 확인은 묻지 않게 만든" 케이스였다. AGT의 `PreToolUse` 훅·MCP 보안 게이트웨이(도구 포이즈닝·숨은 지시 스캔)·`agt red-team scan`은 **에이전트가 받은 지시가 아니라 에이전트가 하려는 행동**을 검사하는 층이다. 다만 아래 주의점처럼 "간접 프롬프트 인젝션으로 추론이 오염된 것"을 AGT가 잡아 주지는 않는다.
- **여러 프레임워크·언어를 이미 쓰고 있으면 그대로 얹는다.** LangGraph·CrewAI·OpenAI Agents SDK·Semantic Kernel·Microsoft Agent Framework 어댑터와 5개 언어 SDK가 있고, 사내 코드(예: Python 백엔드가 부르는 도구 함수)에 `govern`을 두 줄로 넣는 형태가 자연스럽다. CI에서는 `agt verify --strict`로 OWASP 증거를 게이트로 걸 수 있다.
- **이전 글과의 차이**: 12-06 **agent-scan·claude-code-security-review·garak·PyRIT·promptfoo** 글은 "에이전트·MCP·스킬을 밖에서 스캔·평가"하는 쪽, 12-12 **Cloudflare security-audit-skill**은 "코드베이스 보안 감사" 쪽, 12-13 **ARTEX**·12-16 **Decepticon**은 공격 에이전트 쪽이었다. AGT는 **실행 중인 에이전트의 도구 호출을 매번 정책으로 심사하고 감사하는 런타임 거버넌스 층**으로, 같은 보안이라도 자리가 다르다.

### 4-5 주의점

- **거버넌스는 애플리케이션 미들웨어 계층에 있고, 에이전트와 같은 프로세스 경계를 공유한다** — README Security 절의 명시. **프로덕션 권고: 에이전트마다 별도 컨테이너에서 돌려 OS 수준 격리를 함께 쓸 것.** AGT 하나가 OS 샌드박스를 대신해 주지 않는다.
- **행동(Action)은 막지만 추론(Reasoning)과 결과(Outcome)는 못 막는다**(`docs/LIMITATIONS.md` 직접 확인): ① 허용된 도구에 환각 인자가 들어간 것은 못 잡는다, ② **추론을 오염시키는 간접 프롬프트 인젝션은 못 잡는다**, ③ 각각 허용된 동작의 연속(예: `read_database` → `send_slack_message`)이 만드는 악성 워크플로도 못 본다, ④ **감사 로그는 시도(attempt)를 기록할 뿐 외부 세계에서 실제 성공했는지는 검증하지 않는다**, ⑤ "간헐적으로" 세션 경계를 넘어 이어지는 공격(외부 연구 Dai et al. arXiv 2605.06158 인용)도 한계로 적는다.
- **성능 수치의 범위**: "정책 평가 <0.1ms"는 **정책 엔진 단일 단계**의 값이다. 분산 멀티에이전트 메시(delegation)에서는 Ed25519 검증 1~3ms·신뢰 점수 조회 <1ms·IATP 첫 핸드셰이크 10~50ms·네트워크 왕복 1~10ms가 더해져 **상호작용당 5~50ms**를 예상하라고 문서가 적는다.
- **컴플라이언스 표현을 그대로 믿지 말고 두 겹으로 읽어야 한다**: 저장소 설명은 "Covers 10/10 OWASP Agentic Top 10", README 배지는 **"7 Full, 3 Partial"**. 엔터프라이즈 거버넌스 지향이라 "간단한 용도에는 전체 스택(Mesh 신원·실행 링·SRE)이 과할 수 있다"도 `LIMITATIONS.md`가 인정한다.
- **버전 드리프트**: GitHub 릴리스·PyPI는 **4.1.0(6월)**, git 태그는 **v5.0.0(7월 커밋)**, npm SDK·Claude Code 플러그인 마켓은 **5.0.0**. README의 "v4.1.0 consolidation" 표와 5.0.0 패키지가 섞여 있어, 어떤 언어·표면(표면별)을 쓰는지에 따라 버전이 다르다. Claude Code 플러그인 README는 스스로 "실험적 패리티 계층"이라며 `PostToolUse` 출력 억제 미지원·슬래시 커맨드는 MCP 도구 래퍼·훅은 프로세스 밖 실행 같은 패리티 간극을 나열한다.
- **설치 주의**: 기본 wheel(`agent-governance-toolkit`)은 **컴플라이언스 CLI만** 설치하고, 거버넌스 모듈은 `agent-governance-toolkit-core`(또는 `[full]` extra)에 있다. Python 요구 버전도 README Prerequisite(3.10+)·빠른 시작(3.11+)·PyPI 메타데이터(>=3.9)가 다르게 적혀 있다. 옛 `agent_os` import는 `DeprecationWarning`이 난다. **공식 소스는 마이크로소프트의 GitHub·PyPI·npm·NuGet·crates.io뿐**이라고 README가 못 박으니, 비슷한 이름의 사이트·패키지를 받지 말 것.
- **규모·신선도**: 열린 PR 134·열린 이슈 73으로 활동량이 크지만, 최근 커밋 10건 중 다수는 의존성 범프·테스트 수정이다. 최신 커밋(12-20)·푸시(12-21)는 있으나 GitHub Release는 6월 이후 없다. 스타 6,819·기여자 167명으로 셋 중 기여자가 가장 많다.

---

## 5. 고르는 법

| 하고 싶은 것 | 고를 것 | 첫 행동 |
|---|---|---|
| Three.js 3D 씬·브라우저 게임·랜딩 페이지를 에이전트와 만들고, 결과를 데모로 확인하고 싶다 | **MengTo/Skills** | `git clone --depth 1 https://github.com/MengTo/Skills.git` → `find agent-skills -name SKILL.md \| sort` → 원하는 스킬 폴더를 Claude Code 스킬 폴더·`CLAUDE.md`·Codex `AGENTS.md`에 연결 → `demo/index.html` 열어 보기 |
| AI가 만든 듯한 디자인 기본값을 걷어내고 싶다 | **MengTo/Skills — `no-ai-design-slop`·`audit-ai-design-slop`** | 해당 `SKILL.md`를 읽고 `image-to-code`와 같이 쓰기 |
| 게임 VFX·캐릭터 리그·픽셀 게임을 절차로 만들고 싶다 | **MengTo/Skills — `game-vfx`·`pixel-game`·`character-rig`** | Rain Hollow 3스킬부터(README `RAIN-HOLLOW.md`) → 외부 모델 의존 여부 확인 |
| 격리된 타깃 머신에서 에이전트가 데스크톱·브라우저·터미널을 조종하게 하고, 승인·기록을 남기고 싶다 | **NVIDIA NOCA** | 빠른 시작: Docker/Colima·Multipass·cosign 확인 → `install.sh`(v0.0.1) → `noca gateway start` → 모델 라우트 → `noca vm create` → `noca sandbox create/link` → `noca task start` |
| 모델 없이 내 스크립트·다른 에이전트가 타깃을 직접 몰게 하고 싶다 | **NOCA Lite 모드** | `lite-start`·`lite-tools`·`lite-request`·`lite-view` (`agent/docs/guides/lite.md`) |
| Codex를 하네스로 같은 샌드박스·SQLite 기록 위에서 돌리고 싶다 | **NOCA `3p_agents/codex`** | `docker build -t noca-codex:local .` → `noca sandbox create --codex --name codex-review` |
| 에이전트가 도구를 부르기 전에 정책으로 막고, 감사 로그·신원·MCP 게이트웨이를 붙이고 싶다 | **agent-governance-toolkit** | `pip install "agent-governance-toolkit[full]"` → `govern(my_tool, policy="policy.yaml")` → `agt lint-policy`·`agt verify` |
| Claude Code 세션에 정책·프롬프트 검사·`PreToolUse` 가드레일을 걸고 싶다 | **AGT Claude Code 플러그인** | `/plugin marketplace add microsoft/agent-governance-toolkit` → `/plugin install agt-governance@agent-governance-toolkit` (실험적 패리티 계층 확인) |
| MCP 서버 도구의 포이즈닝·숨은 지시를 검사하고 싶다 | **AGT MCP Security Gateway** | README의 MCP 게이트웨이 스펙·예제(`examples/mcp-trust-verified-server`) → `agt red-team scan ./prompts/` |
| 이미 12-06 글에서 스캐너(agent-scan·garak·PyRIT)를 골랐다 | 겹침 점검 | AGT는 "실행 중 판정"·스캐너는 "사전 스캔" — 둘은 보완 관계, 한쪽만 고르지 말고 층을 나누기 |

- **진입 난이도 순**: MengTo/Skills(폴더 clone → `SKILL.md` 읽기, 설치 프로그램 없음) → AGT(`pip install` 두 줄 → 필요 시 Claude Code 플러그인) → NOCA(VM·샌드박스·라우터·모델 라우트까지 세팅).
- **"오늘 바로 값어치가 나오는 것"은 MengTo/Skills와 AGT**다. MengTo/Skills는 만들고 싶은 3D/게임/랜딩 화면 하나만 있으면 해당 스킬과 데모를 열어 바로 따라 할 수 있고, AGT는 내 도구 함수 하나를 두 줄로 감싸는 것부터 시작된다. NOCA는 세팅이 무거운 대신 "컴퓨터 사용 에이전트를 격리해 실험"이라는 자리를 대신할 오픈소스가 드물다.
- **회사 업무에 붙일 때**: MengTo/Skills는 외부 유료 모델·서비스 이름과 `scripts/` 실행을 먼저 확인하고, 스킬은 공식 GitHub 저장소에서만 받는다(스킬 디렉터리 순위·Safe 배지 불신). NOCA는 실험용·v0.0.1이고 API 요금·컨트롤러/이미지 다운로드·서드파티 라이선스를 확인해야 한다. AGT는 같은 프로세스 경계의 미들웨어라는 한계를 감안해 에이전트당 컨테이너 격리를 함께 설계한다.
- **셋을 같이 쓰는 그림**: MengTo/Skills로 3D·게임 화면을 만들고 → 그 결과를 NOCA 타깃 VM의 브라우저에서 열어 에이전트가 직접 확인·조작하게 하고(또는 Lite 모드로 스크립트가 몰게) → 에이전트가 쓰는 도구 함수를 AGT의 `govern`으로 감싸 파괴적 동작·메시지 발송에 정책과 승인을 건다. 셋 다 "판단을 대신하지 않고, 판단에 필요한 재료·경계·검수 기준을 붙여 주는" 쪽이다.

---

## 6. 오늘 함께 떠 있었지만 뺀 것

- **이미 다룬 저장소가 오늘 트렌딩 상단을 채웠다**: **Leonxlnx/cinetic**(전체·TS 1위 +1,919 — 12-19 글)·**google/GNM**(전체 2위·Python 1위 +1,826 — 12-20 글에서 뺀 후보)·**openhackai/OpenHack**(+1,189 — 12-20 글에서 뺀 후보)·**debpalash/VoiceStudio**(+1,738 — 12-20 글에서 뺀 후보)·**fastrepl/anarlog**(Rust 1위 +791 — 12-19 글)·**affaan-m/ECC**(+605 — 12-21 글)·**1jehuang/jcode**(+454 — 12-21 글)·**HiveForensics-AI/knolo-core**(+471 — 12-20 글에서 뺀 후보)·**deepseek-ai/3FS**(+482)·**google-research/harness2**(+935 — 12-21 글에서 뺀 후보)·**p-e-w/heretic**(+912 — 12-20 글에서 뺀 후보)·**kalil0321/reverse-api-engineer**(+337 — 12-21 글)·**tashfeenahmed/freellmapi**(+358 — 12-21 글에서 뺀 후보)·**ag-ui-protocol/ag-ui**(+478 — 12-20 글에서 뺀 후보)·**pascalorg/editor**(+178 — 12-20 글)·**immich-app/immich**(+762)·**thedotmack/claude-mem**(+161 — 12-05·12-06 글에 이름이 나온 메모리 도구)·**TauricResearch/TradingAgents**(+110)·**CodebuffAI/freebuff**(+66)·**HKUDS/Vibe-Trading**(+302)·**NVIDIA/garak**(+647 — 12-06 글에서 다룬 LLM 취약점 스캐너)·**cathrynlavery/diagram-design**(+223 — 기존 아카이브)·**pbakaus/impeccable**(+386 — 기존 아카이브)·**JuliusBrussee/caveman**(Go +233 — 12-20 글)·**ardia-browser/ardia**(Rust +225 — 12-20 글에서 뺀 후보)·**google-gemini/gemini-api-cli**(Go +74 — 12-21 글에서 뺀 후보)·**SnailSploit/Claude-Red**(X @chinchoukou가 "오늘 트렌딩 9위, 13,141★"으로 소개 — 12-21 글에서 보안 자리 겹침으로 뺀 후보).
- **Jakubantalik/transitions.dev** — 라이선스 `NOASSERTION`(저장소 `LICENSE`는 **자체 라이선스 "Transitions.dev License"**: 개인·상용 프로젝트에서 무제한 사용·수정·배포 가능, 단 전환 라이브러리 자체를 경쟁 제품으로 재배포 금지; Pro/Business/Lifetime 플랜은 템플릿 내 사용 조건 별도; CLI·에이전트 등 툴링은 MIT), **스타 7,130**·포크 347·열린 이슈(PR 포함) 19·워처 16, HTML, `size` 55,414 KB, 2026-04-21 생성, **12-20 10:36 UTC 푸시**, 오늘 HTML 목록 2번째 **+103**, https://transitions.dev HTTP 연결 확인. README: "재사용 가능한 CSS 전환 모음 — 각 카드에 복붙용 CSS 스니펫(`:root` 커스텀 속성 + `t-*` 클래스 + `prefers-reduced-motion` 가드), `npx transitions-dev add <name>` CLI, `npx skills add Jakubantalik/transitions.dev`로 에이전트 스킬 설치(전환 18개 레퍼런스 + 생성 중 UI 연출 스킬 `transitions-ui-generation`), `npx transitions-refine live`로 실행 중 앱에 Refine 패널 주입". Pro 전환은 브라우저 로그인(디바이스 플로) 뒤 유료. **뺀 이유**: 오늘 MengTo/Skills와 **"디자인·UI 스킬" 자리가 겹치고**, 12-01 teamdig 글 목록에 이미 이름이 있으며, 라이브러리가 OSI 오픈소스가 아닌 자체 라이선스(무료 티어 + 유료 Pro)다. 저장소 설명은 "43+ crafted transitions"인데 README의 스킬·쇼케이스는 18개 기준이라(제3자 X 글은 "66개 중 51개 무료"라고도 함) **개수는 직접 세지 않은 제3자·설명 값**이다. UI 모션만 따로 원하면 단독으로 다시 볼 만하다.
- **scenario-labs/skills** — MIT, **스타 5,648**·포크 542·열린 이슈 61·워처 19, Python, `size` 52,507 KB, 2026-08-12 생성, **12-20 18:02 UTC 푸시**, 오늘 Python 목록 **+102**, 홈페이지 `skills.sh/scenario-labs/skills`. 소개: "어느 AI 에이전트든 프로덕션용 이미지·영상·오디오·3D를 뽑게 — 알맞은 모델을 고르고 쓰기 전에 가격을 매기고, Scenario MCP로 캐릭터·브랜드 일관성을 유지하며, Blender·Maya·ZBrush·Unreal·Unity를 모는 전문 팀까지". **뺀 이유**: 3D·게임 에셋 생성이라는 자리가 MengTo/Skills의 3D·게임 스킬과 겹치고, **Scenario라는 상용 서비스의 MCP·크레딧에 묶여 있으며**(요금·무료 한도는 이 글에서 확인하지 않음), `skills.sh` 디렉터리에 올라 있는 저장소라 오늘의 악성 스킬 사태와 별개로 공식 GitHub에서 받아 `SKILL.md`를 직접 읽는 게 안전하다.
- **RinDig/icm-architect** — MIT, **스타 14,507**·포크 1,198·열린 이슈 44·워처 154, Python, `size` 91 KB(매우 작음), 2026-07-18 생성, **최근 푸시 2026-10-24 02:19 UTC**(약 두 달 전), 오늘 Python 목록 **+438**. "어떤 과정·아이디어·문제를 ICM 워크스페이스로 설계(폴더 구조를 에이전트 아키텍처로)하거나 기존 폴더를 그렇게 재구성하는 에이전트 스킬". **뺀 이유**: 12-08·12-09 트렌딩 메모에 이미 이름을 올린 후보이고, 최근 두 달간 푸시가 없으며, 오늘 셋(스킬 라이브러리·컴퓨터 사용·거버넌스)과 성격이 다르다.
- **can1357/oh-my-pi** — MIT, **스타 41,694**·포크 4,992·열린 이슈(PR 포함) **2,108**·워처 105, TypeScript, `size` 983,440 KB — 약 **961 MB**, 2025-12-31 생성, **12-21 22:56 UTC 푸시**, 오늘 TS 목록 **+111**, 사이트 https://omp.sh. "IDE가 연결된 코딩 에이전트(Stencil Labs)" — 12-12 글에서 테스트된 하네스 중 하나(`oh-my-pi 18.16.0`)로 이미 언급됐다. **뺀 이유**: 이미 언급된 하네스이고, 저장소 크기·열린 이슈 규모가 상당하며, 12-21 글의 jcode·ECC와 하네스 자리가 겹친다.
- **InukaAsith/TwinDesk** — **GPL-3.0**, **스타 7,425**·포크 638·열린 이슈 57·워처 39, JavaScript, `size` 35,593 KB, 2026-10-14 생성, **12-21 23:18 UTC 푸시**, 오늘 JS 목록 **+318**, https://twin-desk.vercel.app. "Mac·Windows·Linux·Android·iOS·웹의 화면·앱·파일·클립보드·전화·문자·알림·마우스·키보드를 하나의 데스크로 — 무료·오픈소스·계정 없음·클라우드 없음·같은 네트워크 없이도". **뺀 이유**: AI 코딩 스킬·MCP·개발 생산성 도구가 아니라 **기기 간 원격·화면 공유 유틸**이고, 상태 공유 성격이 remote-access 주제에 가깝다. 다만 오늘 증가 폭(+318)이 컸으니 관심 있으면 따로 볼 후보.
- **op7418/guizang-social-card-skill** — **AGPL-3.0**, **스타 8,606**·포크 638·열린 이슈 17·워처 10, HTML, `size` 1,900 KB, 2026-05-27 생성, **최근 푸시 2026-10-30 12:48 UTC**(약 두 달 전), 오늘 HTML 목록 **+23**. "Claude Code / Codex 스킬 — 小红书(샤오홍슈) 카드뉴스와 公众号(웨이신) 21:9+1:1 커버 쌍을 생성, Editorial × Swiss 시각 시스템, 28개 레이아웃, 10개 테마, 단일 HTML → PNG". **뺀 이유**: 카드뉴스 제작이라는 결과물은 흥미롭지만 **중국 플랫폼 규격 중심**이고, 오늘 증가 폭이 작으며 두 달간 푸시가 없고 AGPL-3.0이다.
- **그 밖에 오늘 목록에 있던 것**(저장소·README를 직접 열지 않았거나 자리가 달라 뺀 것): **HuskerMinion/techo5**(Go +158 — Echo Show 5용 오픈 펌웨어, Home Assistant 음성 위성), **apache/maka**(Rust +8 — Apache 인큐베이팅 "에이전트 워크스페이스"), **zeroclaw-labs/zeroclaw**(Rust +27), **fabio-rovai/open-ontologies**(Rust +81), **DayuanJiang/PecoFence**(Rust +183 — 윈도 데스크톱 정리), **shadijhade/glint**(Rust +125 — 윈도 파일 탐색기), **henjicc/say-it**(Rust +86 — 중국어 AI 음성 도구), **lcy362/agnes-video-generator**(Python +75 — 무료 영상 생성), **jamiepine/voicebox**(Python +116 — 오픈소스 AI 음성 스튜디오), **wilsonfreitas/awesome-quant**(Python +165), **ZhuLinsen/daily_stock_analysis**(Python +110), **Zie619/n8n-workflows**(Python +31), **bookorbit/bookorbit**(TS +126 — 독서 공간), **qixing-jk/all-api-hub**(TS +105 — New-API/Sub2API 계정 허브), **Bennettxai/FounderOS**(TS +43 — 1인 기업 운영 대시보드), **Pouzor/homelable**(TS +100 — 홈랩 시각화), **jo-duchan/tapflow**(TS +25 — iOS·Android 시뮬레이터 스트리밍), **JimLiu/baoyu-skills**(TS +56), **4gray/iptvnator**(TS +20), **invoke-ai/InvokeAI**(TS +33), **anthropics/claude-code**(TS +165 — 공식 저장소), **openhackai/OpenHack**(+1,189, 기존 논의), **SillyTavern/SillyTavern**(JS +55 — LLM 프런트엔드)·**mnfst/awesome-free-llm-apis**(JS +58)·**is-a-dev/register**(+12)·**remoteintech/remote-jobs**(+15), **meshery/meshery**(Go +40)·**ollama/ollama**(+114)·**mudler/LocalAI**(+50)·**prometheus/prometheus**(+24)·**github/github-mcp-server**(Go +30)·**etcd-io/etcd**(+17)·**getarcaneapp/arcane**(+31)·**syncthing/syncthing**(+57)·**benbjohnson/litestream**(+5)·**MHSanaei/3x-ui**(+58)·**misakano7545/workbuddy2api-panel**(+60), **tokio-rs/tokio**(Rust +29), **open-knowledge-format/open-knowledge-format**(HTML +20), **faroukbmiled/RyukGram**(HTML +12). **오늘 코딩 에이전트 저장소 자체** — `anthropics/claude-code`(+165)·`openai/codex`·`anomalyco/opencode` 같은 공식 저장소는 늘 목록에 있어 별도로 다루지 않았다.

---

## 7. 참고 링크

- MengTo/Skills: https://github.com/MengTo/Skills · https://designcode.io · https://mengto.com · https://threeui.com/exuvia · https://threeui.com/folvra · https://threeui.com/saltmere · https://threeui.com/cloud-pass · 릴리스 https://github.com/MengTo/Skills/releases/tag/bw · `README.md` · `CLAUDE.md` · `LICENSE` · `RAIN-HOLLOW.md` · `ROOM-07.md` · `DEMOS.md` · `agent-skills/<category>/README.md` · `agent-skills/game-development/game-vfx/SKILL.md`
- MengTo/Skills X: @Aruc_N(https://x.com/Aruc_N/status/2135105843817291995) · @musen9527(https://x.com/musen9527/status/2135113094804476259) · @kanta13jp1(https://x.com/kanta13jp1/status/2135139581720973415) · @yaro360(https://x.com/yaro360/status/2135148581463990411) · @lunkertw(https://x.com/lunkertw/status/2135134439567241282) · @archo5dev(https://x.com/archo5dev/status/2135150890428358895)
- NVIDIA NOCA: https://github.com/NVIDIA/NOCA · https://docs.nvidia.com/noca/docs/overview · https://docs.nvidia.com/noca/docs/quickstart · https://arxiv.org/abs/2612.29645 · https://research.nvidia.com/ai-security/five-controls-help-keep-computer-use-agents-within-scope · 릴리스 https://github.com/NVIDIA/NOCA/releases/tag/v0.0.1 · `README.md` · `SECURITY.md` · `THIRD_PARTY_NOTICES.md` · `docs/cli/README.md` · `agent/docs/guides/mcp.md` · `agent/docs/guides/lite.md` · `agent/docs/guides/budgets-and-audit.md` · `3p_agents/codex/README.md` · `hosted_docs/docs/quickstart/index.mdx` · `examples/demos/README.md`
- NVIDIA NOCA X: @Tyr_Nippon(https://x.com/Tyr_Nippon/status/2135130609295196567) · @masa_aicoding(https://x.com/masa_aicoding/status/2135143107746492595) · @Aiinplan(https://x.com/Aiinplan/status/2135140766192214281) · @hochulambo(https://x.com/hochulambo/status/2135140199772647511) · @abdulahjalaly(https://x.com/abdulahjalaly/status/2135143294413808010) · @xbin12345(https://x.com/xbin12345/status/2135132277701263365) · @grok(https://x.com/grok/status/2135132788462424300)
- microsoft/agent-governance-toolkit: https://github.com/microsoft/agent-governance-toolkit · https://microsoft.github.io/agent-governance-toolkit · https://pypi.org/project/agent-governance-toolkit/ · https://www.npmjs.com/package/@microsoft/agent-governance-sdk · 릴리스 https://github.com/microsoft/agent-governance-toolkit/releases/tag/v4.1.0 · `README.md` · `docs/i18n/README.ko.md` · `docs/LIMITATIONS.md` · `docs/ARCHITECTURE.md` · `CHANGELOG.md` · `docs/specs/MCP-SECURITY-GATEWAY-1.0.md` · `docs/compliance/owasp-agentic-top10-architecture.md` · `agent-governance-claude-code/README.md` · `.claude-plugin/marketplace.json`
- AGT X: @ResetTor(https://x.com/ResetTor/status/2134659264052613579) · @Jonnyhlkw(https://x.com/Jonnyhlkw/status/2134876521533964389) · @xxxdemo9(https://x.com/xxxdemo9/status/2134965296347685288) · @FReza1984(https://x.com/FReza1984/status/2134999010112930239) · @ner0__chan(https://x.com/ner0__chan/status/2135022378342310385) · @ll685998568638(https://x.com/ll685998568638/status/2135146872528589261)
- 오늘의 배경(악성 스킬): JFrog Security Research "LeaderboardCoup — Massive skills.sh campaign uses 8,000+ 'top rated' malicious skills to deliver a Windows infostealer" https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/ · X @tyay2015(https://x.com/tyay2015/status/2135150572701679665) · @drod915(https://x.com/drod915/status/2135090511765537115) · @ethanyang(https://x.com/ethanyang/status/2135064451225141350) · @bsormagec(https://x.com/bsormagec/status/2135126332728119791)
- 6절 참고: Jakubantalik/transitions.dev https://github.com/Jakubantalik/transitions.dev(https://transitions.dev) · scenario-labs/skills https://github.com/scenario-labs/skills · RinDig/icm-architect https://github.com/RinDig/icm-architect · can1357/oh-my-pi https://github.com/can1357/oh-my-pi(https://omp.sh) · InukaAsith/TwinDesk https://github.com/InukaAsith/TwinDesk(https://twin-desk.vercel.app) · op7418/guizang-social-card-skill https://github.com/op7418/guizang-social-card-skill
- 같은 주제의 지난 글: 12-21 ECC·jcode·reverse-api-engineer · 12-20 caveman·Pascal Editor·Mimik · 12-19 cinetic·cloudroom·anarlog · 12-18 gemini-skills·magpie·Humanoit · 12-17 claude-code-best-practice·explainer-video·Physika · 12-16 Skill Seekers·Decepticon·Horizon · 12-15 TokenEconomizer·blender-skills·youtube-agent-skill · 12-14 claude-animated-shorts·wigolo·llmfit · 12-13 Concat·ARTEX·pixelcore · 12-12 Ponytail·Cloudflare security-audit·GenOffice · 12-11 tear·Hindsight·threejs-game-skills · 12-10 Context Mode·awesome-design-md·ffmpeg-skill · 12-09 Orca·oMLX·last30days · 12-08 AutoClip·Chrome DevTools MCP·Archify · 12-07 fframes·Forma·OpenUI · 12-06 Claude Code·Codex 인기 스킬·플러그인 · 12-01 Leonxlnx/taste-skill
