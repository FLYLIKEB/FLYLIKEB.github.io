---
image: "https://flylikeb.github.io/archive/assets/covers/agent-workflows.webp"
title: "도구 출력을 창 밖으로 빼고 · 브랜드 디자인을 파일 하나로 읽히고 · 영상 편집을 41개 도구로 넘기는 세 가지 — Context Mode · awesome-design-md · ffmpeg-skill (2026-12-10)"
archive_category: agent-workflows
date: 2026-12-10
summary: "도구 출력을 내 컴퓨터에 쌓고 에이전트에게는 필요한 부분만 돌려주는 Context Mode 플러그인(ELv2, 스타 3.5만, 11개 에이전트), 브랜드 134곳의 디자인 시스템을 DESIGN.md 파일로 뽑아 둔 awesome-design-md(MIT, 스타 13.8만·이번 주 +7,273), 로컬 FFmpeg로 자르기·자막·9:16 리프레임·라우드니스·플랫폼별 내보내기까지 41개 도구를 에이전트에 쥐여주는 ffmpeg-skill(MIT, 스타 1.5만) — 2026-12-10 08:2x 기준 저장소·라이선스·스타·설치 명령·주의점을 하나씩 확인했다."
tags: ["Context Mode", "context-mode", "컨텍스트 윈도우", "Claude Code", "Codex", "MCP", "에이전트 플러그인", "SQLite FTS5", "awesome-design-md", "DESIGN.md", "디자인 시스템", "UI 일관성", "ffmpeg-skill", "FFmpeg", "영상 편집", "에이전트 스킬", "릴스", "숏폼"]
---

# 도구 출력을 창 밖으로 빼고 · 브랜드 디자인을 파일 하나로 읽히고 · 영상 편집을 41개 도구로 넘기는 세 가지 — Context Mode · awesome-design-md · ffmpeg-skill (2026-12-10)

- **무엇을 정리했나**: 2026-12-09~12-10 사이 GitHub 트렌딩과 X에서 반복해서 보인 것 중, (1) **에이전트의 컨텍스트 창을 관리하는 쪽**(Context Mode), (2) **화면이 어떻게 보여야 하는지를 파일로 넘기는 쪽**(awesome-design-md), (3) **영상 결과물을 에이전트가 직접 만지게 하는 쪽**(ffmpeg-skill) — 서로 자리가 겹치지 않는 세 방향에서 골랐다.
- **확인 시각**: 2026-12-10 08:20~08:45 (KST). 아래 스타·포크·라이선스·생성일·최근 푸시·릴리스·npm 다운로드는 모두 이 시각 `gh api`와 npm 레지스트리 API로 직접 읽은 값이고, 트렌딩 수치는 같은 시각 `github.com/trending`의 오늘/이번 주 목록에서 읽었다.
- **표기**: **저장소 주장**은 README·문서에 적힌 값, **제3자 확인**은 다른 사람이 실제로 써 보고 남긴 게시물, **직접 확인**은 이 글에서 API·레지스트리·파일로 확인한 값이다. 셋을 섞지 않았다.
- **성격**: 순위나 통계가 아니다. 48시간 안에 여러 게시물·트렌딩 목록에 오른 것 중 성격이 겹치지 않는 셋을 골라, "무엇을 대체하고, 어떻게 깔고, 어디서 깨지는지"만 적었다.

---

## 1. 한 줄 결론

- 셋은 서로 다른 자리에 놓인다. **Context Mode는 창을 관리하는 자리**(도구 출력을 로컬 인덱스로 빼고 필요한 조각만 되돌림), **awesome-design-md는 기준을 넘기는 자리**(브랜드별 `DESIGN.md` 한 장), **ffmpeg-skill은 결과물을 만드는 자리**(로컬 FFmpeg 41개 도구)다.
- 라이선스는 셋 다 "무료로 쓰고 고칠 수 있다"까지는 같지만 결이 다르다. Context Mode는 **Elastic License 2.0(ELv2)** 으로 GitHub API에는 `NOASSERTION`으로 잡히는 **source-available**이고, 나머지 둘은 **MIT**다. ELv2는 호스팅 서비스로 재판매하는 것만 막는다.
- **값을 치르는 자리**도 다르다. Context Mode는 **내 맥의 SQLite와 훅 오버헤드**(대신 토큰·구독 한도 절약), awesome-design-md는 **아무것도 안 든다**(md 파일 복사), ffmpeg-skill은 **내 CPU 시간과 FFmpeg 빌드 품질**(대신 클라우드 편집 비용 0원).
- 셋 중 "지금 바로 켜 볼 수 있는 것"은 **awesome-design-md**다. 파일 하나 복사하고 "이 스타일로 만들어"라고 하면 끝이다. Context Mode는 에이전트별 설치 명령과 재시작이 필요하고, ffmpeg-skill은 `ffmpeg`·`ffprobe`와 필터(libass, libvidstab 등)가 먼저 갖춰져야 한다.
- **겹치지 않는 선**: 12-07의 `fframes`(코드로 영상 생성)·12-08의 `AutoClip`(롱폼 자동 컷)과 ffmpeg-skill은 같은 "영상" 칸에 있지만 하는 일이 다르다. 앞의 둘은 **만들기/잘라내기 자동화**이고, ffmpeg-skill은 **편집 도구상자**(컷·자막·리프레임·라우드니스·플랫폼 규격 검사)다.

