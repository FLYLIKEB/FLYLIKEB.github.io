---
image: "https://flylikeb.github.io/archive/assets/covers/agent-workflows.webp"
title: "요금은 세션에서 배워 깎고 · 3D는 95개 규칙으로 짓고 · 채널은 유지율 숫자로 읽는 세 가지 — TokenEconomizer · blender-skills · youtube-agent-skill (2026-12-15)"
archive_category: agent-workflows
date: 2026-12-15
summary: "세션을 거듭할수록 저장소에 맞는 규칙을 스스로 배워 코딩 에이전트 요금을 깎는 Microsoft Research·UC Berkeley의 플러그인 TokenEconomizer(MIT, 스타 9,152, arXiv 논문 기준 평균 비용 -18.4~-30.9%·30개 조합 전부 절감, v0.1.0 — 마지막 커밋 12-01), 블렌더 안에서 95개 규칙으로 에셋을 짓게 하는 스킬 팩 blender-skills(MIT, 스타 7,792, 오늘 TS 트렌딩 +317, v1.3.0·레퍼런스 175 — 다만 BlenderMCP 브리지가 필수이고 기본 MCP 설정이 윈도 전용), 유튜브 스튜디오 유지율 CSV와 자막을 숫자로 읽어 고칠 곳 하나를 남기는 Claude 스킬 11종 youtube-agent-skill(MIT, 스타 10,078·포크 2,679, 오늘 Python 트렌딩 +179 — 9월 16일 커밋 하나 이후 업데이트 없음, 훅·제목 휴리스틱은 영어 기준) — 2026-12-15 08:2x KST에 저장소·라이선스·스타·릴리스·설치·주의점을 직접 확인했다."
tags: ["TokenEconomizer", "microsoft", "UC Berkeley", "토큰 비용", "코딩 에이전트", "Claude Code", "Codex", "Copilot CLI", "micro-skills", "tool pruning", "loop guard", "플러그인", "MIT", "blender-skills", "arjun988", "Blender", "BlenderMCP", "3D 에셋", "게임 에셋", "UE5", "Unity", "Godot", "에이전트 스킬", "youtube-agent-skill", "Jakeschincariol", "유튜브", "유지율", "쇼츠", "훅", "썸네일", "편집 결정 리스트", "EDL"]
---

# 요금은 세션에서 배워 깎고 · 3D는 95개 규칙으로 짓고 · 채널은 유지율 숫자로 읽는 세 가지 — TokenEconomizer · blender-skills · youtube-agent-skill (2026-12-15)

- **무엇을 정리했나**: 2026-12-13~12-15 사이 GitHub 트렌딩에 올라온 것 중, (1) **같은 저장소에서 일할수록 에이전트 요금이 줄어드는 쪽**(TokenEconomizer), (2) **블렌더 안에서 3D 에셋을 규칙대로 짓게 하는 쪽**(blender-skills), (3) **유튜브 채널을 숫자로 읽고 한 곳만 고치게 하는 쪽**(youtube-agent-skill) — 서로 자리가 겹치지 않는 세 방향에서 골랐다.
- **확인 시각**: 2026-12-15 08:18~08:35 (KST). 스타·포크·열린 이슈·라이선스·생성일·최근 푸시·릴리스·지원 버전은 모두 이 시각 `gh api`로 직접 읽은 값이고, 트렌딩 수치는 같은 시각 `github.com/trending`의 **오늘(전체·TypeScript·Rust·Python·Go)** 목록에서 읽었다. TokenEconomizer의 실험 수치는 arXiv 원문(2610.22732v1, 2026-10-15)과 README, blender-skills의 구조·설치 문제는 저장소 파일(`version.json`·`CHANGELOG.md`·`.mcp.json`·`QUICKSTART.md`·`docs/BLENDER_MCP_SETUP.md`)과 제3자 실사용기, youtube-agent-skill의 동작은 저장소의 `SKILL.md`·파이썬 도구 소스를 직접 읽어 확인했다.
- **표기**: **저장소 주장**은 README·논문·문서에 적힌 값, **제3자**는 다른 사람이 써 보고 남긴 글, **직접 확인**은 이 글에서 API·저장소 파일·원문으로 확인한 값이다. 셋을 섞지 않았다.
- **X 검색은 이번 실행에서 못 썼다**: 이 글을 쓰는 데 쓰는 X 검색 도구가 제공자 쪽 사정으로 **HTTP 403(크레딧 소진·지출 한도)** 을 돌려줬다. 그래서 X 게시물 인용은 **저장소가 직접 링크한 글**과 **제3자 글이 인용한 것**만 실었고, "X에서 화제"라는 판단은 하지 않았다. 이 글의 '오늘 뜬 것' 근거는 **GitHub 트렌딩 목록과 저장소 활동**이다.
- **중복 제외**: 오늘도 목록에 올라와 있지만 이미 정리한 것은 뺐다 — **hyperframes**(오늘 전체 1위 +1,923, 12-13·12-14에 두 번 보류), **Context Mode**(12-10 글, +1,524), **openai/skills**(12-06 글 카탈로그, +185), **llmfit**(12-14 글, +553), **shannon**(12-13 글에서 뺀 것, +672), **hermes-agent**(+676), **paperclip**(+352), **worldmonitor**(+852), **OpenBot**(+70), **ARTEX**(12-13 글, Go 3위 +1,296), **gpui**(+310). 함께 떠 있던 **libredesk**(Go 1위 +773)·**agent-device**(+13)·**deja-vu**(+43)·**hivedock**·**mygo**(+109)·**OmniVoice**(+229)·**givemotion**은 확인은 했지만 이번 셋과 자리가 겹치거나 성격이 달라 뺐고, 이유는 6절에 적었다.
- **성격**: 순위나 통계가 아니다. 48시간 안에 확인된 것 중 성격이 겹치지 않는 셋을 골라, "무엇을 대체하고, 어떻게 깔고, 어디서 깨지는지"만 적었다.

---

## 1. 한 줄 결론

