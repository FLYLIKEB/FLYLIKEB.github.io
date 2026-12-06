---
image: "https://flylikeb.github.io/archive/assets/covers/2026-12-06-claude-codex-skills-and-omc-review.webp"
title: "Claude Code·Codex 인기 스킬·플러그인과 OMC 여론 — 2026년 12월 정리"
archive_category: agent-workflows
date: 2026-12-06
summary: "2026년 12월 기준 Claude Code·Codex 인기 스킬·플러그인과 OMC·OMX 여론 정리."
tags: ["스킬", "플러그인", "Claude Code", "Codex"]
---

# Claude Code·Codex 인기 스킬·플러그인과 OMC 여론 — 2026년 12월 정리

- **무엇을 정리했나**: 2026년 12월 기준으로 Claude Code와 OpenAI Codex CLI에서 가장 많이 언급되는 스킬·플러그인, 그리고 OMC(`oh-my-claudecode`)·OMX(`oh-my-codex`)에 대한 최근 여론. 스킬을 처음 고르는 사람이 "무엇을, 어디서, 얼마의 비용으로 까는지"를 한 번에 판단할 수 있게 썼다.
- **확인 시각**: 2026-12-06 (KST). 아래 GitHub 스타 수와 최근 푸시 날짜는 모두 같은 날 `gh api`로 직접 읽은 값이다. 설치 명령은 각 저장소 README에서 그대로 옮겼다. OMC의 고정 토큰·용량 수치는 2026-10-15에 OMC 5.7.4를 직접 설치해 잰 실측 글에서 가져왔다. X 게시물은 같은 날 `xsearch`로 확인한 퍼머링크다.
- **표기**: "공식"은 벤더 1차 문서·저장소, "실측"은 개인이 설치해 잰 값, "여론"은 X·커뮤니티 게시물이다. 스타 수는 하루에도 바뀌므로 순위보다 규모를 보는 용도로만 쓴다.
- **성격**: 통계가 아니다. 게시물 빈도, 스타 수, 1차 문서를 대조한 판단이다.

---

## 1. 한 줄 결론

- 흐름은 **"무거운 올인원 → 가볍고 목적별인 조합"**으로 이동했다. 2026년 상반기에 OMC·OMX·Spec Kit 같은 올인원 하네스가 화제였다면, 12월에는 `SKILL.md` 단위의 작은 스킬과 공식 플러그인 마켓플레이스가 기본값이 됐다.
- 이유는 두 가지다. Claude Code에 Agent Teams·Subagents·Skills·`claude -w`(worktree)가 들어와 올인원이 제공하던 기능 상당 부분이 순정으로 흡수됐고, OMC가 대화마다 고정으로 먹는 토큰(약 2,940개)이 실측으로 알려지면서 "작은 일엔 과하다"는 평이 굳었다.
- Codex 쪽은 **`openai/skills`(deprecated) → `openai/plugins`**로 무게중심이 옮겨갔다. 다만 큐레이션 스킬 자체는 아직 `openai/skills`에 남아 있고 `$skill-installer`로 설치한다.
- 실무 기준으로는 "전역 설치 + 여러 개"보다 **프로젝트 범위에 1~3개**, 그리고 설치 후 `claude plugin details`로 고정 토큰을 재는 습관이 낫다.

### 용어부터

| 말 | 뜻 |
|---|---|
| **Skill** | `SKILL.md`가 든 폴더 하나. 지침·스크립트·참고자료 묶음. Agent Skills 오픈 표준(`agentskills.io`)이라 Claude Code·Codex·Gemini CLI 등이 같은 형식을 읽는다 |
| **Plugin** | 스킬 + 명령 + 에이전트 + hooks + MCP 서버를 묶은 배포 단위. 마켓플레이스에서 설치한다 |
| **MCP** | 에이전트가 브라우저·DB·이슈 트래커 같은 외부 도구에 붙는 서버 프로토콜 |
| **Harness** | 에이전트를 굴리는 껍데기. OMC·OMX·Superpowers 같은 레이어를 이렇게 부른다 |

---

## 2. OMC · OMX 여론 (2026-12)

### 2-1 무엇인가