| | Context Mode | awesome-design-md | ffmpeg-skill |
|---|---|---|---|
| 하는 일 | 도구 출력을 로컬 SQLite에 쌓고 필요한 조각만 컨텍스트로 | 브랜드 134곳의 디자인 시스템을 `DESIGN.md`로 | 로컬 FFmpeg 41개 도구 + MCP 서버 |
| 형태 | 에이전트 플러그인(훅+스킬+9개 MCP 툴) | md 파일 모음(코드 없음) | 에이전트 스킬 + MCP 서버(Python) |
| 스타 (12-10 08:29) | 35,371 | 138,125 | 15,489 |
| 라이선스 | ELv2 (source-available, API상 `NOASSERTION`) | MIT | MIT |
| 저장소 생성 | 2026-02-23 | 2026-03-31 | 2026-09-03 |
| 최근 푸시 | 2026-12-09 03:32 UTC | 2026-12-06 17:23 UTC | 2026-12-07 01:13 UTC |
| 최신 릴리스 | `v2.2.11` (2026-12-08) | 릴리스 없음(파일 배포) | `v4.40.11` (2026-12-07) |
| 트렌딩 | 오늘 목록 **+175** | 이번 주 **+7,273** | 오늘·이번 주 목록엔 없음(12-09 X에서 반복 언급) |
| 요구 사항 | Node 24.15.0+, 에이전트 1종 | 없음(에이전트가 md를 읽으면 됨) | FFmpeg 6.1+, Python 3.10+, Node 16+(설치기) |
| 한 줄 위험 | 훅이 큰 읽기·curl을 다른 경로로 돌린다 | 브랜드 정체성 모방의 법적·윤리적 경계 | FFmpeg 필터 빌드가 빠지면 절반이 안 돈다 |

> 참고: 2026-12-10 08:2x KST에 읽은 GitHub **오늘** 트렌딩에 Context Mode가(`+175`), **이번 주** 트렌딩에 awesome-design-md가(`+7,273`) 올라 있었다. ffmpeg-skill은 그 두 목록에 없었고, 12-09 하루 동안 X에서 여러 계정이 소개한 것으로 확인했다(아래 4-5).

---

## 2. Context Mode — "읽은 걸 다 기억하지 말고, 필요할 때 찾아라"

**저장소**: https://github.com/mksglu/context-mode · **사이트**: https://contextmode.ai

### 2-1 무엇인가

- 코딩 에이전트의 **컨텍스트 창 밖으로 도구 출력을 빼내는 로컬 플러그인**이다. 파일 읽기·셸 명령·페이지 페치의 결과를 그대로 창에 넣지 않고, 내 컴퓨터의 SQLite(`~/.context-mode/context.db`, 프로젝트마다 하나)에 전문을 넣은 뒤 **에이전트가 물어본 부분만** 돌려준다.
- 구조는 세 겹이다. **훅**(PreToolUse/PostToolUse/SessionStart)이 위험한 호출을 가로채고, **샌드박스**가 에이전트가 쓴 짧은 스크립트를 실행하며(Code Mode — 스크립트가 출력한 것만 창으로 온다), **MCP 툴 9개**가 인덱스·검색·통계를 맡는다.
- README가 내세우는 숫자는 이렇다(저장소 주장). 10 KB 이상 출력 36행 기준 **중앙값 99.4% 바이트 절감**, 40개 도구 출력+압축 1회 세션에서 442,893 B 트랜스크립트가 **2,019 B 상태 블록**으로 복원, 훅 오버헤드 **7.5~12.3 ms**, `ctx_search` 중앙값 **1.62 ms**.

### 2-2 규모·상태 (직접 확인)

| 항목 | 값 |
|---|---|
| 스타 / 포크 | 35,371 / 2,439 |
| 라이선스 | **Elastic License 2.0 (ELv2)** — GitHub API는 `NOASSERTION`으로 보고, `LICENSE` 파일 원문은 "Elastic License 2.0" |
| 주 언어 | JavaScript |
| 저장소 생성 | 2026-02-23 |
| 최근 푸시 | 2026-12-09 03:32 UTC(README 통계 갱신 커밋) |
| 최신 릴리스 | `v2.2.11` (2026-12-08 15:40 UTC) |
| npm 최신 / 주간 다운로드 | `2.2.11` (2026-12-08 15:42) / **56,821회**(12-02~12-08) |
| 열린 이슈·PR (`open_issues_count`) | 12 |
| 저장소 토픽 | `claude-code`, `codex`, `mcp`, `claude-code-hooks`, `skills`, `opencode`, `zed-extension` 등 20개 |
| 이번 날 트렌딩 | **+175** |

- README는 스타 35K·npm **누적 1.1M 다운로드**를 주장한다. 내가 직접 읽은 것은 npm **주간 56,821회**이고 누적 수치는 README의 `stats.json` 인용이다.
- 2026-02에 Hacker News 프런트 페이지(570+ 포인트)에 올랐다는 이력도 README에 있다. 즉 **이번 주에 갑자기 나온 도구가 아니라**, 12-09 하루 목록에 다시 오른 쪽이다.

### 2-3 무엇이 되나

| 툴 | 하는 일 |
|---|---|
| `ctx_execute` | 샌드박스에서 코드/셸 실행, **출력한 것만** 반환 |
| `ctx_batch` | 여러 명령을 한 번에 돌려 인덱싱하고, 쿼리에 맞는 부분만 반환 |
| `ctx_index` / `ctx_search` | 파일·텍스트·URL 인덱싱 / BM25 두 색인(Porter·trigram)을 RRF로 합쳐 검색 |
| `ctx_resume` | 압축(compaction) 뒤 세션 상태 블록(**최대 2,048 B**) 복원, 또는 seq로 원본 행 |
| `ctx_stats` / `ctx_doctor` / `ctx_upgrade` / `ctx_purge` | 절감량 통계 / 설치 점검 / 설치·업그레이드 / 인덱스 삭제 |

