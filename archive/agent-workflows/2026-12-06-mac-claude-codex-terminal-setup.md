---
image: "https://flylikeb.github.io/archive/assets/covers/2026-12-06-mac-claude-codex-terminal-setup.webp"
title: "맥에서 Claude Code·Codex 돌릴 때 터미널 세팅 — 2026년 12월 정리"
archive_category: agent-workflows
date: 2026-12-06
summary: "맥에서 Claude Code·Codex를 돌릴 때 터미널·병렬 실행·알림·한글 입력 세팅."
tags: ["터미널", "Ghostty", "tmux", "한글 입력"]
---

# 맥에서 Claude Code·Codex 돌릴 때 터미널 세팅 — 2026년 12월 정리

- **무엇을 정리했나**: 맥에서 Claude Code·Codex CLI를 쓰는 사람들이 터미널 앱을 무엇으로 두고, 여러 에이전트를 어떻게 동시에 돌리며, 알림·상태줄·한글 입력은 어떻게 처리하는지. 2026년 11월 30일~12월 6일 X 실시간 검색을 중심으로 Threads·개발자 블로그·각 프로젝트 공식 문서를 대조해 정리했다.
- **확인 시각**: 2026-12-06 (KST). 아래 1차 자료(공식 문서·GitHub·프로젝트 사이트)는 2026-12-06에 링크 응답(HTTP 200)을 다시 확인했고, cmux·claude-squad·wrkpanel의 별 수는 같은 날 `gh api`로 직접 읽은 값이다.
- **표기**: "공식"은 벤더 1차 문서, "실사용"은 개인 게시물·블로그. 날짜는 KST. X·Threads 게시물 링크는 조사 단계에서 확인한 퍼머링크이며, 게시물 본문은 그때 읽은 내용을 기준으로 정리했다(아카이빙 시점에 본문을 다시 읽지는 않았다).
- **성격**: 아래는 "요즘 대세"에 대한 통계가 아니다. X 검색이 최근 1주 위주로 잡히므로, 2026년 상반기 담론(Threads·블로그)으로 보강한 **게시물 빈도와 공식 문서 기준**의 판단이다.

---

## 1. 한 줄 결론

- **터미널 앱은 Ghostty가 사실상 기본값이다.** Claude Code 팀(작성자 Boris Cherny)이 직접 "The team loves Ghostty"라고 쓴 Threads 게시물이 있고, Claude Code 공식 문서도 Ghostty·Kitty·iTerm2를 "설정 없이 Shift+Enter 줄바꿈이 되는" 터미널로 따로 묶는다.
- **여러 에이전트를 동시에 돌리는 방식은 두 갈래로 갈렸다.**
  1. Claude Code 자체 기능으로 해결 — `claude -w/--worktree`, `--tmux`, `claude agents`(agent view), agent teams. 이쪽은 tmux를 직접 만질 일이 줄어든다.
  2. tmux·멀티플렉서를 깔고 그 **위에 상태판**을 얹는다 — hivemux·wrkpanel·claude-squad(TUI), cmux·Rex(네이티브 앱).
- **2026-12-03 Rex 공개가 현재 가장 큰 변수다.** Ghostty 팀(Superlogical)의 무료 멀티플렉서로, "앱을 닫아도 세션 유지 + 어느 에이전트가 나를 기다리는지 표시 + 폰에서 접속"을 기본 제공한다. 발표 직후 X에서 cmux·Herdr·t3code 사용자들이 갈아탔다는 글이 이어졌다.

---

## 2. 터미널 앱 — 지금 많이 쓰는 것과 그 이유

