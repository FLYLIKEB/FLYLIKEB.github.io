---
title: "Prefect — Python 배치의 예약 실행과 재시도"
summary: "기존 Python 함수를 예약·재시도 가능한 작업으로 등록한다. 매일 돌아가는 수집기나 모델 추론 배치의 실행 상태를 한곳에서 확인할 수 있다."
image: "https://flylikeb.github.io/archive/assets/covers/devops-infra.webp"
date: "2026-12-06"
archive_category: "devops-infra"
tags: ["자동화", "Prefect", "데이터 파이프라인"]
---

# Prefect — Python 배치의 예약 실행과 재시도

기존 Python 함수를 예약·재시도 가능한 작업으로 등록한다. 매일 돌아가는 수집기나 모델 추론 배치의 실행 상태를 한곳에서 확인할 수 있다.

## 실제 활용 근거

2026년 Prefect는 Snowflake와의 통합 확대를 발표하며 공동 고객 HNI Corporation이 Snowflake 데이터 파이프라인을 운영하는 사례를 공개했다. [공개 자료](https://www.prefect.io/blog/snowflake-marketplace)

## 팀에서 적용할 때

기존 수집 함수 하나를 플로로 등록하고 API 호출 제한과 일시 장애의 재시도 조건을 나눈다. 실패한 날짜의 데이터만 다시 수집할 수 있게 입력을 명시한다.

## 프로젝트 정보

- [공식 저장소](https://github.com/PrefectHQ/prefect) · 2026년 12월 6일 조회 기준 GitHub 스타 24,291개
- [릴리스 3.9.6](https://github.com/PrefectHQ/prefect/releases/tag/3.9.6) · 2026-11-30
