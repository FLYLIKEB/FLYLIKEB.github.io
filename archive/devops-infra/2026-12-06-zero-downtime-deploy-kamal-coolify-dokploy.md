---
image: "https://flylikeb.github.io/archive/assets/covers/devops-infra.webp"
title: "혼자서 무중단 배포까지 — Kamal 2·Coolify·Dokploy로 서버 한 대에 올리고, buildx 캐시로 빌드를 줄이는 실전 구성"
archive_category: devops-infra
date: 2026-12-06
summary: "Kamal 2의 kamal-proxy 무중단 교체, Coolify·Dokploy의 셀프호스팅 PaaS, Docker 멀티스테이지와 GitHub Actions 캐시, 환경 보호 규칙·롤백까지 2026-12 기준 실제 명령과 설정."
tags: ["CI/CD", "무중단 배포", "Kamal", "Coolify", "Docker"]
---

# 혼자서 무중단 배포까지 — Kamal 2·Coolify·Dokploy로 서버 한 대에 올리고, buildx 캐시로 빌드를 줄이는 실전 구성

- **조사 목적**: 사이드 프로젝트·1인 서비스에서 "배포"는 대개 `git push` 후 서버에 SSH로 들어가 `git pull && docker compose up -d`를 치는 일이다. 이 방식은 ① 30초~수 분의 다운타임 ② 롤백 수작업 ③ "지금 어떤 커밋이 떠 있는지" 불명확이라는 세 가지를 같이 가져온다. 이 글은 **서버 한 대**에서 무중단·롤백·프리뷰를 얻는 세 가지 경로(Kamal, Coolify, Dokploy)와, 빌드 시간을 줄이는 Docker 캐시 설정을 확인한 대로 정리했다.
- **확인 시각**: 2026-12-06 (KST). 저장소·스타·릴리스는 `gh api`, 명령·설정은 각 공식 문서(kamal-deploy.org, coollabs.io, dokploy.com, docs.docker.com)에서 읽었다.
- **검증 원칙**: 요금·플랜·클라우드 한도는 변한다. 여기 적힌 것은 **2026-12-06 기준 저장소/문서에 적힌 사실**이고, 실제 견적은 각 사이트에서 다시 확인해야 한다. 직접 배포를 수행해 본 것은 아니다.

---

## 3줄 결론

1. **"앱 하나 + 서버 한 대"면 Kamal 2가 가장 작다.** `kamal setup` 한 번으로 Docker 설치·이미지 푸시·`kamal-proxy` 기동·헬스체크 후 트래픽 전환·이전 컨테이너 정지까지 자동이다. 설정은 `config/deploy.yml` 한 파일이고, GitHub Actions에서는 `kamal deploy` 한 줄이면 된다.
2. **"여러 앱 + DB + 프리뷰"면 Coolify 또는 Dokploy.** 둘 다 셀프호스팅 PaaS로, Git push 자동 배포·PR 프리뷰·원클릭 롤백·자동 HTTPS를 제공한다. 차이는 **운영 성숙도(Coolify)** vs **프리뷰/템플릿·에이전트 친화(Dokploy)**다. 대신 패널 자체가 공격면이 되므로 앞 글의 원격 서버 보안이 전제다.
3. **빌드 시간은 캐시가 절반이다.** 멀티스테이지 Dockerfile + `cache-from/to: type=gha`(또는 레지스트리 캐시)로 의존성 레이어를 재사용하고, **배포는 헬스체크가 통과한 뒤에만** 전환한다. 무중단의 본체는 "새 컨테이너가 정상인지 확인한 뒤 스위치"라는 순서다.

### 한 장 요약 (2026-12-06 조회)

