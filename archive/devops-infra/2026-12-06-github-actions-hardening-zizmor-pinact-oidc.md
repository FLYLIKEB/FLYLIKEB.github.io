---
image: "https://flylikeb.github.io/archive/assets/covers/devops-infra.webp"
title: "GitHub Actions를 공격면에서 운영 도구로 — zizmor·pinact·harden-runner·actionlint·act, 그리고 OIDC 무키 배포까지"
archive_category: devops-infra
date: 2026-12-06
summary: "워크플로 정적 분석(zizmor)·버전 고정(pinact·lockfile)·러너 EDR(harden-runner)·문법 검사(actionlint)·로컬 실행(act)·OIDC 무키 배포를 2026-12 기준 설정과 함께 정리."
tags: ["GitHub Actions", "CI 보안", "공급망", "OIDC", "zizmor"]
---

# GitHub Actions를 공격면에서 운영 도구로 — zizmor·pinact·harden-runner·actionlint·act, 그리고 OIDC 무키 배포까지

- **조사 목적**: 이제 워크플로 YAML은 사람이 쓰는 파일이 아니라 **에이전트가 자주 쓰는 파일**이다. 바로 그 파일이 배포 권한·클라우드 자격증명·레지스트리 토큰을 쥐고 있다. 앱 코드는 한 줄씩 읽으면서 정작 "배포하는 파일"은 훑기만 하는 순서를 뒤집기 위해, 지금 실제로 쓸 수 있는 검사·고정·관측 도구를 확인했다.
- **확인 시각**: 2026-12-06 (KST). 저장소·스타·릴리스는 `gh api`, 사용법은 각 README와 공식 문서(`docs.zizmor.sh`, GitHub Docs)에서 직접 읽었다.
- **검증 원칙**: 스타 수는 인기일 뿐 안전성이 아니다. 버전·SHA·동작은 확인한 값만 적었고, "커뮤니티 관찰"은 개인 후기로 분리했다.

---

## 3줄 결론

1. **먼저 재고, 그다음 고정한다.** `zizmor`로 워크플로를 정적 분석해 **템플릿 인젝션·자격증명 잔존·과도한 권한**을 찾고, `pinact`로 모든 `uses:`를 커밋 SHA로 고정한다. 2026-10-28부터 GitHub의 **워크플로 의존성 lockfile**이 GA라서, 액션은 lockfile로·재사용 워크플로는 pinact로 나눠 잠그는 조합이 가능해졌다.
2. **실행 시점의 관측을 붙인다.** `step-security/harden-runner`는 러너의 프로세스·네트워크·파일 이벤트를 기록해 **"빌드 중에 어디로 나갔나"**를 남긴다. tj-actions 사고(CVE-2025-30066)도 이런 이그레스 관측으로 드러난 유형이다.
3. **장기 자격증명을 없앤다.** 클라우드 배포는 `id-token: write` + OIDC로 바꾼다. 대신 `sub` 조건을 저장소·브랜치·환경까지 좁히지 않으면, **아무 브랜치나 그 역할을 assume**할 수 있다.

### 한 장 요약 (2026-12-06 조회)

