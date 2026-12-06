---
image: "https://flylikeb.github.io/archive/assets/covers/agent-workflows.webp"
title: "영상·3D·UI를 에이전트 손에 쥐여주는 세 가지 — fframes · Forma · OpenUI (2026-12-07)"
archive_category: agent-workflows
date: 2026-12-07
summary: "코드로 영상(fframes)·3D 모델(Forma)·UI(OpenUI)를 에이전트가 직접 만들고 스스로 검사하게 하는 2026-12-07 급상승 도구 3종 — 저장소·라이선스·설치 명령·주의점."
tags: ["AI 에이전트", "영상 렌더링", "3D 모델링", "생성형 UI", "오픈소스"]
---

# 영상·3D·UI를 에이전트 손에 쥐여주는 세 가지 — fframes · Forma · OpenUI (2026-12-07)

- **무엇을 정리했나**: 2026-12-05~12-07 사이 GitHub 트렌딩과 X에서 반복해서 보인, "에이전트가 결과물을 직접 만들고 검사하는" 도구 3종. 공통점은 ① 결과물이 코드/구조로 남고 ② 에이전트용 스킬이나 MCP를 같이 배포하며 ③ 사람이 눈으로만 확인하던 것을 명령으로 확인할 수 있게 만든다는 점이다. 영상은 `fframes`, 3D 모델은 `Forma`, 화면(UI)은 `OpenUI`다.
- **확인 시각**: 2026-12-07 08:21 (KST). 아래 스타 수·포크 수·라이선스·최근 푸시·생성일은 모두 같은 시각 `gh api`로 직접 읽은 값이다. 설치 명령은 각 저장소 README에서 옮겼고, 패키지 버전은 crates.io·npm 레지스트리에서 확인했다.
- **표기**: **저장소 주장**은 README·릴리스에 적힌 값, **제3자 확인**은 다른 사람이 직접 돌려 본 게시물, **직접 확인**은 이 글에서 API·레지스트리로 확인한 값이다. 셋을 섞지 않았다.
- **성격**: 순위나 통계가 아니다. 48시간 안에 여러 게시물·트렌딩 목록에 오른 것 중, 백엔드·프론트·3D/게임·1인 개발에 실제로 붙여 볼 만한 것만 골랐다.

---

## 1. 한 줄 결론

- 세 도구의 방향이 같다. **"모델이 만든 결과물을 모델이 검사할 수 있게"** 만든다. fframes는 프레임이 SVG 트리라 코드로 확인되고, Forma는 기하 검사(`inspect`·`lint`)를 제공하며, OpenUI는 Zod로 정의한 컴포넌트 밖의 출력을 렌더 단계에서 막는다.
- **영상 자동화**면 fframes, **로우폴리 소품·GLB 생성**이면 Forma, **AI가 그리는 화면(대시보드·폼·표)** 이면 OpenUI가 먼저다.
- 라이선스가 갈린다. **Forma만 GPL-3.0**이고, 나머지 둘은 MIT다. 제품에 넣을 생각이면 이 차이를 먼저 본다.
- 셋 다 **벤치마크 수치가 제작자 측정값**이다. "30배 빠름", "77~89배 빠름", "토큰 52.8% 절감"은 각 저장소가 자기 조건에서 잰 값이고, 독립 재현은 OpenUI 하나만 확인됐다.

| | fframes | Forma | OpenUI |
|---|---|---|---|
| 만드는 것 | 영상(mp4) | 3D 폴리곤 모델(GLB·STEP·3MF) | 모델이 스트리밍하는 UI |
| 언어·형태 | Rust 라이브러리 + 에이전트 스킬 | Rust CLI + WASM + MCP | TypeScript 라이브러리 + 에이전트 스킬 |
| 스타 (12-07 08:21) | 6,065 | 11,164 | 19,235 |
| 라이선스 | MIT | **GPL-3.0** | MIT |
| 저장소 생성 | 2021-11-22 | 2026-12-02 (5일 차) | 2024-12-02 |
| 최근 푸시 | 2026-12-06 | 2026-12-06 | 2026-12-06 |
| 한 줄 위험 | "30배"는 저자 주장, Rust 필요 | GPL 전염·0.4.x 스펙 변동 | 스캐폴드 데모가 API 키 없으면 500 |