| 도구 | 성격 | 라이선스 | 스타 | 최신 | 한 대에서의 현실 |
| --- | --- | --- | --- | --- | --- |
| [Kamal](https://github.com/basecamp/kamal) | CLI 배포 도구(+kamal-proxy) | MIT | 14,793★ | v2.12.0 (2026-06-18) | 앱 1개·서버 1대에 최적. 여러 앱은 포트/호스트 설계 필요 |
| [Coolify](https://github.com/coollabsio/coolify) | 셀프호스팅 PaaS | Apache-2.0 | 67,908★ | v4.7.10 (2026-11-28) | 패널+앱+DB를 한 서버에. 서버 스펙·백업 설계 필요 |
| [Dokploy](https://github.com/Dokploy/dokploy) | 셀프호스팅 PaaS | Apache-2.0(일부 `/proprietary`) | 38,921★ | v0.31.8 (2026-12-04) | PR 프리뷰·롤백·템플릿 700+. 상용 기능 경계 확인 |
| [buildx](https://github.com/docker/buildx) | 확장 빌드(BuildKit) | Apache-2.0 | 4,555★ | v0.39.1 (2026-11-19) | 캐시 백엔드 선택이 핵심 |
| [build-push-action](https://github.com/docker/build-push-action) | GH Actions용 빌드/푸시 | Apache-2.0 | 5,446★ | v7.4.0 (2026-09-15) | `cache-from/to` 자동 인증 |
| [Dagger](https://github.com/dagger/dagger) | 파이프라인을 코드로 | Apache-2.0 | 16,678★ | v0.21.12 (2026-11-17) | 로컬·CI 동일 실행. 학습 비용 |
| [Watchtower](https://github.com/containrrr/watchtower) | 컨테이너 자동 업데이트 | Apache-2.0 | 24,558★ | v1.7.1 (2023-11-11) | **운영 자동 업데이트 용도로는 비권장**(아래 ⑥) |

---

## ① 무중단 배포의 최소 조건

어떤 도구를 쓰든 성립해야 하는 순서가 있다.

1. **새 버전을 별도 컨테이너로 띄운다** (기존 컨테이너는 계속 서비스).
2. **헬스체크가 통과할 때까지 기다린다.** HTTP 200만 보지 말고, DB 연결·마이그레이션 상태를 반영한 엔드포인트(`/up`, `/healthz`)를 쓴다.
3. **프록시가 트래픽을 새 컨테이너로 돌린다.**
4. **이전 컨테이너를 정지하고 이미지를 정리한다.**
5. **실패하면 이전 컨테이너로 되돌린다**(프록시 설정만 되돌리면 되므로 수 초).

이 5단계를 직접 스크립트로 짜면 대개 2번에서 무너진다. "컨테이너가 떴다"와 "요청을 받을 준비가 됐다"는 다르기 때문이다. 그래서 아래 도구들은 **2→3 전환을 프록시가 책임지는 구조**를 쓴다.

---

## ② Kamal 2 — `kamal-proxy`가 요청을 갈아끼운다

- 저장소: [basecamp/kamal](https://github.com/basecamp/kamal) · **MIT** · **14,793★** · 최신 **v2.12.0**(2026-06-18)
- 구조: SSHKit으로 서버에 명령을 보내고, Docker로 이미지를 빌드/푸시하고, **kamal-proxy**(80/443)가 컨테이너 사이를 전환한다. "Rails 앱용"으로 시작했지만 **Dockerfile이 있으면 어떤 앱이든** 된다(README).

**설치·초기 배포** (공식 문서)

```bash
gem install kamal          # Ruby 환경
kamal init                 # config/deploy.yml, .kamal/secrets 생성
```

```yaml
# config/deploy.yml — 문서의 최소 예시
service: hey
image: 37s/hey
servers:
  - 192.168.0.1
  - 192.168.0.2
registry:
  username: registry-user-name
  password:
    - KAMAL_REGISTRY_PASSWORD
builder:
  arch: amd64
env:
  secret:
    - RAILS_MASTER_KEY
```

```bash
# .kamal/secrets
KAMAL_REGISTRY_PASSWORD=$KAMAL_REGISTRY_PASSWORD
RAILS_MASTER_KEY=$(cat config/master.key)
```

```bash
kamal setup      # 최초 1회: Docker 설치, 레지스트리 로그인, 빌드·푸시, 프록시 기동, 배포
kamal deploy     # 이후 배포
```

`kamal setup`이 하는 일은 문서에 11단계로 적혀 있다. 핵심만 옮기면:

1. SSH로 서버 접속(기본 root, SSH 키)
2. Docker가 없으면 설치
3. 레지스트리 로그인(로컬·원격)
4. 표준 `Dockerfile`로 이미지 빌드 → 푸시 → 서버에서 pull
5. `kamal-proxy`가 80/443에서 대기
6. 새 컨테이너 시작 → **`GET /up`이 200을 반환할 때까지 대기** → 프록시가 새 컨테이너로 라우팅
7. 이전 컨테이너 정지, 미사용 이미지 정리

즉 **무중단의 책임이 프록시에 있고, 앱은 `/up`(또는 지정 경로)만 정직하게 답하면 된다.**

**HTTPS** — `proxy` 설정에서 `ssl: true`면 kamal-proxy가 Let's Encrypt로 인증서를 자동 발급한다. 단, **서버 1대 + `host`가 그 서버를 가리켜야** 하고 443이 열려 있어야 한다(문서 명시). 여러 대면 로드밸런서나 외부 프록시가 필요하다.

```yaml
proxy:
  host: app.example.com
  app_port: 3000
  ssl: true
  healthcheck:
    interval: 3
    path: /up
    timeout: 3
```

**GitHub Actions에서 배포**

{% raw %}
```yaml
name: deploy
on:
  push: { branches: [main] }
concurrency: { group: deploy, cancel-in-progress: false }
jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: production
    permissions: { contents: read }
    steps:
      - uses: actions/checkout@<SHA>
      - uses: ruby/setup-ruby@<SHA>
        with: { ruby-version: "3.3" }
      - name: SSH agent
        run: |
          eval "$(ssh-agent -s)"
          echo "$SSH_PRIVATE_KEY" | ssh-add -
          echo "SSH_AUTH_SOCK=$SSH_AUTH_SOCK" >> "$GITHUB_ENV"
        env: { SSH_PRIVATE_KEY: "${{ secrets.DEPLOY_SSH_KEY }}" }
      - run: gem install kamal
      - run: kamal deploy
        env:
          KAMAL_REGISTRY_PASSWORD: ${{ secrets.KAMAL_REGISTRY_PASSWORD }}
```
{% endraw %}

**주의**
- **배포 키는 저장소 단위로 제한**한다. `authorized_keys`에 `command=` 제한을 걸거나, 배포 전용 사용자로.
- `kamal setup`은 **Docker 설치를 위해 root SSH**를 쓴다. 초기 이후에는 권한을 줄이는 구성을 검토한다(문서도 root 기본값을 명시).
- 마이그레이션은 "새 컨테이너 시작 전"에 돌려야 한다. 구버전 코드가 신버전 스키마를 읽다 깨지는 순서를 피한다.
- 서버 2대 이상이면 프록시가 각 서버에 따로 뜬다. **앞단 로드밸런서**가 없으면 무중단이 아니다.

**커뮤니티 관찰(사실 아님)**: X의 @john_gorri는 2026-11-16 "Rails 게임을 Kamal 2로 배포하는데 `bin/kamal deploy` 한 줄, 무중단, 인증서는 알아서"라고 적었다(https://x.com/john_gorri/status/2122369353572130954). 개인 후기이고, 다중 서버 구성은 해당하지 않는다.

---

## ③ Coolify — 서버 한 대를 "내 Vercel"로

- 저장소: [coollabsio/coolify](https://github.com/coollabsio/coolify) · **Apache-2.0** · **67,908★** · 최신 **v4.7.10**(2026-11-28) · https://coolify.io
- 한 줄 설치:

```bash
curl -fsSL https://cdn.coollabs.io/coolify/install.sh | bash
```

(README는 **스크립트를 먼저 읽어 보라**고 안내하고 저장소에 `scripts/install.sh`를 둔다. 운영 서버라면 그렇게 한다.)

**제공하는 것(README 표)**: GitHub/GitLab/Bitbucket/Gitea 또는 Docker 이미지 배포, Railpack·Dockerfile·Compose, 자동 배포, **PR 프리뷰**, **롤링 업데이트·롤백**, Postgres·Mongo·Redis 등 DB와 360+ 원클릭 서비스, 리버스 프록시+자동 HTTPS, 실시간 메트릭·로그·웹 터미널·헬스체크, 예약 백업, REST API·CLI·MCP 서버.

**운영 관점에서 중요한 문장**: "설정은 내 서버에 남고, **Coolify를 그만 써도 실행 중인 리소스는 계속 동작하며 관리 가능**하다." 즉 패널이 죽어도 앱이 죽지는 않는다(Docker 위에서 돌기 때문). 이게 셀프호스팅 PaaS를 고르는 이유다.

**결정 기준**
- (+) 패널 하나로 앱·DB·프리뷰·백업·알림을 관리. 여러 프로젝트를 한 서버에 올리기 좋다.
- (−) **패널 자체가 관리자 권한**이다. 앞 글(원격 서버)의 SSH·방화벽·프록시 설정을 먼저 하고, Coolify 포트는 공개하지 않거나 접근 제어를 건다.
- (−) 앱과 DB와 패널이 같은 디스크를 쓰면, 디스크가 차면 전부 죽는다. **볼륨·백업 분리**가 필수.
- (−) 자동 업데이트되는 패널은 **버전 고정·업데이트 창**을 정하는 편이 안전하다.

**커뮤니티 관찰(사실 아님)**: X의 @31objects는 2026-11-30 "4 vCPU/16GB VPS 한 대에 Coolify를 내 Heroku처럼" 쓰고 Claude Code로 배포·디버깅까지 했다고 적었다(https://x.com/31objects/status/2127258038205636911). 구성 사례이고 성능 수치는 아니다.

---

## ④ Dokploy — 프리뷰와 롤백, 그리고 에이전트용 API

- 저장소: [Dokploy/dokploy](https://github.com/Dokploy/dokploy) · **Apache-2.0**(단, `/proprietary` 디렉터리는 별도 라이선스 — 저장소 `LICENSE.MD` 확인) · **38,921★** · 최신 **v0.31.8**(2026-12-04) · https://dokploy.com

```bash
curl -sSL https://dokploy.com/install.sh | bash
```

**제공하는 것(README)**: Nixpacks·Railpack·Heroku/Paketo Buildpacks·Dockerfile·정적 사이트, GitHub/GitLab/Bitbucket/Gitea/이미지/드래그앤드롭, **PR마다 격리된 프리뷰 배포**, **원클릭 롤백**, Postgres/MySQL/MariaDB/Mongo/Redis/libSQL, S3 호환 백업(+암호화·복원), **Docker Compose/Swarm**, 700+ 템플릿, **MCP 서버**(Claude·Cursor·Codex가 배포·운영 가능), Traefik 기반 HTTPS, 다중 서버·빌드 서버 분리, Fail2ban·SSH 설정.

**주의**
- 라이선스가 "Apache-2.0 + `/proprietary` 예외"인 **오픈코어**다. README 기능표에도 Enterprise 표시(SSO·감사 로그·커스텀 롤 등)가 섞여 있다. 회사에서 쓰려면 **어느 디렉터리가 어떤 조건인지** 확인해야 한다.
- **MCP로 인프라를 조작**할 수 있다는 것은, 그 토큰이 곧 배포 권한이라는 뜻이다. 앞 글(AI 에이전트 보안)의 규칙을 그대로 적용한다: 읽기 전용 토큰으로 시작, 쓰기 동작은 승인.
- v0.x 버전이다. 릴리스 노트를 보고 올린다(자동 업데이트 금지).

**셋 중 무엇을 고르나**

| 상황 | 선택 |
| --- | --- |
| 앱 1개, 서버 1대, 설정을 git에 두고 싶다 | **Kamal** |
| 앱 여러 개 + DB + 백업 + 팀 접근 | **Coolify** |
| PR 프리뷰·템플릿·AI 에이전트 연동이 중요 | **Dokploy** |
| 회사 정책상 관리 패널 자체를 두기 어렵다 | **Kamal**(또는 순수 compose + Caddy) |

---

## ⑤ 빌드를 줄이는 쪽 — 멀티스테이지 + 캐시

무중단 배포를 붙이면 배포 횟수가 늘고, 그러면 **빌드 시간이 곧 개발 속도**가 된다.

### 멀티스테이지 Dockerfile (예시)

```dockerfile
# syntax=docker/dockerfile:1
FROM node:22-alpine AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN --mount=type=cache,target=/root/.npm npm ci

FROM deps AS build
COPY . .
RUN npm run build

FROM node:22-alpine AS runner
WORKDIR /app
ENV NODE_ENV=production
COPY --from=deps /app/node_modules ./node_modules
COPY --from=build /app/dist ./dist
COPY --from=build /app/package.json ./
USER node
EXPOSE 3000
HEALTHCHECK --interval=10s --timeout=3s --retries=3 CMD wget -qO- http://127.0.0.1:3000/up || exit 1
CMD ["node", "dist/server.js"]
```

포인트: ① 의존성 설치 레이어를 **소스 복사보다 앞에** 둔다(락파일 안 바뀌면 캐시 hit). ② `--mount=type=cache`로 패키지 매니저 캐시를 재사용. ③ 런타임 이미지에 빌드 도구를 남기지 않는다. ④ **`HEALTHCHECK`를 이미지에 둔다** — 오케스트레이터/프록시가 같은 기준을 쓴다.

### GitHub Actions 캐시 (공식 문서 기준)

{% raw %}
```yaml
- uses: docker/setup-buildx-action@<SHA>
- uses: docker/build-push-action@v7.4.0
  with:
    context: .
    push: true
    tags: ghcr.io/org/app:${{ github.sha }}
    cache-from: type=gha
    cache-to: type=gha,mode=max
```
{% endraw %}

- `type=gha`는 GitHub Actions 캐시 서비스를 쓴다. **`url`·`token`은 build-push-action이 자동으로 채운다**(문서 명시).
- **이미지가 여러 개면 `scope`를 나눈다.** 기본 scope(`buildkit`)를 공유하면 마지막 빌드가 이전 캐시를 덮어쓴다.
- `mode=max`는 중간 레이어까지 내보내 캐시 적중률이 높아지지만 **캐시 저장소 사용량**이 커진다. 저장소 한도를 확인한다.
- 캐시 접근 제한이 있다: 워크플로는 **현재 브랜치·base 브랜치·기본 브랜치**의 캐시만 읽는다(문서). PR 캐시가 main에 자동으로 올라가지 않는다.
- 폐쇄망/대형 이미지면 **레지스트리 캐시**(`type=registry,ref=...:cache`)가 낫다. GHA 캐시는 10GB 한도·eviction이 있다.

### 빌드 파이프라인을 코드로 — Dagger

[Dagger](https://github.com/dagger/dagger)(Apache-2.0, 16,678★, v0.21.12)는 "로컬·CI·클라우드 어디서든 같은 파이프라인"을 목표로 한다. GitHub Actions YAML에 빌드 로직을 다 넣는 대신, **테스트·빌드·푸시를 함수로** 만들고 CI에서는 호출만 한다. 앱이 여러 개거나 로컬과 CI 결과가 자주 달라질 때 값을 한다. 대신 학습 비용과 컨테이너 엔진 의존이 있다.

---

## ⑥ 배포 후 — 헬스체크, 롤백, 그리고 자동 업데이트의 함정

**헬스체크 엔드포인트는 "얕은 것"과 "깊은 것"을 나눈다.**

- `/live` — 프로세스가 살아 있는가(항상 200). 프록시 전환 판단에 쓴다.
- `/ready` — DB·캐시·의존 서비스까지 확인. 전환 판단에 쓰면 **일시적 DB 지연으로 배포가 실패**할 수 있다.
- 문서·모니터링용 `/healthz`는 위 둘을 종합.

**롤백 설계**

- Kamal: `kamal rollback [VERSION]`(CLI에 `rollback [VERSION] — Rollback app to VERSION`로 정의돼 있다). 컨테이너 교체 방식이라 수 초.
- Coolify: 대시보드에서 이전 배포로 롤백(README 기능표의 "rollbacks").
- Dokploy: 배포 이력에서 원클릭 롤백(README).
- **공통**: DB 마이그레이션은 **되돌릴 수 있게** 쓴다(expand-contract). "코드는 롤백되는데 스키마는 안 돌아간다"가 가장 흔한 사고다.

**Watchtower 주의**: [containrrr/watchtower](https://github.com/containrrr/watchtower)(Apache-2.0, 24,558★)는 컨테이너 이미지가 바뀌면 자동으로 재시작한다. 편하지만 **최신 릴리스가 v1.7.1(2023-11-11)** 이고 마지막 푸시도 2025-12-17이라 유지보수가 활발하지 않다. 운영에서는 ① 자동 업데이트 대신 **버전 태그 고정 + 예약 배포** ② 최소한 `--label-enable`로 대상 제한 ③ 업데이트 후 헬스체크 실패 시 되돌리는 장치를 둔다.

**환경 보호 규칙**: GitHub Environments에 **required reviewers·배포 브랜치 제한**을 걸면 `production` 배포가 승인 없이는 실행되지 않는다. OIDC `sub`가 `environment:production`인 경우 이 규칙이 실질적 방어선이 된다(앞 글 ⑦).

---

## ⑦ 첫 배포 체크리스트

- [ ] `Dockerfile`이 **로컬에서 그대로** 빌드된다(`docker build .`)
- [ ] 이미지에 `HEALTHCHECK`가 있고, 앱에 `/up`·`/ready`가 있다
- [ ] 설정은 환경변수로만 들어온다(이미지에 `.env`를 굽지 않는다)
- [ ] 마이그레이션 순서가 정해져 있다(배포 전/후)
- [ ] 롤백을 **한 번 실제로 해 봤다**
- [ ] 서버 재부팅 후 자동 복구(`restart: unless-stopped`, systemd)
- [ ] 디스크·로그 로테이션(컨테이너 로그가 디스크를 채우는 게 1순위 사고)
- [ ] 배포 알림(Slack/Discord/Telegram)과 실패 시 알림
- [ ] 배포용 SSH 키·레지스트리 토큰의 권한 최소화
- [ ] 패널(Coolify/Dokploy)은 공개 인터넷에 그대로 두지 않는다

---

## 참고 링크

- Kamal — https://github.com/basecamp/kamal · https://kamal-deploy.org/docs/installation/ · 프록시: https://kamal-deploy.org/docs/configuration/proxy/
- Coolify — https://github.com/coollabsio/coolify · https://coolify.io/docs
- Dokploy — https://github.com/Dokploy/dokploy · https://docs.dokploy.com
- Docker buildx — https://github.com/docker/buildx · GHA 캐시: https://docs.docker.com/build/cache/backends/gha/
- build-push-action — https://github.com/docker/build-push-action
- Dagger — https://github.com/dagger/dagger
- Watchtower — https://github.com/containrrr/watchtower
- GitHub Environments — https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments
