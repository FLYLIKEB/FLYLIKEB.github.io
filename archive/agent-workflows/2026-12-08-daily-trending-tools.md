---
image: "https://flylikeb.github.io/archive/assets/covers/agent-workflows.webp"
title: "잘라 만들고 · 진짜 브라우저로 확인하고 · 코드베이스를 그려 읽는 세 가지 — AutoClip · Chrome DevTools MCP · Archify (2026-12-08)"
archive_category: agent-workflows
date: 2026-12-08
summary: "롱폼을 세로 클립으로 자동 컷하는 AutoClip(로컬 우선, MCP·스킬 내장), 에이전트가 실제 Chrome을 열어 콘솔·네트워크·성능을 직접 보게 하는 공식 chrome-devtools-mcp, 코드베이스를 인터랙티브 다이어그램과 의존성 진단으로 바꾸는 Archify — 2026-12-08 기준 저장소·라이선스·스타·설치 명령·주의점을 하나씩 확인했다."
tags: ["AutoClip", "OpusClip", "숏폼", "chrome-devtools-mcp", "MCP", "Chrome DevTools", "Archify", "다이어그램", "아키텍처 진단", "에이전트 스킬", "Claude Code", "Codex"]
---

# 잘라 만들고 · 진짜 브라우저로 확인하고 · 코드베이스를 그려 읽는 세 가지 — AutoClip · Chrome DevTools MCP · Archify (2026-12-08)

- **무엇을 정리했나**: 2026-12-06~12-08 사이 GitHub 트렌딩과 X에서 반복해서 보인 도구 중, (1) 영상을 잘라 결과물을 만드는 쪽, (2) 만든 웹 결과물을 에이전트가 직접 확인하는 쪽, (3) 코드베이스를 읽고 설명하는 쪽 — 이렇게 세 방향에서 실제로 붙여 볼 만한 것 세 개를 골랐다. **AutoClip**(`zhouxiaoka/autoclip`), **Chrome DevTools MCP**(`ChromeDevTools/chrome-devtools-mcp`), **Archify**(`tt-a1i/archify`).
- **확인 시각**: 2026-12-08 08:20~08:35 (KST). 아래 스타·포크·라이선스·생성일·최근 푸시는 모두 이 시각 `gh api`로 직접 읽은 값이고, 트렌딩 수치는 같은 시각 `github.com/trending`의 오늘/이번 주 목록에서 읽었다. npm·PyPI 버전은 각 레지스트리에서, 릴리스 날짜는 GitHub Releases API에서 확인했다.
- **표기**: **저장소 주장**은 README·릴리스 노트에 적힌 값, **제3자 확인**은 다른 사람이 직접 써 보고 남긴 게시물, **직접 확인**은 이 글에서 API·레지스트리·페이지로 확인한 값이다. 셋을 섞지 않았다.
- **성격**: 순위나 통계가 아니다. 이틀 사이 트렌딩 목록과 X 게시물에 오른 것 중 성격이 겹치지 않는 셋을 골라, "무엇을 대체하고, 어떻게 깔고, 어디서 깨지는지"만 적었다.

---

## 1. 한 줄 결론

- 셋은 서로 다른 자리에 놓인다. **AutoClip은 결과물을 만드는 쪽**(긴 영상 → 세로 클립), **Chrome DevTools MCP는 결과물을 확인하는 쪽**(에이전트가 실제 Chrome을 연다), **Archify는 결과물의 구조를 읽는 쪽**(코드베이스 → 다이어그램·진단)이다.
- 라이선스는 셋 다 자유롭다. AutoClip **MIT**, Chrome DevTools MCP **Apache-2.0**, Archify **Apache-2.0**. GPL처럼 전염되는 조건은 없다.
- 대신 **값을 치르는 자리가 다르다**. AutoClip은 AI 모델 API 사용료(또는 로컬 모델의 GPU·시간), Chrome DevTools MCP는 브라우저가 가진 로그인·쿠키를 에이전트에 넘기는 **권한**, Archify는 답변마다 붙는 페이지 생성 **토큰**이다.
- 셋 중 "지금 바로 쓸 수 있는 것"은 AutoClip이다. 설치 파일이 있고, API 키 없이도 내장 예제로 한 번 돌려 볼 수 있다. Chrome DevTools MCP와 Archify는 Node.js가 필요하고, 에이전트 설정 파일을 한 번 만져야 한다.