---

## 2. fframes — 영상은 코드로, 반복 포맷은 배치로

**저장소**: https://github.com/dmtrKovalenko/fframes · **문서/사이트**: https://fframes.studio

### 2-1 무엇인가

- Rust로 영상을 렌더링하는 프레임워크다. README 첫 줄이 "**Video vibe coding framework that is actually fast**"다. 매 프레임을 SVG 트리로 만들고(`svgr!` 매크로), 타임라인에 따라 속성만 바꿔 가며 렌더한다. 영상 편집기가 아니라 **영상 생성기**다.
- 에이전트용 스킬을 같이 배포한다. README의 시작 안내가 "좋아하는 AI 에이전트에게 스킬을 주고 만들고 싶은 것을 시킨 뒤 반복하라"로 시작한다.

### 2-2 규모·상태 (직접 확인)

| 항목 | 값 |
|---|---|
| 스타 / 포크 | 6,065 / 182 |
| 라이선스 | MIT |
| 언어 | Rust |
| 저장소 생성 | 2021-11-22 |
| 최근 푸시 | 2026-12-06 22:57 UTC |
| 최신 안정판 | crates.io `fframes` 1.4.2 (1.4.3-rc.11 프리릴리스) |
| 내려받기 | crates.io 누적 58,712회, 최근 21,295회 |
| 최근 릴리스 | GitHub `v1.4.2` (2026-12-03) |

- 12-06 하루 X의 GitHub 트렌딩 정리 여러 개에 **하루 +512~552 스타**로 올랐다. 저장소가 2021년에 만들어졌으니 신생 프로젝트는 아니고, 이번 주에 다시 주목받은 쪽이다.

### 2-3 무엇이 되나

- **한 파일이 한 영상**: `impl Video`에 `FPS`, `WIDTH`, `HEIGHT`, `duration()`, `audio()`, `render_frame()`을 구현한다. 화면은 `svgr!` 안의 SVG, 움직임은 `timeline!` + `Transform::translate` + `Easing`으로 적는다.
- **미리보기**: `cargo run --release -- preview`로 타임라인 창이 뜬다. 필름스트립 드래그, 씬 마커 클릭, `[` `]` 씬 이동, `,` `.` 프레임 이동, `Space` 재생. 세로 영상은 창 왼쪽에 붙는다.
- **템플릿**: `cargo fframes new`에 `--template single-scene|multi-scene`, `--format landscape|portrait|square|uhd`, `--fps`, `--title`, `--backend`를 준다. 세로(portrait)·정방형은 릴스·카드뉴스용으로 바로 쓸 수 있는 규격이다.
- **예제가 곧 레퍼런스**: 저장소 `examples/`에 128초 런치 영상(`fframes-intro`), 3D 모니터 안에 SVG UI를 넣은 `svg-in-3d`, GPU 셰이더 18개를 쓴 `shader-mode`, 자막 프리셋 `captions`, 오디오 시각화 `audio-announce`, 틱톡형 세로 영상 `tiktok`, 로우폴리 아트 스트레스 테스트 `low-poly-art` 등이 있다. "훔쳐 쓰라"고 README가 직접 적었다.
- **배치**: 컨퍼런스 스플래시 화면을 강연마다 한 장씩 렌더하는 예제(`conference-splash-screen`)처럼, 같은 포맷에 데이터만 바꿔 여러 개를 뽑는 작업이 원래 목적에 가깝다.

### 2-4 설치

```sh
# 에이전트에게 맡길 때 (권장 경로)
npx skills add https://fframes.studio

# 직접 쓸 때
cargo install --locked cargo-fframes
cargo fframes new my-video
cd my-video && cargo run --release -- preview
```