- 셋은 서로 다른 자리에 놓인다. **TokenEconomizer는 요금이 새는 자리**(같은 저장소에서 반복되는 재학습·안 쓰는 도구·실패 루프를 세션 기록에서 걷어냄), **blender-skills는 에셋을 짓는 자리**(블렌더 안에서 명명·삼각형 예산·익스포트 규칙을 강제), **youtube-agent-skill은 결과를 재는 자리**(유지율 CSV·자막 타임코드로 어디서 새는지 계산)다.
- **셋 다 MIT**다. 이번 셋은 라이선스로 갈리지 않는다 — 대신 **무엇을 설치해야 돌아가는지**로 갈린다. TokenEconomizer는 에이전트 플러그인 하나, youtube-agent-skill은 파이썬 표준 라이브러리만, blender-skills는 **블렌더 + BlenderMCP 브리지**가 먼저 있어야 한다.
- **값을 치르는 자리**가 다르다. TokenEconomizer는 **내 플랜의 모델 호출**(기본값에서는 루프 판정만)과 `~/.tokeneconomizer` 상태, blender-skills는 **블렌더 세션과 MCP가 실행하는 임의 파이썬**, youtube-agent-skill은 **유튜브 스튜디오에서 손으로 내려받은 CSV·자막 파일**이다.
- **"오늘 뜬 것"의 근거**. TokenEconomizer는 **오늘 Python 트렌딩 +93**(12-13 제3자 글에서도 재조명), blender-skills는 **오늘 TypeScript 트렌딩 +317**, youtube-agent-skill은 **오늘 Python 트렌딩 +179**다. 셋 다 12-14 이전에 만들어졌고 오늘 목록에 다시 올라온 쪽이라, "새로 나온 것"이 아니라 **"오늘 다시 당겨진 것"**으로 읽어야 한다.
- **유지보수 온도가 정반대**다. TokenEconomizer는 12-01 마지막 커밋·릴리스 1개(v0.1.0), blender-skills는 12-10 푸시지만 내용 변경은 7월 이후·이슈 7~9건 방치, youtube-agent-skill은 **9월 16일 커밋 하나가 전부**에 열린 이슈 170건이다. 셋 다 "지금 상태를 그대로 받아 쓴다"는 전제로 봐야 한다.
- **셋 중 "지금 10분 안에 켜 볼 수 있는 것"은 youtube-agent-skill**이다. 파이썬 파일 하나 돌리면 끝이고 의존성이 없다. TokenEconomizer는 에이전트에 플러그인을 물리고 훅을 신뢰해야 하며, blender-skills는 블렌더·uv·애드온을 먼저 세팅해야 첫 오브젝트가 나온다.

| | TokenEconomizer | blender-skills | youtube-agent-skill |
|---|---|---|---|
| 하는 일 | 세션 기록에서 저장소별 규칙·도구·루프를 학습해 코딩 에이전트 비용을 깎음 | 블렌더에서 3D 에셋을 짓는 95개 스킬(명명·예산·검증·익스포트) | 유튜브 기획·대본·제목/썸네일·편집목록·유지율·쇼츠·챕터를 11개 스킬로 |
| 형태 | 에이전트 플러그인(Claude Code·Codex·Copilot CLI·Pi + 실험 6종) | 스킬 팩(마크다운 269개) + BlenderMCP 브리지 | Claude 스킬 11개 + 파이썬 도구 6개 |
| 스타 (12-15 08:24) | 9,152 | 7,792 | 10,078 |
| 라이선스 | **MIT** | **MIT** | **MIT** |
| 저장소 생성 | 2026-10-13 | 2026-07-05 | 2026-09-16 |
| 최근 푸시 (UTC) | 2026-12-01 06:30 | 2026-12-10 16:47 | **2026-09-16 13:32** |
| 최신 릴리스 | `v0.1.0` (10-26) | 없음(버전 파일 1.3.0, 7-10) | 없음(커밋 1개) |
| 오늘 트렌딩 | Python **+93** | TypeScript **+317** | Python **+179** |
| 요구 사항 | 에이전트 + Python 3.10+ (내 플랜의 모델 호출) | Blender 3.0+ · Python 3.10+ · uv · BlenderMCP 애드온 | Python 3 (표준 라이브러리만) |
| 한 줄 위험 | 같은 저장소를 반복해서 열어야 이득, 사실이 낡아도 스스로 재확인 안 함 | 브리지가 임의 파이썬 실행, 기본 MCP 설정이 윈도 전용 | 3개월째 커밋 없음, 훅·제목 휴리스틱이 영어 기준 |

---

## 2. TokenEconomizer — 같은 저장소에서 일할수록 에이전트 요금이 줄어드는 플러그인

**저장소**: https://github.com/microsoft/TokenEconomizer · **논문**: https://arxiv.org/abs/2610.22732 · **프로젝트 페이지**: https://tokeneconomizer.github.io

### 2-1 무엇인가

- **코딩 에이전트 옆에 붙는 외부 컨트롤러**다. 모델·가중치·에이전트 루프 코드를 건드리지 않고, 에이전트가 이미 노출한 **프롬프트·도구 설정**만으로 비용을 줄인다(논문 초록). Microsoft Research·UC Berkeley·Microsoft Security 소속 저자 11명이 쓴 논문이 함께 있고, 저장소는 그 구현체다.
- **전제가 하나 있다: "같은 저장소에서 반복해서 일한다"**. 논문은 단발 과제가 아니라 **한 저장소에서 이어지는 과제 열(sequence)** 을 최적화 대상으로 잡는다. 실제 개발은 같은 코드베이스를 계속 고치는 일이니, 그때 되풀이되는 낭비 세 가지를 걷어낸다는 발상이다 — ① 저장소 사용법을 매번 다시 배우기 ② 한 번도 안 쓰는 도구 정의를 매 요청마다 싣기 ③ 같은 실패를 반복하는 루프.
- **그 셋을 각각 하나의 장치로 만든 것이 전부**다.
  - **micro-skills** — "여기서 테스트는 `python -m pytest`로 돌린다", "이 환경변수가 필요하다", "생성 파일은 여기 쌓인다" 같은 **한 줄짜리 사실**을 세션 로그에서 캐낸다. 세 세션이 확인한 사실만 다음 세션 시작에 넣고, 뒤 세션이 반박하면 버린다. **기본값은 꺼짐**(사실 제안용 모델 호출이 붙기 때문).
  - **tool pruning** — 한 번도 안 쓴 도구를 에이전트 자신의 deny 설정으로 빼서 도구 설명이 매 요청을 채우지 않게 한다. 기본값은 **켜짐**. 기준은 "10개 프롬프트 이상, 최소 2개 세션에 걸쳐 안 씀" 또는 "길이와 무관하게 5개 세션". 도구를 도로 넣는 명령(`toolprune restore`)이 있고, deny 목록은 저장소 세션이 **60분 이상 놀고 있을 때** 쓴다(대화를 이어받을 때 프롬프트 캐시를 다시 쓰지 않게 하려는 것).
  - **failure-loop intervention(loop guard)** — 한 턴이 같은 실패를 반복하면 작은 판정 모델이 "막혔는지"를 보고, **0.7 이상 확신**하면 짧은 방향 전환 한 줄을 넣는다. 턴당 최대 1회, 그 뒤에도 막혀 있으면 **멈추지 않고 사람에게 알려 주기만** 한다. 기본값은 **켜짐**.
