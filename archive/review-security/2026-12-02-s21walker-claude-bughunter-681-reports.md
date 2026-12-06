---
image: "https://flylikeb.github.io/archive/assets/covers/2026-12-02-s21walker-claude-bughunter-681-reports.webp"
title: "「보안 점검해줘」가 원론만 늘어놓는 이유 — 공개 버그바운티 리포트 681건을 스킬로 박은 Claude-BugHunter"
archive_category: review-security
date: 2026-12-02
summary: "공개 버그바운티 리포트 681건을 스킬로 박아 넣은 Claude-BugHunter(스킬 85·커맨드 16)."
tags: ["버그바운티", "보안", "스킬", "레드팀"]
---

# 「보안 점검해줘」가 원론만 늘어놓는 이유 — 공개 버그바운티 리포트 681건을 스킬로 박은 Claude-BugHunter

- **작성자**: AI Days (@s21walker) — "프롬프트 말고 코드로 AI 3D·영상 깎는 중 (Three.js · Blender) / 토큰 가성비 실측 & 워크플로우 스킬화도 연구합니다". 팔로워 4,502 · 팔로우 5,606 · 게시물 316 · 좋아요 16,071 (확인 시점). 프로필 링크는 유튜브 `@FlyHighTrip`, 위치 표기는 대한민국
- **작성 시각**: 2026-12-02 09:47 (KST) · 2026-12-02 00:47 (UTC) — 노트(장문) 게시물 · 이미지 1장
- **출처**: https://x.com/s21walker/status/2127927646931857410 (공유 링크의 `?a=…&s=46`은 공유 추적 파라미터)
- **원문 저장소**: https://github.com/elementalsouls/Claude-BugHunter — ElementalSoul(Sachin Sharma) · MIT(코드) + CC BY 4.0(스킬 문서·워드리스트·문서) 이중 라이선스 · 플러그인 버전 2.1.0
- **공식 사이트**: https://elementalsouls.github.io/Claude-BugHunter/ · 자매 프로젝트 https://github.com/elementalsouls/Claude-OSINT
- **첨부**: 저장소 소셜 프리뷰 카드 1장 — "claude / bughunter", 다크 레드 톤, 숫자 `85 SKILLS · 16 COMMANDS · 58 DEEP MODULES · 681 REPORTS · 5 AGENTS · MIT`, 하단에 `AGENT SKILLS FOR BUG HUNTING AND EXTERNAL RED-TEAM WORK — CLAUDE CODE · OPENCODE · CODEX CLI · HERMES AGENT` 문구
- **반응**: 조회 495 · 마음 9 · 재게시 2 · 북마크 8 · 답글 5 · 인용 0 (2026-12-02 19:05 KST 확인)
- **확인 시각**: 2026-12-02 19:05~19:45 (KST). FxTwitter API, 저장소 클론(main `d7fd6ce`, 2026-12-02 12:31 +0530), GitHub API, GitHub 트렌딩 페이지, 저장소의 `README.md`·`SECURITY.md`·`docs/architecture.md`·`docs/skills.md`·`skills/triage-validation/SKILL.md`·`commands/*.md`·`scripts/install.sh`·`.claude-plugin/plugin.json`·`CHANGELOG.md`를 직접 열어 확인한 것만 사실로 적었다. **스킬을 설치하거나 실행해 결과를 본 것은 아니다.**

---

## 본문 (원문)

> 클로드 코드에 "보안 점검해줘"라고만 입력하면 뻔한 원론만 늘어놓던 이유가 풀렸습니다
>
> 모델 성능이 부족해서가 아니라 실제 공격 패턴과 검증 기준이 머릿속에 없었기 때문입니다
>
> 오늘 깃허브 트렌딩 1위(+1,587 스타, 총 31,710 스타)에 오른 `Claude-BugHunter`는 그 빈칸을 681개 실제 버그바운티 리포트 패턴으로 채워 넣었습니다
>
> 1) 실제 공개 리포트에서 추린 58개 웹 취약점 탐지 스킬과 85개 보안 스킬이 통째로 들어있습니다
>
> 2) M365·Okta·클라우드 IAM 공격 체인부터 16개 슬래시 명령어(`/hunt`, `/recon`, `/report`)까지 6단계 워크플로우로 자동 실행됩니다
>
> 3) Claude Code뿐 아니라 Codex CLI, OpenCode 등 5개 에이전트에서 같은 스킬을 그대로 불러다 씁니다
>
> 추상적인 보안 프롬프트 대신 실제 바운티 심사관이 인정한 7단계 검증 게이트를 코드에 박아둔 덕분입니다
>
> 단, 허가받지 않은 외부 타깃 공격은 금지이며 본인 프로젝트 코드 감사나 정식 인가된 점검에 바로 써먹기 좋습니다
>
> [저장용 설치 명령어]
> - `/plugin marketplace add elementalsouls/Claude-BugHunter`
> - `/plugin install claude-bughunter@elementalsouls`
>
> 원문 저장소: https://github.com/elementalsouls/Claude-BugHunter

