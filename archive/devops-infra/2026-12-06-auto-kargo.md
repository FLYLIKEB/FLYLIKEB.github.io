---
title: "Kargo — 검증을 마친 빌드를 다음 환경으로 승격하기"
summary: "검증을 통과한 이미지와 설정을 개발·스테이징·운영 환경으로 차례로 승격한다. 서비스별 승인 시점과 승격 이력을 기록한다."
image: "https://flylikeb.github.io/archive/assets/covers/devops-infra.webp"
date: "2026-12-06"
archive_category: "devops-infra"
tags: ["자동화", "Kargo", "릴리스"]
---

# Kargo — 검증을 마친 빌드를 다음 환경으로 승격하기

검증을 통과한 이미지와 설정을 개발·스테이징·운영 환경으로 차례로 승격한다. 서비스별 승인 시점과 승격 이력을 기록한다.

## 실제 활용 근거

2026년 11월 Meta 엔지니어가 공개한 사례에서 Cloud Foundation 팀은 Kargo와 Argo CD를 함께 도입해 일상적인 앱 배포를 4시간 이상에서 수분으로 줄였다. [공개 자료](https://akuity.io/blog/how-meta-ships-app-updates-in-minutes-with-kargo-and-argo-cd)

## 팀에서 적용할 때

스테이징 테스트를 통과한 이미지의 다이제스트를 운영 승격에 그대로 사용한다. 운영 승인을 어느 단계에 둘지 배포 담당자와 정한다.

## 프로젝트 정보

- [공식 저장소](https://github.com/akuity/kargo) · 2026년 12월 6일 조회 기준 GitHub 스타 3,834개
- [릴리스 v1.12.8](https://github.com/akuity/kargo/releases/tag/v1.12.8) · 2026-12-02
