---
image: "https://flylikeb.github.io/archive/assets/covers/2026-12-05-company-code-messenger-onboarding-tools.webp"
title: "새 회사 첫 주에 사내 코드·메신저를 한 번에 파악하는 도구 29선 — Git 아키텍처 맵부터 Slack·ClickUp 히스토리, 사내 지식 통합까지 (실무 위험 표시)"
archive_category: agent-workflows
date: 2026-12-05
summary: "새 회사 첫 주에 사내 코드·메신저·지식을 한 번에 훑는 도구 29선, 실무 위험 표시 포함."
tags: ["온보딩", "코드베이스", "Slack·ClickUp", "MCP"]
---

# 새 회사 첫 주에 사내 코드·메신저를 한 번에 파악하는 도구 29선 — Git 아키텍처 맵부터 Slack·ClickUp 히스토리, 사내 지식 통합까지 (실무 위험 표시)

- **조사 목적**: 새 회사 첫 출근을 앞두고 ① 사내 코드베이스(Git 커밋·PR·아키텍처) ② 사내 메신저·협업툴(Slack·ClickUp, 필요하면 Notion/Jira) ③ 둘을 묶은 사내 지식·온보딩을 **오픈소스 중심으로** 훑는 도구를 고르기. X에서 인기라도 라이선스·비용·유지보수 문제가 있으면 빼지 않고 위험과 함께 적었다.
- **확인 시각**: 2026-12-05 17:14~17:30 (KST)
- **표기 원칙**: X·GitHub에서 인기 있는 도구는 라이선스·비용·유지보수 문제가 있어도 목록에서 빼지 않고 정식 항목으로 넣었다. 대신 각 항목 아래에 **⚠ 실무 제약**으로 무엇이 문제인지 구체적으로 적었다. "인기"와 "사내에서 써도 됨"은 다른 문제다.
- **확인 방법**: 저장소의 스타 수·라이선스·마지막 푸시는 `gh` CLI로 GitHub API에서 직접 받은 값이다(2026-12-05 기준, 하루에도 변한다). 기능·설치법은 각 저장소 README와 공식 문서를 직접 읽었다. Slack·ClickUp·Notion MCP는 각 사 공식 문서로 확인했다. 커뮤니티 반응은 X(`xsearch`)와 Threads(웹 검색, threads.com 한정)에서 수집했다.
- **검증 원칙**: 확인되지 않은 링크·수치·기능은 쓰지 않았다. "인용"으로 표시한 것은 개인 후기이고 벤치마크가 아니다. 스타 수는 품질 지표가 아니다 — 특히 2026년 AI 스킬 계열은 단기간에 급증한다.
- **전제(입사 전 확인한 범위)**: 회사 협업툴은 **Slack + ClickUp**, 개발팀은 4명 안팎이고 기존 개발조직은 어드민·유지보수·이슈 대응 중심이다. 그래서 필요한 건 "새 서비스를 설계하는 도구"가 아니라 **레거시를 빨리 읽고, 과거 결정을 찾아내는 도구**다.

---

## 3줄 결론

1. **코드** — 개인 노트북에서 `codegraph`(100% 로컬) 또는 `Understand Anything`(그래프 JSON을 커밋해 팀에 공유)으로 구조 맵을 먼저 뽑고, 첫 주 산출물로 `/understand-onboard` 온보딩 문서를 내놓는 경로가 가장 빠르다. X에서 자주 보이는 **GitNexus는 비상업 라이선스라 사내 업무에는 쓰지 않는다**(아래 13번).
2. **메신저/이슈** — ClickUp은 **공식 MCP**(`https://mcp.clickup.com/mcp`, 모든 플랜)가 설치 없이 붙는다. Slack 공식 MCP는 **워크스페이스 관리자 승인**이 필요하므로, 승인 전에는 읽기 전용 로컬 MCP로 개인 테스트만.
3. **통합** — 팀 단위 통합 지식은 **Onyx**(셀프호스팅, Slack·ClickUp·GitHub·Notion 커넥터를 저장소 코드에서 확인)가 사실상 유일한 무료 후보다. 다만 소규모 개발팀에 무거운 스택을 설득하는 비용이 크니, 개인 단계는 "코드 그래프 + MCP" 조합으로 충분하다.

### 한 장 요약

| 단계 | 도구 | 라이선스 | 스타 | 데이터가 나가는 지점 | ⚠ 실무 제약 |
| --- | --- | --- | --- | --- | --- |
| 코드 구조 맵 (로컬) | `colbymchenry/codegraph` | MIT | 79,576 | 없음(익명 사용 통계만, 끌 수 있음) | — |
| 코드 구조 맵 + 온보딩 문서 | `Egonex-AI/Understand-Anything` | MIT | 95,498 | 첫 스캔 시 모델 호출(로컬 모델 가능) | 첫 스캔 토큰 소모 큼 |
| 코드+문서 지식 그래프 | `Graphify-Labs/graphify` | Apache-2.0 | 157,207 | 코드 파싱은 로컬, 문서 의미분석만 선택 | — |
| 저장소 한 파일로 압축 | `yamadashy/repomix` | MIT | 29,620 | 없음(파일 생성까지 로컬) | 큰 리포는 하위 폴더 단위로 |
| 코드베이스 Graph RAG (인기) | `abhigyanpatwari/GitNexus` | **PolyForm 비상업** | 49,055 | 인덱싱은 `npx` 로컬 실행 | **사내 업무 사용 금지(라이선스 위반)** |
| 세션 간 기억 | `thedotmack/claude-mem` | Apache-2.0 | 121,793 | 세션 관찰 내용을 모델로 압축 | 호스티드 메모리·클라우드 동기화 선택 |
| Slack 읽기 | `jtalk22/slack-mcp-server` (개인 테스트) | MIT | 33 | 브라우저 세션 그대로 사용 | 관리자 알림·세션 강제 만료 위험 |
| Slack 읽기 (정식) | Slack 공식 MCP (관리자 승인) | 비공개(호스팅) | — | Slack이 직접 관리 | 관리자 승인 선행 |
| ClickUp 읽기 | ClickUp 공식 MCP | 비공개(호스팅) | — | ClickUp이 직접 관리 | — |
| ClickUp 읽기 (유료) | `taazkareem/clickup-mcp-server` | **Proprietary** | 55 | ClickUp | **월 $9~, 무료 아님** |
| Notion 읽기 (호스팅) | Notion Remote MCP | 비공개(호스팅) | — | Notion이 직접 관리 | — |
| Notion 읽기 (로컬) | `makenotion/notion-mcp-server` | MIT | 4,738 | 내 서버 → Notion API | **유지보수 중단 공지** |
| 사내 지식 통합 | `onyx-dot-app/onyx` | MIT + ee 별도 | 33,672 | 셀프호스팅 시 임베딩·LLM만 | 운영·설득 부담 큼 |

