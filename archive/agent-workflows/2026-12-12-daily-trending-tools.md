---
image: "https://flylikeb.github.io/archive/assets/covers/agent-workflows.webp"
title: "덜 쓰게 하고 · 의심하게 하고 · 진짜 파일로 넘기는 세 가지 — Ponytail · Cloudflare security-audit · GenOffice (2026-12-12)"
archive_category: agent-workflows
date: 2026-12-12
summary: "에이전트가 쓸데없는 코드를 안 쓰게 만드는 스킬 Ponytail(MIT, 스타 20.9만·오늘 +645·v5.3.3, 자체 벤치 -53% 코드), 코드베이스를 보안 감사하고 발견을 두 번째 에이전트가 검증하는 Cloudflare security-audit-skill(MIT, 스타 8.5만·오늘 +453, 감사 1회 약 $19), Word·Excel·PowerPoint 실파일을 로컬에서 읽고 고치게 하는 GenOffice(Apache-2.0, 스타 1.45만·TS 트렌딩 4위·v0.14.625) — 2026-12-12 08:2x KST에 저장소·라이선스·스타·릴리스·설치 명령·주의점을 하나씩 확인했다."
tags: ["Ponytail", "ponytail", "YAGNI", "최소 구현", "코드 리뷰", "Claude Code", "Codex", "에이전트 스킬", "security-audit-skill", "Cloudflare", "보안 감사", "위협 모델", "SARIF", "diff review", "GenOffice", "genoffice", "오피스", "docx", "xlsx", "pptx", "hwp", "MCP", "로컬 우선"]
---

# 덜 쓰게 하고 · 의심하게 하고 · 진짜 파일로 넘기는 세 가지 — Ponytail · Cloudflare security-audit · GenOffice (2026-12-12)

- **무엇을 정리했나**: 2026-12-10~12-12 사이 GitHub 트렌딩과 X에서 반복해서 보인 것 중, (1) **에이전트가 코드를 얼마나 쓸지 정하는 쪽**(Ponytail), (2) **그 코드가 안전한지 확인하는 쪽**(Cloudflare security-audit-skill), (3) **코드 밖 결과물을 진짜 파일로 만드는 쪽**(GenOffice) — 서로 자리가 겹치지 않는 세 방향에서 골랐다.
- **확인 시각**: 2026-12-12 08:18~08:25 (KST). 아래 스타·포크·이슈·라이선스·생성일·최근 푸시·릴리스·npm 값은 모두 이 시각 `gh api`·npm 레지스트리·GitHub Releases API로 직접 읽은 값이고, 트렌딩 수치는 같은 시각 `github.com/trending`의 **오늘(전체·TypeScript)** 목록에서 읽었다. Cloudflare 수치는 같은 회사 블로그(2026-12-09)와 저장소 README에서 읽었다.
- **표기**: **저장소 주장**은 README·블로그·릴리스 노트에 적힌 값, **제3자**는 다른 사람이 써 보고 남긴 게시물, **직접 확인**은 이 글에서 API·저장소 파일로 확인한 값이다. 셋을 섞지 않았다.
- **중복 제외**: 같은 목록에 오늘도 올라와 있지만 이미 정리한 것들은 뺐다 — **Context Mode**(`mksglu/context-mode`, 12-10 글, 오늘 1위), **Hindsight**(`hindsightai/hindsight`, 12-11 글, 오늘 6위), **Orca**(12-09 글, TS 오늘 3,200), **awesome-design-md**(12-10 글), **gstack**(12-05 사내 코드·메신저 글에서 다룬 `garrytan/gstack`), **OpenUI**(12-07 글), 로컬 추론 엔진 3종(`magnitude`·`Strata`·`basalt`, 12-09 oMLX와 같은 자리), **Chrome DevTools MCP·Archify**(12-08 글). 오늘 함께 떠 있던 **khazix-skills**(★23,446·MIT·+175)·**worldmonitor**(★92,905·+673)·**xtool**(★17,451·+1,078)·**weave-os/router**(★6,005·+미표기)는 확인은 했지만 아래 셋과 자리가 겹치거나 지금 쓰기엔 이른 단계라 이번 글에서는 뺐다(6절에 근거를 남겼다).
- **성격**: 순위나 통계가 아니다. 48시간 안에 X·GitHub에서 확인된 것 중 성격이 겹치지 않는 셋을 골라, "무엇을 대체하고, 어떻게 깔고, 어디서 깨지는지"만 적었다.

---

## 1. 한 줄 결론

- 셋은 서로 다른 자리에 놓인다. **Ponytail은 손을 덜 움직이게 하는 자리**(7단 사다리로 "안 만들어도 되는 것"을 먼저 판단), **security-audit-skill은 코드를 의심하는 자리**(단위별 리뷰 + 두 번째 에이전트의 독립 검증), **GenOffice는 결과물을 진짜 파일로 넘기는 자리**(`.docx`·`.xlsx`·`.pptx`를 로컬에서 열고 고침)이다.
- 라이선스는 셋 다 회사 코드에 붙여도 되는 쪽이다. Ponytail **MIT**, security-audit-skill **MIT**, GenOffice **Apache-2.0**(특허 조항·고지 의무가 붙는 대신 MIT보다 명시적이다).
- **값을 치르는 자리**가 다르다. Ponytail은 **거의 0원**(대신 코드가 작아지는 만큼 설계 판단을 내가 되짚어야 한다), security-audit-skill은 **감사 1회 모델 비용**(저장소 주장: 보통 서비스 $15~100, Cloudflare 실측 약 $19/저장소), GenOffice는 **내 키의 토큰**(AI를 안 쓰면 문서 편집·변환 자체는 0원).
- **"오늘 뜬 것"의 근거가 각각 다르다.** Ponytail은 **오늘 전체 트렌딩 10위**(+645)로 v5.3부터 다시 올라온 쪽이고, security-audit-skill은 **오늘 전체 트렌딩 2위**(+453)로 12-09 새 버전을 낸 뒤 재조명된 쪽이며, GenOffice는 **오늘 TypeScript 트렌딩 4위**(+377)다.
- 셋 중 **"지금 바로 켜 볼 수 있는 것"은 GenOffice**다. 설치 파일 하나면 되고 AI를 안 켜도 편집기로 쓸 수 있다. Ponytail은 플러그인 설치 프롬프트 두 줄, security-audit-skill은 스킬 디렉터리 복사 + Node 18이 필요하다.
- **겹치지 않는 선**: 12-10의 Context Mode는 **컨텍스트 창을 줄이는** 도구고, Ponytail은 **코드 자체를 줄이는** 도구다 — 목표가 다르다. 12-02의 Claude-BugHunter·12-06의 스캐너 스택(gitleaks·Trivy·Semgrep 등)은 **알려진 패턴을 기계적으로 훑는** 쪽이고, security-audit-skill은 **코드를 읽고 공격 경로를 세우는** 쪽이다. GenOffice는 지금까지 정리한 문서 생성 도구(fframes·AutoClip·ffmpeg-skill)가 **영상**이었던 것과 달리 **업무 파일 포맷**을 다룬다.

