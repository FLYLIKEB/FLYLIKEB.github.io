---
image: "https://flylikeb.github.io/archive/assets/covers/2026-12-04-moodmode-ai-design-tools-5-setup.webp"
title: "AI 디자인 도구 5종 설치 가이드 — Astryx·Hallmark·21st MCP·Hairline·Unslop"
archive_category: frontend-design
date: 2026-12-04
summary: "무드모드가 정리한 'AI에게 설치를 맡기는' 디자인 도구 5종 — 공식 저장소·실제 설치 명령·프롬프트·21st MCP 무료 한도와 API 키 주의까지."
tags: ["디자인 도구", "Claude Code", "Codex", "MCP", "설치 가이드"]
---

# AI 디자인 도구 5종 설치 가이드 — Astryx·Hallmark·21st MCP·Hairline·Unslop

- **작성자**: 무드모드 (moodmode.kr@gmail.com) — 디자인·AI 칼럼 사이트
- **게시**: 2026-12-04 · 4분 읽기
- **출처**: https://moodmode.ai/column/ai-design-tools-5-setup (2026-12-06 HTTP 200 확인)
- **확인 시각**: 2026-12-06 (KST). 다섯 저장소 모두 `gh api`로 메타데이터와 README 원문을 직접 받아 확인했고, 공식 사이트 네 곳(astryx.atmeta.com · usehallmark.com · 21st.dev/mcp · hairline.lucasmarkes.com)은 같은 날 링크 응답을 확인했다. 21st의 무료 한도는 21st.dev 요금 페이지에서 별도로 대조했다.
- **표기**: "원문"은 무드모드 칼럼, "저장소"는 각 GitHub README, "요금 페이지"는 21st.dev/pricing. 별 수는 2026-12-06 `gh api` 응답값이다.

---

## 한 줄 요약

AI 코딩툴이 만든 화면이 다 비슷한 이유는 팔레트·간격·부품 선택이 매번 같은 기본값으로 수렴하기 때문이다. 원문이 제안하는 방식은 그 기본값을 **도구 다섯 개로 외부화**하는 것 — 부품 세트(Astryx), 테마 카탈로그(Hallmark), 남의 컴포넌트 검색(21st MCP), 손그림 같은 선 일러스트(Hairline), AI 티 점검(Unslop). 다섯 개 모두 **파일과 터미널을 만질 수 있는 에이전트**(클로드 코드·코워크·챗GPT 워크·코덱스)에서 주소를 주고 설치를 맡기는 형태이고, 일반 채팅창에서는 설치되지 않는다.

---

## 5종 한눈에 (2026-12-06 확인)

| 도구 | 원문의 설명 | 실제로 무엇인가 (저장소 기준) | 설치 경로 | 라이선스 · 별 |
| --- | --- | --- | --- | --- |
| **Astryx** | 메타가 만든 버튼·채팅창·상품 카드 화면 부품 세트 | 메타 내부에서 8년간 자란 디자인 시스템. 컴포넌트 150+ · 테마 7종 · React 19+ / StyleX 기반, 현재 Beta | npm 패키지 + `astryx init` CLI | MIT · 별 **35,126** |
| **Hallmark** | 테마 50개로 색·글씨·배치 재구성하는 스킬 | Together AI가 만든 디자인 스킬. 테마 50개(테마당 파일 1개, 8KB 이하) · 실제 브라우저 검수(lint) · 재설계/감사 명령 | `npx skills add` | MIT · 별 **67,488** |
| **21st MCP** | 잘 만든 UI 부품 검색·가져오기 MCP | 21st.dev 카탈로그(컴포넌트 12,000+)를 에디터 안에서 검색·설치. 옛 Magic MCP를 흡수한 통합 MCP | 21st CLI 또는 HTTP MCP 등록 | ISC · 별 **6,856** |
| **Hairline** | 마우스 호버에 반응하는 선(line) 그림 일러스트 | 아이소메트릭 선 그림 **33종**의 SVG/캔버스 라이브러리. 의존성 0, React 18+는 선택 | `npm i @lucasmarkes/hairline` | MIT · 별 **4,562** |
| **Unslop** | 여백·색·아이콘·글씨·움직임 등 9가지를 점검해 AI 티를 다듬는 스킬 | Claude Code·Codex·Antigravity용 슬롭 제거 스킬. 점검 9개 항목을 패스 단위로 고침 | Claude 플러그인 / 스킬 복사 | CC BY 4.0 · 별 **26,661** |