| 앱 | 쓰는 이유(확인된 근거) | 비고 |
|---|---|---|
| **Ghostty** | Claude Code 팀 Threads: "동기화 렌더링, 24비트 색, 유니코드 지원". 공식 문서: Shift+Enter·데스크톱 알림이 설정 없이 동작. X 다수: `ghostty + zsh + starship` 조합 | 자체 분할은 있지만 "tmux만 못하다"는 평도 있음 |
| **iTerm2** | 공식 문서: Shift+Enter 자동, `/terminal-setup`이 클립보드 접근·Option 키(Esc+)를 세팅. `claude --tmux`는 iTerm2에서 tmux 대신 **네이티브 패널**을 쓴다(공식 CLI 문서) | 기존 사용자층이 두터움 |
| **Warp** | 공식 문서: Claude Code **데스크톱 알림이 오지 않는 터미널**로 명시(훅 또는 `preferredNotifChannel: "terminal_bell"` 필요) | "요즘 대세"라기보다 기존 사용자용 |
| **WezTerm / Kitty / Alacritty / Zed** | 공식 문서상 Shift+Enter는 kitty 키보드 프로토콜로 동작(Alacritty 0.16+, Zed는 `/terminal-setup` 1회) | Kitty+tmux에서 Enter/Cmd+Enter 매핑을 수동으로 잡는 사례(@mokkos_org, 12/6) |
| **cmux** | macOS 네이티브(Swift/AppKit)+libghostty. 세로 탭에 git 브랜치·PR·포트·최근 알림, 에이전트 대기 시 파란 링(⌘⇧U로 미읽 점프), 내장 스크립터블 브라우저 | GitHub **29,085 stars**(2026-12-06). Ghostty 설정 파일을 그대로 읽고, brew로 설치 |

### 공식 문서가 알려주는 실무 포인트

- `Shift+Enter`가 전송돼 버릴 때: Ghostty·Kitty·iTerm2·WezTerm·Warp·Windows Terminal 1.25+는 설정이 필요 없다. VS Code·Cursor·Zed·Alacritty(0.16 미만)는 `/terminal-setup`을 1회 실행한다. gnome-terminal·JetBrains IDE에서는 아예 안 되므로 `Ctrl+J` 또는 `\` 후 Enter를 쓴다.
- `/terminal-setup`은 **호스트 터미널에서 직접** 실행해야 한다(tmux·screen 안에서 실행하면 설정 파일을 못 쓴다).
- macOS에서 Option 단축키(Option+Enter, Option+P)가 안 먹으면 "Option as Meta/Alt"를 켠다. Ghostty는 `macos-option-as-alt = true` 한 줄.
- 알림이 안 오면 `preferredNotifChannel` 또는 Notification 훅을 쓴다. 예: `afplay /System/Library/Sounds/Glass.aiff`. 훅은 기본 알림을 대체하지 않고 **함께** 실행되므로 Warp·VS Code 통합 터미널에서 유효하다.

---

## 3. 병렬 세션·에이전트 동시 실행

### 3-1. 먼저 확인할 것: Claude Code에 이미 들어온 기능 (공식 문서)

| 방법 | 내용 |
|---|---|
| `claude -w <name>` (`--worktree`) | `<repo>/.claude/worktrees/<name>`에 격리 워크트리로 세션 시작. 이름을 생략하면 자동 생성, PR URL을 주면 그 브랜치에서 시작 |
| `claude --worktree --tmux` | tmux 세션까지 같이 생성. **`--tmux`는 `--worktree` 없이 쓰면 오류**. iTerm2에서는 네이티브 패널, 스크립트용은 `--tmux=classic` |
| `claude agents` (agent view) | 백그라운드 세션 여러 개를 한 화면에서 디스패치·상태 확인·peek·attach. **research preview**. 세션은 터미널을 닫아도 계속 돈다 |
| agent teams (실험) | 리드가 워커 세션들에 작업을 분배하고 메시징. 기본 비활성 |
| `/batch` | 큰 변경을 5~30개 워크트리 격리 서브에이전트로 쪼갠다 |

→ 이 때문에 X에서는 "tmux 없이 병렬이 된다"는 말이 늘었다. @hidetaka_dev(12/6)는 agent teams가 `CLAUDE_CODE_EXPERIMENTAL_AGENTS_TEAMS`만 켜면 되고 tmux가 필요 없다고 적었다.

### 3-2. tmux를 직접 쓰는 경우 — 공식 권장 설정

`~/.tmux.conf`:

```text
set -g allow-passthrough on
set -g focus-events on
set -s extended-keys on
set -as terminal-features 'xterm*:extkeys'
```

적용: `tmux source-file ~/.tmux.conf` → detach/attach → Claude Code 재시작. Shift+Enter는 마지막 두 줄, 알림 passthrough는 `allow-passthrough`가 담당한다. tmux 3.3 미만이거나 Claude Code v2.1.326 이전이면 `preferredNotifChannel`을 `"ghostty"`/`"iterm2"`/`"kitty"`로 지정한다.

Ghostty를 항상 tmux 안에서 열게 하는 패턴(널리 쓰임):

```text
# ~/.config/ghostty/config
macos-option-as-alt = true
copy-on-select = clipboard
shell-integration-features = ssh-terminfo,ssh-env
command = /opt/homebrew/bin/tmux new-session -A -s main
```

출처: nyosegawa.com(2026-02-14, 4분할 고정 레이아웃 `dev-tmux` + Discord webhook 훅), hivemux 한국어 가이드.

### 3-3. tmux 위에 상태판을 얹는 도구

| 도구 | 성격 | 확인된 사실 |
|---|---|---|
| **hivemux** | tmux 사이드바 | 세션을 실행 중·입력 대기·완료로 표시하고 대기 세션으로 바로 이동. **한국어 문서 있음**. 설치 스크립트 `https://hivemux.dev/install.sh` 를 받아 실행. 알림은 OSC 777 → Ghostty macOS 알림. `hivemux terminal iterm` 식으로 다른 터미널도 창마다 tmux에 붙인다 |
| **wrkpanel** | Claude Code 전용 웹 상태판(npx) | tmux 세션을 카드로, working/waiting/needs approval 배지. GitHub **3 stars**(2026-11-28 생성, 2026-12-06 확인). **Claude Code 전용**, worktree를 만들지 않음, Codex 미지원. Node 22.13+, tmux 3.2+, macOS 전용 |
| **claude-squad** (`cs`) | 터미널 TUI 매니저 | 에이전트별 tmux 세션 + git worktree. GitHub **8,933 stars**(2026-12-06). `brew install claude-squad`. yolo/auto-accept 모드, 커밋·푸시·체크아웃 키 지원. Codex는 `cs -p "codex"` |