- **가로채는 대상이 명확하다**(저장소 문서). 사용자가 건 deny 목록 → WebFetch → `curl`/`wget`·인라인 HTTP·빌드 명령 → **16,384 B를 넘는 전체 파일 Read** → `cat`·`tail` 같은 한 파일 덤프. 줄 범위 Read는 그대로 통과한다.
- **압축 뒤에도 이어진다.** 대화가 압축되면 2,048 B 상태 블록만 남기고, 이후 `ctx_resume`으로 상태를, `ctx_search`로 키워드로 예전 출력을 찾는다. 긴 디버깅 세션에서 "아까 그 로그"를 다시 읽지 않게 하는 구조다.
- **에이전트 11종**: Claude Code·Codex·Gemini CLI·Qwen Code·Pi·OMP·OpenCode·Copilot CLI·Kiro·VS Code(Copilot)·ZCode. 각자 설치 명령이 따로 있다.

### 2-4 설치

```sh
# Claude Code (플러그인 마켓플레이스)
claude plugin marketplace add mksglu/context-mode
claude plugin install context-mode@context-mode

# Codex
codex plugin marketplace add mksglu/context-mode
codex plugin add context-mode@context-mode

# 어느 에이전트든 (npm 경로)
npm i -g context-mode
context-mode setup

# 설치 확인 — 에이전트 안에서
/ctx-doctor      # 점검. 각 행이 PASS 또는 고치는 명령을 출력
/ctx-stats       # 이번 세션 절감량
```

- 요구 사항: **Node 24.15.0 이상**(`package.json` engines). Windows는 Git for Windows가 필요하다(셸 도구가 Git Bash에서 돈다).
- 설치 뒤 에이전트를 **재시작**해야 훅이 붙는다. `context-mode setup`은 계획을 보여 주고 기존 설정을 백업한 뒤 적용하며, 중간에 실패하면 백업으로 되돌린다.

### 2-5 왜 쓸 만한가

- **에이전트가 멍청해지는 가장 흔한 이유가 "창이 꽉 차서"**인데, 이 도구는 그 원인을 직접 건드린다. 로그 한 번, 테스트 출력 한 번에 창이 반쯤 차던 일이 줄어든다.
- **절감이 "요약"이 아니라 "색인"**이다. 요약은 디테일이 사라지지만, 여기는 전문이 로컬 DB에 남아 있어 필요할 때 검색해 되살릴 수 있다.
- **로컬·무텔레메트리를 문서로 못박았다.** 네트워크 호출을 네 가지로 한정해 표로 적고, 소스에 HTTP 클라이언트·소켓·DNS 조회가 새로 생기면 잡아내는 테스트(D-PRIVACY-NET-1)를 둔다. 코드를 사내에서 검토하기 쉬운 구조다.
- 커뮤니티 반응도 같은 지점이다. "에이전트를 똑똑하게 만드는 첫 단계는 더 큰 모델이 아니라 **헛소리를 덜 읽게 하는 것**"(12-09), "코딩 에이전트가 한 질문에 10만 줄을 읽을 필요는 없다"(12-09).

### 2-6 주의점

- **"샌드박스"는 보안 경계가 아니다.** README가 직접 말한다 — `ctx_execute` 코드는 **내 사용자 권한으로, 내 파일·네트워크·환경 그대로** 돈다. 여기서 샌드박스란 "출력이 컨텍스트에 안 들어간다"는 뜻이다. 에이전트의 권한 승인 프롬프트는 그대로 켜 둬야 한다.
- **동작이 바뀐다.** 큰 파일 Read, `curl`, WebFetch가 훅에 의해 **거부되고 `ctx_*` 호출로 대체**된다. 익숙한 흐름이 달라지므로, 처음 며칠은 "왜 내 읽기가 막히지"를 겪는다. 줄 범위 Read나 `--json-brief` 같은 우회로가 문서에 정리돼 있다.
- **라이선스가 OSI 오픈소스가 아니다.** ELv2는 ① 이 소프트웨어를 호스팅/관리형 서비스로 제3자에게 제공하는 것 ② 라이선스 키 관련 기능을 우회·제거하는 것 ③ 저작권 고지를 숨기는 것을 금지한다. 사내 사용·수정·배포는 무료지만, **SaaS로 감싸 파는 것은 안 된다**.
- **호스팅 서비스는 별개다.** README 상단에 **Context Mode Gateway**(계정·구독이 있는 유료 호스팅)가 따로 있고, 세션 전체 검색·기기 간 기억을 맡는다. 플러그인은 무료·로컬이지만, README의 일부 링크는 이 유료 서비스로 이어진다.
- **DB는 계속 자란다.** 프로젝트마다 `context.db`가 쌓인다. `ctx_purge`(세션/소스/프로젝트 단위)로 지울 수 있지만, 자동 정리 정책은 문서에서 확인하지 못했다.
- **에이전트마다 붙는 방식이 다르다.** 훅이 패키지에 들어 있는 쪽(Claude Code·Gemini·Qwen)과 훅 파일을 따로 쓰는 쪽(Codex·Copilot CLI·Kiro·VS Code·ZCode)이 있다. CI 매트릭스가 11종을 검증한다고 하지만, 버전이 올라가면 에이전트 쪽 훅 스펙 변화에 먼저 영향을 받는 구조다.

---

## 3. awesome-design-md — 브랜드 134곳의 디자인 시스템을 md 한 장으로

**저장소**: https://github.com/VoltAgent/awesome-design-md · **사이트**: https://getdesign.md

### 3-1 무엇인가