**요구 사항**(README):
- Rust 툴체인. 편집기까지 만질 때만 Node.js.
- FFmpeg의 libav를 정적으로 링크한다. 시스템 인코더(x264·x265 등)는 별도로 설치돼 있어야 한다.
- macOS·Linux(arm64·x86_64)는 첫 빌드에 미리 빌드된 Skia·FFmpeg를 받아 1분 안쪽. 그 밖의 타깃이나 `FFMPEG_FORCE_BUILD=1`이면 소스 컴파일로 최대 20분.
- `--backend cpu` 템플릿은 Skia를 빼서 가볍지만 `preview` 명령이 없다.

### 2-5 왜 쓸 만한가

- 릴스·카드뉴스처럼 **포맷이 정해진 영상을 데이터만 바꿔 여러 개** 뽑는 일에 맞는다. 캔버스에서 손으로 만드는 것보다 수정·재생성이 싸다.
- 결과물이 Rust 코드라 Git에 남고, 에이전트가 "자막 위치 3px", "이 구간 0.2초 늘려"를 코드 수정으로 처리할 수 있다.
- 자막·오디오 시각화·Lottie·셰이더가 기본 예제로 들어 있어, 별도 모션 그래픽 툴 없이 한 파이프라인에서 끝난다.

### 2-6 주의점

- **"Remotion보다 30배 이상 빠르다"는 저장소 주장**이다. 조건을 통제한 독립 비교는 찾지 못했다. 내 소재·코덱으로 직접 재봐야 한다.
- **Rust가 필요하다.** "에이전트가 코드를 쓴다"는 전제라, 결과 코드 검수와 렌더 결과 확인은 사람 몫이다. 영상 편집기처럼 타임라인을 손으로 만지는 도구가 아니다.
- Windows는 미리 빌드된 라이브러리가 없어 소스 빌드로 간다. 캐시한 빌드를 다른 CPU에서 돌리면 `SIGILL`이 날 수 있어 `build-portable` 기능을 쓰라고 README가 경고한다.
- 미리보기는 Skia GPU를 쓴다. 원격·헤드리스 서버에서는 `frame` 명령으로 프레임만 뽑는 쪽이 안전하다.

---

## 3. Forma — Blender를 열지 않고 GLB를 뽑는 1.7MB 엔진

**저장소**: https://github.com/wrong-nebula/forma

### 3-1 무엇인가

- "AI 에이전트를 위한 **순수 Rust 헤드리스 3D 폴리곤 모델링 엔진**"이다. CLI·WASM·MCP 서버를 한 저장소에 묶었고, 네이티브 바이너리가 약 1.7MB, WASM이 약 0.8MB다.
- 겨냥하는 대상이 분명하다. **헤드리스 Blender + `bpy` 스크립트**를 대체하는 것. README 표의 비교 대상이 "Stock Headless Blender 5.3 (`bpy`)"다.
- 모델링은 `Forma-Pipe`라는 선언형 파이프 언어로 한다. 예: `flange = box(4, 2, 0.4) | cut(cyl(0.5, 1))`. 정점 번호 대신 `top_rim`, `vertical`, `bottom_rim` 같은 의미 셀렉터를 쓴다.

### 3-2 규모·상태 (직접 확인)

| 항목 | 값 |
|---|---|
| 스타 / 포크 | 11,164 / 898 |
| 라이선스 | **GPL-3.0** |
| 언어 | Rust |
| 저장소 생성 | 2026-12-02 (확인 시점 5일 차) |
| 최근 푸시 | 2026-12-06 19:17 UTC |
| 최신 릴리스 | `v0.4.5` (2026-12-04) |
| npm | `forma-3d` 0.4.5 |

- 12-06 하루 **+2,038 스타**라는 집계가 있었고, 여러 게시물이 "생후 4~5일 만에 1만 스타"를 언급했다. 화제성과 별개로 **아직 0.x**라는 점을 같이 봐야 한다.