### 3-4. 네이티브 앱 계열

- **cmux** — 위 표 참조. X에서 "cmux 쓰다 Rex로 갈아탔다"는 글이 여러 건(@jiufeng0924 12/5, @_theonly1me 12/6). 한 사용자는 cmux iOS 앱이 유료($50/월)라 아쉽다고 적었는데 **가격은 공식 확인 못 함**.
- **Rex**(Superlogical, 2026-12-03 정식 공개)
  - 무료·계정 불필요·텔레메트리 없음·셀프호스팅 가능. macOS 15+, iOS 26+, 서버는 Linux/FreeBSD/Windows. Windows 앱은 알파(공개 예상 2027년 초), Linux·Android 클라이언트 개발 중.
  - 세션이 서버(Rex Server)에 살아서 앱을 닫아도 이어지고, macOS·iPhone·iPad에서 같은 세션에 접속한다.
  - **Program Status Protocol(OSC 7501)** 로 프로그램이 working/waiting/done을 스스로 보고해 탭에 상태가 뜬다. Claude Code는 재시작 후 같은 대화로 복원(Resume)되지만, **Codex·Gemini CLI는 아직 미지원**이라는 실측(@rudraxx13 12/4, @ZCODER9000 12/4).
  - `rex run / rex capture / rex send / rex send-key`, `rex do`(Lua)로 에이전트가 다른 패널을 조작한다. `rex skill setup`이 Claude Code·Codex 등에 스킬을 설치(Codex는 `/hooks`에서 승인 필요).
  - 실측 수치(@ZCODER9000, 12/4): 50MB 출력 렌더 Rex 0.27s vs Ghostty 0.35s vs macOS Terminal 1.03s. 에이전트 4개 10분 작업 $0.27. 한계: 베타이고, 샌드박스가 Rex 연결을 막는 경우가 있다.
