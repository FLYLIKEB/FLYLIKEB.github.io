---
image: "https://flylikeb.github.io/archive/assets/covers/agent-workflows.webp"
title: "동시성 버그를 심어 확인하고 · 저장소마다 기억을 붙이고 · 브라우저 게임을 10개 스킬로 짓는 세 가지 — tear · Hindsight · threejs-game-skills (2026-12-11)"
archive_category: agent-workflows
date: 2026-12-11
summary: "OpenCode를 올려 둔 Anomaly 조직이 2026-12-10 공개한 결정론적 시뮬레이션·모델 기반 테스트 도구 tear(MIT, 스타 675·v0.3.1, 에이전트 스킬 내장), git 히스토리와 지난 세션에서 저장소별 기억을 만들어 코딩 에이전트 시작 시 주입하는 Hindsight(MIT, 스타 6.96만·오늘 +2,236·v1.3.2), Three.js 게임을 기획·그래픽·VFX·UI·에셋·QA까지 10개 스킬로 나눈 threejs-game-skills(MIT, 스타 3,633) — 2026-12-11 08:2x KST에 저장소·라이선스·스타·최근 커밋·설치 명령·주의점을 직접 확인했다."
tags: ["tear", "anomalyco", "Anomaly", "OpenCode", "결정론적 테스트", "동시성", "경쟁 조건", "property-based testing", "model-based testing", "MySQL", "Claude Code", "Codex", "에이전트 스킬", "Hindsight", "에이전트 기억", "메모리 뱅크", "MCP", "LongMemEval", "threejs-game-skills", "Three.js", "게임 개발", "Tripo", "ElevenLabs", "1인 개발"]
---

# 동시성 버그를 심어 확인하고 · 저장소마다 기억을 붙이고 · 브라우저 게임을 10개 스킬로 짓는 세 가지 — tear · Hindsight · threejs-game-skills (2026-12-11)

- **무엇을 정리했나**: 2026-12-09~12-11 사이 X와 GitHub에서 새로 올라온 것 중, (1) **코드가 틀렸다는 걸 증명하는 쪽**(tear), (2) **에이전트가 지난번 결정을 잊지 않게 하는 쪽**(Hindsight), (3) **브라우저 게임을 끝까지 만들어 검사하는 쪽**(threejs-game-skills) — 서로 자리가 겹치지 않는 세 방향에서 골랐다.
- **확인 시각**: 2026-12-11 08:20~08:45 (KST). 아래 스타·포크·이슈·라이선스·생성일·최근 푸시·릴리스·npm·PyPI 값은 모두 이 시각 `gh api`·npm 레지스트리·PyPI JSON으로 직접 읽은 값이고, 트렌딩 수치는 같은 시각 `github.com/trending`의 오늘·이번 주 목록에서 읽었다.
- **표기**: **저장소 주장**은 README·문서에 적힌 값, **제3자**는 다른 사람이 남긴 게시물·댓글, **직접 확인**은 이 글에서 API·레지스트리·저장소 파일로 확인한 값이다. 셋을 섞지 않았다.
- **중복 제외**: 이번 주 X에서 다시 크게 회자된 **Unslop**(`heydamir/unslop`)은 2026-12-04 글에서 설치 명령과 라이선스까지 단독 섹션으로 정리했으므로 뺐다. 12-09의 oMLX와 성격이 겹치는 로컬 추론 엔진(`magnitude`·`Strata`·`basalt`)도, 11-29·12-07에 정리한 기억 설계 글과 주제가 겹치는 설계 문서류도 이번 글에서는 제외했다.
- **성격**: 순위나 통계가 아니다. 48시간 안에 X·GitHub에서 확인된 것 중 성격이 겹치지 않는 셋을 골라, "무엇을 대체하고, 어떻게 깔고, 어디서 깨지는지"만 적었다.

---

## 1. 한 줄 결론

- 셋은 서로 다른 자리에 놓인다. **tear는 코드를 의심하는 자리**(실행 순서를 도구가 정하고 실패를 최소 케이스로 줄임), **Hindsight는 기억을 맡는 자리**(저장소별 뱅크에 git 히스토리·지난 세션을 넣고 시작할 때 주입), **threejs-game-skills는 결과물을 만드는 자리**(Three.js 게임 10개 스킬 + 검증 스크립트)다.
- **셋 다 MIT**다. CC BY 4.0이었던 12-04의 Unslop과 달리 출처 표기 의무가 없고, 회사 코드에 붙여도 라이선스 검토 부담이 적다.
- **값을 치르는 자리**가 다르다. tear는 **내 CPU 시간과 OS 권한**(앱을 실제로 띄워 샌드박스에서 돌림), Hindsight는 **LLM 토큰**(기억을 넣고 꺼낼 때마다 모델을 부름)과 **Postgres 운영**, threejs-game-skills는 **선택한 유료 API 크레딧**(Tripo·Gemini·ElevenLabs, 안 쓰면 절차적 에셋으로 대체)이다.
- **"이번 주 신상"의 근거가 각각 다르다.** tear는 **공개된 지 하루**다(저장소 생성 2026-12-10 17:27 UTC, 6시간 만에 675★). Hindsight는 **오늘 GitHub 트렌딩 6위권**(+2,236)이고 12-10에 v1.3.2를 냈다. threejs-game-skills는 작성자가 12-09·12-10에 업데이트와 데모를 올린 쪽으로, **GitHub 트렌딩 목록에는 없었다**.
- **셋 중 "지금 바로 켜 볼 수 있는 것"은 Hindsight**다. `npx` 한 줄이면 설치가 끝나고, 이미 쓰는 Claude Pro·ChatGPT 구독을 API 키 없이 그대로 쓸 수 있다. tear는 Node와(모델 테스트는) Bun이 필요하고, threejs-game-skills는 스킬 10개를 전역에 깔기 때문에 기존 스킬과 겹치는지부터 봐야 한다.
- **겹치지 않는 선**: 12-07의 "AI가 지난 대화를 전부 기억하게 만드는 법"(업무일지 + AGENTS.md)은 **파일로 직접 쌓는 방식**이고, Hindsight는 **서버가 추출·색인·주입하는 방식**이다. 같은 문제를 반대편에서 푼다. tear는 12-08의 Chrome DevTools MCP(브라우저를 진짜로 열어 확인)와 자리가 다르다 — 그쪽은 **화면이 어떻게 보이는지**, 이쪽은 **동시에 들어온 요청이 어떻게 꼬이는지**를 본다.

| | tear | Hindsight | threejs-game-skills |
|---|---|---|---|
| 하는 일 | 실행 순서를 정해 동시성·상태·프로토콜 버그를 재현 | 저장소별 기억을 만들어 코딩 에이전트에 주입 | Three.js 게임 제작·검증 스킬 10종 |
| 형태 | CLI + 라이브러리 + 에이전트 스킬 | 서버(Docker·pip·Helm) + 클라이언트 + MCP | 에이전트 스킬 팩(Codex·Claude Code·Antigravity) |
| 스타 (12-11 08:2x) | 675 | 69,626 | 3,633 |
| 라이선스 | MIT | MIT | MIT |
| 저장소 생성 | 2026-12-10 | 2025-10-30 | 2026-06-14 |
| 최근 푸시 (UTC) | 2026-12-10 23:13 | 2026-12-10 22:44 | 2026-12-10 05:26 |
| 최신 릴리스 | `v0.3.1` (12-10) | `v1.3.2` (12-10) | 없음(태그·릴리스 0) |
| 오늘 트렌딩 | 목록에 없음(공개 첫날 675★) | **+2,236** | 목록에 없음 |
| 요구 사항 | Node 18+, (모델 테스트) Bun | Python 3.11+ / Docker, Postgres, LLM | 에이전트 1종 + `npx`(또는 install.sh) |
| 한 줄 위험 | 공개 첫날 — API가 바뀐다 | 기억 추출에 토큰이 들고, 코드가 LLM으로 간다 | 유료 키 없으면 절차적 에셋, 전역 스킬 충돌 |

> 참고: 2026-12-11 08:2x KST에 읽은 GitHub **오늘** 트렌딩에 Hindsight가 6번째로(`+2,236`), 이번 주 목록에는 openui·magnitude·orca·awesome-design-md가 올라 있었다. tear와 threejs-game-skills는 그 두 목록에 없었다.

---

## 2. tear — "재현이 안 되던 버그를, 재현되는 테스트로"

**저장소**: https://github.com/anomalyco/tear · **npm**: `@anomaly/tear`

### 2-1 무엇인가

- **실제 앱을 띄워 놓고, 그 위에서 일어날 수 있는 행동 순서를 도구가 정하게 만드는 테스트 도구**다. README의 표현은 이렇다 — 사용자나 클라이언트가 할 수 있는 행동을 적어 두면, tear가 그 행동들을 **수천 가지 순서**로 실제 코드에 던지고 매 단계마다 불변식(invariant)을 확인한다. LLM·결제 API 같은 바깥 서비스만 도구가 대신 세워 두고, 나머지는 목(mock) 없이 진짜 코드로 돈다.
- 핵심은 **동시성**이다. 액션을 동시에 실행하고 async 태스크의 순서를 도구가 고를 수 있어서, `check-then-act`, 잃어버린 갱신(lost update), 중복 클레임(double claim) 같은 경쟁 조건이 **운영이 아니라 테스트에서** 튀어나온다.
- 두 번째는 **시스템 단위 실행**이다. 클라이언트와 서버, 브라우저와 백엔드, Cloudflare Workers와 Durable Objects를 한 번에 띄우고 **네트워크·시계·스케줄러 자리를 tear가 차지**한다. 진짜 MySQL 서버를 상대로는 **문장 순서를 choice point로** 바꿔 가며 트랜잭션을 잘못 쓴 곳을 찾는다.
- 실패하면 두 가지를 준다. **축소(shrinking)** — 가장 작은 입력이나 가장 짧은 단계열까지 줄여 준다. **재현 토큰** — `tpbt1_…` 형태의 토큰을 다시 넣으면 어느 기계에서든 같은 실패가 다시 난다. `tear view`로 실행을 녹화해 한 단계씩 볼 수도 있다.
- **어느 조직인가**: `anomalyco`는 Anomaly(anoma.ly)이고, 같은 조직에 **opencode**(스타 232,316)·opentui(14,055)·hex(10,260)가 있다(직접 확인). 즉 OpenCode를 올려 둔 팀이 공개한 도구다.

### 2-2 규모·상태 (직접 확인)

| 항목 | 값 |
|---|---|
| 스타 / 포크 | 675 / 13 |
| 라이선스 | **MIT** |
| 주 언어 | TypeScript |
| 저장소 생성 | 2026-12-10 17:27 UTC |
| 최근 푸시 | 2026-12-10 23:13 UTC |
| 최신 릴리스 | `v0.3.1` (2026-12-10 23:13 UTC) |
| npm 최신 | `@anomaly/tear` **0.3.1** (2026-12-10 23:16 UTC), `engines.node >= 18` |
| 열린 이슈·PR (`open_issues_count`) | 3 |
| 공개 방식 | 12-10 17:32 UTC @anomalyco가 "tear is now open source"로 공개 |

- **하루도 안 됐다.** 저장소가 공개된 17:27 UTC부터 6시간 남짓에 675★가 붙었고, 같은 날 23:13에 `v0.3.1` 태그와 npm 배포가 찍혔다. 커밋 로그에 `license: MIT, like Anomaly's other projects`(20:33 UTC), `plans: add Python support`(20:37 UTC)가 있어 **공개 직전에 라이선스를 MIT로 정리하고 문서를 손본** 흔적이 보인다.
- 논문이 아니라 **실무 도구**다. 저장소 안에 `PRINCIPLES.md`·`DETERMINISM.md`(결정성 경계를 고르는 5-gate 규칙)·`AGENTS.md`(기여자·에이전트 가이드)가 함께 들어 있다.

### 2-3 무엇이 되나