- **비용을 세는 방식이 이 도구의 성격을 보여 준다.** 대화 이력은 대부분 캐시 재읽기로 청구되므로 **캐시 가격까지 반영해** 계산하고, **플러그인이 자기 판정에 쓴 호출까지 포함**해서 보고한다. "플러그인 켰더니 요금이 늘었다"를 숨기지 않으려는 구조다.

### 2-2 규모·상태 (직접 확인)

| 항목 | 값 |
|---|---|
| 스타 / 포크 / 열린 이슈 | 9,152 / 668 / 58 |
| 라이선스 | **MIT** |
| 주 언어 | Python (3.10+) |
| 저장소 생성 | 2026-10-13 04:16 UTC |
| 최근 푸시 | 2026-12-01 06:30 UTC |
| 최신 릴리스 | **`v0.1.0`** (2026-10-26) — 이후 릴리스 없음 |
| 논문 | arXiv **2610.22732v1** (2026-10-15, CC BY 4.0) |
| 오늘 트렌딩 | Python **+93** |

- **릴리스는 하나인데 커밋은 활발했다.** 12-01까지 마이크로스킬 폼 순서·판정 모델 판별 같은 수정 PR이 계속 들어왔고, 그 뒤로는 조용하다. **버전은 아직 0.1.0**이니 "정식"으로 읽지 않는 게 맞다.
- **논문이 있는 도구라 수치를 그대로 인용할 수 있다**는 점이 이 저장소의 가장 큰 차이다. 아래 결과는 전부 논문·README가 밝힌 값이고, 이 글에서 직접 재현한 것은 아니다.

### 2-3 실제로 얼마나 줄어드나 (논문·README)

| 설정 | 평균 비용 | Pass@1 (플러그인 / 기본) |
|---|---|---|
| Claude Code + Sonnet 5 | **-23.6%** | 76.0 / 74.7 |
| Claude Code + Opus 4.8 | **-30.9%** | **73.0 / 74.0** |
| Codex + GPT-5.6 Terra | -24.7% | 74.7 / 73.8 |
| Codex + GPT-5.6 Sol | -26.1% | 81.7 / 80.1 |
| Copilot CLI + Sonnet 5 | -18.4% | 77.6 / 75.0 |

- 무대는 **SWE-Bench 277개 과제 · 저장소 6개**(scikit-learn·sympy·django·sphinx·matplotlib·xarray)이고, 각 저장소는 **아무것도 배우지 않은 상태에서 시작**해 과제를 순서대로 돌린다. 비용에는 플러그인 자신의 호출이 포함된다.
- **30개 저장소×조합 셀 전부에서 기본보다 쌌다**(제3자 정리 기준 -5.2% ~ -40.1%). 반대로 **성공률은 5개 중 4개에서 올랐고, Opus 4.8에서만 1.0포인트 내렸다.** "싸지면 조금 느슨해질 수 있다"는 트레이드오프가 수치로 남아 있다.
- **처음 여는 저장소에서는 이득이 줄어든다.** Web-Bench(이어지는 웹 개발)에서 -16.0~-21.2%, 보안 감사 벤치마크(과제마다 새 저장소)에서 -6.4~-19.6%다. 이 도구는 **이력에서 버는** 구조라, 한 달에 한 번 여는 저장소에서는 거의 아무 일도 하지 않는다.

### 2-4 설치

```bash
# Claude Code — 클론한 폴더를 그대로 둔 채로 설치한다(플러그인이 그 자리에서 돈다)
git clone https://github.com/microsoft/TokenEconomizer.git
claude plugin marketplace add "$PWD/TokenEconomizer"
claude plugin install tokeneconomizer@tokeneconomizer

# 첫 세션에서 폴더를 신뢰하고, 상태 확인
#   /tokeneconomizer:status
# 기기마다 한 번, 그리고 Claude Code 업데이트 뒤에
#   /tokeneconomizer:toolprune refresh-catalog

# Codex
codex plugin marketplace add "$PWD/TokenEconomizer"
codex plugin add tokeneconomizer@tokeneconomizer
#   시작 시 폴더 신뢰 → "Hooks need review"에서 Trust all → /exit 후 재시작 → $tokeneconomizer:status

# Copilot CLI
copilot plugin marketplace add "$PWD/TokenEconomizer"
copilot plugin install tokeneconomizer@tokeneconomizer

# Pi
pi install git:github.com/microsoft/TokenEconomizer
```

- **지원 버전이 촘촘히 적혀 있다** — Claude Code **2.1.300~2.1.329**, Codex **0.153.1~0.171.0**, Copilot CLI **1.0.83~1.0.114**, Pi **1.2.0~1.5.2**. 그 밖에 Cursor Agent·Grok Build·opencode·Hermes Agent·Antigravity CLI·Factory Droid는 **실험적**이고, 도구 정리(tool pruning)가 아예 안 되는 곳도 있다.
- **업데이트는 `git pull`**이다(마켓플레이스 자동 갱신이 아니라 클론이 원본).

### 2-5 왜 쓸 만한가

