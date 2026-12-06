---
title: "Kyverno — Kubernetes 배포 정책 자동 점검"
summary: "Kubernetes 자원에 적용할 정책을 코드로 관리한다. 예를 들어 필수 라벨을 검증하거나 컨테이너 이미지 서명 정책을 여러 팀에 공통 적용한다."
image: "https://flylikeb.github.io/archive/assets/covers/devops-infra.webp"
date: "2026-12-06"
archive_category: "devops-infra"
tags: ["자동화", "Kyverno", "정책 자동화"]
---

# Kyverno — Kubernetes 배포 정책 자동 점검

Kubernetes 자원에 적용할 정책을 코드로 관리한다. 예를 들어 필수 라벨을 검증하거나 컨테이너 이미지 서명 정책을 여러 팀에 공통 적용한다.

## 실제 활용 근거

2026년 3월 CNCF 졸업 발표에 따르면 프로젝트의 GitHub 스타는 CNCF 합류 당시 574개에서 9천 개 이상으로 증가했다. CNCF는 기업 운영 환경에서의 채택을 졸업 배경으로 꼽았다. [공개 자료](https://www.cncf.io/announcements/2026/03/24/cloud-native-computing-foundation-announces-kyvernos-graduation/)

## 팀에서 적용할 때

필수 라벨 정책을 감사 모드로 적용해 기존 워크로드의 위반 건수를 먼저 확인한다. 예외 대상과 담당자를 정한 뒤 신규 배포부터 차단한다.

## 프로젝트 정보

- [공식 저장소](https://github.com/kyverno/kyverno) · 2026년 12월 6일 조회 기준 GitHub 스타 8,416개
- [릴리스 v1.20.0](https://github.com/kyverno/kyverno/releases/tag/v1.20.0) · 2026-11-12