> 원문 기준으로 다섯 개 모두 **클로드 코워크·클로드 코드·챗GPT 워크·코덱스**에서 설치할 수 있다고 안내하지만, 각 저장소 README가 공식적으로 명시한 지원 목록은 조금씩 다르다(아래 "원문 주장 대조" 참고). 공통점은 **파일 쓰기와 명령 실행이 가능한 에이전트**여야 한다는 것.

---

## STEP 0. 준비

원문의 전제는 이렇다.

1. 클로드 코워크, 클로드 코드, 챗GPT 워크, 코덱스 중 하나를 연다.
2. **내 사이트 폴더를 고른다.** (폴더를 열지 않은 일반 채팅에는 설치할 수 없다.)
3. 아래 프롬프트를 그대로 붙여 넣는다.

원문이 각 단계마다 붙인 프롬프트의 형태는 동일하다 — **"공식 문서에 나온 방법만 따라 해 줘 / 끝나면 하나 보여 줘 / 막히면 어디서 막혔는지 말하고 멈춰 줘"**. 마지막 줄이 특히 중요하다. 에이전트가 문서에 없는 추측으로 패키지를 깔거나 설정을 지어내는 것을 막는 장치다.

---

## 1. Astryx — 메타가 만든 화면 부품 세트

- **공식**: https://astryx.atmeta.com/ · **저장소**: https://github.com/meta/astryx
- **저장소 확인값**: MIT · 별 35,126 · 포크 2,750 · 2026-01-09 생성 · 최근 푸시 2026-12-06 09:04 UTC · 기본 브랜치 `main` · 홈페이지 `astryx.atmeta.com`
- **README가 말하는 것**: "메타 안에서 지난 8년간 자란 오픈소스 디자인 시스템"으로, 사내에서 **13,000개 이상의 앱**을 돌린 가장 큰 디자인 시스템이라고 밝힌다. 컴포넌트 **150+**, 브랜드급 테마, 다크 모드, 템플릿, CLI를 한 세트로 제공하고 **현재 Beta**다. React 19+와 StyleX 기반이며, 소비자는 StyleX를 몰라도 된다(Tailwind·CSS Modules·일반 CSS로 덮어쓰기 가능). 테마는 **CSS 커스텀 프로퍼티 오버라이드 묶음**이라 컴포넌트 소스를 포크하지 않고 바꿀 수 있다.
- **테마 7종**: neutral · butter · chocolate · matcha · stone · gothic · y2k
- **설치(README 원문)**:

```bash
npm install @astryxdesign/core @astryxdesign/theme-neutral @stylexjs/stylex
npm install -D @astryxdesign/cli
npx @astryxdesign/cli init
```

`init`은 질문 없이 시작 단계(스타일·테마)를 출력하고, **Astryx 사용 가이드를 `AGENTS.md`/`CLAUDE.md`에 저장**한다. 즉 이후 작업에서 에이전트가 추측 대신 그 문서를 읽는다.

- **원문의 설치 프롬프트**:

```text
아래 공식 주소를 읽고 Astryx를 지금 프로젝트에 설치해 줘.
https://astryx.atmeta.com/
https://github.com/meta/astryx
1. 공식 문서에 나온 설치 방법만 따라 해 줘.
2. 설치가 끝나면 버튼 하나를 Astryx 부품으로 바꿔서 잘 되는지 보여 줘.
3. 막히면 어디서 막혔는지 알려 주고 멈춰 줘.
```

- **원문의 써 보기 프롬프트**:

```text
지금 화면의 버튼과 카드를 Astryx 부품으로 바꿔 줘.
기능과 문구는 그대로 둬.
```

