---
image: "https://flylikeb.github.io/archive/assets/covers/agent-workflows.webp"
title: "명령은 OS 샌드박스에 가두고 · 웹·시각 자료는 Gemini 스킬이 빚고 · 구독 가격은 계산기가 정한다 — sandbox-runtime · demolab · paywall-expert (2026-12-25)"
archive_category: agent-workflows
date: 2026-12-25
summary: "컨테이너 없이 프로세스 트리 전체에 OS 기본 격리를 씌우는 Anthropic의 오픈소스 srt anthropics/sandbox-runtime(Apache-2.0, 스타 8,343, 오늘 전체 15위·TypeScript 4위 +429, 2025-10-20 생성·v0.0.84 12-18 22:00 UTC·릴리스 47개 — macOS sandbox-exec(Seatbelt)·Linux bubblewrap+네트워크 네임스페이스·Windows 알파(WFP), `.mcp.json`에 `srt npx …` 한 겹으로 로컬 MCP 서버 격리, 기본은 읽기 허용·네트워크 전면 차단·쓰기 허용 목록, `.bashrc`·`.git/hooks`·`.mcp.json` 등은 항상 쓰기 금지 — Beta Research Preview·열린 이슈 428·Chromium·rootless podman 같은 중첩 샌드박스는 깨짐), Gemini 팀이 공개한 스킬 4종 google-gemini/demolab(Apache-2.0, 스타 9,356, 오늘 전체 2위 +550, deep-research·gemini-frontend-design·nano-banana-parallax·research-visuals — 병렬 서브에이전트 딥리서치, 웹 UI 디자인 지침(README 주장: 무스킬 대비 67%·인기 타사 스킬 대비 75% 선호), Nano Banana 3 투명 PNG 레이어로 4K 2.5D 스크롤 패럴랙스 사이트+Playwright 대비 QA, 리서치 시각화 — Nano Banana 3 시각물은 GEMINI_API_KEY 필요·성능 수치는 자체 평가·구글 공식 지원 제품 아님 — 12-14 글에서 제외 목록에 한 줄 언급했던 저장소를 이번에 직접 확인), 구독 앱 가격·페이월을 통계 계산기로 판정하는 adaptyteam/paywall-expert(MIT, 스타 1,075·12-24 10:17 KST 생성 22시간 만에, 커밋 2개·기여자 1명·릴리스 없음 — 8개 명령 audit·test·price·compare·next·apple·build·log, SHIP·HOLD·ROLL BACK·FIX FIRST 판정, 모든 숫자는 Python 3.8+ 의존성 없는 `scripts/pw.py`에서, 사용자당 순매출 기준·20명 미만 구매자는 HOLD, Adapty 'State of Paywalls 2026' App Store 전용 벤치마크, 독립 프로젝트로 Adapty 보증 아님) — 2026-12-25 08:25~08:35 KST에 저장소·라이선스·스타·릴리스·설치·주의점을 직접 확인했다. 같은 날 함께 뜬 pydantic/monty·yetone/alma·multica-ai/multica·ndragun92/gamedev-craft·garycaogan/gary-hometown-3d 등은 6절에 근거와 뺀 이유를 적었다."
tags: ["anthropics", "sandbox-runtime", "srt", "샌드박스", "sandbox", "Seatbelt", "sandbox-exec", "bubblewrap", "MCP", "보안", "Apache-2.0", "Claude Code", "google-gemini", "demolab", "Gemini DemoLab", "Agent Skills", "gemini-frontend-design", "nano-banana-parallax", "deep-research", "research-visuals", "Nano Banana 3", "Gemini", "프론트엔드", "2.5D", "패럴랙스", "adaptyteam", "paywall-expert", "페이월", "구독", "가격", "A/B 테스트", "MIT", "1인 개발", "Codex"]
---

# 명령은 OS 샌드박스에 가두고 · 웹·시각 자료는 Gemini 스킬이 빚고 · 구독 가격은 계산기가 정한다 — sandbox-runtime · demolab · paywall-expert (2026-12-25)

- **무엇을 정리했나**: 2026-12-23~25 사이 GitHub 트렌딩·GitHub 신규 저장소 검색·X에서 새로 당겨진 것 중, (1) **에이전트·로컬 MCP 서버·셸 명령을 컨테이너 없이 OS 기본 격리로 가두는 Anthropic의 오픈소스 도구 `srt`**(`anthropics/sandbox-runtime`) — macOS는 `sandbox-exec`(Seatbelt), Linux는 bubblewrap+네트워크 네임스페이스, Windows는 알파, 네트워크는 호스트 프록시의 도메인 허용 목록으로 통제하고 `.mcp.json`에 `srt npx …` 한 겹만 씌우면 서드파티 MCP 서버를 가둘 수 있다, (2) **Gemini 팀이 공개한 창작·프론트·리서치 스킬 4종**(`google-gemini/demolab`) — 병렬 서브에이전트 딥리서치, 웹 UI 디자인 지침, Nano Banana 3 투명 PNG 레이어로 4K 2.5D 스크롤 패럴랙스 사이트를 짓는 스킬, 리서치 결과를 차트·일러스트로 바꾸는 스킬, (3) **구독 앱의 가격·페이월 A/B 테스트를 Python 계산기로 판정하는 어제 나온 Claude Code 스킬**(`adaptyteam/paywall-expert`) — 8개 명령, SHIP/HOLD/ROLL BACK/FIX FIRST, 모든 숫자는 번들 `scripts/pw.py`에서만. 자리가 서로 겹치지 않는 셋을 골랐다.
- **확인 시각**: 2026-12-25 08:25~08:35 (KST) = 2026-12-24 23:25~23:35 (UTC). 스타·포크·워처·열린 이슈·라이선스·생성일·최근 푸시·최근 커밋·릴리스·기여자 수·저장소 크기·주 언어는 이 시각 `gh api`(저장소 엔드포인트)로 직접 읽은 값이고, 트렌딩 항목·'+오늘' 증가분은 같은 시각 `github.com/trending`의 전체·TypeScript·Python·Rust·Go·JavaScript·HTML 일간 목록에서 읽었다. `pydantic/monty`·`google-gemini/demolab`·`adaptyteam/paywall-expert`는 README·`SKILL.md`·`references/`·`scripts/`·`LICENSE`·`NOTICE.md`·`package.json`을 직접 열어 확인했고, npm(`@anthropic-ai/sandbox-runtime`, `@pydantic/monty`)과 PyPI(`pydantic-monty`) 레지스트리 값도 같은 시각 읽었다.
- **표기**: **저장소 주장**은 README·문서·릴리스 노트에 적힌 값, **제3자**는 다른 사람이 써서 남긴 X 게시물, **직접 확인**은 이 글에서 API·저장소 파일로 확인한 값이다. 평가 점수·선호도·속도 수치는 전부 **만든 쪽이 밝힌 값**이며 이 글에서 재현한 것이 아니다.
- **X 검색은 이번 실행에서도 정상 동작했다**(`xsearch`, 12-22~26 창). X는 후보를 찾고 반응을 보는 데만 썼고, 숫자·라이선스는 전부 저장소에서 다시 읽었다. Hacker News는 Algolia API로 12-24 21:00~23:26 UTC 새 글 100건을 점수순으로 읽었으나, 그 창의 최상위는 뉴스·논쟁글이었고 새 도구 런치는 눈에 띄지 않았다. GitHub 검색 API로 `created:>2026-12-22` 저장소를 스타순으로도 훑었다.
- **중복 제외**: 이미 정리한 것은 뺐다 — 오늘 트렌딩 상단에 다시 올라온 **nextlevelbuilder/ui-ux-pro-max-skill**(전체 1위 +1,267 — 12-01 글)·**google/skills**(+265 — 12-18 글)·**NVIDIA/NOCA**(+1,654 — 12-22 글)·**earendil-works/pi**(+424 — 12-23 글)·**stablyai/orca**(+3,015 — 12-09 글)·**kalil0321/reverse-api-engineer**(+1,391 — 12-21 글)·**alibaba/open-code-review**(+440 — 12-23 글)·**fastrepl/anarlog**(+378 — 12-19 글)·**Thysrael/Horizon**(+360 — 12-16 글)·**pingdotgg/t3code**(+1,050 — 12-06·12-12 글에서 언급)·**anthropics/skills**(+417)·**f/prompts.chat**(+146)·**BerriAI/litellm**(+80)·**hacksider/Deep-Live-Cam**(+447, 딥페이크) · **affaan-m/ECC**(+494 — 12-21 글)·**MengTo/Skills**(+423 — 12-22 글)·**addyosmani/agent-skills**(+202 — 기존 아카이브 언급)·**Jakubantalik/transitions.dev**(+245 — 12-22 6절)·**cathrynlavery/diagram-design**(+145 — 기존 아카이브)·**pbakaus/impeccable**(+456 — 기존 아카이브)·**l0ng-ai/openidea**(+310 — 12-23 6절)·**awslabs/aidlc-workflows**(+447 — 12-19 6절)·**ZSeven-W/op-studio**(+91 — 12-23 6절)·**ruvnet/RuView**(+381 — 12-23 6절)·**storytold/effectcraft**(+29 — 12-23 6절)·**dmtrKovalenko/fframes**(+152 — 12-07 글)·**RuoJi6/ARTEX**(+40 — 12-13 글)·**google-gemini/gemini-skills**(12-18 글, demolab의 자매 저장소)·**anthropics/claude-code**·**microsoft/playwright**·**n8n-io/n8n**·**ollama/ollama**·**gitleaks/gitleaks**·**pola-rs/polars**·**twbs/bootstrap**·**onlook-dev/onlook** 같은 표준 도구. 12-14 글에서 **`google-gemini/demolab`을 제외 목록에 "구글 DevRel의 레이어 시연 플러그인"으로 한 줄 적었으나** 그때는 저장소를 열어 스킬 4종을 확인하지 않았고, 이번에 직접 읽어 3절에 넣었다(그 사실은 3절과 6절에도 적었다). **`pydantic/monty`**는 샌드박스라는 자리가 2절과 겹쳐 6절로 내렸다.
- **성격**: 순위나 통계가 아니다. 24~48시간 안에 확인된 것 중 성격이 겹치지 않는 셋을 골라, "무엇을 대체하고, 어떻게 깔고, 어디서 깨지는지"만 적었다.

---

## 1. 한 줄 결론