### 3-3 무엇이 되나

- **기하**: 박스·실린더 같은 기본체, 불리언(`cut`), 베벨, 셸/솔리디파이, Catmull-Clark 서브디비전, `loft`, `pipe`, 나선 `thread`, `sweep`, `text3d`, 선형·방사 패턴. 워터타이트 매니폴드를 표방한다.
- **검사**: `clearance(a, b)`로 3D 간격, `section(part, z)`로 단면, `features(part)`로 평면·보어·대칭·벽 두께(`min`/`p01`/`med`), `lint`로 조립품 접촉 그래프(`INTERSECTING`·`CONTACT`·`NEAR_GAP`·`DISJOINT`)를 본다. 에이전트가 "만들고 → 재고 → 고치는" 루프를 돌 수 있게 한 부분이 핵심이다.
- **출력**: GPU 없이 4면(`quad`) 또는 단면 스튜디오 PNG(대략 20~75KB, 2.8ms 안쪽), 치수가 들어간 SVG 도면, GLB(PBR·UV), OBJ, STL, 3MF, STEP AP214. 가져오기는 GLB·OBJ·STL. 단위는 `units("mm")`처럼 선언한다.
- **에이전트 연결**: MCP 도구 4개(`eval`·`inspect`·`tx`·`export`)가 스키마 합계 900 o200k 토큰이라고 README가 적는다. `docs/agent-setup.md`를 읽고 설치하게 하는 프롬프트와 `SKILL.md`·`llms.txt`도 있다.

### 3-4 설치

```sh
# 설치 없이 WASM으로 바로
npx -y forma-3d eval --strict --out flange.glb --render flange.png --draw flange.svg <<'EOF'
flange = box(4, 2, 0.4)
  | mat("brushed_steel", color=(0.55, 0.68, 0.85), metallic=0.9, roughness=0.25)
  | cut(cyl(0.5, 1))
EOF

# MCP 서버 (Claude Code·Codex·Cursor 등)
# 설정 파일에 아래를 넣는다
{"mcpServers": {"forma": {"command": "npx", "args": ["-y", "-p", "forma-3d", "forma-3d-mcp"]}}}
```

- 네이티브 빌드는 `git clone` 후 `cargo build --release`(약 1.7MB).
- README가 안내하는 에이전트 자동 설치: "`docs/agent-setup.md`를 읽고 Forma를 세팅해 달라"는 한 문단을 Claude Code·Codex·Cursor·Antigravity에 붙여넣는다.

### 3-5 저장소가 내세우는 수치 (저장소 주장)

| 항목 | 헤드리스 Blender 5.3 | Forma | 배수 |
|---|---:|---:|---:|
| 콜드스타트 + GLB 내보내기 | 1,306.8ms | 15.3ms | 약 77~89배 |
| 완료 토큰(12모델 평균) | 294,661 | 84,551 | 3.49배 적음 |
| 통과율(12모델·9랩) | 79.1% | 95.5~100% | +16.4%p |
| 설치 크기 | 953MB | 약 1.7~1.8MB | 약 530배 작음 |
| 피크 메모리 | 223MB | 6~14MB | 16~36배 적음 |

- 이 표는 **저장소가 자기 조건에서 잰 값**이다. 같은 작업을 같은 소재로 돌린 독립 비교는 아직 없다.

### 3-6 왜 쓸 만한가

- Blender를 띄우지 않고 **로우폴리 소품·기계 부품·도형을 대량으로** 뽑을 때 빠르다. 1~2MB 바이너리라 CI·서버리스·에이전트 샌드박스에 그대로 넣을 수 있다.
- "만든다 → 수치로 검사한다 → 고친다"가 한 언어 안에서 끝난다. 벽 두께·간격·접촉을 숫자로 받는 건 스크린샷만 보는 것과 다르다.
- GLB·3MF·STEP까지 나오므로, Three.js 쪽으로 넘기거나 3D 프린팅 쪽으로 넘기는 다리가 된다.