- **주의**: Beta이고 **React 19+ 필수**(Vue·Svelte 프로젝트에는 그대로 못 쓴다). 테마가 색·반경을 CSS 변수로 들고 있으므로, 톤을 이미 정해 둔 프로젝트는 테마 하나를 골라 변수만 덮어쓰는 쪽이 맞다.

---

## 2. Hallmark — 테마 50개로 화면 새로 짜기

- **공식**: https://www.usehallmark.com/ · **저장소**: https://github.com/Nutlope/hallmark
- **저장소 확인값**: MIT · 별 67,488(다섯 중 최다) · 포크 3,773 · 2026-04-27 생성 · 최근 푸시 2026-11-11 11:56 UTC
- **README가 말하는 것**: "AI가 만든 티가 나기를 거부하는" Claude Code·Codex·Cursor·OpenCode용 디자인 스킬. Together AI 제작. **테마 50개**에서 3개를 골라 "딜"하고, 방문자가 하러 온 일(예약·구매·구독)을 기준으로 페이지를 세우고, 결과를 **실제 브라우저에서 lint**한다.
- **검사하는 "AI 티" 목록이 구체적이다**: 모든 제목 위의 작은 라벨(eyebrow), 자간 넓힌 대문자 라벨, 헤드라인 속 색깔 단어 하나, 빈 프레임만 늘어선 페이지, 사진만 있는 페이지, 첫 화면을 벗어난 히어로, 모든 페이지 끝의 이메일 구독, 보내지도 않으면서 "감사합니다"만 띄우는 폼. 마지막에는 **새 컨텍스트의 리뷰어**가 최종 판정을 한다.
- **게이트 3단**: **Floor**(대비·포커스·reduced motion·지어낸 사실·깨진 모바일 레이아웃 — 절대 통과 불가) / **Reflex**(모델이 빠지기 쉬운 기본값 — 이유를 기록하면 예외 허용) / **Finish**(완성도 디테일 — 배포를 막지 않음).
- **테마의 성격**: 테마는 "계획"이 아니라 "재료(종이·활자·색·표면·질감)"다. 같은 테마로 두 번 만들어도 페이지 구성은 달라진다. 테마 파일 하나가 **8KB 이하**.
- **사진**: **755장**의 공개 라이선스 사진을 주제별로 골라 페이지에 크레딧과 함께 쓴다(Wikimedia Commons, 각자 라이선스 유지). Unsplash·Pexels·Pixabay는 AI 도구의 이미지 선택을 약관으로 막고 있어 쓰지 않는다고 명시한다.
- **재설계·감사**:

```text
/hallmark redesign ./src/app
/hallmark audit ./index.html
```

재설계는 **콘텐츠와 연결(링크·필드·핸들러)을 유지**하고 시스템·레이아웃만 바꾼다. `sloplint --before`가 링크·필드·핸들러·제목을 먼저 기록하고, `--kept`가 하나라도 사라지면 실패시킨다. "레이아웃 유지"는 리스타일, "polish"는 AI 티만 손본다.

- **설치(README 원문)**:

```bash
npx skills add nutlope/hallmark -g
```

`-g`는 모든 프로젝트에, 빼면 현재 프로젝트에 설치. **Node 18+** 필요. 브라우저 검수(`sloplint --render`, 스크린샷)는 추가로 `npm i -g puppeteer-core`와 Chrome이 필요하고, 없으면 정적 검사만 돈다.

- **원문의 설치/써 보기 프롬프트**:

```text
아래 공식 저장소의 README를 읽고 Hallmark 스킬을 설치해 줘.
https://github.com/Nutlope/hallmark
1. README에 나온 설치 방법만 따라 해 줘.
2. 설치가 끝나면 쓸 수 있는 테마 이름을 몇 개 보여 줘.
3. 막히면 어디서 막혔는지 알려 주고 멈춰 줘.
```

```text
Hallmark로 지금 사이트 첫 화면을 다시 설계해 줘.
어울리는 테마 3개를 먼저 추천해 줘.
```