---

## 저장소가 실제로 하는 일

에이전트에 보안 지식이 없어서 생기는 문제를, **공개된 버그바운티 리포트를 취약점 클래스별 지식으로 정리해 스킬로 넣는** 방식으로 푼다. 스킬은 이름으로 호출하지 않고 문장의 주제로 자동 로드된다("Testing acme.com — an in-scope HackerOne target"처럼 대상을 서술하면 `web2-recon`·`offensive-osint`·`bb-methodology`가 로드되는 식).

네 층으로 쌓여 있다.

| 층 | 구성 | 스킬 |
| --- | --- | --- |
| 사고 | 5단계 비선형 워크플로, 비판적 사고, 레드팀 운영 규율 | `bb-methodology`, `redteam-mindset` |
| 웹 취약점 사냥 | 공개 HackerOne 리포트에서 추린 클래스별 탐지 패턴·페이로드·우회 표·체인 템플릿 | `hunt-*` 58개 |
| 경계 장비 | M365/Entra, Okta, vCenter, SSL-VPN, SharePoint, 클라우드 IAM의 2024~2026 CVE 체인 | `m365-entra-attack`, `okta-attack`, `cloud-iam-deep`, `enterprise-vpn-attack`, `vmware-vcenter-attack` 등 10개 |
| 제출 | 7-Question Gate, VRT 인식 심각도, 이의제기, PII 마스킹 | `triage-validation`, `report-writing`, `evidence-hygiene`, `bugcrowd-reporting` |

**스코프를 코드로 강제하는 부분이 이 저장소의 실제 차별점이다.** `/scope`는 `scope.md`와 대조해 deny-wins·default-deny로 판정하고(HTTP를 건드리기 전에 차단), `/validate`는 7-Question Gate와 4개 제출 전 게이트를 통과하지 못한 발견을 리포트 단계로 넘기지 않는다. `engine/`의 `scope.py`·`diff.py`·`closure.py`는 LLM 없이 결정적으로 도는 파이썬이고 단위 테스트가 붙어 있다.

---

## 확인한 것과 원문 주장의 대조

| 원문 주장 | 확인 결과 | 근거 |
| --- | --- | --- |
| 오늘 깃허브 트렌딩 1위 | **사실** | 2026-12-02 19:10 KST `github.com/trending` 첫 항목이 `elementalsouls/Claude-BugHunter`, "Built by 1,587 stars today" |
| +1,587 스타 · 총 31,710 스타 | **사실(게시 시점 값)** | 트렌딩 페이지의 당일 증가분이 정확히 1,587. 총 스타는 게시 뒤 더 늘어 확인 시점 32,331(GitHub API)·32,332(트렌딩 페이지). 포크 3,252 |
| 681개 실제 버그바운티 리포트 패턴 | **프로젝트 자체 집계로 사실** | README 첫 줄 "**681 disclosed-report patterns** (633 now individually cited & auditable) across 24 core vulnerability classes". 681건 중 개별 인용이 붙은 것은 633건이라는 뜻 |
| 58개 웹 취약점 탐지 스킬 + 85개 보안 스킬 | **사실** | `skills/` 85개 디렉터리, 그중 `hunt-*` 58개 실측. 다만 58개에는 취약점 클래스뿐 아니라 `hunt-nextjs`·`hunt-springboot`·`hunt-laravel` 같은 프레임워크 스킬과 `/hunt`용 로더(`hunt-dispatch`)가 섞여 있다 |
| M365·Okta·클라우드 IAM 공격 체인 | **사실** | `m365-entra-attack`(AADSTS 코드표, Smart Lockout 계산, Conditional Access 우회, ROPC 스프레이), `okta-attack`(테넌트 탐색, 푸시 피로, OIDC redirect_uri 변조), `cloud-iam-deep`(STS AssumeRole, confused deputy) |
| 16개 슬래시 명령어 | **사실** | `commands/` 16개 파일 실측(아래 표) |
| 6단계 워크플로 | **사실, 문서 표기는 어긋남** | `docs/architecture.md`는 SCOPE → RECON → HUNT → VALIDATE → CAPTURE → REPORT 6단계. 정작 README의 "How it works"는 "recon → map & rank → hunt → validate → report" 5개만 나열하면서 "6-phase"라 부른다 |
| Claude Code + Codex CLI·OpenCode 등 5개 에이전트에서 같은 스킬을 그대로 | **부분 사실** | 지식 레이어(스킬)만 5개 하네스로 복사된다: Claude Code(`~/.claude/skills`), OpenCode(`~/.claude`·`~/.agents`), Codex CLI(`~/.agents/skills`, `--agents`), Hermes Agent(`~/.hermes/skills`, `--hermes`), Google AntiGravity(`~/.gemini/config/skills`, `--antigravity`). **슬래시 명령어와 `/hunt` 엔진은 Claude Code 전용**이라고 README가 명시한다. "그대로"는 절반만 맞다 |
| 바운티 심사관이 인정한 7단계 검증 게이트 | **표현 과장** | 게이트는 `triage-validation`의 7-Question Gate + 4개 제출 전 체크. 공개 리포트에서 뽑은 기준을 운영자가 제출 전에 스스로 거르는 장치이고, "심사관이 인정했다"는 검증은 저장소 어디에도 없다 |
| 허가받지 않은 외부 타깃 공격 금지 | **사실** | README `## Authorization`, `SECURITY.md` 모두 명시. 스코프 밖 판정 시 DOWNGRADE/CHAIN REQUIRED로 떨어지고 "더 익스플로잇해서 증명하지" 않는다 |
| 설치 명령어 2줄 | **사실** | README Quickstart와 문자열까지 같다. 대신 설치 중 HackerOne API 사용자명·토큰을 묻는다(선택, 비우면 공개 기능만 동작) |
| "모델 성능이 아니라 공격 패턴·검증 기준이 없어서 원론만" | **저자 주장, 검증 불가** | README의 문제 정의("너무 일반적이거나, 30개 리포트를 북마크해 두고 매번 다시 읽는 식")와 같은 논지. 별도 실측 근거는 없다 |

