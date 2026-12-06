---
image: "https://flylikeb.github.io/archive/assets/covers/2026-12-01-ClaudeCode_love-claude-security-plugin-github-actions.webp"
title: "PR마다 취약점을 찾아 검증하고, 위험하면 머지를 멈춘다 — Claude Security 플러그인의 GitHub Actions 지원"
archive_category: review-security
date: 2026-12-01
summary: "PR마다 취약점을 찾아 검증하고 위험하면 머지를 멈추는 Claude Security 플러그인의 GitHub Actions 지원 분석."
tags: ["보안", "코드 리뷰", "GitHub Actions", "플러그인"]
---

# PR마다 취약점을 찾아 검증하고, 위험하면 머지를 멈춘다 — Claude Security 플러그인의 GitHub Actions 지원

- **작성자**: Claude Code Studio (@ClaudeCode_love) — "Claude Codeガチ勢3人で運営"(Claude Code 실사용자 3인 운영)을 내세우는 일본 계정. Anthropic 소속이 아니라 자사 사이트(plai-ai.co.jp/claude-code-studio)를 운영하는 스튜디오다. 팔로워 45,833 (확인 시점)
- **작성 시각**: 2026-12-01 06:30 (KST) · 2026-11-30 21:30 (UTC) — Anthropic 개발자 계정 @ClaudeDevs의 발표(2026-11-30 19:37 UTC) 약 2시간 뒤 · 노트(장문) 게시물 · 이미지 1장
- **출처**: https://x.com/ClaudeCode_love/status/2127515528659120586
- **1차 발표(Anthropic)**: https://x.com/ClaudeDevs/status/2127487260300079139 · 후속 https://x.com/ClaudeDevs/status/2127487264725094540 — "The plugin is in beta on paid plans, the Claude API, and cloud providers. Scans can use a lot of tokens, and the GitHub Action doesn't support subscription sign-in."
- **인용(이 게시물이 링크한 글)**: 같은 계정의 X 아티클 「Claude Codeプラグイン完全ガイド——9,000件から厳選した36選」(2026-04-29) — https://x.com/i/article/2043031956854890496 · 게시물 쪽 단축 링크 https://x.com/ClaudeCode_love/status/2049469282107691216 (X 로그인이 필요해 본문은 열지 못했고, 제목·게시일만 확인했다)
- **공식 자료**: 문서 https://code.claude.com/docs/en/claude-security · 저장소 https://github.com/anthropics/claude-plugins-official/tree/main/plugins/claude-security (README.md · CI.md · action.yml) · 카탈로그 `.claude-plugin/marketplace.json`
- **첨부**: Anthropic 프로모 카드 1장 — "Catch vulnerabilities before you merge / New in the Claude Security plugin for Claude Code" 문구와 목업 PR 리뷰. 리뷰에는 `F1. SQL injection in invoice search`, `HIGH · high confidence · CWE-89 · api/invoices.py:42`, 파라미터 바인딩으로 고치는 Suggested change diff, `Commit suggestion` 버튼, "Analyzed by a panel of agents before it was suggested"가 들어 있다
- **반응**: 조회 15,096 · 마음 144 · 재게시 13 · 북마크 170 · 답글 3 · 인용 0 (2026-12-02 03:40 KST 확인)
- **확인 시각**: 2026-12-02 03:35~04:10 (KST). FxTwitter API, `anthropics/claude-plugins-official` 클론(main `d9e78ca5`, 2026-12-01 01:16 UTC), 플러그인 `plugin.json` 0.13.1, `CI.md`·`action.yml`, 공식 문서 페이지를 직접 열어 확인한 것만 사실로 적었다. 액션을 실제로 실행해 보지는 않았다.

---

## 본문 (원문)