- **주의**: 대상은 **랜딩·회사·제품 페이지**다. 앱 화면이나 관리 대시보드용이 아니다. 기존 디자인을 말없이 갈아엎지 않도록 "이미 있는 디자인은 이름을 대야 손댄다"는 규칙을 두고 있다는 점도 기억해 둘 만하다.

---

## 3. 21st MCP — 잘 만든 부품 검색해서 가져오기

- **공식**: https://21st.dev/mcp · **저장소**: https://github.com/21st-dev/magic-mcp
- **저장소 확인값**: ISC · 별 6,856 · 포크 577 · 2025-02-19 생성 · 최근 푸시 2026-09-09 20:38 UTC
- **정체**: 원래 이름은 **Magic MCP**. 지금은 **21st MCP로 통합**됐고, 이 저장소 패키지는 옛 설정이 계속 돌아가게 하는 **얇은 호환 프록시**다. 옛 Magic API 키는 **전부 리셋**됐으니 새로 발급해야 한다.
- **카탈로그**: 21st.dev 설명 기준 컴포넌트 **12,000+**, 템플릿 492, 테마 1,060, 아이콘 29,000(의미 검색), 셰이더 713.
- **연결 방식**(README·설정 페이지):

```bash
npx @21st-dev/cli@latest init --client cursor   # 또는 claude | codex | vscode | devin
```

수동 등록은 평범한 HTTP MCP 서버다.

```json
{
  "mcpServers": {
    "21st": {
      "url": "https://21st.dev/api/mcp",
      "headers": { "x-api-key": "YOUR_21ST_API_KEY" }
    }
  }
}
```

- **무료 한도(요금 페이지 확인, 2026-12-06)**: 무료 계정은 **"copy 2 components a day"** — 웹·MCP·CLI 모두 같은 한도다. 유료는 Builder **$6/월**(연간 결제 기준, 월 $8)부터 한도가 사라지고, AI 생성까지 쓰려면 Builder + AI **$15/월**(500 크레딧). 원문의 "검색은 무료, 무료 계정은 하루 2개"는 정확하다. 검색(`search`)은 메타데이터만 무료이고, 코드 회수(`get_component`)가 유료 쪽이다.
- **먼저 직접 할 일(원문)**: ① 21st.dev 로그인 ② **API 키 직접 발급** ③ 키는 채팅창에 붙여 넣지 말고, 에이전트가 알려 주는 **설정 파일 자리에 직접** 넣는다.
- **원문의 설치/써 보기 프롬프트**:

```text
아래 공식 안내를 읽고 21st MCP를 연결해 줘.
https://21st.dev/mcp
https://github.com/21st-dev/magic-mcp
1. 공식 안내에 나온 연결 방법만 따라 해 줘.
2. API 키는 내가 직접 넣을게. 채팅에 키를 붙여 달라고 하지 말고, 키를 넣을 자리만 알려 줘.
3. 연결이 끝나면 잘 연결됐는지 확인해 줘.
4. 막히면 어디서 막혔는지 알려 주고 멈춰 줘.
```

```text
21st MCP에서 가격표 부품을 찾아서 후보 3개를 보여 줘.
고르면 그걸 가져와 줘.
```

- **주의 — 이 5종 중 유일하게 키를 다루는 도구다.** 원문의 표현대로 **"21st MCP 키는 내 계정 비밀번호와 같다"**. 채팅·화면 캡처·공유 파일·커밋에 남기지 말 것. 무료 한도가 하루 2개라 시안을 여러 개 뽑는 단계에서는 금방 바닥난다 — 검색으로 후보를 좁힌 뒤 마음에 드는 것만 가져오는 순서가 맞다.

---

## 4. Hairline — 마우스에 반응하는 선 그림

