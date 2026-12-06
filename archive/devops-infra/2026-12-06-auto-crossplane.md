---
title: "Crossplane — 개발팀에 셀프서비스 자원 제공하기"
summary: "데이터베이스·네트워크 등 여러 자원을 팀에서 정한 API 하나로 묶는다. 개발자가 자원을 요청하면 컨트롤러가 생성하고 선언한 상태를 유지한다."
image: "https://flylikeb.github.io/archive/assets/covers/devops-infra.webp"
date: "2026-12-06"
archive_category: "devops-infra"
tags: ["자동화", "Crossplane", "플랫폼 엔지니어링"]
---

# Crossplane — 개발팀에 셀프서비스 자원 제공하기

데이터베이스·네트워크 등 여러 자원을 팀에서 정한 API 하나로 묶는다. 개발자가 자원을 요청하면 컨트롤러가 생성하고 선언한 상태를 유지한다.

## 실제 활용 근거

2025년 11월 CNCF 졸업 발표는 SAP, IBM, Elastic, Autodesk가 사내 플랫폼에 Crossplane을 사용한다고 밝혔다. [공개 자료](https://www.cncf.io/announcements/2025/11/06/cloud-native-computing-foundation-announces-graduation-of-crossplane/)

## 팀에서 적용할 때

테스트용 데이터베이스 한 종류부터 셀프서비스 API로 제공한다. 요청을 삭제했을 때 실제 데이터까지 지울지 운영 정책으로 먼저 결정한다.

## 프로젝트 정보

- [공식 저장소](https://github.com/crossplane/crossplane) · 2026년 12월 6일 조회 기준 GitHub 스타 12,304개
- [릴리스 v2.4.4](https://github.com/crossplane/crossplane/releases/tag/v2.4.4) · 2026-11-24
