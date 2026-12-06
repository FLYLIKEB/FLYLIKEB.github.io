---
image: "https://flylikeb.github.io/archive/assets/covers/review-security.webp"
title: "AI가 쓴 코드에서 비밀키부터 컨테이너 CVE까지 — gitleaks·TruffleHog·Trivy·Semgrep·OSV-Scanner·Scorecard를 실제로 붙이는 순서"
archive_category: review-security
date: 2026-12-06
summary: "시크릿·의존성·컨테이너·코드·저장소 위생을 나눠 맡는 스캐너 6종의 2026-12 기준 저장소·라이선스·설치 명령·CI 설정과, 각 도구가 실제로 놓치는 것."
tags: ["보안", "시크릿 스캔", "SAST", "SCA", "GitHub Actions"]
---

# AI가 쓴 코드에서 비밀키부터 컨테이너 CVE까지 — gitleaks·TruffleHog·Trivy·Semgrep·OSV-Scanner·Scorecard를 실제로 붙이는 순서

- **조사 목적**: AI 코딩 에이전트가 만든 코드가 PR로 올라오는 속도가 사람이 읽는 속도보다 빨라졌다. 그때 "보안 점검"을 에이전트에게 다시 시키는 것과, **정해진 검사기가 정해진 규칙으로 매번 같은 방식으로 보는 것**은 다르다. 이 글은 후자를 위해 실제로 붙일 수 있는 스캐너 6종을 골라, 저장소·라이선스·스타 수·최신 릴리스·설치 명령·CI 설정·한계를 직접 확인한 대로 적었다.
- **확인 시각**: 2026-12-06 (KST). 스타 수·마지막 푸시·최신 릴리스는 `gh api`로 GitHub에서 받은 값이고(하루에도 바뀐다), 명령·옵션은 각 저장소 README와 공식 문서에서 직접 읽었다.
- **표기 원칙**: 스타 수는 품질 지표가 아니다. 특히 보안 도구는 스타가 적어도 실무에서 더 많이 쓰이는 경우가 많다. 그래서 스타 옆에 **유지보수 상태·라이선스·마지막 릴리스**를 같이 적었다.
- **검증 원칙**: 확인되지 않은 링크·수치·기능은 쓰지 않았다. "커뮤니티 관찰"로 표시한 것은 개인 후기이고 벤치마크가 아니다. 도구를 설치해 직접 돌려 본 결과는 아니다 — README·공식 문서·릴리스 노트에서 확인한 동작만 사실로 적었다.

---

## 3줄 결론

1. **먼저 시크릿, 그다음 의존성, 마지막에 코드·컨테이너·저장소 위생.** 유출된 키는 커밋 한 번으로 이미 끝난 사고다. 반면 의존성 CVE·코드 패턴은 고칠 시간이 있다. 순서를 바꾸면 "노이즈가 많아서 끈 도구"만 남는다.
2. **한 도구로 다 하려 하지 않는다.** Trivy가 시크릿·의존성·IaC를 다 훑을 수 있다고 해도, 시크릿은 커밋 히스토리와 검증(verify)이 핵심이라 gitleaks·TruffleHog가 낫고, 코드 패턴은 Semgrep이, "이 저장소가 애초에 안전하게 운영되는가"는 Scorecard가 본다. 겹치는 부분은 **한 곳만 차단(blocking)**하고 나머지는 보고용으로 둔다.
3. **2026년의 새 변수 두 가지.** ① gitleaks는 README에 **"기능 개발 종료, 앞으로 보안 패치만"**을 명시하고 후속 프로젝트(Betterleaks)로 초점을 옮겼다. ② Trivy는 **v0.69.4 악성 릴리스 사건**이 있었다(StepSecurity 블로그가 harden-runner 탐지 사례로 공개). 보안 도구 자체도 공급망 대상이라는 뜻이라, 버전은 태그가 아니라 **다이제스트/커밋으로 고정**한다.