- **"AI가 읽는 디자인 시스템 문서"** 모음이다. `AGENTS.md`가 "이 프로젝트를 어떻게 만드는가"를 적는 파일이라면, `DESIGN.md`는 "**어떻게 보여야 하는가**"를 적는 파일이라는 구도로 설명한다.
- 형식은 그냥 마크다운이다. Figma 내보내기도, JSON 스키마도, 별도 도구도 없다. 프로젝트 루트에 `DESIGN.md`를 넣고 "이 스타일로 페이지 만들어 줘"라고 하면 에이전트가 그 문서의 색·타이포·간격·컴포넌트 규칙을 따라 만든다.
- **브랜드 134곳**이 들어 있다(직접 확인: `design-md/` 아래 폴더 134개). Anthropic·Claude·OpenAI·Vercel·Linear·Stripe·Notion·Figma·Apple·Nike·Ferrari·Tesla·BMW·Starbucks·Spotify·Uber·Airbnb 같은 서비스/브랜드가 카테고리별로 묶여 있고, 1996년 Dell·2001년 Nintendo.com 같은 **레트로 웹** 편도 있다.

### 3-2 규모·상태 (직접 확인)

| 항목 | 값 |
|---|---|
| 스타 / 포크 | 138,125 / 15,076 |
| 라이선스 | MIT (저장소의 파일들) |
| 저장소 생성 | 2026-03-31 |
| 최근 푸시 | 2026-12-06 17:23 UTC ("README 링크를 getdesign.md로") |
| 최신 릴리스 | 없음(파일 모음) |
| 열린 이슈·PR (`open_issues_count`) | 307 |
| 이번 주 트렌딩 | **+7,273** |

- **이번 주에 갑자기 커진 쪽은 맞다.** 12-02 커밋에 "Add 50 DESIGN.md files"가 있고, 12-02~12-09 한 주에 +7,273이 붙었다(트렌딩 목록 직접 확인). 12-09 X에서도 "12월 2일~9일 주간 +7,273, 누적 137,824"(제3자), "12-08 하루 +822, 전체 84위"(제3자) 같은 수치가 돌았다.
- `design-md/` 아래 폴더 수는 **134개**다. README 배지도 `DESIGN.md count-134`로 같다.

### 3-3 안에 실제로 뭐가 들었나 (파일 직접 확인)

`design-md/linear.app/DESIGN.md`(24,354 B, 548줄)를 열어 보면 이렇다.

- **YAML 프런트 매터에 토큰이 그대로 있다.** `colors:`에 `primary: "#5e6ad2"`, `canvas: "#010102"`, `surface-1..4`, `hairline`, `semantic-success`까지 이름과 hex가 짝지어지고, `typography:`에 `display-xl`(80px/600/−3.0px) 같은 단계별 값이 들어 있다.
- **본문 섹션은 11개**: Overview · Colors · Typography · Layout · Elevation & Depth · Shapes · Components · Do's and Don'ts · Responsive Behavior · Iteration Guide · Known Gaps. README 표는 9개 섹션을 소개하지만, 실제 파일에는 `Shapes`·`Iteration Guide`·`Known Gaps`가 더 있다.
- **`Known Gaps`가 솔직하다.** "폼 에러 스타일은 관찰한 페이지에 없어서 문서화 못 했다", "라이트 모드는 사이트가 라이트 테마를 안 써서 없다", "전용 폰트는 독점이라 오픈소스 대체가 필요하다"처럼 **모르는 부분을 모른다고 적는다**. 이 섹션이 있는 파일이 곧 "어디까지 믿을 수 있는지"의 표시다.
- 파일 크기는 브랜드마다 다르다(직접 확인): apple 37,096 B · claude 33,586 B · anthropic 30,674 B · stripe 24,606 B · linear.app 24,354 B.

### 3-4 쓰는 법

```text
1) design-md/<브랜드>/DESIGN.md 를 내 프로젝트 루트로 복사
2) 에이전트에게: "DESIGN.md 규칙대로 이 화면을 만들어 줘. 색·타이포·간격은 문서의 토큰만 써."
3) 결과를 보고 어긋난 부분을 문서 기준으로 지적: "본문은 body 토큰 weight 400, 카드 그림자는 elevation-1만."
```

- 파일 안 `Iteration Guide`가 실제 작업 순서를 알려 준다. linear.app 파일 기준으로 "한 번에 컴포넌트 하나", "본문은 `{typography.body}` weight 400", "라벤더는 브랜드 마크·주 CTA·포커스에만" 같은 규칙이 적혀 있다.
- 같은 파일에 `npx @google/design.md lint DESIGN.md`로 검사하라는 안내도 있다. 이 패키지가 실제로 무엇을 검사하는지는 이 글에서 확인하지 않았다(아래 7절).

### 3-5 왜 쓸 만한가

- **"AI 티"의 상당 부분은 취향이 아니라 기준 부재**다. 보라 그라데이션·과한 라운드·가운데 정렬 큰 제목이 반복되는 이유는 모델이 못 그려서가 아니라, 무엇이 금지인지 아무도 말하지 않아서다. `DESIGN.md`는 그 금지 목록을 파일로 고정한다.
- **레퍼런스가 "말"이 아니라 "값"으로 온다.** "Linear처럼 깔끔하게"는 해석이 갈리지만, `#010102` 바탕에 `#5e6ad2`를 포커스에만 쓰라는 건 갈리지 않는다.
- **여러 화면을 이어 만들 때 편하다.** 카드뉴스·랜딩·대시보드처럼 같은 톤으로 여러 장을 뽑아야 하는 작업에서, 매번 프롬프트로 톤을 설명하는 대신 파일 하나를 계속 물려줄 수 있다.
- 비용이 사실상 0이다. 코드도, 설치도, 키도, 계정도 없다. **md 파일 하나 복사**가 전부다.