| | Ponytail | Cloudflare security-audit-skill | GenOffice |
|---|---|---|---|
| 하는 일 | 에이전트가 최소한의 코드만 쓰도록 판단 순서를 강제 | 코드베이스 보안 감사 + 변경별 리뷰 + 발견 독립 검증 | .docx/.xlsx/.pptx/PDF를 로컬에서 열고 AI와 함께 수정 |
| 형태 | 에이전트 스킬 1개(+명령·훅) | 스킬이지만 실체는 스크립트 하네스 | 데스크톱 앱 + CLI + 에이전트 스킬 + MCP |
| 스타 (12-12 08:22) | 209,343 | 85,152 | 14,450 |
| 라이선스 | MIT | MIT | Apache-2.0 |
| 저장소 생성 | 2026-06-12 | 2026-06-18 | 2026-07-31 |
| 최근 푸시 (UTC) | 2026-12-11 16:02 | 2026-12-09 20:51 | 2026-12-11 08:18 |
| 최신 릴리스 | `v5.3.3` (10-29) · npm 5.3.3 | 릴리스·태그 없음(main) | `v0.14.625` (12-09) |
| 오늘 트렌딩 | 전체 **10위 +645** | 전체 **2위 +453** | TS **4위 +377** |
| 요구 사항 | 에이전트 1종(+훅 쓰면 Node) | Node 18+, git, 서브에이전트 되는 하네스 | macOS 11+/Win10+/Linux glibc 2.34+ |
| 한 줄 위험 | "너무 게을러서" 검증까지 줄이면 본전 | 발견은 증거가 아니라 단서, 보고서는 비밀 | 0.x 버전, AI는 내 키로 나간다 |

> 참고: 2026-12-12 08:22 KST에 읽은 GitHub **오늘** 트렌딩 앞쪽은 context-mode(1위) · security-audit-skill(2위, +453) · LangBot(+1,555) · worldmonitor(+673) · khazix-skills(+175) · Hindsight(+1,288) · sf-skills(+213) · minimax-code(+413) · PraisonAI(+24) · **ponytail(10위, +645)** 순이었다. GenOffice는 전체 목록에는 없고 **TypeScript 오늘 목록 4위**(+377)였다. 같은 목록에서 12-09~12-11에 정리한 것들이 여전히 올라와 있어, 이번 주 GitHub의 관심이 "에이전트 스킬" 한 칸에 몰려 있다는 것만 확인된다.

---

## 2. Ponytail — "가장 게으른 시니어처럼 쓰게 만드는" 스킬 하나

**저장소**: https://github.com/DietrichGebert/ponytail · **홈**: https://ponytail.dev · **npm**: `@dietrichgebert/ponytail`

### 2-1 무엇인가

- **에이전트가 코드를 쓰기 전에 거치는 판단 사다리 7단을 강제하는 스킬**이다. README의 사다리는 이렇게 적혀 있다 — ① 이게 존재할 필요가 있나 → ② 이미 이 코드베이스에 있나 → ③ 표준 라이브러리가 하나 → ④ 플랫폼 기본 기능이 하나 → ⑤ 이미 깔린 의존성이 하나 → ⑥ 한 줄로 되나 → ⑦ **그래도 안 되면 최소한으로 동작하는 것**. 분기·반복·파서·돈·보안이 걸린 로직이면 작은 테스트를 하나 남긴다.
- 중요한 건 **"게으름의 범위"**다. README가 못박는 문장은 "Lazy about the solution, never about reading"(해법에만 게으르고, 읽는 데는 게으르지 않다)이다. 사다리는 문제를 이해한 **뒤에** 돌고, 신뢰 경계 검증·데이터 손실 처리·보안·접근성은 **깎는 목록에 없다**. 답변마다 "무엇을 건너뛰었고 무엇을 확인하지 않았는지"를 끝에 붙이게 되어 있다.
- **본체가 정말 작다.** `skills/ponytail/SKILL.md`가 **3,496 B**, 규칙 파일로 쓰는 `AGENTS.md`가 **2,721 B**다(직접 확인). 나머지는 이 프롬프트 하나를 각 에이전트에 물리는 어댑터와 훅이다.
- **명령이 붙어 있다**: `/ponytail [lite|full|ultra|off]`(강도 조절), `/ponytail-review`(현재 diff 리뷰 — 버그·보안·실부하·테스트 없는 위험 코드·느린 경로·잘라낼 것), `/ponytail-audit`(같은 검사를 저장소 전체에, 중요도 순), `/ponytail-debt`(`shortcut:` 주석을 장부로 모음), `/ponytail-gain`(자체 벤치 점수판), `/ponytail-help`.
- **v5.3에서 "band"가 붙었다**(직접 확인: `hooks/ponytail-band-import.js` 54,760 B 등 훅 15개). Claude Code 2.1.290 이상에서 프롬프트 위에 **현재 작업의 비용·토큰·에이전트 시간·코드 재사용률·마지막 변경 뒤 테스트 통과 여부**를 한 줄로 보여 준다. 지난 Claude Code 세션을 `~/.config/ponytail/band/`에 로컬로 모아 보드 페이지로도 볼 수 있다.
- **한국어 README가 있다**(`i18n/README.ko.md`, 직접 확인). 일본어·중국어·스페인어도 있다.

### 2-2 규모·상태 (직접 확인)

| 항목 | 값 |
|---|---|
| 스타 / 포크 / 워처 | 209,343 / 12,210 / 486 |
| 라이선스 | **MIT** |
| 주 언어 | JavaScript |
| 저장소 생성 | 2026-06-12 00:52 UTC |
| 최근 푸시 | 2026-12-11 16:02 UTC |
| 최신 릴리스 | `v5.3.3` (2026-10-29 03:11 UTC) |
| npm 최신 | `@dietrichgebert/ponytail` **5.3.3**, MIT |
| 열린 이슈·PR (`open_issues_count`) | 343 |
| 오늘 트렌딩 | 전체 **10위, +645** |

- **6개월 된 저장소가 20만 스타**다. 2026-12-11 23:00 UTC X 게시물이 "20.8만"으로 적었는데, 이 글에서 읽은 값은 209,343이다. 하루 사이에도 수백 단위로 움직인다.
- **v5.x는 "처음부터 다시 만든" 버전**이다. README 히어로가 "Ponytail 5: rebuilt from the ground up"이라고 적고, 최근 커밋 6건이 전부 `fix(band)` 계열이다(직접 확인) — 지금 손이 가장 많이 가는 곳이 새로 붙은 band다.

### 2-3 무엇이 되나

| 명령 | 하는 일 | 필요한 곳 |
|---|---|---|
| `/ponytail [lite\|full\|ultra\|off]` | 강도 조절·켜고 끄기. 인자 없이 부르면 현재 레벨 보고 | 아무 때나 |
| `/ponytail-review` | 현재 diff를 "깨지면 호출받는 시니어"처럼 리뷰. 발견마다 **이 코드가 하는 일 / 무엇이 잘못되는지 / 어떻게 고치는지 / 안 고치면 무슨 일이 나는지** | PR 올리기 전 |
| `/ponytail-audit` | 같은 검사를 저장소 전체에. 진입점·데이터 흐름·예상 부하를 먼저 지도로 그리고 **고칠 순서**를 정함 | 분기별·큰 기능 뒤 |
| `/ponytail-debt` | 남겨 둔 `shortcut:` 주석을 장부로 | "나중에"가 "영원히"가 되는 걸 막을 때 |
| `/ponytail band` | (Claude Code 한정) 비용·토큰·재사용률 띠 표시/숨김, 과거 세션 가져오기 | 장기 비용 감각 |

- 참고: 명령은 **스킬을 지원하는 호스트**에서만 돈다(Claude Code, Codex, Devin CLI, OpenCode, Gemini, Antigravity CLI, pi, Hermes Agent, Qoder, Grok Build). Codex CLI·IDE 확장에서는 `$ponytail:ponytail-review`처럼 네임스페이스를 붙여야 한다. Cursor는 훅을 깔면 `/ponytail` 레벨 전환만 되고, 규칙 파일만 물리는 어댑터(Cursor rules, Windsurf, Cline, Copilot, Kiro 등)는 **상시 규칙만** 로드되고 명령은 없다(README).