| 층 | 하는 일 | 어디서 도나 |
|---|---|---|
| 속성 테스트(PBT) | 입력을 생성해 규칙이 모든 입력에서 성립하는지 확인 | 이미 쓰는 러너 — bun test, Vitest, Jest, `node:test`, `cargo test`, Swift Testing, XCTest |
| 모델 테스트(MBT) | 상태를 가진 대상(큐, 캐시, API, 서비스 객체)에 행동 순서를 던짐 | `tear test` |
| 시스템 테스트 | 여러 프로세스 — 클라이언트+서버, 브라우저+백엔드, Workers+Durable Objects | `tear test` (`*.system.ts`) |
| DB 게이트 | 진짜 MySQL에 문장 순서를 choice point로 부여, 잠금 대기는 `performance_schema`로 감시 | MySQL 와이어 프록시(`mysqlServer()`) |

- **호스트 4종**(직접 확인: `hosts/` 아래 디렉터리): `typescript`, `browser`, `cloudflare`, `swift`. **러너 3종**: `bun`, `jest`, `vitest`.
- **에이전트 스킬이 본체에 들어 있다.** `skills/tear/SKILL.md`(20,280 B)가 "테스트를 한 번에 다 쓰지 말고, 작은 것부터 통과시키고, **일부러 심은 버그를 잡는지 확인한 뒤** 보고하라"는 규율을 담고 있다. 스킬 문서가 `--plant-bug`로 일부러 버그를 심어 테스트가 실제로 실패하는지 보라고 지시하는 게 인상적이다 — "실패하는 걸 본 적 없는 테스트는 아무것도 증명하지 않는다".
- **종료 코드가 고정돼 있다**: `0` 통과, `1` 실패/반례, `2` 경계 내 결론 없음, `3` 사용법·인프라 오류. CI에 물리기 좋게 만든 흔적이다.

### 2-4 설치

```sh
# TypeScript — CLI와 테스트가 쓰는 패키지가 같이 온다
npm install --save-dev @anomaly/tear      # bun add -d / pnpm add -D / yarn add -D
npm install --global @anomaly/tear         # 선택: 전역 tear 명령

# 일부러 버그를 심은 샘플로 감을 잡기
npx tear init shop && (cd shop && npm install)
npx tear test shop/shop.tear.ts --plant-bug     # 축소된 실패 + 재현 명령
npx tear test shop/shop.tear.ts --replay <token>
npx tear test shop/shop.tear.ts --fixed --runs 200
npx tear test shop/shop.tear.ts --record rec && npx tear view rec

# 에이전트 스킬
npx skills add anomalyco/tear --skill tear -g
npx -y @anomaly/tear skill > .claude/skills/tear/SKILL.md   # 체크아웃 없이
```

- TS 모델 테스트는 **Bun이 PATH에 있어야** 한다(README 명시). Node 프로젝트여도 마찬가지다. 속성 테스트는 프로젝트 러너에서 그대로 돈다.
- Rust는 `tear-host` 크레이트, Swift는 SwiftPM 패키지(`.package(url: "https://github.com/anomalyco/tear", from: "0.3.1")` + `TearHost`/`TearPBT` 프로덕트)로 붙는다.
- CLI는 **플랫폼별 네이티브 바이너리**다. npm `optionalDependencies`에 `@anomaly/tear-cli-{darwin,linux,win32}-{arm64,x64}` 6종이 걸려 있고, 릴리스에도 `tear-0.3.1-aarch64-apple-darwin.tar.gz` 같은 tarball과 `SHA256SUMS`가 올라와 있다(직접 확인).

### 2-5 왜 쓸 만한가

- **"재현이 안 된다"로 끝나던 종류의 버그를 다룬다.** 경쟁 조건은 운영에서 한 달에 한 번 나고, 로그를 봐도 순서가 안 남는다. tear는 순서를 **도구가 정하게** 만들어 그 한 달을 1초로 압축한다.
- **실패가 읽을 수 있는 크기로 온다.** 축소가 "가장 짧은 단계열"까지 줄여 주고, 토큰 하나로 같은 실패가 다시 난다. 디버깅 시작점이 "이 12단계 중 하나"가 아니라 "이 3단계"가 된다.
- **바깥 서비스를 네트워크 경계에서 대신 세운다.** LLM·결제 API를 목으로 코드에 심는 대신 경계에서 갈아 끼우므로, 검증 대상 코드가 목 때문에 오염되지 않는다.
- **MySQL을 진짜로 상대한다.** 프록시가 잠금 대기를 `performance_schema`에서 읽어 막힌 문장을 풀어 주고, 트랜잭션을 잘못 쓴 곳의 일관성 문제를 드러낸다(저장소 문서). jlongster(@jlongster)는 X에서 이 부분을 "MySQL 전체를 형식 명세할 생각인가"라는 반문과 함께 짚었다.
- **X 반응은 공개 당일의 것이 대부분**이다. @anomalyco의 공개 발표(12-10 17:32 UTC)에 XState를 만드는 @DavidKPiano가 "MBT보다 PBT+DST에 가까운 조합"이라며 자기 도구와 붙여 보겠다고 했고(12-10 20:11 UTC), 한국어 계정 @doyun_dev_kor가 같은 날 소개했다.

### 2-6 주의점

