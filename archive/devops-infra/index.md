---
layout: none
title: "DevOps · CI/CD · 서버 — 선립"
---
{::nomarkdown}
<!doctype html><html lang="ko"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>DevOps · CI/CD · 서버 — 선립</title><style>
* {box-sizing:border-box}
body {margin:0; background:#f8f5ee; color:#29251f; font:1rem/1.65 system-ui,sans-serif; word-break:keep-all; overflow-wrap:anywhere}
main {max-width:64rem; margin:auto; padding:clamp(1.25rem,5vw,4.5rem)}
header {border-top:4px solid #832f34; padding-top:1.25rem}
h1,h2,li a {font-family:Georgia,'AppleMyungjo','Batang',serif}
h1 {font-size:clamp(3rem,8vw,6rem); line-height:1.15; margin:.25em 0}
h2 {font-size:clamp(1.6rem,4vw,2.4rem); line-height:1.35; margin:0}
small,time {color:#80343b; font:500 .85rem/1.5 system-ui,sans-serif; white-space:nowrap}
nav {display:flex; flex-wrap:wrap; gap:.3rem 1.4rem; border-block:1px solid #bbb1a3; padding:.7rem 0}
a {color:inherit; text-underline-offset:.25em}
nav a {padding:.35rem 0; font-size:.9rem}
a:hover,a:focus-visible {color:#832f34}
section {margin:3rem 0; scroll-margin-top:1rem}
section>p,li p,aside {color:#635b50}
ul {list-style:none; padding:0}
li {display:grid; grid-template-columns:3.2rem 1fr; gap:.5rem; padding:1rem 0; border-top:1px solid #d6cec0}
li a {font-size:1.22rem; font-weight:bold}
li p {margin:.3rem 0 0}
aside {font-size:.875rem; margin:1rem 0}
</style></head><body><main>
<nav aria-label="상위 폴더"><a href="../#devops-infra">← 전체 아카이브</a></nav>
<header><h1>DevOps · CI/CD · 서버</h1><p>GitHub Actions, CI/CD 파이프라인, 원격 서버·SSH·보안 운영.</p><p>23편</p></header>
<ul>
<li><time>12.06</time><div><a href="2026-12-06-auto-airbyte.html">Airbyte — 업무 시스템 데이터를 웨어하우스로 복제하기</a><p>데이터베이스와 SaaS에서 웨어하우스로 데이터를 복제한다. 원천별 커넥터와 동기화 주기를 관리해 수집 배치를 각각 유지하는 부담을 줄인다.</p></div></li>
<li><time>12.06</time><div><a href="2026-12-06-auto-apache-airflow.html">Apache Airflow — 의존성이 있는 데이터 배치 예약하기</a><p>예약 배치의 의존 관계를 DAG로 정의한다. 데이터 적재 뒤 품질 검사와 집계를 차례로 실행하고 실패한 구간을 다시 돌릴 수 있다.</p></div></li>
<li><time>12.06</time><div><a href="2026-12-06-auto-argo-cd.html">Argo CD — Git 변경을 클러스터 배포로 연결하기</a><p>Git에 승인된 Kubernetes 매니페스트와 클러스터를 비교하고 배포 상태를 자동 동기화한다. 환경별 설정을 Git에서 검토하는 배포팀에 맞는다.</p></div></li>
<li><time>12.06</time><div><a href="2026-12-06-auto-backstage-software-templates.html">Backstage Software Templates — 포털에서 새 서비스 저장소 만들기</a><p>개발자가 포털에서 양식을 채우면 저장소 생성·프로젝트 초기화·카탈로그 등록을 한 흐름으로 실행한다. 플랫폼팀은 팀별 서비스 생성 절차를 템플릿으로 배포한다.</p></div></li>
<li><time>12.06</time><div><a href="2026-12-06-auto-crossplane.html">Crossplane — 개발팀에 셀프서비스 자원 제공하기</a><p>데이터베이스·네트워크 등 여러 자원을 팀에서 정한 API 하나로 묶는다. 개발자가 자원을 요청하면 컨트롤러가 생성하고 선언한 상태를 유지한다.</p></div></li>
<li><time>12.06</time><div><a href="2026-12-06-auto-dagger.html">Dagger — 로컬과 CI에서 같은 빌드 실행하기</a><p>빌드·테스트 단계를 코드로 작성해 컨테이너에서 실행한다. 개발자가 노트북에서 CI와 같은 작업을 재현하고 공통 단계를 모듈로 공유할 수 있다.</p></div></li>
<li><time>12.06</time><div><a href="2026-12-06-auto-dagster.html">Dagster — 데이터 자산 간 의존 관계와 갱신 추적</a><p>데이터셋을 자산으로 정의하고 선후 관계, 갱신 주기, 실행 이력을 함께 관리한다. 원천 테이블 변경이 어느 지표에 영향을 주는지 추적할 수 있다.</p></div></li>
<li><time>12.06</time><div><a href="2026-12-06-auto-flux.html">Flux — 여러 클러스터의 Helm 설정 동기화</a><p>Git·OCI 저장소에서 선언한 구성을 읽어 Kubernetes에 반영한다. 여러 클러스터의 Helm 릴리스와 설정을 팀별로 관리할 수 있다.</p></div></li>
<li><time>12.06</time><div><a href="2026-12-06-auto-inngest.html">Inngest — 제품 이벤트에서 백그라운드 작업 시작하기</a><p>제품 이벤트를 받아 비동기 함수를 실행한다. 긴 작업을 재시도 가능한 단계로 나누고, 실패한 실행의 기록을 따라갈 수 있다.</p></div></li>
<li><time>12.06</time><div><a href="2026-12-06-auto-kargo.html">Kargo — 검증을 마친 빌드를 다음 환경으로 승격하기</a><p>검증을 통과한 이미지와 설정을 개발·스테이징·운영 환경으로 차례로 승격한다. 서비스별 승인 시점과 승격 이력을 기록한다.</p></div></li>
<li><time>12.06</time><div><a href="2026-12-06-auto-keda.html">KEDA — 메시지 대기열에 맞춰 워커 수 조절하기</a><p>큐에 쌓인 메시지나 이벤트의 양에 맞춰 Kubernetes 워커 수를 조절한다. 간헐적으로 몰리는 비동기 작업에 맞춰 유휴 복제본을 줄일 수 있다.</p></div></li>
<li><time>12.06</time><div><a href="2026-12-06-auto-kestra.html">Kestra — 파일 도착부터 적재 알림까지 연결하기</a><p>YAML로 일정, 이벤트 트리거, 플러그인 작업을 조합한다. 파일 도착을 감지해 적재·변환·알림까지 이어지는 흐름을 관리할 수 있다.</p></div></li>
<li><time>12.06</time><div><a href="2026-12-06-auto-kyverno.html">Kyverno — Kubernetes 배포 정책 자동 점검</a><p>Kubernetes 자원에 적용할 정책을 코드로 관리한다. 예를 들어 필수 라벨을 검증하거나 컨테이너 이미지 서명 정책을 여러 팀에 공통 적용한다.</p></div></li>
<li><time>12.06</time><div><a href="2026-12-06-auto-n8n.html">n8n — 여러 SaaS를 거치는 승인 업무 연결하기</a><p>웹훅, 외부 서비스 API, 승인 단계를 시각적으로 연결한다. 계정 복구처럼 사람의 확인이 필요하고 여러 SaaS에 변경을 반영해야 하는 업무에 쓸 수 있다.</p></div></li>
<li><time>12.06</time><div><a href="2026-12-06-auto-opentofu.html">OpenTofu — 클라우드 자원 변경을 적용 전에 검토하기</a><p>클라우드 자원을 코드로 정의하고 계획 단계에서 변경 내역을 검토한 뒤 적용한다. 여러 환경을 관리하는 인프라팀이 동일한 검토 절차를 반복할 수 있다.</p></div></li>
<li><time>12.06</time><div><a href="2026-12-06-auto-prefect.html">Prefect — Python 배치의 예약 실행과 재시도</a><p>기존 Python 함수를 예약·재시도 가능한 작업으로 등록한다. 매일 돌아가는 수집기나 모델 추론 배치의 실행 상태를 한곳에서 확인할 수 있다.</p></div></li>
<li><time>12.06</time><div><a href="2026-12-06-auto-renovate.html">Renovate — 의존성 업데이트 PR을 팀 일정에 맞춰 열기</a><p>여러 저장소에서 패키지·컨테이너 이미지 버전을 찾아 업데이트 PR을 연다. 팀이 정한 일정과 그룹 규칙으로 검토량을 조절한다.</p></div></li>
<li><time>12.06</time><div><a href="2026-12-06-auto-temporal.html">Temporal — 중단된 서비스 간 작업 이어가기</a><p>여러 서비스에 걸친 주문·정산·AI 작업의 실행 이력을 보관한다. 워커가 중단되어도 완료된 단계부터 작업을 이어갈 수 있다.</p></div></li>
<li><time>12.06</time><div><a href="2026-12-06-auto-trigger-dev.html">Trigger.dev — TypeScript 장시간 작업을 웹 요청에서 분리하기</a><p>TypeScript로 장시간 작업을 정의하고 웹 요청 수명과 분리해 실행한다. 대용량 파일 처리나 AI 추론처럼 오래 걸리는 작업의 큐와 재시도를 관리할 수 있다.</p></div></li>
<li><time>12.06</time><div><a href="2026-12-06-auto-windmill.html">Windmill — 팀 스크립트를 예약 작업과 내부 도구로 공유하기</a><p>Python·TypeScript·SQL 스크립트를 예약 작업, API, 내부용 화면으로 공유한다. 운영팀이 반복 실행하는 데이터 조회나 보고서 생성에 적용할 수 있다.</p></div></li>
<li><time>12.06</time><div><a href="2026-12-06-github-actions-hardening-zizmor-pinact-oidc.html">GitHub Actions를 공격면에서 운영 도구로 — zizmor·pinact·harden-runner·actionlint·act, 그리고 OIDC 무키 배포까지</a><p>워크플로 정적 분석(zizmor)·버전 고정(pinact·lockfile)·러너 EDR(harden-runner)·문법 검사(actionlint)·로컬 실행(act)·OIDC 무키 배포를 2026-12 기준 설정과 함께 정리.</p></div></li>
<li><time>12.06</time><div><a href="2026-12-06-remote-server-ssh-hardening-and-monitoring.html">원격 서버 한 대를 안전하게 굴리기 — Tailscale SSH·Cloudflare Tunnel·ufw·fail2ban·Caddy, 그리고 Beszel·Dozzle·Uptime Kuma·Lazydocker</a><p>공인 IP에 22번을 열지 않고 서버에 들어가는 법(Tailscale SSH·Cloudflare Tunnel), 최소 방화벽·자동 차단·SSH 감사, Caddy HTTPS, 가벼운 모니터링 4종의 2026-12 기준 설치와 설정.</p></div></li>
<li><time>12.06</time><div><a href="2026-12-06-zero-downtime-deploy-kamal-coolify-dokploy.html">혼자서 무중단 배포까지 — Kamal 2·Coolify·Dokploy로 서버 한 대에 올리고, buildx 캐시로 빌드를 줄이는 실전 구성</a><p>Kamal 2의 kamal-proxy 무중단 교체, Coolify·Dokploy의 셀프호스팅 PaaS, Docker 멀티스테이지와 GitHub Actions 캐시, 환경 보호 규칙·롤백까지 2026-12 기준 실제 명령과 설정.</p></div></li>
</ul>
</main></body></html>
{:/nomarkdown}
