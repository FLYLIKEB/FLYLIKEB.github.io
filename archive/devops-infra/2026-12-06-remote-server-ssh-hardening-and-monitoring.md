---
image: "https://flylikeb.github.io/archive/assets/covers/devops-infra.webp"
title: "원격 서버 한 대를 안전하게 굴리기 — Tailscale SSH·Cloudflare Tunnel·ufw·fail2ban·Caddy, 그리고 Beszel·Dozzle·Uptime Kuma·Lazydocker"
archive_category: devops-infra
date: 2026-12-06
summary: "공인 IP에 22번을 열지 않고 서버에 들어가는 법(Tailscale SSH·Cloudflare Tunnel), 최소 방화벽·자동 차단·SSH 감사, Caddy HTTPS, 가벼운 모니터링 4종의 2026-12 기준 설치와 설정."
tags: ["원격 서버", "SSH", "Tailscale", "Cloudflare Tunnel", "모니터링"]
---

# 원격 서버 한 대를 안전하게 굴리기 — Tailscale SSH·Cloudflare Tunnel·ufw·fail2ban·Caddy, 그리고 Beszel·Dozzle·Uptime Kuma·Lazydocker

- **조사 목적**: VPS 한 대에 앱을 올리면 그 순간부터 서버는 인터넷에 노출된다. 22번 포트에 매일 수천 번의 로그인 시도가 들어오고, 관리 패널은 스캐너에게 발견되고, 디스크는 로그로 찬다. 이 글은 **"공인 IP에 관리 포트를 열지 않는"** 구성을 기본값으로 두고, 그 위에 HTTPS·모니터링·로그 확인을 얹는 순서를 확인한 대로 정리했다.
- **확인 시각**: 2026-12-06 (KST). 저장소·스타·릴리스는 `gh api`, 설정 문법은 공식 문서(Tailscale KB, Cloudflare One Docs, Caddy Docs)와 각 저장소 README에서 읽었다.
- **검증 원칙**: 서버 설정은 **배포판·버전에 따라 파일 위치가 다르다**(예: Ubuntu 24.04의 sshd 설정은 `ssh.socket`과 연동). 여기 적힌 명령은 Ubuntu/Debian 계열 기준이며, 적용 전에 `sshd -t`·`nginx -t` 같은 **문법 검사**를 먼저 한다.

---

## 3줄 결론

1. **SSH를 인터넷에서 지운다.** Tailscale SSH(`tailscale set --ssh`)로 테일넷 안에서만 접속하고, ACL로 "누가 어떤 사용자로" 들어올 수 있는지 정한다. 외부에 웹을 공개해야 하면 **Cloudflare Tunnel**로 아웃바운드 연결만 쓰고 80/443 인바운드도 닫을 수 있다.
2. **남는 포트는 최소로, 실패는 자동 차단.** `ufw`로 인바운드를 기본 거부하고, `fail2ban`으로 인증 실패를 반복하는 IP를 묶는다. `ssh-audit`로 서버가 어떤 알고리즘을 허용하는지 한 번 감사한다.
3. **HTTPS는 Caddy, 관측은 Beszel+Dozzle+Uptime Kuma(+Lazydocker).** Caddy는 도메인만 있으면 인증서를 자동 발급·갱신한다. 모니터링은 "메트릭(Beszel) / 로그(Dozzle) / 외부 가용성(Uptime Kuma)"으로 역할을 나누고, TUI(Lazydocker)는 SSH 들어왔을 때 손으로 확인하는 용도다.

### 한 장 요약 (2026-12-06 조회)