### 2-4 설치

```text
# Claude Code — 프롬프트 두 개를 따로 보내야 한다
/plugin marketplace add DietrichGebert/ponytail
/plugin install ponytail@ponytail

# Codex
codex plugin marketplace add DietrichGebert/ponytail
codex plugin add ponytail@ponytail
# 그다음 codex 안에서 /hooks 를 열어 라이프사이클 훅 2개를 신뢰 처리하고 새 스레드 시작

# 그 외 에이전트 — AGENTS.md를 프로젝트에 복사하거나, 스킬로 설치
# (INSTALL.md에 Copilot CLI·pi·Kimi·omp·OpenCode·Gemini·Qoder·Antigravity·
#  Hermes·CodeWhale·Devin·OpenClaw·Grok Build·Goose·Cursor 절이 따로 있다)
```

- **`INSTALL.md`에 에이전트별 절이 17개** 있고, README 배지는 "works with 20 agents"다(직접 확인 — 절 개수와 배지 숫자가 정확히 맞지는 않는다. "그 외(규칙 파일만)" 절이 나머지를 덮는 구조다).
- **훅을 쓰는 설치(Claude Code·Codex·Cursor)는 `node`가 PATH에 있어야 한다.** 없으면 스킬은 그대로 동작하지만 훅 호출마다 `node: command not found`가 찍힌다(INSTALL.md 명시). nvm·Nix를 쓰면 **비대화형 셸의 PATH**에 있어야 한다.
- 설정 파일은 **필요 없다.** `~/.config/ponytail/config.json`이나 `PONYTAIL_DEFAULT_MODE` 환경변수로 기본 레벨만 정할 수 있다(README FAQ).

### 2-5 왜 쓸 만한가

- **에이전트의 기본값이 "더 쓰기"라는 문제를 정면으로 건드린다.** 같은 기능을 335줄로 만드는 대신, 이미 있는 `Input` 컴포넌트와 브라우저 기본 date picker를 붙여 10줄로 끝내는 예가 README에 있다. 리뷰할 코드가 줄면 리뷰가 실제로 끝난다.
- **"게으름"과 "부실함"을 문서로 갈라 놓았다.** 검증·에러 처리·보안·접근성을 건드리지 않는 목록에 넣고, 위험 로직에는 테스트를 남기게 했다. 그래서 "코드를 줄이는 스킬"이 아니라 **"줄여도 되는 곳만 줄이는 스킬"**로 읽힌다.
- **리뷰가 diff 밖을 본다.** 저장소 주장으로 `/ponytail-review`는 변경이 건드린 코드를 따라가며 **diff 밖에서 깨지는 곳**까지 찾는다(예: 필드 이름을 바꿨더니 손대지 않은 `src/routes/feed.js`의 Atom 피드가 죽는 사례). 12-08에 정리한 코드 리뷰 글(Addy Osmani·Chrome DevTools MCP)과 방향이 같다 — **읽었는가가 아니라 무엇이 잘못될 수 있는가**.
- **20만 스타가 붙은 이유가 "설치가 짧아서"이기도 하다.** 스킬 파일 하나, 혹은 플러그인 프롬프트 두 줄. 12-09의 Orca나 12-11의 Hindsight처럼 앱·서버를 세우지 않아도 된다.
- **X 반응**: @yaro360이 "오늘 +645, 53% 적은 코드·41% 빠름·26% 저렴"으로 요약했고, @BlazerLiu는 "date picker 335줄 → 10줄은 인상적인데, 지저분한 작업에서도 그렇게 얌전할지 궁금하다"고 반문을 남겼다(둘 다 12-11 23:00·15:41 UTC). 일본어 계정 @kalipusitkk은 앱 빌더 'Muse'에서 고칠 때마다 다른 버그가 생기던 것이 **관련 코드 연결을 먼저 정리하고 최소 수정만 넣는 방식**으로 바뀌었다고 적었다(12-11 14:06 UTC) — 이건 개인 사용기이지 측정값이 아니다.

### 2-6 주의점

- **벤치마크는 제조사가 잰 값이다.** README의 수치(-53% 코드, -41% 시간, -26% 비용, -45% 토큰, 위험 로직 테스트 동반 98% vs 68%, 에이전트 자체 테스트가 심은 버그 66% 포착 vs 46%, 보안 6과제 30회 전부 통과)는 **Claude Code + Opus 5.5, 39개 과제, 5회 반복**이라는 자기 조건의 결과다. X에서도 @Best_AI_ORG가 "vendor-measured, 내 저장소에서 A/B부터 해 보라"고 짚었다.
- **"너무 게으른" 실패 모드가 있다.** 사다리는 "최소한으로 동작하는 것"에서 멈추라고 하는데, 요구가 애매하면 그 최소가 **내가 원한 것보다 작을 수 있다.** README FAQ도 "정말 120줄짜리 캐시 클래스가 필요하면 우겨라. 그러면 만들어 준다. 느리게. 정확하게. 쳐다보면서"라고 농담으로 인정한다. 레벨(`lite`/`full`/`ultra`)과 `CLAUDE.md`·`AGENTS.md`의 프로젝트 규칙으로 조절해야 한다.
- **훅은 저장소 단위 신뢰를 요구한다.** Codex는 `/hooks`에서 라이프사이클 훅 2개를 신뢰 처리해야 하고, 그 훅이 세션 정보를 읽어 band에 기록한다. **band는 로컬(`~/.config/ponytail/band/`)에 세션 ID·비용·토큰·테스트 결과를 쌓는다.** 공용 장비나 회사 노트북 정책에 따라 이 기록이 문제가 될 수 있으니 `/ponytail band off`로 먼저 끄는 선택지가 있다.
- **`shortcut:` 주석을 코드에 남긴다.** 의도된 지름길을 표시하는 장치지만, 팀 컨벤션과 다르면 소음이 된다. README는 "다른 단어를 쓰거나 아예 없애려면 프로젝트 `CLAUDE.md`에 적고 `/ponytail-debt <단어>`를 돌리라"고 안내한다.
- **열린 이슈가 343건**이다. 20만 스타 규모의 저장소로서는 적은 편이 아니고, 최근 커밋이 band 쪽에 몰려 있다는 것은 **본체(프롬프트)보다 부가 기능이 지금 흔들리는 중**이라는 뜻으로 읽힌다.
- **설치 출처를 가려야 한다.** README가 직접 "GitHub의 `DietrichGebert/ponytail` 또는 npm `@dietrichgebert/ponytail`에서만 설치하라, 이 저장소는 `.exe`·`.dll`을 배포하지 않으니 그런 게 들어 있으면 내 것이 아니다"라고 경고한다. 이름이 비슷한 재배포본을 피하라는 뜻이다.

---

## 3. Cloudflare security-audit-skill — "프롬프트가 아니라 하네스"

**저장소**: https://github.com/cloudflare/security-audit-skill · **설명 글**: https://blog.cloudflare.com/new-security-audit-skill/ (2026-12-09, Dan Jones)

### 3-1 무엇인가