| | AutoClip | Chrome DevTools MCP | Archify |
|---|---|---|---|
| 하는 일 | 긴 영상을 세로 클립으로 자동 컷 | 에이전트가 실제 Chrome을 조작·검사 | 코드베이스·계획을 인터랙티브 HTML로 |
| 형태 | 데스크톱 앱 + CLI + MCP + 스킬 | MCP 서버 + CLI + 스킬 8종 | 에이전트 스킬(CLI 포함) |
| 스타 (12-08 08:24) | 23,001 | 61,747 | 105,378 |
| 라이선스 | MIT | Apache-2.0 | Apache-2.0 |
| 저장소 생성 | 2025-07-08 | 2025-09-11 | 2026-04-15 |
| 최근 푸시 | 2026-12-07 | 2026-12-07 | 2026-12-07 |
| 트렌딩 | 이번 주 +4,162 | 오늘 +432 | 오늘 +751 |
| 요구 사항 | macOS(Apple Silicon)·Windows, 또는 Python 3.10+·FFmpeg | Node.js LTS, Chrome 안정판 | Node.js 18 이상 |
| 한 줄 위험 | 클라우드 모델은 내 키·내 사용량 | 브라우저의 로그인·쿠키까지 노출 | 결과가 "검증됨"과 "맞음"은 다르다 |

---

## 2. AutoClip — 롱폼을 세로 클립으로, 자르기·자막·커버·문안까지 한 번에

**저장소**: https://github.com/zhouxiaoka/autoclip · **사이트**: https://autoclip.tv · **PyPI**: `autoclip-mcp`

### 2-1 무엇인가

- README 첫 줄이 "**The open-source OpusClip alternative** — local-first AI clipping & MCP server, zero subscriptions"다. 긴 영상(팟캐스트·인터뷰·강의·게임 방송)을 넣으면 **하이라이트를 찾고, 말하는 사람을 따라 화면을 잡고(9:16), 자막을 태우고, 커버와 제목·게시 문안까지 만들어** 플랫폼별 클립으로 내보낸다.
- 겨냥하는 대상이 분명하다. 유료 클리핑 서비스(대표적으로 OpusClip은 월 $29까지 언급된다)를 **로컬 실행 + 내 API 키**로 대체하는 것. 자르기와 렌더링은 내 컴퓨터에서 하고, 분석만 클라우드 모델을 쓰거나 Ollama·LM Studio로 완전히 로컬에서 돌린다.
- v1.6에서 **AI Style Cloner**가 붙었다. 마음에 드는 바이럴 숏폼 하나를 넣으면 그 **타이포그래피·색·모션·3D 깊이**를 뽑아 `.zip` 템플릿으로 만들고, 내 영상에 미리 입혀 브랜드 색·크기를 조정해 저장한다. README는 36개 템플릿(그중 31개는 원격 업데이트)과 "Brand Kit"를 함께 내세운다.

### 2-2 규모·상태 (직접 확인)

| 항목 | 값 |
|---|---|
| 스타 / 포크 | 23,001 / 3,065 |
| 라이선스 | MIT |
| 주 언어 | Python (Rust·TypeScript·CSS 등 혼합) |
| 저장소 생성 | 2025-07-08 |
| 최근 푸시 | 2026-12-07 15:58 UTC |
| 최신 릴리스 | `v1.7.0` (2026-12-07 09:38 UTC) |
| PyPI | `autoclip-mcp` 1.7.0 |
| 트렌딩 | GitHub 이번 주 목록에서 **+4,162 스타** |

- 릴리스가 빠르다. 12-04 `v1.6.8` → 12-06 `v1.6.9` → 12-07 `v1.7.0`. `v1.7.0`은 기능 추가보다 **실패 복구**가 중심이다: 같은 서비스 안에서 모델 후보를 바꿔 가며 재시도, 검증된 백업 연결로 2단계 우회, 401/402/429에서 끊긴 지점부터 재개, 로컬 모델 예산 초과 시 구제, 자막이 없으면 플랫폼 자동 자막 재사용, 클라우드↔로컬 전사(ASR) 상호 폴백, 그래도 안 되면 **로컬 오디오 에너지 기반 보장 컷**(`local_fallback_slicer`)으로 빈손으로 돌아가지 않게 하는 체인.

### 2-3 무엇이 되나

