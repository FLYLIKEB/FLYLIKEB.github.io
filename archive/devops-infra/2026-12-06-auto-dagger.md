---
title: "Dagger — 로컬과 CI에서 같은 빌드 실행하기"
summary: "빌드·테스트 단계를 코드로 작성해 컨테이너에서 실행한다. 개발자가 노트북에서 CI와 같은 작업을 재현하고 공통 단계를 모듈로 공유할 수 있다."
image: "https://flylikeb.github.io/archive/assets/covers/devops-infra.webp"
date: "2026-12-06"
archive_category: "devops-infra"
tags: ["자동화", "Dagger", "CI"]
---

# Dagger — 로컬과 CI에서 같은 빌드 실행하기

빌드·테스트 단계를 코드로 작성해 컨테이너에서 실행한다. 개발자가 노트북에서 CI와 같은 작업을 재현하고 공통 단계를 모듈로 공유할 수 있다.

## 실제 활용 근거

2025년 2월 공개한 사례에서 Puzzle ITC는 KubeVirt의 임시 가상 머신에 Dagger 엔진을 띄우고 GitLab·Argo CD와 연동해 CI 작업을 격리했다. [공개 자료](https://dagger.io/blog/puzzle-case-study/)

## 팀에서 적용할 때

실패가 잦은 테스트 하나를 모듈로 옮겨 로컬과 CI에서 같은 입력으로 돌린다. 캐시가 비어 있을 때와 채워졌을 때의 실행 시간도 비교한다.

## 프로젝트 정보

- [공식 저장소](https://github.com/dagger/dagger) · 2026년 12월 6일 조회 기준 GitHub 스타 16,678개
- [릴리스 v0.21.12](https://github.com/dagger/dagger/releases/tag/v0.21.12) · 2026-11-17