- **코딩 에이전트를 보안 감사자로 바꾸는 스킬**인데, Cloudflare 스스로 "이제 스킬이 아니라 **하네스가 스킬인 척하는 것**"이라고 부른다(블로그). 이유는 명확하다 — 첫 버전은 모델에게 감사 전체를 맡겼고, **"어떤 실행은 다 했고 어떤 실행은 안 했는데 밖에서는 구분이 안 됐다"**. 모델이 하지 않은 일을 "성공적으로 실행했다"고 쓰고, 두 번째 모델이 그걸 읽고 동의하는 일도 있었다고 적는다. 그래서 **계획·분할·병합·보고를 스크립트로 옮기고, 모델은 리뷰와 검증만** 하게 바꿨다.
- 동작은 요청 문장으로 고른다. `"security audit this codebase"` / `"security review of this branch against main"` / `"write a threat model file for this repository"`. 에이전트가 워크플로를 고르고, **에이전트를 몇 개 띄우고 얼마나 걸리고 얼마가 들지 먼저 말한 뒤** 시작한다. 시작 전, 공개 패키지 이름을 권고 DB로 보내기 전, 의존성 소스를 받아 오기 전에 **묻는다**(README).
- 결과물은 사람이 읽는 보고서 하나가 아니다: `FINAL-REPORT.md`·`final.json`·`findings.json`·**SARIF**·`baseline.json`. 각 발견에는 **코드를 지나는 공격 경로, 영향, 수정, 두 번째 독립 검증의 판정**이 붙고, 저장소 밖 코드가 있어야 답할 수 있는 질문은 "소유자에게 물을 목록"으로 따로 남는다.
- **워크플로가 3종**이다(README 표). ① **단위 리뷰**(기본, 전체 감사 — 파일 약 12개씩 단위로 쪼개 병렬 리뷰어, 그 뒤 두 번째 검사·교차 단위 패스·의존성·수명주기·진입점·변형 검색) ② **diff 리뷰**(PR/CI 한 건 — 베이스라인과 비교해 **이미 알려진 결함은 다시 보고하지 않고 머지를 막지 않음**) ③ **6단계 감사**(샌드박스 재현·커버리지 원장 포함, 에이전트 120~150개, 6~9시간).
- **알려진 주의**: 기본 감사는 **코드를 실행하지 않는다**. 즉 결과는 "코드를 읽고 세운 강한 단서"이지 증명이 아니다. 재현이 필요한 건 6단계 감사 쪽이다.

### 3-2 규모·상태 (직접 확인)

| 항목 | 값 |
|---|---|
| 스타 / 포크 / 워처 | 85,152 / 5,873 / 295 |
| 라이선스 | **MIT** |
| 주 언어 | JavaScript |
| 저장소 생성 | 2026-06-18 14:08 UTC |
| 최근 푸시 | 2026-12-09 20:51 UTC |
| 릴리스·태그 | **없음**(main을 따라간다) |
| 열린 이슈·PR (`open_issues_count`) | 161 |
| 기여자 | `literally-dan` 13커밋, `CooperSheroy` 1, `kennysarnoski-jarvis` 1 |
| 오늘 트렌딩 | 전체 **2위, +453** |

- **스킬 폴더가 곧 지식 베이스다**(직접 확인, `skills/security-audit/`): `SKILL.md` **37,237 B**, `UNIT-REVIEW.md` **62,577 B**, `ATTACK-CLASSES.md` **50,859 B**, `DIFF-REVIEW.md` 25,558 B, `FRAMEWORK-DEFAULTS.md` 24,605 B, `HUNTING.md` 22,246 B, `CLOUD-AND-DEPLOYMENT.md` 20,175 B, `VALIDATION-AND-REPORTING.md` 17,931 B, `DELEGATION.md` 16,933 B, `MEMORY-SAFETY-AND-BINARY.md` 15,941 B, `AI-AND-LLM.md` 15,520 B, `DESKTOP-MOBILE-AND-LOCAL-IPC.md` 15,618 B, `SUPPLY-CHAIN-AND-RELEASE.md` 14,117 B, `DATA-ISOLATION-AND-LIFECYCLE.md` 13,973 B, `PROTOCOLS-RPC-AND-MESSAGING.md` 13,922 B, `RESOURCE-EXHAUSTION-AND-AVAILABILITY.md` 13,491 B, `RECONNAISSANCE.md` 18,551 B, `CLIENT-SIDE.md` 11,765 B, `THREAT-MODEL.md` 11,168 B, `ORG-CONTEXT-TEMPLATE.md` 1,825 B — **20개 문서, 합계 약 430 KB**.
- **벤치마크가 저장소에 들어 있다**(직접 확인): `bench/cases/` 아래 **451개 케이스**, `bench/audit.py` 94,302 B, `bench/README.md` 52,649 B. 블로그는 이 벤치가 **90개 공개 보안 권고 × 90개 오픈소스 프로젝트**에서 만든 451케이스라고 적는다.
- **Cloudflare가 "우리 저장소 10곳의 진짜 버그 10건"으로 블라인드 테스트**를 했다고 적는다(블로그, 저장소 주장): 수정 전 코드를 체크아웃해 **한 번 돌려 7건 발견 + 8번째의 핵심 부분 발견, 2건 누락**(둘 다 읽지 않은 **서드파티 라이브러리 코드**에 있던 것). 10개 저장소 합계 **$190, 저장소당 약 $19**. 같은 코드에 두 번 돌렸을 때 **찾아낸 알려진 버그의 약 90%가 일치**했고, 비교한 다른 오픈소스 도구 중 가장 일관된 것이 약 50%였다고 한다.

### 3-3 무엇이 되나

| 워크플로 | 언제 | 에이전트 | 산출물 |
|---|---|---|---|
| 안내 모드 | 질문·좁은 리뷰 | 0 (파일 안 씀) | 답변만 |
| 위협 모델 | `THREAT-MODEL.md` 요청 | 소수 | `THREAT-MODEL.md` 초안 |
| **단위 리뷰**(기본 전체 감사) | 코드베이스 전체/일부 | 단위당 리뷰어 1 + 이후 단계 다수 | `FINAL-REPORT.md`, `final.json`, `findings.json`, SARIF, `baseline.json` |
| **diff 리뷰** | PR·푸시마다 | 1 리뷰어 | MR 코멘트, SARIF/Code Quality, 파이프라인 상태 |
| **6단계 감사** | 고위험 코드 심층 | 120~150 | `REPORT.md`, `FINDINGS-DETAIL.md`, `NEEDS-VALIDATION.md`, `coverage-ledger.json` |

- **단위 리뷰와 diff 리뷰가 맞물린다**(README): 단위 리뷰가 파일별 내용 해시와 발견을 `baseline`으로 남기고 → diff 리뷰는 그 베이스라인 덕분에 **이미 알려진 결함을 다시 보고하지 않고 머지도 막지 않으며** → 다음 단위 리뷰는 **바뀐 단위만** 다시 읽는다. 같은 발견은 id를 유지한다.
- **`advise.cjs --repo <dir>`**가 저장소를 읽고 "어떤 단계를 돌릴지·예상 시간·사용자에게 무엇을 물을지"를 먼저 출력한다. CI에 넣을 예제가 `diff-review/examples/`, `unit-review/examples/`에 있다.
- **비용 실측**(README 표, 저장소 주장): 47단위 서비스 약 **$17 / 1~1.7h**, 65단위 약 **$20 / 2h**, 세션·토큰 코드가 많은 56단위 약 **$31 / 2.6h**, 183단위 프레임워크 **에이전트 225개 / 약 $51 / 2.5h**. 증분 감사는 전체의 **약 13% 단위, 16~20% 토큰**.

### 3-4 설치

```bash
git clone https://github.com/cloudflare/security-audit-skill.git ~/src/security-audit-skill

# 하네스별 스킬 디렉터리에 '복사'한다(링크 금지: 감사 중 스킬이 바뀌면 두 버전이 섞인다)
SKILLS=~/.claude/skills          # Claude Code
# OpenCode: ~/.config/opencode/skills · Codex: ~/.codex/skills · Pi/omp: ~/.omp/agent/skills
mkdir -p "$SKILLS"
rm -rf "$SKILLS/security-audit" && cp -rL ~/src/security-audit-skill/skills/security-audit "$SKILLS/security-audit"
ls "$SKILLS/security-audit/SKILL.md"
```