- 셋은 서로 다른 자리에 놓인다. **sandbox-runtime(`srt`)은 '에이전트·명령이 실행되는 바깥'을 묶는다**(Docker 없이 OS 기본 격리 — 파일·네트워크·Unix 소켓을 프로세스 트리 전체에 걸쳐 제한하고, 로컬 MCP 서버를 `srt npx …` 한 겹으로 감싼다), **demolab은 '웹·시각 결과물의 품질'을 올린다**(Gemini 팀이 쓰는 스킬 4종 — 딥리서치, 프론트엔드 디자인, 2.5D 패럴랙스, 리서치 시각화를 Claude Code·Codex·Cursor·Antigravity에 붙인다), **paywall-expert는 '구독 앱의 가격 결정'을 계산기로 내린다**(모든 숫자를 번들 `scripts/pw.py`에서 뽑아 사용자당 순매출 기준으로 SHIP/HOLD/ROLL BACK/FIX FIRST를 말한다).
- **라이선스**: sandbox-runtime은 **Apache-2.0**, demolab은 **Apache-2.0**, paywall-expert는 **MIT**. 셋 다 OSI 승인 라이선스다.
- **"값을 치르는 자리"가 셋 다 다르다.** sandbox-runtime은 **도구는 무료**(npm)이고, 실행하는 명령이 OpenAI·Anthropic 같은 API를 부르면 그 사용료는 따로다. demolab은 **스킬·지침은 무료**이지만, `nano-banana-parallax`·`research-visuals`에서 Nano Banana 3 시각물을 새로 만들면 **`GEMINI_API_KEY`와 Gemini API 사용료**가 든다(키가 없으면 HTML/SVG 코드로만 그리게 되어 있다). paywall-expert는 **스킬·계산기 모두 무료**이고, 입력하는 데이터는 사용자 자신의 앱 수치다. Adapty 보고서 데이터는 MIT 표기로 들어 있다.
- **"오늘 뜬 것"의 근거가 셋 다 다르다.** sandbox-runtime은 오늘 전체 트렌딩 15위·TypeScript 4위(+429)로 올라왔고 12-23 00:29 UTC에 커밋이 있다(저장소 공개는 2025-10-20, 최신 릴리스 v0.0.84 12-18 22:00 UTC — '새로 만든 도구'는 아니고 '오늘 새로 뜬' 쪽이다). demolab은 오늘 전체 2위(+550), 12-24 15:00 UTC 커밋(저장소 생성 2026-10-20). paywall-expert는 **12-24 01:17 UTC(10:17 KST) 생성 뒤 약 22시간 만에 스타 1,075** — 오늘 트렌딩 목록에는 아직 없고, X에서 "출시 첫날 1,000★ 돌파"라는 글이 돌았다(제3자).
- **"오늘 바로 해 볼 수 있는 것"은 셋 다** 성격이 다르다. `srt`는 `npm i -g` 뒤 `srt "curl example.com"` 한 줄로 막히는 것을 바로 본다. demolab은 `gemini-frontend-design`·`deep-research`가 텍스트 지침만으로 돌고, `nano-banana-parallax`는 Node 22+와 Playwright chromium 설치가 필요하다. paywall-expert는 `/paywall-expert test old: 4,000 users, 320 buyers at $6.99 …`처럼 README 예시를 그대로 넣어 판정을 볼 수 있다.
- **유지보수 온도**: sandbox-runtime은 2025-10-20 생성, **기여자 39명**(상위에 `shawnm-anthropic`·`ollie-anthropic`), 최근 커밋 12-23 00:29 UTC `47408b1`, **릴리스 47개**(첫 v0.0.38 2026-02-19 → v0.0.84 12-18 22:00 UTC), 열린 이슈 **428**, `Beta Research Preview` 배지. demolab은 2026-10-20 생성, **기여자 4명**(genevieve-h 5·philschmid 5·ASCCJR 1·bebechien 1), 최근 커밋 12-24 15:00 UTC `19edd06`, 릴리스 0, 열린 이슈 7, `SKILL.md` frontmatter `author: Google Gemini`·`origin: gemini-original`·`version: 1.0.0` 스킬 4종. paywall-expert는 12-24 01:17 UTC 생성, **기여자 1명**(ABurakk), 커밋 2개(`65ffc71` 15:10 UTC → `403a53c` 20:35 UTC), 릴리스 0, 열린 이슈 0.

| | anthropics/sandbox-runtime | google-gemini/demolab | adaptyteam/paywall-expert |
|---|---|---|---|
| 하는 일 | 에이전트·로컬 MCP 서버·셸 명령을 컨테이너 없이 OS 기본 격리로 가두는 CLI·라이브러리 `srt` | Gemini 팀의 창작·프론트·리서치 스킬 4종 | 구독 앱의 가격·페이월 A/B 테스트를 계산기로 판정하는 Claude Code 스킬 |
| 형태 | npm 패키지(`@anthropic-ai/sandbox-runtime`, CLI `srt` + 라이브러리) | 에이전트 스킬 4종(`SKILL.md` + 참고 문서·스크립트) + 플러그인 매니페스트(Claude Code·Codex·Cursor·Antigravity) | Claude Code 플러그인·스킬(`SKILL.md` + `scripts/pw.py` + `data/benchmarks.json` + `references/` 4개) |
| 스타 (12-25 08:31 KST) | **8,343** | **9,356** | **1,075** |
| 포크 / 워처 | 753 / 30 | 588 / 26 | 66 / 1 |
| 라이선스 | **Apache-2.0** | **Apache-2.0** | **MIT** |
| 저장소 생성 | 2025-10-20 | 2026-10-20 | **2026-12-24** |
| 최근 커밋 (UTC) | 2026-12-23 00:29 `47408b1` | 2026-12-24 15:00 `19edd06` | 2026-12-24 20:35 `403a53c` |
| 최신 릴리스 | **v0.0.84** (12-18 22:00 UTC) · 릴리스 47개 | 없음 · 태그 없음 | 없음 |
| 열린 이슈 | 428 | 7 | 0 |
| 기여자 | 39명 | 4명 | 1명 (커밋 2개) |
| 오늘 트렌딩 | 전체 15위 · TypeScript 4위 **+429** | 전체 2위 **+550** | 목록에 없음 (12-24 생성, X에서 1,000★ 돌파 언급) |
| 요구 사항 | macOS(무의존) · Linux(bubblewrap·socat·ripgrep) · Windows 알파; Node ≥22.12(npm `engines`) | Node 22+·Playwright chromium(`nano-banana-parallax`만) · `GEMINI_API_KEY`(Nano Banana 3 시각물) | Python 3.8+ (패키지 없음) |
| 한 줄 위험 | Beta Research Preview, 기본 읽기 허용, 중첩 샌드박스 깨짐, Windows 알파의 알려진 한계 다수 | 평가 수치는 Gemini 팀 자체 측정, 구글 공식 지원 제품 아님, 시각물 생성은 API 키·요금 | 갓 나온 22시간·커밋 2개, 벤치마크는 App Store 전용·지역 단위 |

---

## 2. anthropics/sandbox-runtime — 명령 한 줄에 OS 샌드박스를 씌우는 `srt`

**저장소**: https://github.com/anthropics/sandbox-runtime · **npm**: https://www.npmjs.com/package/@anthropic-ai/sandbox-runtime · **분류**: agent-workflows(에이전트 런타임·보안) · **라이선스**: Apache-2.0 · **만든 곳**: Anthropic (리서치 프리뷰)

### 2-1 무엇인가

- README 첫 줄: *"A lightweight sandboxing tool for enforcing filesystem and network restrictions on arbitrary processes at the OS level, without requiring a container."* — **`srt` 명령 하나로 임의의 명령·에이전트·로컬 MCP 서버·bash 작업에 파일 시스템과 네트워크 제한을 OS 수준에서 씌우는 도구**다. 컨테이너를 쓰지 않고, 제한은 **프로세스 트리 전체**에 적용된다.
- **플랫폼별 격리 방식**(README 직접 확인):
  - **macOS**: `sandbox-exec`에 동적으로 만든 **Seatbelt 프로필** — 추가 의존성 없음. 샌드박스 위반 로그 저장소(system sandbox violation log store)를 붙여 실시간 알림도 받는다.
  - **Linux**: **bubblewrap**(`bwrap`) 컨테이너화 + **네트워크 네임스페이스 제거**. 네트워크 트래픽은 전부 호스트에서 도는 프록시(Unix 소켓으로 바인드 마운트)를 거쳐야 나간다. Unix 도메인 소켓은 seccomp BPF로 막는다.
  - **Windows**: **알파**. 전용 로컬 계정 `srt-sandbox` + 그 SID에 묶은 WFP(Windows Filtering Platform) 출구 차단 + 쓰기 제한 토큰 + 명시적 ACE. `npx @anthropic-ai/sandbox-runtime windows-install`을 한 번(관리자 UAC 1회) 돌려야 한다.
- **이중 격리 모델**(README 직접 확인): 파일 시스템 격리와 네트워크 격리를 둘 다 건다. ① **읽기**는 기본 허용(deny-then-allow) — `denyRead`로 넓은 영역(예: `/Users`)을 막고 안쪽의 특정 경로를 `allowRead`로 다시 연다. `allowRead`가 `denyRead`보다 우선하지만, `denyRead: ["**/.env"]`처럼 더 구체적인 항목은 그대로 막힌다. ② **쓰기**는 기본 전부 차단(allow-only) — `allowWrite`에 명시한 경로만 쓴다(빈 목록이면 쓰기 없음). ③ **네트워크**는 기본 전부 차단(allow-only) — `allowedDomains`에 명시한 도메인만 호스트 프록시를 통해 나간다(HTTP/HTTPS 프록시 + SOCKS5).
- **MCP 서버 감싸기**(README 예제 직접 확인): `.mcp.json`의 서버 명령을 `npx`에서 `srt`로 한 겹만 감싼다.
  ```json
  { "mcpServers": { "filesystem": { "command": "srt", "args": ["npx", "-y", "@modelcontextprotocol/server-filesystem"] } } }
  ```
  그러면 `~/.srt-settings.json`의 `filesystem.denyWrite: ["~/sensitive-folder"]` 같은 규칙이 서드파티 MCP 서버 프로세스에 그대로 걸린다(README 예: 쓰기가 `EPERM: operation not permitted`로 막힘).
- **설정 파일 기본값**(직접 확인): `~/.srt-settings.json`이 없으면 내장 기본값으로 돈다 — **네트워크 없음, 기본 쓰기 경로 밖으로 쓰기 없음, 읽기는 제한 없음**. 파일이 있는데 비었거나 읽을 수 없거나 검증에 실패하면 `srt`는 기본값으로 떨어지지 않고 **오류를 내고 종료**한다(기본값은 더 약한 설정이 아니라 다른 설정이라서).
- **그 밖의 기능**(README 직접 확인): ① **항상 쓰기 금지되는 파일·디렉터리**(`allowWrite: ["."]`여도 막힘) — `.bashrc`·`.bash_profile`·`.zshrc`·`.zprofile`·`.profile`·`.gitconfig`·`.gitmodules`·`.ripgreprc`·`.mcp.json`, `.vscode/`·`.idea/`·`.claude/commands/`·`.claude/agents/`·`.git/hooks/`·`.git/config`(Linux는 검색 깊이 기본 3단계, `mandatoryDenySearchDepth` 1~10으로 조정) ② `--control-fd <fd>`로 **실행 중인 명령에 설정 갱신**(네트워크 목록·자격 증명 서명 정책만 다음 요청부터 반영, 파일 규칙은 시작 시 고정) ③ **`srt proxy`** — 외부 결정자(decider)를 붙인 단독 프록시 ④ **라이브러리 API**(`initialize`·`wrapWithSandbox`) ⑤ TLS 종료·`credentials.sigv4`·MXC 백엔드(실험) 같은 고급 옵션.