### 3-7 주의점

- **GPL-3.0**이다. MIT인 나머지 둘과 다르다. 제품에 임베드하거나 배포하는 형태라면 소스 공개 의무가 생기는지 먼저 검토해야 한다. 내부 도구·에셋 생성용이면 부담이 덜하다.
- **"Blender 대체"가 아니다.** 폴리곤 모델링·불리언·검사에 특화됐고, 스컬프팅·리깅·애니메이션·셰이딩 파이프라인은 없다. README도 리깅·렌더는 같은 제작자의 별도 엔진(Hullyeah·BoneDry·Jolteon)으로 넘긴다.
- **5일 된 0.4.x**다. 명령·문법·출력이 바뀔 수 있다. README가 표방하는 STEP 해석면 지원과 별개로, 제3자 리뷰(12-06)는 "STEP이 아직 평면 면체 수준"이라고 봤다. 버전 차이인지 확인하지 못했으니 **중요한 CAD 교환 전에 직접 확인**이 필요하다.
- 벤치마크·통과율은 전부 제작자 측정값이다. 스타 급증이 곧 안정성을 뜻하지 않는다.

---

## 4. OpenUI — 모델이 JSON 대신 UI 언어를 스트리밍한다

**저장소**: https://github.com/thesysdev/openui · **문서**: https://openui.com

### 4-1 무엇인가

- "**The Open Standard for Generative UI**"를 표방하는 프레임워크다. 핵심은 `OpenUI Lang`이라는 압축된 줄 단위 언어다. 모델이 JSON 대신 이 언어로 UI를 쓰면, 렌더러가 토큰이 도착하는 대로 화면을 그린다.
- 컴포넌트를 Zod로 정의하면 그 라이브러리에서 **시스템 프롬프트를 자동 생성**한다. 모델은 허용된 컴포넌트 밖으로 나갈 수 없다. 이 제한이 "예쁘게 나오길 기도하는" 방식과의 차이다.
- React·Vue·Svelte·Angular 런타임, LangChain/LangGraph 어댑터, React Email, A2UI 클라이언트까지 패키지가 나뉘어 있다.

### 4-2 규모·상태 (직접 확인)

| 항목 | 값 |
|---|---|
| 스타 / 포크 | 19,235 / 1,421 |
| 라이선스 | MIT |
| 언어 | TypeScript |
| 저장소 생성 | 2024-12-02 |
| 최근 푸시 | 2026-12-06 22:46 UTC |
| 최근 태그 | `@openuidev/devtools@0.3.2` (2026-12-04) |

- 12-06 GitHub 트렌딩 상위에 **하루 +964~1,055 스타**로 올랐다. 12-05에도 +969로 잡혔다.

### 4-3 무엇이 되나

- **스트리밍**: 파서가 줄 단위로 읽어 첫 174자만에 첫 화면을 그린다는 제3자 측정이 있다. 대시보드가 완성될 때까지 빈 화면을 기다리지 않는다.
- **컴포넌트 라이브러리**: 차트·폼·표·레이아웃이 기본 제공되고, 내 컴포넌트로 교체할 수 있다.
- **표면**: 채팅 UI, 코파일럿, 이메일(React Email), A2UI 페이로드까지 같은 기반으로 간다.
- **에이전트 스킬**: `thesysdev/skills` 저장소의 `openui` 스킬. 컴포넌트 라이브러리 설계, OpenUI Lang 문법, 프롬프트 생성, 렌더러, SDK, 깨진 출력 디버깅을 다룬다.

### 4-4 설치

```sh
# 스캐폴드 (가장 빠른 시작)
npx @openuidev/cli@latest create --name genui-chat-app

# 기존 React 앱에 붙일 때
npm install @openuidev/react-lang @openuidev/react-ui

# 프레임워크 무관 백엔드/엣지에서 프롬프트 생성만
npm install @openuidev/lang-core

# 에이전트 스킬
npx skills add thesysdev/skills --skill openui
```