- **요금이 새는 자리를 감이 아니라 기록으로 잡는다.** "왜 이 저장소에서만 비싼가"를 사람이 추적하기는 어렵다. 이 플러그인은 세션 로그에서 **반복되는 사실·안 쓰는 도구·막힌 턴**을 뽑아내고, 그 판단 근거를 `status`·`microskills`·`toolprune` 명령으로 보여 준다. 켜 두고 잊는 종류가 아니라 **한 달 뒤에 숫자로 검사하는** 종류다.
- **다른 비용 도구와 방향이 다르다.** 12-10에 정리한 **Context Mode**는 도구 출력을 컨텍스트 밖(SQLite)으로 빼서 **바이트를 줄이는** 쪽이고, 12-12의 **Ponytail**은 애초에 **코드를 덜 쓰게** 하는 쪽이다. TokenEconomizer는 그 둘과 달리 **"같은 저장소에서 배운 것"을 자산으로 쌓고, 청구서 기준으로 성과를 보고한다.** 셋을 같이 켜면 겹칠 수 있으니, 하나씩 켜고 `status`의 저장소별 비용을 비교하는 편이 낫다.
- **실패 루프를 사람이 개입하지 않고 끊는다.** 같은 오류를 세 번 반복하는 턴은 시간만 쓰는 경우가 많은데, 여기서는 판정 모델이 한 번 방향을 틀어 주고, 그래도 막히면 **멈추지 않고 알려 준다**. 자동화에 넣어도 턴이 사라지지 않는 설계다.
- **학습 내용이 로컬에 남는다.** 상태는 `~/.tokeneconomizer`에, 도구 deny 목록은 `.git/info/exclude`에 들어가 커밋에 섞이지 않는다(README). 에이전트별·저장소별로 따로 배우므로, Claude Code에서 배운 것이 Codex로 넘어가지는 않는다.

### 2-6 주의점

- **버전 0.1.0이고, 마지막 커밋이 12-01이다.** 이슈는 58건 열려 있다. 회사 저장소에 붙일 거라면 **작은 저장소에서 먼저** `status`로 이득을 확인하고 넓히는 순서가 맞다.
- **에이전트 훅을 신뢰해야 한다.** 설치 과정에서 "폴더를 신뢰", Codex에서는 "Hooks need review → Trust all"을 직접 눌러야 한다. 훅은 세션 시작·도구 호출마다 도는 코드이므로, **무엇이 실행되는지 보고** 넘기는 게 맞다.
- **플러그인의 판정도 내 플랜으로 청구된다.** 기본값에서는 루프 판정만 모델을 부르고, 그 호출은 `claude -p`·`codex exec`처럼 **내 로그인·플랜을 그대로 쓴다**. README는 판정 모델이 보는 것을 "마지막 24개 행동(도구 이름·90자로 자른 명령·수정한 파일 이름·오류 시그니처)"이라고 적고, 파일 내용과 프롬프트는 보내지 않는다고 밝힌다. **저장소 주장**이므로 민감한 코드가 있는 환경에서는 직접 확인하는 편이 낫다.
- **사실이 낡아도 스스로 다시 확인하지 않는다.** micro-skills의 사실은 **뒤 세션이 반박할 때만** 버려진다. 빌드 명령이 바뀌었는데 아무도 그 사실과 부딪히지 않으면 조용히 남는다(제3자 리뷰도 같은 점을 지적했다). 켠다면 `microskills`로 주입되는 사실을 가끔 눈으로 보는 게 안전하다.
- **성공률이 조금 내려간 조합이 있다.** Opus 4.8에서 -1.0포인트. 평균만 보고 "공짜 절감"으로 읽으면 안 된다.
- **"요금 절감"은 구독제에서 체감이 다르다.** 정액 플랜이면 청구서가 아니라 **사용 한도·속도 제한**에서 이득이 나타난다. API 종량제로 쓰는 저장소에서 숫자가 바로 보인다.
- **같은 저장소를 반복하지 않으면 의미가 없다.** 이 도구의 존재 이유가 "이력"이므로, 새 저장소만 옮겨 다니는 기간에는 꺼 두는 편이 낫다.

---

## 3. blender-skills — 블렌더를 "메뉴 설명"이 아니라 "규칙"으로 가르치는 스킬 팩

**저장소**: https://github.com/arjun988/blender-skills · **사이트**: https://blender-skills.vercel.app · **브리지**: https://github.com/ahujasid/blender-mcp

### 3-1 무엇인가

- **블렌더 작업을 95개 스킬로 쪼갠 스킬 팩**이다. Cursor·Claude Code·Kiro·Codex에서 같은 팩을 쓰고, 실행은 **BlenderMCP 애드온**을 통해 **켜져 있는 블렌더 세션 안에서** 일어난다. README의 표현대로 "튜토리얼이 아니라 프로덕션 파이프라인"이다.
- **핵심은 `blender-director` 하나**다. 요청을 받아 장르·스타일·분야 스킬을 골라 **작업 브리프를 먼저 쓰고**, 분석 → 계획 → 브리프 → 위임 → 실행 → 검증 → 인도 순서로 나눈다. 예: "게임용 SF 소총 3,000삼각형, PBR" → `hard-surface` → `uv-workflow` → `materials` → `asset-optimization` → `export-pipeline`.
- **규칙이 문서로 박혀 있다.** 이름 규칙(`SM_`·`MAT_`·`COL_`), 자산 종류별 삼각형 예산, 실척 스케일, 트랜스폼 적용, 익스포트 전 검증 체크리스트. 에이전트가 `Cube.001` 같은 이름을 만들지 않게 하는 게 이 팩의 실제 효용이다.
- **분야가 넓다.** 모델링(prop·vehicle·vegetation·character·creature), 제작(sculpting·retopology·UV·materials·texture·hair·cloth·lookdev), 테크니컬(geometry nodes·lighting·카메라·렌더·합성·애니메이션·리깅·VFX·물리), 파이프라인(LOD·충돌 프록시·씬 조립·`unity-export`·`unreal-export`·`godot-export`·QA·archviz), 스타일(로우폴리·PSX 호러·아니메·복셀·이소메트릭·픽셀아트·만화·수채·스톱모션 등 15종 이상), 호러 팩 8종, 세계관·무드·게임 장르 디렉션까지.
- **스킬 수가 최근에 두 배가 됐다.** `CHANGELOG.md`에 1.3.0(2026-07-10)에서 **46 → 94개**, 레퍼런스 **40 → 175개**로 늘렸다고 적혀 있고, `version.json`도 `skills: 95`(디렉터 포함) · `references: 175`다.

### 3-2 규모·상태 (직접 확인)