> 【速報｜Claude Codeの公式セキュリティプラグイン】
> Claude Codeの公式プラグイン「Claude Security」が
> GitHub Actionsで動くようになりました😳
> プルリクごとに脆弱性を探して直し方を出し、危なければマージを止めることもできる。
> 入れ方も簡単👇
> Claude Codeを開いてこれを貼るだけ。
> /plugin install claude-security@claude-plugins-official
> その後、Claude Code内で
> /claude-security
> と入力して「Scan codebase」を選ぶ。
> 直し方が欲しい時はこれ。
> もう一度 /claude-security →「Suggest patches」
> これで例えば、
> 「このブランチの変更に脆弱性がないか見て」
> 「他のスキャナの警告から、本物だけを直す順に並べて」
> 「外から触れるのに使っていないコードを洗い出して」
> みたいなセキュリティの確認を
> Claude Codeの中で回せて、スキャンの様子もその場で見える。
> これ、地味に見えてかなり大きい。
> 今まで脆弱性のチェックは、
> スキャナを回す
> 大量の警告を1つずつ読む
> 本物かどうか自分で見きわめる
> 直し方を調べる
> という流れが必要だった。
> でもこれからは、
> プルリクを出す
> ↓
> Claudeのエージェントたちが脆弱性を探して検証
> ↓
> コミットできる直し方の提案、必要ならマージの停止まで
> という流れになる。
> Claude Codeが
> 「書く道具」から
> 「書いたコードを守る道具」に進化してきてる。
> ※手元で回すのは有料プランでOK。Proは /config で Dynamic workflows をオンに。
> ※GitHub Actionsはサブスクのログイン不可で、APIキーかクラウド経由が必要。トークンも多めに使うベータ版。
>
> 公式プラグインには、ほかにもレビューやコードのお掃除など実務で効くものが揃ってる。
> どれから入れるかは、プラグイン36選の記事にまとめてあります👇

## 번역 (전문)

> 【속보｜Claude Code의 공식 보안 플러그인】
> Claude Code의 공식 플러그인 「Claude Security」가
> GitHub Actions에서 동작하게 되었습니다😳
> PR마다 취약점을 찾아 고치는 방법을 내고, 위험하면 머지를 멈출 수도 있습니다.
> 넣는 방법도 간단👇
> Claude Code를 열고 이걸 붙여 넣기만 하면 됩니다.
> /plugin install claude-security@claude-plugins-official
> 그다음, Claude Code 안에서
> /claude-security
> 라고 입력하고 「Scan codebase」를 고릅니다.
> 고치는 방법이 필요할 때는 이걸.
> 다시 /claude-security →「Suggest patches」
> 이렇게 하면 예를 들어,
> 「이 브랜치의 변경에 취약점이 없는지 봐 줘」
> 「다른 스캐너의 경고 중에서 진짜만 고치는 순서로 늘어놓아 줘」
> 「밖에서 닿을 수 있는데 쓰지 않는 코드를 찾아내 줘」
> 같은 보안 확인을
> Claude Code 안에서 돌릴 수 있고, 스캔하는 모습도 그 자리에서 보입니다.
> 이건 수수해 보이지만 꽤 큽니다.
> 지금까지 취약점 점검은,
> 스캐너를 돌린다
> 대량의 경고를 하나씩 읽는다
> 진짜인지 아닌지 내가 직접 가려낸다
> 고치는 방법을 찾아본다
> 는 흐름이 필요했습니다.
> 하지만 앞으로는,
> PR을 낸다
> ↓
> Claude의 에이전트들이 취약점을 찾아 검증한다
> ↓
> 커밋할 수 있는 수정안 제안, 필요하면 머지 정지까지
> 라는 흐름이 됩니다.
> Claude Code가
> 「쓰는 도구」에서
> 「쓴 코드를 지키는 도구」로 진화해 오고 있습니다.
> ※손에서 돌리는 건 유료 플랜이면 OK. Pro는 /config에서 Dynamic workflows를 켜기.
> ※GitHub Actions는 구독 로그인이 안 되고, API 키나 클라우드 경유가 필요. 토큰도 넉넉히 쓰는 베타판.
>
> 공식 플러그인에는 그 밖에도 리뷰나 코드 청소 같은 실무에 먹히는 것들이 갖춰져 있습니다.
> 어디서부터 넣을지는 플러그인 36선 기사에 정리해 두었습니다👇

---

## 확인한 것과 원문 주장의 대조

원문의 각 주장을 공식 문서·저장소·1차 발표와 맞춰 본 결과다.