- **OMC(`Yeachan-Heo/oh-my-claudecode`)** 는 Yeachan Heo가 만든 커뮤니티 플러그인(MIT). Anthropic 공식이 아니다. `/autopilot`, `/team 3:executor`, `/ralph`, `/deep-interview` 같은 명령으로 계획→실행→검증을 여러 에이전트에 나눠 돌린다. `/team`은 Claude Code의 실험 기능인 agent teams를 켜야 동작한다.
- **OMX(`Yeachan-Heo/oh-my-codex`)** 는 같은 작성자가 Codex CLI용으로 만든 쌍둥이. `npm install -g oh-my-codex`, `omx setup`.
- 둘 다 "설치하면 알아서 팀을 꾸린다"는 데모가 X에서 확산되며 스타가 급증했다. 2026-12-01자 소개 게시물은 OMC를 "19개 역할, `/team 3:executor`, `omc team 2:codex`"로 요약하며 4.1만 스타를 달았다.

### 2-2 규모 (2026-12-06 `gh api`)

| 저장소 | 스타 | 최근 푸시 | 성격 |
|---|---:|---|---|
| `Yeachan-Heo/oh-my-claudecode` | 41,223 | 2026-12-05 | OMC, Claude Code용 멀티 에이전트 오케스트레이션 |
| `Yeachan-Heo/oh-my-codex` | 33,908 | 2026-12-06 | OMX, Codex CLI용 |
| `obra/superpowers` | 333,453 | 2026-11-28 | 계획·TDD·리뷰 규율 스킬 |
| `garrytan/gstack` | 142,635 | 2026-12-06 | 기획·리뷰·QA·배포 역할 + 가드 |
| `mattpocock/skills` | 340,711 | 2026-12-05 | 조합형 엔지니어링 스킬 |

- 최신 릴리스: OMC `v5.8.10`(2026-12-01), OMX `v0.22.37`(2026-12-06).

### 2-3 여전히 먹히는 장점

- **멀티 AI 교차 검증**: `omc team 2:codex "..."`, `/ask codex`. Claude가 지휘하고 Codex·Gemini CLI를 워커로 붙인다. 실제로 tmux 창을 열어 Codex를 돌리고 끝나면 닫는다.
- **대규모 반복 작업**: `ultrawork`(여러 파일 동시 수정), `ralph`(테스트 통과까지 반복), `ralplan`(요구사항 사전 인터뷰).
- **역할 프리셋 19개**: analyst, architect, code-reviewer, debugger, designer, executor, planner, qa-tester, security-reviewer, test-engineer, verifier, writer 등.
- **OMX의 상태 관리**: 상태를 `.omx/` 파일로 남겨 Git·스크립트와 붙이기 쉽다. CI에서 이어 돌리기 좋다는 평.

### 2-4 비판·이탈이 많은 이유

**1) 고정 비용이 실측으로 드러났다 (실측)**

2026-10-15, OMC 5.7.4 / Claude Code 2.1.300을 로그인 없이 설치해 센 값이다.

| 항목 | 값 |
|---|---|
| 에이전트(agents) | 19개 |
| 스킬(명령 포함) | 69개 (스킬 폴더 48 + 명령 21) |
| Hooks | 11개 이벤트에 등록 |
| MCP 서버 | 1개 |
| 설치 용량 | 93MB, 7,676개 파일 |
| 대화당 고정 토큰 | 약 2,940개 (`claude plugin details` 추정) |

- 93MB 중 대부분은 컴파일된 프로그램(`dist` 50MB, `bridge` 9.9MB)이고, 스킬·에이전트 설명 파일은 합쳐 1.2MB 정도다.
- 스킬을 호출하면 그 위에 더 붙는다: `deep-interview` 약 1.24만, `configure-notifications` 약 9,000, `launch` 약 7,600, `autopilot` 약 4,400.
- 대조군: 같은 작성자가 잰 공식 플러그인 7종은 대화당 0~194토큰. OMC는 그중 최대치의 약 15배다.
- 해석: 2,940은 **대화를 열기만 해도** 붙는 값이다. 멀티 에이전트를 실제로 돌리면 에이전트마다 완전한 Claude 세션이라 훨씬 커진다. X에서 도는 "멀티 에이전트는 채팅 대비 약 15배 토큰"(Anthropic 언급을 인용한 게시물)과 같은 방향이다.

**2) 동작 구조 자체가 무겁다 (실측 + 코드 검토)**