| 도구 | 역할 | 라이선스 | 스타 | 최신 | 비고 |
| --- | --- | --- | --- | --- | --- |
| [Tailscale](https://github.com/tailscale/tailscale) | WireGuard 메시 + SSH 인증 | BSD-3-Clause | 40,377★ | v1.106.4 (2026-12-04) | SSH 서버는 Linux/macOS(OSS) |
| [cloudflared](https://github.com/cloudflare/cloudflared) | 아웃바운드 터널 | Apache-2.0 | 16,946★ | 2026.12.0 (2026-12-03) | 무료 티어 조건은 Cloudflare 정책 |
| [ssh-audit](https://github.com/jtesta/ssh-audit) | SSH 설정 감사 | MIT | 4,375★ | v3.9.0 (2026-07-04) | 결과는 정책에 맞춰 해석 |
| [fail2ban](https://github.com/fail2ban/fail2ban) | 인증 실패 자동 차단 | GPL-2.0 | 19,186★ | 저장소 푸시 2026-12-03 | 로그 파서 기반 |
| [Caddy](https://github.com/caddyserver/caddy) | 리버스 프록시 + 자동 HTTPS | Apache-2.0 | 80,033★ | v2.11.9 (2026-11-05) | 설정이 Caddyfile 한 장 |
| [Traefik](https://github.com/traefik/traefik) | 리버스 프록시(동적 설정) | MIT | 66,001★ | v3.8.0 (2026-11-23) | 라벨/파일 기반, 학습 곡선 |
| [Beszel](https://github.com/henrygd/beszel) | 서버·컨테이너 메트릭 | MIT | 27,904★ | v0.21.2 (2026-11-12) | hub+agent 구조 |
| [Dozzle](https://github.com/amir20/dozzle) | 컨테이너 실시간 로그 뷰어 | MIT | 15,093★ | v11.6.1 (2026-12-05) | 웹 UI |
| [Uptime Kuma](https://github.com/louislam/uptime-kuma) | 외부 가용성·알림 | MIT | 95,253★ | 2.5.13 (2026-12-01) | 이미지 태그 `:2` |
| [Netdata](https://github.com/netdata/netdata) | 풀스택 관측 | GPL-3.0 | 81,796★ | v2.13.0 (2026-11-19) | 기능이 많아 무거움 |
| [Lazydocker](https://github.com/jesseduffield/lazydocker) | Docker TUI | MIT | 53,572★ | — | SSH 작업용 |

---

## ① 서버에 들어가는 길 — 22번을 열지 않는다

### 1. Tailscale SSH — 키 배포 없이, ACL로 권한을 정한다

Tailscale SSH는 테일넷에서 오는 22번 트래픽을 **Tailscale이 가로채** WireGuard 노드 키로 인증한다. `/etc/ssh/sshd_config`와 `authorized_keys`는 건드리지 않으므로, 테일넷 밖에서 오는 기존 SSH는 그대로 동작한다(문서 명시).

```bash
# 서버(호스트)에서 한 번
tailscale set --ssh
```

> 문서 경고: `tailscale set --ssh`를 실행하면 **그 호스트의 Tailscale IP로 열려 있던 기존 SSH 연결이 끊긴다.** 원격 작업 중이면 콘솔을 하나 더 열어 두고 한다.

ACL은 "네트워크 허용"과 "SSH 허용" 두 규칙이 모두 있어야 성립한다(문서). 최소 예시:

```json
{
  "grants": [
    { "src": ["autogroup:member"], "dst": ["tag:server"], "ip": ["22"] }
  ],
  "ssh": [
    {
      "action": "check",
      "src": ["autogroup:member"],
      "dst": ["tag:server"],
      "users": ["autogroup:nonroot"],
      "checkPeriod": "12h"
    }
  ]
}
```

- `action: "check"`는 **재인증을 요구**한다(기본 12시간, 1분~168시간). `accept`는 이미 인증된 사용자를 그대로 통과시킨다.
- `users`에 `root`를 넣지 않으면 root 로그인은 ACL 단계에서 막힌다. `autogroup:nonroot`는 "root가 아닌 계정"만 허용.
- `src`/`dst`에 **bare `*`는 쓸 수 없다**(문서). `autogroup:member`는 초대된 외부 사용자까지 포함할 수 있으니 주의.
- 기본 정책은 "자기 소유 기기로 check 모드"만 허용한다. 서버를 태그로 묶으면 **기본 정책에 없는 대상**이 되므로 규칙을 명시해야 한다.

**정리**: 공인 IP의 22번은 방화벽에서 닫고(`ufw deny 22`), 테일넷 인터페이스에서만 22를 허용한다. 그러면 인터넷 스캐너에게 서버는 "22번이 닫힌 호스트"다.

### 2. Cloudflare Tunnel — 인바운드 포트 없이 웹 공개

웹은 공개해야 하는데 80/443도 열고 싶지 않다면, `cloudflared`가 **밖으로 연결**하고 Cloudflare가 트래픽을 밀어 넣는다.

1. Cloudflare 대시보드 → **Networking > Tunnels > Create a tunnel**.
2. 이름을 정하고, **대시보드가 보여주는 설치 명령을 서버에서 실행**한다(문서: OS를 고르고 명령을 복사해 실행).
3. **Routes > Add route > Published application** → 서브도메인·도메인, 서비스 URL(예: `http://localhost:8000`).
4. 상태가 `Healthy`인지 확인.

**주의(문서)**
- **경로 라우팅은 경로를 제거·재작성하지 않는다.** 앱이 `/api` 프리픽스를 기대하지 않으면 로컬 프록시나 URL Rewrite로 맞춘다.
- 방화벽이 제한적이면 서버가 **7844 포트로 Cloudflare에 나갈 수 있어야** 한다(문서의 connectivity pre-check).
- 공개한 앱에 접근 제어가 필요하면 **Cloudflare Access**를 따로 건다. 터널은 "연결"이지 "인증"이 아니다.
- 터널 토큰은 **그 터널을 운영할 수 있는 자격증명**이다. 서버 파일 권한(`600`, 전용 사용자)과 로그 노출을 관리한다.

### 3. ufw — 남는 포트를 닫는다

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow in on tailscale0 to any port 22 proto tcp   # 테일넷에서만 SSH
sudo ufw allow 80,443/tcp                                   # 웹을 직접 받을 때만
sudo ufw enable
sudo ufw status verbose
```

- Docker를 쓰면 **컨테이너 포트가 ufw를 우회**한다(도커가 자체 iptables 체인을 만든다). `-p 8080:8080`으로 띄운 서비스는 ufw로 막히지 않는다. → **바인딩을 `127.0.0.1:8080:8080`으로** 하고 프록시를 통해서만 노출한다.
- 규칙을 잘못 넣어 SSH가 끊길 수 있으니, 클라우드 콘솔(VNC/직렬 콘솔)을 열어 두고 작업한다.

### 4. fail2ban — 반복 실패를 묶는다

```bash
sudo apt install fail2ban
sudo systemctl enable --now fail2ban
```

```ini
# /etc/fail2ban/jail.local
[DEFAULT]
bantime  = 1h
findtime = 10m
maxretry = 5

[sshd]
enabled = true
```

```bash
sudo fail2ban-client status sshd
sudo fail2ban-client unban 203.0.113.10
```

- fail2ban은 **로그를 읽어** 판단한다. SSH를 Tailscale로만 받으면 `sshd` 로그가 거의 없으므로, 실제로는 **Caddy·앱 로그인·API 인증** 쪽 jail이 더 유용할 수 있다.
- 기본 jail은 배포판 패키지에 포함된 것으로 충분하지만, **컨테이너 로그**는 경로가 달라 별도 jail이 필요하다.

### 5. ssh-audit — 지금 어떤 알고리즘을 허용하는지 본다

```bash
pipx install ssh-audit
ssh-audit example.com            # 기본 22
ssh-audit -p 2222 example.com
docker run -it --rm -p 2222:2222 docker.io/positronsecurity/ssh-audit 203.0.113.10
```

출력에서 **KEX·암호·MAC·호스트 키** 목록과 경고를 본다. 오래된 알고리즘(`ssh-rsa`, CBC, `diffie-hellman-group1`)이 남아 있으면 `sshd_config`에서 정리한다. 단, **클라이언트 호환성**을 먼저 확인하고(오래된 장비·CI 러너), 변경 후 `sshd -t`로 검증한 뒤 재시작한다.

---

## ② HTTPS — Caddy는 도메인만 있으면 끝난다

- 저장소: [caddyserver/caddy](https://github.com/caddyserver/caddy) · **Apache-2.0** · **80,033★** · 최신 **v2.11.9**(2026-11-05)

```bash
# Debian/Ubuntu (공식 문서)
sudo apt install -y debian-keyring debian-archive-keyring apt-transport-https curl
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/gpg.key' | sudo gpg --dearmor -o /usr/share/keyrings/caddy-stable-archive-keyring.gpg
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/debian.deb.txt' | sudo tee /etc/apt/sources.list.d/caddy-stable.list
sudo apt update && sudo apt install caddy
```

```caddyfile
# /etc/caddy/Caddyfile
app.example.com {
	encode zstd gzip
	reverse_proxy 127.0.0.1:3000
}

# 로컬 테스트
:2080 {
	reverse_proxy 127.0.0.1:3000
}
```

```bash
caddy validate --config /etc/caddy/Caddyfile
sudo systemctl reload caddy        # 패키지 설치 시 서비스로 동작
caddy run                          # 직접 실행(포그라운드)
```

- 도메인이 이 서버를 가리키면 Caddy가 **Let's Encrypt/ZeroSSL 인증서를 자동 발급·갱신**한다. 80/443이 열려 있어야 한다(HTTP-01) — Cloudflare Tunnel 뒤에 두면 터널이 TLS를 종료하므로 구성이 달라진다(오리진은 HTTP).
- `localhost`·`*.localhost`는 자체 CA로 서명한다. 처음엔 CA 설치 프롬프트가 뜬다.
- 443 바인딩에 권한이 필요하면 문서가 안내하는 대로 `sudo setcap cap_net_bind_service=+p $(which caddy)`(v2.11.8 이전은 `=+ep`).
- **Traefik**([traefik/traefik](https://github.com/traefik/traefik), MIT, 66,001★, v3.8.0)은 라벨·동적 설정 기반이라 컨테이너가 자주 바뀌는 환경에 맞는다. Coolify·Dokploy는 기본 프록시로 Traefik을 쓴다. "Caddy는 파일 한 장, Traefik은 서비스 디스커버리"로 고르면 된다.

**리버스 프록시 공통 주의**: 프록시 뒤에 앱을 두면 **클라이언트 IP가 `127.0.0.1`로 보인다**. `X-Forwarded-For`를 신뢰하도록 앱을 설정하되, **프록시를 거치지 않는 직접 접근을 막아야** 헤더 위조가 불가능해진다(바인딩을 localhost로).

---

## ③ 관측 — 메트릭·로그·가용성을 나눠서

한 도구로 다 보려 하면 대개 무겁고, 결국 안 본다. 역할을 나눈다.

### 1. Beszel — 가벼운 메트릭(서버·컨테이너)

- 저장소: [henrygd/beszel](https://github.com/henrygd/beszel) · **MIT** · **27,904★** · 최신 **v0.21.2**(2026-11-12) · https://beszel.dev
- 구조: **hub**(PocketBase 기반 웹) + **agent**(각 서버). CPU·메모리·디스크·네트워크·로드·온도·GPU·컨테이너·S.M.A.R.T.·ZFS 등을 수집하고 **과거 데이터와 알림**을 제공한다.

```yaml
# docker-compose.yml (공식 문서의 로컬 에이전트 예시)
services:
  beszel:
    image: henrygd/beszel:latest
    container_name: beszel
    restart: unless-stopped
    environment:
      APP_URL: http://localhost:8090
    ports:
      - "8090:8090"
    volumes:
      - ./beszel_data:/beszel_data
      - ./beszel_socket:/beszel_socket

  beszel-agent:
    image: henrygd/beszel-agent:latest
    container_name: beszel-agent
    restart: unless-stopped
    network_mode: host
    volumes:
      - ./beszel_agent_data:/var/lib/beszel-agent
      - ./beszel_socket:/beszel_socket
      - /var/run/docker.sock:/var/run/docker.sock:ro
    environment:
      LISTEN: /beszel_socket/beszel.sock
      HUB_URL: http://localhost:8090
      TOKEN: <token>
      KEY: "<key>"
```

- 웹 UI에서 시스템 추가 → 표시되는 **KEY/TOKEN**을 에이전트 환경에 넣고 재시작. 로컬은 unix socket(`/beszel_socket/beszel.sock`)을 Host/IP로 쓴다.
- 0.12.0부터 **universal token**(`/settings/tokens`)으로 사전 설정 없이 연결할 수 있다.
- **주의**: `/var/run/docker.sock`을 마운트하면 그 컨테이너는 사실상 호스트 root에 준한다. 읽기 전용(`:ro`)이어도 소켓 자체는 위험하므로, 신뢰하는 이미지에만.

### 2. Dozzle — 컨테이너 로그를 웹에서

- 저장소: [amir20/dozzle](https://github.com/amir20/dozzle) · **MIT** · **15,093★** · 최신 **v11.6.1**(2026-12-05)

```bash
docker run --name dozzle -d \
  --volume=/var/run/docker.sock:/var/run/docker.sock \
  -v dozzle_data:/data \
  -p 127.0.0.1:8080:8080 \
  amir20/dozzle:latest
```

- `127.0.0.1`에만 바인딩하고 Caddy/Tailscale을 통해 접근한다. **인증을 켜지 않은 Dozzle을 공개하면 로그가 전부 노출된다.**
- 여러 서버를 한 화면에서 보려면 agent 모드(포트 7007)가 있다.

### 3. Uptime Kuma — "밖에서 봤을 때 살아 있나"

- 저장소: [louislam/uptime-kuma](https://github.com/louislam/uptime-kuma) · **MIT** · **95,253★** · 최신 **2.5.13**(2026-12-01)

```bash
docker run -d --restart=always -p 127.0.0.1:3001:3001 \
  -v uptime-kuma:/app/data --name uptime-kuma louislam/uptime-kuma:2
```

- HTTP·TCP·ping·DNS 모니터와 알림(Telegram·Slack·Discord·메일 등). **모니터링 서버가 앱과 같은 서버에 있으면 서버가 죽었을 때 같이 죽는다.** 가능하면 외부(다른 리전·무료 모니터)에서 본다.
- 이미지 태그는 README 기준 **`:2`**다. `:latest`는 예고 없이 바뀔 수 있다.

### 4. Lazydocker — SSH로 들어왔을 때 손으로 보는 TUI

```bash
brew install lazydocker
# 또는
docker run --rm -it -v /var/run/docker.sock:/var/run/docker.sock \
  -v ~/.config/jesseduffield/lazydocker:/.config/jesseduffield/lazydocker \
  lazyteam/lazydocker
```

컨테이너·이미지·볼륨·로그·통계를 키보드로 넘긴다. "지금 뭐가 떠 있지"를 확인하는 데 가장 빠르다.

### 5. Netdata — 필요할 때만

[netdata/netdata](https://github.com/netdata/netdata)(GPL-3.0, 81,796★, v2.13.0)는 메트릭·로그·트레이스·NetFlow까지 한 번에 보는 풀스택 관측이다. 1GB 이하 서버에서는 오히려 부담이 될 수 있으니, **"이상한 게 있는데 원인을 모르겠다"** 단계에서 일시적으로 붙이는 운용도 괜찮다.

---

## ④ 운영 리듬 — 업데이트·백업·로그

- **자동 보안 업데이트**: `unattended-upgrades`로 보안 패치만 자동. 커널 재부팅이 필요할 수 있으니 `needrestart` 알림을 본다.
- **컨테이너 업데이트는 예약해서**: 태그 고정 + 정해진 시간에 올리고, 헬스체크 실패 시 되돌린다. Watchtower식 자동 교체는 편하지만, 앞 글에서 본 것처럼 유지보수 상태와 무관하게 **예고 없이 운영이 바뀌는** 위험이 있다.
- **로그 로테이션**: Docker는 기본 json-file 드라이버가 **무한히 커진다.** `/etc/docker/daemon.json`에 `log-opts`(`max-size`, `max-file`)를 넣거나 서비스별로 지정한다. 디스크 100%는 가장 흔한 장애다.
- **백업은 복원 테스트까지**: DB 덤프 + 볼륨 + `.env`(시크릿) + Caddy 설정. "백업이 있다"와 "복원된다"는 다르다. 3-2-1(3벌, 2매체, 1외부)까지는 아니어도 **다른 물리 위치 1곳**은 둔다.
- **시간 동기화**: 인증서·JWT·로그 상관에 필요. `timedatectl`로 NTP 상태 확인.

---

## ⑤ AI 에이전트에게 서버를 맡길 때

요즘은 에이전트(Claude Code·Codex·MCP)가 SSH로 서버를 만지는 일이 흔하다. 이때 지킬 선:

1. **전용 계정 + 최소 권한.** 배포용 계정은 `docker` 그룹만, 시스템 변경은 `sudo` 규칙으로 명령별 허용. root 셸을 에이전트에 주지 않는다.
2. **읽기 전용으로 시작.** "상태 확인"은 자유롭게, "변경"은 승인 후. 앞 글(AI 에이전트 보안)의 승인 게이트를 그대로 적용한다.
3. **위험 명령은 차단 목록으로.** `rm -rf /`, `docker system prune -a`, `iptables -F`, `ufw disable`, `systemctl stop ssh`.
4. **변경 전 스냅샷.** VPS 스냅샷 또는 최소한 설정 파일 백업(`/etc/caddy`, compose, `.env`) + `git`.
5. **모든 명령을 로그로.** `script`, 셸 히스토리, 에이전트 세션 로그. 사고 후 재구성이 아니라 **사고 전 발견**을 위해.
6. **접근 자체를 테일넷으로.** 공인 22번이 없으면, 에이전트의 키가 유출돼도 인터넷에서 바로 들어올 수 없다.

---

## ⑥ 처음 한 시간 체크리스트

- [ ] 공인 22번 닫힘 / 테일넷에서만 SSH
- [ ] root 직접 로그인 금지, `PasswordAuthentication no`
- [ ] `ufw` 인바운드 기본 거부 + 필요한 포트만
- [ ] Docker 포트는 `127.0.0.1` 바인딩
- [ ] `fail2ban` 동작 확인(`fail2ban-client status`)
- [ ] 도메인 + Caddy 자동 HTTPS, HTTP→HTTPS 리다이렉트
- [ ] 컨테이너 로그 로테이션 설정
- [ ] Beszel 에이전트 연결, 디스크·메모리 알림
- [ ] Uptime Kuma를 **외부**에서 1개 이상 감시
- [ ] 백업 1회 + 복원 1회 테스트
- [ ] 패널(Coolify/Dokploy/Dozzle) 공개 여부 재확인

---

## 참고 링크

- Tailscale SSH — https://tailscale.com/kb/1193/tailscale-ssh · ACL 문법: https://tailscale.com/docs/reference/syntax/policy-file
- Cloudflare Tunnel — https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/get-started/create-remote-tunnel/
- ssh-audit — https://github.com/jtesta/ssh-audit
- fail2ban — https://github.com/fail2ban/fail2ban
- Caddy — https://caddyserver.com/docs/install · 리버스 프록시: https://caddyserver.com/docs/quick-starts/reverse-proxy
- Traefik — https://github.com/traefik/traefik · https://doc.traefik.io/traefik/
- Beszel — https://github.com/henrygd/beszel · https://beszel.dev/guide/getting-started
- Dozzle — https://github.com/amir20/dozzle · https://dozzle.dev
- Uptime Kuma — https://github.com/louislam/uptime-kuma
- Lazydocker — https://github.com/jesseduffield/lazydocker
- Netdata — https://github.com/netdata/netdata