- **공개 첫날이다.** `v0.3.1`은 태그된 지 몇 시간 된 버전이다. README의 설치 명령·CLI 인자가 다음 마이너에서 바뀔 수 있다고 보는 게 맞다. 업무 파이프라인에 넣는다면 `main`이 아니라 **태그를 고정**한다.
- **JVM이 없다.** 지금 지원은 **TypeScript·Rust·Swift**이고, 저장소의 `docs/plans/python.md`에 "Kotlin은 리뷰 중, Python은 가장 많이 쓰는데 아직 못 다룬다"고 적혀 있다(직접 확인). **Java·Kotlin 백엔드에는 아직 못 쓴다** — 이건 이 도구를 볼 때 가장 먼저 확인할 제약이다.
- **모델 테스트에 Bun이 필요하다.** Node만 깔린 환경에서는 속성 테스트만 돌고, 모델 테스트는 Bun을 추가로 요구한다.
- **앱을 실제로 띄우고 OS 수준에서 격리한다.** Linux는 `unshare`(net/mount/PID/UTS/user 네임스페이스), macOS는 Seatbelt(비루프백 네트워크 차단), Windows는 Job Object를 쓴다(`DETERMINISM.md`). 즉 **내 계정 권한으로 네이티브 라이브러리를 주입하고(`LD_PRELOAD`/`DYLD_INSERT_LIBRARIES`) 앱을 실행**한다. 컨테이너·CI에서 돌릴 때는 OS별 샌드박스가 되는지 먼저 확인해야 하고, **바깥 네트워크가 필요한 코드 경로는 macOS 샌드박스에서 막힌다**.
- **외부 서비스를 대신 세운다는 건, 그 서비스의 진짜 동작을 검증하지 않는다는 뜻**이다. 결제·LLM 응답의 품질·타임아웃은 tear의 검증 범위 밖이다.
- **MySQL 게이트는 진짜 `mysqld` 8.4.3+가 필요**하다(`TEAR_MYSQLD`). 도커 이미지 하나로 끝나는 도구가 아니다.
- **에이전트에 맡기면 토큰을 쓴다.** 스킬이 "한 패스씩 쓰고, 심은 버그로 실패를 확인하고, 보고하라"고 스스로 멈추게 설계돼 있지만, `--runs`를 올려 가며 반복하면 호출이 늘어난다. jlongster는 "burden을 코드로 옮기면 토큰이 훨씬 적게 들고 결정성이 올라간다"고 했는데, 이건 **제3자의 평가**이지 벤치마크가 아니다.

---

## 3. Hindsight — "저장소마다 기억을 하나씩, 세션마다 꺼내 쓰기"

**저장소**: https://github.com/hindsightai/hindsight · **문서**: https://hindsight.ai/oss · **논문**: arXiv `2512.12818`

### 3-1 무엇인가

- **에이전트 기억 시스템**이다. 대화 이력을 되새기는 데 그치지 않고, 기억에서 **관찰·판단을 만들어 쌓는** 쪽을 목표로 한다. README는 스스로를 "RAG와 지식 그래프의 한계를 없애려는" 시스템이라고 소개한다.
- 쓰는 방식은 세 가지 동작으로 정리된다. **retain**(기억을 넣음) · **recall**(질문에 맞는 기억을 꺼냄) · **reflect**(꺼낸 것으로 답을 만듦). 넣을 때 LLM이 핵심 사실·시간·개체·관계를 뽑아 정규화하고, 꺼낼 때는 4가지 검색 전략을 병렬로 돌린다(저장소 문서).
- 기억은 **뱅크(bank)** 단위로 나뉜다. 사용자·저장소·프로젝트마다 뱅크를 따로 두면 서로 섞이지 않는다. 각 서버는 뱅크마다 `http://localhost:8888/mcp/{bank_id}/` 형태의 **MCP 엔드포인트**를 기본으로 열어 준다.
- **코딩 에이전트 쪽 통합이 따로 있다.** `npx @vectorize-io/hindsight-coding-agents install all`을 실행하면 감지된 에이전트에 붙고, **저장소별 뱅크를 git 히스토리와 지난 세션에서 자동으로 만들어** 세션이 시작할 때 넣어 준다. 아키텍처·관례·진행 중인 작업을 정리한 페이지도 함께 넣는다. Claude Code, Codex CLI, Cursor CLI, GitHub Copilot CLI, opencode, Cline CLI, Antigravity CLI, Devin CLI, pi, Prime Agent, Grok Build, DeepSeek Harness 등을 지원한다(README).

### 3-2 규모·상태 (직접 확인)

| 항목 | 값 |
|---|---|
| 스타 / 포크 | 69,626 / 8,437 |
| 라이선스 | **MIT** |
| 주 언어 | Python (저장소 크기 약 860 MB) |
| 저장소 생성 | 2025-10-30 |
| 최근 푸시 | 2026-12-10 22:44 UTC |
| 최신 릴리스 | `v1.3.2` (2026-12-10 17:25 UTC) |
| PyPI | `hindsight-api` **1.3.2**, `requires_python >= 3.11` |
| 열린 이슈·PR (`open_issues_count`) | 205 |
| 오늘 트렌딩 | **+2,236** (오늘 목록 6번째) |
| 회사·이름 | Vectorize → **Hindsight AI**로 사명 변경, 저장소도 `vectorize-io/hindsight` → `hindsightai/hindsight` |

- **하루 만에 뜬 게 아니라, 어제 릴리스로 다시 올라온 쪽**이다. 12-10 16:58 UTC에 v1.3.2를 찍고 17:34 UTC에 체인지로그·블로그 글을 올린 뒤, 다음 날 아침 트렌딩 6위권에 있다.
- **수치의 출처를 구분해야 한다.** README는 "LongMemEval에서 state-of-the-art"라고만 적고, **구체적 점수는 이미지 차트**로만 보여 준다(텍스트로 읽히지 않아 이 글에서는 값을 옮기지 않았다). 차트가 **2026년 1월 기준**이고 **다른 벤더 점수는 각자 보고한 값**이라는 설명은 본문에 있으며, 자사 점수만 버지니아텍 Sanghani Center와 워싱턴포스트가 재현했다고 적혀 있다. 라이브 결과는 benchmarks.hindsight.ai에 있다고 한다(이 글에서 열어 보지는 않았다).

### 3-3 무엇이 되나

| 묶음 | 내용 |
|---|---|
| 기억 종류 | **세계 사실**(세상에 대한 것) · **경험**(에이전트가 겪은 것) · **관찰**(여러 기억에서 합쳐진, 근거 있는 믿음) · **멘탈 모델**(관찰·사실에서 합성된 이해) |
| 서버 띄우기 | Docker 한 줄(임베디드 Postgres 포함) / 외부 Postgres용 compose / `pip install hindsight-api` / Helm / 관리형 Cloud |
| 모델 | **25개 이상 제공자** — openai·anthropic·gemini·bedrock·vertexai·deepseek 등, 완전 로컬(ollama·lmstudio·llamacpp), OpenAI 호환 엔드포인트, litellm 계열 게이트웨이 |
| 구독 재사용 | `openai-codex`(ChatGPT Plus/Pro) · `claude-code`(Claude Pro/Max) · `cursor` · `github-copilot` — **API 키 없이** 지금 쓰는 구독으로 |
| 통합 | 60개 이상 — 코딩 에이전트 11종, 에이전트 프레임워크(LangGraph·LlamaIndex·CrewAI·Pydantic AI·Vercel AI SDK 등), n8n·Zapier·Dify, Obsidian·ChatGPT·Perplexity |
| 코드에서 | `wrap_openai()` / `wrap_anthropic()` 두 줄로 감싸면 호출 전에 회상하고 호출 뒤에 저장 |

### 3-4 설치

```sh
# 서버 (Docker, 임베디드 Postgres 포함)
export OPENAI_API_KEY=sk-xxx
docker run -it --pull always --name hindsight --restart unless-stopped \
  -p 8888:8888 -p 9999:9999 \
  -e HINDSIGHT_API_LLM_API_KEY=$OPENAI_API_KEY \
  -v hindsight-data:/home/hindsight/.pg0 \
  images.hindsight.ai/hindsight:latest
# API http://localhost:8888 · UI http://localhost:9999

# 코딩 에이전트에 기억 붙이기 — 감지된 에이전트 전부 또는 하나만
npx @vectorize-io/hindsight-coding-agents install all
npx @vectorize-io/hindsight-coding-agents install claude-code
```

- Docker 경로는 **LLM 키가 필요**하다. 대신 이미 구독 중인 Claude Pro/Max·ChatGPT Plus/Pro를 쓰는 경로(`claude-code`·`openai-codex` 제공자)를 고르면 별도 API 키 없이 돌릴 수 있다고 README가 적고 있다.
- 코딩 에이전트 쪽은 **설정 명령이 없다** — 설치하면 수집(ingestion)이 자동이다.

### 3-5 왜 쓸 만한가

- **"어제 그 결정"을 세션이 바뀌어도 들고 온다.** 코딩 에이전트의 가장 흔한 낭비가 같은 설명을 다시 하는 것이다. 저장소별 뱅크는 git 히스토리에서 시작하므로, 처음부터 내가 다 알려 줄 필요가 없다.
- **기억을 파일이 아니라 구조로 다룬다.** 12-07에 정리한 "업무일지 + AGENTS.md"는 내가 손으로 쌓는 방식이라 통제가 쉽지만 검색이 약하다. Hindsight는 시간·개체·관계로 색인하고 "언제 무슨 일이 있었나" 같은 시간 질의를 받는다.
- **이미 쓰는 구독을 그대로 쓴다.** 별도 API 키와 과금을 새로 만들지 않아도 되는 경로가 문서에 명시돼 있다.
- **자체 호스팅이 1급 시민**이다. Docker·pip·Helm이 모두 문서 앞쪽에 있고, Cloud는 선택지로만 나온다. 회사 밖으로 데이터를 못 내보내는 상황에서도 구조를 갖출 수 있다.
- 12-10 X에서 @webtkdev가 "npx 한 줄로 저장소별 기억을 만들고, 세션 시작 때 넣는다. 25개 이상 제공자, 쓰던 구독 그대로"라고 정리했고, 같은 날 트렌딩 3위권이라고 적었다(내가 읽은 시각에는 6번째).

### 3-6 주의점

- **기억을 넣고 꺼내는 데 매번 LLM을 부른다.** retain이 사실·관계를 추출할 때, reflect가 답을 만들 때 모델이 돈다. 로컬 모델로도 되지만 그만큼 느리고 품질이 떨어진다. **"기억"은 공짜 저장이 아니라 계속 도는 추론 비용**이다.
- **세션 시작 주입은 컨텍스트를 먹는다.** 12-08에 정리한 Context Mode가 "출력을 창 밖으로 빼는" 도구였던 것과 정확히 반대 방향이다. 프로젝트가 크면 주입되는 기억 자체가 창을 차지한다 — 뱅크를 프로젝트 단위로 쪼개고 주입량을 조절해야 한다.
- **코드와 git 히스토리가 LLM 제공자로 간다.** 기억 추출이 모델 호출이기 때문이다. 사내 저장소·비공개 코드에 붙일 때는 **어느 제공자로 보내는지**(로컬 모델이면 안 나감)와 뱅크 분리를 먼저 정해야 한다. 이건 기능 문제가 아니라 조직의 데이터 정책 문제다.
- **자체 호스팅은 Postgres 운영을 포함한다.** Docker 이미지에 임베디드 Postgres(`.pg0`)가 들어 있지만, 오래 쓰려면 백업·업그레이드·용량을 내가 관리해야 한다. 저장소가 약 880 MB인 것도, 기능이 그만큼 많다는 뜻이다.
- **벤치마크는 제조사 차트다.** README가 스스로 "다른 벤더 수치는 자기보고"라고 밝힌 표이고, 구체적 점수는 이미지라 글에서 확인하지 못했다. 내 저장소에서 그만큼 기억을 잘 꺼내는지는 별개 문제다.
- **README가 스스로 "과할 수 있다"고 적는다.** "n8n 같은 단순 워크플로에도 쓸 수 있지만 그런 용도에는 overkill일 수 있다"는 문장이 README에 있다(직접 확인).
- **이슈·PR이 205건 열려 있다.** 하루에 여러 번 릴리스가 나오는 속도만큼 표면이 넓다. 업무에 넣기 전에 내 케이스(어떤 에이전트, 어떤 저장소 크기)로 한 번 돌려 보는 게 낫다.

---

## 4. threejs-game-skills — 브라우저 게임 하나를 10개 스킬로 쪼개 놓은 팩

**저장소**: https://github.com/majidmanzarpour/threejs-game-skills

### 4-1 무엇인가