---

## 저장소 안에 실제로 있는 것

- **스킬 85개** — 웹 취약점 클래스 58개(`hunt-*`), 기업 플랫폼 공격 10개, 리포팅·검증 7개, 정찰·OSINT 5개, 방법론·마인드셋 5개. 취약점 클래스는 XSS·SQLi·SSRF·IDOR·SSTI·XXE·CSRF·CORS·오픈 리다이렉트·HTTP 스머글링·역직렬화·레이스 컨디션·JWT·OAuth·SAML·MFA 우회·GraphQL·gRPC·K8s·CI/CD·웹소켓 등이고, 원래 24개 핵심 클래스에서 커뮤니티 v3 확장으로 프레임워크·표면 스킬이 붙었다
- **취약점 분포의 특이점** — 외부 레드팀 번들인데 `web3-audit`(스마트 컨트랙트 10개 버그 클래스, Foundry PoC 템플릿), `token-scan`(밈코인 러그풀 8클래스), `meme-coin-audit`, `hunt-llm-ai`, `hunt-rag-vector`(프롬프트 인젝션·벡터 DB)까지 들어 있다. 웹앱 + AI + 온체인이 한 묶음
- **일부러 뺀 것** — 내부 AD 공격(BloodHound·Kerberoasting·DCSync), C2 프레임워크, 포스트 익스플로잇·지속성, AMSI/EDR 우회, iOS 펜테스트·하드웨어·RF·ICS. "빠진 게 아니라 설계 결정"이라고 README가 먼저 밝힌다
- **부속 도구** — `cbh` CLI(pipx로 따로 설치, 정찰→분류→트리아지→리포트 오케스트레이션), `hunt` 참여 폴더 스캐폴더, HackerOne MCP(공개 리포트 중복 검색·프로그램 스코프, 로그인 시 비공개 프로그램·내 리포트), Burp Suite MCP 연동, `scripts/install.sh`/`install.ps1`(멱등, 설치 매니페스트로 흔적만 지우는 언인스톨)
- **프로비넌스** — 원본 스킬 43개 + 업스트림에서 가져온 8개(`shuvonsec/claude-bug-bounty`: 방법론·검증·리포팅·페이로드 8스킬 + 명령어 16개). 클래스별 스킬은 `shuvonsec/public-skills-builder`로 공개 리포트에서 생성. 커밋마다 `skill-lint.yml`이 SKILL.md 구조·유출 시크릿·참여 식별자를 검사

## 16개 슬래시 명령