### 4-5 토큰 절감 (저장소 벤치마크 + 제3자 재계산)

- 저장소 표: 7개 UI 시나리오에서 OpenUI Lang **4,800토큰** vs Vercel JSON-Render **10,180토큰** = **-52.8%**. 연락 폼은 893 → 294로 **-67.1%**.
- 제3자(@EthanLinAI, 12-06)가 `tiktoken`으로 다시 센 결과 **총계 -52.8%는 표와 일치**했다. 다만 C1 JSON 비교 행은 저장소 표(9,948)와 실제 파일(9,650)이 조금 어긋난다고 지적했다.
- 같은 제3자 확인: 테스트 266개 통과, 예제 UI 7개 모두 오류 없이 1.1ms 안쪽 파싱, 닫히지 않은 괄호는 "불완전"으로 표시하고 크래시하지 않음.

### 4-6 왜 쓸 만한가

- AI가 화면을 그리는 앱에서 **토큰·지연이 같이 줄어든다**. 토큰당 과금이면 40~60% 차이는 실제 비용이다.
- 출력이 컴포넌트 집합으로 제한되므로, 모델이 이상한 HTML을 뱉는 문제가 줄고 디자인 일관성이 유지된다.
- 마크다운 챗봇에 차트·폼·표를 붙이는 정도라면, JSON 스키마를 손으로 맞추는 것보다 짧게 끝난다.

### 4-7 주의점

- **스캐폴드 데모는 `THESYS_API_KEY` 없이 메시지를 보내면 500**이 난다(제3자 확인). 페이지는 뜨지만 모델 호출은 키가 있어야 한다.
- 저장소에는 Thesys 콘솔로 이벤트를 보내는 `@openuidev/observability-cloud`가 있다. 기본 경로는 아니지만, 사내 코드에 넣을 때 **어떤 이벤트가 어디로 가는지** 확인해야 한다.
- 토큰 수치는 제작자 벤치마크이고, 독립 재계산도 "제작자 표와 같은 조건"에서다. 내 컴포넌트 라이브러리에서는 비율이 달라질 수 있다.
- README가 "OpenUI 공식 토큰·코인은 없다"고 경고를 붙였다. 이름을 쓴 사칭 자산을 조심하라는 뜻이다.
- 단순 텍스트 챗봇에는 과하다. "모델이 그리는 화면"이 필요한 앱에만 값어치가 있다.

---

## 5. 셋 중 무엇을 먼저 볼까

| 하려는 일 | 먼저 볼 도구 | 이유 | 첫 확인 |
|---|---|---|---|
| 릴스·카드뉴스 영상을 데이터만 바꿔 여러 개 | **fframes** | 세로·정방형 템플릿, 자막·오디오 시각화 예제, 배치 렌더 | `cargo fframes new --format portrait`로 10초 영상 하나 |
| 로우폴리 소품·부품 GLB를 대량 생성 | **Forma** | Blender 없이 1.7MB, 기하 검사 명령 | `npx -y forma-3d eval`로 GLB 하나 + 4면 PNG |
| AI가 그리는 대시보드·폼·표 | **OpenUI** | MIT, React/Vue/Svelte, 토큰 절감 | `npx @openuidev/cli create` 후 내 컴포넌트 1개 추가 |
| 셋 다 에이전트에 붙여 반복 실행 | 공통 | 모두 스킬/MCP 제공 | 설치 후 `claude plugin details`류로 고정 토큰 확인 |

**진입 난이도 순**: OpenUI(기존 JS 앱에 패키지 추가) → fframes(Rust 툴체인 + 코드 생성) → Forma(3D 문법 + GPL 검토).

**라이선스 순**: OpenUI·fframes MIT → Forma GPL-3.0. 폐쇄 소스 제품에 넣을 계획이면 Forma만 별도 검토.

---

## 6. 레퍼런스

### 저장소·패키지 (1차)