### 3-6 주의점

- **브랜드 정체성을 베끼는 문제는 남는다.** 저장소는 "공개 CSS에서 보이는 값을 정리한 것이고, 어떤 사이트의 시각적 정체성에 대한 소유권도 주장하지 않는다, 보증 없이 as is"라고 명시한다. 개인 학습·프로토타입은 비교적 자유롭지만, **상업 서비스의 최종 화면을 특정 브랜드와 구별되지 않게 만드는 것**은 상표·부정경쟁 이슈가 될 수 있다. 실서비스에는 "그 톤을 참고하되 우리 토큰으로 바꾼다"가 안전하다.
- **README와 저장소 내용이 어긋나는 부분이 있다.** README는 사이트마다 `DESIGN.md`·`preview.html`·`preview-dark.html` 세 파일이 있다고 적지만, 직접 확인한 폴더들(linear.app·anthropic·claude·stripe·apple)에는 **`DESIGN.md`와 안내용 `README.md`뿐**이고 미리보기 HTML은 없다. 미리보기·다운로드는 외부 사이트(getdesign.md)로 넘어간다.
- **이 저장소는 유입 깔때기 역할도 한다.** 각 브랜드 README가 "상세는 getdesign.md/<브랜드>/design-md로 옮겼다"고 안내하고, 저장소에는 원하는 사이트의 DESIGN.md를 **유료로 요청**하는 링크와 스타터킷 배너가 있다. 파일 자체는 MIT지만, 운영 구조가 상업 서비스와 붙어 있다는 점은 알고 쓰는 게 좋다.
- **검증되지 않은 커뮤니티 산출물**이다. 134개 파일이 모두 같은 깊이로 검수됐다고 볼 근거는 없다(이슈·PR 307건 열림). 색·폰트 이름이 틀릴 수 있으니, 실제 적용 전에 토큰 몇 개를 원 사이트와 눈으로 대조하는 편이 낫다.
- **폰트가 없으면 재현되지 않는다.** 대부분 브랜드 전용 서체(Linear Display, SF Pro 등)를 지정하는데, 파일 스스로 "독점이라 오픈소스 대체가 필요하다"고 적어 둔 경우가 있다. 대체 폰트를 쓰면 인상이 꽤 달라진다.

---

## 4. ffmpeg-skill — 코딩 에이전트에게 로컬 영상 편집기를 쥐여준다

**저장소**: https://github.com/kajisho5/ffmpeg-skill · **사이트**: https://kajisho5.github.io/ffmpeg-skill/

### 4-1 무엇인가

- 에이전트가 "FFmpeg을 안다"는 것과 **실제로 영상을 망치지 않고 자르는 것**은 다르다. README가 지적하는 실패는 구체적이다 — 프레임레이트를 추측하고, 컨테이너가 못 담는 코덱을 고르고, 스트림 복사로 충분한 파일을 다시 인코딩하고, 결과를 열어 보지도 않고 "완료"라고 보고한다.
- 이 스킬은 그 추측을 없애는 데 초점을 둔다. 순서가 고정돼 있다: **`probe`(실측) → 최대한 무손실로 편집 → `check`(규격 대조) → `verify`(결과 확인, 필요하면 콘택트 시트로 눈으로)**.
- 도구는 **41개**이고, 이름 있는 옵션(`--aspect 9:16`, `--fit crop`)을 받아 **도구가 FFmpeg 명령과 필터 그래프를 조립**한다. 셸 문자열이나 `filter_complex`를 그대로 받지 않는 게 핵심 설계다.

### 4-2 규모·상태 (직접 확인)

| 항목 | 값 |
|---|---|
| 스타 / 포크 | 15,489 / 1,178 |
| 라이선스 | MIT |
| 주 언어 | Python (표준 라이브러리만) |
| 저장소 생성 | 2026-09-03 |
| 최근 푸시 | 2026-12-07 01:13 UTC |
| 최신 릴리스 | `v4.40.11` (2026-12-07 01:13 UTC) |
| npm 최신 / 주간 다운로드 | `4.40.11` / **14,964회**(12-02~12-08) |
| 열린 이슈·PR (`open_issues_count`) | 15 |
| 저장소 토픽 | `agent-skills`, `ffmpeg`, `mcp-server`, `captions`, `video-editing`, `loudness-normalization`, `whisper` 등 |
| 트렌딩 | 12-10 오늘/이번 주 목록엔 없음 · 12-09 X에서 반복 소개 |

- 2026-09-03에 만들어진 **석 달 된 저장소**가 12-07까지 4.40.x까지 올라왔다. 릴리스가 배치로 찍히고(관련 수정을 모아 한 버전), GitHub Actions CI·OpenSSF Scorecard 배지가 붙어 있다.
- 설계 원칙을 논문으로도 남겼다(README 링크): Kajiyama, S. (2026), *What Is Verification-Driven Coding?*, Zenodo, DOI `10.5281/zenodo.23720216`. 논문이 이 스킬 자신을 "부분적으로만 그 원칙에 부합"한다고 평가한다고 적어 두는 점이 특이하다.

### 4-3 무엇이 되나 (41개 중 자주 쓰는 것)