| 원문 주장 | 확인 결과 | 근거 |
| --- | --- | --- |
| 공식 플러그인 「Claude Security」가 GitHub Actions에서 동작 | **사실** | 저장소에 `plugins/claude-security/action.yml`이 있고, 2026-11-24 20:54 UTC v0.13.0 머지 커밋(`d0d51428`, PR #7217)에 들어왔다. 플러그인 버전은 지금 0.13.1. 문서에 「Scan pull requests in GitHub Actions」 절이 따로 있다. Anthropic 발표는 2026-11-30 |
| PR마다 취약점을 찾아 수정안을 내고, 위험하면 머지 정지 | **사실, 단 조건부** | 액션은 PR 변경분을 스캔해 코멘트 리뷰 1건을 남긴다(승인·변경 요청은 하지 않는다). 머지를 막으려면 그 잡을 필수 상태 검사(required status check)로 지정해야 하고, 기본 `fail_on`은 CRITICAL/HIGH다 |
| `/plugin install claude-security@claude-plugins-official` | **사실** | 공식 문서의 설치 절차와 같다. 다만 같은 세션에서 바로 쓰려면 `/reload-plugins`가 필요하고, 마켓이 없으면 `/plugin marketplace add anthropics/claude-plugins-official`을 먼저 해야 한다(원문에는 빠짐) |
| `/claude-security` → 「Scan codebase」, 다시 「Suggest patches」 | **사실** | 메뉴에 Scan codebase · Scan changes · Vulnerability Triage · Suggest patches 네 가지가 있다 |
| 손에서 돌리는 건 유료 플랜으로 OK, Pro는 `/config`에서 Dynamic workflows를 켜기 | **사실** | 문서 전제조건이 "유료 플랜, Anthropic API 접근, 또는 서드파티 프로바이더"이고, "On Pro, turn them on from the Dynamic workflows row in `/config`"라고 적혀 있다. Python 3.9+도 필요하다 |
| GitHub Actions는 구독 로그인 불가, API 키나 클라우드 경유 필요 | **사실** | 액션 입력에 구독 토큰이 없다("The action takes no Claude subscription token"). Anthropic API 키, 워크로드 아이덴티티 페더레이션, Bedrock·Vertex(Google Cloud Agent Platform)·Foundry, 모델 게이트웨이 중 하나를 쓴다 |
| "토큰도 넉넉히 쓰는 베타판" | **사실, 베타 범위는 플러그인 전체** | @ClaudeDevs 후속 게시물이 "The plugin is in beta on paid plans, the Claude API, and cloud providers. Scans can use a lot of tokens"라고 밝힌다. 토큰 소모는 문서에도 여러 번 명시된다 |
| 공식 플러그인에 리뷰·코드 정리 같은 것도 있다 | **사실** | 저장소 `plugins/`에 `code-review`, `code-simplifier`, `pr-review-toolkit`, `security-guidance`, `feature-dev`, `commit-commands` 등 43개 디렉터리. 카탈로그(`marketplace.json`) 전체 항목은 316개(2026-12-02 확인) |
| 플러그인 36선 기사 | 링크는 **사실**, 본문은 **미확인** | 인용된 X 아티클은 같은 계정이 2026-04-29에 올린 「Claude Codeプラグイン完全ガイド——9,000件から厳選した36選」. X 로그인 벽에 막혀 본문은 읽지 못했고, 제목과 게시일, 외부 소개 글의 요약까지만 확인했다 |

---

## 두 명령이 실제로 하는 일

원문은 "붙여 넣기만 하면 된다"고 하지만, 실제 절차와 조건은 문서에 더 구체적으로 적혀 있다.

### 1. 설치

    /plugin install claude-security@claude-plugins-official
    /reload-plugins

설치하면 설치 범위(scope)를 고르는 화면이 열린다. 모든 프로젝트에 두려면 user 스코프를 고른다. 설치는 마켓 카탈로그의 `claude-security` 항목을 따르고, 이 항목은 `source: "./plugins/claude-security"`로 저장소 안의 디렉터리를 가리킨다.

### 2. `/claude-security` 메뉴의 네 가지 작업

| 작업 | 스캔 대상 |
| --- | --- |
| **Scan codebase** | 저장소 전체, 또는 지정한 일부 |
| **Scan changes** | 이 브랜치의 커밋된 diff, PR의 diff(브랜치 체크아웃), 체크아웃한 커밋 |
| **Vulnerability Triage** | 이미 갖고 있는 지적 목록(SARIF 2.1.0 파일, 또는 이전 스캔의 결과 폴더) |
| **Suggest patches** | 리포트의 지적을 패치 파일로 만든다 |

메뉴를 거치지 않고 `/claude-security scan my branch at high`처럼 작업을 바로 붙여도 되고, "이 브랜치의 변경에 취약점이 없는지 봐 줘" 같은 평문 요청도 받는다.

### 3. 스캔 깊이(scan effort)

| 깊이 | 코드베이스 스캔이 하는 일 |
| --- | --- |
| `low` | 대상 전체에 리서처 1명 |
| `medium`(기본) | 1만 파일을 넘으면 최대 48개 컴포넌트를 골라 각각 리서처 1명, 그 밖의 파일은 추가 패스 |
| `high` | 컴포넌트를 최대 2배(상한 48개)로, 각 컴포넌트에 리서처 2명, 컴포넌트 경계를 잇는 패스 추가 |

변경 스캔은 diff에만 적용되고, 변경과 무관한 기존 결함은 코드베이스 스캔으로 넘긴다. 더 세게 보려면 `--change-scan-effort high`를 붙이는데, 비용이 몇 배가 된다.

### 4. 결과물

스캔을 시작한 폴더에 `CLAUDE-SECURITY-<타임스탬프>/` 디렉터리가 생기고 그 안에 네 파일이 남는다.

- `CLAUDE-SECURITY-RESULTS.md` — 사람이 읽는 리포트. 지적마다 영향, 익스플로잇 시나리오, 전제조건, 심각도(CRITICAL/HIGH/MEDIUM/LOW·CVSS v4.0 정성 척도 준용), 신뢰도, 권고
- `CLAUDE-SECURITY-RESULTS.jsonl` — 같은 내용을 한 줄에 하나씩. 스캔이 바뀌어도 유지되는 `claudeSecurityPluginFindingId`가 붙는다
- `CLAUDE-SECURITY-RESULTS.sarif` — SARIF 2.1.0. GitHub 코드 스캐닝·IDE 뷰어가 읽는다
- `CLAUDE-SECURITY-REVISION-<sha12>.json` — 어떤 커밋을, 어떤 깊이로, 얼마나 검증했는지 남기는 스탬프

리포트를 다 쓰면 에이전트가 리포트·JSONL·SARIF에 나온 자격증명 값을 `[REDACTED]`로 바꾼다. 다만 문서 스스로 "모델의 최선 노력이지 보장은 아니다"라고 적는다. 디렉터리에는 자체 `.gitignore`가 들어가 `git add`에 휩쓸리지 않는다.

### 5. 고치는 흐름

`Suggest patches`는 리포트의 지적을 패치 파일로 만든다. 조건과 한계가 분명하다.

- 리포트가 스캔한 커밋이 현재 히스토리에 있어야 한다. 아니면 새 스캔을 권한다
- 패치는 저장소의 스크래치 사본에서 만들어지고, 작성자와 독립된 에이전트가 검토한다
- 검토가 ① 그 지적 하나를 해결했는지 ② 새 취약점을 넣지 않았는지 ③ 그 밖의 동작을 바꾸지 않았는지 세 가지를 보증하지 못하면 패치 대신 이유를 적은 짧은 노트가 나온다
- 패치는 적용·커밋·푸시를 대신 해 주지 않는다. `patches/F<n>.patch`와 설명 노트만 남는다

---

## 로컬 세션과 GitHub Actions의 차이

원문이 짚은 두 갈래를 문서 기준으로 정리하면 이렇다.

| 항목 | Claude Code 세션(로컬) | GitHub Actions |
| --- | --- | --- |
| 인증 | 세션 로그인(유료 플랜·API·서드파티) | **구독 로그인 불가.** API 키(워크스페이스 스코프 필수), 워크로드 아이덴티티 페더레이션, Bedrock/Vertex/Foundry, 모델 게이트웨이 |
| 과금 | 내 사용량 | 잡의 모델 자격증명 소유 계정 |
| 실행 환경 | 세션 권한 그대로. 스캔 자체 격리는 없음(리눅스면 샌드박스 옵션) | GitHub 호스팅 리눅스 러너(`ubuntu-24.04`)만. GHE.com·GitHub Enterprise Server 미지원. 액션은 `sudo`로 돌아 릴리스 커밋 고정을 권고 |
| 스캔 단위 | 전체/일부 코드베이스, 브랜치·PR·커밋 diff, 트리아지 | PR 변경분(필수), 또는 스케줄·수동 실행으로 전체 리포 |
| 결과가 보이는 곳 | 로컬 `CLAUDE-SECURITY-*/` 디렉터리, 터미널 라이브 뷰 | PR 코멘트 리뷰 + 제안 수정, 잡 서머리, 아티팩트, (옵션) 코드 스캐닝 알림 |
| 머지 차단 | 없음(내가 판단) | 필수 상태 검사로 지정했을 때만. 기본 `fail_on: high` |
| 트리거 제약 | 없음 | merge queue·push 이벤트 미지원. fork PR은 기본 실패 |
| 비용 감각 | 리포 크기·깊이·모델에 비례 | PR 스캔은 분~수십 분, 전체 리포 스캔은 분~수 시간. 잡 타임아웃 기본 240분(스케줄 샘플 360분) |

---

## 붙이는 방법 — 공식 샘플 워크플로

### PR 리뷰

`.github/workflows/claude-security.yml`로 저장한다.

```yaml
name: Claude Security plugin

on:
  pull_request:
    types: [opened, synchronize, reopened, ready_for_review, edited]

permissions:
  actions: read
  contents: read
  pull-requests: write

concurrency:
  group: claude-security-${{ github.event.pull_request.number || github.ref }}
  cancel-in-progress: ${{ github.event.action != 'edited' || github.event.changes.base != null }}

jobs:
  claude-security:
    if: >-
      github.event_name != 'merge_group'
      && (github.actor != 'dependabot[bot]'
      || github.event.pull_request.head.repo.full_name != github.repository)
    runs-on: ubuntu-24.04
    timeout-minutes: 240
    outputs:
      report: ${{ steps.claude-security.outputs.report }}
    steps: &steps
      - uses: actions/checkout@v5
        with:
          ref: ${{ github.event.pull_request.head.sha }}
          fetch-depth: 0
          persist-credentials: false

      - id: claude-security
        uses: anthropics/claude-plugins-official/plugins/claude-security
        with:
          anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
          suggest_patches: later
          report: ${{ needs.claude-security.outputs.report }}
          # fail_on: medium
          # change_scan_effort: high
          # scan_drafts: "true"
          # model: opus
          # fast_mode: "true"

      - name: Receipt ${{ steps.claude-security.outputs.receipt }}
        if: always()
        run: "true"

  claude-security-fixes:
    needs: claude-security
    if: ${{ !cancelled() && needs.claude-security.outputs.report != '' }}
    runs-on: ubuntu-24.04
    timeout-minutes: 240
    steps: *steps
```

앞의 잡이 스캔과 리뷰를, 뒤의 잡이 제안 수정(패치)을 맡는다. 문서 기준으로 작은 PR이면 첫 리뷰 뒤 9~13분에 두 번째 리뷰가 붙는다.

### 스케줄 전체 스캔

`.github/workflows/claude-security-scheduled.yml`로 따로 둔다. 잡 이름을 PR 쪽과 다르게 두는 것이 규칙이다.

```yaml
name: Claude Security plugin (scheduled)

on:
  schedule:
    - cron: "23 4 * * 1" # 매주 월요일 04:23 UTC
  workflow_dispatch:

permissions:
  contents: read

jobs:
  claude-security-scheduled:
    runs-on: ubuntu-24.04
    timeout-minutes: 360
    steps:
      - uses: actions/checkout@v5
        with:
          fetch-depth: 0
          persist-credentials: false

      - uses: anthropics/claude-plugins-official/plugins/claude-security
        with:
          anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
          model: opus
          # scan_effort: low
          # scheduled_fail_on: never
```

전체 리포 스캔은 결과가 잡 서머리에만 남고 제안 수정은 붙지 않는다. 기본 모델이 Fable이라 문서도 샘플에서 Opus로 낮추라고 권한다.

### 주요 입력값

| 입력 | 하는 일 | 기본값 |
| --- | --- | --- |
| `fail_on` | 어떤 지적에서 잡을 실패시킬지: `confident-high` / `high` / `medium` / `any` / `never` | `high` |
| `suggest_patches` | `false`면 제안 수정 생략, `later`면 두 번째 잡으로 미룸 | `true` |
| `scan_effort` | `low` / `medium` / `high` | `medium` |
| `change_scan_effort` | PR 변경분을 더 세게(`high`) | `low` |
| `model` | 스캔 모델. 기본은 `fable` | `fable` |
| `scan_agents` | 동시에 돌릴 스캔 에이전트 수(1~256) | `8` |
| `dangerously_scan_external_branches` | fork 등 외부 브랜치도 스캔 | `false` |
| `allowed_bots` | 스캔을 시작할 수 있는 앱·봇 | 없음 |

---

## 공식 문서가 붙인 단서

문서가 굵게 경고하는 부분이라 그대로 옮겨 둔다.

- **푸시 권한이 있는 사람을 모두 신뢰하는 저장소에서만 쓴다.** PR 본문·코드에 글을 넣을 수 있는 사람은 스캔을 조종해 그 코드를 실행시키고 잡의 자격증명으로 모델 요청을 보내게 할 수 있다.
- **공개 저장소에서는 리뷰·잡 서머리·리포트 아티팩트가 아직 안 고친 취약점을 드러낼 수 있다.** 그럴 때는 세션에서 스캔하라고 권한다.
- merge queue·push 이벤트는 미지원, fork PR은 기본 실패.
- 스캔은 샌드박스에서 돌아 네트워크·`sudo`·잡 토큰이 없고, 리포의 Claude Code 설정·훅·스킬·MCP·`CLAUDE.md`를 읽지 않는다. `Read` 거부 규칙을 지키려면 `claude_args`로 넘겨야 한다.
- **"깨끗한 리뷰는 결함이 없다는 증명이 아니다."** 스캔은 비결정적이라 같은 코드를 두 번 스캔해도 결과가 달라질 수 있다.
- 액션은 실행 전 과정에 `sudo`를 쓰므로 브랜치가 아니라 릴리스 커밋을 고정해야 한다. 문서가 v0.13.0의 커밋 `d0d514288960e7a78e1a76e4a3ec694416458726`을 안내한다.

---

## 활용 메모

- **지금 계정으로 바로 붙일 수 있는 것은 아니다.** 로컬 스캔은 유료 플랜(또는 API·서드파티)이 전제이고, GitHub Actions 쪽은 구독 로그인 자체가 없다. 지금 쓰는 플랜이 Free라면 로컬 스캔도 전제조건에 걸린다. 붙이려면 Anthropic API 키를 따로 만들고, 그 키의 과금을 감수해야 한다.
- **무료로 두고 싶으면 로컬 세션 한정으로 쓴다.** Pro 이상으로 올렸을 때 `/config`의 Dynamic workflows를 켜고 `/claude-security scan my branch`로 확인하는 쪽이 과금이 예측 가능하다. 전체 리포 스캔보다 변경 스캔이 훨씬 싸다.
- **공개 저장소에는 붙이지 않는다.** `FLYLIKEB.github.io`처럼 공개된 리포에서는 리뷰 코멘트가 미수정 취약점을 그대로 공개할 수 있다.
- **비공개 개인 프로젝트에서 시험한다면** 첫 주는 `fail_on: never`나 기본 `high`로 관찰만 하고, 비용을 줄이려면 `suggest_patches: false`, 모델은 `opus`, 변경 스캔 깊이는 기본으로 둔다. 제안 수정은 AI가 쓰므로 사람이 읽고 커밋한다.
- **층이 다르다.** `security-guidance` 플러그인은 코드를 쓰는 동안 흔한 결함을 잡고, `code-review`/Code Review는 PR의 정합성·보안을 보고, Claude Security는 저장소·diff를 깊게 도는 다중 에이전트 스캔이다. 기존 `anthropics/claude-code-security-review` 액션(2025-08 공개, 스타 7,234)도 여전히 따로 있고, 플러그인 액션은 그 뒤에 나온 새 경로다.
- **SARIF를 올리면** GitHub 코드 스캐닝 알림으로 누적된다. `security-events: write` 권한과 `github/codeql-action/upload-sarif@v4` 스텝을 더하면 된다.

---

## 한계와 주의

1. **액션을 직접 돌려 보지 않았다.** 워크플로를 실행해 본 결과가 아니라, 저장소의 `action.yml`·`CI.md`, 공식 문서, 1차 발표로 확인한 내용이다. 실제 러너에서의 시간·비용·오탐률은 확인하지 못했다.
2. **인용 아티클 본문은 읽지 못했다.** 「플러그인 36선」 아티클은 X 로그인 벽 뒤에 있어 제목·게시일(2026-04-29)과 외부 소개 글의 요약만 확인했다. 4월 시점 목록이라 지금 카탈로그(316개)와 다르다.
3. **원문의 "베타"는 플러그인 전체에 붙은 표기다.** GitHub Actions 기능만 따로 베타라는 표기는 문서에 없고, Anthropic 발표가 플러그인을 베타로 규정한다.
4. 반응 수치는 2026-12-02 03:40 KST 값이고 이후 변한다. 플러그인 버전·입력값·샘플 워크플로도 업데이트로 바뀔 수 있다.
