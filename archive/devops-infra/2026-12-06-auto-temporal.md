---
title: "Temporal — 중단된 서비스 간 작업 이어가기"
summary: "여러 서비스에 걸친 주문·정산·AI 작업의 실행 이력을 보관한다. 워커가 중단되어도 완료된 단계부터 작업을 이어갈 수 있다."
image: "https://flylikeb.github.io/archive/assets/covers/devops-infra.webp"
date: "2026-12-06"
archive_category: "devops-infra"
tags: ["자동화", "Temporal", "워크플로 엔진"]
---

# Temporal — 중단된 서비스 간 작업 이어가기

여러 서비스에 걸친 주문·정산·AI 작업의 실행 이력을 보관한다. 워커가 중단되어도 완료된 단계부터 작업을 이어갈 수 있다.

## 실제 활용 근거

Replay 2026에서 OpenAI 인프라 책임자는 2025년 1분기 도입 후 1년 안에 사용량이 60배로 늘었고, 에이전트와 인프라 작업에 쓰고 있다고 밝혔다. [공개 자료](https://temporal.io/blog/replay-26-introduction-to-temporal)

## 팀에서 적용할 때

주문 한 건을 처리하다 외부 API 응답 직후 워커가 재시작되는 상황을 시험한다. 같은 결제 요청이 두 번 처리되지 않도록 외부 호출에 멱등성 키를 둔다.

## 프로젝트 정보

- [공식 저장소](https://github.com/temporalio/temporal) · 2026년 12월 6일 조회 기준 GitHub 스타 24,899개
- [릴리스 v1.32.2](https://github.com/temporalio/temporal/releases/tag/v1.32.2) · 2026-11-02