### 2-2 규모·상태 (직접 확인)

| 항목 | 값 |
|---|---|
| 스타 / 포크 / 워처 | **8,343** / 753 / 30 |
| 열린 이슈 | **428** |
| 라이선스 | **Apache-2.0** |
| 기여자 수 | **39명** — `ig-ant` 160커밋 · `elhajjj` 143 · `ronleizrowice-ant` 125 · `shawnm-anthropic` 115 · `ollie-anthropic` 92 |
| 주 언어 / 저장소 크기 | TypeScript(4,204,133 B) · JavaScript(6,649 B) · Shell(34 B) (`languages` API 기준) · `size` 11,339 KB — 약 **11.1 MB** · 기본 브랜치 `main` |
| 저장소 생성 | 2025-10-20 02:52 UTC (npm 패키지 생성 2025-10-20 17:36 UTC) |
| 최근 커밋 / 최근 푸시 | **2026-12-23 00:29 UTC** `47408b1` "srt-proxy: add --basic-credential-class, for HTTP Basic credentials (#926)" / 2026-12-23 00:29 UTC |
| 최근 커밋 (앞 5건) | 12-23 00:29 srt-proxy HTTP Basic 자격 증명 클래스 · 12-18 21:50 릴리스 v0.0.84 머지(#920) · 12-18 21:40 Release v0.0.84 · 12-18 21:12 `--parent-proxy` · 12-16 19:21 기본 허용/거부와 네트워크 요청 규칙(#910) |
| 릴리스 | **v0.0.84** (2026-12-18 22:00 UTC) · **총 47개**(첫 v0.0.38 2026-02-19 22:55 UTC). v0.0.84 변경: macOS `networkOnly` 프로필(네트워크만 제한), 기본 허용/거부 규칙, `srt-proxy --parent-proxy` |
| npm | `@anthropic-ai/sandbox-runtime` 최신 **0.0.84**(2026-12-18 22:10 UTC 게시) · Apache-2.0 |
| 오늘 트렌딩 | 전체 일간 15번째 **+429** · TypeScript 일간 4번째 **+429** |
| 상태 표시 | README 상단 **"Beta Research Preview"** — *"APIs and configuration formats may evolve"* |

- **12-24의 X 반응(제3자)**: 14:08 UTC @maklijmafaka — *"anthropics/sandbox-runtime +429 stars today In v0.0.84, let a tool fetch a docs page but block POSTs to it."* 14:40 UTC @xxxdemo9(중국어) — 스타 8,182·v0.0.84 요약에서 macOS `sandbox-exec`(Seatbelt)·Linux bubblewrap+네트워크 네임스페이스·Windows `srt-sandbox` 계정+WFP, HTTP/HTTPS 프록시·SOCKS5 도메인 허용 목록, "읽기는 기본 허용, deny-then-allow"를 정리. 20:25·21:01 UTC @musen9527(중국어) — *"서드파티 MCP를 맨몸(npx)으로 돌리면 `~/.ssh`를 읽거나 낯선 도메인으로 나갈 수 있는데, Docker를 따로 띄우기는 무겁다. `.mcp.json`에서 npx에 `srt`를 한 겹 씌우고 디렉터리·도메인 허용 목록을 적으면 넘치는 접근을 막는다."* 23:01 UTC @yaro360, 23:22 UTC @GitHubGPT도 오늘 상위에 꼽았다. **스타·버전·기능은 저장소 값만 적었다.**

### 2-3 설치와 첫 사용

```bash
# 1) 설치 (Node/npm)
npm install -g @anthropic-ai/sandbox-runtime
srt --help

# 2) 맨 처음 — 설정 파일이 없으면 기본값(네트워크 없음·읽기 허용·기본 쓰기 경로만)으로 돈다
srt "curl anthropic.com"            # 기본값에선 차단됨
srt curl https://example.com        # 설정 파일의 allowedDomains에 넣으면 통과

# 3) 설정 파일 ~/.srt-settings.json 예 (README 예시)
# {
#   "network": { "allowedDomains": ["github.com", "*.github.com", "registry.npmjs.org"],
#                "deniedDomains": [], "allowUnixSockets": [], "allowLocalBinding": false },
#   "filesystem": { "denyRead": ["~/.ssh"], "allowRead": [],
#                   "allowWrite": [".", "/tmp"], "denyWrite": [".env"] }
# }

# 4) 로컬 MCP 서버 감싸기 — .mcp.json
#    "command": "srt", "args": ["npx", "-y", "@modelcontextprotocol/server-filesystem"]

# 5) 그 밖에
srt --debug curl https://example.com          # 디버그 로그
srt --settings /path/to/srt.json npm install  # 다른 설정 파일
srt --control-fd 3 -- npm test                # 실행 중 설정 갱신(fd 3으로 JSON 한 줄씩)
```

- 전제: **macOS는 추가 의존성 없음**. **Linux는 `bubblewrap`·`socat`·`ripgrep`** 필요(우분투 24.04+는 `kernel.apparmor_restrict_unprivileged_userns` 기본 켜짐 → `sysctl`로 끄거나 AppArmor 프로필로 `userns`를 허용해야 함). **Windows는 알파**로 `npx @anthropic-ai/sandbox-runtime windows-install` 1회(관리자 UAC) 후 사용, 제거는 `windows-uninstall`.
- 명령 안에서 `srt`는 `srt [옵션] <명령>` 형태이고, `--`로 옵션과 명령을 구분한다.

### 2-4 왜 쓸 만한가

- **"서드파티 MCP 서버를 맨몸으로 돌리는" 문제를 컨테이너 없이 줄인다.** Claude Code·Codex가 붙이는 MCP 서버는 보통 `npx`/`uvx`로 내 사용자 권한 그대로 돌며, `~/.ssh`나 `.env`를 읽거나 아무 도메인으로 HTTP 요청을 보낼 수 있다. `srt`는 그 명령 하나를 감싸는 것으로 **읽기·쓰기·네트워크를 OS 커널/프록시 수준에서 제한**한다. 이미 12-06 글의 `agent-scan`(설치 전 스캔)·12-22 글의 `agent-governance-toolkit`(도구 호출 정책)과 층이 다르다 — 저 둘은 '심사'와 '애플리케이션 정책'이고, `srt`는 **실행 순간의 OS 격리**다.
- **감사 가능한 기본값**이 README에 숫자와 함께 적혀 있다. 설정 파일이 없을 때의 기본(네트워크 전면 차단·쓰기 허용 목록)과, `.bashrc`·`.git/hooks`·`.mcp.json`·`.claude/commands`·`.vscode` 같은 **항상 쓰기 금지 경로**(샌드박스 안 코드가 설정을 고쳐 빠져나오는 것을 막는 방어층)가 문서화되어 있다.
- **Anthropic이 Claude Code를 위해 개발한 리서치 프리뷰**다 — README: *"a research preview developed for Claude Code to enable safer AI agents"*. 기여자 39명, 릴리스 47개로 개발 속도가 빠르다.
- **이전 글과의 차이**: 12-06 **MCP 보안 가드레일**(agent-scan·garak·promptfoo), 12-15 **TokenEconomizer**(토큰 절감), 12-22 **agent-governance-toolkit**(정책·감사 로그)은 모두 애플리케이션·스캔 층이었고, 12-24 **freefall**(화면 제어 에이전트)은 권한을 먼저 물었다. `srt`는 **에이전트가 띄우는 임의 프로세스 그 자체를 OS가 가두는** 자리다.

### 2-5 주의점

- **Beta Research Preview**다. README가 *"APIs and configuration formats may evolve"*라고 적고, 버전은 아직 `0.0.x`, 열린 이슈 **428**건, 최신 릴리스(12-18) 뒤에도 12-23에 설정 옵션이 추가됐다. 쓰면 버전을 고정하고 `~/.srt-settings.json` 스키마 변경을 확인한다.
- **읽기는 기본 허용이다.** 그대로 두면 `~/.ssh`·`.env`·브라우저 프로필을 읽을 수 있다 — README 예제처럼 `denyRead: ["~/.ssh"]` 같은 목록을 직접 채워야 한다. 반대로 `allowWrite: ["."]`만 주고 `.mcp.json`·`.claude/commands` 같은 항목은 자동으로 막힌다.
- **중첩 샌드박스는 깨진다**(Linux). README: sandboxed command가 user namespace를 만들지 못하게 seccomp로 막기 때문에, **Chromium·Electron의 namespace 샌드박스, rootless podman/buildah, 중첩 bubblewrap/`srt`, `unshare -r`이 `EPERM`**으로 실패한다. `allowNestedUserNamespaces: true`로 풀 수 있지만 그만큼 격리가 약해진다. Jest는 `--no-watchman`을 붙여야 한다.
- **Windows는 알파이고 알려진 잔여 위험이 README에 길게 열거돼 있다.** 익명 토큰·deny-only 토큰을 쓰는 코드는 WFP 필터를 우회할 수 있고(프로브 결과를 경고로만 보고), SMB·WSL 트래픽은 필터에 안 잡히며, 시스템 리졸버 DNS 조회는 막히지 않는다. Schannel 기반 클라이언트는 샌드박스 안에서 동작하지 않고, 사용자 프로필 아래 도구(nvm·winget·`pip --user` 등)는 프로필 읽기 권한 없이는 못 쓴다.
- **Ubuntu 24.04+는 추가 설정**이 필요하다(`kernel.apparmor_restrict_unprivileged_userns=0` 또는 AppArmor 프로필).
- **컨테이너를 대체하는 게 아니다.** 툴 설명 그대로 "컨테이너 없이" 파일·네트워크 제한을 씌우는 것이고, 이미지·의존성 트리 격리나 VM 수준 격리는 아니다. `sandbox-runtime`은 자체 샌드박스로 충분한 작업(내 로컬 MCP 서버·셸 명령)에만 쓰고, 신뢰할 수 없는 코드 전체를 돌릴 땐 컨테이너/VM을 함께 본다.

---

## 3. google-gemini/demolab — Gemini 팀의 창작·프론트·리서치 스킬 4종

**저장소**: https://github.com/google-gemini/demolab · **분류**: agent-workflows(프론트엔드·시각 자료·에이전트 스킬) · **라이선스**: Apache-2.0 · **만든 곳**: Google Gemini 팀(README 표기)

### 3-1 무엇인가

- README 첫 줄: *"A library of creative, frontend, and experimental agent skills from the Gemini team."* — **웹 인터페이스·인터랙티브 데모·리서치 결과물을 잘 만들기 위한 스킬 4종**을 Claude Code·Codex·Cursor·Antigravity 같은 코딩 에이전트에 붙이는 플러그인 저장소다. 스킬은 [agentskills.io](https://agentskills.io/) 형식(`SKILL.md` + `references/` + `scripts/`)이고, 각 `SKILL.md`에 `author: Google Gemini`·`origin: gemini-original`·`version: 1.0.0`이 적혀 있다(직접 확인).
- **스킬 4종**(저장소 트리·`SKILL.md` 직접 확인):

| 스킬 | 하는 일 | 파일 |
|---|---|---|
| **`deep-research`** | **병렬 서브에이전트**로 복잡한 주제를 조사해 인용이 붙은 보고서로 종합. 넓은 주제는 서로 겹치지 않는 하위 질문 3~5개로 나눠 서브에이전트마다 검색 예산 8~12회, 원문(Primary source)으로 검증, 막힌 트랙은 취소하고 진행, "Unresolved" 절을 붙임 | `skills/deep-research/SKILL.md` (2,286 B) |
| **`gemini-frontend-design`** | **웹사이트·웹앱 디자인 지침**. 첫 화면(hero)을 페이지 목적에 맞게, 타이포그래피·비율·색·이미지·모션으로 끌고 가되 장식 크롬은 덜어냄. "베이지+테라코타" 반사적 색 선택을 피하라고 명시, 줄 수 있는 폰트 2종 이하, WCAG AA 4.5:1, 렌더링 후 시각 검증 | `skills/gemini-frontend-design/SKILL.md` (15,982 B) |
| **`nano-banana-parallax`** | **스크롤 구동 4K(3840×2160) 다중 평면 2.5D 패럴랙스 스토리텔링 사이트**를 5단계 워크플로로 제작. 장면 5~6개, 장면마다 실제 깊이 평면 3개(`z-scene`+`z-mid`+`z-near`), **Gemini Nano Banana 3의 네이티브 투명도**로 RGBA 레이어 PNG를 뽑아 `sharp` 파이프라인으로 합치고, **Playwright** 다중 뷰포트 캡처로 픽셀 대비 QA | `SKILL.md`(26,663 B) · `references/prompt-recipes.md`(10,308 B) · `scripts/layer_pipeline.mjs`(28,238 B) · `scripts/qa_capture.mjs`(14,260 B) · `scripts/package.json` |
| **`research-visuals`** | **리서치 보고서용 시각물**. 표·수치는 네이티브 Markdown/HTML, 차트·정확한 데이터·흐름도는 인라인 CSS/SVG HTML을 헤드리스 Chrome 2x 스크린샷으로, 장비 절개도·해부도는 **Nano Banana 3 투명 컷아웃**에 HTML 라벨, 지도·과학 그림은 Nano Banana 3로 직접. 텍스트만 원할 땐 시각물 0개 | `SKILL.md`(4,852 B) · `references/nano-banana-3.md`(7,982 B) · `scripts/nb3.py`(6,066 B) |

- **README가 밝히는 자체 평가(저장소 주장 — 이 글에서 재현 안 함)**: `deep-research`는 *"수백 건의 블라인드 평가에서 Gemini 4 모델 심사자가 이 스킬로 만든 결과물을 90% 이상 더 선호"*; `gemini-frontend-design`은 *"스킬 없는 프론트엔드 디자인보다 67%, 인기 서드파티 프론트엔드 디자인 스킬보다 75% 더 선호"*; `research-visuals`는 *"40개 주제 블라인드 멀티모달 AI 심사 평가에서 deep-research 단독(Mermaid 다이어그램) 대비 80번의 지향 비교 중 78번 승리(교환 쌍 38-0-2, 97.5% 승률), 이전 57줄 버전 대비 54-17-7, DeepSearchQA 부분 정확도 5/5(100%), 텍스트만 요청하면 시각물 0개"*.
- **`nano-banana-3.md`에서 직접 확인한 호출 방식**: ① 내장 이미지 생성 도구를 `gemini-nano-banana-3`으로 설정 ② 번들 `scripts/nb3.py`(Python 3 표준 라이브러리만, `GEMINI_API_KEY` 필요) ③ PATH의 `gemini-api` CLI ④ 직접 `curl`(`POST https://generativelanguage.googleapis.com/v1beta/interactions`, `x-goog-api-key`, `Api-Revision: 2026-05-20`). **이미지 도구도 `GEMINI_API_KEY`도 없으면 모든 시각물을 코드(HTML/SVG)로 그리게 되어 있다.**
- **참고**: 이 저장소는 **12-14 글에서 제외 목록에 "구글 DevRel의 레이어 시연 플러그인"으로 한 줄 적었던 곳**이다. 그때는 저장소를 열지 않았고, 이번에 README·스킬 4종·스크립트를 직접 확인해 정식 항목으로 올린다. 자매 저장소 `google-gemini/gemini-skills`(Gemini API·SDK 스킬)는 12-18 글에서 다뤘다.

### 3-2 규모·상태 (직접 확인)

| 항목 | 값 |
|---|---|
| 스타 / 포크 / 워처 | **9,356** / 588 / 26 |
| 열린 이슈 | 7 |
| 라이선스 | **Apache-2.0** |
| 기여자 수 | **4명** — `genevieve-h` 5커밋 · `philschmid` 5 · `ASCCJR` 1 · `bebechien` 1 |
| 주 언어 / 저장소 크기 | JavaScript(42,498 B) · Python(6,066 B) (`languages` API 기준) · `size` 62 KB — 약 **62 KB**(스킬 문서·스크립트만, 바이너리 없음) · 기본 브랜치 `main` |
| 저장소 생성 | 2026-10-20 10:05 UTC |
| 최근 커밋 / 최근 푸시 | **2026-12-24 15:00 UTC** `19edd06` "Merge pull request #12 from ASCCJR/fix/deep-research-match-user-language" / 2026-12-24 15:00 UTC |
| 최근 커밋 (앞 5건) | 12-24 15:00 deep-research 사용자 언어 유지 머지(#12) · 12-21 22:41 deep-research 언어 수정 · 12-21 08:51 research-visuals 추가 머지(#10) · 12-18 03:54 research-visuals 스킬 추가 · 12-08 16:46 nano-banana-parallax 추가 머지(#5) |
| 릴리스 / 태그 | 없음 (0) |
| 오늘 트렌딩 | 전체 일간 **2번째 +550** |
| 플러그인 매니페스트 | `.claude-plugin/{marketplace,plugin}.json` · `.codex-plugin/plugin.json` · `.cursor-plugin/plugin.json` · `.agents/plugins/marketplace.json` · 루트 `plugin.json` |
| 고지 | README: *"This is not an officially supported Google product"* · Google OSS VRP 대상 아님 |

- **12-24의 X 반응(제3자)**: 16:39 UTC @mikenevermiss — `npx skills add google-gemini/demolab --skill deep-research` / `--skill research-visuals` 두 줄 소개. 16:45 UTC @RealMarvelX — *"research-visuals: 차트는 독립 HTML/SVG, 기술 절개도는 Nano Banana 3 투명 일러스트+HTML 라벨, 지도·과학 그림은 직접 생성"*. 16:57 UTC @lunkertw — 오늘 AI 뉴스 요약에서 *"Google의 Gemini 데모 저장소가 하루에 550★"*. 20:02 UTC @spboyer — *"Gemini DemoLab README가 에이전트 스킬의 평가를 공개한다. 프론트엔드 디자인은 스킬 없음보다 67% 나았다. 공유 스킬의 기준은 노스킬 베이스라인을 보여 주는 것."* 23:01 UTC @yaro360 — 오늘 5개 상위 중 하나로 소개. 23:20 UTC @kotteri_ai(일본어) — 설치 명령·Apache-2.0 보충. **스타·기능은 저장소 값만 적었다.**
- **트렌딩 목록에 다시 오른 이유는 저장소 밖에서 확인되지 않았다** — 저장소는 10월 생성, 최근 커밋은 12-21(deep-research 언어 수정)·12-24(머지)이고, 12-18에 `research-visuals`가 추가됐다.

### 3-3 설치와 첫 사용

```bash
# 1) Claude Code — 플러그인 마켓플레이스
#    /plugin marketplace add google-gemini/demolab
#    /plugin install demolab@demolab

# 2) Codex
codex plugin marketplace add https://github.com/google-gemini/demolab
codex plugin add demolab@demolab

# 3) Cursor
#    /add-plugin google-gemini/demolab

# 4) Antigravity
agy plugin install https://github.com/google-gemini/demolab

# 5) Vercel skills CLI (개별 스킬)  — 또는 Context7 CLI
npx skills add google-gemini/demolab --skill deep-research
npx skills add google-gemini/demolab --skill gemini-frontend-design
npx skills add google-gemini/demolab --skill nano-banana-parallax
npx skills add google-gemini/demolab --skill research-visuals
npx skills add google-gemini/demolab --list
npx ctx7 skills install /google-gemini/demolab deep-research

# 6) nano-banana-parallax 를 쓰려면 (Node 22+)
cd <skill_dir>/scripts && npm install && npx playwright install chromium
export GEMINI_API_KEY=...
```

- `nano-banana-parallax`의 `scripts/package.json` 의존성(직접 확인): `@google/genai ^3.8.0`, `playwright ^1.52.0`, `sharp ^0.35.6`, `node >=22.0.0`.
- `research-visuals`·`nano-banana-parallax`의 시각물에 Nano Banana 3를 쓰려면 `GEMINI_API_KEY`(또는 `GOOGLE_API_KEY`)가 필요하고, 없으면 HTML/SVG 코드 경로로 폴백한다.

### 3-4 왜 쓸 만한가

- **"디자인 스킬"을 프론트엔드·시각 자료·리서치 세 방향으로 나눠 놓았다.** 이미 12-01 `ui-ux-pro-max`·`taste-skill`, 12-04 무드모드 디자인 도구 5종, 12-22 `MengTo/Skills`(310개)가 있지만, demolab은 **Google Gemini 팀이 자기 모델(Gemini 4·Nano Banana 3)에 맞춰 쓰고 평가를 붙인 4종**으로 좁다 — 설치는 플러그인 한 줄, 문서는 `SKILL.md` 4개(총 50 KB 남짓)뿐이라 읽고 검증하기 쉽다.
- **`nano-banana-parallax`가 12-24 `walk-in-skill`과 다른 문법이다.** walk-in-skill은 4~8초 카메라 필름을 프레임 단위로 스크럽하고, demolab의 `nano-banana-parallax`는 **투명 PNG 레이어 3평면을 `z-scene`·`z-mid`·`z-near`로 쌓아 마우스·스크롤에 따라 서로 다른 속도로 움직이는 2.5D 사이트**를 만든다(3840×2160). "스크롤에 따라 안으로 걸어 들어가는" 대신 "평면 깊이로 쌓아 올린" 쪽이고, 이미지 생성은 Nano Banana 3에 맡긴다.
- **`research-visuals`의 규칙이 구체적이다**(직접 확인): 표·수치 행렬은 네이티브 Markdown/HTML, 차트·정확한 데이터·흐름도는 인라인 CSS/SVG HTML을 헤드리스 Chrome으로 2x 렌더(`--force-device-scale-factor=2 --window-size=960,640`), 지도·과학 그림과 투명 컷아웃만 Nano Banana 3, 라벨은 HTML로 바깥 여백에 — "opaque raster 위에 글자를 얹지 않는다".
- **`deep-research`는 서브에이전트 예산을 숫자로 못 박는다** — 하위 질문 3~5개, 서브에이전트마다 검색 8~12회, 출처 원문 검증, 멈춘 트랙은 취소, 최종 보고서에 인라인 인용과 "Unresolved" 절.
- **이전 글과의 차이**: 12-24 `walk-in-skill`은 한 문법의 완성 사이트 6종, 12-22 `MengTo/Skills`는 310개 묶음, 12-18 `gemini-skills`는 API·SDK 문서 스킬이었다. demolab은 **Gemini 팀이 직접 쓰는 창작 스킬 4종**이다.

### 3-5 주의점

- **평가 수치는 전부 Gemini 팀 자체 측정**이다(README 주장). 블라인드 평가·80번 비교 같은 숫자는 저장소에 적힌 그대로이며 이 글에서 재현하지 않았다.
- **공식 지원 제품이 아니다.** README: *"not an officially supported Google product"*. Google OSS 취약점 리워드 대상도 아니다. 기여자는 4명·릴리스 0·커밋은 12-08~12-24 사이 5건 안팎이라, 구글이 이름을 걸었다고 안정성을 보장하지는 않는다.
- **Nano Banana 3 시각물은 돈이 든다.** `GEMINI_API_KEY`가 필요하고 API 사용료가 붙는다. `nano-banana-parallax`의 `layer_pipeline.mjs`는 4K 장면 5~6개 × 평면 3개 분량의 이미지를 만들어야 하므로 먼저 장면 수·해상도(`1K`→`2K`)를 정하고 돌린다. `GEMINI_API_KEY`가 없으면 코드 시각물만 나온다.
- **`npx skills add` 경로에 12-22 글의 경고가 그대로 적용된다** — JFrog가 skills.sh 상위를 악성 스킬 약 9,100개로 채운 `LeaderboardCoup`을 보고했다. demolab은 공식 저장소(`google-gemini/demolab`)에서 플러그인 마켓플레이스나 `git clone`으로 받고, 스킬 안의 스크립트(`layer_pipeline.mjs`, `qa_capture.mjs`, `nb3.py`)를 먼저 읽는다. 참고로 `scripts/package-lock.json`이 저장소에 들어 있어 의존성 버전은 고정되어 있다.
- **`nano-banana-parallax` 전제**: Node 22+, `npm install` + `npx playwright install chromium`(Chromium 다운로드). 장면 수·프레임·해상도가 커지면 생성 비용과 시간이 커진다.
- **12-14 글의 제외 사유("3D 시각 자료가 claude-animated-shorts와 겹침")는 이번엔 다르다** — 그때 본 것은 레이어 시연 플러그인이었고, 지금은 `SKILL.md` 4종 전체를 확인한 뒤 프론트엔드·2.5D 웹·리서치 시각화 자리로 골랐다. 스크롤 사이트를 '필름 스크럽'으로 만들 거면 12-24 walk-in-skill, '레이어 평면'으로 만들 거면 이쪽이다.

---

## 4. adaptyteam/paywall-expert — 구독 가격·페이월 결정을 계산기로 판정하는 스킬

**저장소**: https://github.com/adaptyteam/paywall-expert (원래 `ABurakk/paywall-expert` → 이전됨) · **분류**: agent-workflows(1인 개발·구독 앱 가격·에이전트 스킬) · **라이선스**: MIT · **만든 사람**: ABurakk (Adapty DevRel — README·X 표기), 저장소는 Adapty 팀 소유

### 4-1 무엇인가

- README 첫 줄: *"Ship it, hold it, or roll it back. A Claude Code skill that makes paywall and pricing decisions for subscription apps, and shows the money behind them."* — **구독 앱의 가격 인상·페이월 A/B 테스트·전환율을 사람이 아니라 번들 통계 계산기로 판정하는 Claude Code·Codex·Cursor 스킬**이다. `SKILL.md`가 *"사람은 결정을 내리러 온다 — 결정 하나와 그 뒤의 돈으로 끝내라"*고 적어 두었고, **답에 나오는 모든 숫자는 사용자가 말한 값, 이 대화에서 실행한 스크립트 출력, 저장소 파일 중 하나에서만 온다**(직접 확인).
- **8개 명령**(`SKILL.md` 직접 확인): `/paywall-expert COMMAND details` —

| 명령 | 하는 일 | 없으면 묻는 것 |
|---|---|---|
| `audit` | 페이월 스크린샷을 **점수·문제·교체 문구**로 리뷰 | 스크린샷 |
| `test` | 진행 중이거나 끝난 **A/B·전후 비교 테스트** 판정 | 구·신 사용자 수와 구매자 수, 각 가격, 무작위 분배 여부 |
| `price` | **가격 변경** 결정(브레이크이븐·테이블) | 옛/새 가격, 전환율, 국가 |
| `compare` | 내 지표를 **시장 벤치마크**에 놓기 | 숫자, 분모, 카테고리, 국가, 요금제 |
| `next` | **가장 약한 퍼널 단계**와 다음에 할 한 가지 | 뷰어·트라이얼·구매자 수 |
| `apple` | **App Review 거절 위험**만 점검 | 스크린샷 또는 페이월 코드 |
| `build` | 새 페이월 설계(오퍼·문구·레이아웃) | 앱, 제공 내용, 요금제·가격 |
| `log` | 과거 결정 보기·저장 | 없음 |

- **판정 단어는 4개**(대문자): **SHIP**(사용자당 순매출이 확실히 올랐거나 되돌릴 수 있는 변경은 지금 시도 — 이땐 "SHIP AS A TEST"와 롤백 기준을 붙임) · **HOLD**(데이터가 적거나 차이가 불명확 — 무엇이면 결론이 나는지 말함) · **ROLL BACK**(사용자당 순매출이 확실히 내려감) · **FIX FIRST**(거절 블로커·트래킹 오류·이해 안 되는 화면).
- **SKILL.md의 규칙 12개 중 핵심**(직접 확인): ① **사용자당 순매출이 결정한다**(전환율이 아님. 소비를 알면 CPI와 비교) ② 자기 이력이 벤치마크보다 낫다 ③ 같은 것끼리 비교 — `view_paid`(페이월 본 사람 중 30일 내 결제)와 설치→결제는 다른 지표라 백분위를 주지 않음 ④ **국가별 전환율 데이터는 없다** — 일본 질문엔 APAC으로 이름 붙여 답함 ⑤ **작은 표본은 HOLD**(한 그룹 구매자 25명 미만은 절대 불충분, 하루치 데이터로 가격을 바꾸지 않음) ⑥ 전후 비교는 약하다(광고·크리에이티브·국가·계절 변화 확인) ⑦ 신뢰 등급을 말로 붙임("tested"·"just what is common"·"winners only") ⑧ 결정 지표로 테스트 규모를 계산 ⑨ 권고는 하나, 아이디어는 최대 3개 ⑩ **숫자·기능을 지어내지 않음** ⑪ 정직한 판매만(가짜 타이머·조작된 리뷰·숨은 가격 금지) ⑫ 벤더 영업 없음.
- **계산기 `scripts/pw.py`**(직접 확인): *"Python 3.8+, no dependencies."* 명령은 `bench`·`funnel`·`compare`·`did`·`size`·`price`·`unit`·`worth`·`log`. 카테고리는 Education·Entertainment·Graphics & Design·Health & Fitness·Lifestyle·Photo & Video·Productivity·Utilities, 지역은 US·Europe·APAC·LATAM·MEA·All. 가격은 USD 기준(`--fx`로 환율 지정).
- **README 예시**(저장소 주장): 주간 가격을 $6.99→$8.99로 올렸더니 4,000명 중 320명 구매 → 4,100명 중 290명 구매. 전환율은 8.0%→7.1%로 내렸지만 15% 스토어 수수료를 뺀 **사용자당 순매출은 $0.48→$0.54(+13.7%)**라 **HOLD** — 양쪽 다 약 12,000명이 될 때까지 유지하고 넷 순매출 기준으로 결정.
- **데이터 출처·한계**(README·NOTICE 직접 확인): 벤치마크는 Adapty의 **"State of Paywalls 2026"**(MIT 표기로 `data/benchmarks.json`에 포함), **App Store 전용**, 전환율은 국가가 아니라 지역 단위. App Review 규칙은 **2026-12-23 확인**. *"This project is independent and not endorsed by Adapty."*
- **설정 로컬 저장**: `~/.paywall-expert/rules.md`(한 줄에 `- `로 시작하는 상시 규칙 — "미국에서 $4.99 아래로는 안 내린다" 등, 일반 조언을 덮어씀)와 결정 기록이 사용자 컴퓨터에 남고 업데이트가 건드리지 않는다.

### 4-2 규모·상태 (직접 확인)

| 항목 | 값 |
|---|---|
| 스타 / 포크 / 워처 | **1,075** / 66 / 1 |
| 열린 이슈 | 0 |
| 라이선스 | **MIT** (벤치마크 데이터는 NOTICE.md에 Adapty Tech Inc. MIT 고지) |
| 기여자 수 | **1명** (`ABurakk`, 커밋 2개) |
| 주 언어 / 저장소 크기 | Python(19,843 B) (`languages` API 기준) · `size` 35 KB — 약 **35 KB** · 기본 브랜치 `main` |
| 저장소 생성 | **2026-12-24 01:17 UTC** (= 12-24 10:17 KST) — 확인 시각까지 약 **22시간** |
| 최근 커밋 / 최근 푸시 | **2026-12-24 20:35 UTC** `403a53c` "Point install commands and links to adaptyteam/paywall-expert" / 2026-12-24 20:35 UTC |
| 커밋 (전체 2건) | 12-24 15:10 `65ffc71` "Adapty Paywall Expert: paywall and pricing decisions for subscription apps" · 12-24 20:35 `403a53c` 설치 명령·링크를 adaptyteam으로 |
| 릴리스 / 태그 | 없음 (0) |
| 파일 | `SKILL.md`(9,649 B) · `scripts/pw.py`(19,843 B) · `data/benchmarks.json`(27,746 B) · `references/{audit,decisions,numbers,app-review}.md` · `.claude-plugin/{marketplace,plugin}.json` · `LICENSE` · `NOTICE.md` |
| 오늘 트렌딩 | 일간 목록에는 없음 (생성 12-24 01:17 UTC) |

- **X 반응(제3자, 12-24)**: 10:51·11:05 UTC @grok — 원래 저장소 `ABurakk/paywall-expert`(당시 스타 61)를 확인해 소개(*"MIT, 문서·스크립트 있음, 결제 없음"*). 17:30 UTC @loAo319528(중국어) — README 예시(전환율 8.0%→7.1%, 사용자당 순매출 +13.7%, 1.2만 명까지 HOLD)와 8개 명령 소개. 22:40 UTC @elvismei627 — *"adaptyteam/paywall-expert just crossed 1,000 GitHub stars on launch day (MIT), and thank god somebody finally stopped LLMs from eyeballing paywall A/B math."* **스타·커밋·파일은 저장소 값만 적었다.**

### 4-3 설치와 첫 사용

```bash
# 1) Claude Code — 플러그인
#    /plugin marketplace add adaptyteam/paywall-expert
#    /plugin install paywall-expert@paywall-expert
#    → 새 세션을 연 뒤 /paywall-expert:paywall-expert ...

# 2) 일반 스킬로 (짧은 /paywall-expert 명령)
git clone https://github.com/adaptyteam/paywall-expert ~/.claude/skills/paywall-expert

# 3) Codex·Cursor 등
npx skills add adaptyteam/paywall-expert

# 4) 계산기 직접 확인 (Python 3.8+, 패키지 없음)
python3 ~/.claude/skills/paywall-expert/scripts/pw.py --help
python3 scripts/pw.py price --old 6.99 --new 8.99 --cr 8 --users 12000
```

- 예시 질문: `/paywall-expert test old: 4,000 users, 320 buyers at $6.99 new: 4,100 users, 290 buyers at $8.99` · `/paywall-expert audit` + 스크린샷 · `/paywall-expert price old 6.99 new 8.99` · *"My CPI is $0.40 and 8% buy. Can I afford more ads?"* (명령 없이 평문 질문도 됨). 답은 사용자가 쓴 언어로 온다.

### 4-4 왜 쓸 만한가

- **LLM이 눈대중으로 "전환율이 떨어졌으니 가격을 되돌려라" 하던 것을 막는다.** SKILL.md가 *"답의 모든 숫자는 사람의 메시지·스크립트 출력·저장소 파일 중 하나에서만 온다. 기억 속 '보통' 수치, 머리로 계산한 표본 크기·금액은 지운다"*고 못 박고, 실제 계산(브레이크이븐·표본 크기·유의성·신뢰구간)은 `scripts/pw.py`가 한다. 판정 규칙도 코드처럼 적혀 있다 — **사용자당 순매출**, **구매자 25명 미만은 HOLD**, **하루치로 가격 변경 금지**, **전후 비교는 약하다**.
- **1인 개발자가 앱을 팔 때 가장 자주 틀리는 지점(전환율만 보고 가격 인하·인상)을 직접 겨냥한다.** "주간 $6.99→$8.99에서 구매자는 줄었지만 순매출은 늘었다"는 예시가 그대로 재현 가능한 계산이다.
- **벤치마크가 출처와 한계를 함께 말한다.** Adapty 보고서(App Store 전용·지역 단위)를 MIT 고지로 넣고, *"국가별 전환율 데이터는 없다"*, *"한 요금제만 팔면 view_paid 해석이 다르다"* 같은 해석 주의를 SKILL.md에 적어 두었다.
- **지침·기록·업데이트가 분리되어 있다.** `~/.paywall-expert/rules.md`와 결정 로그는 로컬에 남아 저장소 업데이트가 덮지 않는다. 그리고 **실제 페이월·가격·설정을 묻지 않고 바꾸지 않는다**(규칙: 읽기만, 요청 없이는 변경 안 함).
- **이전 글과의 차이**: 11-26 `app-store-compliance` 스킬(심사 거절 패턴 124개 점검)과 12-01 `Claude Security` 등은 출시·보안 자리였다. paywall-expert는 **출시 뒤 가격·페이월 의사결정**이라는 돈 자리다. README의 `apple` 명령이 App Review 거절 위험을 보긴 하지만 11-26 스킬과 달리 **가격·전환율·수익 계산이 본체**다.

### 4-5 주의점

- **갓 나온 프로젝트다.** 생성 12-24 01:17 UTC, 커밋 2개, 기여자 1명, 릴리스·태그 없음, 열린 이슈 0. 22시간 만에 스타 1,075가 붙었지만 아직 실사용 피드백이 쌓이지 않았다. 버전을 고정하고 `SKILL.md`·`scripts/pw.py`를 읽고 쓴다.
- **벤치마크는 App Store 전용·지역 단위**다. Google Play·한국·일본 같은 국가별 전환율은 이 데이터로 말할 수 없고, README도 *"국가 데이터는 없다 — APAC으로 표시한다"*고 적는다. 가격은 USD 기준.
- **계산기는 입력이 틀리면 결과도 틀린다.** `pw.py`는 사용자가 준 사용자 수·구매자 수·가격·환율로 계산한다 — 광고·계절·트래픽 출처 변화 같은 교란은 SKILL.md가 "되묻기"로만 다룬다.
- **저장소가 ABurakk 개인 저장소에서 adaptyteam으로 옮겨졌다**(12-24 20:35 UTC 커밋). X의 Grok 계정은 이전 `ABurakk/paywall-expert`(당시 61★)를 확인하고 소개했다. 설치는 지금 주소(`adaptyteam/paywall-expert`)로.
- **Adapty의 벤치마크 데이터가 MIT 표기로 포함**되어 있고, README에는 *"independent and not endorsed by Adapty"*라고 적혀 있지만, 만든 사람이 Adapty DevRel이라는 점은 알고 읽는다.
- **`npx skills add` 경로는 12-22 글의 skills.sh 경고를 그대로 적용**한다 — 공식 저장소에서 git clone / 플러그인 마켓플레이스로 받고 파일을 먼저 읽는다.
- **결정을 맡기지 말고 근거를 확인한다.** 이 스킬은 "SHIP/HOLD"를 말해 주지만, 판정의 입력은 사용자의 실제 앱 수치여야 한다. 예시 숫자를 그대로 넣어 연습해 본 뒤 실제 수치를 넣는다.

---

## 5. 고르는 법

| 하고 싶은 것 | 고를 것 | 첫 행동 |
|---|---|---|
| 서드파티 로컬 MCP 서버를 `~/.ssh`·외부 도메인에서 떼어 놓고 싶다 | **sandbox-runtime — `.mcp.json`에 `srt` 한 겹** | `npm i -g @anthropic-ai/sandbox-runtime` → `srt-settings.json`에 denyRead·allowedDomains → `.mcp.json`의 command를 `srt`로 |
| 에이전트가 돌리는 셸 명령·스크립트를 파일·네트워크 제한 안에서 실행하고 싶다 | **sandbox-runtime — `srt "명령"`** | 설정 없이 먼저 `srt curl example.com`으로 차단 확인 → 허용 도메인·쓰기 경로를 채움 |
| 위험한 앱·경로를 가리며 브라우저·Electron 같은 중첩 샌드박스 앱을 돌리고 싶다 | **sandbox-runtime — `allowNestedUserNamespaces` 또는 컨테이너/VM** | Linux에서 Chromium·rootless podman은 기본으론 `EPERM` — 필요할 때만 옵션 허용 |
| 새 도구·MCP 서버를 먼저 감사·정책으로 막고 싶다 | sandbox-runtime이 아니라 12-06 `agent-scan`·12-22 `agent-governance-toolkit` | (기존 글 참고) |
| 웹 UI·랜딩을 AI 티 안 나게 다시 짓고 싶다 | **demolab — `gemini-frontend-design`** | `/plugin marketplace add google-gemini/demolab` → 설계 지침을 읽히고 첫 화면부터 다시 |
| 스크롤에 따라 레이어가 깊이감 있게 움직이는 2.5D 사이트를 만들고 싶다 | **demolab — `nano-banana-parallax`** | Node 22+ → `cd scripts && npm install && npx playwright install chromium` → `GEMINI_API_KEY` 설정 |
| 필름(영상)을 스크럽해 '걸어 들어가는' 사이트를 만들고 싶다 | 12-24 `walk-in-skill`(demolab 아님) | (12-24 글 참고) |
| 리서치 보고서에 차트·기술 절개도·지도를 붙이고 싶다 | **demolab — `deep-research` + `research-visuals`** | 두 스킬을 같이 설치 → 키가 없으면 HTML/SVG 코드 경로로 |
| 구독 앱의 가격 인상·A/B 테스트 결과를 판정하고 싶다 | **paywall-expert — `/paywall-expert test`** | 사용자 수·구매자 수·가격을 주고 SHIP/HOLD/ROLL BACK 확인 |
| 페이월 스크린샷을 점수·교체 문구로 리뷰하고 싶다 | **paywall-expert — `/paywall-expert audit`** | 스크린샷을 붙이고 실행 |
| App Store 심사 거절 위험만 보고 싶다 | **paywall-expert — `/paywall-expert apple`** 또는 11-26 `app-store-compliance` | 스킬 설치 후 스크린샷·코드 전달 |
| 페이월·가격·수익을 아예 다루지 않는다 | 멈춤 | paywall-expert는 이 자리에만 쓴다 |
| 무거운 컨테이너/VM 격리가 필요하다 | 멈춤 | sandbox-runtime은 컨테이너 대체가 아니다 — 컨테이너·VM과 함께 본다 |

- **진행 난이도 순**: `srt` 설정 없이 기본값으로 한 번 막아 보기 → demolab `gemini-frontend-design`(텍스트 지침만) → paywall-expert README 예시 → demolab `nano-banana-parallax`(Playwright·API 키) → `srt`를 `.mcp.json`에 붙이기.
- **"오늘 바로 값어치가 나오는 것"은 paywall-expert와 srt**다. paywall-expert는 예시 숫자만 넣어도 판정이 나오고, srt는 `curl` 한 줄로 차단을 확인한다. demolab은 `gemini-frontend-design`·`deep-research`가 공짜 지침이고, 2.5D 패럴랙스는 API 키·Playwright 설치가 필요하다.
- **같이 쓰는 그림**: `srt`로 로컬 MCP 서버를 가두고(기본 읽기 허용·네트워크 차단, `.mcp.json`에 `srt`), 그 에이전트에 demolab 스킬을 붙여 웹·리서치 결과물의 품질을 올리고, 출시한 앱의 가격·페이월은 paywall-expert의 계산기로 판정한다. 셋 다 "에이전트에게 맡기는 범위"를 좁히거나 결과를 재는 쪽이다.

---

## 6. 오늘 함께 떠 있었지만 뺀 것

- **pydantic/monty** — **MIT**, **스타 9,844**·포크 582·열린 이슈 319, Rust(주 언어)·`size` 32,443 KB, 저장소 생성 2023-05-28(이름 예약), **첫 릴리스 v0.0.1 2026-01-27**, 릴리스 **44개**, 최신 안정 **v1.7.0(2026-11-24 14:37 UTC)**·**v1.8.0-beta.4(12-18 10:44 UTC)**, **12-24 22:37 UTC 푸시**(`96f3a8e` "Translate universal newlines in Path.read_text (#1747)"), 기여자 `samuelcolvin` 542커밋·`davidhewitt` 233커밋 외. README: *"A secure Python sandbox, written in Rust, for code written by AI."* — **실행 중인 풀에서 샌드박스 하나를 꺼내는 데 1ms 미만**(README는 클라우드 샌드박스 서비스 약 1500ms와 비교; hosted "Agent Sandboxes"는 네트워크로 약 20ms), **안에 파일 시스템·환경 변수·네트워크가 없고** 호스트 함수·마운트로만 바깥과 닿는다. `uv add pydantic-monty`(PyPI 1.7.0·Python ≥3.11·45개 배포판) / `npm install @pydantic/monty`(1.7.0) / `cargo add monty`. Pydantic AI의 **Code Mode**에 쓰인다. **오늘 Rust 트렌딩 2위 +124**, X에서 12-23~24 여러 언어로 소개 글(속도 비교: Monty 0.8ms vs Docker 195ms 등은 제3자 게시물 수치). **뺀 이유**: 샌드박스라는 자리가 2절 `sandbox-runtime`과 겹친다(OS 프로세스 격리 vs 파이썬 인터프리터 샌드박스로 층은 다르지만 '실행을 가둔다'는 같은 주제). **에이전트가 쓴 파이썬 코드를 앱 안에서 돌려야 한다면 단독으로 볼 만하다** — 다만 Python 3.15 부분 집합(문서 `limitations`)이고 1.8은 베타다.
- **yetone/alma** — **MIT**, **스타 827**·포크 150·열린 이슈 6, Go(주 언어, 51.5 MB)+TypeScript+Swift+Kotlin, `size` 405,013 KB(약 395 MB), **2026-12-24 12:09 UTC 생성**(확인 시각까지 약 11시간), 12-24 23:29 UTC 푸시, 태그 `v0.4.3039` 등·GitHub 릴리스 0, 기여자 `yetone` 14,625커밋(12-18 글에서 다룬 `magpie`의 작성자). *"AI agent harness and the GUI client for herdr on macOS, Windows, Linux, iPhone and Android"* — Claude Code·Codex·pi 에이전트를 채팅으로 보여 주고, 어느 에이전트가 나를 기다리는지 알려 주며, 책상·폰에서 답하게 한다. 자체 에이전트·모델 제공자·스킬·MCP·내장 브라우저·로컬 메모리도 있다. **뺀 이유**: 생긴 지 11시간이고 릴리스·바이너리 설치 안내가 아직 없으며(README는 소스 빌드), 12-09 **Orca**(worktree별 에이전트 병렬·폰 승인)와 12-06 **cmux·Herdr** 글과 자리가 겹친다. Herdr를 쓰고 있으니 다음에 단독으로 확인할 후보.
- **multica-ai/multica** — Go(주 언어, 48.2 MB)+TypeScript, **스타 61,661**·포크 8,103·열린 이슈 2,468, `size` 536,984 KB(약 524 MB), 2026-01-13 생성, **v0.17.3(12-24 09:59 UTC)**·릴리스 37자산, 최근 커밋 12-24 20:52 UTC, 오늘 Go 트렌딩 3위 +152. *"The team workspace for your coding agents"* — Antigravity·Claude Code·Codex 등을 한 보드에 연결해 이슈를 할당하고 백그라운드 반복 작업을 돌리며 diff를 함께 리뷰. 셀프 호스팅 가능. **라이선스는 GitHub 분류 `NOASSERTION`** — `LICENSE`는 *"Apache-2.0 + 추가 조건"*(Part I 조건 + Part II Apache 본문, "Multica License"). **뺀 이유**: 신규(48시간 창)가 아니고 1월 생성, 라이선스가 표준이 아니며 README 스스로 *"혼자 몇 개 에이전트를 나란히 돌리는 개발자에겐 로컬 worktree 관리자가 더 맞다"*고 적는다. 팀 단위로 에이전트 보드를 운영할 때 볼 만하다.
- **ndragun92/gamedev-craft** — **MIT**, **스타 360**·포크 37·열린 이슈 0, Python, `size` 3,114 KB, 2026-12-17 20:44 UTC 생성, 12-23 20:22 UTC 푸시(최근 커밋 `7a85bc1`), 기여자 1명. *"Practical game development skills and guidelines for AI coding agents"* — 스탠드얼론 Markdown **스킬 20개** + 실제 출시 게임(Lullwood·Kringle)에서 뽑은 **플레이테스트 질문 60개**, 감사(`gamedev-craft-audit`)·수직 슬라이스·이동·전투 가독성·스터터 같은 전문 스킬. X에서 12-23 21:59 UTC(@onchainnotes_) 소개. **뺀 이유**: 생성이 12-17로 이번 48시간 창 밖(8일 전)이고, 게임 스킬 자리는 12-22 `MengTo/Skills`·12-11 `threejs-game-skills`·12-13 `pixelcore`가 최근에 다뤘다. 게임을 직접 만들면 단독으로 볼 만하다.
- **garycaogan/gary-hometown-3d** — **MIT**, **스타 184**·포크 22·열린 이슈 0, Python, `size` 9,107 KB, **2026-12-24 06:06 UTC 생성**(확인 시각까지 약 17시간), 12-24 06:08 UTC 푸시. README 제목 **"江南老家"** — 46초 원테이크(방에서 나와 마당·감나무·부엌을 보고 돌아옴), **모든 프레임이 Blender 5.2 LTS로 렌더한 3D 장면**이고 장면·카메라·소리 전부 Claude Opus 5.6이 쓴 코드(생성 모델 미사용), 오브젝트 5,000여 개, 1380프레임을 **클라우드 GPU 9대로 약 3시간**, 실제 사진 50여 장에 맞춰 빛을 5번 보정, **AI 블라인드 테스트 12장 전부가 AI로 판별됨**. Blender 5.2 LTS·Python 3.10+·약 3 GB 필요. **뺀 이유**: 도구·스킬이 아니라 **프로젝트 기록/출발점**이고 아직 작다. 3D·Blender로 AI 코딩을 쓰는 사람에겐 장면 코드·렌더 파이프라인의 좋은 사례라 6절에 적어 둔다.
- **jazzenchen/agent-hud-open** — **Apache-2.0**, **스타 1,867**·포크 195·열린 이슈 17, Rust, `size` 35,543 KB, 2026-10-22 생성, 12-24 18:18 UTC 푸시, 오늘 Rust 트렌딩 3위 +167. *"A HUD for Claude Code, Codex and 25 more coding agents"* — 남은 할당량·토큰·세션을 한눈에 보고 요청을 답하고 한 번에 점프. **뺀 이유**: 12-09 `Orca`·12-06 터미널 세팅(`cmux`·`Herdr`·`claude-squad`)과 자리가 겹치고, 10월 생성으로 이 창의 신규가 아니다.
- **Vincentwei1021/video-shotcraft** — **Apache-2.0**, **스타 28,849**·포크 2,626·열린 이슈 10, TypeScript, `size` 211,156 KB, 2026-07-19 생성, 12-24 12:43 UTC 푸시, 오늘 TypeScript 17위 +204. *"AI video skill for Claude Code & Codex — cinematic, editable product promos with Remotion: 124 shot recipe cards"* — 실제 페이지를 캡처해 Remotion으로 제품 홍보 영상을 짓고 비트 동기화·사운드·프레임 QA 후 MP4·Motion Workbench·JianYing 드래프트로 낸다(README). **뺀 이유**: 12-19 `cinetic`·12-17 `explainer-video`·12-14 `claude-animated-shorts`·12-10 `ffmpeg-skill`과 영상 스킬 자리가 겹치고 7월 생성.
- **conorbronsdon/avoid-ai-writing** — **MIT**, **스타 7,027**·포크 598·열린 이슈 15, JavaScript, `size` 8,234 KB, 2026-03-06 생성, 12-24 22:41 UTC 푸시, JS 트렌딩 +106. *"Skill that audits and rewrites content to remove AI writing patterns"*. **뺀 이유**: 개발 도구 자리와 다르고 3월 생성으로 신규가 아니다. 글쓰기·콘텐츠 쪽은 따로 볼 만하다.
- **pingdotgg/t3code** — **MIT**, **스타 110,949**·포크 18,347·열린 이슈 2,647, TypeScript, `size` 2,575,980 KB(약 2.4 GB), 2026-02-08 생성, 12-24 23:30 UTC 푸시, 오늘 전체 14위 +1,050, 나이틀리 릴리스(`v0.1.18-nightly.20261224.*`). *"The best way to control Claude Code, Codex and more from any computer or phone"*. **뺀 이유**: 12-06 터미널 세팅 글·12-12 글 트렌딩 목록에서 이미 언급했고 2월 생성.
- **그 밖에 오늘 목록에 있던 것**: **e2e-inc/e2e**(Apache-2.0, 15,370★, TS, 2026-07-22 생성, +50 — 웹·모바일·데스크톱 테스트 프레임워크) · **makecindy/cindy**(Apache-2.0, 11,518★, TS, 2026-07-22 생성, 열린 이슈 3,223, +66) · **open-gsd/gsd-core**(MIT, 12,568★, JS, 2026-05-22 생성, +26 — 스펙 기반 워크플로) · **ZWD11/house-plan-designer**(MIT, 1,316★, HTML, 2026-10-06 생성·11-13 푸시, +28 — 도면 한 장으로 2D/3D 인테리어 설계기) · **aimrdy/dotta-experiments**(MIT, 157★, JS, 12-24 06:10 UTC 생성 — 하이비트 풍 3D 픽셀아트 Claude Code 스킬, 12-24 글에서 제외한 `pixel-worlds`와 같은 작성자) · **farion1231/cc-switch**(Rust +296, 163,784★) · **earendil-works/pi**(+424) · **google/skills**(+265) · **NVIDIA/NOCA**(+1,654). 대부분 기존 글에서 다뤘거나 오래된 프로젝트·비개발 주제라 뺐다.
- **오늘 트렌딩 상단의 이미 다룬 것들(12-25 08:25 KST 기준)**: nextlevelbuilder/ui-ux-pro-max-skill(169,950★ +1,267, 12-01 글) · google/skills(27,419★ +265, 12-18 글) · NVIDIA/NOCA(12,244★ +1,654, 12-22 글) · earendil-works/pi(129,377★ +424, 12-23 글) · stablyai/orca(210,686★ +3,015, 12-09 글) · kalil0321/reverse-api-engineer(9,930★ +1,391, 12-21 글) · alibaba/open-code-review(60,831★ +440, 12-23 글) · fastrepl/anarlog(14,144★ +378, 12-19 글) · Thysrael/Horizon(16,901★ +360, 12-16 글) · anthropics/skills(211,856★ +417, 기존 아카이브 언급) · affaan-m/ECC(328,100★ +494, 12-21 글) · addyosmani/agent-skills(126,619★ +202, 기존 아카이브 언급) · MengTo/Skills(13,890★ +423, 12-22 글) · Jakubantalik/transitions.dev(7,956★ +245, 12-22 6절) · cathrynlavery/diagram-design(83,922★ +145, 기존 아카이브) · pbakaus/impeccable(130,592★ +456, 기존 아카이브) · l0ng-ai/openidea(17,008★ +310, 12-23 6절) · awslabs/aidlc-workflows(7,313★ +447, 12-19 6절) · ZSeven-W/op-studio(8,003★ +91, 12-23 6절) · ruvnet/RuView(110,370★ +381, 12-23 6절) · storytold/effectcraft(10,160★ +29, 12-23 6절) · dmtrKovalenko/fframes(7,732★ +152, 12-07 글) · RuoJi6/ARTEX(4,323★ +40, 12-13 글) · google-gemini/gemini-skills(8,052★, 12-18 글) · f/prompts.chat(181,082★ +146) · hacksider/Deep-Live-Cam(101,873★ +447, 딥페이크) · BerriAI/litellm(65,771★ +80) · ollama/ollama(191,294★ +145) · gitleaks/gitleaks(32,105★ +42) · pola-rs/polars(40,894★ +29) · twbs/bootstrap(175,658★ +148) · microsoft/playwright(103,353★ +119) · n8n-io/n8n(215,418★ +341) · onlook-dev/onlook(28,646★ +85) · docling-project/docling(72,407★ +47) · mitmproxy/mitmproxy(48,026★ +130) · x119/OpenIHU(225★ +37, 볼보 제어 소형) · Renhuai123/ziwei-doushu(21,780★ +95, 비개발) · melgarafael/DeskcommCRM(5,815★ +14) · ulsklyc/yuvomi(2,708★ +25) · bohr109/cs329z-learning-notes(887★ +25) · laoma528/awesome-zhuiju-free(19,261★ +98) · RxinnotRstar/Rxinns-video-museum(4,051★ +1,735) · elvisc06/antigravity-context-viewer(3,798★ +239) · Minglink/dsh-infinite-gen-5(5,343★ +37) · CarterPerez-dev/Cybersecurity-Projects(10,384★ +88) · strelov1/freehire(4,154★ +32) · agent-substrate/substrate(9,313★ +57) · gastownhall/beads(29,837★ +25) · nautechsystems/nautilus_trader(32,768★ +68) · opengeos/RustGIS(3,636★ +81) · mozilla/sccache(8,184★ +10) · daijro/honeydew(293★ +7) · RamazanKara/nightjar(475★ +28) · home-assistant/home-assistant.io(10,459★ +9) · Unstructured-IO/unstructured(16,025★ +4) · ToolJet/ToolJet(41,406★ +5) · google/fonts(20,961★ +5) · OCA/sale-workflow(431★ +0) · Moh4696/300-free-resource-websites(2,930★ +319) · QuantumNous/new-api(54,162★ +76) · ethereum/go-ethereum(51,516★ +8) · grpc-ecosystem/grpc-gateway(20,029★ +3) · semaphoreui/semaphore(14,632★ +16) · fleetdm/fleet(7,433★ +8) · binwiederhier/ntfy(36,309★ +22) · XTLS/Xray-core(43,679★ +28) · siderolabs/talos(11,775★ +9) · projectdiscovery/nuclei-templates(13,609★ +8) · anthropics/claude-code(160,341★ +124) · Effect-TS/effect(18,039★ +17) · better-auth/better-auth(31,206★ +18) · karakeep-app/karakeep(31,466★ +69) · kortix-ai/CompanyOS(20,965★ +10) · e2e-inc/e2e(15,370★ +50) · makecindy/cindy(11,518★ +66) · open-gsd/gsd-core(12,568★ +26) · wanshuiyin/Auto-claude-code-research-in-sleep(21,296★ +43) · confident-ai/deepeval(20,466★ +18) · sgl-project/sglang-omni(2,421★ +37) · OpenBMB/VoxCPM(44,613★ +104) · Shubhamsaboo/awesome-llm-apps(149,276★ +171) · HKUDS/Vibe-Trading(43,413★ +485) · sngyai/Sequoia-X(9,535★ +35). 위 목록은 오늘 일간 페이지에서 읽은 값이고, 기존 글에서 이미 다뤘거나 표준·오래된 도구·비개발 주제라 따로 다루지 않았다.

---

## 7. 참고 링크

- anthropics/sandbox-runtime: https://github.com/anthropics/sandbox-runtime · npm https://www.npmjs.com/package/@anthropic-ai/sandbox-runtime · 릴리스 https://github.com/anthropics/sandbox-runtime/releases/tag/v0.0.84 · `README.md`(174 KB) · `LICENSE`(Apache-2.0)
- sandbox-runtime X(제3자): @maklijmafaka(https://x.com/maklijmafaka/status/2136101752529191092) · @xxxdemo9(https://x.com/xxxdemo9/status/2136109683056279734) · @musen9527(https://x.com/musen9527/status/2136196597113614432)·(https://x.com/musen9527/status/2136205693267107845) · @yaro360(https://x.com/yaro360/status/2136235746876903675) · @GitHubGPT(https://x.com/GitHubGPT/status/2136241103766749621)
- google-gemini/demolab: https://github.com/google-gemini/demolab · `README.md` · `LICENSE`(Apache-2.0) · `skills/deep-research/SKILL.md` · `skills/gemini-frontend-design/SKILL.md` · `skills/nano-banana-parallax/SKILL.md`·`references/prompt-recipes.md`·`scripts/{layer_pipeline.mjs,qa_capture.mjs,package.json}` · `skills/research-visuals/SKILL.md`·`references/nano-banana-3.md`·`scripts/nb3.py` · `.claude-plugin/marketplace.json`
- demolab X(제3자): @mikenevermiss(https://x.com/mikenevermiss/status/2136139654810226922) · @RealMarvelX(https://x.com/RealMarvelX/status/2136141169037836738) · @lunkertw(https://x.com/lunkertw/status/2136144124109848710) · @spboyer(https://x.com/spboyer/status/2136190828070445143) · @yaro360(https://x.com/yaro360/status/2136235745903788529) · @kotteri_ai(https://x.com/kotteri_ai/status/2136240655542505957)
- adaptyteam/paywall-expert: https://github.com/adaptyteam/paywall-expert · `README.md` · `SKILL.md` · `scripts/pw.py` · `data/benchmarks.json` · `references/{audit,decisions,numbers,app-review}.md` · `NOTICE.md` · `LICENSE`(MIT) · Adapty 보고서 https://adapty.io/state-of-paywalls/
- paywall-expert X(제3자): @grok(https://x.com/grok/status/2136052122848276481)·(https://x.com/grok/status/2136055674329079987) · @loAo319528(https://x.com/loAo319528/status/2136152424880456036) · @elvismei627(https://x.com/elvismei627/status/2136230587346153848)
- 6절 참고: pydantic/monty https://github.com/pydantic/monty (PyPI https://pypi.org/project/pydantic-monty/ · npm https://www.npmjs.com/package/@pydantic/monty) · yetone/alma https://github.com/yetone/alma · multica-ai/multica https://github.com/multica-ai/multica · ndragun92/gamedev-craft https://github.com/ndragun92/gamedev-craft · garycaogan/gary-hometown-3d https://github.com/garycaogan/gary-hometown-3d · jazzenchen/agent-hud-open https://github.com/jazzenchen/agent-hud-open · Vincentwei1021/video-shotcraft https://github.com/Vincentwei1021/video-shotcraft · conorbronsdon/avoid-ai-writing https://github.com/conorbronsdon/avoid-ai-writing · pingdotgg/t3code https://github.com/pingdotgg/t3code · e2e-inc/e2e https://github.com/e2e-inc/e2e · makecindy/cindy https://github.com/makecindy/cindy · open-gsd/gsd-core https://github.com/open-gsd/gsd-core · ZWD11/house-plan-designer https://github.com/ZWD11/house-plan-designer · aimrdy/dotta-experiments https://github.com/aimrdy/dotta-experiments
- monty X(제3자): @ohyeahx1(https://x.com/ohyeahx1/status/2136078294776991932) · @FelipeBossolani(https://x.com/FelipeBossolani/status/2135685598048653791) · @theairelay(https://x.com/theairelay/status/2136227126584164840) · @GitHubGPT(https://x.com/GitHubGPT/status/2136241126713778520)
- 같은 주제의 지난 글: 12-24 freefall·zerolang·walk-in-skill · 12-23 open-code-review·ego-lite·Pi · 12-22 MengTo/Skills·NOCA·agent-governance-toolkit · 12-21 ECC·jcode·reverse-api-engineer · 12-20 caveman·Pascal Editor·Mimik · 12-19 cinetic·cloudroom·anarlog · 12-18 gemini-skills·magpie·Humanoit · 12-17 claude-code-best-practice·explainer-video·Physika · 12-16 Skill Seekers·Decepticon·Horizon · 12-15 TokenEconomizer·blender-skills·youtube-agent-skill · 12-14 claude-animated-shorts·wigolo·llmfit · 12-13 Concat·ARTEX·pixelcore · 12-12 Ponytail·Cloudflare security-audit·GenOffice · 12-11 tear·Hindsight·threejs-game-skills · 12-10 Context Mode·awesome-design-md·ffmpeg-skill · 12-09 Orca·oMLX·last30days · 12-08 AutoClip·Chrome DevTools MCP·Archify · 12-07 fframes·Forma·OpenUI · 12-06 Claude Code·Codex 인기 스킬·플러그인 · 12-05 사내 코드·메신저 온보딩 29선 · 12-01 Leonxlnx/taste-skill·UI UX Pro Max