- fframes — https://github.com/dmtrKovalenko/fframes · https://fframes.studio · crates.io `fframes` 1.4.2
- Forma — https://github.com/wrong-nebula/forma · npm `forma-3d` 0.4.5 · `docs/agent-setup.md`
- OpenUI — https://github.com/thesysdev/openui · https://openui.com · npm `@openuidev/cli` · 스킬 https://github.com/thesysdev/skills

### X·커뮤니티 (2026-12-05~07)

- @AKhomssi, 2026-12-06 — DESIGN.md·Strata·fframes 3선 소개 https://x.com/AKhomssi/status/2129714251418018189
- @fngly343149, 2026-12-06 — fframes 구성(128초 데모, 4중 중첩, `cargo install --locked cargo-fframes`) https://x.com/fngly343149/status/2129507405633634569
- @kelvin2070156, 2026-12-06 — fframes "속도는 프로젝트 자체 표현" 주의 https://x.com/kelvin2070156/status/2129527528712818798
- @LenardReads, 2026-12-06 — GitHub 급상승 목록(openui·fframes·awesome-design-md) https://x.com/LenardReads/status/2129634223753760953
- @Maxdkhye, 2026-12-06 — Forma 기능·GPL-3.0·STEP 한계 지적 https://x.com/Maxdkhye/status/2129628856147714338
- @mesa_monitoring, 2026-12-06 — Forma ★11,112·"생후 4일" 정리 https://x.com/mesa_monitoring/status/2129705249384632331
- @achxvi, 2026-12-06 — 3D 에이전트 도구 9종 목록(Forma 포함) https://x.com/achxvi/status/2129682293367194093
- @webtkdev, 2026-12-06 — OpenUI 구조·토큰 벤치 요약 https://x.com/webtkdev/status/2129691098704711703
- @EthanLinAI, 2026-12-06 — OpenUI 독립 재계산(266 테스트, 52.8% 일치, API 키 500) https://x.com/EthanLinAI/status/2129583524173041849
- @chinchoukou, 2026-12-06 — OpenUI GitHub 트렌딩 18,532★ https://x.com/chinchoukou/status/2129697455298240595

---

## 7. 확인하지 못했거나 조심할 것

- **스타 수는 2026-12-07 08:21 KST 한 시점 값**이다. 같은 날 08:19에 잰 OpenUI는 19,234였고 08:21에 19,235였다. 순위를 매기는 용도로 쓰지 않는다.
- **fframes의 "Remotion 대비 30배 이상"** 은 저장소 문장이다. 독립 측정을 찾지 못했다. X 게시물도 "프로젝트 자체 표현"이라고 따로 표시했다.
- **Forma의 77~89배·3.49배·95.5%** 는 모두 제작자 표다. "Blender 5.3 + bpy"를 같은 조건에서 돌린 제3자 비교는 아직 없다.
- **Forma의 STEP 수준**은 엇갈린다. README는 AP214 해석면(평면·원통·원뿔·구·토러스)을 내보낸다고 적고, 제3자 리뷰는 평면 면체 수준이라고 봤다. 어느 버전을 본 것인지 확인하지 못했으므로 CAD 교환 전 직접 확인이 필요하다.
- **OpenUI의 토큰 절감**은 제작자 벤치마크 + 제3자의 같은 조건 재계산이다. 내 컴포넌트 라이브러리·모델에서는 달라진다.
- **Forma는 5일 된 0.4.x**다. 스타 급증은 화제성의 지표이지 안정성의 지표가 아니다. 작은 부품 생성부터 시작한다.
- **라이선스**: Forma는 GPL-3.0. 임베드·배포 형태에 따라 소스 공개 의무가 생길 수 있으니 제품 반영 전에 확인한다. OpenUI·fframes는 MIT지만, 포함된 폰트·예제 에셋의 라이선스는 별도로 본다.
- **X 검색 표본 한계**: 48시간 안의 게시물 빈도와 GitHub 트렌딩 목록을 대조한 판단이다. 실제 사용자 수나 품질을 대표하지 않는다.