| 항목 | 값 |
|---|---|
| 스타 / 포크 / 열린 이슈 | 7,792 / 667 / **9** |
| 라이선스 | **MIT** |
| 주 언어 | TypeScript(사이트·도구), 실체는 마크다운 |
| 저장소 생성 | 2026-07-05 08:36 UTC |
| 최근 푸시 | 2026-12-10 16:47 UTC |
| 버전 | `version.json` **1.3.0** (2026-07-10) |
| 구성 | 스킬 95 · 레퍼런스 175 (README·`version.json`) |
| 오늘 트렌딩 | TypeScript **+317** |

- **별은 많은데 이슈가 적다**(9건). 좋게 읽으면 "쓰는 사람이 별로 안 부딪힌다", 나쁘게 읽으면 **"실제로 굴려 본 사람이 적다"**다. 제3자 실사용기는 후자에 가깝다 — 결과 이미지나 벤치마크가 저장소·사이트에 없고, "설치 전후 비교가 있냐"는 이슈에 답이 없다.
- **내용 변경이 7월에 멈춰 있다.** 최근 푸시(12-10)는 README에 별 그래프를 넣은 정도라는 관측이 있고(제3자), 커밋 수도 16개 수준이다. 별이 붙은 속도에 비해 **코드·문서가 함께 늘지 않은** 저장소다.

### 3-3 무엇이 되나

| 단계 | 하는 일 |
|---|---|
| 1 | `blender-director`가 요청을 분석해 장르·스타일·분야 스킬을 고르고 **생산 브리프**를 씀 |
| 2 | 브리프에 따라 모델링 → UV → 재질 → 최적화 순서로 작업을 나눔 |
| 3 | BlenderMCP를 통해 **켜져 있는 블렌더에** 오브젝트·재질·카메라·시뮬레이션을 직접 만듦 |
| 4 | `qa-review`·`asset-optimization`이 예산·명명·스케일을 검사 |
| 5 | `unity-export`·`unreal-export`·`godot-export`로 엔진에 넘길 형태로 내보냄 |

- **참조 이미지 매칭**을 전제로 한 사용법이 README에 예시로 들어 있다("내 스케치가 여기 있다", "이 사진 분위기로"). 말로만 그리는 것보다 결과가 덜 흔들린다는 뜻이다.
- **웹(three.js) 쪽 익스포트 이름은 따로 없다.** Unity·Unreal·Godot만 명시돼 있으니, 브라우저 게임으로 가져가려면 `export-pipeline`이 실제로 무엇을 내는지 먼저 확인해야 한다(제3자 지적).

### 3-4 설치

```bash
# 1) 스킬 설치 — Claude Code 플러그인(마켓플레이스 등록은 심사 중)
/plugin marketplace add arjun988/blender-skills
/plugin install blender-skills@arjun988
# 또는 프로젝트에 복사
git clone https://github.com/arjun988/blender-skills.git
cp -r blender-skills/.claude/skills /path/to/project/.claude/skills/

# 2) 브리지 — uv + BlenderMCP 애드온
#    addon.py 내려받아 Blender > Edit > Preferences > Add-ons > Install → "Interface: Blender MCP" 켜기
#    블렌더 3D 뷰에서 N → BlenderMCP 탭 → Connect to Claude (localhost:9876)

# 3) 맥에서는 저장소의 .mcp.json을 그대로 쓰면 안 된다(윈도 전용 `cmd /c uvx`)
claude mcp add blender -- uvx --python 3.11 blender-mcp
```

- 요구 사항은 **Blender 3.0+**, **Python 3.10+(3.11 권장)**, **uv**다(`docs/BLENDER_MCP_SETUP.md`).
- 저장소에 들어 있는 `.mcp.json`은 `{"command":"cmd","args":["/c","uvx",...]}` 형태로 **윈도 기준**이다. macOS·리눅스에서는 `cmd`가 없어 서버가 뜨지 않으므로, 위처럼 `uvx`를 직접 부르는 형태로 바꿔야 한다(제3자 실사용기도 같은 지점에서 막혔다).
- `QUICKSTART.md`의 플러그인 설치 줄에는 **"Replace `arjun988` with your GitHub username after publishing the repo"** 라는, 배포 전 문구가 그대로 남아 있다. 설치 명령을 그대로 쓰면 되지만, 문서 관리가 느슨하다는 신호로 읽어야 한다.

### 3-5 왜 쓸 만한가

- **에이전트가 블렌더에서 실패하는 이유를 정면으로 다룬다.** 흔한 실패는 ① 오브젝트 이름이 `Cube.001`처럼 쌓여 씬이 엉망 ② 삼각형 예산 없이 스컬프트해서 게임에 못 올림 ③ 스케일·트랜스폼이 안 맞아 엉뚱한 크기로 익스포트. 이 팩은 그 셋을 **규칙과 검증 단계로** 막는다.
- **"3D 모델을 만들어 줘"보다 결과가 예측 가능해진다.** 같은 브리프에서 같은 파이프라인이 돌기 때문에, 마음에 든 룩이 나오면 **그 순서와 예산을 다음 에셋에 그대로 재사용**할 수 있다.
- **엔진별 익스포트가 스킬로 나뉘어 있다.** Unity·Unreal·Godot 각각의 축·스케일·머티리얼 규칙을 에이전트가 읽고 맞춘다. 개인 개발에서 "블렌더에서 예쁘게 만들었는데 엔진에서 깨지는" 일이 줄어든다.
- **12-14에 보류한 `mcp-for-blender`와 자리가 다르다.** 그쪽은 **블렌더를 만지는 다리(MCP 서버)** 자체이고(GPL-3.0·임의 코드 실행), 이 팩은 그 다리 위에서 **"어떻게 짓는가"를 규정하는 문서 층**이다. 다만 **다리는 여전히 따로 깔아야 한다** — 이 팩만으로는 아무것도 만들어지지 않는다.

### 3-6 주의점