- **Three.js로 "돌아가는" 브라우저 게임을 만들고, 스스로 검사하게 만드는 에이전트 스킬 10종**이다. Codex·Claude Code·Antigravity가 같은 `SKILL.md` 묶음을 공유한다.
- 설계의 중심은 **디렉터 스킬**이다. 사용자는 `threejs-game-director` 하나만 부르면 되고, 디렉터가 기획·그래픽·VFX·UI·에셋 생성·오디오·디버깅·QA로 작업을 나눠 부른다. "전체 게임은 전체 공정으로, 작은 HUD 수정은 작은 수정으로" 범위를 지키는 게 목표라고 README가 적는다.
- 스킬 폴더 안에 **실행 재료가 같이 들어 있다**(직접 확인). Vite + TypeScript + Three.js 스캐폴드(결정적 테스트 훅 `__THREE_GAME_TEST_HOOKS__`, 시드 RNG, Playwright 스모크·비주얼 베이스라인·봇 플레이테스트 템플릿), 드롭인 VFX 킷(노이즈 아틀라스·플로우맵·`ImpactPostPass`), 캔버스 픽셀 검사 스크립트(`inspect-threejs-canvas.mjs`, 24,769 B), 자격증명 프로브(`probe_asset_credentials.sh`, 894 B).

### 4-2 규모·상태 (직접 확인)

| 항목 | 값 |
|---|---|
| 스타 / 포크 | 3,633 / 373 |
| 라이선스 | **MIT** |
| 주 언어 | Python(설치·검증 스크립트), 게임 코드는 TypeScript |
| 저장소 생성 | 2026-06-14 |
| 최근 푸시 | 2026-12-10 05:26 UTC |
| 릴리스·태그 | **없음** |
| 열린 이슈·PR (`open_issues_count`) | 5 |
| 최근 커밋 | 12-10 "Kurohana 데모를 README에 추가" · 12-09 "3D 생성 기본값을 Tripo H3.5(v3.5-20261108)로" · 12-09 "이미지 생성 기본값을 Gemini Nano Banana 3으로" |
| 트렌딩 | 오늘·이번 주 목록에 없음 (작성자 X 업데이트·데모로 확인) |

- **6개월 된 저장소가 이번 주에 모델 API를 갈아 끼웠다.** 12-09 커밋 두 건이 Tripo v3.5와 Nano Banana 3를 기본값으로 올렸고, 12-10에 새 데모(Kurohana)를 붙였다. 작성자 @majidmanzarpour가 12-09와 12-10에 각각 업데이트와 데모 영상을 올렸다.
- 데모 6종이 넷리파이에 올라가 있다(README 표): Kurohana · Neon Ridge Drift · Championship Snooker Arena · Starship Dogfight · Tide Singer · Ripcore.

### 4-3 스킬 10종

| 스킬 | 맡는 일 |
|---|---|
| `threejs-game-director` | 전체 게임의 진입점 — 범위·품질 기준, 단계별 라우팅, 위임, 작업 연속성 노트, 증거 수집 |
| `threejs-gameplay-systems` | 플레이 루프, 아키텍처, 레벨 디자인, 조작·카메라, 물리 선택, 게임 필(히트스톱·셰이크) |
| `threejs-aaa-graphics-builder` | 비주얼 스코어카드, 아트 예산, PBR·표면 셰이더, 모델·머티리얼·조명 |
| `threejs-aaa-vfx-builder` | 5박자 연출, 3D 실루엣 다양성, 뎁스 소프트 파티클, 트레일·번개, 후처리 |
| `threejs-game-ui-designer` | HUD·메뉴·오버레이, 반응형, 세이프 에어리어, 아이콘, 터치 조작 |
| `threejs-debug-profiler` | 검은 화면·런타임 오류·로딩·리사이즈, 성능(draw call·삼각형·텍스처·메모리) |
| `threejs-qa-release` | 프로덕션 빌드, 브라우저 검증, 스크린샷, 캔버스 픽셀, 모바일, 릴리스 위험 보고 |
| `threejs-3d-generator` | Tripo API — 텍스트/이미지→3D, 리깅, 애니메이션, GLB/FBX 변환 |
| `threejs-image-generator` | Gemini 이미지 — 컨셉·텍스처·데칼·하늘·아이콘·GUI 아트 |
| `threejs-audio-generator` | ElevenLabs — SFX·음악·앰비언스·UI 사운드·TTS |

### 4-4 설치

```sh
# 전역으로 스킬 10개 설치 (에이전트별)
npx skills add majidmanzarpour/threejs-game-skills --skill '*' -a codex -g -y
npx skills add majidmanzarpour/threejs-game-skills --skill '*' -a claude-code -g -y
npx skills add majidmanzarpour/threejs-game-skills --skill '*' -a antigravity -g -y

# 체크아웃에서 (오프라인·버전 고정용)
git clone https://github.com/majidmanzarpour/threejs-game-skills
cd threejs-game-skills
./install.sh --claude          # --codex / --antigravity / --all / --force / --prune-managed
```

- 설치 위치는 에이전트별로 다르다 — Claude Code `~/.claude/skills`, Codex `~/.agents/skills`, Antigravity `~/.gemini/config/skills`. `install.sh`는 같은 이름의 스킬을 `--force` 없이는 덮지 않고, `--prune-managed`를 주지 않으면 내 다른 스킬을 지우지 않는다.
- 키 3종은 **선택**이다: `TRIPO_API_KEY`, `GEMINI_API_KEY`, `ELEVENLABS_API_KEY`. 없으면 디렉터가 **절차적·로컬 에셋으로 계속 진행**하고, 막힌 부분을 보고한다(README). 프로브 스크립트는 키 값을 찍지 않고 `SET|MISSING`만 출력한다.

### 4-5 왜 쓸 만한가

