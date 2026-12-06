---
image: "https://flylikeb.github.io/archive/assets/covers/2026-11-28-aeng_kkang-generate-icons-skill.webp"
title: "디자인 시스템에 맞춰 아이콘 세트를 새로 그려주는 'generate-icons' 스킬"
archive_category: frontend-design
date: 2026-11-28
summary: "디자인 시스템 톤에 맞춰 아이콘 세트를 새로 그려주는 generate-icons 스킬."
tags: ["아이콘", "디자인 시스템", "스킬"]
---

# 디자인 시스템에 맞춰 아이콘 세트를 새로 그려주는 'generate-icons' 스킬

- **작성자**: 앵깡공장공장장 (@aeng_kkang)
- **작성 시각**: 2026-11-28 11:13 (KST) · 오전 11:13 · 2026년 11월 28일
- **출처**: https://x.com/aeng_kkang/status/2126499786882941436
- **관련 링크**: https://github.com/sergiobanhos/generate-icons

---

## 본문

우리 서비스 스타일 그대로 아이콘 세트 그려주는 무료 스킬!

무료 아이콘 세트 갖다 쓰면 우리 화면이랑 묘하게 안 맞을때 많은데
이건 우리 디자인 시스템을 먼저 읽고 거기 맞춰서 아이콘을 새로 그려주는 스킬임다

이름은 generate-icons
Sergio Banhos가 26일에 올렸고 MIT라 무료임

뭘 해주냐면,
프로젝트 색·폰트 토큰이랑 지금 쓰는 아이콘을 훑어서 선 굵기, 모서리, 채움 같은 규칙을 파일로 먼저 정리함
규칙마다 어느 파일 몇번째 줄에서 가져왔는지까지 적어둠

근데 바로 다 그리는게 아님
6~8개만 먼저 그려서 우리 사이드바·버튼·빈 화면에 끼워보여주고
라이트·다크 둘다 지금 아이콘 옆에 놓고 비교시켜줌
OK 해야 그때 전체를 그림

디자인 시스템이 없으면 시작 스타일 8개 중에 고르면 됨
기존 아이콘 세트는 안 베끼고 새로 그려서 나온건 내꺼임
React·Vue 컴포넌트나 SVG로 뽑아주고 클로드 코드에 한줄로 깔림

무료 아이콘 섞어써서 화면이 짬뽕된 1인 개발자는 저장해놓고 쓸만한듯 ㅎㅎ

특히 디자이너 입장에선 전체 뽑기 전에 실제 화면에 끼운 샘플로 먼저 오케이 할수 있는게 제일 큼

https://github.com/sergiobanhos/generate-icons

---

## 저장소 요약

- **저장소**: [sergiobanhos/generate-icons](https://github.com/sergiobanhos/generate-icons) · MIT · 2026-11-26 공개 · 별 212개 (2026-11-30 확인)
- **목적**: 프로젝트의 디자인 시스템과 한 세트로 보이는 오리지널 아이콘 라이브러리를 만든다. 색·모양·굵기·타이포에 대해 프로젝트가 이미 말해 둔 것을 읽어 명시적 스타일 시트로 만들고, 몇 개로 먼저 증명한 뒤에야 전체를 그린다.
- **1단계 스캔**: `scripts/scan_design_system.py`가 토큰, 테마(라이트·다크), 폰트, 이미 쓰는 아이콘 라이브러리, 모서리 반경을 읽는다. 스캔으로 정해지지 않은 것(아이콘이 들어갈 자리, 크기, 프레임워크, 저장 위치)만 사람에게 묻는다.
- **2단계 스타일 시트**: `icon-style.json`에 그리드, 선 대 채움, 톤, 모서리 반경, 상태(기본·호버·액티브·비활성), 테마별 팔레트를 적는다. 결정마다 근거가 된 파일과 줄 번호를 함께 남긴다.
- **3단계 후보 목록**: `scripts/inventory.py`가 메뉴, 라우트, enum, 이모지에서 아이콘 후보를 제안한다.
- **4단계 샘플 승인**: 6~8개만 먼저 그려 사이드바·버튼·빈 화면 목업에 배치하고, 라이트·다크 양쪽에서 지금 쓰는 아이콘과 나란히 비교시킨다. 승인이나 수정을 받은 뒤에 전체 세트를 그린다.
- **산출물**: React, Vue, Svelte, React Native 컴포넌트 또는 순수 SVG. `size`·`title`·`currentColor`(또는 토큰 기반 톤)를 받는 tree-shaking 가능한 컴포넌트에 `svg/`, `sprite.svg`, `icons.css`, `manifest.json`, `catalog.html`, README가 함께 나온다. 배치마다 `scripts/validate.py`로 검증하고 `scripts/build.py`로 빌드하며, 피드백은 아이콘 단위로 받아 바뀐 것만 다시 빌드한다.
- **디자인 시스템이 없을 때**: 스타터 스타일 8종(outline, solid, duotone, soft 3D gradient, glossy app icon, flat color, pixel, hand-drawn) 중에서 고른다. `assets/style-gallery.html` 한 페이지에서 라이트·다크로 비교할 수 있다.
- **원칙**: 모든 경로를 스타일 그리드 위에 직접 그린다. Lucide, Heroicons, Phosphor, Material, SF Symbols, Font Awesome, Tabler 등에서 경로를 복사하지 않고 브랜드 로고를 손으로 재현하지도 않는다. 그래서 나온 결과물은 사용자 것이다.
- **설치**: `git clone https://github.com/sergiobanhos/generate-icons ~/.claude/skills/generate-icons` (프로젝트 하나에만 쓰려면 `.claude/skills/`), 이후 `/generate-icons` 또는 "우리 디자인 시스템에 맞춰 사이드바랑 주문 상태 아이콘 만들어줘" 같은 자연어로 호출한다. Python 3.8 이상(표준 라이브러리만) 필요, 카탈로그 확인용 헤드리스 브라우저는 선택.