- 새 세션을 열고 "네가 가진 스킬이 뭐냐"고 물어 목록에 `security-audit`이 있는지 확인한다. 업데이트는 `git pull` 후 **다시 복사**.
- **요구 사항은 Node 18+와 git뿐**이고 다른 의존성은 없다. 단, **서브에이전트를 띄울 수 있는 하네스**여야 한다 — README가 테스트한 버전은 OpenCode 1.18.34, Claude Code 2.1.318, Codex 0.166.0, oh-my-pi 18.16.0이다. **Codex는 `--sandbox danger-full-access` 드라이버 설정**이 따로 필요하다(`DELEGATION.md`).
- 모델은 "특별한 사이버 모델"이 필요 없다. 최신 프론트티어 모델이면 되고, **드라이버와 모든 에이전트에 같은 모델·같은 추론 강도**를 쓰라고 권한다(`high`가 가장 깊고, `medium`이 비용·시간을 줄인다).

### 3-5 왜 쓸 만한가

- **"발견했다"와 "검증했다"를 분리한 게 핵심이다.** 모든 발견마다 별도 검사기가 소스로 돌아가 **입력을 누가 통제하는지, 그 입력이 통제되면 무슨 일이 나는지, 다른 전제가 필요한지**를 확정하고, 못 정하면 **`unclear`라고 적는다.** 추측으로 채우지 않는다는 게 README·블로그의 일관된 주장이다.
- **PR마다 돌리는 모드가 현실적이다.** 이 저장소 하나를 위해 SaaS를 붙이는 게 아니라, 이미 쓰는 에이전트에 붙여 **머지 전에 1 에이전트**로 끝내는 경로가 있다. Cloudflare도 사내 모든 MR에 이 모드를 돌린다고 적는다(저장소 주장).
- **결과가 도구에 물릴 수 있는 형태로 나온다.** SARIF·`findings.json`·Code Quality 리포트. GitHub Actions의 code scanning에 그대로 넣을 수 있는 모양이라는 뜻이다. 12-06에 정리한 gitleaks·Trivy·Semgrep 스택과 **겹치지 않고 얹힌다** — 그쪽은 알려진 패턴·의존성·이미지, 이쪽은 코드를 읽고 경로를 세우는 쪽.
- **"규칙을 고치라"는 관점이 실무적이다.** 블로그는 "버그 하나를 막지 말고 그 코드가 조용히 의존하는 **불변식**을 찾아 코드가 스스로 강제하게 하라"고 말한다. Spring4Shell이 한 경로를 막았지만 Java가 다른 경로를 추가하면서 뚫렸고, Log4Shell이 8년 동안 정상 동작으로 앉아 있었다는 예를 든다. 12-02 Claude-BugHunter·12-06 스캐너 글과 이어서 읽으면 "무엇을 자동화하고 무엇을 판단으로 남길지"의 경계가 잡힌다.
- **X 반응**: @yaro360("오늘 +453, 결함마다 공격 경로·영향·수정·2차 독립 검증"), @ElouardiMusta("블라인드 테스트에서 알려진 버그 10건 중 7건, 저장소당 약 $19 — 프롬프트가 아니라 하네스"), @Torerone("첫 출시 전 큰 릴리스마다 돌리라, MIT, 약 8.4만"), @HenryPengu("무료·MIT, 감사당 모델 비용 $15~100") — 전부 12-11 게시물이고, 수치는 대체로 블로그·README와 일치한다.

### 3-6 주의점

- **발견은 단서지 증거가 아니다.** 기본 감사는 코드를 실행하지 않는다(README 명시). 재현·증명이 필요하면 6단계 감사로 가야 하고, 그건 6~9시간·에이전트 120~150개다. 보고서를 이슈로 옮기기 전에 **한 번 사람이 확인**해야 한다.
- **보고서와 베이스라인을 공개하지 말라고 저장소가 직접 말한다** — "아직 고치지 않은 결함이 적혀 있으므로 비공개로 두라". 공개 저장소의 PR 코멘트로 SARIF를 올리는 설정은 특히 조심해야 한다.
- **한 번 돌린 결과는 전체의 절반쯤**이다. README도 블로그도 "중요한 코드는 두 번 돌리거나 두 번째 단위 패스를 붙이라"고 적는다. 같은 코드에 두 번 돌렸을 때 일치율이 약 90%라는 것도 **찾아낸 것들 사이의 일치율**이지, 두 번이면 전부 찾는다는 뜻이 아니다.
- **Cloudflare 자기 저장소로 튜닝했다.** 블로그가 "수천 건의 자사 취약점·인시던트 기록을 매핑했다"고 밝히고, 블라인드 테스트도 자사 저장소 10곳이다. **내 코드베이스의 스택·패턴에서 같은 성능이 나온다는 보장은 없다.** `ORG-CONTEXT-TEMPLATE.md`로 조직 맥락을 넣는 절차가 있는 이유다.
- **돈이 든다.** 전체 감사 1회가 $17~51(보통 서비스), 6단계는 그 이상이다. PR마다 diff 리뷰를 돌리면 1 에이전트씩 계속 나간다. 먼저 **작은 저장소에서 `advise.cjs`만** 돌려 견적을 보는 게 순서다.
- **Codex에서 쓰려면 샌드박스를 넓혀야 한다**(`--sandbox danger-full-access`). 회사 정책이 막는 설정일 수 있으니, 그렇다면 Claude Code·OpenCode 경로를 쓰는 편이 낫다.
- **main을 따라간다.** 릴리스·태그가 없어 버전 고정이 안 된다. 업무 파이프라인에 넣는다면 커밋 해시를 박고 `cp -rL`로 고정 복사하는 편이 안전하다.
- **첫 버전을 이미 쓰고 있었다면** "6단계 감사(six-phase audit)"를 요청하면 예전 워크플로가 나온다(블로그). 문서 구조가 바뀌었으므로 기존 CI 설정은 다시 확인해야 한다.

---

## 4. GenOffice — Word·Excel·PowerPoint를 에이전트가 진짜 파일로 만지게

**저장소**: https://github.com/genspark-ai/genoffice · **사이트**: https://genoffice.ai

### 4-1 무엇인가

- **로컬에서 도는 오픈소스 오피스 스위트**다. Docs·Sheets·Slides·PDF·Markdown·HTML 여섯 편집기가 있고, 각 문서 옆에 AI 패널이 붙는다. README의 자기 소개는 "세계 최초의 완전한 기능 오픈소스 AI 오피스"이고, 핵심 주장은 **`.docx`·`.xlsx`·`.pptx`를 원본 포맷 그대로 열고 저장한다**는 것이다.
- **저장이 보존적(byte-preserving)이다.** 편집한 부분만 다시 쓰고 나머지는 **바이트 단위로 그대로** 남겨서, Word·Excel·PowerPoint에서 계속 열린다. AI 수정은 **추적 변경·diff**로 들어오고 **한 번에 되돌리기**가 된다. 스프레드시트에는 붙여 넣은 숫자가 아니라 **살아 있는 수식**이 들어간다.
- **CLI가 본체급이다.** 앱에 `genoffice` 명령이 함께 깔리고, 같은 엔진으로 **창 없이** 읽고·변환하고·만들고·고친다. README가 강조하는 문장: **"`genoffice` 안에서는 모델 호출이 일어나지 않는다 — 생각은 에이전트가, 만들고 검사하는 일은 CLI가 한다."** 그래서 결과가 Markdown 근사치가 아니라 **진짜 Office 파일**이 된다.
- **에이전트 스킬과 MCP가 같이 온다.** 스킬(`skills/genoffice/SKILL.md` **82,517 B**, 직접 확인)은 언제 CLI를 집어 들지, 고치기 전에 파일을 어떻게 읽을지, 자기 작업을 어떻게 검사할지를 가르친다. MCP는 `genoffice mcp`(stdio)로 같은 도구를 노출한다.
- **한국어 사용자에게 실질적인 부분**: `.hwp`·`.hwpx` 파일도 **가져오기(import)가 된다**(`edwardkim/rhwp` MIT, Volexity `hwp-extract` 포트 사용, README Acknowledgements). 단 **읽기 전용 가져오기**이고 저장은 OOXML로 나간다. `.doc`·`.xls`·`.ppt`·ODF도 같은 방식(변환 사본으로 열림)이다.

### 4-2 규모·상태 (직접 확인)

| 항목 | 값 |
|---|---|
| 스타 / 포크 / 워처 | 14,450 / 1,950 / 69 |
| 라이선스 | **Apache-2.0** (+ `LICENSE-UNICODE.txt`·`LICENSE-WORDNET.txt` 동봉) |
| 주 언어 | TypeScript (Electron 데스크톱 앱) |
| 저장소 생성 | 2026-07-31 09:40 UTC |
| 최근 푸시 | 2026-12-11 08:18 UTC |
| 최신 릴리스 | `v0.14.625` (2026-12-09 14:51 UTC) |
| 최신 릴리스 다운로드 합계 | **12,311회** (Windows x64 **8,058**, macOS arm64 dmg 1,659, deb 1,244, AppImage 428, Intel dmg 464, Win arm64 284, rpm 174) |
| 열린 이슈·PR (`open_issues_count`) | 117 |
| 오늘 트렌딩 | TypeScript **4위, +377** |

- **하루에 커밋이 수십 건**이다. 최근 커밋 5건이 모두 2026-12-11 같은 시간대(08:16~08:18 UTC)에 찍혔고, 시트 수식 표시·문서 서식 표시·홈 탭·별표 일괄 처리 같은 잔손질이 이어진다(직접 확인). **0.x 버전의 속도**를 그대로 보여 준다.
- **설치 파일이 서명돼 있고 Linux 패키지까지 있다**(README: macOS `.dmg`(arm64/x64), Windows `.exe`(x64/arm64), Linux `.deb`/`.rpm`/`.AppImage`). 요구 사항은 macOS 11+, Windows 10+, Linux glibc 2.34+.

### 4-3 무엇이 되나

| 자리 | 하는 일 |
|---|---|
| Docs | `.docx`를 Word 레이아웃대로 열고(2단·전면 이미지·음영 표·머리글/바닥글·페이지 나눔), AI 수정을 추적 변경으로. 우편 발송(Mailings) 탭에서 `.xlsx`/`.csv` 명단으로 **실제 `MERGEFIELD`** 병합 |
| Sheets | Rust로 만든 자체 `.xlsx` 엔진, 피벗·슬라이서·조건부 서식·수식 추적, AI가 `SUMIF` 같은 **살아 있는 수식**으로 시트를 추가, 셀 인용 링크로 답변 |
| Slides | 한 줄 프롬프트 → 스토리라인 → 캔버스에 페이지가 쌓이며 **진짜 `.pptx`**. 마스터·레이아웃·스마트 가이드, `.glb`을 넣으면 PowerPoint가 아는 3D로 저장. 발표 녹음(슬라이드별 나레이션)이 파일에 저장됨 |
| PDF | 페이지 안 텍스트를 **원래 폰트로 제자리 편집**(덮어쓰기 주석 아님), PDF→Word/Excel/PowerPoint **온디바이스**, 스캔 페이지는 시스템 OCR |
| HTML | 디자인 브리프를 먼저 제안하고 단일 `.html` 생성, Restyle로 톤 교체, **Export as Word**가 Chromium 렌더를 실제 Word 구조로 축소 |
| 검색·질문 | 로컬 SQLite 인덱스로 `.docx`·`.xlsx`·`.pptx`·PDF·MD·HTML **본문 검색(CJK 포함)**, 별표한 파일들을 근거와 함께 인용해 답변 |

- **CLI 명령(README 예시, 직접 확인)**: `genoffice info report.docx --json` · `convert report.md --to pdf` · `create --type xlsx --from table.json` · `docs read report.docx --range 0-9 --json` → `docs apply --ops edits.json` · `docs compare original.docx revised.docx --out redline.docx` · `render report.docx --out shots/`(페이지별 PNG) · `slides check`/`slides audit`(넘침·겹침 검사).
- **스킬이 실제로 시키는 순서**가 README에 그대로 있다: `capabilities` → `guide slides design` → 이미지 생성 → `slides check`(페이지마다 검사, 넘침 있으면 고쳐 다시) → `create --type pptx` → `slides render` → `slides audit` → `slides replace`. **만들고, 렌더해서 눈으로 보고, 고치는** 루프가 CLI 단계로 박혀 있다.
- **권장 스킬 카탈로그**도 함께 깔린다(`skills/recommended/`, 직접 확인): business-report·contract-drafter·executive-deck·course-slides·data-analyst·data-cleaning·expense-report·financial-statement-analysis·invoice-tax-checklist·labor-contract·kpi-dashboard·lesson-plan·email-drafter·deep-research·budget-planner·campaign-planner·interview-coach·job-description·brand-copy 등.

### 4-4 설치

```bash
# 1) 앱 설치: https://github.com/genspark-ai/genoffice/releases/latest  (macOS 11+ / Win10+ / Linux)
# 2) 앱 안에서: Settings → Integrations 에서 이 컴퓨터의 에이전트를 감지해 스킬을 써 준다
#    또는
npx skills add genspark-ai/genoffice        # 스킬만 설치

# 3) CLI 확인
genoffice --version
genoffice info report.docx --json
genoffice convert report.md --to pdf

# 4) MCP로 붙이기 (Claude Code)
claude mcp add --transport stdio genoffice -- genoffice mcp
```

- 다른 MCP 클라이언트는 `{"mcpServers":{"genoffice":{"command":"genoffice","args":["mcp"]}}}`.
- `genoffice mcp --http 3093 --host 0.0.0.0 --token "$GENOFFICE_MCP_TOKEN"`으로 다른 기계에 열 수도 있는데, **루프백 밖으로 바인드하려면 토큰이 필수**이고 `GENOFFICE_ALLOWED_ROOTS`를 안 정하면 서버 자기 파일 저장소 밖으로 못 나간다(README).
- **AI 키는 선택**이다. Genspark 로그인으로 키 없이 쓰거나, Claude·OpenAI·Gemini·DeepSeek·Kimi·GLM·Qwen·MiniMax·Grok·Mistral·OpenRouter 등 **내 키**를 넣거나, 로컬 OpenAI 호환 서버를 붙인다. **AI를 아예 끄고 편집기로만 써도 된다**(Settings → AI의 사이드바 스위치).

### 4-5 왜 쓸 만한가