| 명령 | 하는 일 |
| --- | --- |
| `/scope` | HTTP를 건드리기 전 필수 스코프 검사. `scope.md` 대조, deny-wins·default-deny, 스코프 밖이면 차단 |
| `/hunt` | 취약점 사냥 진입점. Red Team / WAPT 갈래를 물은 뒤 `hunt-dispatch`와 형제 명령으로 넘김 |
| `/recon` | 서브도메인(Chaos API·subfinder) → 라이브 호스트(dnsx·httpx) → 크롤(katana·waybackurls·gau) → gf 분류 → nuclei, `recon/<target>/`에 저장 |
| `/surface` | 정찰 매니페스트에서 순위 매긴 공격 표면 표시(`cbh surface`) |
| `/diff` | 마지막 정찰 스냅샷 대비 변화(새 호스트·엔드포인트·기술 변화·상태코드 뒤집힘·새 시크릿) |
| `/intel` | 대상의 CVE(NVD·GitHub Advisory)·공개 리포트·새 기능 조회 |
| `/triage` | 7-Question Gate 빠른 판정. 리포트 쓰기 전 go/no-go |
| `/validate` | 7-Question Gate + 4개 제출 전 게이트 전체 검증 |
| `/chain` | 발견 A에서 B·C를 찾아 심각도 높은 체인으로 묶기(IDOR→ATO, SSRF→클라우드 메타데이터, 오픈 리다이렉트→OAuth 탈취 등) |
| `/report` | H1·Bugcrowd·Intigriti·Immunefi 형식 제출 리포트(CVSS 3.1, PoC, 영향, 조치) |
| `/autopilot` | 스코프→정찰→순위→사냥→검증→리포트 자율 루프(`--paranoid`/`--normal`/`--yolo`) |
| `/pickup` | 이전 사냥 이어받기(원장에서 안 본 표면 표시) |
| `/remember` | 대상·확정 발견에 대한 수동 메모(원장 기록은 옵트인) |
| `/memory-gc` | 원장 JSONL 회전·용량 상한 관리 |
| `/token-scan` | 밈코인·토큰 러그풀 8클래스 그렙 감사 |
| `/web3-audit` | 스마트 컨트랙트 10개 버그 클래스 감사, Foundry PoC 생성 |

## 7-Question Gate

리포트를 쓰기 전에 순서대로 묻고, 하나라도 어긋나면 **그 발견을 버린다**(참여 자체를 멈추는 게 아니라는 단서가 스킬 첫머리에 붙어 있다).

1. 공격자가 **지금 당장** 단계별로 쓸 수 있나 — 실제 HTTP 요청으로 적을 수 없으면 탈락
2. 영향이 프로그램의 **인정 영향 목록**에 있나 — 제외 목록에 걸리면 탈락
3. 근본 원인이 **스코프 안 자산**인가 — 스테이징·서드파티·내부 도메인이면 탈락
4. (이하 재현성·중복 여부·영향 범위·보상 등급 판단)

이 게이트를 통과하지 못한 제출이 N/A를 만들어 유효성 비율을 떨어뜨린다는 것이 이 스킬의 전제다.

---

## 설치와 전제 조건

**플러그인 경로(권장)**

    /plugin marketplace add elementalsouls/Claude-BugHunter
    /plugin install claude-bughunter@elementalsouls

85개 스킬과 16개 명령이 `claude-bughunter:` 네임스페이스로 로드되고, `~/.claude/`에 파일을 복사하지 않는다. 설치 시 HackerOne API 사용자명·토큰을 묻는데 **비워 두면** 공개 기능(중복 검색·프로그램 스코프)만 쓰는 구성이 된다.

**클론 경로(다른 하네스까지)**

    git clone https://github.com/elementalsouls/Claude-BugHunter.git
    bash scripts/install.sh --all --burp-mcp

`--all`은 설치된 하네스를 감지해 각 경로로 복사한다. `--agents`(Codex), `--hermes`, `--antigravity`로 하나씩 지정할 수도 있다. 설치 스크립트는 네트워크를 쓰지 않고 로컬 파일만 복사하며, 셸 rc에 한 줄을 덧붙이기 전에 그 내용을 출력한다.

**런타임 쪽 제약 (원문에 없는 부분)**

- Claude Code 세션은 유료 플랜·API·서드파티 프로바이더가 전제다. Free 플랜으로는 이 경로 자체가 열리지 않는다
- Anthropic이 실시간 사이버 안전장치를 걸어 두어, **인가된 작업도** 거절에 부딪힐 수 있다. 저장소는 무료 신청제인 Cyber Verification Program(CVP) 등록을 안내한다
- Opus 5에서는 익스플로잇 생성·바이너리 취약점 스캔·펜테스트 요청이 거절 대신 **Opus 4.8로 조용히 폴백**된다. 긴 에이전트 실행에서 이 알림을 놓치면 "Opus 5가 갑자기 나빠졌다"처럼 보인다

