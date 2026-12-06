---
image: "https://flylikeb.github.io/archive/assets/covers/2026-11-30-unjeon_auto-diagram-design-skill.webp"
title: "다이어그램 52종을 브랜드 톤으로 뽑아주는 'diagram-design' 스킬"
archive_category: frontend-design
date: 2026-11-30
summary: "다이어그램 52종을 브랜드 톤으로 뽑아주는 diagram-design 스킬(깃허브 스타 7.5만)."
tags: ["다이어그램", "브랜드 톤", "스킬"]
---

# 다이어그램 52종을 브랜드 톤으로 뽑아주는 'diagram-design' 스킬

- **작성자**: 운전자동화 (@unjeon_auto)
- **작성 시각**: 2026-11-30 08:24 (KST) · 오전 8:24 · 2026년 11월 30일
- **출처**: https://x.com/unjeon_auto/status/2127181929950871926
- **관련 링크**: https://github.com/cathrynlavery/diagram-design

---

## 본문

깃허브 오늘의 저장소 1위까지 찍었던 다이어그램 스킬, 별이 7만 5천 개임

"우리 앱 구조도 그려줘" 한마디면 에이전트가 종류 골라서 HTML 파일 하나로 뽑아줌
아키텍처 그림, 사분면 표, 순서도 같은 거 52종
사이트 주소 넣으면 거기 색이랑 폰트 가져와서 그다음 그림부터 내 브랜드 톤으로 맞춰줌
draw.io, 머메이드, 엑스칼리드로 파일 불러오기, PNG랑 SVG 내보내기까지 됨

MIT 라이선스 무료, 클로드 코드는 플러그인 마켓에서 바로 설치
자동화 파이프라인 구조 설명할 때 딱 쓰기 좋을 듯

---

## 작성자 타래

### 타래 1

저장소:
https://github.com/cathrynlavery/diagram-design

---

## 저장소 요약

- **저장소**: [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) · MIT (Copyright (c) 2025 Cathryn Lavery) · 별 75,612개 (2026-11-30 확인) · 2026-04-16 공개
- **스킬 경로**: `skills/diagram-design/SKILL.md` (에이전트 스킬 규격을 읽는 Cursor, Claude Code, Codex, Qoder, GitHub Copilot, Gemini CLI, Cline, Windsurf, Amp 등에서 동작)
- **출력물**: 다이어그램 하나를 자체 완결형 HTML 파일 하나로 만든다. 인라인 SVG에 빌드 단계·자바스크립트·외부 이미지 의존이 없고, 파일을 더블클릭하면 브라우저에서 바로 열린다. 유형마다 밝은 미니멀·어두운 미니멀·풀 에디토리얼 3가지 변형이 있다.
- **52종 유형**: 아키텍처, 아키텍처 델타, 하이레벨 개요, IT 현황도, 액소노메트릭 평면, 분해 액소노메트릭, 순서도, 시퀀스, 상태 머신, ER/데이터 모델, DB 스키마, 데이터 흐름, 프로세스, 스텝, 타임라인, 스윔레인, 유저 저니, 서비스 블루프린트, 사분면, 레이더/스파이더, 극좌표, 루프/플라이휠, 내재형, 트리, 조직도, 레이어 스택, 벤, 피라미드/퍼널, 트리맵, 유닛 그리드, 히트맵, 바 차트, 워터폴, 라인(슬로프그래프·리지라인·스트림그래프·범프), 간트, 산점도(버블·비즈스웜·박스플롯), Sankey, 피시본, 워들리 맵, 칸반, git 그래프, 스토리 맵, 이벤트 모델링, 배포도, 의존성 그래프(아크 다이어그램), UML 클래스, 스케줄 네트워크, 메달리온, DP 통합, DP 보안 매트릭스, 요구사항 추적표, SBGN.
- **브랜드 온보딩**: "onboard diagram-design to https://내사이트.com" 한마디로 홈페이지를 읽어 대표 팔레트와 폰트 스택을 뽑고, 이를 `paper`·`ink`·`muted`·`accent`·`link` 같은 의미 역할에 매핑해 `references/style-guide.md`에 토큰으로 기록한다. 쓰기 전에 WCAG AA 대비(본문 4.5:1, 필수 표식 3:1)를 검사해 미달 색은 조정안을 제시하고, 어떤 출처에서 어떤 값을 가져왔는지 영수증 형태로 남긴다.
- **가져오기**: draw.io/diagrams.net, Mermaid, Excalidraw, PlantUML 원본을 같은 내용으로 이 디자인 시스템에 맞춰 다시 그린다. `/diagram-design:import-drawio`, `/diagram-design:import-mermaid` 같은 명령과 자연어 요청을 모두 지원한다.
- **내보내기**: `/export-diagram`으로 SVG 또는 PNG를 뽑는다. SVG는 구글 폰트를 주입해 브라우저·Figma·Illustrator에서 단독으로 열리고, PNG는 Playwright로 기본 2배율 래스터화한다(필요 시 `--scale=3`).
- **설치**: `npx skills add cathrynlavery/diagram-design` (여러 호스트에 한 번에 설치), Claude Code는 `/plugin marketplace add cathrynlavery/diagram-design` 후 `/plugin install diagram-design@diagram-design`, Codex는 `codex plugin marketplace add` 로 설치한다. `npx skills add` 방식은 마켓플레이스 자동 업데이트를 따라가지 않으므로 `npx skills update diagram-design`으로 갱신한다.
- **설계 철학(스킬 본문)**: "가장 좋은 편집은 삭제"다. 노드 하나는 하나의 개념, 연결선 하나는 하나의 정보를 담고, 강조색(coral)은 다이어그램당 1~2개 초점 노드에만 쓴다. 밀도 목표는 10점 만점에 4, 노드가 9개를 넘으면 두 장으로 나누는 쪽을 택한다.
