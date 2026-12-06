---
title: "Windmill — 팀 스크립트를 예약 작업과 내부 도구로 공유하기"
summary: "Python·TypeScript·SQL 스크립트를 예약 작업, API, 내부용 화면으로 공유한다. 운영팀이 반복 실행하는 데이터 조회나 보고서 생성에 적용할 수 있다."
image: "https://flylikeb.github.io/archive/assets/covers/devops-infra.webp"
date: "2026-12-06"
archive_category: "devops-infra"
tags: ["자동화", "Windmill", "내부 도구"]
---

# Windmill — 팀 스크립트를 예약 작업과 내부 도구로 공유하기

Python·TypeScript·SQL 스크립트를 예약 작업, API, 내부용 화면으로 공유한다. 운영팀이 반복 실행하는 데이터 조회나 보고서 생성에 적용할 수 있다.

## 실제 활용 근거

CFA Institute는 2026년 1월 사례에서 Jira 등 여러 시스템의 데이터를 가공하고 Grafana에 전달하는 모니터링 흐름을 Windmill로 운영한다고 밝혔다. [공개 자료](https://www.windmill.dev/case-studies/cfa-institute)

## 팀에서 적용할 때

반복해서 요청받는 읽기 전용 보고서부터 등록한다. 실행 권한과 스크립트 수정 권한을 나누고 보고서 생성 실패를 실행 기록에서 추적한다.

## 프로젝트 정보

- [공식 저장소](https://github.com/windmill-labs/windmill) · 2026년 12월 6일 조회 기준 GitHub 스타 19,006개
- [릴리스 v1.900.0](https://github.com/windmill-labs/windmill/releases/tag/v1.900.0) · 2026-12-06