- hooks가 프롬프트 제출, 도구 사용 전후, 도구 실패, 권한 요청, 서브에이전트 시작·종료, 대화 압축 전, 대화 시작·종료, 정지의 11개 지점에서 자기 node 코드를 돌린다. 거의 모든 동작이 그 코드를 지난다.
- 설치 프로그램에 Claude Code의 `.credentials.json`을 자기 설정 폴더로 미러링하는 코드가 있다(다른 설정 폴더로 Claude를 띄우기 위한 목적으로 보인다는 설명). 악의로 단정할 근거는 없지만, 자격증명을 다루는 서드파티라는 점은 알고 설치해야 한다.
- 로그인 없이 설치해 본 것이라 `/autopilot`·`/team`의 실제 속도·품질은 그 글에서도 측정하지 않았다.

**3) 순정 기능과 겹친다**

Agent Teams·Subagents·Skills·`claude -w`가 자리 잡으면서 "별도 레이어 없이 된다"는 쪽이 늘었다. OMC의 `/team`도 결국 Claude Code의 agent teams를 켜서 쓰는 구조다.

**4) 독립 벤치마크가 없다**

README의 "3~5배 빠름", "토큰 30~50% 절감"은 제작자 주장이다. 조건을 통제한 공개 비교는 찾지 못했다.

**5) 하네스 피로 (여론)**

2026-12-05 X의 풍자글이 정확히 이 지점을 찌른다. OMC → Superpowers → Spec Kit → Kiro를 갈아타며 `.kiro`·`.specify`·`openspec`이 다 남고, `CLAUDE.md`와 `AGENTS.md`가 서로 반대 규칙을 쓰고, worktree가 27개 쌓인다는 내용이다. 사실이라기보다 분위기의 표본이지만, 방향은 분명하다. 같은 날 다른 게시물도 "옛날 OMC 조합을 다시 쓰게 된다, 메타는 돈다"는 식이다.

**6) 작성자 본인이 더 가벼운 대안을 README에 걸었다**

OMC README 상단에 "OmC가 과하다고 느꼈다면 `gajae-code`를 보라"는 안내가 붙어 있다(더 빠르고 싸고 단순하다는 소개). 4.1만 스타 프로젝트의 첫 화면에 이런 문장이 있는 것 자체가 지금의 여론을 보여준다.

### 2-5 OMC와 OMX 중에 고른다면

- 같은 설계 사상이다. Claude 구독 중심이면 OMC, Codex 중심이면 OMX.
- OMX의 `--madmax`는 Codex의 `--dangerously-bypass-approvals-and-sandbox` 단축이다. 승인·샌드박스 가드를 없애므로 신뢰하는 저장소에서만, 그것도 `--worktree`와 함께 쓴다. README도 동시 실행 시 같은 디렉터리에서 돌리지 말라고 적는다.
- 설치(OMC): `/plugin marketplace add https://github.com/Yeachan-Heo/oh-my-claudecode` → `/plugin install oh-my-claudecode` → `/omc-setup`. 두 줄을 한 번에 붙여넣으면 실패하니 한 줄씩 넣는다. npm 경로는 `npm i -g oh-my-claude-sisyphus@latest`로, **패키지명이 저장소명과 다르다.**

### 2-6 대안: Superpowers, gstack

| | 무엇을 잡아주나 | 설치 | 비고 |
|---|---|---|---|
| **Superpowers** | 계획→테스트→리뷰 규율을 마크다운 스킬로 강제 | `/plugin install superpowers@claude-plugins-official` | Codex 플러그인 목록(`openai/plugins`)에도 `superpowers`가 있다. "처음 하나만 깐다면" 가장 많이 언급된다 |
| **gstack** | `/office-hours`, `/plan-ceo-review`, `/plan-eng-review`, `/review`, `/qa`, `/gstack-ship`, `/careful`, `/freeze`, `/unfreeze` 등 Core-10. 파괴적 명령 가드, PR에 검증 증거를 붙이는 흐름 | `/plugin marketplace add garrytan/gstack` → `/plugin install gstack@gstack` → `/gstack:gstack-setup` | Codex는 `./setup --host codex`. Bun 1.4.2+ 필요 |

- 해석: OMC는 "여러 에이전트를 굴리는 오케스트레이터", Superpowers는 "한 에이전트의 절차를 잡는 규율", gstack은 "릴리스 파이프라인 역할". 목적이 달라서 같이 깔면 규칙이 겹친다.

---

## 3. Claude Code 인기 스킬·플러그인

