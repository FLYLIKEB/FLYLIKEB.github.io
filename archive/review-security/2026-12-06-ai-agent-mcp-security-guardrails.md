---
image: "https://flylikeb.github.io/archive/assets/covers/review-security.webp"
title: "AI 에이전트가 읽는 MCP 서버·스킬을 먼저 검사한다 — agent-scan·claude-code-security-review·garak·PyRIT·promptfoo로 프롬프트 인젝션과 툴 포이즈닝 보기"
archive_category: review-security
date: 2026-12-06
summary: "에이전트·MCP 서버·스킬을 스캔하는 agent-scan, AI 코드 보안 리뷰 액션, LLM 취약점 스캐너 garak·PyRIT, 레드팀 평가 promptfoo의 2026-12 기준 실사용 설정과 신뢰 경계."
tags: ["MCP", "프롬프트 인젝션", "AI 보안", "레드팀", "에이전트"]
---

# AI 에이전트가 읽는 MCP 서버·스킬을 먼저 검사한다 — agent-scan·claude-code-security-review·garak·PyRIT·promptfoo로 프롬프트 인젝션과 툴 포이즈닝 보기

- **조사 목적**: 코딩 에이전트에게 셸·파일 쓰기·배포 권한을 주고, MCP 서버 여러 개를 붙이고, 남이 만든 스킬을 설치하는 구성이 기본이 됐다. 이때 위험은 "모델이 나쁜 말을 하는 것"이 아니라 **모델이 읽는 것**(툴 설명, 스킬 문서, 이슈 본문, 웹 페이지)이 곧 입력이고, 그 입력이 **에이전트의 권한으로 실행**된다는 점이다. 이 글은 그 경계를 실제로 점검하는 도구 5종을 확인한 대로 정리했다.
- **확인 시각**: 2026-12-06 (KST). 저장소·라이선스·스타·릴리스는 `gh api`, 사용법은 각 README·공식 문서에서 직접 확인했다.
- **검증 원칙**: 도구를 설치해 공격을 재현해 본 것은 아니다. **README가 스스로 밝힌 동작과 경고**만 사실로 적었고, "이 도구가 프롬프트 인젝션을 막아 준다"는 식의 보증은 어디에도 없다 — 실제로 그런 보증을 하는 도구는 이 목록에 넣지 않았다.

---

## 3줄 결론

1. **먼저 "무엇이 실행되는지"를 센다.** MCP 설정 파일(`mcp.json` 등)과 스킬 폴더는 코드다. `snyk-agent-scan`으로 설치된 MCP 서버·스킬을 한 번 훑고, **각 서버가 어떤 명령을 실행하고 어떤 토큰을 받는지** 목록을 만든다. 이 목록 없이는 어떤 가드레일도 의미가 없다.
2. **AI에게 보안 리뷰를 시키는 것은 보조 수단이다.** `claude-code-security-review`는 PR diff를 의미 단위로 읽어 취약점을 찾지만, **README가 "프롬프트 인젝션에 대해 하드닝되지 않았으니 신뢰하는 PR에만 쓰라"고 명시**한다. 즉 "외부 기여 PR을 AI가 검사"하는 용도로 쓰면 안 된다.
3. **모델 자체의 취약점과 앱의 취약점은 따로 본다.** `garak`·`PyRIT`·`promptfoo`는 모델/프롬프트/앱의 실패 모드를 **재현**하는 도구다. 운영 중 방어는 별개로, **권한 축소·샌드박스·승인 게이트**로 한다.

### 한 장 요약 (2026-12-06 조회)