### 한 장 요약 (2026-12-06 조회)

| 도구 | 맡는 일 | 라이선스 | 스타 | 최신 릴리스 | 이 도구가 못 하는 것 |
| --- | --- | --- | --- | --- | --- |
| [gitleaks](https://github.com/gitleaks/gitleaks) | git 히스토리·디렉터리·stdin 시크릿 탐지 | MIT | 31,588★ | v8.30.1 (2026-03-21) | 키가 **아직 유효한지** 검증하지 않음. 기능 개발 종료 선언 |
| [TruffleHog](https://github.com/trufflesecurity/trufflehog) | 시크릿 탐지 + **실제 유효성 검증** | AGPL-3.0 | 29,883★ | v3.100.1 (2026-11-23) | AGPL — 제품에 임베드할 때 조건 검토 필요 |
| [Trivy](https://github.com/aquasecurity/trivy) | 컨테이너·파일시스템·IaC·SBOM | Apache-2.0 | 40,052★ | v0.77.0 (2026-12-01) | 코드의 비즈니스 로직 결함은 못 봄 |
| [Semgrep](https://github.com/semgrep/semgrep) | 소스 코드 패턴(SAST) | LGPL-2.1 | 18,210★ | v1.188.0 (2026-12-02) | 규칙을 안 쓰면 "기본 룰"의 한계에 갇힘 |
| [OSV-Scanner](https://github.com/google/osv-scanner) | 의존성·컨테이너 취약점(OSV DB) | Apache-2.0 | 11,716★ | v2.7.1 (2026-11-09) | 실행 중 런타임 탐지 아님(정적 분석) |
| [Scorecard](https://github.com/ossf/scorecard) | 저장소 운영 위생 점수 | Apache-2.0 | 5,902★ | v5.7.0 (2026-11-19) | 내 코드의 취약점을 찾는 도구가 아님 |

보조: [ggshield](https://github.com/GitGuardian/ggshield)(MIT, 2,028★, v1.57.0) · [detect-secrets](https://github.com/Yelp/detect-secrets)(Apache-2.0, 4,686★, 마지막 푸시 2026-04-02) · [Betterleaks](https://github.com/betterleaks/betterleaks)(MIT, 3,224★, v1.10.1).

---

## ① 시크릿 — 커밋되기 전에, 그리고 커밋된 뒤에도

### 1. gitleaks — 사고를 "커밋 직전"에서 막는 쪽

- 저장소: [gitleaks/gitleaks](https://github.com/gitleaks/gitleaks) · **MIT** · **31,588★** · 마지막 푸시 2026-11-25 · 최신 릴리스 **v8.30.1**(2026-03-21)
- 동작: `git log -p`로 **패치 단위**를 훑어 정규식 규칙으로 시크릿을 찾는다. 저장소 히스토리 전체, 특정 커밋 범위, 디렉터리, stdin을 모두 볼 수 있다.
- **중요**: v8.19.0에서 `detect`/`protect` 명령이 숨겨졌다. 2026년 자료에서 `gitleaks detect`를 쓰는 예제를 그대로 복사하면 deprecated 경로를 타게 된다. 지금은 `git`·`dir`·`stdin` 세 가지 모드다.

**설치·실행**

```bash
brew install gitleaks            # macOS
# Docker
docker run -v "$PWD:/repo" zricethezav/gitleaks:latest git /repo --redact -v
```

```bash
gitleaks git -v                          # 현재 디렉터리 git 히스토리
gitleaks git --log-opts="--all commitA..commitB" path/to/repo
gitleaks dir ./src --redact              # 파일 시스템
git diff --staged | gitleaks stdin       # 스테이징 내용만
```

**pre-commit 훅** (README에 있는 그대로)

```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/gitleaks/gitleaks
    rev: v8.30.1
    hooks:
      - id: gitleaks
```

**GitHub Actions** — 액션은 v3가 최신(Node 24 런타임). 조직 저장소는 `GITLEAKS_LICENSE`가 필요하다(개인 계정은 불필요).

{% raw %}
```yaml
name: gitleaks
on: [pull_request, push, workflow_dispatch]
jobs:
  scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
        with: { fetch-depth: 0 }     # 히스토리를 봐야 하므로 0
      - uses: gitleaks/gitleaks-action@v3
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          GITLEAKS_LICENSE: ${{ secrets.GITLEAKS_LICENSE }}
```
{% endraw %}

**주의점**
- `--redact`를 안 붙이면 **탐지된 시크릿이 CI 로그에 그대로 찍힌다.** 기본값이 100% 마스킹이지만, 리포트 파일(`-r`)에도 마스킹이 적용되는지 확인하고 붙인다.
- **"발견"과 "유효함"은 다르다.** gitleaks는 정규식 기반이라 테스트용 더미 키도 잡는다. 그래서 `.gitleaksignore`(커밋별 지문)와 `baseline`(`-b`)으로 이미 아는 것을 빼고, **새로 생긴 것만 실패**시키는 운영이 필요하다.
- README 첫머리에 **"Gitleaks is feature complete. 새 기능은 받지 않고 보안 패치만 낸다. 초점을 Betterleaks로 옮긴다"**고 명시돼 있다. 새 프로젝트라면 [betterleaks](https://github.com/betterleaks/betterleaks)(MIT, 3,224★, v1.10.1)를 같이 비교해 보는 게 맞다. 다만 gitleaks의 규칙 생태계·문서·액션이 여전히 가장 넓다.

### 2. TruffleHog — "그 키, 아직 살아 있나?"를 확인하는 쪽

- 저장소: [trufflesecurity/trufflehog](https://github.com/trufflesecurity/trufflehog) · **AGPL-3.0** · **29,883★** · 마지막 푸시 2026-12-06 · 최신 **v3.100.1**(2026-11-23)
- 다른 점: 찾은 자격증명을 **각 서비스 API에 실제로 호출해 유효한지 검증**한다. 그래서 "이미 폐기된 키 200개"가 아니라 "지금 살아 있는 키 3개"가 나온다.

```bash
brew install trufflehog
trufflehog git file://. --results=verified,unknown
trufflehog git https://github.com/org/repo --results=verified --json
trufflehog github --org=my-org --exclude-archived
trufflehog filesystem ./build
```

```yaml
# PR/Push에서 변경분만
- uses: actions/checkout@v6
  with: { fetch-depth: 0 }
- uses: trufflesecurity/trufflehog@main
  with:
    extra_args: --results=verified,unknown
```

**주의점**
- README 예제가 `@main`을 쓴다. **브랜치 참조는 언제든 바뀔 수 있으므로 그대로 쓰지 말고 커밋 SHA로 고정**한다(다음 글 「GitHub Actions hardening」의 pinact 항목 참고).
- AGPL-3.0은 "네트워크로 서비스하면 소스 공개" 조항이 붙는다. CI에서 내부적으로 돌리는 것은 일반적인 사용이지만, **제품 안에 넣어 배포하거나 고객에게 SaaS로 제공할 계획이면 법무 검토**가 필요하다.
- 검증(verify)은 외부 API 호출이다. 사내망에서 나가는 트래픽이 제한된 러너라면 `--no-verification` 동작과 결과 차이를 미리 확인해야 한다.

### 3. 보조: ggshield / detect-secrets

- **ggshield**([GitGuardian](https://github.com/GitGuardian/ggshield), MIT, 2,028★, v1.57.0): 500종 이상 시크릿 탐지 + 자체 검증. SaaS 계정과 연동하는 구조라 **사내 코드가 GitGuardian으로 나가는지**를 먼저 확인해야 한다(README: pre-commit·GitHub Action·CLI).
- **detect-secrets**(Yelp, Apache-2.0, 4,686★): baseline 파일 기반으로 "새 시크릿만" 잡는 방식이 단순해 도입이 쉽다. 다만 **마지막 푸시가 2026-04-02**로, 새 규칙 추가가 활발하지 않다.

---

## ② 의존성 — OSV-Scanner v2와 "고칠 수 있는 취약점"만 남기기

- 저장소: [google/osv-scanner](https://github.com/google/osv-scanner) · **Apache-2.0** · **11,716★** · 최신 **v2.7.1**(2026-11-09)
- 데이터: [osv.dev](https://osv.dev/) — GitHub Security Advisories, RustSec, Ubuntu 보안 공지 등을 OSV 포맷으로 통합. 생태계별로 흩어진 공지를 **버전 범위가 기계 판독 가능한 형태**로 준다.

```bash
# v2 CLI (v1과 명령이 다르다)
osv-scanner scan source -r .
osv-scanner scan image my-app:latest
osv-scanner --licenses="MIT,Apache-2.0" .
osv-scanner --offline --download-offline-databases .
```

**주의점**
- **v1 예제(`osv-scanner -r .`)와 v2가 다르다.** 2026년 블로그 글 상당수가 아직 v1 문법이다. README도 "V2 beta 문서"라고 명시하니, 설치한 버전의 `--help`를 먼저 본다.
- guided remediation(`fix`)은 **패키지 매니저 스크립트를 실행할 수 있다**(README가 직접 경고). 신뢰할 수 없는 저장소에서는 돌리지 않는다.
- Dependabot과 역할이 겹친다. Dependabot은 "업데이트 PR"을 만들고, OSV-Scanner는 "지금 이 lockfile에 무엇이 걸려 있나"를 즉시 보여준다. **PR 차단은 OSV-Scanner, 갱신 자동화는 Dependabot**으로 나누면 중복이 줄어든다.

---

## ③ 컨테이너·IaC — Trivy 한 번으로 넓게 훑고, 깊이는 따로

- 저장소: [aquasecurity/trivy](https://github.com/aquasecurity/trivy) · **Apache-2.0** · **40,052★** · 최신 **v0.77.0**(2026-12-01)
- 범위: 컨테이너 이미지, 파일시스템, 저장소, Kubernetes, IaC(Terraform·CloudFormation), SBOM, 시크릿까지 한 바이너리.

```bash
brew install trivy
trivy image python:3.4-alpine
trivy fs --scanners vuln,secret,misconfig myproject/
trivy repo https://github.com/org/repo
trivy image --format sarif -o trivy.sarif my-app:latest
```

{% raw %}
```yaml
- name: Trivy (image)
  uses: aquasecurity/trivy-action@v0.36.0   # 2026-12-06 기준 최신 릴리스(2026-04-22) — 워크플로에는 SHA 고정 권장
  with:
    image-ref: my-app:${{ github.sha }}
    format: sarif
    output: trivy.sarif
    severity: CRITICAL,HIGH
    exit-code: "1"
```
{% endraw %}

> 위 액션은 `aquasecurity/trivy-action` **v0.36.0**(1,485★, 2026-12-06 조회)이다. 태그는 움직일 수 있으므로 실제 워크플로에는 커밋 SHA로 넣는다.

**주의점**
- **Trivy 자체가 공급망 사고를 겪었다.** StepSecurity는 harden-runner가 **"Trivy v0.69.4 악성 릴리스"**를 탐지했다고 공개했다([블로그](https://www.stepsecurity.io/blog/trivy-compromised-a-second-time---malicious-v0-69-4-release)). 보안 스캐너를 CI에 넣을 때도 **이미지 다이제스트 고정, 릴리스 서명/체크섬 확인**이 필요하다.
- 기본 DB는 인터넷에서 받아온다. 에어갭 환경이면 DB 오프라인 미러(`--db-repository`, 캐시 디렉터리)를 준비해야 한다.
- `exit-code: 1`을 붙이면 **기존 이미지의 베이스 OS CVE 때문에 빌드가 영구히 빨간불**이 되기 쉽다. `severity: CRITICAL,HIGH` + `.trivyignore` + "새로 생긴 것만" 정책을 같이 설계한다.

---

## ④ 코드 — Semgrep은 "규칙을 쓸 수 있는 팀"에게 강하다

- 저장소: [semgrep/semgrep](https://github.com/semgrep/semgrep) · **LGPL-2.1**(엔진) · **18,210★** · 최신 **v1.188.0**(2026-12-02)
- 강점: 규칙이 **소스 코드처럼 생겼다.** `$X == $X` 같은 패턴을 CLI에서 바로 시험할 수 있고, 30개 이상 언어를 같은 방식으로 다룬다. 사내 규칙(예: "이 사내 HTTP 래퍼를 우회한 fetch 금지")을 쓸 수 있는 게 핵심이다.

```bash
pipx install semgrep        # 또는 uv tool install semgrep / brew install semgrep
semgrep login               # 선택: 플랫폼 기능(Supply Chain, Pro 엔진)
semgrep ci                  # 프로젝트 루트에서
semgrep -e '$X == $X' --lang=py path/to/src
```

{% raw %}
```yaml
- name: Semgrep
  run: |
    pipx install semgrep
    semgrep ci --sarif --output semgrep.sarif
  env:
    SEMGREP_APP_TOKEN: ${{ secrets.SEMGREP_APP_TOKEN }}
```
{% endraw %}

**주의점**
- `semgrep ci`는 Semgrep 플랫폼 토큰이 전제다. **코드가 외부로 나가면 안 되는 조직**은 `semgrep scan --config <로컬 규칙>`으로 오프라인 운영해야 한다(레지스트리에서 규칙을 받아오는 `--config auto`도 네트워크를 쓴다).
- 룰을 안 쓰면 "기본 룰셋"의 탐지력에 갇힌다. **첫 주에 팀 규칙 3개**를 쓰는 것이 도구 10개 붙이는 것보다 효과가 크다.
- LGPL-2.1은 엔진을 수정해 배포할 때 조건이 붙는다. CLI로 쓰는 것은 일반적 사용이다.

---

## ⑤ 저장소 위생 — Scorecard는 "내 코드"가 아니라 "이 저장소의 운영"을 본다

- 저장소: [ossf/scorecard](https://github.com/ossf/scorecard) · **Apache-2.0** · **5,902★** · 최신 **v5.7.0**(2026-11-19)
- 검사 항목(README 표에서 확인): Branch-Protection, CI-Tests, Code-Review, Dangerous-Workflow, Dependency-Update-Tool, Fuzzing, License, Maintained, Packaging, Pinned-Dependencies, SAST, Security-Policy, Signed-Releases, Token-Permissions, Vulnerabilities, Webhooks.
- 즉 **"핀 고정 안 된 액션", "과도한 토큰 권한", "위험한 워크플로 패턴"** 같은 것을 점수로 보여준다. zizmor(다음 글)와 겹치지만, Scorecard는 **조직 전체 저장소를 같은 기준으로 줄 세우는 용도**에 강하다.

```bash
scorecard --repo=github.com/org/repo --show-details
docker run -e GITHUB_AUTH_TOKEN=token ghcr.io/ossf/scorecard:latest --show-details --repo=https://github.com/org/repo
```

- GitHub Action도 있다: [ossf/scorecard-action](https://github.com/ossf/scorecard-action). `publish_results: true`로 공개 점수 게시가 가능하지만, **비공개 저장소의 결과를 공개 배지로 내보내는 설정**은 의도한 것이 맞는지 확인해야 한다.

**주의점**: 점수는 "보안 수준"이 아니라 **"공개 프로젝트가 갖춰야 할 관행의 존재 여부"**다. 1인 저장소에서 Branch-Protection 점수가 낮은 것은 당연하고, 그 자체가 취약점은 아니다.

---

## ⑥ 그래서 CI에 어떤 순서로 붙이나

한 번에 다 붙이면 첫 주에 경고 500개를 받고 둘째 주에 전부 끈다. 순서를 나눈다.

**1단계 — 커밋 전(로컬, 0.5초)**
- pre-commit: gitleaks(또는 detect-secrets). 여기서 막히면 CI 비용이 0이다.
- 에디터 저장 시: Semgrep LSP(선택).

**2단계 — PR(2~5분, 차단)**
- `gitleaks git --log-opts=<base>..<head>` — 새 커밋만.
- `osv-scanner scan source -r .` — lockfile 변경 시.
- `trivy fs --scanners vuln,misconfig --severity CRITICAL,HIGH` — Dockerfile·IaC 변경 시.
- `zizmor .github/workflows` — 워크플로 변경 시(다음 글).
- 여기까지는 **실패 = 머지 불가**. 대신 baseline/ignore로 기존 부채는 빼 둔다.

**3단계 — main 머지 후 / 야간(20~40분, 보고)**
- `trivy image` 전체 이미지 스캔 + SBOM 생성.
- `semgrep ci` 전체 스캔, `scorecard` 주간 실행.
- 결과는 이슈/대시보드로. **사람이 볼 양을 줄이는 것이 목적**이다.

### 공통 함정 5개

1. **포크 PR에는 시크릿이 없다.** `pull_request` 이벤트에서 외부 포크의 워크플로는 저장소 시크릿에 접근할 수 없다. `pull_request_target`으로 바꾸면 이번엔 **악성 PR이 시크릿을 읽는 경로**가 열린다. 포크 PR은 "승인 후 실행" 정책과 함께 설계한다.
2. **시크릿을 찾았으면 로테이션이 먼저다.** 히스토리에서 지우는 것(BFG/filter-repo)은 사후 정리이고, 키는 이미 유출된 것으로 본다.
3. **스캐너끼리 중복을 "차단"으로 두지 않는다.** Trivy·OSV·Dependabot이 같은 CVE를 세 번 보고하게 된다. 하나만 차단, 나머지는 참고.
4. **결과 형식은 SARIF로 통일.** GitHub 코드 스캐닝 탭, IDE, PR 주석이 같은 파일을 읽는다.
5. **도구 버전을 고정한다.** 태그(`@v3`, `:latest`)는 언제든 움직인다. 액션은 SHA, 이미지는 다이제스트로.

---

## 참고 링크

- gitleaks — https://github.com/gitleaks/gitleaks · https://github.com/gitleaks/gitleaks-action · https://github.com/betterleaks/betterleaks
- TruffleHog — https://github.com/trufflesecurity/trufflehog
- Trivy — https://github.com/aquasecurity/trivy · 악성 v0.69.4 사건: https://www.stepsecurity.io/blog/trivy-compromised-a-second-time---malicious-v0-69-4-release
- Semgrep — https://github.com/semgrep/semgrep
- OSV-Scanner — https://github.com/google/osv-scanner · https://osv.dev
- Scorecard — https://github.com/ossf/scorecard · https://github.com/ossf/scorecard-action
- ggshield — https://github.com/GitGuardian/ggshield
- detect-secrets — https://github.com/Yelp/detect-secrets

**커뮤니티 관찰(사실 아님)**: X의 @Astrodevil_는 2026-11-30 "에이전트가 쓴 코드에 실제로 유용한 오픈소스 스캐너"로 Gitleaks·TruffleHog·Semgrep·OSV-Scanner·Trivy·Grype·Checkov·zizmor를 묶어 소개했다(https://x.com/Astrodevil_/status/2127372109009891634). 도구 선택의 참고일 뿐, 각 도구의 탐지율을 비교한 자료는 아니다.