| 저장소 | 스타 | 한 줄 | 설치·주의 |
|---|---:|---|---|
| `anthropics/claude-plugins-official` | 49,253 | Anthropic 공식 플러그인 디렉터리 | `/plugin install {이름}@claude-plugins-official`, 탐색은 `/plugin > Discover` |
| `mattpocock/skills` | 340,711 | 요구사항을 캐묻는 `/grill-me`, 티켓 쪼개기, 듀얼 리뷰 | `claude plugin install mattpocock-skills@claude-plugins-official` |
| `obra/superpowers` | 333,453 | 계획·TDD·리뷰 규율 | `/plugin install superpowers@claude-plugins-official` |
| `pbakaus/impeccable` | 122,650 | UI의 AI 슬롭 감지·교정 | `npx impeccable install` |
| `thedotmack/claude-mem` | 121,902 | 세션 간 기억 | `npx claude-mem install`, 텔레메트리 기본 켜짐 |
| `mksglu/context-mode` | 34,879 | 툴 출력을 컨텍스트 밖으로 | 무료·로컬, 텔레메트리 없음(저장소 설명) |
| `jarrodwatts/claude-hud` | 29,348 | 컨텍스트·도구·에이전트·todo 상태줄 | 플러그인 |
| `EveryInc/compound-engineering-plugin` | 26,348 | 작업 후 학습 노트 축적 | Claude Code·Codex·Cursor 공식 |
| `anthropics/skills` | 204,868 | Agent Skills 공식 저장소 | 스킬 형식·예제의 기준점 |

- **공식 디렉터리(`claude-plugins-official`)**: 2026-12 현재 서드파티 제출 창구가 `claude.ai/directory/manage`로 옮겨가고, `.claude-plugin/marketplace.json`은 Anthropic 자체 플러그인만 남기는 방향으로 줄고 있다. README에 "설치 전에 플러그인을 신뢰하는지 확인하라, Anthropic은 포함된 MCP·파일을 통제하지 않는다"는 경고가 직접 적혀 있다. **공식 마켓 입점이 안전 검증을 뜻하지 않는다.**
- **`mattpocock/skills`**: 스킬을 조합해서 쓰는 쪽. 마켓 설치와 `skills.sh`(파일 복사) 두 경로가 있는데, **둘 다 하면 스킬이 두 벌**이 된다고 README가 경고한다.
- **`impeccable`**: 보라 그라데이션·똑같은 카드·Inter 기본값 같은 흔한 AI UI를 규칙으로 잡고 `polish`/`bolder`/`critique`/`audit`로 다듬는다. 디자인 훅이 UI 파일을 고칠 때마다 검사하고, 수동으로는 `npx impeccable detect src/`.
- **`claude-mem`**: 익명 사용 통계가 기본 켜짐(`npx claude-mem telemetry disable`), 클라우드 동기화는 opt-in, observer를 고르면 30일 무료 체험 뒤 결제수단을 요구한다. 업무 코드라면 `--provider`로 로컬/자체 키 경로를 쓰거나 CI·비대화형으로 설치해 계정 상호작용을 건너뛴다.
- **`context-mode`**: 툴 출력을 샌드박스 + SQLite FTS5로 빼서 컨텍스트에 들어가는 바이트를 줄인다. Codex·Gemini CLI·Copilot CLI 등도 지원한다고 저장소가 밝힌다.
- **`compound-engineering-plugin`**: 작업이 끝날 때마다 다음 작업을 위한 학습 노트를 남기는 흐름. 같은 이름의 플러그인이 Codex 마켓에도 있다.

---

## 4. OpenAI Codex CLI

### 4-1 `openai/skills`는 deprecated, `openai/plugins`가 새 예제 카탈로그

- `openai/skills`(29,341★)는 README 첫 줄에 **deprecated**라고 적혀 있다. 새 스킬·플러그인 예제는 `openai/plugins`를 보라고 안내한다. 다만 저장소는 살아 있고, 2026-12-06 트리 기준 **큐레이션 스킬 39개 + 시스템 스킬 5개**가 남아 있다.
- `openai/skills` 설치: `.system` 스킬은 최신 Codex에 기본 포함. 나머지는 Codex 안에서 `$skill-installer gh-fix-ci`처럼 이름으로, 실험 스킬은 폴더나 GitHub 디렉터리 URL로 설치한다. 설치 후 Codex를 재시작한다.
- `openai/plugins`(8,582★, 2026-03-04 생성): `plugins/<name>/`마다 `.codex-plugin/plugin.json`이 필수이고, 선택적으로 `skills/`, `.app.json`, `.mcp.json`, `agents/`, `commands/`, `hooks.json`을 갖는다. 마켓플레이스는 `.agents/plugins/marketplace.json`.
- 2026-12-06 트리 집계: **플러그인 폴더 62개, `SKILL.md` 511개.**