- **입력**: 링크(yt-dlp), 로컬 파일, **라이브 리플레이**(OBS·Twitch·YouTube·Kick·Discord, v1.6). OBS WebSocket(4455)에 붙으면 방송이 끝난 뒤 자동으로 클립 작업을 큐에 넣는다.
- **처리**: 하이라이트 탐지 → 화자 추적·9:16 리프레임 → 자막(플랫폼 자막·클라우드 ASR·로컬 Whisper/SenseVoice) → 커버·제목 → 게시 문안.
- **출력·게시**: TikTok·Shorts·Reels·YouTube·Douyin·Xiaohongshu·Bilibili 규격. v1.6.9에서 **13개 플랫폼 커넥터**(Zernio·Bluesky 경유)와 Bilibili 직접 게시가 붙었다. `--export-kits`로 클립별 산출물 묶음도 뽑는다.
- **에이전트 연결**: 같은 저장소가 MCP 서버(`autoclip-mcp`), `autoclip`·`template-cloner` 스킬, Claude Code·Codex용 플러그인 매니페스트를 함께 배포한다. "말로 시켜서 영상 자르기"가 목적이다.

### 2-4 설치

```sh
# 1) 데스크톱 앱 (가장 빠름) — Releases에서 aarch64.dmg(Apple Silicon) / x64-setup.exe
#    Python·FFmpeg가 앱에 포함된다.

# 2) CLI / MCP (Python 3.10+ · FFmpeg 필요)
uvx autoclip-mcp                 # MCP 서버 실행
pip install autoclip-mcp         # CLI 설치

# Claude Code에 MCP로 붙이기
claude mcp add autoclip -- uvx autoclip-mcp

# 플러그인으로 스킬까지 한 번에
#   Claude Code: /plugin marketplace add zhouxiaoka/autoclip
#   Codex:       codex plugin marketplace add zhouxiaoka/autoclip
#                codex plugin add autoclip@autoclip
npx skills add zhouxiaoka/autoclip
```

```sh
# CLI 예시 (README)
autoclip produce talk.mp4 --srt talk.srt --platform tiktok --portrait-style podcast --json
autoclip outputs PROJECT_ID --export-kits
```