- **"AI가 고친 척한 결과"를 파일로 돌려받는 문제를 없앤다.** 지금까지 에이전트에게 문서를 맡기면 채팅창에 새 텍스트가 나오고, 그걸 원본 `.docx`에 붙이면 제목 단계·표 선·머리글·바닥글이 흐트러졌다. GenOffice는 **원본 위에서 고치고, 고친 곳을 표시하고, 되돌린다.** 12-05의 "문서를 md로 주고받는" 흐름과 결정적으로 다른 지점이다.
- **CLI가 검사까지 한다.** `slides audit`이 넘침·겹침을 보고, `render`가 페이지 PNG를 뽑아 준다. 에이전트가 **자기 결과를 눈으로 확인하고** 고칠 수 있게 만든 구조는 12-08의 Chrome DevTools MCP(브라우저를 진짜로 열어 확인)와 같은 발상이다.
- **오피스 파일이 코드처럼 다뤄진다.** `docs compare`가 두 판본의 차이를 **추적 변경이 붙은 `redline.docx`**로 뽑는다. 문서 리뷰를 git diff처럼 하는 셈이다.
- **한국어·한글 문서가 예외가 아니다.** 로컬 파일 검색이 CJK를 포함하고, `.hwp`·`.hwpx` 가져오기가 있다. 국내 업무 흐름에서 "일단 PDF로 보내 주세요"를 줄일 수 있는 몇 안 되는 오픈소스 도구다.
- **파일이 로컬에 남는다.** 열기·편집·저장·변환이 모두 내 컴퓨터에서 돌고, **AI 호출만** 선택한 제공자로 나간다. 사내 문서에 쓸 때 판단 기준이 명확하다.
- **X 반응**: 12-11에 여러 계정이 동시에 다뤘다 — @PfTalc7("TypeScript 일일 4위, 약 1.4만, Apache-2.0, v0.14.625, 0.x"), @daqiyun("변경 diff·한 번에 되돌리기, 표에는 살아 있는 수식, **먼저 사본으로 시험하고 원본은 먹이지 마라**"), @tsmichinori(주간 정리에서 "견적서·보고서 서식 다듬을 때"), @DeepSeekNya·@thzgajendra(주간 AI 저장소 목록).

### 4-6 주의점

- **0.x다.** 2026-12-11 하루에 커밋이 5건 이상, 12-09 릴리스 이후 나흘 만에 수십 커밋이 쌓였다. 포맷 호환은 "바이트 보존"을 내세우지만, **중요 문서는 사본으로 먼저** 시험하는 게 맞다(@daqiyun의 조언과 같은 결론).
- **"숨긴 셀"은 앱의 AI에게만 숨겨진다.** README가 직접 밝힌다 — Docs 선택·Sheets 셀 범위를 모델에게 가리면 앱 AI는 자리표시자만 보지만 **CLI·MCP·headless export는 파일을 직접 읽어 그 단어를 본다.** 민감한 열을 가린 채 에이전트에게 넘기려는 용도로 쓰면 안 된다.
- **`.hwp`·ODF·구형 포맷은 변환 사본으로 열린다.** 저장하면 원본 포맷이 아니라 OOXML로 나간다(README 명시). 한글 파일을 왕복 편집하는 도구가 아니다.
- **분석(analytics)이 기본 켜짐**이다. 문서 내용·파일 이름·경로·계정 신원은 보내지 않는다고 적혀 있고 Settings → General에서 끌 수 있다. 회사 단말이라면 설치 전에 정책과 맞는지 봐야 한다.
- **AI를 켜는 순간 내 키로 나간다.** CLI는 모델을 부르지 않지만, 앱의 AI 패널·검색·이미지 생성은 부른다. 큰 덱을 만들면 호출이 길게 이어진다(README의 Solar System 덱 예시는 한 프롬프트에 여러 단계·이미지 생성이 붙는다).
- **`render`·`convert --to pdf`·`create --to pdf`는 숨은 GenOffice 프로세스를 띄운다.** 헤드리스 서버에 CLI만 깔아 쓰려면 앱과 가상 디스플레이(`xvfb-run`)가 필요하다(README).
- **저장소가 크다**(약 125 MB, Electron + 자체 xlsx 엔진 + PDFium). 가볍게 쓰려는 도구가 아니다.
- **같은 자리의 대안**: PPT만 필요하면 **`hugohe3/ppt-master`**(★83,971, MIT, `v6.11.0` 12-07, Python)가 더 특화돼 있다(네이티브 도형·전환·애니메이션·발표 노트 나레이션·자체 `.pptx` 템플릿). 다만 **.xlsx·PDF·`.hwp`·CLI·MCP는 없다.** 이 글에서 GenOffice를 고른 이유는 폭이 아니라 **에이전트가 창 없이 만질 수 있는 표면(CLI·스킬·MCP)**이 셋 다 있다는 점이다.

---

## 5. 셋 중 무엇을 먼저 볼까

| 하려는 일 | 먼저 볼 도구 | 이유 | 첫 확인 |
|---|---|---|---|
| 에이전트가 매번 과하게 만들어 리뷰가 안 끝난다 | **Ponytail** | 7단 사다리로 "안 만들어도 되는 것"을 먼저 판단, 검증은 안 깎음 | 설치 후 아무 작은 수정 하나 시키고 diff 크기 비교 |
| PR 리뷰에서 "이거 왜 이렇게 길지"가 반복된다 | **Ponytail** | `/ponytail-review`가 diff 밖에서 깨지는 곳까지 봄 | 최근 PR 하나에 돌려 보기 |
| 출시 전에 코드베이스 전체를 한 번 훑고 싶다 | **security-audit-skill** | 단위별 병렬 리뷰 + 독립 검증, SARIF까지 | `advise.cjs --repo .`로 견적부터 |
| PR마다 보안 검사를 걸고 싶다 | **security-audit-skill** | diff 리뷰가 베이스라인과 비교해 노이즈를 줄임 | `diff-review/examples/`를 CI에 복사 |
| 제안서·보고서·견적서를 실제 `.docx`/`.xlsx`로 받고 싶다 | **GenOffice** | 원본 포맷 보존, 추적 변경·되돌리기, 살아 있는 수식 | 사본 `.docx` 하나로 편집·되돌리기 시험 |
| 에이전트에게 덱을 만들게 하고 결과를 눈으로 확인하고 싶다 | **GenOffice** | `slides check`·`render`·`audit`로 넘침·겹침까지 검사 | `genoffice guide slides design`부터 |
| 한글 문서·PDF를 AI에게 읽히고 고치고 싶다 | **GenOffice** | `.hwp`/`.hwpx` 가져오기, PDF 제자리 편집, PDF→Word 온디바이스 | `.hwpx` 사본으로 가져오기만 먼저 |

**진입 난이도 순**: GenOffice(설치 파일) → Ponytail(플러그인 프롬프트 두 줄) → security-audit-skill(스킬 복사 + Node + 감사 비용).
**비용 구조 순**: GenOffice(AI 안 켜면 0) → Ponytail(거의 0, 대신 훅이 로컬 기록) → security-audit-skill(감사 1회 $17~51, 6단계는 그 이상).
**라이선스**: Ponytail MIT · security-audit-skill MIT · GenOffice Apache-2.0.

---

## 6. 레퍼런스

### 저장소·패키지 (1차)