- **Herdr** — 세션 유지 + 에이전트 상태 추적(working/blocked/done) 멀티플렉서. tmux처럼 터미널 안에서 돈다. Ghostty/Herdr 조합으로 쓰다 Rex로 넘어간 사례(@imtaehyun 12/4).
- **Muxy** — Rust+GPUI+libghostty 멀티플렉서, worktree·알림 제공. @EveryDevAi가 12/6 소개했으나 저장소·스펙은 직접 확인하지 않았다.

### 3-5. 워크트리 관리 CLI

- **Worktrunk** (`wt`) — worktrunk.dev. `wt switch -x claude -c feature-a -- '작업'` 식으로 워크트리 생성과 에이전트 실행을 한 번에 한다. Claude Code·Codex 플러그인 제공, `wt list`에 🤖(작업 중)/💬(대기) 표시, `wt list statusline --format=claude-code`로 상태줄 연동. `brew install worktrunk && wt config shell install`.

---

## 4. 셸·프롬프트·유틸

확인된 조합은 대체로 이렇다.

- **셸**: macOS 기본 zsh 그대로. 필요하면 oh-my-zsh.
  - @trondhindenes(12/5): "Ghostty + oh-my-zsh(테마는 starship) + `z`/`thefuck` + karabiner 키맵"
  - @KalinJunYAI(12/4): "ghostty + oh-my-zsh + raycast가 내 맥 세팅 전부"
  - @elliehuxtable(11/30, Atuin 작성자): "stock zsh에서 시작해 부족한 것만 추가 — 프롬프트(starship), 자동완성, syntax highlighting, 그리고 Atuin"
- **프롬프트**: Starship. Claude Code를 쓰면 프롬프트는 최소로 — nyosegawa는 `nodejs`/`python`/`cmd_duration` 모듈을 끄고 경로·브랜치·시각만 남겼다(Claude Code 출력과 섞이면 방해가 된다).
- **유틸**: zoxide(`z`), fzf, Atuin(히스토리 동기화·검색), bat/eza, lazygit(에이전트 변경 추적), direnv, karabiner.
- **클립보드**: Ghostty `copy-on-select = clipboard`가 tmux 위에서 Claude Code 출력을 복사하기 편하다는 평.

---

## 5. Claude Code / Codex 특화 세팅

### 알림

- **Claude Code**: Ghostty·Kitty·iTerm2는 기본 데스크톱 알림. 그 외 터미널은 Notification 훅.

  ```json
  {"hooks":{"Notification":[{"hooks":[{"type":"command","command":"afplay /System/Library/Sounds/Glass.aiff"}]}]}}
  ```

  Discord webhook·`terminal-notifier` 조합 사례가 많다. tmux 안에서는 `allow-passthrough on`이 필요하다.
