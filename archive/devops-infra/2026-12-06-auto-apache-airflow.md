---
title: "Apache Airflow — 의존성이 있는 데이터 배치 예약하기"
summary: "예약 배치의 의존 관계를 DAG로 정의한다. 데이터 적재 뒤 품질 검사와 집계를 차례로 실행하고 실패한 구간을 다시 돌릴 수 있다."
image: "https://flylikeb.github.io/archive/assets/covers/devops-infra.webp"
date: "2026-12-06"
archive_category: "devops-infra"
tags: ["자동화", "Apache Airflow", "데이터 파이프라인"]
---

# Apache Airflow — 의존성이 있는 데이터 배치 예약하기

예약 배치의 의존 관계를 DAG로 정의한다. 데이터 적재 뒤 품질 검사와 집계를 차례로 실행하고 실패한 구간을 다시 돌릴 수 있다.

## 실제 활용 근거

Apache 프로젝트는 2026년 11월 6일 Airflow 3.4.0을 발표했다. 기존 배치 운영팀이 최근 3.x 계열로의 전환을 평가할 때 참고할 수 있다. [공개 자료](https://airflow.apache.org/announcements/)

## 팀에서 적용할 때

날짜별 적재와 품질 검사를 하나의 DAG로 구성한다. 특정 날짜의 실패 단계를 재실행해 다른 날짜의 집계가 바뀌지 않는지 확인한다.

## 프로젝트 정보

- [공식 저장소](https://github.com/apache/airflow) · 2026년 12월 6일 조회 기준 GitHub 스타 47,852개
- [릴리스 ts-sdk/1.0.0](https://github.com/apache/airflow/releases/tag/ts-sdk/1.0.0) · 2026-11-13
