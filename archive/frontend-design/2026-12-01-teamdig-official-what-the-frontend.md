---
image: "https://flylikeb.github.io/archive/assets/covers/2026-12-01-teamdig-official-what-the-frontend.webp"
title: "What the Frontend? — 웹사이트를 효과·기술·라이브러리로 뜯어 놓은 갤러리"
archive_category: frontend-design
date: 2026-12-01
summary: "웹사이트를 효과·기술·라이브러리로 뜯어 보여주는 갤러리 What the Frontend?."
tags: ["프론트엔드", "레퍼런스", "웹 기술"]
---

# What the Frontend? — 웹사이트를 효과·기술·라이브러리로 뜯어 놓은 갤러리

- **원사이트**: https://www.whatthefrontend.com/ — `What the Frontend?`
- **추천 출처**: 인스타그램 [@teamdig_official](https://www.instagram.com/teamdig_official/) 캐러셀 4/11 캡처 (2026-12-01 12:16 KST 공유 · 게시 약 20시간 전)
- **제작자**: Tyler Hathaway — 개인정보처리방침이 "an independent project run by Tyler Hathaway"라고 명시한다. 보스턴 기반 프로덕트 디자이너로, 개인 포트폴리오(tylerhathaway.com)에 이 사이트를 프로젝트로 올려 두었다. 같은 이름의 크롬 익스텐션(웹 요소를 역설계해 스택을 보여주는 툴)을 2026년 3월에 공개한 이력이 있어, 이 갤러리가 그 익스텐션 아이디어를 웹으로 옮긴 후속작으로 보인다.
- **확인 시각**: 2026-12-01 12:20~12:45 (KST), 실제 접속해 확인한 내용만 정리
- **게시물 반응**: 좋아요 117 · 댓글 5 · 재게시 16 · 공유 104 (2026-12-01 12:16 기준)

---

## 캡처 속 카드 문구

> A gallery of the web's most exceptional sites — each one taken apart into the effects, techniques, and libraries that make it work.
>
> 새로운 감각의 웹사이트가 보고 싶다면? @What the Frontend?
> 실제 웹사이트의 인터랙션을 효과별로 분류해둔 사이트예요. 들어가는 순간 신기한 모션과 움직임에 빠져든 한동안 헤어나오지 못하게 됩니다. 웹 디자인의 새로운 가능성을 발견하고 싶은 분들에게 추천해요.
> 출처 | What the Frontend?

추천 계정의 소개대로 **"인터랙션을 효과별로 분류"** 한 사이트가 맞다. 다만 실제 구성은 갤러리 하나가 아니라 네 축이다 — 갤러리(사이트 28개) · 효과 사전(92개) · 툴박스(라이브러리 11개) · 역검색.

---

## 사이트 구성 (상단 내비게이션: Gallery · Toolbox · Dictionary)

| 경로 | 이름 | 내용 |
| --- | --- | --- |
| `/` | Gallery | 카드 그리드. 사이트 28개 + 후원 칸 1개. 카드에 대표 효과 칩이 붙고, 카드를 누르면 분해 상세가 뜬다. |
| `/sites/` | Sites (정적 목록) | 같은 28개를 서버 렌더링한 목록. 제목 "Cool websites, broken down". 사이트별 정적 페이지 `/sites/<slug>/`로 연결된다. |
| `/effects/` | Dictionary | 효과 사전 92개, 9개 분류. |
| `/toolbox/` | Toolbox | 효과를 만드는 라이브러리·레퍼런스 11개를 "무엇을 만들고 언제 쓰는지"로 정리. |
| `/whats-that-effect-called/` | 역검색 | "이름은 모르겠고 본 적은 있다"를 문장으로 골라 효과 이름을 찾는 페이지. |
| `/sponsor/` | Sponsor | 갤러리 그리드 안 네이티브 칸 1개. |
| `/privacy/` | Privacy | 2026-11-23 갱신. 계정·로그인·비밀번호 없음, 쿠키 없음(PostHog 쿠키리스 집계), Vercel 호스팅, 폼은 Web3Forms로 메일 전달. |
| 상단 폼 | Get new finds | 이메일 구독. 새 큐레이션을 메일로 받는다. |
| 상단 버튼 | Suggest a site | 사이트 제안(링크 + 선택적 이메일). |
| 상단 토글 | `((•))` | 사운드 온·오프(`Sound on`, 기본 켜짐). |

---

## 분해 방식 — 사이트 하나를 뜯으면

카드를 누르면 다음과 같은 모달이 뜬다(← → 로 앞뒤 사이트 이동). 필드 순서까지 이게 전부다.

1. **사이트명 + 한 줄 아트디렉션 소개** (한 문장이 아니라 3~5줄짜리 서술인 경우가 많다)
2. **Site** — 원사이트 링크
3. **Built by** — 만든 스튜디오·개인(모르면 비움)
4. **Added** — 큐레이션에 올린 날짜
5. **The effects, named / The breakdown** — 효과 이름들. 각 이름을 누르면 효과 사전 항목으로 이동
6. **Also spotted** — 사전에 없는 개별 기법 + 실제 기술 스택 한 줄
7. **In the builder's words** — 제작자 발언 인용 + 출처 링크(있는 사이트만)

### 예시 1 — Heron AI (Added 2026-11-19, Built by Bearplus)

- 소개: 건축가용 AI 코파일럿 컨셉 사이트. 도면 같은 제도지 위에서 펜화 건물이 스크롤에 맞춰 획을 그으며 그려지고, 눈금자·십자 정렬 표시가 화면 가장자리를 잡고, 치수가 다 들어간 평면도가 화면에 고정돼 주황 마커를 눌러 IBC 건축법 위반 조항을 읽는 구성.
- 효과 8개: Page preloader · Smooth scroll · Sticky storytelling · Scroll-scrubbed animation · SVG path draw · Staggered text reveal · Marquee / infinite ticker · Page transition
- Also spotted: 펜·스티플 브루탈리즘 건축 일러스트, 클릭해서 IBC/ICC 조항을 읽는 위반 마커, 떠 있는 건축법 주석(IBC 1015.2, 1011.11, ICC A117.1 §604.3.1), 청사진 제도지 아트디렉션, 스크롤로 조립되는 평면도, 전후 모델 정리 비교
- 스택: **Webflow + GSAP (ScrollTrigger, SplitText) + Lenis smooth scroll + Barba page transitions**

### 예시 2 — Bruno Simon (Added 2026-09-02, Built by Bruno Simon)

- 소개: 포트폴리오를 운전 가능한 3D 세계로. Three.js WebGPU 렌더러로 다시 만들고 물리·멀티플레이·자체 음악을 붙였다.
- 효과: Environment mapped mesh · Page preloader
- Also spotted: TSL / WebGPU 노드 셰이더, Rapier 물리 차량, 실시간 멀티플레이, 공간 음향(Howler.js)
- In the builder's words: "Three.js renders the 3D world, with TSL enabling both WebGL and WebGPU — the experience automatically runs on WebGPU when available. Code and Blender files are open-sourced under MIT."

---

## 효과 사전 92개 — 9분류 전수

사전 항목 하나는 이렇게 생겼다. **분류 → 이름 → 한 줄 정의 → What you're seeing(무엇을 보게 되나) → Where you'll see it(어디에 쓰나) → Difficulty(1~5 단계) → Libraries that build it → From the toolbox(추천 라이브러리 링크) → Ready to prompt(복사 버튼이 달린 AI 프롬프트 한 줄) → Seen in the wild(갤러리의 실제 사이트 + 설명) → Related effects(같은 분류의 이웃 효과).**

### 1. Text & Typography — 12
Staggered text reveal · Scramble text / glitch type · Kinetic typography · Marquee / infinite ticker · Text mask reveal · Variable font animation · Counting number · Gradient text · Typewriter effect · Word swap · Text stroke reveal · Split-screen type

### 2. Scroll — 13
Scroll-scrubbed animation · Parallax depth layers · Horizontal scroll section · Scroll-driven pinning · Progress indicator · Scroll velocity skew · Sticky storytelling · Scroll snap · Section wipe transition · Parallax hero image · Scroll-linked video · Infinite scroll · Scroll-triggered counter

### 3. Cursor & Pointer — 10
Magnetic cursor · Custom cursor · Cursor trail · Cursor distortion · Hover tilt (3D card) · Magnetic button · Cursor spotlight · Sticky hover · Follow cursor element · Repel on hover

### 4. 3D & WebGL — 12
Floating 3D object · Shader distortion · Particle system · 3D text · WebGL image hover · Noise terrain · Fluid simulation · 3D scroll scene · Holographic material · Depth map parallax · Glitch shader · Environment mapped mesh

### 5. Page & Layout — 10
Page transition · Smooth scroll · Grid reveal · Staggered card entrance · FLIP transition · Clip-path reveal · Modal entrance · Drawer / panel slide · Elastic layout · Masonry animation

### 6. Hover & Micro-interactions — 12
Elastic button · Hover image preview · Link underline draw · Button morph · Image distortion on hover · Tooltip animation · Toggle switch · Border draw · Icon animation · Color shift on hover · Ripple effect · Text fill on hover

### 7. Loading & State — 8
Skeleton loader · Progress bar · Spinner · Page preloader · Optimistic UI · Skeleton shimmer · Success state animation · Error shake

### 8. Background & Atmosphere — 9
Gradient mesh · Noise texture · Animated gradient · Particle background · Grid / dot pattern · Aurora effect · SVG blob morph · Vignette · Scanline overlay

### 9. Video & Media — 6
Background video loop · Video scrub on scroll · Image sequence scroll · Lottie animation · Canvas drawing · SVG path draw

### 사전 항목 전문 예시 — Scroll-scrubbed animation (Scroll · 3/5)

- 정의: An animation whose progress is directly tied to scroll position — controlled frame-by-frame.
- What you're seeing: Elements animate precisely as you scroll — not triggered once, but controlled by scroll position.
- Where you'll see it: Product demos, storytelling sections, feature explanations.
- Difficulty: **Medium — 3/5**
- Libraries: GSAP ScrollTrigger · Motion Scroll
- Ready to prompt: `"Use GSAP ScrollTrigger with scrub: 1 to animate [element] as the user scrolls through the [section], pin the section during playback"`
- Seen in the wild: Heron AI · Santioni Spirits · Eduard Bodak · Chartogne-Taillet · La Fresque Ruinart · OFF+BRAND

---

## 툴박스 — 라이브러리·레퍼런스 11개

사이트가 직접 붙인 한 줄 소개가 곧 그 라이브러리를 쓸 이유다(원문 그대로).

1. **React Bits** — "This gallery's effects as drop-in React components — split text, counters, auroras, magnets — free, animated, and pasteable."
2. **Aceternity UI** — "Marketing-site wow, componentized — spotlights, 3D cards, infinite marquees. The shortcut to looking expensive."
3. **GSAP** — "The animation engine behind half this gallery. ScrollTrigger alone explains most scroll-scrubbed sites you've ever saved."
4. **Motion** — "Springs, layout animations, and exit transitions as React primitives — the fastest path from static to alive."
5. **Lenis** — "The open-source smooth scroll everyone actually uses. If a site feels buttery, check the bundle for this first."
6. **Rive** — "Interactive vector animation with a real runtime — state machines make illustrations respond to you, not just play at you."
7. **Three.js** — "The reason the browser does 3D at all. Every drivable world and scroll-through bookshelf in this gallery starts here."
8. **Codrops** — "Two decades of effect tutorials with live demos — where half of these techniques were being taken apart before anyone named them."
9. **The Book of Shaders** — "The gentlest on-ramp to fragment shaders — read it and 'how is that even done' becomes 'oh, that's noise and a gradient.'"
10. **Beam** — "The animated rainbow glow that rides a card's border, as a drop-in React component — tune it in a visual studio, then copy a prompt written for your agent."
11. **Transitions.dev** — "Jakub Antalik's catalog of the small transitions that make an app feel finished — modals, icon swaps, counters — copy-paste, with a skill for your coding agent."

---

## 갤러리 28개 전수 (2026-12-01 기준)

카드에 표시된 효과 칩과 제작자 표기 기준. `+n`은 카드에 접혀 있던 나머지 효과 수.

| # | 사이트 | 만든 곳 | 대표 효과 | 한 줄 |
| --- | --- | --- | --- | --- |
| 1 | Heron AI | Bearplus | Page preloader · Smooth scroll · Sticky storytelling +5 | 건축가용 AI 코파일럿을 제도지 위의 살아있는 도면으로 |
| 2 | Stripe Press | — | Environment mapped mesh | 실물 같은 3D 양장본 선반을 꺼내 펼쳐 읽는 책장 |
| 3 | Tom Johnson | — | Environment mapped mesh | 포트폴리오를 걸어다니는 멀티플레이 타운 "Tomjohnville"로 |
| 4 | Luis Bizarro | — | Floating 3D object · 3D scroll scene · Environment mapped mesh +2 | 끝없는 3D 암실을 지나며 카세트테이프에 박힌 작업들 |
| 5 | Santioni Spirits | Active Theory, Plan8 | Scroll-scrubbed animation · Sticky storytelling · Smooth scroll +2 | 크림 리큐어를 목판화 지옥으로 내려가는 서사로 |
| 6 | AuthKit by WorkOS | — | Staggered card entrance · Gradient text · Grid / dot pattern +1 | 무대 조명이 켜지듯 로그인 박스를 파는 페이지 |
| 7 | Byotōne | L'Étude | Particle system · Smooth scroll · Page preloader +1 | 사운드 배스 스튜디오를 하나의 WebGL 입자 구름으로 |
| 8 | Salesforce's AI Trust Map | — | Page preloader · Page transition | 엔터프라이즈 AI 가드레일을 손그림 우주 지도로 |
| 9 | Eduard Bodak | — | Smooth scroll · Scroll-scrubbed animation · Link underline draw | Y2K 진(zine) 포트폴리오, 스크롤에 펼쳐지는 트레이딩 카드 |
| 10 | Bruno Simon | Bruno Simon | Environment mapped mesh · Page preloader | 운전 가능한 3D 세계 포트폴리오(Three.js WebGPU) |
| 11 | Clerk | Clerk design team | Grid / dot pattern | 군더더기 없는 SaaS 모션, Rive 일러스트로 제품 설명 |
| 12 | AstroDither | Robert Borghesi | Fluid simulation · Shader distortion | 디더링과 유체 시뮬레이션이 부딪히는 WebGPU 아트 |
| 13 | Pacôme Pertant | — | 3D scroll scene · Smooth scroll · Shader distortion | 떠다니는 3D 나선으로 도는 모션·사운드 릴 |
| 14 | Chartogne-Taillet | Immersive Garden | Scroll-scrubbed animation | 샴페인 테루아를 판화 지도 위 여행으로 |
| 15 | 100 Lost Species | Immersive Garden, 60fps | Particle background · Page preloader | 멸종종을 위한 디지털 추모관 |
| 16 | La Fresque Ruinart | makemepulse, Manon Diemer | Clip-path reveal · Scroll-scrubbed animation | 300년 샴페인 하우스를 하나의 거대 프레스코로 |
| 17 | Max Mara — The Jacket Circle | — | Staggered text reveal · Page preloader | 자체 용어 사전을 세리프 활자로 가르치는 패션 하우스 |
| 18 | Thorgal | Le Lombard, Robin Recht | Parallax depth layers · Smooth scroll · Page preloader | 45년 만화를 걸어 들어가는 평행 레이어 세계로 |
| 19 | Explore Primland | Outpost, Robert Borghesi | 3D scroll scene · Smooth scroll · Page preloader | 럭셔리 리조트를 브로슈어 대신 3D 지형으로 |
| 20 | Reflect | — | Aurora effect | 다크모드 SaaS 히어로의 시초가 된 발광 오브(PixiJS) |
| 21 | Operate | — | (카드에 효과 칩 없음) | CRM 랜딩을 초록 원장 문서처럼 |
| 22 | Digilab | — | Page preloader | 식물 세밀화처럼 자라나는 스튜디오 인트로 |
| 23 | Shopify Editions — Winter ’26 | — | Smooth scroll · Grid / dot pattern | 제품 릴리스를 황금비 작도 위의 편집물로 |
| 24 | OFF+BRAND | — | Scroll-scrubbed animation · Scroll-driven pinning · Smooth scroll +1 | WebGL 라인 드로잉 "+." 마크를 스크롤로 고정 |
| 25 | Of/Horse — The Exhibition | — | Sticky storytelling · Environment mapped mesh · Progress indicator +1 | 말발굽 아래의 힘을 다루는 챕터형 WebGL 전시장 |
| 26 | Active Theory | — | Environment mapped mesh · Cursor trail · Page preloader | WebGL 에이전시의 기준을 세운 스튜디오 사이트 v5 |
| 27 | basement.studio | — | Kinetic typography · Marquee / infinite ticker · Smooth scroll | Vercel Geist 활자를 만든 스튜디오의 브루탈 선언문 |
| 28 | Messenger | Abeto, Vicente Lucendo, Michael Sungaila | Environment mapped mesh · Page preloader | 커피 한 잔에 끝내는 브라우저 게임, 돌아다닐 수 있는 작은 행성 |

---

## 직접 써보며 확인한 것

- **검색은 사이트명·효과명 기준이다.** `aurora`로 검색하면 해당 효과를 쓴 사이트가 걸리고, `GSAP`으로 검색하면 "No terms match your search."가 뜬다. 라이브러리로 묶어 보고 싶으면 툴박스 → 효과 사전 순으로 들어가야 한다.
- **공유 가능한 개별 URL이 있다.** `/sites/<slug>/`(예: `/sites/heron-ai/`, `/sites/bruno-simon/`)는 그 사이트만의 분해 페이지라 링크로 바로 보낼 수 있다. 갤러리 모달은 같은 내용의 인터랙티브 버전이다.
- **로그인·결제가 없다.** 전부 열려 있고, 수집하는 개인정보는 구독·제안·후원 폼 세 곳뿐.
- **후원 칸 1개는 현재 제작자 본인 툴**(Clawed Code — Claude Code 상태를 고양이로 보여주는 macOS 앱, 무료)이 차지하고 있다. 큐레이션과 자기 제품이 같은 그리드에 놓이는 구조.
- **디자인 메타**: 배경 `#0a0907`(거의 검정), 서체 Outfit + Spline Sans Mono, 효과 미리보기가 실제로 도는 사전 페이지가 따로 있다(`Browse with animated previews`).
- **한계**: 이 아카이브는 텍스트만 남긴다. 모션의 실제 감각은 사이트에서 직접 봐야 하고, 큐레이션은 28개라 새 사이트는 구독으로 받는 구조다.

---

## 활용 메모

**모바일 쇼핑몰·3D 인터랙티브 방(개인 프로젝트) 제작 참고용.**

- **효과 이름을 아는 것이 곧 지시문이 된다.** 만들고 싶은 움직임이 있는데 이름을 몰라 헤매는 경우가 많았는데, 여기서는 이름 → 라이브러리 → 복사용 프롬프트까지 한 화면에 있다. 각 항목의 `Ready to prompt` 한 줄과 `Also spotted`의 스택 줄을 그대로 구현 지침(AGENTS.md·SPEC)에 옮겨 적으면 된다.
- **모바일 쇼핑몰**: `Staggered card entrance`·`Hover image preview`(상품 목록), `Skeleton shimmer`·`Optimistic UI`(장바구니 반응), `Grid / dot pattern`·`Noise texture`·`Vignette`(짙은 올리브 배경에 장식 없이 결만 주는 용도), `Link underline draw`·`Border draw`·`Text fill on hover`(토스처럼 라벨 없는 UI에서 상태를 알리는 최소 장치), `Page preloader`(첫 진입 한 번만).
- **3D 인터랙티브 방**: `3D scroll scene`·`Floating 3D object`·`Environment mapped mesh`(방 안 오브제), `Cursor spotlight`(램프 감성), `Scroll-driven pinning`·`Sticky storytelling`(방을 돌며 설명하는 구성), `Aurora effect`·`Animated gradient`(창밖 빛). 스택은 Three.js + GSAP ScrollTrigger + Lenis 조합이 이 갤러리의 사실상 표준이다.
- **주의**: 이 사이트 자체가 "잘 만든 사이트" 큐레이션이라, 톤을 통째로 따라가면 남의 사이트가 된다. 여기서는 **효과 이름과 구현 수단만** 가져오고, 색·타이포·레이아웃은 기존 기준(짙은 올리브 진초록 + 흰 글씨 + 장식 최소화)을 유지하는 쪽이 맞다. 특히 `Aurora effect`·`Gradient mesh`·`Holographic material`은 색을 화려하게 쓰는 효과라 그대로 쓰면 결이 어긋난다.