### 4-2 Codex에서 설치

- Codex CLI에서 `/plugins`를 입력해 플러그인 브라우저를 열고, 설정된 마켓플레이스에서 설치한 뒤 **새 세션**을 시작해야 번들 스킬·도구가 붙는다.
- ChatGPT 데스크톱 앱과 같은 범용 플러그인 디렉터리를 공유한다. IDE 확장은 플러그인을 지원하지 않는다(공식 문서).
- 마켓플레이스가 없는 저장소는 `codex plugin marketplace add <owner/repo>` → `codex plugin add <name>@<marketplace>` 형식으로 붙인다(예: `chrome-devtools-mcp`).

### 4-3 실무에서 많이 언급되는 것

- **플러그인**: `figma`(Code to Canvas·Code Connect·디자인 시스템), `notion`(기획·리서치·회의·지식 정리), `github`, `sentry`, `linear`, `slack`, `stripe`, `supabase`, `vercel`, `build-ios-apps`/`build-macos-apps`/`build-web-apps`, `plugin-eval`, `superpowers`.
- **큐레이션 스킬**: `gh-fix-ci`(실패한 GitHub Actions 분석·수정), `gh-address-comments`, `yeet`(커밋→PR 원샷), `playwright-interactive`, `migrate-to-codex`(Claude/Cursor 설정 이관), `sentry`, `figma-*` 7종, `notion-*` 4종, `security-*` 3종, `vercel-deploy`/`netlify-deploy`/`render-deploy`, `screenshot`.
- **커뮤니티 목록**:
  - `VoltAgent/awesome-agent-skills`(37,847★) — 1,000+ 스킬, Claude Code·Codex·Gemini CLI·Cursor 공용.
  - `composio-community/awesome-codex-skills`(17,524★) — SaaS 실무 연동 모음이지만 **최근 푸시가 2026-07-26**으로 갱신이 멈춰 있다.

---

## 5. 공용 신상 (Claude · Codex 겸용)

### `npx skills add <owner/repo>`

- skills.sh의 공용 설치 CLI. 저장소를 지정해 스킬을 에이전트에 장착한다. Claude Code·Codex 양쪽에서 같은 명령을 쓴다.
- 다만 저장소마다 공식 경로가 따로 있으므로 README를 먼저 본다. 예: `impeccable`은 `npx impeccable install`, `claude-mem`은 `npx claude-mem install`이 공식이다.

### ChromeDevTools/chrome-devtools-mcp — 61,095★

- 에이전트가 실제 크롬의 콘솔·네트워크·성능 트레이스를 보고 웹앱을 디버깅한다.
- 설치(MCP): 클라이언트 설정에 `npx -y chrome-devtools-mcp@latest`를 넣는다. 플러그인으로도 설치된다 — Claude Code는 `/plugin marketplace add ChromeDevTools/chrome-devtools-mcp` → `/plugin install chrome-devtools-mcp@chrome-devtools-plugins`, Codex는 `codex plugin marketplace add` → `codex plugin add`.
- 주의: 공식 지원은 Chrome과 Chrome for Testing뿐. 성능 도구가 트레이스 URL을 Google CrUX API로 보낼 수 있어 `--no-usage-statistics` 옵션이 있고, 60여 개 도구가 브라우저 내용을 모델에 넘긴다.

### NVIDIA/SkillEvaluator — 4,833★ (Apache-2.0)

- 스킬·플러그인의 품질, 보안, 중복, 하네스 호환, 실제 효과를 평가한다. **500+ 정적 규칙**은 LLM 키 없이 돌고, 3단계(정적 → 의미 중복 → Docker에서 스킬 유/무 비교)로 확장한다.
- 질문이 정확하다: "스킬을 많이 깔았는데 서로 겹치거나 컨텍스트에서 잘려 로드되지 않는 경우"를 잡는 용도.
- 설치: `pip install skillevaluator`(Python 3.12–3.14), 에이전트에 장착은 `npx skills add NVIDIA/SkillEvaluator`. CI 템플릿을 저장소에 붙이면 품질·보안 게이트로 쓸 수 있다. arXiv 논문(2608.20614)과 NVIDIA 문서가 함께 있다.