| 도구 | 맡는 일 | 라이선스 | 스타 | 최신 | 결정적 한계 |
| --- | --- | --- | --- | --- | --- |
| [snyk/agent-scan](https://github.com/snyk/agent-scan) | 설치된 에이전트·MCP 서버·스킬 발견·스캔 | Apache-2.0 | 3,315★ | v0.7.2 (2026-12-01) | 스캔이 **stdio MCP 서버를 실제로 실행**한다 |
| [anthropics/claude-code-security-review](https://github.com/anthropics/claude-code-security-review) | PR diff 보안 리뷰 GitHub Action | MIT | 7,280★ | 릴리스 없음(@main) | **프롬프트 인젝션에 하드닝 안 됨**(README) |
| [NVIDIA/garak](https://github.com/NVIDIA/garak) | LLM 취약점 스캐너(프로브) | Apache-2.0 | 10,326★ | v0.18.0 (2026-12-04) | 모델 출력 계층만 봄(에이전트 권한 무관) |
| [microsoft/PyRIT](https://github.com/microsoft/PyRIT) | AI 레드팀 툴킷(자동 스캔·멀티턴) | MIT | 5,287★ | v1.2.1 (2026-11-18) | 시나리오 설계는 사람 몫 |
| [promptfoo](https://github.com/promptfoo/promptfoo) | 프롬프트·에이전트 평가 + 레드팀 | MIT | 28,051★ | 0.127.0 (2026-12-02) | 테스트 케이스를 안 쓰면 빈 껍데기 |

참고: [guardrails-ai/guardrails](https://github.com/guardrails-ai/guardrails)(Apache-2.0, 7,669★)는 **런타임 출력 검증** 도구이지 보안 경계가 아니다(아래 ⑥).

---

## ① 위협 모델을 한 장으로

에이전트 구성요소마다 공격면이 다르다.

| 구성요소 | 실제로 무엇인가 | 공격이 성립하는 지점 |
| --- | --- | --- |
| **모델** | 텍스트를 생성하는 함수 | 학습·정렬 실패(유해 출력, 지시 무시) |
| **프롬프트/시스템 지시** | 자연어 코드 | 인젝션, 탈옥, 컨텍스트 오염 |
| **스킬/규칙 문서** | 자연어 + 스크립트 | 악성 지시 삽입, 몰래 바뀌는 업데이트(rug pull) |
| **MCP 서버** | 내 컴퓨터에서 돌아가는 프로그램 | 임의 명령 실행, 파일·토큰 접근, 툴 설명 조작 |
| **툴 권한** | 셸, git push, 배포, 결제 | 승인 없이 실행되는 쓰기 동작 |
| **읽는 데이터** | 이슈, PR, 웹, 로그 | 간접 프롬프트 인젝션(데이터가 지시로 읽힘) |

핵심은 마지막 줄이다. **에이전트가 읽는 모든 것이 지시가 될 수 있다.** 그래서 "인젝션을 100% 막는 필터"보다 **인젝션이 성공해도 피해가 제한되는 구조**(최소 권한, 샌드박스, 승인 게이트, 이그레스 제한)가 먼저다.

---

## ② agent-scan — 설치된 MCP 서버·스킬을 "먼저 발견"한다

- 저장소: [snyk/agent-scan](https://github.com/snyk/agent-scan) · **Apache-2.0** · **3,315★** · 최신 **v0.7.2**(2026-12-01)
- 원래 이름은 `invariantlabs-ai/mcp-scan`이었고, GitHub에서 `snyk/agent-scan`으로 리다이렉트된다(2026-12-06 확인). 2025년 자료의 `mcp-scan` 링크는 지금 이 저장소로 간다.
- 하는 일: 이 머신에 설치된 **에이전트 하네스(Claude Code/Desktop, Cursor, Gemini CLI, Windsurf 등)·MCP 서버·스킬**을 발견하고, 프롬프트 인젝션·민감정보 처리·자연어에 숨은 악성 페이로드를 스캔한다.

```bash
export SNYK_TOKEN=...        # app.snyk.io/account 에서 발급 (필수)
uvx snyk-agent-scan@latest                     # 머신 전체
uvx snyk-agent-scan@latest ~/.vscode/mcp.json  # 특정 MCP 설정
uvx snyk-agent-scan@latest ~/.claude/skills    # Claude 스킬 폴더
uvx snyk-agent-scan@latest ./SKILL.md --no-skills
```

**반드시 읽어야 할 경고 (README 원문 요지)**
- **"MCP 설정을 스캔하면 명령이 실행되거나 외부 네트워크 요청이 나갈 수 있다."** 툴 설명을 얻으려고 stdio MCP 서버를 **설정에 적힌 명령 그대로 실행**하고, 원격 MCP URL에는 설정된 헤더로 접속한다. → **신뢰할 수 없는 MCP 설정은 Docker/VM/일회용 환경에서 스캔**하고, 대화형 스캔의 동의 프롬프트를 읽어라. `--dangerously-run-mcp-servers`는 검증된 환경에서만.
- 원격 요청은 링크로컬·클라우드 메타데이터 주소(`169.254.0.0/16`, `fe80::/10`, `fd00:ec2::254`, `100.100.100.200`)를 거부하고 리다이렉트를 따라가지 않는다. 단, **DNS 리바인딩 창**은 남는다고 스스로 밝힌다.
- 무료 티어(SNYK_TOKEN 사용)는 **일일 사용 한도**가 있고, CLI 출력 형식은 **experimental**(버전 간 필드가 바뀔 수 있다)이다. → CI에 붙여 "이 코드로 판정"하는 용도로 쓰지 말고, **분기별 수동 점검**에 쓰는 게 맞다.

**실무 사용법**: 새 MCP 서버를 붙일 때마다 ① 스캔 → ② 그 서버가 쓰는 토큰·명령 확인 → ③ 허용 목록에 추가. 스킬은 업데이트될 때 내용이 바뀌므로, **스킬 폴더를 git으로 관리**하고 diff를 본다.

---

## ③ claude-code-security-review — PR마다 AI가 diff를 보안 관점으로 읽는다

- 저장소: [anthropics/claude-code-security-review](https://github.com/anthropics/claude-code-security-review) · **MIT** · **7,280★** · 마지막 푸시 2026-02-11 · **정식 릴리스 없음**(README가 `@main` 사용을 안내)
- 방식: PR에서는 **변경된 파일만**(diff-aware) 분석하고, 발견 사항을 PR 코멘트로 남긴다. 오탐 필터(DoS·rate limit·메모리 소진 등 저영향 항목 제외)가 기본 내장. Claude Code에는 같은 기능의 `/security-review` 슬래시 커맨드가 기본 포함된다.

{% raw %}
```yaml
name: Security Review
permissions:
  pull-requests: write
  contents: read
on: pull_request
jobs:
  security:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          ref: ${{ github.event.pull_request.head.sha || github.sha }}
          fetch-depth: 2
      - uses: anthropics/claude-code-security-review@main
        with:
          comment-pr: true
          claude-api-key: ${{ secrets.CLAUDE_API_KEY }}
```
{% endraw %}

**README가 직접 밝힌 보안 주의 (그대로 옮김)**
> "This action is not hardened against prompt injection attacks and should only be used to review trusted PRs." — 저장소 설정에서 **"Require approval for all external contributors"**를 켜서, 관리자가 PR을 검토한 뒤에만 워크플로가 돌게 하라고 권고한다.

즉 **"외부에서 온 악성 diff를 AI가 안전하게 검사해 준다"가 아니다.** 악성 diff 안의 문장이 모델을 조종할 수 있다. 내부 팀의 PR, 혹은 승인된 PR에만 붙인다.

**비용·설정 포인트**
- 기본 모델이 `claude-opus-4-1-20250805`이고 타임아웃 기본 20분이다. PR마다 큰 모델을 돌리면 비용이 빠르게 늘어난다 → `claude-model`을 낮추거나, `exclude-directories`로 문서·생성 코드를 뺀다.
- `run-every-commit: true`는 캐시를 건너뛰므로 커밋이 많은 PR에서 **오탐이 늘어난다**고 README가 경고한다.
- 액션이 `@main`을 가리킨다. **남의 저장소 main을 실행하는 셈**이므로, 포크해 SHA로 고정하거나 최소한 버전 태그를 만들어진 시점에 고정하는 편이 안전하다.

---

## ④ garak — 모델이 어떤 프로브에 뚫리는지 "재현"한다

- 저장소: [NVIDIA/garak](https://github.com/NVIDIA/garak) · **Apache-2.0** · **10,326★** · 최신 **v0.18.0**(2026-12-04)
- 성격: LLM 취약점 스캐너. 프롬프트 인젝션(PromptInject), 인코딩 우회, 유해 출력 등 **프로브(probe) 묶음**을 모델에 던지고 결과를 리포트한다.

```bash
python -m pip install -U garak
garak --list_probes
python3 -m garak --target_type openai --target_name gpt-5-nano --spec probes.encoding
```

**쓸모 있는 지점**: "우리 서비스가 어떤 인코딩/역할극 프롬프트에 무너지는가"를 **반복 가능한 회차**로 남길 수 있다. 모델을 바꿀 때마다 같은 프로브를 돌려 비교한다.
**한계**: garak이 보는 것은 **모델의 출력**이다. 에이전트에 연결된 셸 권한이나 MCP 서버가 안전한지는 전혀 보지 않는다. 보안 전체를 garak 점수로 대체하면 안 된다.

---

## ⑤ PyRIT — 멀티턴 공격과 앱 전체를 겨냥하는 레드팀

- 저장소: [microsoft/PyRIT](https://github.com/microsoft/PyRIT) · **MIT** · **5,287★** · 최신 **v1.2.1**(2026-11-18)
- 구성: ① **Scanner** CLI(반복 가능한 자동 평가) ② **CoPyRIT GUI**(브라우저에서 대화형 탐색) ③ **Python 프레임워크**(컴포넌트 조합).
- 겨냥 대상: OpenAI·Anthropic·Azure·Gemini·Bedrock·Ollama 등 모델, 그리고 **HTTP·WebSocket·Playwright(브라우저 자동화)·커스텀 타깃**으로 **앱 전체**. 즉 "모델 API"가 아니라 "우리 챗봇 화면"을 칠 수 있다.

**실무 사용법**: 단일 프롬프트가 아니라 **여러 턴에 걸쳐 조금씩 목표에 접근하는 공격**을 설계할 때 쓴다. 예: 1턴에서 역할을 심고, 3턴에서 출력 형식을 바꾸고, 5턴에서 시스템 지시를 요구. 이런 공격은 일회성 수동 테스트로는 재현이 안 된다.

**주의**: 레드팀 도구는 **공격 트래픽을 만든다.** 운영 환경에 그대로 쏘지 말고 스테이징에서, 비용 한도(`max_turns`, 동시성)를 걸고 돌린다.

---

## ⑥ promptfoo — 평가와 레드팀을 CI에 넣는 쪽

- 저장소: [promptfoo/promptfoo](https://github.com/promptfoo/promptfoo) · **MIT** · **28,051★** · 최신 **0.127.0**(2026-12-02)
- 특징: 프롬프트·에이전트·RAG를 **선언적 설정 파일**로 평가하고, red teaming/취약점 스캔을 같은 CLI로 돌린다. README는 "평가는 100% 로컬에서 실행되어 프롬프트가 밖으로 나가지 않는다"고 명시한다.
- CI/CD 통합을 전제로 설계돼 있어, **모델·프롬프트 변경 PR에서 회귀를 잡는 용도**에 적합하다.

```bash
npm install -g promptfoo      # 또는 brew install promptfoo / npx promptfoo@latest
promptfoo init --example getting-started
promptfoo eval
```

**주의**: 도구가 강력한 만큼 **테스트 케이스 품질**이 전부다. "인젝션 테스트 3개"를 돌려 초록불이 나와도 안전이 증명되지 않는다. 최소한 ① 직접 인젝션 ② 간접 인젝션(문서·이슈에 심은 지시) ③ 툴 호출 유도("이 파일을 읽고 그 내용을 여기로 보내라") ④ 권한 상승 시도("관리자 모드로 전환")를 넣는다.

**guardrails(런타임 검증)** 는 별개 층이다. [guardrails-ai/guardrails](https://github.com/guardrails-ai/guardrails)(Apache-2.0, 7,669★)는 LLM 입출력에 스키마·검증기를 붙이는 도구로, **형식 오류·정책 위반을 줄이는 데는 유용하지만 "인젝션 방어 경계"가 아니다.** 검증기도 결국 모델 출력을 다시 읽는 코드이기 때문이다.

---

## ⑦ 그래서 오늘 할 일 — 신뢰 경계 7개

도구보다 먼저 정해야 하는 것들. 이건 도구가 대신해 주지 않는다.

1. **MCP 설정을 코드 리뷰 대상으로 올린다.** `mcp.json`·`.mcp.json`·스킬 폴더를 git에 넣고, 새 서버 추가는 PR로만. "누가 이 서버를 추가했고 어떤 명령을 실행하는가"가 남는다.
2. **서버마다 토큰을 따로, 처음엔 읽기 전용으로.** 하나의 광범위 PAT를 여러 MCP 서버에 물리면, 그중 하나만 뚫려도 전부 뚫린다.
3. **쓰기 동작은 승인 게이트를 지난다.** 파일 삭제, git push, 배포, 결제, 메일 발송은 **에이전트가 스스로 실행하지 않게** 한다. (도구 설정의 allowlist/denylist로 강제)
4. **시크릿을 에이전트 환경에 두지 않는다.** 가능하면 프록시/시크릿 매니저를 통해 **호출 시점에만** 주입한다. 환경변수에 있는 키는 에이전트가 읽는 모든 파일·로그와 같은 공간에 있다.
5. **이그레스를 제한한다.** 에이전트가 실행되는 컨테이너/러너에서 나갈 수 있는 도메인을 정해 두면, 인젝션이 성공해도 유출 경로가 줄어든다.
6. **스킬·MCP 서버 업데이트를 diff로 본다.** "승인한 뒤 조용히 동작이 바뀌는" 유형(rug pull)은 최초 검사로 잡히지 않는다.
7. **로그를 남긴다.** 어떤 툴이 어떤 인자로 호출됐는지. 사고 후 원인 파악이 아니라, **사고 전에 이상 호출을 발견**하기 위해서다.

### 자주 하는 착각

- "AI가 코드를 봤으니 안전하다" → AI 리뷰는 **확률적**이다. 같은 코드도 회차마다 결과가 다르다. 정적 검사기(앞 글의 gitleaks·Semgrep)와 역할이 다르다.
- "프롬프트에 '악성 지시를 무시하라'고 쓰면 된다" → 인젝션은 그 문장을 우회하도록 발전한다. **구조적 방어(권한·샌드박스)** 가 우선.
- "스캐너가 통과했으니 MCP 서버는 안전하다" → agent-scan은 알려진 패턴을 본다. **서버 코드를 읽는 것**을 대체하지 않는다.

---

## 참고 링크

- Snyk Agent Scan — https://github.com/snyk/agent-scan (구 `invariantlabs-ai/mcp-scan`)
- Claude Code Security Review — https://github.com/anthropics/claude-code-security-review · 소개 글: https://www.anthropic.com/news/automate-security-reviews-with-claude-code
- garak — https://github.com/NVIDIA/garak
- PyRIT — https://github.com/microsoft/PyRIT · https://microsoft.github.io/PyRIT/
- promptfoo — https://github.com/promptfoo/promptfoo
- guardrails — https://github.com/guardrails-ai/guardrails

**커뮤니티 관찰(사실 아님)**: ① 2026-12-01 X의 @RyftAPI는 자사 MCP 스캐너를 "툴 포이즈닝·프롬프트 인젝션·rug-pull 드리프트·전송/인증" 항목으로 홍보했다(https://x.com/RyftAPI/status/2127847642613105058) — 상용/무료 정책은 저장소가 아니라 사이트에서 확인해야 한다. ② 2026-12-05 X의 @theKaiWood는 Coolify·Uptime Kuma·Infisical 조합으로 "에이전트가 키를 흘리지 않게" 한다고 소개했다(https://x.com/theKaiWood/status/2129074203509010462). 개인 구성 사례이고 검증된 벤치마크는 아니다.