- **Codex CLI**: `~/.codex/config.toml`

  ```toml
  [tui]
  notifications = ["agent-turn-complete", "approval-requested"]
  notification_method = "auto"      # auto | osc9 | bel
  notification_condition = "unfocused"
  notify = ["python3", "/Users/<you>/.codex/notify.py"]   # 테이블 헤더 위(최상단)에
  ```

  `notify`는 `agent-turn-complete`만 받고, 승인 대기는 `approval-requested` 또는 `hooks.json`의 `PermissionRequest` 훅으로 처리한다. 새 훅은 `/hooks`에서 신뢰 승인해야 실행된다. Warp에서는 OSC 9이 안 먹어 `bel`로 바꿔야 한다는 공식 답변이 있다(GitHub issue #10744).

### 상태줄 (statusline)

- Claude Code `/statusline` 후 "모델명과 컨텍스트 사용량, git 브랜치 표시해줘"라고 하면 스크립트를 만들고 설정까지 써 준다(Boris Cherny Threads).
- 실사용 예: 컨텍스트·5시간/주간 한도·리셋 시각을 한 줄에(@qualiteg_hq), 종량제면 세션 금액을 원화로(`@_TK_YM_`, `@yomi_se_teiten` — 표시 금액은 정가 기준 추정치라 청구액과 다를 수 있음), 무료 도구 Orpheus(@mjones).
- 상태줄이 비어 있으면 exit code를 본다: 126=chmod +x, 127=경로 오류, 1=스크립트 오류(끝에 `exit 0`).

### 렌더링·터미널 상태

- `CLAUDE_CODE_NO_FLICKER=1` → fullscreen 렌더러(연구 프리뷰). `/tui fullscreen`으로도 전환한다. 긴 대화에서 깜빡임·메모리 누적을 줄인다.
- **OSC 7501**: 터미널이 지원하면 Claude Code가 세션 상태(작업 중/대기/완료)를 직접 보고한다. v2.1.295+ 필요. **tmux 안에서는 Claude Code가 tmux 쪽 지원을 보므로 passthrough로도 안 된다 — tmux 밖에서 실행해야 확인된다**(@DeaglePc 12/6, 공식 문서 동일).

### 권한·격리

- 공식 문서 기준으로 Codex는 `/permissions`에서 샌드박스와 쓰기 가능 루트를 확인하고, Claude Code는 권한 모드(`--permission-mode plan|auto|acceptEdits`)로 시작점을 정한다.
- 다중 실행 도구들은 **worktree/VM 격리를 전제로** 자동 수락을 쓴다(claude-squad의 yolo, Claude-Cage류 VM 격리, wrkpanel의 task type별 `auto`/`plan`).
- `--dangerously-skip-permissions`를 권하는 최신 글은 찾지 못했다. 최근 흐름은 격리 + diff 리뷰 쪽이다.

### 지침 파일

- Claude Code는 `CLAUDE.md`(+ `.claude/commands`), Codex는 `AGENTS.md`(`/init`). Claude Code 데스크톱은 12/6부터 앱 안에서 지침 파일 초안을 작성·편집한다(유료 플랜·로컬 폴더).
- Codex는 skills/plugins 마켓플레이스(12/6 문서 기준 1,751개 중 17개 설치 예시)로 지침을 패키징한다.

### 음성 입력

- Boris Cherny: "말이 타이핑보다 3배 빠르다. macOS에서 `fn` 두 번"(Apple 받아쓰기).
- Wispr Flow가 X에서 가장 많이 언급되는 서드파티(맥·윈도·폰, 100+ 언어, 12/5 Product Hunt 상위). 오픈소스 대안으로 OpenWhispr가 언급된다.

---

## 6. 한국 환경에서 걸리는 것 (실사용 보고 기준)

- **한글 IME + tmux `extended-keys`**: @xrath(2026-10-28) — "Ghostty 1.4에서 `extended-keys`를 켜두면 한글 입력 상태에서 Ctrl-U 같은 키가 안 먹고 Ctrl-ㅕ로 들어간다. 현재로선 `extended-keys`를 끄는 것 외엔 방법이 없다." Claude Code 공식 tmux 설정이 `extended-keys on`을 권하므로, 한글 입력에서 단축키가 이상하면 이 줄부터 의심한다.
- **한글 폭**: hivemux 문서는 `font-family = "D2Coding"`(한글·영문 폭이 맞는 폰트)을 권장한다.
- **Ghostty 한글 입출력 평**: @xrath(2026-02-08) — "Alacritty 8년 쓰다 Ghostty로 갈아탔다. 성능 차이는 없지만 한글 입출력이 훌륭하다."

---

## 7. 레퍼런스

### 공식(1차)

- Claude Code 터미널 설정 — https://code.claude.com/docs/en/terminal-config
- Claude Code CLI(`--worktree`, `--tmux`) — https://code.claude.com/docs/en/cli-reference
- Claude Code agent view — https://code.claude.com/docs/en/agent-view
- Claude Code 병렬 실행 비교 — https://code.claude.com/docs/en/agents
- Claude Code 환경변수 — https://code.claude.com/docs/en/env-vars
- Claude Code statusline — https://code.claude.com/docs/en/statusline
- Codex CLI — https://developers.openai.com/codex/cli
- Codex Hooks — https://learn.chatgpt.com/docs/hooks
- Rex 공식 — https://www.superlogical.com/rex · 공개 발표(2026-12-03) https://www.superlogical.com/updates/rex-available-to-everyone
- cmux — https://github.com/manaflow-ai/cmux
- claude-squad — https://github.com/smtg-ai/claude-squad
- wrkpanel — https://github.com/svamja/wrkpanel
- hivemux(한국어) — https://hivemux.dev/ko/guides/claude-code-ghostty/
- Worktrunk — https://worktrunk.dev/ · Claude Code 연동 https://worktrunk.dev/claude-code/

### Threads

- @boris_cherny, 2026-01-31 — "The team loves Ghostty! … /statusline … 음성 받아쓰기(fn 두 번)" https://www.threads.com/@boris_cherny/post/DUMZx0YEiR4
- @boris_cherny, 2026-02-20 — `claude --worktree` / `--tmux`로 병렬 세션 격리 https://www.threads.com/@boris_cherny/post/DVAAoZ3gYut
- @boris_cherny, 2026-03-29 — "git worktree 지원, 수십 개 Claude를 동시에" https://www.threads.com/@boris_cherny/post/DWfjtLTFBhu
- @qjc.ai, 2026-02-06 — Split Pane은 tmux 또는 iTerm2(Python API) 필요 https://www.threads.com/@qjc.ai/post/DUb_7xkDFJn
- @qjc.ai, 2026-02-21 — 세션 5개 동시 `claude -w feature-auth --tmux` https://www.threads.com/@qjc.ai/post/DVDEHdxkqdy
- @qjc.ai, 2026-03-16 — "Ghostty=일반, tmux=원격, cmux=멀티 에이전트" 정리 https://www.threads.com/@qjc.ai/post/DV8_pY7E9Rx
- @bridgelab.app, 2026-10-21 — `claude --worktree --tmux` 주의 3가지(단독 사용 오류, iTerm2 네이티브 분할, `--tmux=classic`), "4개쯤부터 tmux 한계"
- @naveed_ullah600, 2026-02-05 — Ghostty+Lazygit+worktree 워크플로 시리즈(원저 dani_avila7) https://www.threads.com/@naveed_ullah600/post/DUZsZl-DP4B
- @danielsan_avila, 2026-04-03 — Ghostty+tmux+`CLAUDE_CODE_NO_FLICKER` https://www.threads.com/@danielsan_avila/post/DWrBK5_jToE
- @unclejobs.ai, 2026-02-26 — cmux 소개·cmux vs dmux 비교 https://www.threads.com/@unclejobs.ai/post/DVQCUY1CbGg

### X

- @imtaehyun, 12/4 — "Ghostty+Herdr 조합으로 쓰다 Rex로… 로컬·원격 경계 없애는 게 신세계" https://x.com/imtaehyun/status/2128610308038201372
- @LainyZine, 12/5 — Rex 한국어 정리(설치·`rex run/capture/send` 실측) https://x.com/LainyZine/status/2128879698134643098 (본문: https://www.lainyzine.com/ko/@lznews/rex-terminal-ghostty-multiplexer/)
- @ZCODER9000, 12/4 — Rex 4-에이전트 실측(성능 수치·한계) https://x.com/ZCODER9000/status/2128520747035357250
- @rudraxx13, 12/4 — "Codex·Gemini CLI는 아직 resume 미지원" https://x.com/rudraxx13/status/2128824802441896389
- @jiufeng0924, 12/5 — "cmux에서 Rex로 갈아탄다" https://x.com/jiufeng0924/status/2128969736515944563
- @_theonly1me, 12/6 — Rex 사용기(앱 닫아도 세션 유지), cmux iOS 유료 언급 https://x.com/_theonly1me/status/2129244908964004016
- @dorkitude, 12/6 — 코디네이터 1개가 tmux류 100여 세션(Codex·Claude Code) 관리, 앱에 ghostty 임베드 https://x.com/dorkitude/status/2129392199095972178
- @EveryDevAi, 12/6 — Muxy(Rust+GPUI+libghostty 멀티플렉서, worktree·알림) https://x.com/EveryDevAi/status/2129387599198593125
- @mokkos_org, 12/6 — Kitty+tmux에서 Enter=개행/Cmd+Enter=전송 매핑(Codex·Claude Code) https://x.com/mokkos_org/status/2129438988331344360
- @DeaglePc, 12/6 — tmux 안에서는 OSC 7501 상태 표시가 안 됨 https://x.com/DeaglePc/status/2129400204537524266
- @VoxVex000, 12/6 — Boris Cherny 27분 강의 요약(22:38 "SSH·tmux·git worktree로 다중 Claude" 구간) https://x.com/VoxVex000/status/2129411903109906604
- @hidetaka_dev, 12/6 — agent teams는 환경변수만 켜면 되고 tmux 불필요 https://x.com/hidetaka_dev/status/2129365407287152807
- @xrath, 10/28 — Ghostty 1.4 + tmux `extended-keys` + 한글 IME에서 Ctrl 조합 깨짐 https://x.com/xrath/status/2115222481652822332
- @xrath, 2/8 — Alacritty→Ghostty, 이유는 한글 입출력 https://x.com/xrath/status/2020302935201071410
- @trondhindenes, 12/5 — Ghostty+oh-my-zsh+starship+z/thefuck+karabiner https://x.com/trondhindenes/status/2128887783599309040
- @KalinJunYAI, 12/4 — "ghostty + oh-my-zsh + raycast" https://x.com/KalinJunYAI/status/2128812014902677885
- @elliehuxtable, 11/30 — zsh+starship+자동완성+syntax highlight+Atuin https://x.com/elliehuxtable/status/2127299245023920492
- `@_TK_YM_`, 12/4 — statusline에 원화 금액 https://x.com/\_TK\_YM\_/status/2128778861458415924
- @qualiteg_hq, 11/16 — statusline에 컨텍스트·5시간/주간 잔량 https://x.com/qualiteg_hq/status/2122092267490226425
- @kvndotgg, 12/6 — wrkpanel 제약(Node 22.13+, tmux 3.2+, macOS 전용, Claude Code 내부 의존) https://x.com/kvndotgg/status/2129444249666290079

### 개발자 블로그

- nyosegawa(逆瀬川), 2026-02-14 — Claude Code 중심 맥 환경: tmux 4분할 `dev-tmux` + Ghostty 3줄 + Starship 최소화 + Discord webhook 훅 https://nyosegawa.com/en/posts/claude-code-mac-dev-environment/

---

## 8. 확인하지 못했거나 조심할 것

- **"Rex가 Hacker News 1위 1,086점"이라는 X 게시물이 돌았지만 HN 검색 API로 확인되지 않았다.** Rex 관련 최고 기록은 다른 항목이며, 이 수치는 인용하지 않는다.
- **cmux iOS 유료($50/월)**: 한 사용자 주장만 있고 공식 가격 페이지를 확인하지 못했다.
- **Orca(Stably AI)**: 여러 X 게시물이 언급하지만 저장소·스펙을 직접 확인하지 않았다. 스타 수(15만대)도 게시물마다 달라 신뢰하지 않는다.
- **중국어 정리글의 별 수**(paperclip 12만, t3code 9만 등)는 GitHub에서 교차 확인되지 않아 인용하지 않았다. 실제로 확인한 것은 cmux 29,085 / claude-squad 8,933(2026-12-06 `gh api`)뿐이다.
- **"요즘 대세"의 표본 한계**: X 검색은 최근 1주 위주로 잡혀 2026년 상반기 담론(Boris Cherny 시리즈, cmux 등장)은 Threads·블로그로 보강했다. 실사용자 다수 통계가 아니라 게시물 빈도와 공식 문서 기준의 판단이다.
- **Zellij**: 같은 기간 X에서 에이전트 목적의 최신 실사용 글이 거의 잡히지 않았다(별개 주제인 모로코 타일 'zellij' 글이 대부분). 블로그 비교글은 "tmux보다 편의성은 좋지만 에이전트 상태는 모른다"로 일관하고, 국내 사용자는 더 적어 "대세"로 보기 어렵다.
- **도구 성격 구분**: 위 링크 중 wrkpanel(3 stars, Claude Code 전용, 2026-11-28 생성)처럼 아직 검증 기간이 짧은 도구는 기능 목록만 보고 업무에 바로 넣기보다 한 번 돌려 보고 판단하는 편이 낫다. 반대로 Ghostty·iTerm2·tmux 설정은 1차 문서에 근거가 있으므로 먼저 손대도 되는 층이다.