- **공식**: https://hairline.lucasmarkes.com/ · **저장소**: https://github.com/lucasmarkes/hairline
- **저장소 확인값**: MIT · 별 4,562 · 포크 292 · 2026-10-01 생성(다섯 중 가장 최근) · 최근 푸시 2026-11-13 20:50 UTC · npm `@lucasmarkes/hairline`
- **무엇인가**: **아이소메트릭 선 그림 33종**이 포인터에 반응하는 라이브러리. React와 "DOM이 있는 아무 곳"에서 쓴다. 그림마다 반응이 다르다 — 카드 트레이(`riffle`), 81개 기둥(`terrain`), 네 겹으로 열리는 앱 창(`exploded`), 인광 도트 매트릭스(`phosphor`), 벨트 위 상자(`slow`), 턴테이블(`turntable`), 60키 키보드(`keyboard`), 엘리베이터(`elevator`), 세 겹 폰(`phone`), 팔걸이 랩톱(`laptop`), 터미널(`terminal`), 커밋 그래프(`branches`), 금고 다이얼(`vault`), 사물함(`lockers`), 자물쇠(`padlock`), 접시 안테나(`dish`), 공유기 안테나(`router`), 막대 그래프(`plot`), 허브(`hub`) 등.
- **설치**:

```bash
npm i @lucasmarkes/hairline
```

의존성 0, ESM 전용. React 18+는 선택(피어). shadcn 경로도 있다:

```bash
npx shadcn@latest add https://hairline.lucasmarkes.com/r/hairline.json
```

- **쓰는 법(React)**:

```tsx
import { Terrain } from "@lucasmarkes/hairline/react";

export function Hero() {
  return <Terrain />;
}
```

부모 폭을 채우고 5:4 비율을 유지한다. 옵션은 다섯 개로 통일돼 있다 — `intensity`(0~1, 반응 강도) · `theme`(auto/light/dark) · `label`(접근성 이름) · `onRead`(캡션 콜백) · `play`(포인터가 오기 전까지 자동 재생).
- **테마 변수 6개**: `--hairline-plate`(그림이 놓이는 판의 채움색) · `--hairline-hi`(빛 받는 부분) · `--hairline-edge`(윤곽) · `--hairline-mid`(나머지 선) · `--hairline-lo`(물러난 부분) · `--hairline-stroke`(선 굵기, CSS px).
- **원문의 설치/써 보기 프롬프트**:

```text
아래 공식 주소를 읽고 Hairline 그림을 지금 프로젝트에 넣을 수 있게 준비해 줘.
https://hairline.lucasmarkes.com/
https://github.com/lucasmarkes/hairline
1. 저장소에 나온 사용 방법만 따라 해 줘.
2. 준비가 끝나면 쓸 수 있는 그림 목록을 보여 줘.
3. 막히면 어디서 막혔는지 알려 주고 멈춰 줘.
```

```text
첫 화면 제목 옆에 Hairline 그림 하나를 넣어 줘.
마우스를 올리면 움직이게 해 줘.
```

- **주의**: 화면의 주인공이 아니라 **한 개만 놓는 장식**이다. 데이터 화면·대시보드에는 과하고, 첫 화면이나 빈 상태(empty state) 한 곳이 적당하다. `prefers-reduced-motion`에서는 스스로 움직이는 그림이 멈추되 포인터 반응은 유지되고, 화면 밖 그림은 일을 하지 않으며 모든 그림이 `requestAnimationFrame` 루프 하나를 공유한다. 선 굵기·색이 CSS 변수라 **페이지 톤에 맞춰 그대로 물릴 수 있다**는 점이 다른 일러스트 라이브러리와 다르다.

---

## 5. Unslop — AI 티 나는 화면 손질

