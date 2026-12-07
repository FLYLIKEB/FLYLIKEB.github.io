---
image: "https://flylikeb.github.io/archive/assets/covers/agent-workflows.webp"
title: "리버스 프롬프팅 — 내가 설명하는 대신 AI가 먼저 묻게 만드는 법 (interview-me · grill-me · Spec Kit clarify, 2026-12-07)"
archive_category: agent-workflows
date: 2026-12-07
summary: "AI가 결과물을 쓰기 전에 나를 인터뷰하게 만드는 '리버스 프롬프팅'의 정의·학계 근거·패턴 5가지와, Addy Osmani의 interview-me·Matt Pocock의 grill-me·Sorbh의 interview-me·GitHub Spec Kit clarify의 실제 설치 명령·동작 방식·정지 규칙·주의점."
tags: ["리버스 프롬프팅", "interview-me", "grill-me", "AI 에이전트", "Claude Code", "Codex", "프롬프트 엔지니어링"]
---

# 리버스 프롬프팅 — 내가 설명하는 대신 AI가 먼저 묻게 만드는 법

- **무엇을 정리했나**: "요청은 분명한데 결과물이 자꾸 내 생각과 다르게 나온다"는 문제를 대화 순서를 뒤집어 푸는 기법. 정의가 두 갈래로 쓰이고 있어 먼저 구분하고, 학계 논문 3편·Anthropic/OpenAI 공식 문서·실제 공개 스킬 4종을 원문 기준으로 확인했다.
- **계기**: 사용자가 공유한 영상 — 허드 AI, 「AI한테 내 의도를 완벽하게 전하는 기술 (프롬프트 포함)」(<https://www.youtube.com/watch?v=NDVAXNHUlio>), 2026-11-20 게시. 확인 시점 조회수 287,607회·좋아요 4,724개. 영상이 인용한 논문·문서·스킬 저장소를 각각 직접 열어 확인했고, 영상 설명란과 **고정 댓글의 원샷 세팅 프롬프트는 원문 그대로**(6-5절) 옮겼다.
- **확인 시각**: 2026-12-07 23:20~23:35 (KST). 스타 수·포크 수·최근 푸시·최신 릴리스는 이 시각 `gh api`와 각 사이트에서 직접 읽은 값이다.
- **표기**: **공식** = 제작자·프로젝트 문서에 적힌 내용, **논문** = 초록·본문에서 확인한 범위, **직접 확인** = 이 글에서 API·문서로 읽은 값, **해석** = 내 판단. 넷을 섞지 않았다.
- **성격**: 순위나 벤치마크가 아니다. "무엇을 고르고, 어떻게 붙이고, 어디서 깨지는가"를 정리한 실무 메모다.

---

## 1. 한 줄 결론

- **리버스 프롬프팅은 "완벽한 프롬프트를 쓰는 기술"이 아니라 "AI가 질문하게 만드는 대화 설계"다.** 지시를 길게 잘 쓰는 것과 반대 방향이고, 그래서 프롬프트 작성을 잘 못하는 사람에게 더 크게 남는다.
- **핵심은 세 부분이다.** ① 목표(Why)와 완료 기준을 먼저 준다 ② "한 번에 하나씩, 내 답을 기다렸다가 다음 질문"을 건다 ③ "충분해지면 결과물을 내라"는 정지 조건을 건다. 이 셋 중 하나만 빠져도 각각 "두서없는 질문", "15문항 설문지 한 장", "끝나지 않는 인터뷰"가 된다.
- **학계 근거는 "왜 필요한가"까지는 분명히 말해 준다.** 코넬대 2026 논문은 모델이 모호함을 *인식하면서도* 기본 행동으로는 확인 질문을 거의 하지 않고, **참고 자료(컨텍스트)를 많이 줄수록 오히려 덜 묻는다**는 것을 보였다. 즉 "자료를 많이 넣으면 알아서 잘 하겠지"가 반대로 작동한다.
- **다만 "얼마나 좋아지는가"는 아직 약하다.** 역전 상호작용 패턴은 2023년에 패턴으로 정리됐고, 선행 질문 프레임워크(FATA)는 *자체 벤치마크에서* 기준 프롬프트 대비 약 40% 개선을 보고했다. 독립 재현 수치는 찾지 못했다.
- **실제로 쓸 것은 스킬 3종 + 하네스 내장 기능이면 충분하다.** 가볍게 시작하려면 Addy Osmani의 `interview-me`(정지 규칙이 가장 명확), 이미 세운 설계를 두들기려면 Matt Pocock의 `grill-me`(라운드형), 스펙 파일까지 뽑으려면 Sorbh의 `interview-me` 플러그인이나 GitHub Spec Kit의 `/speckit.clarify`(5문항 상한).
- **가장 중요한 함정**: 스킬을 설치만 하면 **자동으로 발동하지 않는다.** `CLAUDE.md` / `AGENTS.md`에 "Why·완료 기준이 빠지면 작업 전에 인터뷰 먼저"를 규칙으로 박아야 한다. 영상이 말한 3가지 팁 중 첫 번째이자, 실제로 갈리는 지점이다.

---

## 2. 용어 정리 — 같은 이름, 다른 두 가지

"리버스 프롬프팅(Reverse Prompting)"은 지금 두 가지 다른 활동에 같이 쓰인다. 섞으면 대화가 어긋난다.

| | ① 인터뷰형 (역전 상호작용) | ② 역프롬프트 엔지니어링 |
|---|---|---|
| 방향 | 사람 → AI 지시를 **AI → 사람 질문**으로 뒤집음 | 결과물 → 그 결과물을 만든 **프롬프트를 역추정** |
| 목적 | 빠진 맥락(Why·Who·완료 기준)을 캐냄 | 스타일·형식 학습, 프롬프트 재사용, 출력 출처 추정 |
| 이 글 | **이쪽** | 다루지 않음(참고만) |

- **정의가 갈린다는 것 자체가 공개된 사실이다.** MoTaverse 소프트웨어 테스팅 용어집은 "① AI 출력을 분석해 그 프롬프트를 추론하는 과정(= prompt reconstruction) ② AI가 먼저 나에게 질문하는 방식(= AI-led prompting)" 두 가지를 나란히 적고 있다(<https://www.ministryoftesting.com/software-testing-glossary/reverse-prompting>). Claude Academy의 레슨도 "Sense 1 = Flipped Interaction Pattern / Sense 2 = reverse prompt engineering"으로 분리한다.
- **②는 학술적으로 별개 분야다.** 블랙박스 출력에서 프롬프트를 복원하는 연구(예: `output2prompt` 계열)가 따로 있고, 이건 "프롬프트 잘 쓰기"와 목적이 다르다. 이 글에서 "리버스 프롬프팅"은 ①만 뜻한다.

---

## 3. 왜 필요한가 — What만 말하면 AI가 Why를 지어낸다

### 3-1 영상이 든 예시

- 요청: "발라트로 같은 게임 만들어 줘"(영상 1:26).
- 여기엔 **What(무엇)** 만 있고 **Why(왜)** 가 없다. 혼자 테스트할 프로토타입인지, 출시해서 돈을 벌 물건인지, 포트폴리오용인지에 따라 그래픽·저장 방식·난이도 곡선·플랫폼이 전부 달라진다.
- Why가 없으면 모델은 **묻지 않고** 가장 흔한 답으로 빈칸을 채운다. 사용자는 그걸 받아 보고 "내 생각과 다르다"고 말하고, 다시 고치는 비용을 낸다.
- 영상이 정리한 작동 원리(5:14): **"설명하는 것은 어렵지만, 틀린 추측을 반박하는 것은 쉽다."** 빈칸에서 자기 의도를 끌어내는 것보다, AI가 던진 구체적 후보를 보고 "그건 아니고"라고 말하는 쪽이 인지 부담이 낮다.

### 3-2 코넬대 2026 — "알고는 있는데 말하지 않는다"

논문: Jinyan Su, Claire Cardie, **「Knowing but Not Showing: LLMs Recognize Ambiguity but Rarely Ask Clarifying Questions」**, arXiv:2605.25284 (<https://arxiv.org/abs/2605.25284>) — 초록·본문 직접 확인.

- 실험은 세 설정이다: 일반 QA, 모호성 **판정**을 직접 시키는 설정, 응답 **행동**을 분류하는 설정.
- 결과 1: 모델은 "이 질문 모호해?"라고 물으면 상당히 잘 알아본다.
- 결과 2: 그런데 같은 질문을 그냥 던지면 **거의 항상 바로 답한다.** 초록 표현 그대로 "models often identify ambiguity when explicitly asked to judge it, yet in the QA setting they overwhelmingly default to direct answers."
- 결과 3: **검색된 컨텍스트를 붙이면 모델은 답을 더 잘 맞히면서, 확인 질문은 더 안 한다.** 초록: "Retrieved context further widens this gap by improving answerability while making models even less likely to ask clarifying questions."
- 저자들은 원인을 RLHF 보상 구조로 본다. 사람 평가자는 "그럴듯하게 답한 응답"에 높은 점수를 주고, "모르겠다/더 알려달라"에는 낮은 점수를 주기 때문에 불확실성 표시가 학습에서 밀린다는 것.
- **실무 해석**: 이 논문은 "모델이 착해서 알아서 물어볼 것"이라는 기대를 깨는 근거다. 그래서 프롬프트·스킬·하네스 규칙으로 **묻도록 강제**하는 층이 필요하다. 그리고 RAG를 붙였다고 인터뷰가 필요 없어지는 게 아니라, 오히려 **덜 묻기 때문에** 더 필요해진다.

### 3-3 학계 패턴 — 역전 상호작용(Flipped Interaction)

논문: Jules White 외 8인(밴더빌트대), **「A Prompt Pattern Catalog to Enhance Prompt Engineering with ChatGPT」**, arXiv:2302.11382 (<https://arxiv.org/abs/2302.11382>) — 본문 직접 확인.

논문 서두에 실린 예시 프롬프트 원문:

```text
From now on, I would like you to ask me questions to deploy a Python
application to AWS. When you have enough information to deploy the
application, create a Python script to automate the deployment.
```

- 논문은 이걸 "대화형 LLM의 새 상호작용 패러다임"으로 소개한다. 모델이 질문을 주도하다가 충분해지면 스크립트를 낸다.
- 16개 패턴 카탈로그 중 하나로, **목표·질문 주도권·종료 조건**이 한 프롬프트에 같이 들어 있다는 점이 핵심이다.

### 3-4 선행 질문 프레임워크(FATA) — 한 번에 몰아 묻는 변형

논문: Chuanruo Fu, Yuncheng Du(북경정보과학기술대), **「First Ask Then Answer: A Framework Design for AI Dialogue Based on Supplementary Questioning with Large Language Models」**, arXiv:2508.08308 (<https://arxiv.org/abs/2508.08308>) — 초록 직접 확인.

- FATA는 답하기 전에 **여러 차원의 보충 질문을 한 턴에** 생성하고, 사용자 답을 원 질문과 합쳐 다시 답한다. 대화 길이를 늘리지 않는 단일 턴 전략이다.
- 저자 보고: 자체 구축 다도메인 벤치마크에서 기준 프롬프트(B-Prompt) 대비 종합 지표 **약 40% 우수**, 전문가 프롬프트(C-Prompt) 대비 변동계수 **8% 낮음**(더 안정적).
- **주의**: 이 수치는 저자들이 만든 벤치마크·조건의 값이다. 독립 재현은 확인하지 못했다. "40% 좋아진다"로 옮기면 안 되고, "저자 조건에서 40%"로 읽어야 한다.
- FATA가 강조하는 구분도 유용하다. 기존 기법(CLAM 등)은 **모호성 해소**에 집중하지만, FATA는 **정보의 완전성**과 **사용자 참여**를 함께 본다. "모호하지는 않은데 빠진 게 있는" 요청이 실제로 더 많기 때문이다.

---

## 4. 패턴 5가지 — 언제 무엇을 쓰나

| 패턴 | 형태 | 대표 구현 | 잘 맞는 일 | 실패 모드 |
|---|---|---|---|---|
| **1문 1답 인터뷰형** | 질문 1개 + AI의 추측, 답을 기다림 | Addy Osmani `interview-me` | 초기 기획, "설명이 막막한" 단계 | 질문이 많아지면 지침(피로) |
| **라운드형(프론티어)** | 지금 답할 수 있는 질문 묶음을 한 라운드에, 추천안 첨부 | Matt Pocock `grilling` / `grill-me` | 이미 어느 정도 굵은 설계를 압박 테스트 | 라운드가 커지면 읽기 부담 |
| **누락 정보 체크리스트형** | 정해진 택소노미로 최대 N문항, 1개씩 | GitHub Spec Kit `/speckit.clarify` | 스펙 문서의 빈칸 메우기 | 상한 때문에 고영향 항목이 밀림 |
| **전제·리스크 역질문형** | 커버리지 맵 + 보안 하드 블록 + 레드팀 패스 | Sorbh `interview-me` | 실서비스 스펙, 보안 민감 기능 | 과잉 설계 유도 |
| **하네스 내장형** | 플랜 모드에서 도구가 선택지를 띄움 | Claude Code `AskUserQuestion`·Plan Mode, Codex Plan Mode | 코드베이스가 있는 구현 작업 | 자동 발동 안 됨(규칙 필요) |

- 1문 1답과 라운드형은 취향 문제가 아니라 **단계 문제**다. 의도가 아직 흐릴 때는 1문 1답(앞 답이 다음 질문을 바꾼다), 의도는 굵은데 결정이 많이 남았을 때는 라운드형(의존 관계없는 질문을 묶는다)이 맞다.
- 영상이 비교한 것도 이 축이다. **grill-me는 "이미 세운 설계의 빈틈을 파는 스트레스 테스트"**, **interview-me는 "설명하기 막막한 초기 단계에서 의도를 끌어내는 것"**. 같은 인터뷰처럼 보이지만 출발점이 반대다.

---

## 5. 실제로 쓰는 스킬 4종 (설치·동작·정지 규칙)

### 5-1 Addy Osmani `interview-me` — 가장 대중적인 기준선

**저장소**: <https://github.com/addyosmani/agent-skills> (MIT, 26개 스킬 묶음)

| 항목 | 값 (2026-12-07 23:26 KST, `gh api`) |
|---|---|
| 스타 / 포크 | 123,215 / 12,813 |
| 라이선스 | MIT |
| 저장소 생성 / 최근 푸시 | 2026-02-15 / 2026-12-03 |
| 스킬 파일 | `skills/interview-me/SKILL.md` |
| 평가 케이스 | `evals/cases/interview-me.json` (저장소에 평가 하네스 포함) |

**설치** (README 원문 기준, 하나만 고를 것 — 둘 다 하면 스킬이 두 벌 깔린다):

```bash
# 어떤 에이전트든 (skills CLI, 70+ 에이전트 지원)
npx skills add addyosmani/agent-skills --skill interview-me

# Claude Code 플러그인 (권장)
/plugin marketplace add addyosmani/agent-skills
/plugin install agent-skills@addy-agent-skills
```

**동작 — SKILL.md에서 확인한 6단계**

1. **가설 + 확신도 숫자**: 묻기 전에 "당신이 원하는 것을 한 문장"으로 적고, 0~100% 확신도를 붙인다. 70% 미만이면 **무엇이 아직 비었는지** 같은 줄에 적는다.
2. **한 번에 질문 하나, 추측 첨부**: 형식이 `Q:` 한 줄 + `GUESS:` 한 줄. 답을 기다린 뒤 다음 질문.
3. **"모범 답안" 걸러내기**: "확장성 좋게", "클린 아키텍처", "요즘 방식대로" 같은 답이 나오면 이렇게 되묻는다 — *"If you didn't have to justify this to anyone, what would you actually want?"*(누구에게 설명할 필요가 없다면, 실제로 무엇을 원하나요?)
4. **의도 재진술**: Outcome / User / Why now / Success / Constraint / **Out of scope** 6줄로 되돌려 준다. Non-goals는 선택이 아니라 필수다.
5. **명시적 "예"만 확인으로 인정**: "알아서 해", "좋아 보여", 침묵은 예가 아니다. 다시 구체적 선택지로 되묻는다.
6. **정지 규칙**: 다음에 물을 3개 질문에 대해 **사용자의 반응을 예측할 수 있으면** 멈춘다(≈95% 확신). 그리고 확정된 의도를 전달한 뒤 **그 턴에서 바로 도구를 쓰지 않고 턴을 끝낸다.** 구현은 다음 세션·다음 선택.

**쓰지 말아야 할 때** (SKILL.md에 명시):

- 요청이 이미 명확하고 자기완결적일 때("이 변수 이름 바꿔줘", "오타 고쳐줘")
- 순수 정보 요청("X가 어떻게 동작해?")
- 사용자가 검증보다 속도를 명시했을 때
- **비대화형 실행**: CI, 스케줄 실행, `/loop`, 자율 루프. 살아 있는 사용자가 없으면 인터뷰가 성립하지 않으므로, 그런 경우엔 추측하지 말고 **막힌 지점으로 보고**하라고 적혀 있다.

### 5-2 Matt Pocock `grill-me` / `grilling` — 라운드형 압박 테스트

**저장소**: <https://github.com/mattpocock/skills> (MIT) · 문서 <https://aihero.dev/skills-grill-me>

| 항목 | 값 (2026-12-07 23:26 KST) |
|---|---|
| 스타 / 포크 | 341,734 / 29,011 |
| 라이선스 | MIT |
| 최근 푸시 | 2026-12-07 |
| 관련 파일 | `skills/productivity/grill-me/SKILL.md`, `skills/productivity/grilling/SKILL.md`, `skills/engineering/grill-with-docs/` |

> 스타 수가 비정상적으로 큰 값이라 그대로 적어 둔다. `gh api`가 돌려준 값이고, 내가 따로 검증한 수치는 아니다.

**설치** (README 기준, 하나만):

```bash
# Claude Code
claude plugin install mattpocock-skills@claude-plugins-official

# Codex
codex plugin marketplace add mattpocock/skills
codex plugin add mattpocock-skills@mattpocock
```

**동작 — `grilling` SKILL.md 원문 요지**

- 결정을 **디자인 트리**로 본다. 인터뷰는 그 트리를 **라운드**로 훑는다.
- **프론티어(frontier)** = 지금 답할 수 있는 질문의 집합, 즉 "아직 듣지 않은 답에 의존하지 않는 질문". 한 라운드에 프론티어 전체를 묻되, 각 질문에 **번호와 내 추천 답**을 붙인다.
- "예"라고 답하면 추천안이 채택되도록 질문을 쓴다.
- **사실 조사는 에이전트 몫, 결정은 사용자 몫.** 환경에서 확인 가능한 사실은 서브에이전트를 붙여 찾고, 사용자에게 물어보지 않는다.
- **정지 조건**: 프론티어가 비면 끝. "모든 가지를 방문했고, 조용히 가정된 것이 남지 않았을 때."
- `grill-me`는 이걸 감싼 **stateless 진입점**이다(파일 저장 없음, 코드베이스 없어도 됨). 코드베이스에 맞추려면 `grill-with-docs`(GLOSSARY.md·ADR 기록), 규모가 크면 `wayfinder`.
- 문서에 실린 실제 세션 규모: **"46개 질문, 4라운드"는 평범한 세션**이라고 적혀 있다.

**설계상의 두 가지 선택 (그대로 인용할 만한 것)**

- **질문 수 상한을 두지 않는다.** 저장소 `.out-of-scope/question-limits.md`: "일부러 열린 채로 둔다. 어떤 계획은 3개면 되고 어떤 건 50개가 필요하다." 상한 요청(#44 "Codex just asked me 200 questions")은 거절되어 있다. 대신 "멈춰, 요약해" 같은 자연어 중단을 공식 탈출구로 둔다.
- **하네스 기본 질문 UI를 쓰지 않는다.** `.out-of-scope/native-question-tool.md`: 이 스킬은 Claude Code·Codex·Copilot·Cursor 어디서나 같은 텍스트로 돌아야 하고, **객관식 선택지는 "미리 만든 답"으로 모델을 밀어 넣어 그릴링의 목적(자기 말로 답하는 열린 질문)과 반대**라고 본다. 쓰고 싶으면 각자 `CLAUDE.md`에 한 줄로 설정하라고 안내한다.
- **해석**: 이 반대 논리는 5-1·5-3과 정면으로 갈린다. 객관식은 입력이 빠르고(취향 파악·선택지 비교), 자유 서술은 의외의 맥락을 끌어낸다. 도구가 아니라 **용도**로 골라야 하는 이유다.

### 5-3 Sorbh `interview-me` — 스펙 산출물까지 가는 Claude Code 플러그인

**저장소**: <https://github.com/Sorbh/interview-me> (MIT, v1.6.0)

| 항목 | 값 (2026-12-07 23:26 KST) |
|---|---|
| 스타 / 포크 | 68 / 7 |
| 라이선스 | MIT |
| 최신 릴리스 | v1.6.0 — `--verify` 스펙 드리프트 탐지 (2026-07-25) |
| 이전 릴리스 | v1.5.0 레드팀 패스(07-23), v1.4.0 GitHub 이슈 입력(07-12), v1.3.0 플러그인 설치(07-12) |

**설치** (README 원문):

```bash
/plugin marketplace add Sorbh/interview-me
/plugin install interview-me@sorbh
```

**동작 — SKILL.md에서 확인한 것**

- 사용법: `/interview-me <파일>` · `/interview-me "요구사항 문장"` · `/interview-me #42` · `/interview-me <이슈 URL>` · `/interview-me --verify <스펙.md>`
- **코드베이스 관련성 확인이 먼저**: 기존 코드와 관련 있어 보이면 "코드를 분석할까요?"를 선택지로 묻는다(전체 분석 / 요구사항만 / 소스별 확인). 코드가 없으면 그린필드 모드로 전환하고, 기술 스택·아키텍처·저장소·배포를 1급 커버 영역으로 삼는다.
- **커버리지 맵**: 질문 전에 `Problem | Users | API Design | Data Model | Error Handling | Security` 같은 진행 표를 보여 준다.
- **규칙**: 1문 1답, **모든 질문은 `AskUserQuestion` 도구로**(2~4개 선택지), 명백한 질문 금지, 모순·과잉 설계 지적, **보안/프라이버시는 하드 블록**(해결 전 진행 거부).
- **레드팀 패스(선택)**: 별도 에이전트가 7개 축(실패 모드·확장 절벽·보안·결정 모순·운영·데이터 무결성·의존성 위험) + 와일드카드로 공격하고, 이미 답한 것은 걸러 낸다.
- **`--verify`**: 스펙과 코드가 어긋난 지점을 `file:line`으로 보고한다. 리네임은 `git diff -M`으로 먼저 판정해 "삭제+추가"로 오인하지 않는다고 README에 적혀 있다.
- **해석**: 4종 중 유일하게 **산출물이 스펙 문서**이고, 보안 하드 블록이 있어 실서비스 기능에 맞다. 대신 스타 68개·릴리스 1.6.0의 소규모 프로젝트라, 사내 도입 전에 SKILL.md를 직접 읽고 커스터마이즈하는 쪽이 맞다.

### 5-4 GitHub Spec Kit `/speckit.clarify` — "5문항 상한"의 기준 사례

**문서**: <https://github.github.io/spec-kit/reference/agentic-sdd.html> · 저장소 <https://github.com/github/spec-kit> (MIT, 2026-12-07 23:26 KST 스타 154,288)

**설치** (README):

```bash
uv tool install specify-cli
specify init my-project --integration copilot
```

**동작 — `clarify` 커맨드 템플릿에서 확인한 것**

- **최대 5문항**, 세션 전체에서 총 5개. 질문마다 2~5개 객관식 또는 "5단어 이내" 단답.
- **한 번에 정확히 1개**씩 묻는다. 미래 질문을 미리 공개하지 않는다.
- 모호성 **택소노미 10종**으로 스펙을 스캔한다: 기능 범위·도메인/데이터 모델·상호작용/UX·비기능 요구(성능·확장성·가용성·관측성·보안/프라이버시·규제)·외부 연동·엣지/실패 처리·제약/트레이드오프·용어 일관성·완료 신호·미정 자리표시자.
- 우선순위는 **Impact × Uncertainty**. 영향이 큰 미해결 범주부터. "이미 답한 것, 스타일 취향, 계획 수준 실행 세부"는 제외.
- 답을 받으면 `## Clarifications` 아래 `### Session YYYY-MM-DD`에 `- Q: … → A: …`로 남기고, **스펙 본문의 해당 절을 즉시 고친다.** 답 하나마다 파일을 저장해 컨텍스트 유실을 줄인다.
- 답변 형식도 강제한다: `**Question:** …?` 전체 의문문, 그 아래 "Why it matters" 한 줄, 추천안 표, "A/추천대로/직접 답" 선택.

**해석**: "질문 피로"를 막는 가장 현실적인 설계다. 상한 5개 + 고영향 우선 + 답을 문서에 즉시 반영, 이 세 가지가 세트일 때 짧은 인터뷰가 실제 산출물로 남는다.

### 5-5 하네스 내장 — Claude Code와 Codex는 이미 인터뷰를 전제로 만든다

**(1) Claude Code — `AskUserQuestion` 도구**

공식 도구 레퍼런스(<https://code.claude.com/docs/en/tools-reference>) 정의 그대로:

> `AskUserQuestion` — Asks multiple-choice questions to gather requirements or clarify ambiguity.

- Agent SDK 문서의 팁: "Clarifying questions are especially common in **plan mode**, where Claude explores the codebase and asks questions before proposing a plan."(<https://code.claude.com/docs/en/agent-sdk/user-input>)
- 한계도 명시돼 있다: 호출 1회당 **1~4개 질문**, 질문당 **2~4개 선택지**. 그리고 **서브에이전트에서는 사용할 수 없다.**
- 질문은 기본적으로 답할 때까지 열려 있고, `askUserQuestionTimeout`(60s/5m/10m)을 설정하면 그 시간 뒤 스스로 닫힌다.

**(2) Claude Code 공식 베스트 프랙티스 — "Brainstorm with Claude first"**

<https://code.claude.com/docs/en/best-practices> 에 실린 공식 예시 프롬프트 원문:

```text
I want to add rate limiting to the public API but haven't thought it through
yet. Interview me until you could write the spec, then write it to SPEC.md.
```

문서 설명: "Claude comes back with multiple-choice questions about the parts you haven't pinned down: per-user versus per-key limits, what happens to requests over the limit, what's out of scope. It keeps asking until the answers add up to a spec." 그리고 "Once `SPEC.md` exists, **start a fresh session** to build from it, so the build begins with a clean context and a written definition of done."

**(3) Codex — Plan mode가 공식 경로**

ChatGPT/Codex 공식 베스트 프랙티스(<https://learn.chatgpt.com/guides/best-practices>):

> "Plan mode lets Codex gather context, ask clarifying questions, and build a stronger plan before implementation. Toggle with `/plan` or Shift+Tab."
> "Ask Codex to interview you: If you have a rough idea of what you want but aren't sure how to describe it well, ask Codex to question you first."

- 실제 규칙은 저장소의 플랜 모드 템플릿에 있다: `codex-rs/collaboration-mode-templates/templates/plan.md` (openai/codex).
- 3단계: ① 환경에 근거하기(읽기·검색으로 **답할 수 있는 건 묻지 않는다**) → ② 의도 대화(목표·성공 기준·대상·범위·제약이 명확해질 때까지) → ③ 구현 대화(인터페이스·데이터 흐름·엣지·테스트·롤아웃까지 **"decision complete"**).
- 질문은 `request_user_input` 도구를 강하게 선호하고, 2~4개 **의미 있는** 선택지 + 추천 기본값을 준다. 답이 없으면 추천안으로 진행하고 **가정으로 기록**한다.
- **해석**: "먼저 조사하고, 물어야 할 것만 묻는다"가 공식 원칙이다. 인터뷰 스킬은 이 원칙을 하네스 밖에서도 재현하는 도구다.

---

## 6. 복붙 템플릿

### 6-1 최소형 (한 줄로 끝)

```text
[내가 이루려는 것]. 답하기 전에, 더 나은 답을 주는 데 필요한 질문을
먼저 해 줘. 답을 다 받으면 그때 결과물을 만들어 줘.
```

- 5초 안에 붙일 수 있고 효과가 바로 나는 형태. 단점은 질문이 몰아서 오거나, 끝나지 않을 수 있다는 것. 그래서 아래 두 가지를 붙인다.

### 6-2 1문 1답형 (의도가 흐릴 때)

```text
목표: [한 문장]
완료 기준: [무엇이 되면 끝인지]

지금 결과물을 쓰지 말고, 나를 인터뷰해 줘.
- 한 번에 질문 하나만. 내 답을 기다렸다가 다음 질문.
- 질문마다 네 추측을 함께 적어 줘. 내가 반박하기 쉽게.
- 내가 "확장성 좋게" 같은 뻔한 말을 하면, 그게 실제로
  무엇을 뜻하는지 되물어 줘.
- 다음에 물을 세 개의 답을 네가 예측할 수 있게 되면 멈추고,
  아래 형식으로 정리해 줘.
  결과물 / 사용자 / 왜 지금 / 성공 기준 / 제약 / 하지 않을 것
- 내가 "예"라고 하면 거기서 멈춰. 구현은 새 세션에서 한다.
```

### 6-3 누락 정보 체크리스트형 (스펙 빈칸 메우기, 최대 5문항)

```text
아래 문서에서 빠졌거나 모호한 결정을 찾아라.
범위: 기능 경계 / 데이터 모델 / 사용자 흐름·실패 상태 / 비기능(성능·보안·운영)
      / 외부 연동 / 엣지 케이스 / 제약 / 용어 / 완료 기준

규칙:
- 질문은 최대 5개. 영향 × 불확실성이 큰 것부터.
- 한 번에 하나씩, 각 질문에 네 추천안과 그 이유 한 줄.
- 이미 문서에 답이 있는 것은 묻지 마라.
- 내 답을 받으면 문서의 해당 절을 바로 고치고, 답한 날짜와 함께 남겨라.
```

### 6-4 코드 에이전트용 스펙 인터뷰 (Claude Code / Codex)

```text
[기능 설명] 을 만들고 싶은데 아직 정리되지 않았다.
먼저 관련 코드를 읽어라. 그다음 나를 인터뷰해 줘.

- 코드에서 확인할 수 있는 것은 묻지 말고 직접 찾아라.
- 결정이 필요한 것만 물어라. 선택지 2~4개 + 추천안.
- 의도(왜·누구·성공 기준·제약·범위 밖)가 확정될 때까지 계속.
- 확정되면 SPEC.md에 적어라: 목표 / 범위 밖 / 결정 로그 / 엣지 케이스 /
  수용 기준(번호) / 마지막에 실행할 검증 명령.
- 스펙을 쓴 뒤에는 구현하지 말고 멈춰라.
```

### 6-5 상시 발동 규칙 — 영상 고정 댓글 원문 그대로

영상 설명란: "복붙용 원샷 세팅 프롬프트는 고정 댓글에 올려뒀습니다."
고정 댓글(@heyhudai, "2주 전(수정됨)", 좋아요 202명 — 2026-12-07 확인) 원문:

```text
영상에서 소개한 Addy Osmani의 interview-me 스킬 링크와, 한 번에 세팅하는 복붙 프롬프트입니다!
스킬 저장소: https://github.com/addyosmani/agent-skills

아래 프롬프트를 클로드 코드·코덱스 등 AI 에이전트 채팅창에 그대로 붙여 넣으시면
interview-me 설치부터 지침 파일(CLAUDE.md / AGENTS.md) 자동 발동 규칙까지 한 번에 세팅됩니다.

---

아래 작업을 순서대로 진행해 줘.

1. Addy Osmani의 interview-me 스킬을 설치해 줘.
   (https://github.com/addyosmani/agent-skills / interview-me)
2. 내 글로벌/프로젝트 지침 파일(CLAUDE.md 또는 AGENTS.md)에 아래 규칙을 추가해 줘:
   - 오타 수정, 단순 조회, 지시가 명확한 작업은 질문 없이 바로 수행한다.
   - 요청에 상위 목표(Why), 대상(Who), 완료 기준(Success), 제약 조건(Constraint)
     중 하나라도 빠져 있어서 방향이 달라질 수 있다면, 계획·코드 작성 전에
     반드시 interview-me 스킬을 먼저 실행한다.
   - 인터뷰로 의도가 확정되면 목표(Why)와 하지 않을 것(Out of scope)을 파일로
     저장하고, 새 세션에서 깔끔하게 구현할 수 있도록 그 자리에서 턴을 멈춘다.
```

- **내가 확인한 것**: 이 댓글은 영상 페이지에서 펼쳐 읽은 원문이고, 위 인용은 문장부호·줄바꿈만 정리했다. 저장소 링크 `addyosmani/agent-skills`는 실제로 존재하며 `skills/interview-me/SKILL.md`가 들어 있다(5-1절).
- **주의**: 이 프롬프트는 에이전트가 **자기 지침 파일을 고치고 스킬을 설치**하게 한다. 회사 저장소라면 `CLAUDE.md` 변경이 코드 리뷰에 들어가므로, 개인 프로젝트에서 먼저 해 보고 팀 규칙과 합의하는 쪽이 안전하다(해석).

### 6-6 요약본 검증 질문 (영상 3번째 팁)

```text
정리 고마워. 구현 전에 하나만 확인하자.
[아직 이야기 안 한 선택지] 는 어떻게 할까? (예: 로컬 저장 vs 서버 DB)
```

- 목적은 지식 확인이 아니라 **Why 정렬 확인**이다. 내 Why에 맞는 답을 고르면 이해한 것이고, 갑자기 거창한 것을 추천하면 아직 의도를 못 잡은 것이다.

---

## 7. 실전 운용 — 영상의 3가지 + 내가 추가하는 2가지

**영상이 말한 3가지 (8:23 "이미 쓰는 사람도 놓치기 쉬운 3가지")**

1. **하네스 규칙 없이는 자동 발동하지 않는다.** 스킬은 이름을 부르거나 상황이 맞아야 켜진다. `CLAUDE.md` / `AGENTS.md`에 "Why·완료 기준이 빠지면 인터뷰 먼저"를 박아 둔다(6-5절 원문).
2. **인터뷰한 창에서 바로 구현하지 않는다.** 그 대화에는 틀린 추측과 버려진 아이디어가 잡음으로 남아 있다. 확정된 의도(Why + Non-goals)만 파일로 저장하고 새 세션에서 구현한다. Anthropic 문서가 말하는 "start a fresh session"(5-5절)과 같은 이유다.
3. **구현 전에 한 번 떠본다.** 요약본을 받고 바로 넘기지 말고, 아직 안 물어본 선택지 하나를 던진다(6-6절).

**내가 추가하는 2가지**

4. **질문 수에 상한을 둘 것.** 1문 1답은 의도가 흐릴 때만, 어느 정도 굵어지면 라운드형으로 바꾼다. 스펙 빈칸 메우기는 5개 상한(Spec Kit)이 좋은 기본값이다. 상한이 없으면 "200문항" 사례처럼 세션이 늘어지고, 후반 질문의 품질이 떨어진다.
5. **말로 답할 수 없는 것은 프로토타입으로 넘길 것.** Matt Pocock 문서의 "ungrillable" 구분이 정확하다. "한 장짜리 긴 폼 vs 세 페이지"처럼 **보고 반응해야 아는 것**은 인터뷰로 더 파면 라운드만 늘어난다. 그럴 때는 버리는 프로토타입을 만들고 한 줄로 답한다.

---

## 8. 한계와 주의

- **모델은 기본적으로 묻지 않는다.** 코넬대 논문(3-2절)이 보인 것은 "능력이 없다"가 아니라 "기본 행동으로 안 한다"다. 그래서 스킬·규칙이 없으면 기대한 인터뷰가 일어나지 않는다. 반대로 규칙을 걸면 같은 모델이 잘 묻는다.
- **컨텍스트를 많이 줄수록 덜 묻는다.** RAG·첨부 문서를 넣었다고 인터뷰를 생략하면, 모델은 "대충 이 뜻이겠지"로 더 빨리 달려든다(같은 논문). 자료가 많을수록 규칙이 더 필요하다.
- **질문 피로는 실제 비용이다.** 한 라운드에 10개씩 쏟아지면 사용자는 절반을 건너뛴다. 1문 1답은 턴이 많아지고, 라운드형은 읽을 양이 많아진다. 둘 다 상한·중단 규칙이 필요하다.
- **아첨(sycophancy)이 인터뷰를 망칠 수 있다.** AI가 붙인 추측에 사용자가 그냥 동조하면, 확인한 것처럼 보이지만 실제로는 AI가 쓴 계획을 승인한 것뿐이다. Addy의 SKILL.md도 이 위험을 명시하고 "일부러 반박할 방향으로 추측하기"를 권한다.
- **"확신도 95%"는 숫자가 아니라 체크다.** 실제 기준은 "다음 3개 질문에 대한 사용자 반응을 예측할 수 있는가"다. 숫자만 붙이면 자기평가가 과대해진다.
- **자동 발동의 한계**: 스킬은 대화형 사용자를 전제로 한다. CI·스케줄 실행·자동 루프에서는 인터뷰가 성립하지 않으므로, 그런 실행에서는 "요구사항 불충분"으로 멈추는 것이 맞다.
- **비용**: 인터뷰는 턴 수와 토큰을 쓴다. 명확한 버그 수정·오타·포맷 변경에는 손해다. "완료 기준을 말할 수 있고 실패 테스트가 이미 있다"면 인터뷰를 건너뛰는 게 낫다.
- **프라이버시**: 인터뷰는 회사 내부 맥락을 대화 로그에 남긴다. 로그가 저장·공유되는 하네스라면, 민감 정보는 선택지로 말하지 말고 파일 참조로 넘기는 편이 낫다(해석).
- **스타 수·순위는 품질 지표가 아니다.** 이 글의 숫자는 2026-12-07 23:26 KST 한 시점의 API 값이고, 화제성 지표일 뿐이다.

---

## 9. 레퍼런스

### 영상 (계기)

- 허드 AI, 「AI한테 내 의도를 완벽하게 전하는 기술 (프롬프트 포함)」, 2026-11-20 — <https://www.youtube.com/watch?v=NDVAXNHUlio> · 고정 댓글 직링크 <https://www.youtube.com/watch?v=NDVAXNHUlio&lc=Ugyvi0bvRQfbDmovH514AaABAg> (확인 시점 조회수 287,607·좋아요 4,724)
- 영상 설명란에 걸린 스킬 링크: `https://github.com/addyosmani/agent-s…`(표시 생략) → 실제 저장소 <https://github.com/addyosmani/agent-skills> 확인
- 같은 내용의 X 요약: @satosi5379, 2026-11-20 — <https://x.com/satosi5379/status/2123663128663601597>
- Addy Osmani 스킬 묶음 소개(26개): @Ohbr17198, 2026-11-28 — <https://x.com/Ohbr17198/status/2126662456424661245>

### 논문 (직접 확인)

- White et al., 「A Prompt Pattern Catalog to Enhance Prompt Engineering with ChatGPT」, arXiv:2302.11382 (2023) — <https://arxiv.org/abs/2302.11382>
- Fu & Du, 「First Ask Then Answer (FATA)」, arXiv:2508.08308 (2025) — <https://arxiv.org/abs/2508.08308>
- Su & Cardie, 「Knowing but Not Showing: LLMs Recognize Ambiguity but Rarely Ask Clarifying Questions」, arXiv:2605.25284 (2026, 코넬대) — <https://arxiv.org/abs/2605.25284>

### 공식 문서

- Claude Code, Tools reference (`AskUserQuestion`) — <https://code.claude.com/docs/en/tools-reference>
- Claude Code, Agent SDK — Handle approvals and user input — <https://code.claude.com/docs/en/agent-sdk/user-input>
- Claude Code, Best practices (Brainstorm with Claude first) — <https://code.claude.com/docs/en/best-practices>
- Codex/ChatGPT, Best practices (Plan first, Ask Codex to interview you) — <https://learn.chatgpt.com/guides/best-practices>
- openai/codex, Plan Mode 템플릿 — <https://github.com/openai/codex/blob/main/codex-rs/collaboration-mode-templates/templates/plan.md>
- GitHub Spec Kit, `/speckit.clarify` — <https://github.github.io/spec-kit/reference/agentic-sdd.html> · <https://github.com/github/spec-kit>
- MoTaverse 용어집, Reverse prompting(두 정의) — <https://www.ministryoftesting.com/software-testing-glossary/reverse-prompting>

### 스킬 저장소 (직접 확인, 2026-12-07 23:26 KST)

- addyosmani/agent-skills — <https://github.com/addyosmani/agent-skills> (MIT, ★123,215) · `skills/interview-me/SKILL.md`
- mattpocock/skills — <https://github.com/mattpocock/skills> (MIT, ★341,734) · `skills/productivity/grill-me/`, `skills/productivity/grilling/`, `skills/engineering/grill-with-docs/`
- Sorbh/interview-me — <https://github.com/Sorbh/interview-me> (MIT, ★68, v1.6.0)
- RobMitt/grill-me-skill — <https://github.com/RobMitt/grill-me-skill> (★2,124, 라이선스 파일 없음) · `SKILL.md` 한 장, `~/.claude/skills/grill-me/`에 복사
- mattpocock/skills 문서 — <https://aihero.dev/skills-grill-me>

---

## 10. 확인하지 못했거나 조심할 것

- **영상 본문(음성·화면)은 시청하지 않았다.** 설명란, 챕터 목록, 고정 댓글, 그리고 같은 내용을 정리한 X 게시물로 내용을 확인했다. 영상에서만 말하고 문서에 없는 주장은 이 글에 넣지 않았다.
- **"사람 개입의 2배" 수치는 미확인.** 영상 설명란이 인용한 Anthropic 연구 「Measuring AI agent autonomy in practice」의 구체 수치는 원문에서 확인하지 못했다. X 요약에 "작업이 복잡할수록 AI가 먼저 멈춰서 묻는 횟수가 사람 개입의 2배"라는 표현이 있지만, 원문 대조 전이라 사실로 쓰지 않았다.
- **FATA의 40%는 저자 벤치마크 값**이다. 독립 재현을 찾지 못했다.
- **mattpocock/skills 스타 341,734**는 `gh api`가 돌려준 값이다. 저장소가 2026-02 생성이라 짧은 기간에 급증한 것으로 보이지만, 증가 경위는 확인하지 않았다.
- **Sorbh/interview-me는 소규모(★68)**다. README 기능 목록(`--verify`, 레드팀)은 문서 기준이고, 내가 직접 실행해 본 것은 아니다.
- **RobMitt/grill-me-skill은 라이선스 파일이 없다.** 회사 코드베이스에 복사하기 전에 제작자에게 확인이 필요하다.
- **질문 개수 정책이 도구마다 반대다.** Spec Kit은 5개 상한, Matt Pocock은 상한 없음. "정답"이 아니라 목적 차이다.
- **`/speckit.clarify` 표기가 문서·버전마다 다르다.** 새 문서는 `/speckit.clarify`, 퀵스타트는 `/speckit-clarify`로 적혀 있다. 설치한 통합(integration)의 명령 목록을 직접 확인하는 게 안전하다.