- **브리지가 임의 파이썬을 블렌더 안에서 실행한다.** BlenderMCP의 `execute_blender_code`는 에이전트가 쓴 코드를 그대로 돌린다. **저장 안 한 파일에 연결하지 말고**, 작업 전 `Ctrl+S`·사본 저장을 습관으로 두는 게 맞다. 이건 스킬 팩의 문제가 아니라 브리지의 성질이다.
- **스킬은 에이전트가 따르는 텍스트다.** 269개 마크다운이 프롬프트로 들어간다. 실제 프로젝트에 깔기 전에 **무엇을 하라고 쓰여 있는지 훑어보는 것**이 안전하고, 95개를 한꺼번에 상주시키면 컨텍스트도 무거워진다. `blender-director`로 라우팅하고 **한 에셋에서 어떤 스킬이 실제로 로드되는지** 보는 게 먼저다.
- **검증된 결과물이 없다.** 사이트·README에 완성 이미지가 없고, "설치 전후 비교"를 묻는 이슈가 방치돼 있다. 제3자 검증은 "규칙이 일관되고 `bpy`로 돌아간다" 수준까지였고, **에이전트가 뽑은 에셋의 품질**은 아무도 측정하지 않았다.
- **플러그인 설치 경로에 버그 보고가 있었다.** 2026-11-13에 "플러그인 엔트리로 설치하면 설정 중복 줄 때문에 `blender-director`가 로드되지 않는다"는 보고가 있었고, 9건의 이슈가 전부 열린 상태다. 플러그인이 안 뜨면 **폴더 복사 방식**으로 우회하는 편이 빠르다.
- **삼각형 예산은 기본값이지 측정값이 아니다.** 엔진·플랫폼마다 실제 한도가 다르니, 프로젝트 예산에 맞게 규칙 파일을 고쳐 쓰는 전제로 봐야 한다.
- **블렌더 5.x대에서 돌려 본 기록은 제3자 한 건**이다(1.3.0 기준). 내 블렌더 버전에서 애드온이 붙는지부터 확인하는 게 순서다.

---

## 4. youtube-agent-skill — 채널을 "감"이 아니라 유지율 숫자로 고치는 Claude 스킬 11종

**저장소**: https://github.com/Jakeschincariol/youtube-agent-skill

### 4-1 무엇인가

- **유튜브 채널 운영을 11개 스킬로 쪼갠 팩**이다. 가입·API 키·계정 연결이 없고, **아무것도 대신 올리지 않는다**. 모든 스킬은 "복사해서 쓸 블록 + '이대로 갈까, 바꿀까?'"로 끝난다(README).
- **핵심은 프롬프트가 아니라 6개의 파이썬 도구**다. 표준 라이브러리만 쓰고 의존성이 없다.
  - `hookscore.py` — 훅 하나를 **5개 속성(0~100)** 으로 채점하고, 최종 점수는 **평균 60% + 가장 약한 속성 40%**. "네 개는 세고 하나가 죽은 훅"이 그 하나에서 새기 때문에 평균으로 덮지 않는다. 74개 실제 숏폼 훅(5개 채널의 상위 8·하위 8, 자동 자막 첫 15초)으로 맞췄고, **"고의로 나쁜 훅과 진짜 훅은 잘 가르지만, 한 크리에이터의 히트와 미스는 거의 못 가른다"**고 스스로 적어 두었다.
  - `title.py` — 제목과 썸네일 문구를 **한 쌍으로** 검사한다. 같은 말을 두 번 쓰는지, 잘리는지(데스크톱 약 60자·모바일 약 40자·하드 100자), 모호한 단어가 있는지.
  - `deadair.py` — 자막(SRT/VTT/whisper JSON)에서 **빈 구간·필러만 있는 큐·다시 찍은 문장**을 찾아 **편집 결정 리스트(EDL)** 로 뽑는다. 파일을 자르지는 않고, "무엇을 얼마나 빼면 러닝타임이 얼마가 되는지"만 계산한다.
  - `retention.py` — 유튜브 스튜디오에서 내려받은 **유지율 CSV**를 읽어 세 가지로 나눈다. 첫 30초 이탈(HOOK LEAK), 한 번에 꺾이는 지점(CLIFFS), 중반의 완만한 하락(SLIDE). `--transcript`를 주면 **그 지점에서 무슨 말을 하고 있었는지**까지 찍어 준다.
  - `chapters.py` — 자막에서 챕터를 만들고 **유튜브 규칙(최소 길이·시작 0:00 등)** 에 맞는지 검사한다.
  - `swipe.py` — 모아 둔 공개 목록에서 **채널 자기 중앙값 대비 몇 배**로 터졌는지로 정렬한다(큰 채널이 이겼는지가 아니라).
- **목소리 프로필이 모든 스킬의 입력**이다. `templates/voice.md`를 `~/.claude/youtube/voice.md`로 복사해 채우거나, 내 영상 세 개를 주고 대신 쓰게 한다. "읽어야 하는 대본"이라 목소리가 틀리면 결과가 쓸모없다는 이유다.
- **11개**: `yt-script`(훅 5개 뽑아 채점 → 대본), `yt-package`(제목+썸네일 한 쌍), `yt-edit`(EDL), `yt-comment`(댓글 4분류 + 내 목소리 답글), `yt-plan`(실제 가용 시간에 맞춘 주간 계획: 앵커 1 + 저렴한 1 + 쇼츠 3), `yt-viral`, `yt-retention`, `yt-shorts`(롱폼 안에 숨어 있는 쇼츠 + 각각 새 첫 줄), `yt-seo`, `yt-chapters`, `yt-audit`(채널 전체 → **고칠 것 하나**).

### 4-2 규모·상태 (직접 확인)

| 항목 | 값 |
|---|---|
| 스타 / 포크 / 열린 이슈 | 10,078 / 2,679 / **170** |
| 라이선스 | **MIT** |
| 주 언어 | Python |
| 저장소 생성 | 2026-09-16 13:32 UTC |
| 최근 푸시 | **2026-09-16 13:32 UTC** (커밋 1개: "eleven skills, six tools") |
| 릴리스·태그 | 없음 |
| 오늘 트렌딩 | Python **+179** |

- **커밋이 하나다.** 만든 날 올린 커밋이 전부이고, 그 뒤 3개월 동안 **열린 이슈 170건**이 쌓였다. 스타 1만·포크 2,679는 "받아서 자기 것으로 고친 사람이 많다"로 읽히지만, **관리되는 저장소는 아니다.**
- **포크 비율이 27%**로 높다. 스킬 파일이 짧고 독립적이라 뜯어 고치기 쉬운 구조라는 뜻이기도 하다.

### 4-3 무엇이 되나