- **저장소**: https://github.com/heydamir/unslop (공식 사이트 없음 — README가 유일한 문서)
- **저장소 확인값**: **CC BY 4.0** · 별 26,661 · 포크 1,742 · 2026-10-29 생성 · 최근 푸시 2026-12-04 23:47 UTC
- **만든 사람**: Damir Sokolovsky (@heydamir) — X의 "Unslopping" 연재로 시작.
- **무엇인가**: 바이브코딩으로 나온 AI 같은 UI를 **디자이너의 레드라인 리뷰처럼 패스 단위로** 고치는 스킬. Claude Code·Codex·Google Antigravity용. Next.js·React·Vue·Svelte·Tailwind·일반 HTML/CSS 어디에나 붙고, 링크 하나만 있어도 살아 있는 사이트에 쓸 수 있다.
- **점검 9개 항목(README 순서)**: 여백(spacing) → 색(color) → 아이콘(icons) → 문구(copy) → 타이포(type) → 레이아웃(layout) → 디테일(details) → 비주얼(visuals) → 움직임(motion). 원문의 "9가지"와 일치한다.
- **동작**: ① 슬롭 목록화(어디에 있는지까지) ② 제품에서 방향(캐릭터·세계관·색을 싣는 한두 장면·시그니처 디테일) 도출 ③ 9개 패스로 수정. **고치기 전에 방향을 먼저 제안**하므로 중간에 방향을 잡아줄 수 있고, 이미 좋은 화면이면 "좋다"고 말하고 작은 다듬기만 제안한다.
- **설치(Claude Code)**:

```bash
claude plugin install unslop --marketplace heydamir/unslop
```

Codex는 저장소에서 바로 스킬을 설치한다.

```text
$skill-installer install https://github.com/heydamir/unslop/tree/main/skills/unslop
```

Antigravity는 `~/.gemini/config/skills/`로 폴더를 복사한다.
- **쓰는 법**:

```text
/unslop this dashboard
/unslop the hero of https://example.com
/unslop my landing page and make the story video so I can post it
```

- **원문의 설치/써 보기 프롬프트**:

```text
아래 공식 저장소의 README를 읽고 Unslop 스킬을 설치해 줘.
https://github.com/heydamir/unslop
1. README에 나온 설치 방법만 따라 해 줘.
2. 설치가 끝나면 어떤 9가지를 점검하는지 알려 줘.
3. 막히면 어디서 막혔는지 알려 주고 멈춰 줘.
```

```text
Unslop으로 지금 화면을 점검해 줘.
기능과 내용은 그대로 두고,
고칠 곳을 먼저 목록으로 보여 준 뒤 고쳐 줘.
```

- **주의**:
  - **CC BY 4.0** — 상업적 사용·수정·배포는 되지만 **저작자(Damir Sokolovsky) 표시와 저장소 링크**가 필요하다. MIT인 나머지 넷과 조건이 다르다.
  - 살아 있는 사이트 스냅샷·스토리 영상(10초 이하 정사각)을 만들려면 **Playwright + Chromium**, 영상은 **ffmpeg**가 추가로 필요하다.
  - 히어로에 쓸 장면·오브젝트를 이미지 생성 서비스(fal·Replicate·OpenAI images·Higgsfield)로 만들 수 있는데, **유료 생성 전에 프롬프트를 보여 주고 확인을 받는** 구조다. 대시보드·앱에는 거의 필요 없다.

---

## 원문 주장 대조 (2026-12-06)

| 원문 주장 | 확인 결과 | 판정 |
| --- | --- | --- |
| 다섯 개 모두 클로드 코워크·클로드 코드·챗GPT 워크·코덱스에서 설치 가능 | 파일·터미널을 만질 수 있는 에이전트면 된다는 전제는 맞다. 다만 README가 명시한 공식 목록은 도구마다 다르다 — Hallmark는 Claude Code·Codex·Cursor·OpenCode, Unslop은 Claude Code·Codex·Antigravity, 21st는 cursor·claude·codex·vscode·devin | 방향 일치, 목록은 도구별로 확인 필요 |
| Astryx — 메타가 만든 부품 세트 | `meta/astryx`. README: 메타 내부 8년, 사내 13,000+ 앱, 컴포넌트 150+, 현재 Beta, React 19+ | 일치 |
| Hallmark — 테마 50개 | README "fifty themes", 테마당 파일 1개(8KB 이하) | 일치 |
| 21st MCP — API 키 직접 발급 필요 | 설정 페이지·README 모두 키 발급 후 `x-api-key`/`API_KEY_21ST`로 넣는 방식. 옛 Magic 키는 전량 리셋 | 일치 |
| 21st MCP — 무료 계정 코드 가져오기 하루 2개 | 요금 페이지 "Free accounts copy 2 components a day, on the web, over MCP and in the CLI" | 일치 |
| Hairline — 마우스 호버에 반응하는 선 그림 | 아이소메트릭 선 그림 33종, 포인터 반응, CSS 변수 6개로 색·굵기 조정 | 일치 (개수는 원문에 없음) |
| Unslop — 9가지 항목 점검 | README의 패스 9개: spacing·color·icons·copy·type·layout·details·visuals·motion | 일치 |
| 21st MCP 키는 계정 비밀번호와 같다 | HTTP 헤더로 그대로 실리는 키이고, 운영사도 보안 사유로 옛 키를 전량 리셋했다 | 맞다 — 취급 주의 |