| 묶음 | 대표 도구 | 하는 일 |
|---|---|---|
| 분석 | `probe` · `scenes` · `look` | 길이·fps(VFR 감지)·해상도·색·HDR 형식·오디오 트랙 실측 / 장면 전환·오디오 피크·비트 그리드 / 콘택트 시트 PNG |
| 편집 | `cut` · `join` · `silence` · `fit` | 구간 컷(무손실 우선, `--accurate` 프레임 정확, `--smart` 부분 재인코딩) / 이어 붙이기(xfade·J/L컷) / 무음 제거 / 길이·비율 맞춤(9:16 크롭·패드·블러) |
| 화면 | `caption` · `overlay` · `graphics` · `color` | 자막 굽기(카라오케, 안전 영역, 다국어 트랙) / 로고·워터마크·PIP·크로마키 / 하단 자막바·타이틀·훅 카드 / HDR→SDR 톤매핑·LUT·1차 보정 |
| 오디오 | `audio` · `loudness` · `sync` | 보이스 클린업·컴프레서·리미터·음악 덕킹 / EBU R128 라우드니스(**−14 LUFS / −1 dBTP**) / 두 녹음의 오프셋·드리프트 보정 |
| 납품 | `export` · `check` · `report` | `reels`·`tiktok`·`shorts`·`youtube` 등 프리셋 / 플랫폼 규격 PASS·WARN·FAIL / HTML 리포트 |
| 묶음 실행 | `render` · `batch` · `multicam` | `project.json` 하나로 전체 편집 / 폴더 일괄(캐시·`--watch`) / 여러 카메라 정렬·전환 |

- **릴스 작업에 바로 닿는 부분**이 구체적이다. 16:9 → 9:16 리프레임(`fit.py --aspect 9:16 --fit crop`, 기본은 중앙 크롭이라 `--crop-x`로 피사체 쪽으로 옮긴다), 안전 영역 안으로 자막 줄바꿈(`--platform reels`), `export.py --preset reels` 뒤 `check.py --platform reels`로 규격 검사.
- **MCP로도 노출된다.** 기본 `tools/list`는 클라이언트 컨텍스트를 아끼려고 **핵심 12개만** 광고하고, `FFMPEG_SKILL_MCP_FULL=1`이면 41개 전부. 어느 쪽이든 `tools/call`로 이름을 지정하면 41개 모두 호출된다.
- **안정성 등급이 나뉜다.** 4.x부터 **12개는 `stable`**(도구 이름·CLI 인자·JSON 키·종료 코드를 5.0까지 유지), 나머지 **29개는 `beta`**(마이너 릴리스에서 인자·키가 바뀔 수 있고, 한 마이너 전에 예고). 인자 이름을 스냅샷으로 고정하는 테스트가 CI에서 돈다.

### 4-4 설치

```sh
# 0) FFmpeg (한 번) — 예: Ubuntu
sudo apt install ffmpeg

# 1) 한 번에: 스킬 설치 + (없으면) FFmpeg 설치 + doctor
npx ffmpeg-skill setup

# 또는 단계별
npx ffmpeg-skill                 # Claude Code(기본). Cursor: --cursor, Codex: --codex, 전부: --all
npx ffmpeg-skill doctor          # ffmpeg·ffprobe·필터 구성 점검
npx ffmpeg-skill contract --json | head -40   # 기계가 읽는 계약
```

- 요구 사항: **FFmpeg 6.1+**, `libx264`·`aac`와 `drawtext`·`subtitles`(libass)·`loudnorm`·`xfade`·`overlay`·`scdet`·`silencedetect`·`cropdetect`·`tile`·`tpad`·`boxblur`·`hqdn3d`·`yadif`·`reverse`·`rotate`·`showwaves`·`v360`·`xstack`·`vidstabdetect`(libvidstab) 필터. **Python 3.10+**(표준 라이브러리만), `npx` 설치기는 Node 16+.
- `setup`은 FFmpeg이 없으면 `brew`/`winget`/`apt-get`을 **실행하기 전에 출력하고** 설치한다. 패키지 관리자를 부르고 싶지 않으면 `--no-ffmpeg`.
- 자막을 음성에서 뽑으려면(`caption.py --transcribe`) 로컬 음성 엔진(faster-whisper 등)이 따로 필요하다. 없으면 그 기능만 "설치 줄"과 함께 거부하고 나머지는 돈다.

### 4-5 왜 쓸 만한가

- **"한 번에 한 단계씩, 결과를 열어 보고"** 라는 규율이 실제로 붙어 있다. `look.py`가 콘택트 시트 PNG를 만들어 주므로, 에이전트가 "잘렸는지"를 글자가 아니라 그림으로 확인하게 된다.
- **플랫폼 규격을 도구가 안다.** `check.py`가 YouTube·Shorts·Reels·TikTok·X·LinkedIn·Facebook·방송·팟캐스트 스펙으로 PASS/WARN/FAIL을 내고, 실패마다 고치는 방법을 적는다. 올리기 전에 걸러지는 것 자체가 시간을 아낀다.
- **클라우드 편집 도구를 대체하는 게 아니라, 편집을 파일로 만든다.** `render.py`가 `project.json`을 받아 전체 편집을 재현하고, `--export-timeline`으로 Final Cut·DaVinci·Premiere용 타임라인(fcpxml/xml/edl/otio)을 뽑는다. 즉 **에이전트가 만든 편집을 사람이 이어서 다듬을 수 있다**.
- **로컬·무키·표준 라이브러리**라서, 올리기 꺼려지는 footage로도 돌아간다. 스크립트는 네트워크를 열지 않는다(SECURITY.md에 모듈 단위로 명시).
- 12-09 X 반응도 같은 결이다. "코딩 에이전트가 영상 편집자가 될 수 있나? 된다 — 41개 도구"(12-09), "MCP 서버가 Claude Code·Cursor에 로컬 영상 편집을 더한다"(12-09).

### 4-6 주의점