```bash
# 설치(택 1)
/plugin marketplace add Jakeschincariol/youtube-agent-skill
/plugin install youtube-agent
# 또는
git clone https://github.com/Jakeschincariol/youtube-agent-skill.git
cp -r youtube-agent-skill/skills/yt-* ~/.claude/skills/

# 도구만 따로 — 의존성 없음
python3 skills/yt-script/hookscore.py --hook "한 줄 훅"
python3 skills/yt-package/title.py --title "제목" --thumb "썸네일 문구"
python3 skills/yt-edit/deadair.py transcript.srt
python3 skills/yt-retention/retention.py retention.csv --transcript transcript.srt
python3 skills/yt-chapters/chapters.py transcript.srt
python3 skills/yt-viral/swipe.py collected.json --min 2.0
```

- **유지율 CSV 받는 길**(SKILL.md): 스튜디오 → 영상 → 분석 → 참여도 → 시청 지속 시간 차트 → 다운로드 → "시청 지속 시간". 두 열(위치 %, 남은 시청자 %)이면 된다.
- **대본은 "첫 15초가 전부"라는 규칙으로 쓴다.** 훅 5개를 21개 공식에 맞춰 쓰고 채점해 상위 2개를 보여 주며, 0:15~0:45에 "이 영상이 뭘 하는지" 한 문장, 본문은 비트마다 **화면에 무엇이 보일지**를 적고, 마지막에 요청은 하나만. 150단어/분으로 러닝타임을 계산한다.

### 4-4 왜 쓸 만한가

- **"왜 사람들이 나갔는지"를 초 단위로 말해 준다.** 유지율 그래프는 유튜브가 주는 가장 정직한 피드백인데 손으로 읽는 사람이 드물다. 이 도구는 절벽 지점을 찾고 **그 순간의 대사**를 붙여 주므로, 다음 촬영에서 고칠 것이 하나로 좁혀진다. 이건 언어와 무관하게 작동한다(숫자와 타임코드만 쓴다).
- **편집 전에 "무엇을 뺄지"가 목록으로 나온다.** 12-08의 **AutoClip**(롱폼을 자동으로 잘라 주는 파이프라인)·12-10의 **ffmpeg-skill**(명령으로 자르는 도구상자)·12-13의 **Concat**(타임라인에서 손으로 만지는 편집기)과 자리가 다르다. 이 팩은 **자르기 전의 판단**을 문서로 남긴다 — 어디가 죽은 구간이고 몇 초를 빼면 되는지.
- **썸네일과 제목을 한 쌍으로 본다.** 같은 문구를 두 번 쓰는 실수는 눈으로는 잘 안 보인다. 문자 수 상한(60/40/100)을 숫자로 보여 주는 것만으로도 게시 전 점검이 된다.
- **아무것도 대신 하지 않는다.** 업로드·댓글·로그인 연결이 없고, 숫자를 지어내지 않으며("모르면 묻거나 그 줄을 빼고 쓴다"), 태그는 별로 중요하지 않다고 먼저 말한다. 채널을 자동으로 굴리는 도구를 기대하면 안 되고, **판단 보조**로 쓰는 도구다.

### 4-5 주의점

- **휴리스틱이 영어 기준이다.** 소스를 직접 읽으면 `hookscore.py`의 필러·모호어 목록(`basically`, `actually`, `literally`, `amazing`, `insane`…)과 `deadair.py`의 필러 판정, `title.py`의 모호어 목록이 전부 영어 단어이고, 단어 정규화 함수는 **알파벳 소문자만 남긴다**(`re.sub(r"[^a-z ]", "", ...)`). 한국어 대본에서는 **필러 검출이 사실상 안 걸리고, 훅 점수도 의미가 없다.** 또 60/40자 상한은 영어 폭 기준이라 한글 제목은 통과해도 실제로 잘릴 수 있다.
- **그래서 "절반은 쓸 수 있고 절반은 못 쓴다"로 봐야 한다.** 유지율 CSV 분석·챕터 타임코드·빈 구간(무음 간격) 검출·쇼츠 후보 찾기는 언어와 무관하게 돌아가고, **훅 채점·필러 제거·제목·썸네일 린트는 영어 원고에서만** 신뢰할 수 있다. 한국어로 쓰려면 단어 목록을 직접 고쳐야 한다.
- **3개월째 업데이트가 없고 이슈 170건**이다. 버그를 고쳐 줄 사람이 없다는 전제로, 필요한 스킬만 떼어 쓰는 편이 낫다.
- **유튜브 스튜디오 내려받기가 전제**다. 채널이 없거나, 유지율 데이터가 쌓이지 않은 새 채널이면 이 팩의 절반이 할 일이 없다. 인스타 릴스·틱톡 지표는 이 팩이 다루지 않는다.
- **훅 점수는 예측기가 아니다.** 저장소도 "낮은 점수는 다시 볼 이유, 높은 점수는 약속이 아니다"라고 못 박는다. 점수를 목표로 대본을 맞추면 말투가 망가진다.
- **`/yt-viral`은 공개 목록만 읽는다**고 밝히고 로그인·자격증명을 건드리지 않는다. 수집 파일(`collected.json`)은 내가 만들어 줘야 한다.

---

## 5. 고르는 법

| 하고 싶은 것 | 고를 것 | 첫 명령 |
|---|---|---|
| 같은 저장소에서 에이전트 요금·한도를 줄이기 | **TokenEconomizer** | `claude plugin marketplace add "$PWD/TokenEconomizer"` → `/tokeneconomizer:status` |
| 블렌더에서 게임용 에셋을 규칙대로 뽑기 | **blender-skills** | `/plugin marketplace add arjun988/blender-skills` + BlenderMCP 연결 |
| 채널 유지율·편집 목록·제목을 숫자로 점검 | **youtube-agent-skill** | `python3 skills/yt-retention/retention.py retention.csv` |