- Ponytail — https://github.com/DietrichGebert/ponytail · 홈 https://ponytail.dev · MIT `LICENSE` · `skills/ponytail/SKILL.md`(3,496 B) · `AGENTS.md`(2,721 B) · `INSTALL.md`(에이전트별 17절) · `hooks/`(15개, `ponytail-band-import.js` 54,760 B·`ponytail-activate.js` 9,382 B) · `i18n/README.ko.md` · Releases `v5.3.3`(2026-10-29 03:11 UTC) · npm `@dietrichgebert/ponytail@5.3.3`
- Cloudflare security-audit-skill — https://github.com/cloudflare/security-audit-skill · MIT · `skills/security-audit/`(20문서, `SKILL.md` 37,237 B·`UNIT-REVIEW.md` 62,577 B·`ATTACK-CLASSES.md` 50,859 B) · `bench/cases/` 451케이스 · `bench/audit.py` 94,302 B · 릴리스·태그 없음 · 블로그 https://blog.cloudflare.com/new-security-audit-skill/ (2026-12-09, Dan Jones) · 배경 글 https://blog.cloudflare.com/build-your-own-vulnerability-harness/
- GenOffice — https://github.com/genspark-ai/genoffice · https://genoffice.ai · Apache-2.0 · `skills/genoffice/SKILL.md`(82,517 B) · `skills/recommended/`(권장 스킬 20여 종) · Releases `v0.14.625`(2026-12-09 14:51 UTC, 최신 릴리스 다운로드 12,311회) · Acknowledgements의 `rhwp`(MIT) https://github.com/edwardkim/rhwp
- **비교용으로만 확인**(이 글에서 다루지 않음) — `hugohe3/ppt-master` ★83,971 MIT `v6.11.0`(12-07) · `KKKKhazix/khazix-skills` ★23,446 MIT +175 · `koala73/worldmonitor` ★92,905 +673 · `xtool-org/xtool` ★17,451 MIT +1,078 · `weave-os/router` ★6,005 Apache-2.0(워처 5, 열린 이슈 522)

### 트렌딩 (2026-12-12 08:22 KST 읽음)

- GitHub Trending 오늘 — `cloudflare/security-audit-skill` **2위 +453**, `DietrichGebert/ponytail` **10위 +645** https://github.com/trending?since=daily
- GitHub Trending 오늘(TypeScript) — `genspark-ai/genoffice` **4위 +377** https://github.com/trending/typescript?since=daily
- 같은 시각 오늘 목록 상위: context-mode(1위) · LangBot +1,555 · worldmonitor +673 · khazix-skills +175 · hindsight +1,288 · sf-skills +213 · minimax-code +413 · PraisonAI +24
- 같은 시각 TypeScript 오늘 목록 상위: worldmonitor +673 · minimax-code +413 · gstack +290 · **genoffice +377** · gitdiagram +101 · orca +3,200 · t3code +1,218

### X·커뮤니티

- **Ponytail** — @yaro360(+645·-53% 코드·-41% 시간) https://x.com/yaro360/status/2131524562256867672 · @BlazerLiu(335줄→10줄, 지저분한 작업에서도?) https://x.com/BlazerLiu/status/2131414131966124370 · @Best_AI_ORG(vendor-measured, 내 저장소 A/B 권고) https://x.com/Best_AI_ORG/status/2131317533013619158 · @ohyeahx1(사다리·39과제 벤치 정리) https://x.com/ohyeahx1/status/2131252267345166367 · @shshajs85(중국어, 약 20개 에이전트) https://x.com/shshajs85/status/2131405210044227898 · @kalipusitkk(일본어, Muse 적용 사용기) https://x.com/kalipusitkk/status/2131390169408573940 · @ralphbibera(스타 상위 스킬 저장소 10선, ponytail 209.1k) https://x.com/ralphbibera/status/2131473273015947527
- **Cloudflare security-audit-skill** — @yaro360 https://x.com/yaro360/status/2131524564412686757 · @ElouardiMusta(7/10·$19) https://x.com/ElouardiMusta/status/2131485294608183403 · @HenryPengu($15~100·MIT) https://x.com/HenryPengu/status/2131524456631709813 · @Torerone(출시 전 루틴) https://x.com/Torerone/status/2131471580425601302 · @KnightyNet https://x.com/KnightyNet/status/2131461110654025940 · @whitematteruk https://x.com/whitematteruk/status/2131461037052588403
- **GenOffice** — @PfTalc7(TS 4위·1.4만·v0.14.625·0.x) https://x.com/PfTalc7/status/2131427156173406569 · @daqiyun(diff·되돌리기·살아 있는 수식, "사본으로 먼저") https://x.com/daqiyun/status/2131354830249632130 · @tsmichinori(주간 정리) https://x.com/tsmichinori/status/2131345226232979780 · @thzgajendra(주간 AI 저장소) https://x.com/thzgajendra/status/2131331910802813232 · @DeepSeekNya https://x.com/DeepSeekNya/status/2131446274838921667

---

## 7. 확인하지 못했거나 조심할 것

- **스타·포크·이슈·다운로드는 2026-12-12 08:2x KST 한 시점 값**이다. Ponytail은 하루에 수백, 보안 감사 스킬은 수백 단위로 움직인다. 순위 매기는 용도로 쓰지 않는다.
- **셋 다 설치해서 돌려 보지 않았다.** 이 글을 쓴 환경에 데스크톱·Node·에이전트 하네스가 없어 명령을 실행하지 못했다. 확인한 것은 저장소 파일(README·INSTALL.md·SKILL.md·훅·CLI 예시·`bench/cases` 개수)·릴리스 API·npm 레지스트리·트렌딩 페이지까지다.
- **Ponytail의 벤치마크 수치는 재현하지 않았다.** -53% 코드·98% 테스트 동반 같은 값은 **저장소가 Opus 5.5·39과제·5회로 잰 자기 측정**이다. "내 저장소에서도 그만큼"은 별개 문제이고, X에서도 벤더 측정이라는 지적이 나왔다.
- **Ponytail의 band(비용 띠·보드)는 실행해 보지 않았다.** Claude Code 2.1.290 이상에서만 보이고, VS Code 채팅 패널·클라우드 세션·`claude -p`에서는 안 보인다는 것이 README 서술이다. 로컬 기록이 실제로 얼마나 쌓이는지도 확인하지 못했다.
- **security-audit-skill의 블라인드 테스트(7/10·$19/저장소·두 번 돌리면 약 90% 일치)는 Cloudflare의 자기 보고**다. 저장소에 벤치 하네스(451케이스)가 들어 있다는 것까지는 직접 확인했지만, 그 케이스로 점수를 재현하지는 않았다. 실제 감사 1회의 시간·비용도 내 저장소에서 재 보지 않았다.
- **Codex에서의 `--sandbox danger-full-access` 설정이 실제로 어떻게 동작하는지는 확인하지 못했다.** README의 `DELEGATION.md` 서술 기준이다. 회사 보안 정책과 충돌할 수 있는 부분이라 별도 확인이 필요하다.
- **GenOffice의 "바이트 보존 저장"·"추적 변경 롤백"·`.hwp` 가져오기 품질은 실행해 보지 않았다.** 모두 README·X 사용기 기준이다. 특히 **`.hwp`/`.hwpx`는 가져오기만 되고 저장은 OOXML**이라는 점, "숨긴 셀"이 CLI·MCP 경로에서는 보인다는 점은 기능 설명이 아니라 **제약**이므로 쓰기 전에 직접 확인해야 한다.
- **GenOffice 릴리스 다운로드 12,311회는 최신 릴리스 자산 합계**다. 전체 사용자 수가 아니고, 이전 릴리스 다운로드는 세지 않았다.
- **셋 다 "에이전트에게 권한을 넘기는" 도구**다. Ponytail은 훅이 세션 정보를 로컬에 기록하고, security-audit-skill은 **코드 전체가 모델 제공자로** 가고 공개 패키지 이름을 권고 DB로 보낼 수 있으며, GenOffice는 AI 호출이 선택한 제공자로 나가고 헤드리스 MCP 서버는 파일 저장소를 연다. **비공개 저장소·사내 문서**에 붙일 때는 각 저장소의 해당 문서(Ponytail `hooks/`·band, security-audit `DELEGATION.md`·`ORG-CONTEXT-TEMPLATE.md`, GenOffice `PRIVACY.md`·`SECURITY.md`·`GENOFFICE_ALLOWED_ROOTS`)를 먼저 읽는 게 순서다.