- **FFmpeg 빌드가 반쪽이면 절반이 안 돈다.** Homebrew 병은 `libass`·`libfreetype`·`libzimg`가 빠진 경우가 많아 `doctor`가 `failed`를 낸다. `doctor`의 전체 `ok`와 개별 도구의 `usable`은 다른 신호라서, `doctor --json`의 `tools`를 봐야 "내가 쓰려는 그 도구가 되는지"를 안다.
- **41개 중 29개는 beta**다. 업무 파이프라인에 넣는다면 **태그를 고정**하고(`main`이 아니라), 릴리스 노트로 인자 변경을 따라가야 한다. 5.0.0은 Python 3.11+를 요구할 예정이라고 명시돼 있다.
- **기본 타임아웃이 1,800초**다. 1시간짜리 1080p 전체 재인코딩은 4코어에서 이 한도를 넘겼다고 README가 적는다 — `--timeout 0` 또는 큰 값, `--fast`.
- **자동 크롭·얼굴 추적은 없다.** `cropdetect.py --motion-centre`는 "모션 중심"을 보고할 뿐 크롭을 정하지 않고, `redact.py`는 지정한 사각형만 가린다(얼굴·번호판·로고를 찾아 주지 않는다). `--snap beats`도 측정된 온셋이 있는 곳으로만 옮기고, 맥박이 없으면 **거부**한다. 좋은 설계지만 "알아서 예쁘게"를 기대하면 안 된다.
- **설치가 패키지 관리자를 부를 수 있다.** `npx ffmpeg-skill setup`은 `ffmpeg`이 없을 때 `brew`/`winget`/`apt-get`을 실행한다(실행 전에 출력, `--no-ffmpeg`로 차단). 스킬은 `SKILL.md`와 실행 스크립트를 함께 설치하므로, 처음에는 무엇이 설치되는지(SECURITY.md의 "What you install and what it touches")를 읽는 편이 좋다.
- **파일을 지울 수 있는 권한이 있다.** 출력이 입력과 같으면 거부하고 기존 출력은 `--overwrite` 없이는 안 덮지만, 결국 내 사용자 권한으로 파일을 쓴다. `FFMPEG_SKILL_ROOTS`로 입력·출력 경로를 특정 디렉터리 아래로 묶고, 읽기 전용 작업은 `FFMPEG_SKILL_READ_ONLY=1`로 두는 옵션이 있다.

---

## 5. 셋 중 무엇을 먼저 볼까

| 하려는 일 | 먼저 볼 도구 | 이유 | 첫 확인 |
|---|---|---|---|
| 긴 세션에서 창이 금방 차고 압축이 자주 걸린다 | **Context Mode** | 큰 출력을 로컬 인덱스로 빼고 필요한 조각만 | `/ctx-doctor` → 로그 하나 읽히고 `/ctx-stats`로 절감 확인 |
| 테스트 로그·CI 출력·API 응답을 자주 훑는다 | **Context Mode** | `ctx_batch`로 여러 명령을 한 번에 인덱싱·검색 | `gh pr list --json` 같은 출력으로 비교 |
| 만든 화면이 매번 "AI 티" 난다 | **awesome-design-md** | 색·타이포·금지 규칙을 파일로 고정 | `DESIGN.md` 하나 복사 후 같은 프롬프트로 재생성 |
| 카드뉴스·랜딩·대시보드를 같은 톤으로 여러 장 | **awesome-design-md** | 톤 설명을 매번 반복하지 않고 파일을 물려줌 | 2~3화면 만들고 토큰 이탈만 지적 |
| 릴스·숏폼을 코드로 잘라 내보내기 | **ffmpeg-skill** | 컷·9:16·자막·라우드니스·플랫폼 검사가 한 세트 | `probe` → `cut` → `fit --aspect 9:16` → `check --platform reels` |
| 이미 만든 편집을 사람이 이어서 다듬기 | **ffmpeg-skill** | `render` + `--export-timeline`으로 FCP/Resolve/Premiere 타임라인 | 짧은 컷 하나로 `.fcpxml` 뽑아 열어 보기 |
| 에이전트가 결과를 스스로 검사하게 | **ffmpeg-skill** | `check`·`verify`·콘택트 시트로 "완료" 주장을 막음 | 결과 PNG를 함께 받아보기 |

**진입 난이도 순**: awesome-design-md(파일 복사) → ffmpeg-skill(FFmpeg 설치 + `npx`) → Context Mode(에이전트별 설치 + 재시작 + 동작 변화 적응).
**비용 구조 순**: awesome-design-md(0) → Context Mode(내 디스크·SQLite, 대신 토큰 절약) → ffmpeg-skill(내 CPU 시간, 대신 클라우드 편집비 0).
**라이선스**: MIT 둘 + ELv2 하나. ELv2인 Context Mode만 "호스팅 서비스로 재판매"가 금지된다. 셋 다 제품에 얹어 쓰는 것 자체는 무료다.

---

## 6. 레퍼런스

### 저장소·패키지 (1차)

- Context Mode — https://github.com/mksglu/context-mode · https://contextmode.ai · `LICENSE`(Elastic License 2.0) · Releases `v2.2.11`(2026-12-08) · npm `context-mode@2.2.11` · README·`docs/architecture/adr/*`(ADR-0008·0009·0023)
- awesome-design-md — https://github.com/VoltAgent/awesome-design-md · https://getdesign.md · MIT `LICENSE` · `design-md/` 134폴더 · 샘플 `design-md/linear.app/DESIGN.md`(24,354 B, 548줄)
- ffmpeg-skill — https://github.com/kajisho5/ffmpeg-skill · https://kajisho5.github.io/ffmpeg-skill/ · MIT `LICENSE` · Releases `v4.40.11`(2026-12-07) · npm `ffmpeg-skill@4.40.11` · `SECURITY.md` · 논문 DOI `10.5281/zenodo.23720216`

### 트렌딩 (2026-12-10 08:2x KST 읽음)