---

## ① 코드·Git 히스토리·아키텍처 맥락

### 1. Understand Anything — "200,000줄 코드베이스에 새로 들어갔을 때"를 정면으로 겨냥한 플러그인

- 저장소: [Egonex-AI/Understand-Anything](https://github.com/Egonex-AI/Understand-Anything) · **MIT** · **95,498★** · 마지막 푸시 2026-11-25 · Python
- Claude Code 플러그인으로 시작해 Codex, Cursor, Copilot, Gemini CLI, OpenCode, Devin, Trae, Kiro 등에서 쓸 수 있다. README 첫 문장부터 **"You just joined a new team. The codebase is 200,000 lines of code. Where do you even start?"** 다.

**동작** — Tree-sitter 결정적 파싱 + 전담 에이전트가 파일·함수·클래스·의존성을 노드로 뽑아 `.ua/knowledge-graph.json`을 만든다. `/understand`가 5개 에이전트를 돌리고, `/understand-domain`이 6번째(업무 도메인 뷰), `/understand-knowledge`가 7번째(위키 지식베이스)를 더한다.

| 명령 | 하는 일 |
| --- | --- |
| `/understand` | 전체 스캔 → 지식 그래프 생성 |
| `/understand-dashboard` | 클릭·검색 가능한 로컬 대시보드 |
| `/understand-onboard` | **신규 팀원용 온보딩 가이드 생성** |
| `/understand-diff` | 변경이 어디까지 영향을 주는지 |
| `/understand-explain <파일>` | 특정 파일 설명 |
| `/understand-chat` | 자연어 질의 |
| `/understand-domain` / `/understand-knowledge` | 업무 도메인 뷰 / 문서·위키 그래프 |

**설치**
```bash
/plugin marketplace add Egonex-AI/Understand-Anything
/plugin install understand-anything
/understand
```
Codex는 슬래시가 아니라 `$understand`로 부른다(README 명시).

**사내 활용 관점의 장단점**
- (+) 그래프가 **JSON 파일**이라 한 번 커밋하면 동료는 모델 없이 로컬 뷰어로 열람한다. 뷰어는 로컬 디스크를 read-only로 서빙하고 LLM을 호출하지 않는다 — 첫 주에 만든 산출물을 그대로 팀에 배포할 수 있다.
- (−) 첫 전체 분석은 토큰을 크게 쓴다(README가 직접 경고). 이후 실행은 변경 파일만 증분.
- (−) 사내 보안 정책상 모델 호출이 걸리면 Ollama 같은 로컬 모델로 초기화하는 경로가 README에 안내돼 있다.

### 2. codegraph — 100% 로컬, Rust 커널, 코드가 밖으로 나가지 않는 구조 맵

- 저장소: [colbymchenry/codegraph](https://github.com/colbymchenry/codegraph) · **MIT** · **79,576★** · Rust 커널 · npm `@colbymchenry/codegraph`
- 코드를 미리 인덱싱한 지식 그래프를 만들고 **코드가 바뀌면 자동 동기화**한다. Claude Code, Codex, Cursor, Gemini, OpenCode, Copilot, Kiro, Antigravity, Hermes 등 MCP 클라이언트에 붙는다.
- 지원 언어가 README 표로 명시돼 있다: TypeScript/JavaScript, Python, Go, Rust, Java, C#, PHP, Ruby, C/C++, Swift, Kotlin, Scala, Dart, Svelte, Vue, CUDA, Metal 등 20개 이상.
- **텔레메트리**: 익명 사용 통계만 보내고 **코드·경로·파일명·심볼명·쿼리·IP는 보내지 않는다**고 README에 적혀 있으며, `codegraph telemetry off` · `CODEGRAPH_TELEMETRY=0` · `DO_NOT_TRACK=1`로 끌 수 있다. 사내 코드에 쓰기 전에 이 스위치부터 끄는 게 맞다.
- Threads 후기(인용, @devkhpark 2026-05-16): 6개 코드베이스 평균 툴 호출 92% 감소, 탐색 속도 71% 향상. 개인 측정치이며 재현 보장은 없다.

### 3. Graphify — 코드·문서·ADR·PDF를 한 그래프로, 코드 파싱은 LLM 없이 로컬에서

- 저장소: [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) · **Apache-2.0** · **157,207★** · Python
- tree-sitter AST로 `calls`/`imports`/`inherits`/`mixes_in`을 약 40개 언어에서 로컬 해석한다. **코드 파싱 단계는 LLM을 쓰지 않는다.** 문서·PDF·이미지·영상은 선택한 백엔드로 의미 분석.
- 눈에 띄는 기능: `# NOTE:` / `# WHY:` 주석과 **ADR·RFC 인용을 1급 노드로 승격**해 코드와 연결한다. "왜 이렇게 짰는지"가 주석·결정문서에 남아 있는 레거시에서 특히 유용하다.
- Leiden 커뮤니티로 서브시스템을 나누고, 가장 많이 연결된 허브(README 표현으로 *god nodes*)를 뽑아준다.

```bash
uv tool install graphifyy     # PyPI 패키지명은 graphifyy(더블 y)
graphify install              # 쓰는 어시스턴트를 감지해 스킬 등록
# 어시스턴트 안에서
/graphify .
```
- 팀 저장소 단위 설치는 `graphify install --project` → `.claude/skills/graphify/SKILL.md` 등이 생성되고 커밋할 수 있다.
- 유료 앱(graphify.com)은 크로스 레포·Jira/Sentry 연동을 제공하지만, **오픈소스 CLI만으로 코드 구조 파악은 된다**.

### 4. repomix — 저장소를 AI가 먹기 좋은 파일 하나로

- 저장소: [yamadashy/repomix](https://github.com/yamadashy/repomix) · **MIT** · **29,620★** · Node
```bash
npx repomix@latest                       # 현재 폴더
repomix --remote yamadashy/repomix       # 원격 저장소
```
- `.gitignore`·`.ignore`·`.repomixignore`를 존중하고, **Secretlint**로 자격증명 형식 파일을 출력에서 제외한다. `--compress`는 Tree-sitter로 시그니처만 남겨 토큰을 줄인다. 파일별·전체 토큰 수를 미리 계산해 준다.
- 한계: 큰 저장소를 통째로 패킹하면 그 자체가 홍수다. **하위 폴더 단위로 패킹**하는 게 실무 요령(커뮤니티에서도 같은 지적이 반복된다).

### 5. gitingest — URL에서 `hub`를 `ingest`로 바꾸는 것만으로 끝

- 저장소: [coderamp-labs/gitingest](https://github.com/coderamp-labs/gitingest) · **MIT** · **16,221★** · Python
```bash
pip install gitingest      # 또는 pipx
gitingest https://github.com/owner/repo
```
- 로컬 디렉터리도 입력으로 받는다. 사설 저장소는 GitHub PAT가 필요하고, `pip install gitingest[server]`로 셀프호스팅 서버도 된다.
- repomix와 역할이 겹친다. **토큰 계산·시크릿 제외·압축까지 필요하면 repomix, 설치 없이 웹에서 한 번 훑을 때는 gitingest.**

### 6. code2prompt — Rust CLI, 템플릿 기반 프롬프트, 토큰 계산

- 저장소: [mufeedvh/code2prompt](https://github.com/mufeedvh/code2prompt) · **MIT** · **7,776★**
- 소스 트리 + 파일 내용을 하나의 마크다운으로 만들고, 템플릿으로 형식을 바꾸고, 토큰을 세고, `-c`로 클립보드에 바로 복사한다. `npx skills add mufeedvh/code2prompt --skill code2prompt`로 에이전트 스킬로도 설치된다(README 안내).

### 7. DeepWiki-Open — 저장소를 위키·다이어그램·코드맵으로 자동 문서화

- 저장소: [AsyncFuncAI/deepwiki-open](https://github.com/AsyncFuncAI/deepwiki-open) · **MIT** · **18,547★**
- GitHub·GitLab·Bitbucket 저장소를 받아 구조 분석 → 문서 → 다이어그램 → 탐색형 위키 → codemap(코드 중심 투어)을 만든다. **Docker/Helm으로 자체 호스팅**하고 모델 키(Helm 예시 기준 `GOOGLE_API_KEY`·`OPENAI_API_KEY`)를 넣는 구조.
- 같은 이름의 호스티드 **DeepWiki**(Devin)는 무료지만 저장소가 외부로 간다. 사내 코드에는 자체 호스팅 쪽이 맞다.

### 8. GitDiagram — 어떤 GitHub 저장소든 아키텍처 다이어그램 + 1분 해설 영상

- 저장소: [ahmedkhaleel2004/gitdiagram](https://github.com/ahmedkhaleel2004/gitdiagram) · **MIT** · **19,223★** · Next.js
- `gitdiagram.com/owner/repo` 또는 GitHub URL에서 `hub`를 `diagram`으로 바꾸면 된다. 사설 저장소는 헤더의 Private Repos에 GitHub 토큰을 넣어 연다. Mermaid 소스 복사·PNG 내보내기·1분 내레이션 영상.
- **원격 MCP**(`https://gitdiagram.com/mcp`, 키·로그인 없음)가 있어 Claude Code·Codex·Cursor에 바로 붙는다.
```bash
claude mcp add --transport http gitdiagram https://gitdiagram.com/mcp
```
- 로컬 실행은 Bun + Cloudflare R2 + Upstash Redis + 모델 키가 필요해 셋업이 무겁다. **빠른 조망용으로는 호스티드**, 사내 코드면 로컬 또는 반입 금지 판단이 먼저다.

### 9. CodeBoarding — 정적 분석으로 뽑은 컴포넌트 맵 + PR 단위 아키텍처 비교

- 저장소: [CodeBoarding/CodeBoarding](https://github.com/CodeBoarding/CodeBoarding) · **MIT** · **2,706★**
- 정적 분석으로 심볼·관계를 뽑고 LLM이 컴포넌트 이름·설명을 붙여 `analysis.json`, 중첩 컴포넌트 다이어그램, Mermaid/HTML/MDX 문서를 만든다. **PR 리뷰에서는 변경된 컴포넌트와 의존성 변화를 diff 옆에서** 보여준다(GitHub Action 분석이 선행돼야 함).
- 주의: 분석 과정에서 **코드 발췌가 설정한 모델 제공자로 전송된다**(README 명시). VS Code 확장과 웹 플랫폼이 있다.

### 10. Code-Graph-RAG — 모노레포를 그래프 DB에 넣고 자연어로 질의·수술 편집

- 저장소: [vitali87/code-graph-rag](https://github.com/vitali87/code-graph-rag) · **MIT** · **5,465★** · Python 3.12+
- Tree-sitter 파서에 컴파일러급 프론트엔드(libclang, `go/types`, Roslyn, javac, Jedi 등)와 런타임 trace를 겹쳐 그래프를 만든다. **기본 저장소가 임베디드 SQLite 파일**이라 DB 서버·Docker가 필요 없다(Memgraph/Neo4j는 선택).
```bash
uv tool install "code-graph-rag[treesitter-full,ast-grep,semantic]"
cgr start --update-graph     # 인덱싱
cgr start                    # 질의·편집
```
- Python·TypeScript·JavaScript·Rust·Go·Java·C/C++·C#·PHP·Lua·Dart·Julia·Lean 4 정식 지원. "이 함수 어디서 호출돼?"를 자연어 → Cypher로 바꿔 물어볼 수 있고, AST 단위 수술 편집과 diff 미리보기가 있다.

### 11. Serena — IDE급 심볼 탐색·리팩터링을 MCP 도구로

- 저장소: [oraios/serena](https://github.com/oraios/serena) · **31,973★** · 라이선스는 구성별: **SolidLSP MIT / Serena 앱 GPL-3.0-or-later**
- LSP 기반으로 심볼 찾기·참조 찾기·교차 파일 리네임·이동을 원자적 도구 호출로 처리한다. 2,000줄 파일을 통째로 읽히지 않고 한 함수만 고치게 만드는 쪽.
- GPL-3.0이므로 **사내 배포·수정 재배포 계획이 있으면 검토 필요**. 개인 개발 도구로 쓰는 건 문제되지 않는다.

### 12. PR-Agent — 과거 PR의 "왜"를 훑는 용도

- 저장소: [qodo-ai/pr-agent](https://github.com/qodo-ai/pr-agent) · **MIT** · **16,878★**
- 새 PR 설명·리뷰 자동화가 본업이지만, 온보딩 관점에서는 **기존 PR 본문을 요약·정리하는 데** 쓸 수 있다. self-host 가능.
- Git 커밋 로그 자체를 분석하는 도구는 따로 있다: [orhun/git-cliff](https://github.com/orhun/git-cliff)(Apache-2.0, 12,456★, Conventional Commits 기반 체인지로그), [erikbern/git-of-theseus](https://github.com/erikbern/git-of-theseus)(Apache-2.0, 2,971★, 저장소 성장 곡선). 둘 다 LLM 없이 "언제 무엇이 커졌는지"를 보여줘서 첫 주에 유용하다.

### 13. GitNexus — X에서 화제인 코드베이스 Graph RAG, 그러나 라이선스가 비상업용

- 저장소: [abhigyanpatwari/GitNexus](https://github.com/abhigyanpatwari/GitNexus) · **PolyForm Noncommercial 1.0.0** · **49,055★** · TypeScript · 마지막 푸시 2026-12-05
- 코드베이스를 심볼·호출·의존성·실행 흐름의 지식 그래프로 인덱싱하고, 코딩 에이전트의 **MCP 도구·CLI·웹 그래프 탐색기**로 쓴다. Node.js 22.18+(22.x) 또는 24.11+ 필요.

```bash
npx gitnexus analyze     # 인덱스 생성 + 에이전트 스킬 설치 + AGENTS.md/CLAUDE.md 작성
npx gitnexus setup       # Claude Code·Cursor·Codex 등 MCP 설정
npm install -g gitnexus  # 반복 사용 시
```
- 도구: `query`(코드·실행 흐름 찾기), `context`(심볼의 호출자·의존성), `impact`(변경 영향), `trace`(두 심볼 사이 경로), `detect_changes`(diff 영향), `rename`(시맨틱 리네임 미리보기·적용).
- `gitnexus serve`를 띄운 뒤 [gitnexus.vercel.app](https://gitnexus.vercel.app) 웹 UI로 인덱스를 탐색한다(재업로드·재인덱싱 없음).
- 지원 언어: C, C++, C#, COBOL, Dart, Go, Java, JavaScript, Kotlin, Objective-C, PHP, Python, Ruby, Rust, Swift, TypeScript, Vue, Zig(R 실험적).

> ⚠ **실무 제약 — 사내 업무에 그대로 쓰면 라이선스 위반**: PolyForm Noncommercial 1.0.0은 **개인·비상업 테스트만 무료**다. 회사 업무, 상업 프로젝트, 회사 코드베이스 분석에 쓰면 라이선스 조건을 벗어난다. 기능·스타 수만 보고 사내 도입을 정하면 안 되는 대표 사례. 집에서 개인 학습·사이드 프로젝트로 먼저 써 보고, 사내에는 MIT/Apache 대안(`codegraph`, `graphify`)을 쓴다.

### 14. claude-mem — 세션 사이에 "이 코드베이스에서 배운 것"을 기억시키는 플러그인

- 저장소: [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) · **Apache-2.0** · **121,793★** · TypeScript · 마지막 푸시 2026-12-05
- 에이전트가 세션에서 한 일을 관찰·압축해, 다음 세션에 관련 맥락만 다시 주입한다. Claude Code, Codex, Gemini, Copilot, OpenCode 등 지원. 온보딩 첫 주에 "어제 어디까지 봤고 무엇을 알아냈는지"가 세션마다 이어지는 용도다.

```bash
npx claude-mem install    # 설치 후 브라우저에서 에이전트·모델·통합 선택
# 또는 Claude Code 안에서
/plugin marketplace add thedotmack/claude-mem
/plugin install claude-mem
```
- 기억은 `~/.claude-mem`에 저장된다. 익명 사용 통계는 기본 켜짐이고 `npx claude-mem telemetry disable`로 끈다. 클라우드 동기화는 선택.

> ⚠ **실무 제약 — 세션 내용이 모델로 간다**: 관찰 내용을 AI로 압축하는 구조라, 사내 코드·대화 조각이 선택한 모델 경로(Anthropic 플랜, OpenRouter·Gemini 키, 호스티드 claude-mem observer)로 전송된다. 기억의 로컬 저장과 별개로 **압축 단계에서 내용이 나간다.** 사내 코드에 붙이기 전에 보안 정책과 모델 경로를 먼저 확인하고, 확인 전에는 개인 프로젝트에서만.

---

## ② 사내 메신저(Slack)·이슈/협업툴 히스토리

### 15. Slack 공식 MCP — 관리자 승인이 전제인 정식 경로

- 문서: [docs.slack.dev/ai/slack-mcp-server](https://docs.slack.dev/ai/slack-mcp-server/)
- 워크스페이스 관리자가 **MCP 클라이언트 통합을 승인·관리**한다. 공식 문서가 명시한 기능:
  - 메시지·파일 검색(날짜·사용자·콘텐츠 유형 필터), 사용자·채널 검색, **참여 채널 목록(공개·비공개·DM·그룹DM, 아카이브 포함)**
  - **채널 전체 히스토리 읽기**, **스레드 전체 읽기**, 메시지 전송·예약·초안
  - 캔버스 생성·읽기(markdown 내보내기), 사용자 정보, 리스트, 파일 업로드, 이모지
- 제약: "Slack Marketplace에 공개된 앱과 내부 앱만 MCP를 쓸 수 있고, 미등록 앱은 금지"라고 문서에 적혀 있다. **첫 주에 바로 못 쓴다 — 관리자 승인 요청이 선행**이다.

### 16. Slack MCP + Skills 플러그인 (Slack 공식 저장소)

- 저장소: [slackapi/slack-skills-plugin](https://github.com/slackapi/slack-skills-plugin) · **MIT** · **177★** · 마지막 푸시 2026-12-04
- Claude Code·Cursor에서 MCP 서버 설정과 Slack 스킬을 한 번에 설치하고, 첫 사용 때 OAuth로 인증한다. Antigravity·Codex 등은 **스킬만** 설치되고 MCP 연결은 안 된다(공식 문서 명시).
- 실무적으로는 "Slack 앱을 개발하는 사람"용 색이 강하다. 온보딩 목적이면 17·18번이 더 직접적이다.

### 17. korotovsky/slack-mcp-server — 봇 설치 없이도 되는 가장 기능 많은 Slack MCP

- 저장소: [korotovsky/slack-mcp-server](https://github.com/korotovsky/slack-mcp-server) · **MIT** · **1,913★** · Go
- Stdio/SSE/HTTP 전송, 프록시, DM·그룹DM, **스마트 히스토리(날짜 `1d`/`7d`/`1m` 또는 개수)**, 안 읽은 메시지 우선순위 정렬(DM > 파트너 채널 > 내부), 검색, 사용자·채널 캐시.
- 두 모드: **OAuth**(정식 토큰) 또는 **stealth**(권한·스코프·봇 설치 없이). 메시지 전송 도구(`conversations_add_message`)는 안전상 기본 비활성이고 환경변수로 켠다.
- 봇 토큰(`xoxb-`)으로는 `search.messages` API를 못 써서 검색 도구가 제한된다는 점도 README에 적혀 있다.

### 18. jtalk22/slack-mcp-server — "앱 설치·관리자 승인 없이" 읽기 전용으로 붙는 경로

- 저장소: [jtalk22/slack-mcp-server](https://github.com/jtalk22/slack-mcp-server) · **MIT** · **33★** · 마지막 푸시 2026-12-04
```bash
npx -y @jtalk22/slack-mcp --setup
claude mcp add slack -- npx -y @jtalk22/slack-mcp
npx -y @jtalk22/slack-mcp --read-only     # 읽기 전용 고정
npx -y @jtalk22/slack-mcp --doctor --security
```
- **Chrome에 로그인된 Slack 세션을 그대로** 쓴다. 앱 설치가 없어 워크스페이스 앱 슬롯을 쓰지 않고, 관리자 승인도 필요 없다. 안 읽은 메시지·스레드·검색·파일·"아침 3분 요약" 등 22개 도구.
- **반드시 알아야 할 위험**: README 스스로 "Enterprise Grid에서는 Slack이 자동화로 보이는 세션을 종료할 수 있으니 공식 MCP를 써라", "브라우저 세션 자동화는 본인과 워크스페이스의 사용 정책 판단"이라고 적는다. 즉 **회사 규정 확인 없이 사내 워크스페이스에 쓰면 안 된다.** 첫 주에는 개인 테스트·읽기 전용으로만.

### 19. slackdump — 관리자 없이 워크스페이스를 로컬 아카이브로

- 저장소: [rusq/slackdump](https://github.com/rusq/slackdump) · **AGPL-3.0** · **2,893★** · Go
- 공개·비공개 메시지, 스레드, 파일, 사용자, 이모지를 로컬로 덤프한다. 표준/ Mattermost 형식 Export 생성, **SQLite 아카이브**, 검색 모드, 이어받기(resume), 아카이브 병합·중복 제거, **로컬 MCP 서버(STDIO/HTTP)** 까지 있다.
- README 최상단 경고: 플랜·보안 설정에 따라 **Slack 보안 경고가 뜨거나 관리자에게 자동 접근 알림이 갈 수 있다.** Enterprise는 별도 문서(`doc/enterprise.md`)를 보라고 안내. AGPL이라 사내 서비스로 감싸 배포하면 소스 공개 의무가 걸린다 — 개인 열람용과 구분해야 한다.

### 20. slack-export-viewer — 공식 Export를 브라우저로 읽기

- 저장소: [hfaran/slack-export-viewer](https://github.com/hfaran/slack-export-viewer) · **MIT** · **1,138★** · Python
- Slack 관리자가 내려준 Export 폴더를 그대로 띄워 채널·스레드를 웹에서 읽는다. 19번으로 만든 아카이브를 Export로 변환해 여는 조합이 흔하다.

### 21. ClickUp 공식 MCP — 모든 플랜, 설치 없이 OAuth로

- 문서: [developer.clickup.com — ClickUp's MCP Server](https://developer.clickup.com/docs/connect-an-ai-assistant-to-clickups-mcp-server)
- 서버 URL `https://mcp.clickup.com/mcp`, **OAuth 2.1 + PKCE(S256)**, **"available on all plans"** 라고 명시돼 있다. 설치할 것이 없고, 기존 AI 어시스턴트가 연결을 알아서 처리한다.
- 공식 문서가 내세우는 용도: 태스크·리스트·폴더·문서 검색, **코멘트·채팅 스레드 요약과 액션 아이템 추출**, 타임트래킹, 상태 리포트 생성. → "지난 6개월 이 태스크에서 무슨 일이 있었나"를 물어보는 용도에 정확히 맞는다.
- 레이트리밋은 워크스페이스 플랜과 **Everything AI 애드온** 구매 여부에 따라 다르다(문서 명시).

### 22. hauptsacheNet/clickup-mcp — API 키로 로컬에서, 코멘트·이미지까지 문맥으로

- 저장소: [hauptsacheNet/clickup-mcp](https://github.com/hauptsacheNet/clickup-mcp) · **MIT** · **50★** · TypeScript
- 공식 MCP와의 차이를 README가 표로 정리해 뒀다: 로컬 npm 설치 + API 키 인증, **코멘트·상태 이력·인라인 이미지까지 한 번에** 가져오는 태스크 문맥, `read-minimal` 모드, 로컬 파일 경로를 그대로 첨부. 공식은 원격·OAuth·채팅/Connected Search 지원.
- **주의**: 같은 계열에서 가장 유명한 `taazkareem/clickup-mcp-server`는 2026년 **유료(Premium)로 전환**됐다. 무료가 아니어도 인기 도구라 바로 아래 23번에 위험과 함께 넣었다.

### 23. taazkareem/clickup-mcp-server — 가장 유명했던 ClickUp MCP, 2026년 유료 전환

- 저장소: [taazkareem/clickup-mcp-server](https://github.com/taazkareem/clickup-mcp-server) · **Proprietary(비공개 소스)** · **55★**(README 기준 이전 공개 저장소에서 460+★) · TypeScript/Docker · 마지막 푸시 2026-12-01
- 기능 폭은 이 목록에서 가장 넓다: 다중 워크스페이스, OAuth 2.1 또는 API 키/Team ID, 태스크 CRUD·이동·중복·의존성, 체크리스트·스프린트·커스텀 필드·태스크 템플릿, 타임트래킹, ClickUp Docs, 코멘트·채팅(DM 포함), Goals/Key Results, 뷰, 워크스페이스 ACL. 이 중 150개 도구가 유료 티어.
- 설치: npm `@taazkareem/clickup-mcp-server`. 인증은 OAuth 2.1(권장) 또는 API 키.

> ⚠ **실무 제약 — 무료가 아니다**: 2026년 오픈소스에서 유료 모델로 전환했다. README 기준 **월 $9 / 연 $59 / 평생 $119**(3대 기기 활성화), 라이선스는 Proprietary. 회사에서 쓰려면 **비용 결재가 먼저**고, 무료로 가려면 ClickUp 공식 MCP(21번)나 `hauptsacheNet/clickup-mcp`(22번, MIT)를 쓴다.

### 24. Notion Remote MCP — 공식은 이제 호스팅 쪽

- 문서: [developers.notion.com/docs/mcp](https://developers.notion.com/docs/mcp)
- **OAuth + 사용자별 기존 권한 존중 + 시맨틱 검색 + 마크다운 페이지 읽기·편집**. 토큰 발급·JSON 설정·페이지 공유·로컬 서버 유지가 필요 없다.
- 기존 로컬 구현 [makenotion/notion-mcp-server](https://github.com/makenotion/notion-mcp-server)(MIT, 4,738★)는 README 첫머리에 **"더 이상 적극적으로 유지보수하지 않으며 Remote MCP를 쓰라"**고 공지돼 있다. 사내에 Notion이 있다면 로컬 서버를 새로 깔 이유가 없다. 그래도 인기 도구라 25번에 위험과 함께 남겨 둔다.

### 25. makenotion/notion-mcp-server — 공식 저장소지만 유지보수 중단

- 저장소: [makenotion/notion-mcp-server](https://github.com/makenotion/notion-mcp-server) · **MIT** · **4,738★** · TypeScript · 마지막 푸시 2026-10-29
- Notion API를 MCP로 감싼 로컬 서버. API 토큰 + JSON 설정으로 붙고, 검색은 키워드 방식이며 페이지 읽기·편집 도구 2종을 제공한다. 2.0.0에서 Notion API 2025-09-03으로 옮기는 호환 변경이 있었다.

> ⚠ **실무 제약 — 더 이상 관리되지 않는다**: README 첫머리에 "**no longer actively maintained or supported**", "**may sunset this local MCP server repository in the future**", "Issues and PRs are not actively monitored"라고 공지돼 있다. Notion API 변경·보안 패치가 반영되지 않을 수 있으므로, 새로 붙일 거라면 **24번 Notion Remote MCP**를 쓴다. 외부 호스팅을 쓸 수 없는 망이 아니라면 로컬 서버를 고를 이유가 없다.

### 26. mcp-atlassian — Jira·Confluence를 쓰는 회사라면

- 저장소: [sooperset/mcp-atlassian](https://github.com/sooperset/mcp-atlassian) · **MIT** · **6,186★** · Python
- Jira/Confluence **Cloud와 Server/Data Center** 둘 다 지원, API 토큰 또는 PAT. `uvx mcp-atlassian`. 지금 회사는 ClickUp이라 당장은 필요 없지만, 계열사·협업사가 Jira를 쓰면 이게 표준이다.
- Linear를 쓴다면 [jerhadf/linear-mcp-server](https://github.com/jerhadf/linear-mcp-server)(MIT, 348★).

---

## ③ 코드 + 메신저 + 문서를 한데 묶는 사내 지식·온보딩

### 27. Onyx — Glean의 무료 오픈소스 대안, 셀프호스팅

- 저장소: [onyx-dot-app/onyx](https://github.com/onyx-dot-app/onyx) · **33,672★** · 라이선스: `ee/` 디렉터리 밖은 **MIT Expat**, `ee/`는 Onyx Enterprise License
- README 표현 그대로 "the knowledge/context layer for your team and AI agents". **50개 이상 앱**을 인덱싱하고, 셀프호스팅·air-gap 배포에서 인덱스·DB·처리·임베딩·LLM을 모두 사내에 둘 수 있다.

**커넥터 확인** — 저장소 `backend/onyx/connectors` 디렉터리를 직접 조회해 확인한 것(2026-12-05): `slack`, `clickup`, `github`, `gitlab`, `jira`, `confluence`, `notion`, `google_drive`, `sharepoint`, `onedrive`, `outlook`, `linear`, `discord`, `asana`, `airtable`, `hubspot`, `gmail`, `imap`, `file`, `mediawiki`, `outline`, `slab`, `guru`, `fireflies`, `gong`, `bitbucket`, `dropbox`, `box`, `coda` 등. **회사가 쓰는 Slack·ClickUp·GitHub 세 축이 한 제품 안에 다 있다.**
- 접근 경로: 웹/데스크톱 앱, **Slack·Discord 봇**, **MCP 서버**(Claude Code·Codex·Cursor에서 사내 컨텍스트 질의), Chrome 확장, 임베드 위젯. MCP 쪽 답변도 질문자와 같은 권한 필터를 적용한다고 README에 적혀 있다.
- 배포: Docker/Kubernetes/Helm/Terraform. **Standard**(커넥터 동기화·벡터+키워드 인덱스·워커)와 **Lite**(1GB 미만, 문서 인덱싱 불가) 두 모드.
- 판단: 기능은 정확히 원하는 그림이지만, **개발팀 4명 규모에 인덱싱 워커·벡터DB·임베딩 모델을 운영하자고 제안하는 건 별개의 설득 문제**다. 입사 초반에 밀어붙일 카드가 아니라, 팀이 "문서·슬랙 검색이 안 된다"고 말할 때 꺼낼 카드.

### 28. Khoj — 개인용 제2의 뇌, 셀프호스팅

- 저장소: [khoj-ai/khoj](https://github.com/khoj-ai/khoj) · **AGPL-3.0** · **38,350★** · Python
- 문서(PDF·마크다운·Notion·Word·org-mode)와 웹에서 답을 찾고, 로컬/온라인 LLM을 골라 쓴다. 브라우저·Obsidian·Emacs·데스크톱·폰·WhatsApp에서 접근. 에이전트·자동화(뉴스레터, 알림)를 만들 수 있다.
- **개인 지식 정리**에는 좋지만, 사내 Slack·ClickUp 히스토리를 자동으로 끌어오는 팀 단위 도구는 아니다. AGPL이라 사내 서비스화에는 검토가 필요.
- 같은 팀이 만든 [Pipali](https://github.com/khoj-ai/pipali)(컴퓨터에서 도는 AI 동료)도 README에서 소개된다.

### 29. (참고) 코드+Slack을 직접 잇는 소규모 구현들

- [copypastedeveloper/slackode](https://github.com/copypastedeveloper/slackode) · **MIT** · **3★** — Slack 봇이 저장소를 클론해 OpenCode로 코드를 탐색하고, 출처를 붙여 답한다. 스레드 문맥·파일 첨부·`code ` 세션 후 PR 생성, **규칙·결정·정정을 기억하는 메모리**까지. 스타 3개짜리 소규모 프로젝트라 그대로 도입할 물건은 아니지만, **"Slack에서 코드에 물어보기" 구조의 참고 구현**으로 값이 있다.
- 한국 사례: 마카롱팩토리 기술블로그 「코드베이스를 아는 AI 동료를 활용하는 법」(2026-03-25, https://mycle.tech/blog/mycle-codebase-ai-colleague-usage) — 입사 1달 차에 서버 코드베이스 RAG MCP("서버 집사")를 만들어 **매일 새벽 재임베딩**, 이후 Slack 인턴 앱으로 비개발자도 질의하게 확장. 코드베이스를 AI에 넘기는 결정은 OpenAI API 입출력이 학습에 쓰이지 않는다는 정책 확인으로 정당화했다고 적었다. → **"첫 달에 만들 수 있는 산출물"의 현실적인 상한선**을 보여주는 사례.

---

## ④ 보안 체크리스트 — 사내 코드·메신저를 어디까지 보낼 것인가

첫 출근 전에 정해 둘 것. 이건 도구 선택보다 중요하다.

| 질문 | 확인할 것 |
| --- | --- |
| 코드가 외부 모델로 가는가 | Understand Anything 첫 스캔, CodeBoarding 설명 생성, GitDiagram·DeepWiki 호스티드, Onyx 인덱싱, claude-mem 관찰 압축 → **코드·문서 텍스트가 모델/임베딩 provider로 간다**(Onyx는 임베딩·LLM 모두 로컬로 두는 구성이 가능). 로컬 모델(Ollama) 또는 완전 로컬 파싱 도구로 대체할 수 있는지 먼저 본다. |
| 완전 로컬인가 | `codegraph`(파싱 로컬, 익명 통계 opt-out), `graphify`(코드 파싱 로컬), `code-graph-rag`(임베디드 DB), `repomix`/`gitingest`(파일 생성까지 로컬), Understand Anything **뷰어**(열람만, LLM 호출 없음) |
| Slack 접근이 관리자에게 보이는가 | slackdump는 **보안 경고·관리자 알림 가능성**을 README가 직접 경고. jtalk22도 Enterprise Grid에서 세션 종료 가능성을 명시. → 사내 워크스페이스에는 **규정 확인 전 금지**, 개인 테스트만. |
| 정식 승인 경로는 무엇인가 | Slack 공식 MCP(관리자 승인) / ClickUp 공식 MCP(모든 플랜, OAuth) / Notion Remote MCP(OAuth·권한 존중). **정식 경로가 있으면 그걸 쓴다.** |
| 라이선스가 사내 사용·배포에 맞는가 | Serena(GPL-3.0), Khoj·slackdump(AGPL-3.0) → 사내 서비스로 감싸 배포하면 소스 공개 의무. Onyx(`ee/` 별도 라이선스), GitNexus(**PolyForm Noncommercial — 회사 사용 불가**), taazkareem(**Proprietary·유료**) |
| 유지보수가 살아 있는가 | `makenotion/notion-mcp-server`는 **유지보수 중단·선셋 가능** 공지. 인기 도구라도 README 첫머리의 공지를 확인하고, 대체 정식 경로(Remote Notion MCP)가 있으면 그쪽을 쓴다. |

> **⚠ 인기 도구 3개의 실무 함정 — 목록에 넣되 위험을 먼저 본다**
> - **GitNexus**(49,055★) — **PolyForm Noncommercial 1.0.0**. 개인·비상업 테스트만 무료, **회사 업무·상업 프로젝트에 적용하면 라이선스 위반**. 개인 학습용으로만.
> - **taazkareem/clickup-mcp-server** — 2026년 **유료 전환**(월 $9 / 연 $59 / 평생 $119, Proprietary). **무료로 쓸 수 없고 비용이 발생**한다. 회사 결재 없이 붙이면 안 된다.
> - **makenotion/notion-mcp-server** — README에 **유지보수 중단·선셋 가능** 공지. Notion API 변경·보안 패치가 안 될 수 있으니 Remote Notion MCP를 쓴다.
>
> **⚠ 브라우저 세션·토큰 추출 방식 Slack 도구** (`jtalk22/slack-mcp-server`, `rusq/slackdump`, `korotovsky/slack-mcp-server`의 stealth 모드)
> 관리자 승인 없이 바로 붙는다는 점이 장점이자 위험이다. README들이 직접 경고하듯, Enterprise Grid·보안 설정에 따라 **관리자에게 접근 알림이 가거나 세션이 강제 만료**될 수 있고, 사내 보안 규정상 **승인 없는 메신저 데이터 반출**로 문제가 될 수 있다. 첫 주에는 개인 계정·개인 워크스페이스로만 테스트하고, 사내 워크스페이스에는 관리자 승인(Slack 공식 MCP) 전 붙이지 않는다.

---

## ⑤ 첫 주 실행 순서 (첫 출근 주 기준)

**Day 1 — 계정·권한 받은 직후**
1. ClickUp 공식 MCP를 개인 Claude Code/Codex에 붙인다(OAuth, 모든 플랜).
   ```bash
   claude mcp add --transport http clickup https://mcp.clickup.com/mcp
   ```
2. 물어볼 것: "최근 6개월 동안 이 워크스페이스에서 가장 많이 바뀐 리스트 5개와, 각 리스트에서 마지막으로 논의가 멈춘 태스크는?" → **어디가 뜨거운지**부터 파악.
3. Slack 공식 MCP는 관리자 승인이 필요하니, 팀장·CTO에게 **승인 요청 문안**을 준비해 둔다(무엇을·왜·읽기 전용으로). 승인 전에는 사내 워크스페이스에 로컬 세션 MCP를 붙이지 않는다.

**Day 2~3 — 코드**
```bash
git clone <사내 리포>
# codegraph: npm @colbymchenry/codegraph — 설치 명령은 저장소 README "Get Started" 참고
#           (Node.js 없이 OS별 빌드를 받는 원라이너 설치를 안내한다)
codegraph telemetry off               # 사내 코드 전에 익명 통계부터 끈다
```
- GitNexus를 이미 써 봤다면 **개인 학습용으로만** 유지한다. 사내 코드베이스에는 라이선스 때문에 쓰지 않는다(13번).
- 로컬 그래프로 구조를 훑고, 같은 리포에 `/understand`를 돌려 `.ua/knowledge-graph.json` + `/understand-onboard` 온보딩 초안을 만든다.
- **첫 주 기여물 = 온보딩 문서**. "내가 이해한 구조"를 팀에 검토받는 것이 가장 빠른 검증이자 신뢰 형성이다. (모델 호출이 보안상 걸리면 codegraph 단독 + 수기 문서로.)

**2주차 이후**
- 팀이 "여기 왜 이렇게 되어 있냐"를 반복해서 묻는다면 → **Onyx 셀프호스팅 제안**의 근거가 모인 시점이다. Slack·ClickUp·GitHub를 한 인덱스로 묶고 MCP로 Claude Code에서 질의하는 그림.
- 개인 지식은 Khoj로 따로 굴려도 된다.

---

## 확인하지 못한 것 / 한계

- **회사 Slack 플랜과 관리자 승인 가능 여부**는 확인하지 않았다. 무료 플랜은 히스토리 90일·앱 10개 제한이 있어 도구 선택이 달라진다(그 제약은 jtalk22 README가 자체 비교표로 정리해 둔 것).
- **ClickUp 워크스페이스의 애드온(Everything AI) 여부**에 따라 MCP 레이트리밋이 다르다. 공식 문서가 그렇게 명시하지만 구체 수치는 플랜별 문서를 봐야 한다.
- Onyx 커넥터의 **존재**는 저장소 디렉터리로 확인했지만, 사내 ClickUp 플랜에서 API 권한이 실제로 열리는지는 미확인.
- 스타 수는 2026-12-05 GitHub API 값이다. AI 스킬 계열은 며칠 단위로도 크게 움직이므로 **나중에 읽을 때는 다시 확인**해야 한다.
- X·Threads 인용은 개인 후기다. 특히 "툴 호출 92% 감소" 같은 수치는 그 사람 환경의 측정치이고 재현 보장이 없다.
- 일부 도구(Understand Anything, codegraph, graphify)는 **모델·에이전트 세션 안에서** 쓰는 것을 전제한다. Claude Code나 Codex 구독이 없으면 CLI만으로는 제 기능이 안 나온다.
- taazkareem의 가격(월 $9·연 $59·평생 $119)은 2026-12-05 README 기준이라 바뀔 수 있다. GitNexus의 "상업 사용" 범위 해석은 최종적으로 법무 판단이 필요하다.
- GitNexus 웹 UI의 AI 채팅이 어떤 모델을 쓰는지는 README만으로 확인하지 못했다. 사내 코드에 붙일 때는 이 경로부터 확인해야 한다.
- claude-mem은 설치 시 모델 제공자 선택과 호스티드 메모리 가입 흐름이 있어, 실제 데이터 경로는 설치 화면에서 고른 구성에 따라 달라진다.

---

## 출처

**저장소(모두 2026-12-05 `gh` API로 스타·라이선스·푸시 확인)**
- https://github.com/Egonex-AI/Understand-Anything · https://github.com/colbymchenry/codegraph · https://github.com/Graphify-Labs/graphify
- https://github.com/yamadashy/repomix · https://github.com/coderamp-labs/gitingest · https://github.com/mufeedvh/code2prompt
- https://github.com/AsyncFuncAI/deepwiki-open · https://github.com/ahmedkhaleel2004/gitdiagram · https://github.com/CodeBoarding/CodeBoarding
- https://github.com/vitali87/code-graph-rag · https://github.com/oraios/serena · https://github.com/qodo-ai/pr-agent
- https://github.com/korotovsky/slack-mcp-server · https://github.com/jtalk22/slack-mcp-server · https://github.com/slackapi/slack-skills-plugin
- https://github.com/rusq/slackdump · https://github.com/hfaran/slack-export-viewer · https://github.com/hauptsacheNet/clickup-mcp
- https://github.com/makenotion/notion-mcp-server · https://github.com/sooperset/mcp-atlassian · https://github.com/jerhadf/linear-mcp-server
- https://github.com/onyx-dot-app/onyx · https://github.com/khoj-ai/khoj · https://github.com/copypastedeveloper/slackode
- https://github.com/abhigyanpatwari/GitNexus (PolyForm Noncommercial — 사내 사용 불가)
- https://github.com/taazkareem/clickup-mcp-server (Proprietary — 유료) · https://github.com/thedotmack/claude-mem (Apache-2.0)

**공식 문서**
- Slack MCP server: https://docs.slack.dev/ai/slack-mcp-server/ · Slack Skills Plugin: https://docs.slack.dev/ai/slack-skills-plugin/
- ClickUp MCP: https://developer.clickup.com/docs/connect-an-ai-assistant-to-clickups-mcp-server
- Notion Remote MCP: https://developers.notion.com/docs/mcp

**커뮤니티(X·Threads)**
- @tingshuonilaig2 (2026-12-04) gitingest로 리뷰·온보딩 전 코드베이스 한 번에 훑기 — https://x.com/tingshuonilaig2/status/2128828401243086951
- @MarcusLee0619 (2026-12-01) repomix 29,537★, "큰 코드베이스는 하위 폴더만 패킹하라" — https://x.com/MarcusLee0619/status/2127856761587540172
- @sketch942001 (2026-11-28) Understand Anything 94.7k★, Tree-sitter+7 에이전트, 토큰 소모 경고 — https://x.com/sketch942001/status/2126518519286173899
- @chnqfn212928 (2026-12-02) Understand Anything 설치·스킬 목록 정리 — https://x.com/chnqfn212928/status/2127972667982590326
- @BIGBULLapp (2026-12-01) Slack 공식 플러그인 설치법 — https://x.com/BIGBULLapp/status/2127873180383805816
- @hansvdb (Threads, 2026-01-20) MCP로 Slack·Linear·Figma를 붙여 회사 파악용 치트시트를 만들고 에이전트 스킬로 굳힌 사례 — https://www.threads.com/@hansvdb/post/DTwb-djFSJs
- @devkhpark (Threads, 2026-05-16) CodeGraph 로컬 인덱싱·툴 호출 감소 후기 — https://www.threads.com/@devkhpark/post/DYahAUKjvDb
- @think.5x (Threads, 2026-06-17) graphify 설치·MCP 서버 모드로 팀 공유 — https://www.threads.com/@think.5x/post/DZrfS7YExtQ
- @Motion_Viz (2026-12-02) 에이전트 스택 정리에서 claude-mem 12만★ 언급 — https://x.com/Motion_Viz/status/2128040724293640318
- 마카롱팩토리 기술블로그 (2026-03-25) 코드베이스 RAG MCP + Slack 인턴 앱 — https://mycle.tech/blog/mycle-codebase-ai-colleague-usage