---

## 활용 메모

**결론: 지금 쓰는 환경에서는 "설치해서 돌리는 도구"보다 "읽어서 쓰는 체크리스트"가 현실적이다.**

- **자기 코드 감사에는 그대로 쓸 수 있다.** 저장소가 인정하는 용도가 "본인 소유 코드 감사"다. 백엔드(Spring) 기준으로 `hunt-springboot`·`hunt-sqli`·`hunt-idor`·`hunt-auth-bypass`·`hunt-jwt-crypto`·`hunt-ssrf`가 바로 참고 대상이고, 배포된 개인 프로젝트(`pickle-office`·`zenleaf-shop`·`seonrip-carousel`)에는 `hunt-cors`·`hunt-cache-poison`·`hunt-nextjs`·`hunt-cicd`(GitHub Actions 워크플로 인젝션)가 맞는다. `FLYLIKEB.github.io`처럼 공개 Pages 리포는 정적 사이트라 표면이 좁고, 대신 `hunt-cicd`의 `pull_request_target` 패턴 점검이 의미가 있다
- **SKILL.md는 그냥 마크다운이다.** 설치하지 않아도 클론해서 해당 파일을 열어 리뷰 체크리스트로 읽을 수 있다. 지금 환경(Free 플랜)에서 Claude Code 플러그인 경로가 막혀 있어도 이 방법은 유효하다
- **Codex로 구현을 넘기는 작업 흐름과는 맞물린다.** 스킬이 Agent Skills(=`SKILL.md`) 형식이라 `~/.agents/skills/`에 넣으면 Codex CLI가 같은 지식을 읽는다. 단 명령어·`/hunt` 엔진은 Claude Code 전용이므로 Codex에서는 "지식 로드"까지만 된다
- **보안 플러그인과 층이 다르다.** 2026-12-01 아카이브한 Anthropic 공식 `claude-security` 플러그인은 저장소를 실제로 스캔해 SARIF 리포트를 내는 실행 도구고, 이 번들은 그 판단 기준과 공격 패턴을 프롬프트 층에 넣는 지식 묶음이다. 같이 쓰면 "무엇을 왜 위험한지"를 설명하는 쪽이 이 번들, "돌려서 결과물을 남기는" 쪽이 공식 플러그인
- **설치 전 확인할 것** — 서드파티 스킬 85개를 에이전트 컨텍스트에 넣는 일이라 프롬프트 인젝션 위험이 있다. 저장소 스스로 "lint는 악성 스킬 탐지기가 아니다"라고 밝히고, 태그·커밋 고정을 권한다. 확인 시점 main은 `d7fd6ce39697d6b7f1c2aa777eb3d732e3908be4`. 또 설치 마법사가 HackerOne 자격증명을 묻는 점은 프라이버시 규칙상 비워 두는 쪽이 맞다
- **버그바운티 자체는 하지 않는 편이 낫다.** 스코프 판정·증거 위생이 코드로 강제된다 해도, 인가 없는 대상 테스트는 법적 문제(CFAA·정보통신망법)로 바로 이어진다. 이 저장소의 값은 "내 코드에서 무엇이 위험한지 아는 눈"에 있다

---

## 한계와 주의

1. **스킬을 설치·실행해 본 결과가 아니다.** README·SECURITY.md·아키텍처 문서·스킬 파일·설치 스크립트를 읽고 대조한 내용이다. 스킬 로딩 품질, `/hunt` 실행 시간, 오탐률은 확인하지 않았다
2. **숫자는 프로젝트 자체 집계다.** 681건은 README 표기이고 개별 인용은 633건이다. `docs/skills.md`의 스킬별 `report_count`를 직접 더하면 689로, 표기 합계와 8건 차이가 난다(67개 스킬에만 숫자가 있음). 이런 회계는 갱신되며 어긋날 수 있다
3. **스타 수치는 계속 변한다.** 확인 시점 32,331이고 원문의 31,710은 게시 시점 값이다. 트렌딩 1위도 그날 하루의 순위일 뿐이다
4. **"5개 에이전트에서 그대로"는 지식 레이어 한정.** 명령어·엔진은 Claude Code 전용이라는 사실이 원문에는 빠져 있다
5. **법·약관 판단은 옮기지 않았다.** 저장소가 안내하는 CVP 등록, Opus 폴백 동작은 Anthropic 문서 기준 서술이며, 실제 계정 상태에서 어떻게 동작하는지는 확인하지 않았다