- GitHub Trending 오늘 — `mksglu/context-mode` **+175** https://github.com/trending?since=daily
- GitHub Trending 이번 주 — `VoltAgent/awesome-design-md` **+7,273** https://github.com/trending?since=weekly
- 같은 시각 오늘 목록 상위: magnitudedev/magnitude +1,585 · hindsightai/hindsight +1,563 · BitterSecurity/Decepticon +602 · ruvnet/ruflo +470
- 같은 시각 이번 주 목록 상위: stablyai/orca +17,137 · Niko1221/Strata +8,036 · VoltAgent/awesome-design-md +7,273 · thesysdev/openui +5,688

### X·커뮤니티 (2026-12-09)

- @pradeeshla — "context-mode … 35,360 stars (+175 today)" https://x.com/pradeeshla/status/2130799685245784387
- @yaro360 — "Context Mode by @mksglu (+175) … keeps bulky tool output out of your coding agent's context window" https://x.com/yaro360/status/2130799798999474400
- @TeaMirror — "GitHub今日Trending 프로젝트 context-mode: 샌드박스+SQLite FTS5, 99% 절감 주장, 제로 텔레메트리" https://x.com/TeaMirror/status/2130789002496418055
- @AKhomssi — "35.3K stars, Claude Code·Codex 포함 11개 에이전트" https://x.com/AKhomssi/status/2130779357832478991
- @githubaitrend — "awesome-design-md ⭐ 이번 주 +7,273 / 누적 137,824" https://x.com/githubaitrend/status/2130595919590719992
- @Fluyeporlaweb — "12-08 gh500, awesome-design-md 하루 +822, 84위" https://x.com/Fluyeporlaweb/status/2130794871858622548
- @liangquan39 — "12월 2~9일 한 주 +7,273, DESIGN.md를 먼저 주고 콘텐츠를 말하라" https://x.com/liangquan39/status/2130641345815699903
- @Tyr_Nippon — "브랜드 디자인 시스템을 md로, 13.8만 스타" https://x.com/Tyr_Nippon/status/2130781620194222098
- @egesea009 — "ffmpeg-skill이 Claude Code·Cursor·Codex에 FFmpeg 41개 편집 도구를 준다" https://x.com/egesea009/status/2130746373687366006
- @manguonmovn — "MCP 서버가 Claude Code·Cursor에 로컬 영상 편집 추가, github.com/kajisho5/ffmpeg-skill" https://x.com/manguonmovn/status/2130799942952534294
- @bagelunit — 영상 스킬 톱10 목록에 "FFmpeg Skill" 포함 https://x.com/bagelunit/status/2130771059142021164

---

## 7. 확인하지 못했거나 조심할 것

- **스타·다운로드는 2026-12-10 08:2x~08:45 KST 한 시점 값**이다. 같은 날 새벽 게시물은 Context Mode를 35,360으로 적었다. 순위 매기는 용도로 쓰지 않는다.
- **Context Mode의 절감률(99.4% 등)은 저장소 자체 벤치마크**다. 2026-11-01, 2.0.0-next.23, macOS arm64에서 10 KB 이상 행의 중앙값이라는 조건이 붙어 있다. 내 작업에서 그만큼 줄어드는지는 별개이고, "출력이 작은 작업"에서는 효과가 거의 없다.
- **Context Mode는 설치해 직접 돌려 보지 않았다.** 훅이 실제 에이전트에서 어떤 호출을 얼마나 막는지, 11개 에이전트 모두에서 매끄러운지는 README·ADR 서술과 CI 매트릭스 주장이다. 특히 **큰 파일 Read가 거부되는 동작**은 작업 습관을 바꾸므로, 개인 저장소에서 먼저 켜 보는 편이 낫다.
- **ELv2의 경계**는 "호스팅 서비스 금지·라이선스 키 우회 금지·고지 제거 금지" 세 가지다. 사내 도구·CI에 붙이는 것은 무료지만, 최종 판단은 법무 확인이 필요한 영역이다.
- **awesome-design-md의 `DESIGN.md`는 2차 분석물**이다. 공개 CSS에서 뽑았다는 값이 원 사이트와 100% 일치한다고 보장되지 않고, 파일마다 깊이가 다르다(이슈 307건). README가 소개하는 `preview.html`은 저장소에 없다(직접 확인: 5개 폴더 모두 `DESIGN.md`+안내 `README.md`만).
- **`npx @google/design.md lint DESIGN.md`** 는 DESIGN.md 파일 안의 `Iteration Guide`에 적힌 안내다. 이 패키지의 실체·동작은 확인하지 않았다.
- **ffmpeg-skill의 41개 도구·12개 stable 구분은 README·`contract --json` 서술**이고, 이 글에서 실제 설치해 돌려 보지 않았다. `doctor`가 `ok`를 내도 개별 도구가 안 될 수 있다는 점은 README가 직접 적고 있다.
- **ffmpeg-skill은 12-10 GitHub 트렌딩 목록에 없었다.** 12-09 X에서 여러 계정이 소개한 것과, 저장소 지표(스타 15,489·주간 npm 14,964·12-07 릴리스)로 고른 것이다. "이번 주 급상승"이라고 쓰면 틀린다.
- **셋 다 내 계정·내 컴퓨터에 권한을 넘기는 도구**다. Context Mode는 로컬 DB와 에이전트 훅, awesome-design-md는 프로젝트 파일, ffmpeg-skill은 미디어 파일과 FFmpeg 실행 권한이다. 특히 회사 코드·미공개 footage에 붙일 때는 각 저장소의 보안 문서(Context Mode `Security and privacy`, ffmpeg-skill `SECURITY.md`)를 먼저 읽는다.