- **진입 난이도 순**: youtube-agent-skill(파이썬 파일 하나) → TokenEconomizer(플러그인 + 훅 신뢰) → blender-skills(블렌더·uv·애드온·MCP 네 단계).
- **"오늘 바로 값어치가 나오는 것"**은 youtube-agent-skill의 유지율 리더다 — 영상 하나의 CSV만 있으면 30분 안에 고칠 곳 하나가 나온다. TokenEconomizer는 **일주일 뒤 `status`** 를 봐야 판단이 서고, blender-skills는 **첫 에셋 하나**에 반나절을 잡아야 한다.
- **라이선스로는 셋 다 통과**(전부 MIT). 회사 업무에 붙일 때 걸리는 것은 라이선스가 아니라 **에이전트 훅 신뢰**(TokenEconomizer)와 **임의 파이썬 실행**(blender-skills의 브리지)이다.
- **셋을 같이 쓰는 그림**: TokenEconomizer로 코딩 세션 요금을 누르고, blender-skills로 그 게임의 에셋을 뽑고, youtube-agent-skill로 그 과정을 영상으로 만든 뒤 유지율로 다음 편을 고치는 식이다. 셋 다 **판단을 대신하지 않고, 판단에 필요한 숫자와 규칙을 붙여 주는** 쪽이다.

---

## 6. 오늘 함께 떠 있었지만 뺀 것

- **heygen-com/hyperframes**(★104,035 · 오늘 전체 **1위 +1,923**) — 오늘 가장 크게 움직인 저장소이고, 12-13·12-14 두 번 "다음에 단독으로 다루자"고 보류한 그 프로젝트다. 여전히 보류다. 이달 들어 영상 도구를 **네 번**(12-08 AutoClip·12-10 ffmpeg-skill·12-13 Concat·12-14 claude-animated-shorts) 다뤘고, 0.10.x대라 API도 아직 흔들린다. **한 편을 온전히 떼어 쓸 주제**로 남긴다.
- **abhinavxd/libredesk**(★4,928 · Go **1위 +773**) — Go 단일 바이너리로 도는 셀프호스팅 고객지원 데스크(Intercom·Zendesk 대체). 백엔드 쪽에서 읽을거리(단일 바이너리에 Vue 프런트 임베드, IMAP/SMTP, 웹훅, AI 에이전트)는 많지만, **스킬·플러그인이 아니라 완성된 제품**이라 오늘 셋의 성격과 다르고 AGPL-3.0이다.
- **callstack/agent-device**(★5,729 · +13) — 코딩 에이전트가 iOS 시뮬레이터·안드로이드·TV·웹 앱을 접근성 스냅샷으로 조작하고 증거를 남기는 CLI/MCP/Node API(v0.22.4, 12-14 푸시). 품질은 좋아 보였지만 **12-03에 정리한 mobile-agent-testers(에이전트 20명이 폰 20대를 탐색)** 와 자리가 겹치고, 오늘 상승폭도 작아 뺐다. 안드로이드·iOS 앱을 직접 만들 때 다시 볼 후보.
- **vshulcz/deja-vu**(★1,889 · +43, 12-14 20:20 푸시) · **Zafer-Liu/hivedock**(★733 · Apache-2.0) — 둘 다 세션 로그·기억·스킬·MCP 설정을 여러 에이전트에 맞추는 쪽이다. **12-07(로컬 세션 메모리)·12-11(Hindsight)·12-10(Context Mode)** 에서 같은 자리를 세 번 다뤘으니 오늘은 뺐다.
- **paperclipai/paperclip**(★121,923 · +352 · 열린 이슈 **6,930**) — "직장에서 에이전트를 관리하는 앱". 12-09의 **Orca**(worktree마다 병렬 에이전트)와 자리가 겹치고, 저장소가 613MB에 이슈가 7천 건이라 한 편으로 정리할 무게가 아니다.
- **NDilanka/brandskill**(★2 · 라이선스 없음) — 12-13 X에 올라온 "URL 하나로 브랜드 디자인을 스킬로 컴파일" 도구. 12-10에 정리한 **awesome-design-md(브랜드 디자인을 파일 하나로)** 와 개념이 같고, 스타 2개에 라이선스가 없어 검증할 것이 없다.
- **givemotion/givemotion**(★557 · MIT) — HTML/CSS로 쓴 영상을 MP4로 굽는 코드-투-비디오 엔진. 12-14 claude-animated-shorts와 정면으로 겹친다.
- **k2-fsa/OmniVoice**(★18,415 · +229) — 600개 언어 음성 복제 TTS. 목소리는 12-13 Concat(스튜디오 보이스)·12-14 쇼츠 스킬과 겹쳐 보류. 한국어 품질을 따로 재야 하는 주제다.
- **Ray-lea/Argus**(★19,755 · **+2,047**) — Rust·GPUI로 만든 윈도 작업 관리자. 오늘 상승폭 2위급이지만 **윈도 전용 데스크톱 앱**이라 이 아카이브의 쓰임과 겹치지 않는다.
- **Alishahryar1/free-claude-code**(★79,984 · +500) — 여러 하네스에서 "무료 토큰 13억 개"를 쓰게 한다는 도구. 계정·약관 리스크가 커서 확인하지 않고 뺐다.
- **microsoft/TokenEconomizer의 형제**: `llmserve`·`llama-panel` 같은 다른 저장소는 이번에 확인하지 않았다(12-14 글에서도 같은 이유로 제외).
- **제외**: `twobirdsfly/Hentai-Park`(★14,871 · +3,388)는 성인물 집계 클라이언트라 다루지 않는다.

---

## 7. 참고 링크

- TokenEconomizer: https://github.com/microsoft/TokenEconomizer · 논문 https://arxiv.org/abs/2610.22732 · 프로젝트 https://tokeneconomizer.github.io · Releases `v0.1.0` · `plugin/README.md`(에이전트별 설치·모델 호출 설명)
- blender-skills: https://github.com/arjun988/blender-skills · https://blender-skills.vercel.app · `version.json` · `CHANGELOG.md` · `docs/BLENDER_MCP_SETUP.md` · `QUICKSTART.md` · 브리지 https://github.com/ahujasid/blender-mcp
- youtube-agent-skill: https://github.com/Jakeschincariol/youtube-agent-skill · `skills/yt-script/hookscore.py` · `skills/yt-package/title.py` · `skills/yt-edit/deadair.py` · `skills/yt-retention/retention.py` · `templates/voice.md`
- 같은 주제의 지난 글: 12-14 claude-animated-shorts·wigolo·llmfit · 12-13 Concat·ARTEX·pixelcore · 12-12 Ponytail·Cloudflare security-audit·GenOffice · 12-11 tear·Hindsight·threejs-game-skills · 12-10 Context Mode·awesome-design-md·ffmpeg-skill · 12-08 AutoClip·Chrome DevTools MCP·Archify