**원문에 없고 저장소에서 추가로 확인한 것**: 전부 파이썬·노드 같은 런타임 전제가 있다(Astryx는 React 19, Hallmark는 Node 18+, Hairline은 ESM·React 18 선택, Unslop 영상 기능은 Playwright·ffmpeg). 설치 전에 프로젝트 스택부터 확인해야 하는 이유다.

---

## 활용 메모 — 이미 톤이 정해진 프로젝트에 붙일 때

선립 톤(짙은 올리브 진초록 배경 · 흰 글씨 · 반경 0 · 장식 최소 · 정보 화면은 토스식 단순 UI)에서는 다섯 개를 "그대로 설치"하기보다 **제안된 팔레트와 반경만 빼고 검사·부품 기능을 가져오는** 쪽이 맞다.

1. **Astryx** — 컴포넌트 API와 접근성 상태는 그대로 쓰되, 테마는 `neutral`을 골라 CSS 변수만 올리브/흰색으로 덮는다. 반경 변수는 0으로. Beta라 프로덕션 의존은 신중하게.
2. **Hallmark** — 테마 50개 중 배경이 짙고 장식이 적은 것을 고르는 게 아니라, **테마는 버리고 Floor/Reflex 게이트만** 쓰는 편이 낫다. "모든 제목 위 라벨", "헤드라인 속 색 단어 하나" 같은 검사 항목이 이미 톤과 같은 방향이다.
3. **21st MCP** — 부품을 통째로 가져오면 반경·그림자가 따라온다. **검색으로 후보만 좁히고 코드는 참고**하는 용도가 무료 한도(하루 2개)와도 맞는다.
4. **Hairline** — `--hairline-plate`를 배경색으로, `--hairline-hi`를 흰색으로 두면 선 그림이 페이지 톤에 그대로 앉는다(이 배색은 권장안이지 검증된 프리셋은 아니다). 첫 화면 한 곳에만.
5. **Unslop** — 이미 돌아가는 화면을 고치는 쪽이라 개인 대시보드·랜딩 수정에 가장 직접적이다. 다만 CC BY 4.0이라 결과물을 공개·배포할 때 출처 표기가 필요하다.

---

## 확인하지 못했거나 조심할 것

- **원문 게시 이후 변동 가능**: 별 수·무료 한도·패키지 버전은 2026-12-06 값이다. 21st의 무료 한도와 요금은 정책 변경이 잦은 항목이라 쓸 때 다시 보는 게 안전하다.
- **원문의 "5종 모두 네 곳에서 설치"는 저장소 문서로 완전히 입증되지 않았다.** 도구별 공식 지원 목록이 다르므로, 쓰려는 에이전트가 그 도구의 README 목록에 있는지 먼저 확인해야 한다.
- **Astryx Beta**: README에 Beta라고 명시돼 있으나, 정확한 정식 릴리스 일정은 저장소에서 확인되지 않았다.
- **Hallmark 실사용 후기**: 설치·동작은 README 기준으로만 확인했다. 실제 페이지 품질 비교는 돌려 보지 않았다.
- **Hairline 그림 수**: README 표 기준 33개. 사이트에서 더 늘었을 수 있으나 이번 확인에서는 세지 않았다.
- **원문 프롬프트는 그대로 옮겼다.** 프롬프트 안의 "공식 문서만 따라 해 줘" 조건을 빼면 에이전트가 문서에 없는 설치법을 지어낼 수 있으니 임의로 줄이지 않는 게 좋다.
