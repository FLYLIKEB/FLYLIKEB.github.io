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
<header><h1>DevOps · CI/CD · 서버</h1><p>GitHub Actions, CI/CD 파이프라인, 원격 서버·SSH·보안 운영.</p><p>3편</p></header>
<ul>
<li><time>12.06</time><div><a href="2026-12-06-github-actions-hardening-zizmor-pinact-oidc.html">GitHub Actions를 공격면에서 운영 도구로 — zizmor·pinact·harden-runner·actionlint·act, 그리고 OIDC 무키 배포까지</a><p>워크플로 정적 분석(zizmor)·버전 고정(pinact·lockfile)·러너 EDR(harden-runner)·문법 검사(actionlint)·로컬 실행(act)·OIDC 무키 배포를 2026-12 기준 설정과 함께 정리.</p></div></li>
<li><time>12.06</time><div><a href="2026-12-06-remote-server-ssh-hardening-and-monitoring.html">원격 서버 한 대를 안전하게 굴리기 — Tailscale SSH·Cloudflare Tunnel·ufw·fail2ban·Caddy, 그리고 Beszel·Dozzle·Uptime Kuma·Lazydocker</a><p>공인 IP에 22번을 열지 않고 서버에 들어가는 법(Tailscale SSH·Cloudflare Tunnel), 최소 방화벽·자동 차단·SSH 감사, Caddy HTTPS, 가벼운 모니터링 4종의 2026-12 기준 설치와 설정.</p></div></li>
<li><time>12.06</time><div><a href="2026-12-06-zero-downtime-deploy-kamal-coolify-dokploy.html">혼자서 무중단 배포까지 — Kamal 2·Coolify·Dokploy로 서버 한 대에 올리고, buildx 캐시로 빌드를 줄이는 실전 구성</a><p>Kamal 2의 kamal-proxy 무중단 교체, Coolify·Dokploy의 셀프호스팅 PaaS, Docker 멀티스테이지와 GitHub Actions 캐시, 환경 보호 규칙·롤백까지 2026-12 기준 실제 명령과 설정.</p></div></li>
</ul>
</main></body></html>
{:/nomarkdown}