| 도구 | 역할 | 라이선스 | 스타 | 최신 | 비용/제약 |
| --- | --- | --- | --- | --- | --- |
| [zizmor](https://github.com/zizmorcore/zizmor) | 워크플로 정적 분석(+자동 수정 일부) | MIT | 7,251★ | v1.33.1 (2026-11-22) | 오프라인 실행 가능, 일부 감사는 API 토큰 필요 |
| [pinact](https://github.com/suzuki-shunsuke/pinact) | `uses:` SHA 고정·업데이트·검사 | MIT | 1,270★ | v5.0.2 (2026-10-25) | API 호출 시 토큰 권장 |
| [ratchet](https://github.com/sethvargo/ratchet) | 같은 목적의 대안 CLI | Apache-2.0 | 976★ | v0.12.0 (2026-07-18) | 포맷 지원 범위 확인 필요 |
| [harden-runner](https://github.com/step-security/harden-runner) | 러너 EDR(이그레스·파일·프로세스) | Apache-2.0 | 1,314★ | v2.24.0 (2026-12-02) | 무료 티어는 **공개 저장소+GitHub 호스팅 러너만** |
| [actionlint](https://github.com/rhysd/actionlint) | 워크플로 문법·표현식·셸 검사 | MIT | 4,464★ | v1.7.12 (2026-03-30) | 보안 분석 도구는 아님 |
| [act](https://github.com/nektos/act) | 워크플로를 로컬 Docker로 실행 | MIT | 72,884★ | v0.2.99 (2026-11-28) | 러너 환경과 100% 동일하지 않음 |
| [claude-code-action](https://github.com/anthropics/claude-code-action) | PR/이슈에서 AI 코드 작업 | MIT | 10,218★ | v1 (2025-08-26) | 모델 비용, 권한 설계 필요 |
| [pr-agent](https://github.com/The-PR-Agent/pr-agent) | 오픈소스 PR 리뷰 에이전트 | MIT | 16,904★ | v0.51.0 (2026-11-30) | LLM 키 필요, 커뮤니티 유지보수 |

---

## ① 왜 지금 다시 봐야 하나 — tj-actions 사고의 구조

2025년 3월, `tj-actions/changed-files` 액션이 공격받았다. GitHub Advisory **CVE-2025-30066**(High, CWE-506)의 내용을 요약하면 이렇다.

- **버전 태그가 소급해서 바뀌었다.** `v1.0.0`, `v35.7.7-sec`, `v44.5.1` 같은 태그가 악성 커밋(`0e58ed86…`)을 가리키도록 수정됐다.
- 악성 스크립트는 **러너 프로세스 메모리에서 시크릿을 긁어 base64로 인코딩해 빌드 로그에 찍었다.** 공개 저장소의 로그는 누구나 본다.
- 영향 저장소는 **23,000개 이상**으로 집계됐고, 패치는 **v46.0.1**.
- 이 사고는 **CISA Known Exploited Vulnerabilities 카탈로그**에 올랐다.

여기서 배울 것은 "tj-actions를 쓰지 말자"가 아니다. ① **태그는 고정이 아니다**(`@v4`는 안전한 참조가 아니다). ② **시크릿은 로그로 샐 수 있다**. ③ **이그레스 관측이 있으면 탐지된다**(StepSecurity는 `gist.githubusercontent.com`으로의 비정상 요청으로 잡았다). 이 세 가지가 아래 도구들의 존재 이유다.

---

## ② zizmor — YAML을 "코드처럼" 감사한다

- 저장소: [zizmorcore/zizmor](https://github.com/zizmorcore/zizmor) · **MIT** · **7,251★** · 최신 **v1.33.1**(2026-11-22) · 문서 https://docs.zizmor.sh
- 찾는 것(README): **템플릿 인젝션**(공격자가 제어하는 값이 셸로 들어가는 문제), **자격증명 잔존·유출**(`persist-credentials`), **과도한 권한**, **위조 커밋·혼동 가능한 git 참조** 등. GitHub Actions뿐 아니라 Dependabot·pre-commit 설정도 본다.

**설치·실행** (문서 기준)

```bash
brew install zizmor          # 또는 pipx install zizmor / uvx zizmor / cargo install --locked zizmor
zizmor .github/workflows/    # 워크플로 폴더
zizmor .                     # 저장소 전체(워크플로+액션)
zizmor --offline .github/workflows/     # 네트워크 없이
zizmor --format sarif . > zizmor.sarif  # SARIF
zizmor --min-severity high .
```

**자동 수정**

```bash
zizmor --fix=all .        # experimental. 고칠 수 있는 것만 고친다
```

`--fix`는 실험 기능이고, **고칠 수 있는 것만** 고친다. 위 X 후기(@ReignSwords)에 따르면 `persist-credentials`·템플릿 인젝션 같은 기계적 수정은 자동으로 했지만, **미고정 액션 4건과 권한 블록은 "추측하지 않고" 그대로 두었다**고 한다. 즉 버전 고정·권한 설계는 여전히 사람 몫이다.

**CI에 넣기** (공식 액션 README 예시, 간단히)

```yaml
name: zizmor
on: [push, pull_request]
permissions: {}
jobs:
  zizmor:
    runs-on: ubuntu-latest
    permissions:
      security-events: write   # Advanced Security 연동 시
      contents: read
    steps:
      - uses: actions/checkout@<SHA> # v7 계열
        with: { persist-credentials: false }
      - uses: zizmorcore/zizmor-action@<SHA>   # v0.9.2 (2026-11-24)
```

> 액션 README는 `zizmor-action`을 **"early development, backwards incompatible changes may be made"**라고 표시한다. 버전을 SHA로 고정하고 릴리스 노트를 본다.

**실제로 돌려 본 사람의 수치(커뮤니티 관찰, 사실 아님)**: X의 @ReignSwords는 2026-12-05 "워크플로 4개, 575줄, 0.29초, 업로드·계정 없음"으로 돌려 **8건**(미고정 액션 4, 자격증명 잔존 2, 과도한 권한 1, 템플릿 인젝션 1)이 나왔고, `--fix=all`이 3건을 고쳤으며, `auditor` 페르소나는 같은 저장소에서 **42건**을 냈다고 적었다(https://x.com/ReignSwords/status/2129245503116505406). 개인 측정이지만 "기본 모드 결과만 보고 끝내지 말고, 필요한 만큼만 페르소나를 올려라"는 감각을 준다.

**주의**: `auditor`/`pedantic`은 노이즈가 급증한다. 팀이 감당할 수 있는 등급(`--min-severity`, `--min-confidence`)을 정하고, 예외는 `# zizmor: ignore[rule]` 주석이나 `zizmor.yml`로 **이유를 남겨** 무시한다.

---

## ③ pinact — `uses:`를 SHA로, 그리고 lockfile 시대의 역할

- 저장소: [suzuki-shunsuke/pinact](https://github.com/suzuki-shunsuke/pinact) · **MIT** · **1,270★** · 최신 **v5.0.2**(2026-10-25)
- 대안: [sethvargo/ratchet](https://github.com/sethvargo/ratchet)(Apache-2.0, 976★, v0.12.0).

```bash
pinact run                 # 워크플로·액션 파일의 uses:를 SHA로 고정(주석에 태그 유지)
pinact run --check         # 고치지 않고 검사만 (CI용, 비0 종료)
pinact run --no-api        # GitHub API 없이 오프라인 검사
pinact init                # 설정 파일 생성(선택)
```

예시 변화(README):

```diff
-      - uses: actions/setup-go@v4
+      - uses: actions/setup-go@7b8cf10d4e4a01d4992d18a89f4d7dc5a3e6d6f4 # v4.3.0
```

**2026년의 변화 — 워크플로 lockfile GA (2026-10-28)**
GitHub Changelog에 따르면 lockfile이 **GA**가 됐다. `gh actions-lock` 확장으로 `.github/workflows/actions.lock`을 만들면, 워크플로에는 읽기 쉬운 태그를 두고 **실행은 잠긴 커밋**으로 된다. Dependabot이 액션 업데이트 PR을 열 때 lockfile 항목도 같이 갱신한다.

**중요한 구멍**: lockfile은 **재사용 워크플로(`jobs.<job>.uses`)를 고정하지 않는다**(pinact README가 GitHub 문서를 인용해 명시). 그래서 2026년의 실무 조합은 이렇다.

- 액션 → **lockfile**(또는 pinact)
- 재사용 워크플로 → **pinact**(전체 SHA)
- 그리고 CI에서 `pinact run --check`로 "새로 추가된 미고정 참조"를 막는다.

**주의**: Dependabot과 pinact가 서로를 덮어쓰는 충돌이 난다. 한쪽을 정본으로 정하고(예: Dependabot이 버전 올림 → pinact가 SHA 재고정), PR에서 자동 포맷을 맞춘다.

---

## ④ harden-runner — 러너에서 "무슨 일이 일어났는지" 남긴다

- 저장소: [step-security/harden-runner](https://github.com/step-security/harden-runner) · **Apache-2.0** · **1,314★** · 최신 **v2.24.0**(2026-12-02)
- 동작: 각 job의 **첫 스텝**으로 넣으면 러너의 네트워크·파일·프로세스 이벤트를 기록하고, 각 이벤트를 워크플로 실행과 연결해 보여준다. `egress-policy: block`으로 가면 허용 목록 외 통신을 막는다.

```yaml
steps:
  - name: Harden Runner
    uses: step-security/harden-runner@a0aec960f8e7f7f2a0335a089fb53d28a4bedeab # v2.24.0
    with:
      egress-policy: audit        # 처음엔 audit, 안정되면 block
      # allowed-endpoints: |      # block으로 갈 때
      #   github.com:443
      #   registry.npmjs.org:443
```

**비용 구조(README 명시)**: Community 티어는 **공개 저장소 + GitHub 호스팅 러너**에서 무료. 비공개 저장소와 self-hosted(ARC 포함)는 Enterprise. 즉 **비공개 저장소에서는 그냥 못 쓴다**는 뜻이므로, 도입 전에 라이선스를 확인한다.

**읽는 법**: 첫 주는 `audit`으로 두고 **"예상하지 못한 도메인"**만 본다. `block`은 허용 목록을 다 채운 뒤에. (npm·pip·도커 레지스트리·클라우드 API가 전부 목록에 들어가야 해서, 성급히 켜면 빌드가 멈춘다.)

**부가 기능**: `secure-registry: true`는 새로 배포된 패키지에 **쿨다운**을 걸고 알려진 오염 패키지를 차단하는 SaaS 레지스트리와 연동한다(Community 티어 포함, 공개 저장소 기준). 사내 패키지 프록시가 이미 있으면 중복일 수 있다.

---

## ⑤ actionlint — 보안이 아니라 "문법과 셸"을 잡는다

- 저장소: [rhysd/actionlint](https://github.com/rhysd/actionlint) · **MIT** · **4,464★** · 최신 **v1.7.12**(2026-03-30)

```bash
brew install actionlint       # 또는 go install github.com/rhysd/actionlint/cmd/actionlint@latest
actionlint
actionlint -shellcheck= -pyflakes=    # 외부 검사기 끄기
```

- 잡는 것: 존재하지 않는 컨텍스트/표현식, 잘못된 `needs`/`if`, 매트릭스 조합 오류, **`run:` 안의 셸 스크립트 문제(shellcheck)**, 파이썬 인라인(pyflakes).
- 못 잡는 것: 권한 과다, SHA 미고정, 템플릿 인젝션의 **보안 의미**. 그건 zizmor의 몫이다.
- 실무: **pre-commit + CI 둘 다**. 에이전트가 만든 YAML은 문법 오류로도 자주 죽는다.

---

## ⑥ act — 푸시하기 전에 로컬에서 돌린다

- 저장소: [nektos/act](https://github.com/nektos/act) · **MIT** · **72,884★** · 최신 **v0.2.99**(2026-11-28)

```bash
brew install act
act -l                       # 워크플로/잡 목록
act pull_request             # PR 이벤트로 실행
act -j test -s GITHUB_TOKEN=... 
```

- 강점: 워크플로 수정 → 푸시 → CI 대기 사이클을 없앤다. Docker만 있으면 된다.
- **한계(README 성격상 명확)**: GitHub 호스팅 러너의 이미지·도구·권한을 **완전히 재현하지 않는다.** `GITHUB_TOKEN` 권한, OIDC(`id-token`), 캐시 서비스, 아티팩트, 환경 보호 규칙은 로컬에서 재현되지 않는다. → **"스크립트가 도는지"**를 확인하는 용도이고, "배포가 정확히 되는지"는 아니다.
- 시크릿: `-s KEY=VALUE` 또는 `.secrets` 파일. **실제 시크릿을 로컬 파일에 두지 않는다**(테스트용 더미).

---

## ⑦ OIDC — 장기 키를 지우고, 조건을 좁힌다

GitHub Docs(AWS 예시) 기준 최소 형태:

```yaml
permissions:
  id-token: write     # OIDC JWT 요청
  contents: read
jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: production        # 환경 보호 규칙과 함께
    steps:
      - uses: actions/checkout@<SHA>
      - uses: aws-actions/configure-aws-credentials@<SHA>
        with:
          role-to-assume: arn:aws:iam::123456789012:role/deploy
          aws-region: ap-northeast-2
```

**여기서 대부분이 틀리는 부분**: 신뢰 정책의 `sub` 조건.

```json
"Condition": {
  "StringEquals": {
    "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
    "token.actions.githubusercontent.com:sub": "repo:org/repo:environment:production"
  }
}
```

- `repo:org/repo:*`처럼 와일드카드로 두면 **모든 브랜치·PR 워크플로**가 그 역할을 assume할 수 있다. PR에서 워크플로를 고칠 수 있는 사람은 곧 배포 권한을 갖는다.
- **2026-07-15 이후 생성된 저장소**(또는 immutable subject claims를 켠 저장소)는 `sub`에 **소유자·저장소 ID**가 들어간다: `repo:org@123456/repo@456789:ref:refs/heads/main`. 기존 정책을 복사해 오면 매칭이 안 된다.
- 환경을 쓰면 `sub`가 `...:environment:<이름>`이 된다. **Environment에 required reviewers·브랜치 제한을 걸어야** 그 조건이 의미를 갖는다.

**함께 볼 것**: `id-token: write`는 그 자체로 리소스 쓰기 권한이 아니다(문서 명시). 권한은 **역할 정책**에서 온다. 그래서 "OIDC로 바꿨으니 안전"이 아니라, **역할이 할 수 있는 일을 줄이는 것**이 본체다.

---

## ⑧ 권한·트리거 체크리스트 (도구가 대신 못 하는 것)

1. **`permissions:`를 워크플로 최상단에서 `{}`로 시작**하고 job마다 필요한 것만 준다. `contents: write`가 정말 필요한가?
2. **`pull_request_target`은 기본적으로 위험**하다. 베이스 저장소 권한으로 실행되면서 PR 코드를 체크아웃하면, 악성 PR이 시크릿을 읽는다. 꼭 필요하면 **레이블/승인 후 실행** + 체크아웃은 base 커밋으로.
3. **`persist-credentials: false`** — `actions/checkout`이 git 토큰을 디스크에 남기지 않게.
4. **캐시는 코드 실행 경로다.** 신뢰할 수 없는 PR이 캐시를 쓰지 못하게 하고, 캐시 키에 브랜치·락파일 해시를 넣는다.
5. **아티팩트에 시크릿을 넣지 않는다.** 로그 마스킹은 문자열 매칭이라 우회된다.
6. **`timeout-minutes`** 를 잡는다. 무한 대기는 비용이고, 공격자가 노리는 상태다.
7. **`concurrency`** 로 같은 환경 배포를 직렬화한다(중복 배포 방지).
8. **재사용 워크플로도 SHA로.** lockfile이 못 잡는 영역이다.

---

## ⑨ AI PR 리뷰를 붙인다면

두 가지가 현실적인 선택지다. 둘 다 **LLM 비용**과 **권한 설계**가 본체다.

**claude-code-action** (MIT, 10,218★, 태그 `v1`) — `@claude` 멘션·이슈 할당·명시 프롬프트에 반응해 질문 답변과 코드 수정까지 한다. README의 설치 경로는 Claude Code에서 `/install-github-app`(저장소 관리자 권한 필요). 리뷰만 시키려면 프롬프트를 리뷰로 고정하고 `contents: read` + `pull-requests: write` 정도로 시작한다.

**pr-agent** (MIT, 16,904★, v0.51.0) — 오픈소스 PR 리뷰 에이전트. README 예시:

{% raw %}
```yaml
on:
  pull_request:
    types: [opened, synchronize]
jobs:
  pr_agent_job:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      issues: write
      pull-requests: write
    steps:
      - uses: the-pr-agent/pr-agent@main
        env:
          OPENAI_KEY: ${{ secrets.OPENAI_KEY }}
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```
{% endraw %}

> 예시가 `@main`이다. **운영 워크플로에는 SHA로 고정**한다. 그리고 `OPENAI_KEY`가 있는 job은 **외부 PR 코드를 실행하지 않도록** 분리한다(리뷰 job과 테스트 job을 같은 워크플로에 두지 않는 편이 안전).

**공통 주의**: AI 리뷰는 ① 결과가 확률적이고 ② 악성 diff의 문장에 영향받을 수 있다. **차단 게이트가 아니라 사람 리뷰의 앞단 필터**로 둔다.

---

## ⑩ 재사용 워크플로·매트릭스 실전 메모

- **재사용 워크플로 호출**은 `jobs.<id>.uses: org/repo/.github/workflows/x.yml@<SHA>`. `@v1`은 tj-actions와 같은 방식으로 움직일 수 있다.
- **매트릭스는 실패를 빨리 멈춘다**: `strategy.fail-fast: true`(기본)가 대부분 맞다. 전체 결과를 다 보고 싶을 때만 false.
- **매트릭스 폭발 주의**: OS 3 × 런타임 4 × DB 2 = 24 job. PR마다 24개를 돌리면 대기열이 밀린다. PR은 대표 조합 4개, main은 전체로 나눈다.
- **캐시 키 설계**: `{% raw %}${{ runner.os }}-${{ hashFiles('**/lockfile') }}{% endraw %}` + `restore-keys`로 부분 재사용. 락파일이 바뀌면 새 캐시.
- **`workflow_dispatch` 입력 검증**: 입력값이 `run:`으로 들어가면 템플릿 인젝션이다. `env:`로 넘기고 셸에서 `"$VAR"`로 받는다.

---

## 참고 링크

- zizmor — https://github.com/zizmorcore/zizmor · https://docs.zizmor.sh · 액션: https://github.com/zizmorcore/zizmor-action
- pinact — https://github.com/suzuki-shunsuke/pinact · 락파일: https://docs.github.com/en/enterprise-cloud@latest/actions/concepts/security/workflow-dependency-lockfiles
- GitHub Changelog(lockfile GA, 2026-10-28) — https://github.blog/changelog/2026-10-28-github-actions-workflow-lockfiles-are-generally-available/
- harden-runner — https://github.com/step-security/harden-runner
- actionlint — https://github.com/rhysd/actionlint
- act — https://github.com/nektos/act · https://nektosact.com
- CVE-2025-30066 — https://github.com/advisories/GHSA-mrrh-fwg8-r2c3
- OIDC(AWS) — https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws
- claude-code-action — https://github.com/anthropics/claude-code-action
- pr-agent — https://github.com/The-PR-Agent/pr-agent