### vercel-labs/agent-desktop — 28,245★ (Apache-2.0)

- 데스크톱 앱을 **접근성 트리**로 읽어 조작한다. 스크린샷·좌표 추측 없이 요소마다 ref를 받고, 그 ref로 클릭·입력한 뒤 UI를 다시 읽어 확인한다. 모델은 안에 없고 루프는 에이전트가 돈다.
- 설치: `npm install -g agent-desktop` → `agent-desktop status` → macOS는 `agent-desktop permissions --guide`로 손쉬운 접근 권한을 부여. `agent-desktop mcp`로 MCP 도구로도 쓴다. 공식 스킬은 `npx skills add <repo> --skill agent-desktop`.
- 주의: 스냅샷·클립보드·스크린샷에 사적인 데스크톱 내용이 담길 수 있다(README가 직접 경고). 에이전트가 실제 앱을 조작하므로 업무 기기에서는 권한·정책을 먼저 확인한다.

---

## 6. 처음 붙여볼 때의 순서

1. **순정으로 시작한다.** `claude plugin details`로 지금 상태와 고정 토큰을 먼저 본다.
2. **Claude Code**: Superpowers나 mattpocock 중 **하나만**. 둘 다 깔면 절차 규칙이 겹친다. 프론트엔드 작업이 있으면 `impeccable`, 웹 디버깅이면 `chrome-devtools-mcp`.
3. **Codex**: 공식 `openai/plugins`에서 필요한 것만(`gh-fix-ci`, `github`, `sentry` 등). 스킬은 `$skill-installer`.
4. **프로젝트 범위로 설치한다.** 마켓플레이스 추가 후 프로젝트 설정에 넣고, 전역은 마지막에. OMC도 프로젝트 단위로 잠깐.
5. **설치 전후로 잰다.** `claude plugin details`의 고정 토큰과 실제 사용량을 비교한다. 스킬이 많다고 결과가 좋아지지 않는다.
6. **OMC/OMX는 이득이 큰 작업에만.** 큰 리팩터링, 여러 모델 교차 검증, 오래 도는 반복 작업. 한 줄 수정에는 손으로 하는 편이 빠르다.

---

## 7. 레퍼런스

### 공식(1차)

- OMC — https://github.com/Yeachan-Heo/oh-my-claudecode
- OMX — https://github.com/Yeachan-Heo/oh-my-codex
- Superpowers — https://github.com/obra/superpowers
- gstack — https://github.com/garrytan/gstack
- mattpocock/skills — https://github.com/mattpocock/skills
- impeccable — https://github.com/pbakaus/impeccable
- claude-mem — https://github.com/thedotmack/claude-mem
- context-mode — https://github.com/mksglu/context-mode
- claude-hud — https://github.com/jarrodwatts/claude-hud
- compound-engineering-plugin — https://github.com/EveryInc/compound-engineering-plugin
- Anthropic 공식 플러그인 디렉터리 — https://github.com/anthropics/claude-plugins-official
- Anthropic Agent Skills — https://github.com/anthropics/skills
- OpenAI Plugins — https://github.com/openai/plugins
- OpenAI Skills(deprecated) — https://github.com/openai/skills
- Codex 플러그인 문서 — https://developers.openai.com/codex/plugins
- Chrome DevTools MCP — https://github.com/ChromeDevTools/chrome-devtools-mcp
- NVIDIA SkillEvaluator — https://github.com/NVIDIA/SkillEvaluator
- Vercel agent-desktop — https://github.com/vercel-labs/agent-desktop
- Agent Skills 표준 — https://agentskills.io

### 실측·리뷰

- OMC를 설치해 19 agents·69 skills·11 hooks·93MB·2,940토큰을 잰 글 (2026-10-15, OMC 5.7.4 / Claude Code 2.1.300) — https://yuntech.idv.tw/claude-code/oh-my-claudecode/
- OMC 약 2개월 사용 후기 — https://sirdeath.github.io/posts/omc-6months-user-review/
- OMC 총정리(장점·주의사항, 한국어) — https://duckssi.tistory.com/96