- **"만들었다"와 "돌아간다"를 구분하게 만든다.** QA 스킬이 프로덕션 빌드, 실제 입력, 스크린샷, 캔버스 비어 있지 않은 픽셀, 지원 뷰포트(데스크톱·모바일), 봇 플레이테스트 지표까지 요구한다. README가 "프리미엄/AAA 주장은 정적 장면·플레이스홀더 큐브·일반 스탯 카드 HUD로는 안 된다"고 못박는다.
- **게임 필(feel)을 스킬이 안다.** 히트스톱·스크린셰이크·이징·임팩트 피드백, 5박자 VFX 연출(예고→타격→여파) 같은 것은 프롬프트만으로는 잘 안 나온다. 여기선 체크리스트로 들어 있다.
- **에셋이 없어도 멈추지 않는다.** 3D·이미지·오디오 생성이 막히면 절차적 에셋으로 대체하고, 자격증명 프로브 결과와 대체 계획을 보고하게 되어 있다. "키가 없어서 못 했습니다"로 끝나지 않는 구조다.
- **같은 캐릭터를 계속 만들 때 유리하다.** 아트 디렉션·카메라 스케일·대표 플레이 장면을 먼저 고정하고 레벨을 늘리라고 지시하므로, 화면마다 톤이 흔들리는 일이 줄어든다.
- 12-07에 이미 소개된 글도 있다 — @cutetoxicguy가 "에이전트에게 게임을 만들게 하고, 자기 테스트로 그 게임을 돌리게 하라"고 정리했다.

### 4-6 주의점

- **키를 넣는 순간 돈이 든다.** Tripo·Gemini·ElevenLabs는 모두 크레딧 과금이다. README가 "명시적으로 절차적을 요청한 경우엔 절차적으로 간다"고 하지만, 데모 품질을 그대로 따라가려면 결국 키를 넣게 된다. 먼저 **키 없이** 한 판 돌려 결과를 보고 판단하는 편이 낫다.
- **스킬 10개를 전역에 깐다.** `~/.claude/skills`·`~/.agents/skills`·`~/.gemini/config/skills`는 다른 스킬과 같은 공간이다. 이미 three.js·게임·QA 관련 스킬이 있다면 이름 충돌과 라우팅 혼선을 먼저 확인한다(`--force`, `--prune-managed`는 특히 조심).
- **설치에 `npx skills`(서드파티 CLI)를 쓴다.** 무엇이 깔리는지 보고 싶으면 체크아웃해서 `install.sh`를 쓰는 편이 투명하다. 저장소 자체는 MIT이고 릴리스 태그가 없어 **main을 따라간다** — 버전을 고정하려면 커밋 해시를 직접 박아야 한다.
- **토큰을 많이 쓴다.** 스킬 10개를 단계별로 불러오고, 빌드·스크린샷·플레이테스트까지 시키는 워크플로라 한 번의 "완성"에 호출이 길게 이어진다. 작은 수정에 전체 공정을 돌리지 않도록 "HUD만"처럼 범위를 좁혀 부르는 게 좋다.
- **검증에는 브라우저 자동화가 필요하다.** Playwright와 헤드리스 크롬이 없으면 QA 스킬이 주장하는 증거(스크린샷·픽셀 검사)가 만들어지지 않는다.
- **데모는 작성자 본인 작품**이다. 품질 근거로는 참고하되, 내 프롬프트·모델·하드웨어에서 같은 결과가 나온다는 보장은 없다. "AAA"는 마케팅어로 읽는 게 맞다.

---

## 5. 셋 중 무엇을 먼저 볼까

| 하려는 일 | 먼저 볼 도구 | 이유 | 첫 확인 |
|---|---|---|---|
| 동시에 들어온 요청이 꼬이는 버그를 잡고 싶다 | **tear** | 실행 순서를 도구가 정하고 실패를 최소 단계로 줄여 줌 | `npx tear init shop` → `--plant-bug`로 실패를 눈으로 확인 |
| 트랜잭션·잠금을 잘못 쓴 곳을 찾고 싶다 | **tear** | 진짜 MySQL에 문장 순서를 choice point로 부여 | `mysqlServer()` 예제(`db-gates-ts`)부터 |
| 세션이 바뀔 때마다 같은 설명을 다시 한다 | **Hindsight** | 저장소별 뱅크를 git 히스토리·지난 세션에서 자동 생성 | `npx …hindsight-coding-agents install` 후 새 세션에서 질문 |
| 여러 에이전트를 쓰는데 결정이 서로 안 맞는다 | **Hindsight** | 뱅크를 나눠 같은 기억을 공유 | 프로젝트 단위로 뱅크 분리 |
| Three.js로 게임 하나를 끝까지 만들고 싶다 | **threejs-game-skills** | 기획·그래픽·VFX·UI·QA가 한 팩 | 디렉터 하나만 불러 작은 게임부터 |
| 만든 게임이 "돌아가는지" 증명하고 싶다 | **threejs-game-skills** | 빌드·스크린샷·픽셀·봇 플레이테스트 증거를 요구 | `threejs-qa-release`만 따로 |

**진입 난이도 순**: Hindsight(npx 한 줄) → threejs-game-skills(스킬 설치) → tear(Node·Bun·OS 샌드박스까지).
**비용 구조 순**: threejs-game-skills(키 없으면 0) → tear(내 CPU·실행 권한) → Hindsight(계속 도는 LLM 호출 + Postgres).
**라이선스**: 셋 다 MIT.

---

## 6. 레퍼런스

### 저장소·패키지 (1차)

- tear — https://github.com/anomalyco/tear · MIT `LICENSE` · `PRINCIPLES.md` · `DETERMINISM.md` · `AGENTS.md` · `skills/tear/SKILL.md`(20,280 B) · Releases `v0.3.1`(2026-12-10 23:13 UTC) · npm `@anomaly/tear@0.3.1`(2026-12-10 23:16 UTC, Node ≥18, 플랫폼 패키지 6종) · 같은 조직: https://github.com/anomalyco
- Hindsight — https://github.com/hindsightai/hindsight · https://hindsight.ai/oss · MIT · Releases `v1.3.2`(2026-12-10 17:25 UTC) · PyPI `hindsight-api==1.3.2`(Python ≥3.11) · 논문 https://arxiv.org/abs/2512.12818 · 벤치 https://benchmarks.hindsight.ai/
- threejs-game-skills — https://github.com/majidmanzarpour/threejs-game-skills · MIT · `skills/` 10개 폴더 · `install.sh`(4,543 B) · `skills/threejs-qa-release/scripts/inspect-threejs-canvas.mjs`(24,769 B) · `skills/threejs-game-director/scripts/probe_asset_credentials.sh`(894 B) · `skills/threejs-gameplay-systems/assets/threejs-vite-game/` · `skills/threejs-aaa-vfx-builder/assets/vfx-kit/`