- 데스크톱 앱은 첫 실행 때 **미서명 빌드**라 macOS에서 격리 속성이 붙는다. README가 안내하는 대로 `xattr -dr com.apple.quarantine "/Applications/AutoClip Desktop.app"` 또는 시스템 설정 → 개인정보 보호 및 보안 → "그래도 열기"로 연다. 서명·공증은 아직 이슈(#119)로 추적 중이다.

### 2-5 왜 쓸 만한가

- **릴스·쇼츠를 만드는 사람에게 병목이 옮겨간다.** "어디를 자를까"보다 "자막·커버·문안을 붙이는 일"이 오래 걸리는데, 그 네 단계를 한 번에 돌린다.
- **스타일 클론이 실질적이다.** 좋아하는 릴스의 타이포·색·모션을 템플릿으로 뽑아 두면, 다음 영상부터는 같은 톤이 자동으로 입혀진다. 매번 편집기에서 폰트·자간을 다시 맞추는 일이 줄어든다.
- **로컬 우선**이라 영상 원본을 클라우드에 올리지 않아도 된다. 클라우드 모델을 쓰더라도 올라가는 것은 **전사 텍스트**(와 비전 모델이 보는 샘플 프레임)뿐이라고 README가 밝힌다.
- README의 자체 측정(저장소 주장): Apple Silicon에서 **2시간 52분 영상 → 클립 10개, 29.5분**, LLM 비용 약 **¥0.20**(qwen-plus 기준, 클라우드 ASR·AI 이미지 생성 제외).

### 2-6 주의점

- **"무료"는 프로그램 값이다.** MIT 라이선스로 앱은 무료지만, 클라우드 모델로 분석·전사·커버를 만들면 **내 API 키로 쓴 만큼** 나간다. 제3자 게시물도 같은 점을 먼저 짚는다 — "앱은 무료, 클라우드 AI는 네 키로 종량 과금, 로컬 모델은 대신 PC 성능이 필요하다"(@Jose_ub_, 12-07).
- **링크 입력은 yt-dlp로 받아 온다.** 남의 영상을 내려받아 자르는 일은 플랫폼 약관·저작권 문제와 맞닿는다. README도 "원본 저작권은 원제작자에게 있다"고 적는다. 내가 찍은 영상, 또는 사용 허락이 있는 소재에 쓰는 쪽이 안전하다.
- **데스크톱 앱은 Apple Silicon macOS와 Windows x64만** 공식 지원이다. Intel Mac·Linux는 Docker 자체 호스팅으로 간다. CLI/MCP만 쓰려면 macOS·Linux 어디서든 Python 3.10+와 FFmpeg가 있으면 된다.
- **v1.x가 빠르게 바뀐다.** `v1.7.0`이 "실패 복구" 릴리스라는 사실 자체가, 그 전까지 상류 API 장애·재시작에 작업이 끊겼다는 뜻이다. 중요한 영상은 중간 산출물(SRT·체크포인트)을 남기는 흐름으로 쓰는 편이 낫다.
- **자동 게시는 계정 권한을 넘긴다.** 13개 플랫폼 커넥터는 Zernio·Upload-Post 같은 외부 경유지를 쓴다. 처음에는 다운로드만 하고 직접 올리는 쪽이 안전하다.
- 로컬 전사·3D 프레이밍은 별도 워커 프로세스로 돌지만, 긴 영상은 CPU·GPU·디스크를 오래 잡는다. README 기준 렌더 전 **2GB 미만 디스크**면 사전에 막는다.

---

## 3. Chrome DevTools MCP — 에이전트가 진짜 Chrome을 열고 콘솔·네트워크·성능을 본다

**저장소**: https://github.com/ChromeDevTools/chrome-devtools-mcp · **문서**: https://developer.chrome.com/docs/devtools/agents

### 3-1 무엇인가

- Chrome DevTools 팀이 직접 관리하는 **MCP 서버이자 CLI**다. 요약하면 "코딩 에이전트에게 실제 Chrome 브라우저를 쥐여주는 것". README 첫 줄도 "Chrome DevTools for agents"다.
- 에이전트가 흔히 하는 일을 대신한다: 콘솔 에러를 복사해 붙여넣기, 스크린샷을 손으로 찍어 보여주기, "왜 안 되는지" 추측하기. 이 서버를 붙이면 에이전트가 **직접 페이지를 열고, 클릭하고, 네트워크 요청과 콘솔 메시지를 읽고, 성능 트레이스를 기록**한다.
- 구성은 세 겹이다. **MCP 서버**(도구 호출), **CLI**(`chrome-devtools` 명령), 그리고 **스킬 8종**. 스킬은 `chrome-devtools`, `chrome-devtools-cli`, `a11y-debugging`, `cookie-debugging`, `debug-optimize-lcp`, `inspect-in-devtools`, `memory-leak-debugging`, `troubleshooting`이다.

### 3-2 규모·상태 (직접 확인)

| 항목 | 값 |
|---|---|
| 스타 / 포크 | 61,747 / 5,184 |
| 라이선스 | Apache-2.0 |
| 언어 | TypeScript |
| 저장소 생성 | 2025-09-11 |
| 최근 푸시 | 2026-12-07 16:16 UTC |
| 최신 릴리스 | `chrome-devtools-mcp-v1.15.0` (2026-12-02) |
| npm | `chrome-devtools-mcp` 1.15.0 (2026-12-02) |
| 트렌딩 | GitHub 오늘 목록에서 **+432 스타** |

- 새로 나온 도구는 아니다(2025-09 생성). 12-07 하루 동안 다시 목록에 오르며 **+432**가 붙었고, X에서 "콘솔 에러 복붙 그만하라"는 글들이 같은 날 여러 개 돌았다. 이번 주의 "새것"이라기보다 **이번 주에 다시 주목받은 표준 도구**로 보는 게 맞다.

### 3-3 무엇이 되나

- **성능**: DevTools로 트레이스를 기록하고 실행 가능한 인사이트를 뽑는다. 필요하면 트레이스 URL을 Google CrUX API에 보내 **실사용자 필드 데이터**까지 붙인다.
- **디버깅**: 네트워크 요청, 스크린샷, 콘솔 메시지(**소스맵이 적용된 스택 트레이스** 포함)를 읽는다.
- **자동화**: 내부적으로 puppeteer를 쓰고, 동작 뒤 결과를 기다린다. "클릭했는데 아직 안 떴다"를 에이전트가 알아서 기다린다.
- **CLI**: MCP 없이 터미널에서도 같은 일을 한다. `chrome-devtools navigate_page 1 --url "https://…"`, `chrome-devtools take_screenshot 1 --filePath shot.png`, `chrome-devtools stop`.
- **스킬**: 접근성 감사, 쿠키·세션 디버깅, LCP 개선, 메모리 누수 추적처럼 목적별 절차가 스킬로 들어 있다. 플러그인으로 설치하면 MCP 서버와 스킬이 함께 깔린다.

### 3-4 설치

```json
// MCP 클라이언트 설정 (Claude Code·Cursor·VS Code·Antigravity 등)
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": ["-y", "chrome-devtools-mcp@latest"]
    }
  }
}
```

```sh
# 플러그인으로 MCP + 스킬 8종 한 번에
#   Claude Code: /plugin marketplace add ChromeDevTools/chrome-devtools-mcp
#                /plugin install chrome-devtools-mcp@chrome-devtools-plugins
#   Codex:       codex plugin marketplace add ChromeDevTools/chrome-devtools-mcp
#                codex plugin add chrome-devtools-mcp@chrome-devtools-plugins

# CLI만
npm i chrome-devtools-mcp@latest -g
chrome-devtools navigate_page 1 --url "https://developers.chrome.com"
```

- 첫 확인용 프롬프트(README): `Check the performance of https://developers.chrome.com`. 브라우저가 열리고 트레이스가 기록되면 연결된 것이다.
- 요구 사항: **Node.js LTS**, **Chrome 안정판 이상**, npm. 공식 지원은 Chrome과 Chrome for Testing뿐이고, 다른 Chromium 계열은 "될 수도 있지만 보장하지 않는다".

### 3-5 왜 쓸 만한가

- **"에이전트가 만든 페이지가 이상하다"에서 시간을 줄인다.** 코드만 읽고 추측하는 대신, 실제 DOM·콘솔·네트워크를 보고 고친다. 특히 로컬에서 띄운 내 앱을 에이전트가 직접 열 수 있다는 점이 크다.
- **성능 개선을 수치로 닫을 수 있다.** 트레이스 → 병목 → 수정 → 재측정을 같은 세션에서 돈다. 제3자 사례: 한 개발자가 Astro 사이트를 이 MCP로 측정·수정·재측정해 **LCP 2.89초 → 1.25초**, 이미지 낭비 **10.6MB → 44.6KB**로 줄였다고 12-07에 적었다(@dubhunter). 도구의 성능이 아니라 그 사람 사이트의 개선 수치다.
- **공식 도구라 인터페이스가 안정적이다.** Chrome DevTools 팀이 유지하고, 릴리스·문서·이슈가 공개돼 있다. 서드파티 브라우저 MCP보다 "무엇이 노출되는지"가 문서에 적혀 있다.

### 3-6 주의점

- **브라우저에 있는 것을 전부 넘긴다.** README가 직접 경고한다: "브라우저 인스턴스의 내용을 MCP 클라이언트에 노출하므로, 공유하고 싶지 않은 민감·개인 정보를 피하라". 로그인된 개인 Chrome 프로필로 붙이면 **쿠키·세션·메일 화면까지 에이전트가 읽을 수 있는 권한**을 주는 것과 같다. 전용 프로필이나 Chrome for Testing을 쓰는 편이 낫다.
- **사용 통계가 기본 켜짐**이다(도구 호출 성공률·지연·환경 정보). `--no-usage-statistics` 또는 `CHROME_DEVTOOLS_MCP_NO_USAGE_STATISTICS=1`로 끈다.
- **성능 도구는 트레이스 URL을 Google CrUX API로 보낼 수 있다.** 끄려면 `--no-performance-crux`.
- **업데이트 확인이 npm 레지스트리를 주기적으로 조회**한다(`CHROME_DEVTOOLS_MCP_NO_UPDATE_CHECKS`로 끔).
- **MCP 보안 서열에서 '높은 권한' 쪽에 놓인다.** 12-07에 돌던 정리글은 MCP를 "얼마나 큰 피해를 줄 수 있나" 순으로 나열하며 브라우저 계열(Playwright·Chrome DevTools)을 코드·문서 계열보다 위에 두고, **읽기 전용부터 시작**하라고 권했다(@Shashankyadav30). 브라우저 MCP는 "에이전트에게 로그인된 브라우저를 주는 일"로 취급해야 한다.
- **CI·서버리스에는 그대로 안 맞는다.** Chrome이 실제로 떠야 하고, 헤드리스 환경이면 Chrome for Testing 설치와 실행 옵션을 따로 잡아야 한다.

---

## 4. Archify — 코드베이스와 계획을, 열어 볼 수 있는 HTML 한 장으로

**저장소**: https://github.com/tt-a1i/archify · **사이트**: https://archify.si

### 4-1 무엇인가

- "이해하거나, 계획하거나, 공유하고 싶은 것을 인터랙티브 비주얼로 바꾼다"는 에이전트 스킬이다. Claude Code·Codex·Cursor·OpenCode·GitHub Copilot·Devin에서 돌고, 결과물은 **설치 없이 열리는 독립 HTML 한 파일**이다.
- 두 가지 산출물이 있다. **다이어그램**(10종)과 **원페이지 설명(Explainer)**. Explainer는 결론을 먼저 쓰고, 질문 하나당 패널 하나를 두고, 인용에는 번호를 붙이며, 저장소 발췌는 **커밋에 고정**해 원문 카드로 연다.
- 이 글에서 주목한 부분은 **Architecture Diagnosis**다. 저장소를 읽고 **의존성 순환, 강하게 결합된 모듈, 복잡도 핫스팟, 레이어 규칙 위반**을 뽑아 각각을 소스 위치와 연결하고, 고칠 일을 에이전트에 넘길 작업으로 만든다. 지원 언어는 JS/TS·Python·Java·Go·Rust·C·C++이고 결과는 오프라인 HTML 한 장이다.

### 4-2 규모·상태 (직접 확인)

| 항목 | 값 |
|---|---|
| 스타 / 포크 | 105,378 / 7,248 |
| 라이선스 | Apache-2.0 |
| 언어 | JavaScript |
| 저장소 생성 | 2026-04-15 |
| 최근 푸시 | 2026-12-07 16:32 UTC |
| 최신 릴리스 | `v3.3.5` (2026-12-06) |
| 열린 이슈 | 371 |
| 트렌딩 | GitHub 오늘 목록에서 **+751 스타** |

- README에는 창작자가 올린 **2026-09-01 GitHub 주간 트렌딩 1위** 스크린샷과 QbitAI 인터뷰 링크가 있다. 즉 이번 주에 처음 뜬 프로젝트가 아니라, 9월에 한 번 크게 뜬 뒤 **이번 주에 다시 목록에 오른** 쪽이다(12-06에 v3.3.5 릴리스).

### 4-3 무엇이 되나

- **10종 다이어그램**: Architecture, Workflow, Sequence, Data Flow, Lifecycle, ERD, Class, Tree, Timeline, Waterfall. ERD는 테이블·컬럼 타입·키·관계 카디널리티까지, Timeline은 "관측된 시각인지 예시인지"를 구분해 적는다.
- **Architecture Delta**: Before/Delta/After 스냅샷을 비교해 기계 판독용 영수증을 낸다. 설계 변경이나 PR 리뷰에 쓴다(단, 영향·위험·머지 안전성은 **추론하지 않는다**고 명시한다).
- **Story 모드와 영상**: 다이어그램에 타임라인·캡션을 붙여 **1080p 60fps WebM/MP4**로 녹화한다. 여러 다이어그램을 한 페이지로 엮을 수도 있다.
- **PR/MR 워크스루**: 기본 설치에 `archify-pr` 컴패니언이 포함된다. 문서·락파일·포맷 변경에는 조용하고, 실질적인 diff에만 다이어그램을 제안한다.
- **내보내기**: PNG·WebP·JPG 긴 이미지, PDF 인쇄, 1200×630 경로 공유 카드. 테마는 라이트/다크.

### 4-4 설치

```sh
# 에이전트에게 맡기는 방법 (가장 간단)
#   "Install Archify for me by reading https://raw.githubusercontent.com/tt-a1i/archify/main/llms.txt"

# 프롬프트 없이, Claude Code에만
npx -y skills@latest add https://archify.si --skill archify --skill archify-pr \
  --agent claude-code --global --copy --yes

# Codex에만
npx -y skills@latest add https://archify.si --skill archify --skill archify-pr \
  --agent codex --global --copy --yes

# 설치 없이 한 번 써 보기
npx skills use tt-a1i/archify@archify --agent codex
```

- 요구 사항은 **Node.js 18 이상**이다(Claude.ai 웹에서 쓰려면 샌드박스에 Node가 있어야 한다고 README가 적는다).

### 4-5 왜 쓸 만한가

- **낯선 코드베이스를 "읽는 순서"로 바꾼다.** 파일을 훑는 대신 시스템 경계·호출 순서·데이터 흐름을 한 장에서 보고, 노드를 눌러 상세를 확인한다. 의존성 순환·결합도는 눈으로 찾기 어려운 종류라 진단 쪽 값어치가 크다.
- **결과물이 파일로 남는다.** HTML 한 장이라 저장소·노션·메일에 그대로 붙일 수 있고, 받는 사람은 설치 없이 연다. 발표 자료나 포트폴리오 설명에 쓰기 좋다.
- **출처 고정이 된다.** 저장소 발췌는 특정 커밋에 고정돼 열리므로, "그때 그 코드"와 대조할 수 있다. 이 부분은 제3자도 같은 날 짚었다(@prds9888, 12-07).
- **한국어 README가 있다**(`README_KO.md`, 24KB). 명령·모드 설명을 원문 그대로 읽을 수 있다.

### 4-6 주의점

- **"검증된 HTML"이 "맞는 그림"은 아니다.** Archify는 스키마 검증·영수증을 내지만, 다이어그램의 **내용**은 모델이 읽고 쓴 것이다. 중요한 문서에 쓰기 전에 근거 코드와 대조해야 한다. Architecture Diagnosis도 "고칠 후보"를 주는 것이지, 자동 수정이 아니다.
- **열린 이슈가 371개다.** 빠르게 기능이 붙는 만큼 거친 부분도 많다. 버전이 자주 올라가므로(v3.3.3 → 3.3.4 → 3.3.5가 11-30~12-06) 결과가 갑자기 달라질 수 있다.
- **업데이트 확인이 네트워크를 한 번 쓴다.** 고정된 매니페스트만 GET하고 버전·프로젝트·프롬프트·계정 정보는 보내지 않는다고 README가 적는다. 끄려면 `ARCHIFY_UPDATE_CHECK_DISABLED=1`.
- **`always-on` 모드는 답변마다 페이지를 붙인다.** 토큰이 늘어난다. 처음에는 기본값(`offer`)으로 두고, 필요할 때만 `[archify explainer: proactive]`로 올리는 편이 낫다.
- **같은 계열이 이미 있다.** 11-30에 정리한 `diagram-design`(정적 HTML+SVG, 54종, 그림자 없음)과 목적이 겹친다. 차이는 **상호작용과 코드 진단**이다. 발표·카드용 정적 그림이면 diagram-design, 저장소를 읽고 설명·진단하는 쪽이면 Archify.
- **자동 Mermaid 파싱·호스팅 공유·WYSIWYG 편집은 범위 밖**이라고 명시한다. 직접 손으로 고치는 편집기를 기대하면 안 된다.

---

## 5. 셋 중 무엇을 먼저 볼까

| 하려는 일 | 먼저 볼 도구 | 이유 | 첫 확인 |
|---|---|---|---|
| 긴 영상 하나로 릴스·쇼츠 여러 개 | **AutoClip** | 자막·커버·문안까지 한 번에, 내장 예제로 키 없이 시험 가능 | 데스크톱 앱 설치 후 "Try the built-in example" |
| 좋아하는 숏폼의 톤을 내 영상에 | **AutoClip** AI Style Cloner | 타이포·색·모션을 `.zip` 템플릿으로 | 30초 클립 하나로 클론 → 내 영상에 적용 |
| 에이전트가 만든 웹 페이지가 이상할 때 | **Chrome DevTools MCP** | 콘솔·네트워크·성능을 에이전트가 직접 본다 | 전용 프로필로 `Check the performance of …` |
| 성능(LCP·메모리 누수·접근성)을 수치로 닫기 | **Chrome DevTools MCP** | 트레이스 + 목적별 스킬 8종 | `debug-optimize-lcp` 스킬로 전후 측정 |
| 낯선 저장소 구조를 한 장으로 파악 | **Archify** | 아키텍처 다이어그램 + 의존성 진단 | `Use archify Code Analysis on this repository` |
| 설계 변경을 문서·발표로 공유 | **Archify** | 독립 HTML, 공유 카드, 스토리 영상 | `deliver` 후 HTML을 브라우저로 열기 |

**진입 난이도 순**: AutoClip(설치 파일) → Archify(스킬 설치 + 프롬프트 한 줄) → Chrome DevTools MCP(MCP 설정 + 브라우저 권한 설계).

**비용 구조 순**: AutoClip(내 API 사용량 또는 로컬 GPU) → Archify(페이지마다 토큰) → Chrome DevTools MCP(모델 토큰 + 브라우저 권한).

**라이선스**: 셋 다 MIT/Apache-2.0이라 제품에 넣어도 소스 공개 의무는 없다. 다만 각 도구가 끌어오는 폰트·템플릿·모델의 라이선스는 별도다.

---

## 6. 레퍼런스

### 저장소·패키지 (1차)

- AutoClip — https://github.com/zhouxiaoka/autoclip · https://autoclip.tv · PyPI `autoclip-mcp` 1.7.0 · Releases `v1.7.0`(2026-12-07)
- Chrome DevTools MCP — https://github.com/ChromeDevTools/chrome-devtools-mcp · npm `chrome-devtools-mcp` 1.15.0 · https://developer.chrome.com/docs/devtools/agents
- Archify — https://github.com/tt-a1i/archify · https://archify.si · Releases `v3.3.5`(2026-12-06) · 한국어 README `README_KO.md`

### 트렌딩 (2026-12-08 08:2x KST 읽음)

- GitHub Trending 오늘 — chrome-devtools-mcp +432, archify +751, icm-architect +1,292, openui +1,306 https://github.com/trending?since=daily
- GitHub Trending 이번 주 — autoclip +4,162 https://github.com/trending?since=weekly

### X·커뮤니티 (2026-12-07)

- @ASMD_BLSH — AutoClip "2.3만 스타, 12-07 업데이트, 이번 주 트렌딩" 정리 https://x.com/ASMD_BLSH/status/2130061791287787614
- @zhoucc0813 — AutoClip "Mac(M 시리즈)·Windows 설치 파일, 클라우드는 내 키, Ollama/LM Studio 가능, 예제는 키 없이" https://x.com/zhoucc0813/status/2130061539415589111
- @Jose_ub_ — AutoClip "앱은 무료, 클라우드 AI는 네 키로 종량, 로컬은 장비가 필요" https://x.com/Jose_ub_/status/2130035066856513592
- @Signaltomove — AutoClip CLI 설치·데모 수치(84.5초 1080p → 클립 5개, 33.7초 렌더, 8코어) https://x.com/Signaltomove/status/2129902842865455521
- @dubhunter — Chrome DevTools MCP로 Astro 사이트 LCP 2.89초→1.25초, 이미지 낭비 10.6MB→44.6KB https://x.com/dubhunter/status/2130075459534602532
- @Olipiazahr — "콘솔 에러 복붙 그만하고 chrome-devtools-mcp를 깔라" https://x.com/Olipiazahr/status/2130076232142471622
- @Shashankyadav30 — MCP 9종을 피해 규모 순으로 나열, 브라우저 계열은 상위·읽기 전용부터 https://x.com/Shashankyadav30/status/2130040399959834708
- @prds9888 — Archify "저장소 발췌가 커밋에 고정된다" https://x.com/prds9888/status/2129986902203961720
- @lunkertw — Archify "+713/일, 10종 다이어그램·아키텍처 진단·스토리 영상·PR 워크스루" https://x.com/lunkertw/status/2130058774551593270
- @devtoolboxnews — Archify "Apache-2.0, Claude Code·Codex·Cursor·OpenCode·Copilot" https://x.com/devtoolboxnews/status/2129951372808483013

---

## 7. 확인하지 못했거나 조심할 것

- **스타 수는 2026-12-08 08:24 KST 한 시점 값**이다. 같은 날 아침 X 게시물은 6.2만(chrome-devtools-mcp)·2.3만(AutoClip)으로 적었는데, 이는 그 게시물이 잰 시점의 값이다. 순위를 매기는 용도로 쓰지 않는다.
- **AutoClip의 비용·시간 수치**(2시간 52분 → 10클립 29.5분, ¥0.20)는 **저장소가 자기 장비에서 잰 값**이다. 영상 길이·자막 유무·모델·하드웨어가 다르면 달라진다. 클라우드 ASR과 AI 이미지 생성은 그 표에서 빠져 있다.
- **AutoClip의 "OpusClip 대체"** 는 기능 범위의 자기 서술이다. 같은 소재로 두 도구의 결과를 비교한 독립 측정은 찾지 못했다.
- **Chrome DevTools MCP의 LCP 개선 사례**는 도구 벤치마크가 아니라 한 사용자의 사이트 개선 기록이다. 도구가 성능을 올려 준 것이 아니라, 측정·수정 루프를 돌린 결과다.
- **Archify의 "검증됨(checked)"** 은 스키마·영수증 기준이다. 내용의 사실성은 모델이 읽은 코드에 달려 있고, 371개의 열린 이슈가 그 경계를 보여 준다.
- **Archify 스타 10만**은 이번 주에 갑자기 생긴 수가 아니다. 2026-09-01 주간 트렌딩 1위를 창작자가 스크린샷으로 남겼고, 12-06 릴리스 뒤 다시 올랐다. "이번 주 신상"으로 소개하지 않는 게 맞다.
- **세 도구 모두 에이전트에 권한을 넘기는 도구**다. AutoClip은 내 영상·API 키, Chrome DevTools MCP는 브라우저 세션, Archify는 저장소 읽기 권한을 쓴다. 공개 저장소·개인 계정에 붙이기 전에 각 도구의 노출 범위(README의 disclaimer·privacy 항목)를 먼저 읽는다.