### X·커뮤니티

- @ayasuda_jp, 2026-12-05 — 하네스 갈아타기 풍자(kiro·specify·openspec, CLAUDE.md vs AGENTS.md, worktree 27개) https://x.com/ayasuda_jp/status/2129148048647532707
- @stewy0x, 2026-11-22 — 멀티 에이전트 팀 구성 저장소 7선, "Anthropic은 멀티 에이전트가 채팅 대비 약 15배 토큰을 쓴다고 한다" https://x.com/stewy0x/status/2124422786227597786
- @shaojiu1212, 2026-12-01 — OMC 사용법(19개 역할, `/team 3:executor`, `omc team 2:codex`, npm 패키지명 `oh-my-claude-sisyphus`) https://x.com/shaojiu1212/status/2127864365428748533
- @Sn_Kinos, 2026-12-04 — "옛날 OMC 조합을 다시 쓰게 된다, 메타는 돈다" https://x.com/Sn_Kinos/status/2128749958329475265
- @danikkk_wqs, 2026-11-20 — Claude Code 상위 저장소 10선(스타 수는 게시물 시점 값) https://x.com/danikkk_wqs/status/2123877089971425337
- @TiagerBao, 2026-12-06 — SkillEvaluator 소개(500+ 규칙, `pip install skillevaluator`, `npx skills add`) https://x.com/TiagerBao/status/2129474630410735725
- @Maxdkhye, 2026-12-06 — agent-desktop 소개(접근성 트리, 61개 명령, `npm install -g agent-desktop`) https://x.com/Maxdkhye/status/2129475381795393651
- Awesome Claude(서드파티 랭킹, 2026-12-03 갱신) — https://awesomeclaude.ai/claude-code-plugins
- DejaViewed 스킬·플러그인 테스트 정리 — https://dejaviewed.dev/best/claude-code-skills-and-plugins

---

## 8. 확인하지 못했거나 조심할 것

- **OMC 실측값은 시점이 있다.** 2,940토큰·93MB·69스킬은 2026-10-15, OMC 5.7.4, Claude Code 2.1.300 기준이다. 현재 OMC는 v5.8.10(2026-12-01)이라 숫자가 달라졌을 수 있다. 다만 "고정 비용이 크다"는 방향은 여러 후기가 같다.
- **제작자 성능 주장은 검증되지 않았다.** "3~5배 빠름", "토큰 30~50% 절감"은 README 주장이고, 순정 대비 조건을 통제한 공개 비교는 찾지 못했다.
- **"멀티 에이전트 = 15배 토큰"** 은 Anthropic 발언을 인용한 X 게시물 기준이다. Anthropic 원문 링크는 확인하지 못했다.
- **스타 수는 2026-12-06 하루 값이다.** 몇 분 사이에도 바뀐다(agent-desktop 28,244 → 28,245). 순위를 매기는 용도로는 쓰지 않는다.
- **`openai/plugins`의 511개는 트리 집계다.** 카탈로그가 계속 바뀌고, 플러그인 폴더 62개에는 예제성 항목도 섞여 있다.
- **공식 마켓플레이스 입점 ≠ 안전.** Anthropic도 README에서 "포함된 MCP 서버·파일을 통제하지 않는다"고 명시한다. 플러그인은 내 계정 권한으로 돈다.
- **claude-mem의 비용 구조**: 익명 텔레메트리 기본 켜짐, observer 선택 시 30일 체험 후 결제수단 요구. 회사 코드에서는 설치 전에 확인한다.
- **agent-desktop은 권한이 넓다.** macOS 접근성 권한이 필요하고, 스냅샷에 데스크톱 내용이 담긴다. 업무 기기에서는 보안 정책을 먼저 본다.
- **OMC가 `.credentials.json`을 미러링한다**는 것은 한 실측 글의 코드 검토 결과다. 로그인 없이 설치한 환경이라 실제 동작으로 확인된 것은 아니다.
- **`composio-community/awesome-codex-skills`는 2026-07-26 이후 갱신이 없다.** 목록의 신선도를 따로 봐야 한다.
- **표본 한계**: X 검색은 최근 몇 주 위주로 잡힌다. 스타 수가 큰 저장소가 실제 사용률이 크다는 뜻은 아니고, 이 글은 게시물 빈도·공식 문서·스타 규모를 대조한 판단이다.