### 트렌딩 (2026-12-11 08:2x KST 읽음)

- GitHub Trending 오늘 — `hindsightai/hindsight` **+2,236** https://github.com/trending?since=daily
- 같은 시각 오늘 목록 상위: magnitudedev/magnitude +1,750 · mksglu/context-mode +438 · zed-industries/gpui +918 · koala73/worldmonitor +357 · PurpleDoubleD/locally-uncensored +1,094
- 같은 시각 이번 주 목록 상위: stablyai/orca +17,969 · Niko1221/Strata +8,593 · VoltAgent/awesome-design-md +7,360 · thesysdev/openui +6,157 · magnitudedev/magnitude +4,609

### X·커뮤니티

- **tear** — @anomalyco "tear is now open source" https://x.com/anomalyco/status/2131079724319506701 · @jlongster (MySQL 프록시로 트랜잭션 오류를 찾는 부분, "burden을 코드로 옮기면 토큰이 적게 든다") https://x.com/jlongster/status/2131110838581027025 · @DavidKPiano (MBT보다 PBT+DST 조합이라는 평가) https://x.com/DavidKPiano/status/2131119565824512229 · @doyun_dev_kor https://x.com/doyun_dev_kor/status/2131131701107798421 · @01736518v (12-11 08:02 KST 시점 "tear 648★·MIT·12-11 01:27 생성" 정리) https://x.com/01736518v/status/2131162625396596864
- **Hindsight** — @webtkdev (npx 한 줄·저장소별 기억·25개 이상 제공자·벤치 차트의 출처 구분) https://x.com/webtkdev/status/2131027406420865263
- **threejs-game-skills** — @majidmanzarpour 12-09 업데이트(Tripo v3·Nano Banana 3·ElevenLabs) https://x.com/majidmanzarpour/status/2130516370546721279 · 12-10 데모 https://x.com/majidmanzarpour/status/2130851204565483679 · @cutetoxicguy 12-07 소개 https://x.com/cutetoxicguy/status/2129863506950307853
- **참고(중복 제외)** — Unslop은 2026-12-04 글 `frontend-design/2026-12-04-moodmode-ai-design-tools-5-setup.html`에서 이미 정리했다. 이번 주에 @grok https://x.com/grok/status/2131107538816913571 · @meng_shengyu https://x.com/meng_shengyu/status/2130933787974361595 등이 다시 소개했다.

---

## 7. 확인하지 못했거나 조심할 것

- **스타·포크·이슈·다운로드는 2026-12-11 08:2x KST 한 시점 값**이다. 특히 tear는 하루 만에 675★가 붙은 상태라 몇 시간 만에도 달라진다. 순위 매기는 용도로 쓰지 않는다.
- **tear는 설치해 돌려 보지 않았다.** 이 글을 쓴 환경에 Node가 없어 CLI를 실행하지 못했다. 확인한 것은 저장소 파일(README·`DETERMINISM.md`·`skills/tear/SKILL.md`·호스트·러너 디렉터리·`package.json`)과 npm·릴리스 메타데이터까지다. "축소·재현 토큰이 실제로 잘 동작한다"는 README와 스킬 문서의 서술이다.
- **tear의 OS 샌드박스가 모든 환경에서 되는지는 확인하지 못했다.** 문서상 Linux는 네임스페이스, macOS는 Seatbelt, Windows는 Job Object인데, 이 세 가지를 내가 실행해 본 것이 아니다. 컨테이너·CI에서는 별도 확인이 필요하다.
- **tear는 JVM을 지원하지 않는다.** 저장소의 `docs/plans/python.md`에 Kotlin이 "리뷰 중", Python이 "아직 없음"으로 적혀 있을 뿐, Java·Kotlin 지원 일정은 확인되지 않았다.
- **Hindsight의 정확도 수치는 제조사 차트**다(2026-01 기준). 다른 벤더 점수가 자기보고라는 점은 README가 밝히지만, 차트의 구체적 점수는 이 글에서 확인하지 못했다(이미지). 내 저장소에서의 체감은 별개다. `benchmarks.hindsight.ai`의 라이브 결과도 열어 보지 않았다.
- **Hindsight는 서버를 띄워 본 적이 없다.** Docker·pip·Helm 경로와 코딩 에이전트 설치 명령은 README에서 읽은 것이고, 실제 주입 품질·컨텍스트 점유량·토큰 소모는 측정하지 않았다.
- **Hindsight의 "Fortune 500에서 쓴다"는 서술은 저장소 주장**이다. 확인할 방법이 없다.
- **threejs-game-skills의 설치 명령도 실행해 보지 않았다.** `npx skills`가 실제로 어느 경로에 무엇을 쓰는지는 README·`install.sh` 서술 기준이다. 스킬 10개가 동시에 로드될 때 에이전트가 라우팅을 얼마나 잘 하는지도 확인하지 못했다.
- **데모 6종의 실제 플레이는 열어 보지 않았다.** 링크와 이름만 확인했다.
- **셋 다 "에이전트에게 권한을 넘기는" 도구**다. tear는 앱을 실행하고 OS 격리 코드를 쓰고, Hindsight는 git 히스토리·세션을 LLM으로 보내고, threejs-game-skills는 프로젝트 파일과 유료 API 키를 만진다. 특히 **비공개 코드**에 붙일 때는 각 저장소의 해당 문서(tear `DETERMINISM.md`·`PRINCIPLES.md`, Hindsight storage·models 문서, threejs-game-skills의 자격증명 절)를 먼저 읽는 게 순서다.
