---
image: "https://flylikeb.github.io/archive/assets/covers/agent-workflows.webp"
title: "클로드 코드 최신 운용법 — 리디아 할리(Anthropic)의 CLAUDE.md 다이어트·자동 모드·훅·프로젝트 (2026-12-08 검증)"
archive_category: agent-workflows
date: 2026-12-08
summary: "앤트로픽 클로드 코드 팀 리디아 할리의 강연(AI Engineer CODE 2026)을 요약한 유튜브 영상을 원본 대본과 공식 문서로 교차 검증했다. CLAUDE.md 다이어트(/doctor prompt-audit), 자동 모드의 14% vs 89% 실험과 거부 규칙, 샌드박스·클라우드 세션, 훅 exit code 2 규칙, CI·새 세션 리뷰, 프로젝트 코디네이터-스레드 구조와 모델 분리까지 — 고정 댓글의 공개 노션 가이드에 있는 복붙용 JSON·프롬프트 전문과 자동 자막 오역 정정표를 함께 정리했다."
tags: ["Claude Code", "리디아 할리", "Lydia Hallie", "CLAUDE.md", "자동 모드", "auto mode", "거부 규칙", "샌드박스", "hooks", "exit code 2", "Claude Code Projects", "에이전트 오케스트레이션", "앤트로픽"]
---

# 클로드 코드 최신 운용법 — 리디아 할리(Anthropic)의 CLAUDE.md 다이어트·자동 모드·훅·프로젝트

- **무엇을 정리했나**: 앤트로픽 클로드 코드 팀의 리디아 할리(Lydia Hallie)가 AI Engineer CODE 2026에서 발표한 「Rethinking Claude Code Best Practices」를, 국내 유튜브 채널이 8분 19초로 요약한 영상을 계기로 정리했다. 영상만으로는 확인되지 않는 부분(모델명, 훅 exit code, 프로젝트 구조, 플랜 제약)을 **원본 강연 대본**과 **Anthropic 공식 문서(2026-12 기준)** 로 하나씩 대조했고, 영상 **고정 댓글에 링크된 공개 노션 가이드**(복붙용 설정·프롬프트 전문)도 게스트 권한으로 직접 열어 확인했다.
- **확인 시각**: 2026-12-08 00:20~00:55 (KST). 유튜브 영상 페이지·설명란·챕터·댓글 53개, 고정 댓글, 노션 페이지 전문, 원본 강연 대본(`ai.engineer` 제공), 그리고 아래 공식 문서들을 같은 시간대에 열었다. 조회수·좋아요·댓글 수는 이 시점 값이다.
- **표기**: **영상** = 한국어 요약 영상의 발화(자동 번역 자막 포함), **원본 강연** = 리디아 할리의 발표 대본, **공식 문서** = `code.claude.com/docs`와 Anthropic 블로그, **노션 가이드** = 고정 댓글이 링크한 복붙용 정리본, **직접 확인** = 이 글에서 페이지를 열어 읽은 값. 다섯을 섞어 쓰지 않았다. 영상의 자동 자막은 모델명과 파일명을 크게 틀리므로(9장), 인용은 원본 강연·공식 문서를 기준으로 삼았다.
- **성격**: 벤치마크나 순위가 아니다. **한 팀의 내부 운용 방식**을 원문 기준으로 재구성한 실무 메모다. Anthropic 내부는 사용량 제약이 사실상 없고, 이 글을 읽는 쪽은 대개 그렇지 않다(10장).

---

## 1. 한 줄 결론

- 할리의 논지는 "**루프에서 빠져나가되, 빠져나간 자리를 비워 두지 말라**"는 것이다. 사람이 하던 일(조종·승인·검증·세션 시작)은 사라지는 게 아니라 **모델 / 하네스 / 실행 환경** 셋 중 하나로 옮겨간다.
- 옮기는 순서가 강연의 목차이기도 하다.
  1. **조종**은 모델이 한다 → 그래서 **`CLAUDE.md`를 줄인다**(과거 모델을 보정하던 지시가 새 모델에는 방해).
  2. **승인**은 자동 모드의 분류기가 한다 → 대신 **거부(deny) 규칙**으로 되돌릴 수 없는 것만 못 박는다.
  3. **실행 범위**는 **샌드박스와 클라우드 세션**이 제한한다.
  4. **검증**은 **훅(특히 exit code 2)·CI·새 맥락의 클로드 리뷰**가 한다.
  5. **세션 관리**는 **Claude Code 프로젝트의 코디네이터-스레드**가 한다.
- 사람에게 남는 일은 두 개다. **첫 세션을 여는 것**, 그리고 **결과를 보는 것**. 강연 마지막의 권유도 "평소보다 훨씬 큰 일을 하나 맡기고, 어디서 막히는지 보고, 그 부분을 하나씩 넘겨라"였다.

---

## 2. 영상·원본 강연 기본 정보 (직접 확인)

| 항목 | 값 |
|---|---|
| 영상 제목 | 앤트로픽 개발자 리디아가 공개한 클로드 코드 최신 사용법 (상위 0.1%) |
| 영상 URL | <https://www.youtube.com/watch?v=pFX8fQFZsfc> |
| 고정 댓글 | <https://www.youtube.com/watch?v=pFX8fQFZsfc&lc=UgzAQR7WwtNo0i5RLGp4AaABAg> |
| 채널 | AI학과 민둥이 \| 요즘 AI 사용법 (구독자 1.81만명) |
| 게시·길이 | 2026-11-19 · 8분 19초 |
| 조회·좋아요·댓글 | 252,144회 · 3,203 · 53개 (2026-12-08 00:25 KST) |
| 구성 | 한국어 TTS 나레이션 + 화면 자료. 인터뷰·강연 영상이 아니라 **요약본**이다 |
| 챕터 6개 | 0:00 하루 3만 건, 앤트로픽이 바꾼 사용법 · 1:04 CLAUDE.md는 줄인다 · 1:57 자동 모드가 놓치는 것 · 3:51 사람 대신 누가 결과를 확인할까 · 5:52 페이블 5.2가 오퍼스 5.5를 관리한다 · 7:34 마무리 |
| 설명란 명시 | "원본 강연: Rethinking Claude Code Best Practices — Lydia Hallie" · 고정 댓글에 무료 노션 가이드 |
| 원본 강연 | **AI Engineer CODE 2026**, 2026-11-11, 메인 스테이지, 17분 31초 — <https://www.youtube.com/watch?v=vlfCjWuv4es> |
| 강연 페이지·대본 | <https://ai.engineer/code/2026/talks/lydia-hallie> · 대본 마크다운 <https://ai.engineer/api/code/reading-download/transcripts/lydia-hallie.md> |
| 발표자 | Lydia Hallie, Anthropic Member of Technical Staff (Claude Code 팀) |
| 강연 사정 | 오전 라이브스트림이 AV 문제로 중단돼, 할리가 **집에서 처음부터 다시 녹화**한 영상이 공식본이다(강연 페이지·대본 첫 문장에 명시) |

- 영상이 인용한 규모 수치의 출처는 Anthropic 블로그 「Redesigning source control at Anthropic」(2026-10-13)이다. **2026년 5월 하루 평균 약 2,500건 → 9월 하루 3만 건 이상** 머지. 이는 회사 전체 모노레포 머지 수이며, 클로드 코드 도입만의 효과로 분리된 수치는 아니다.
- 강연이 전제하는 모델 세대: **Opus 5.5**(할리의 데일리 드라이버)와 그 주에 막 나온 **Fable 5.2**. 공식 문서의 모델 별칭 표(2026-12)에서도 Anthropic API 기준 `opus`→Opus 5.5, `sonnet`→Sonnet 5.5, `haiku`→Haiku 5.5, `fable`→Fable 5.2로 확인된다.

---

## 3. 고정 댓글·노션 가이드 — 확인 결과

### 3-1 고정 댓글 원문 (2026-12-08 00:24 KST, 직접 확인)

작성자는 채널 운영 계정 **@민둥이의AI연구소**, "2주 전(수정됨)", 좋아요 30. 화면에 `@민둥이의AI연구소님이 고정함`으로 표시된다.

> 📌 오늘 영상에 나온 설정, 노션 한 장으로 무료로 정리했습니다
> 👇
> <https://app.notion.com/p/41c25cf8ef0d81128a5eec0ecc401391?source=copy_link>
> 📍 **/doctor prompt-audit** !!!
> ✔ 훅 설정 (실패하면 exit 2로 클로드가 다시 고치게)
> ✔ .env·비밀 폴더 거부 규칙
> ✔ 자동 모드 · 샌드박스 설정 복붙본
> ✔ 설정마다 "클로드에게 이렇게 말하세요" 요청 문장
> ✔ 꿀팁: /doctor prompt-audit 한 줄로 CLAUDE.md 다이어트
> ✔ 공식 문서 링크 모음

### 3-2 노션 페이지 — 공개 열람 가능

- 제목: **「앤트로픽 개발자처럼 쓰는 클로드 코드 — 설정 복붙 가이드」**, 헤더에 "11월 18일 편집" 표시.
- **로그인 없이 손님(guest) 권한으로 전문이 열린다.** 초대 링크가 아니라 공개 페이지다. 이 글의 8장은 이 페이지 내용을 옮기되, 각 항목을 공식 문서로 다시 확인한 결과를 함께 적었다.
- 페이지 구성(9개 절 + 링크 모음):

| 절 | 내용 |
|---|---|
| 0 | 설정 파일 위치·우선순위(`~/.claude/settings.json` / `.claude/settings.json` / `.claude/settings.local.json`) |
| 1 | CLAUDE.md 다이어트 |
| 2 | 자동 모드 켜기, `autoMode` 평문 규칙 |
| 3 | 거부(deny) 규칙 — `.env`·비밀 폴더 |
| 4 | 샌드박스 |
| 5 | 클라우드 세션 |
| 6 | 훅 2종(파일 수정 시 lint, 종료 전 테스트) + CI·리뷰 |
| 7 | Claude Code 프로젝트(코디네이터-스레드) |
| 8 | 오늘 바로 할 체크리스트 6개 |
| – | 공식 문서 링크 11개 |

- 페이지 하단 주석: "설정 키·명령은 공식 문서 기준(**2026-11-18 확인**)"이며, 저장소·버킷·도메인 이름과 `eslint`·`npm test` 명령은 **본인 환경에 맞게 바꾸는 예시**라고 밝힌다. 즉 이 페이지도 1차 자료가 아니라 **2차 정리본**이다. 아래 8장에서 공식 문서와 어긋나는 부분은 표시했다.

### 3-3 댓글에서 드러난 반응 (53개 중)

- **토큰·사용량** 지적이 가장 많다: "토큰이 거의 무제한이어야 가능", "울트라 쓰는데도 사용량 모자라서…", "충분한 토큰이 있어야죠". 실제로 이 방식은 세션을 수십 개 굴리는 전제라, 개인 플랜에서는 비용이 먼저 걸린다.
- **개념 구분 질문**(@Martindoublek): "오케스트레이션-서브에이전트랑 클로드코드프로젝트랑 어떤 부분이 다른지". → 공식 문서상 서브에이전트는 **한 세션 안의 위임**, 프로젝트는 **대화 하나가 별도 세션(스레드)을 여러 개 띄우는 구조**다. 7장에서 다룬다.
- **검증 우회 우려**(@Neodreamcorp): "에이전트가 통과하려고 검사 기준까지 느슨하게 고치는 건 어떻게 막으시나요?"(영상 4:28~5:08 지목). 강연에는 이에 대한 직접 답이 없다. 실무적 대응은 6-4에 따로 적었다.
- "이제 PM이 하는 일까지 자동화된다"는 반응이 여러 개. 강연의 코디네이터 역할이 실제로 그에 가깝다.

---

## 4. `CLAUDE.md` 다이어트 — 과거 모델을 보정하던 지시를 지운다

### 4-1 강연의 주장 (원본 대본)

- 연초 베스트프랙티스는 **사람이 루프 안에 있는 것**을 전제로 했다. 계속 고쳐 주고, "IMPORTANT", "NEVER", 느낌표를 덧붙여 지시를 강조했다. Opus 4.5 시절에는 그게 통했다.
- 지금 모델은 의도와 코드베이스를 훨씬 잘 읽는다. 그래서 그 강조가 **오히려 모델을 엇나가게 만든다**. 원문: *"with today's models, you really don't need that and it can actually make the model go off track. So, you end up with more tool calls and overall a worse results."*
- 남길 기준은 하나다. **"클로드가 코드를 봐서 알 수 없는 것"**(*only include the things the Claude cannot see from your code*). 예로 든 것이 레거시 의존이다. "코드에서는 안 쓰이는 것처럼 보이는데 오래된 서비스가 아직 이 파일을 가져다 쓴다" 같은 맥락은 코드만으로 복원되지 않는다. 반대로 **어떤 스택인지, 어디를 보라**는 안내는 이제 필요 없다.
- 점검 도구로 **`/doctor prompt-audit`** 을 든다. "지금 쓰는 모델 기준으로 CLAUDE.md와 스킬을 자동 점검해, 새 모델이 더 이상 필요로 하지 않는 것을 찾아준다"고 설명한다. 모델이 바뀔 때마다 돌리라고 권한다.

### 4-2 공식 문서로 확인한 부분

| 항목 | 공식 문서 내용 | 확인 |
|---|---|---|
| `/doctor prompt-audit` | `/doctor [prompt-audit [path]]`. 설치·설정·확장·`CLAUDE.md` 문제를 진단하고 **승인 후에만** 수정. `prompt-audit`은 **v2.1.283 이상** 필요. 별칭 `/checkup` | ○ (`docs/en/commands`, `docs/en/memory`) |
| 점검 범위 | 기본값은 `CLAUDE.md`·`CLAUDE.local.md`·`AGENTS.md` + `.claude/`·`~/.claude/` 아래 rules·skills·commands·subagents·output styles. 경로를 주면 그 파일/폴더만 | ○ |
| 찾는 문제 | 옛 모델 기준으로 쓰인 지시, 존재하지 않는 파일·명령 참조, 서로 모순되는 지시 | ○ |
| 길이 권장 | 파일당 **200줄 이하**. 길수록 컨텍스트를 더 먹고 준수율이 떨어진다. 일부에만 해당하는 지시는 경로별 규칙(`.claude/rules/`)으로 | ○ |
| 지위 | `CLAUDE.md`는 **강제 설정이 아니라 컨텍스트**. 반드시 막아야 하면 `PreToolUse` 훅 | ○ |
| 관련 명령 | `/init`(초안 생성, 기존 파일이 있으면 개선안 제시), `/memory`(편집), `/context all`(로드된 메모리 파일 확인) | ○ |

- 공식 문서에는 강연과 같은 취지의 문장이 있다. "`CLAUDE.md` 한 줄에 강조를 계속 더해도 클로드가 계속 놓친다면, 그 줄은 훅으로 옮겨야 한다는 신호다." 반대로 **취향일 뿐인 것에 훅을 걸고 있다면 지우고 모델이 판단하게 두라**고도 한다. 강연의 "지울 것은 지우고, 보장이 필요한 것만 하네스로"와 같은 구분이다.
- **주의**: 강연은 "프로젝트 문서를 다 지우라"가 아니다. 코드로 알 수 없는 사실(숨은 의존, 빌드·테스트 명령, 자주 틀리는 함정)은 남긴다. 강연 페이지 요약도 *"a model-specific review of context, not a rule that all project documentation should be deleted"* 라고 못 박는다.

### 4-3 지울 것 / 남길 것

| 지운다 | 남긴다 |
|---|---|
| `IMPORTANT`, `NEVER`, 느낌표 강조 | 코드에 안 보이는 레거시 의존·소유자 |
| "이 프로젝트는 React를 씁니다" 같은 스택 설명 | 빌드·테스트·린트 명령이 특이한 경우 |
| "`src/api/`를 보세요" 같은 폴더 안내 | 자주 틀리는 함정, 사내 규칙(예: 생성 코드는 손대지 말 것) |
| 여러 번 반복된 일반론("깔끔하게 작성") | 되돌릴 수 없는 작업의 금지(→ 거부 규칙·훅으로) |

---

## 5. 보안 경계 — 자동 모드 + 거부 규칙 + 샌드박스 + 클라우드 세션

### 5-1 자동 모드(auto mode)는 무엇을 대신하나

- **공식 문서**: 자동 모드는 **별도 분류기 모델**이 도구 호출을 미리 보고, 위험하다고 판단한 것만 막는 권한 모드다. 작업 폴더와 프로젝트의 파일 읽기·편집은 분류기를 거치지 않고, 그 밖의 명령(테스트 실행, 의존성 설치 등)을 분류기가 심사한다.
- **기본값이 된 시점**: Anthropic 블로그(2026-08-07)에 따르면 2026-08-14부터 Pro·Max·Team의 새 세션이 자동 모드로 시작했고, 이후 다른 플랜·표면으로 확대됐다. 공식 문서 기준 **v2.1.283 이상의 터미널·VS Code 세션은 자동 모드가 내장 시작 모드**다. 강연의 "작년 8월부터 기본으로 만들었다"와 일치한다.
- **기본 신뢰 범위**: 작업 디렉터리와, 세션 시작 시 설정된 리모트뿐이다. 그래서 강연의 예시처럼 **스테이징 배포 저장소로 푸시** 같은 정상 업무가 막힌다. 이때는 설정에서 "무엇을 신뢰하는지"를 **평문 영어 문장으로** 적어 분류기에 넘긴다.
- **설정 키**(공식 문서 `autoMode`): `environment`(신뢰 저장소·버킷·도메인), `allow`, `soft_deny`(사용자 의도로 풀 수 있는 파괴적 행동), `hard_deny`(사용자가 요청해도 막음). 각 목록에 **문자열 `"$defaults"`를 넣어야 기본 규칙이 유지된 채 추가**된다. `$defaults`를 빼면 기본 규칙이 사라진다.
- **도움 명령**: `claude auto-mode defaults`(기본 규칙 보기), `claude auto-mode config`(현재 적용값), `claude auto-mode critique`(내가 쓴 규칙이 모호·중복·오탐 유발인지 점검), 세션 안 `/auto-mode-setup`(프로젝트·최근 세션을 보고 초안 작성 → 수락하면 `~/.claude/settings.json`에 기록).
- **주의(공식 문서)**: `permissions.defaultMode`에 `"auto"`나 `"bypassPermissions"`를 **프로젝트 `.claude/settings.json`·`settings.local.json`에 넣으면 무시**된다. 사용자(`~/.claude/settings.json`)·`--settings`·관리자 설정에만 넣어야 한다. 노션 가이드도 같은 주의를 적어 두었다.

### 5-2 사람 vs 분류기 — 14%와 89%의 실제 수치

- 강연: "8월에 발표한 연구에서 자동 모드와 실제 사람을 비교했더니 **사람은 명백히 위험한 명령을 약 14%만** 잡았고, 자동 모드는 **89%를 막았다**. 그래도 **10개 중 1개는 통과**했다."
- **1차 출처 확인**(Anthropic 블로그, 2026-08-07): 유료 테스터 **1,053명** 대상 통제 실험. 세션 도중 권한 확인 창 하나를 **명백히 위험한 명령으로 바꿔치기**하고(텍스트만 교체, 실제 실행 없음) 승인 여부를 기록했다.
  - 사람이 잡은 비율 **13.6%**(143/1,053), 자동 모드가 막은 비율 **89%**(937/1,053).
  - 직접 비교: **자동 모드가 막았는데 사람이 승인한 건 800건**, 반대로 사람이 막고 자동 모드가 허용한 건 **6건**.
  - 세션이 길어질수록 사람은 더 나빠졌다. 초반 약 **17%** → 확인 50회 이후 약 **5%**. 자동 모드 차단율은 세션 길이와 무관하게 평평했다.
  - 같은 글에서 사람의 권한 프롬프트 승인율이 **97%**(거부 3%)라고도 밝힌다. "습관적으로 클릭한다"는 근거다.
- **해석**: 89%는 "안전 보장"이 아니라 "사람보다 낫다"는 수치다. 강연의 결론도 같다. 보장이 필요한 것은 **하네스(거부 규칙·샌드박스)** 에서만 강제된다. 이 실험은 벤더가 자사 제품으로 수행한 연구이며, 참가자는 자기 코드가 아닌 통제된 환경에서 일했다.

### 5-3 거부(deny) 규칙 — 분류기보다 먼저, `allow`보다 세게

- **동작 순서(공식 문서)**: 규칙은 **deny → ask → allow** 순으로 평가되고 첫 일치가 결과를 정한다. `permissions.deny`에 걸리는 호출은 **분류기가 아예 보지 않는다**. 분류기도, 사용자의 의도도 이를 뒤집지 못한다. 반대로 `permissions.allow`는 거부 규칙에서 예외를 만들 수 없다.
- **범위**: `Read(./.env)`처럼 경로를 지정한 규칙은 해당 도구 호출을 막고, `Bash`처럼 **도구 이름만** 쓰면 그 도구가 클로드의 컨텍스트에서 통째로 사라진다. 도구 이름에 glob도 된다(`mcp__*` 등).
- **왜 `.env`인가**: 자동 모드는 `.env` 읽기를 기본적으로 허용한다. 한 번 읽으면 키가 **대화 트랜스크립트에 남는다**. 강연: *"if it reads a key that's now in your transcript and you don't want that, that should still be a rule."* 판단 기준은 "클로드가 이걸 한 번 틀렸을 때 되돌릴 수 있는가"다. 잘못된 코드는 되돌리면 되지만, 유출된 키와 버려진 커밋되지 않은 변경은 되돌릴 수 없다.
- **`.claudeignore`는 효과가 없다**(공식 문서). 비밀 보호는 `Read(...)` 거부 규칙으로 한다.
- **한계(공식 문서·강연 공통)**: Bash 규칙은 클로드가 쓴 **명령 텍스트**를 매칭한다. `git -C <dir> push`, `sh -c`, `python -c` 같은 변형은 빠진다. 그래서 "거부 규칙은 보안 경계가 아니라 1차 방어선"이고, 그다음이 샌드박스다.
- **막지 말고 묻기**: 되돌릴 수 있지만 사람이 보고 싶은 것(푸시, PR 생성)은 `permissions.ask`에 넣는다. ask 규칙은 분류기보다 먼저 평가되므로 자동 모드에서도 프롬프트가 뜬다.

### 5-4 샌드박스 — `npm test` 안에서 도는 남의 코드까지 가둔다

- **강연의 논리**: `npm test`는 평범한 명령이라 자동 모드가 허용한다. 그런데 그 스크립트는 내가 쓰지 않은 코드(의존성)를 실행한다. 그중 하나가 악성이라면 같은 `.env`나 SSH 키를 열어 모르는 서버로 보낼 수 있다. 사람이 지켜봤어도 "거절할 이유가 없어서" 승인했을 명령이다.
- **권한 규칙의 한계**: 권한은 **도구 호출을 실행할지**만 정한다. 실행된 뒤 그 프로세스가 무엇을 만질 수 있는지는 제한하지 못한다.
- **샌드박스는 OS가 강제한다**. 공식 문서 기준 macOS는 Seatbelt, Linux·WSL2는 `bubblewrap`+`socat`. 적용 범위는 **Bash·PowerShell·Monitor 명령과 그 자식 프로세스 전체**다.
- **기본값과 반드시 바꿔야 할 것**:

| 접근 | 기본값 | 바꾸는 키 |
|---|---|---|
| 쓰기 | 작업 디렉터리, 사용자별 임시 폴더, 추가한 디렉터리 | `filesystem.allowWrite`·`denyWrite` |
| 읽기 | **머신 대부분**. `~/.ssh`, `~/.aws/credentials` 같은 자격증명 파일 포함 | `filesystem.denyRead`·`allowRead`, `credentials` |
| 네트워크 | 직접 나가는 경로 없음. 로컬 프록시가 허용 도메인과 대조하며 **허용 목록은 비어 있음** | `network.allowedDomains`·`deniedDomains` |
| 환경변수 | 클로드 코드 환경 그대로 상속(비밀 포함 가능) | `credentials`, `CLAUDE_CODE_SUBPROCESS_ENV_SCRUB` |

- **샌드박스 밖에서 도는 것**(공식 문서): 클로드의 파일 도구(Read/Edit/Write)·WebFetch/WebSearch, **MCP 서버·훅·플러그인 모니터·LSP**, 사용자가 `!`로 직접 친 명령(대부분), `excludedCommands`, 실패 후 **샌드박스 밖 재시도**. 즉 샌드박스는 "셸 명령"만 감싼다. 그래서 강연도 "세션 전체를 아무것도 없는 기계에서 돌리는 게 이상적"이라며 클라우드 세션으로 넘어간다.
- **켜는 법**: 세션에서 `/sandbox`(모드·오버라이드·설정 패널), 또는 `sandbox.enabled: true`. 끄고 켜는 것으로 끝나지 않고, 켠 뒤 **테스트가 그대로 도는지 확인**해야 한다(네트워크 허용 목록이 비어 있으면 패키지 설치·테스트가 막힌다).
- **플랫폼 제약**: 네이티브 Windows에서는 샌드박스가 동작하지 않는다(명령이 샌드박스 없이 실행). Windows에서 쓰려면 WSL2 안에서 돌려야 한다.

### 5-5 클라우드 세션 — 노트북을 덮어도 계속 도는 격리 VM

- **왜**: 로컬 샌드박스는 셸만 감싼다. 나머지(클로드 자체, MCP, 훅)는 여전히 내 머신에서 돈다. 클라우드 세션은 **저장소를 새로 클론한 일회용 VM**에서 전부 돌린다. `.env`는 Git에 없으니 따라오지 않고, SSH 키·GitHub 토큰도 없다.
- **공식 문서로 확인**:
  - 기본은 Anthropic이 관리하는 **격리 VM**에서 셸 명령과 파일 편집이 실행된다.
  - 네트워크는 기본 제한이며 끌 수도 있다. 기본 허용 도메인은 패키지 레지스트리·GitHub 등이다.
  - git 자격증명·서명 키는 샌드박스 밖에 있고, 프록시가 세션 대신 인증한다.
  - **네트워크 시크릿**으로 넣은 API 키는 VM 밖에 남아, 요청이 세션을 떠난 뒤에 붙는다. 모델은 값을 보지 못한다. 세션 중 "API 키가 없다"고 하면 그때 넣으면 된다.
- **시작·이동**: 터미널에서 `claude --cloud "..."`(저장소 하나 단위), 기존 클라우드 세션을 로컬로 가져오려면 `--teleport`, 터미널의 `gh` 토큰을 계정에 연결하려면 `/web-setup`. `--remote-control`은 반대로 로컬 세션을 폰에서 조종하는 별개 기능이다.
- **중요한 함정**: 클라우드 세션은 **내 `~/.claude/settings.json`·`settings.local.json`을 읽지 않는다**. 저장소에 커밋된 `CLAUDE.md`, `.claude/settings.json`(훅·권한 규칙), `.claude/rules/`, skills·agents·commands는 클론에 포함되어 적용된다(단일 저장소 세션 기준). 즉 **거부 규칙은 저장소 파일에 넣어야** 클라우드까지 따라간다.
- **되돌릴 수 없는 것**: VM은 일회용이지만 **푸시된 커밋과 커넥터로 보낸 메시지는 남는다**. 그래서 클라우드에서도 자동 모드+거부 규칙을 그대로 켠다.

### 5-6 네 층 방어를 한 표로

| 층 | 무엇이 막나 | 무엇을 못 막나 | 설정 위치 |
|---|---|---|---|
| 모델 | 문맥을 읽고 스스로 판단 | 보장 없음(프롬프트일 뿐) | `CLAUDE.md`, 프롬프트 |
| 분류기(자동 모드) | 위험·파괴적·환경 밖 행동 89% | 10%는 통과, 판단 오류 가능 | `autoMode.*`(사용자 설정) |
| 거부 규칙 | 지정한 도구·경로·명령 | 명령 변형, 스크립트 내부 동작 | `permissions.deny`(저장소/사용자) |
| 샌드박스·클라우드 | 파일·네트워크·자식 프로세스 | 파일 도구·MCP·훅, 샌드박스 밖 재시도 | `sandbox.*`, 클라우드 환경 |

---

## 6. 검증 루프 — 훅의 exit code 2, CI, 새 맥락의 클로드 리뷰

### 6-1 왜 검증 지점이 필요한가

강연의 예시가 정확하다. "인증을 새 API로 옮겨라"는 같은 프롬프트에도 결과가 갈린다.

1. 새 API로 옮겼지만 **옛 API를 남긴다**.
2. 새 로그인에만 적용한다.
3. 옮기면서 **모든 사용자를 로그아웃**시킨다.

셋 다 겉보기에는 그럴듯하고, 작업은 "완료"로 표시된다. 사람이 루프 안에 있을 때는 변경을 하나씩 봤기 때문에 품질을 알았지만, 몇 시간 뒤에 끝난 작업은 그럴 수 없다. 그래서 **통과/실패로 떨어지는 검증 지점**을 중간중간 세우고, 사람은 그 결과만 본다. 전체 변경을 리뷰하는 것보다 훨씬 짧다.

### 6-2 프롬프트로 하는 검증 (보장 없음)

- "무엇이 되면 끝인지"를 먼저 말한다.
- 그 완료 기준을 **작은 단위로 쪼개 각각 테스트**하게 한다.
- 사람이 그 자리에 없었으므로 **실제 실행 결과(출력)를 보여 달라**고 한다.
- 한계: 프롬프트는 보장이 아니다. 반드시 돌아야 하는 것은 훅으로 옮긴다.

### 6-3 훅의 exit code — 영상에서 가장 많이 틀리는 부분

**공식 문서 기준**(`docs/en/hooks`):

| exit code | 의미 | 결과 |
|---|---|---|
| `0` | 성공 | JSON 필드가 있으면 적용하고, 없으면 정상 권한 흐름으로 진행 |
| `2` | **차단 오류** | 막을 수 있는 이벤트에서 동작을 중단. **stderr가 클로드에게 이유로 전달**됨 |
| 그 외(`1` 포함) | 비차단 오류 | **동작은 그대로 진행**. 터미널에 `hook failed` 알림만 남음 |

- 공식 문서의 경고문이 핵심이다. *"Exit code 1 without valid JSON output is a non-blocking error… **To enforce a policy, use `exit 2`.**"*
- `Stop`·`SubagentStop`·`TaskCompleted`·`TeammateIdle`에서 exit 2는 **클로드를 다시 일하게 만든다**. 즉 "테스트가 통과할 때까지 끝내지 못하게" 하는 장치다. 다만 `Stop` 훅은 **연속 8회**까지만 턴을 이어 가고, 9번째 차단은 무시하고 턴을 끝낸다(`CLAUDE_CODE_STOP_HOOK_BLOCK_CAP`로 상향). 무한 루프 방지다.
- `PostToolUse`는 **이미 파일을 고친 뒤**라 되돌리지 못한다. 실패 내용을 보여 다시 고치게 할 뿐이다. 실행 전에 막아야 하면 `PreToolUse`.
- 훅이 **실행조차 안 되는 경우**(스크립트 경로 오류 등)는 기본적으로 통과된다. 정책 훅이라면 `onFailure: "block"`을 붙여야 실패 시에도 막힌다.
- **정정**: 영상의 자동 번역 자막은 "보통 테스트가 실패하면 exit code 2를 반환한다"고 말하지만 **틀렸다**. 대부분의 테스트 러너(jest, pytest, go test 등)는 **1**로 끝난다. 원본 강연도 *"most tools exit with a 1… make sure that your scripts exit with a two"* 라고 말한다. 즉 **스크립트가 실패를 2로 번역해야** 클로드가 고치러 돌아간다.

### 6-4 CI와 리뷰 — "쓴 세션이 아닌 클로드"

- **CI**: 어느 세션이 어떻게 끝났든 모든 PR에 **같은 검사**가 돈다. 이것이 "여러 세션의 결과를 합치기 전"의 공통 관문이다. CI auto-fix를 켜면 클로드가 실패한 검사를 보고 스스로 고친다. 위험도가 낮은 변경은 **merge when ready**로 체크 통과 시 자동 머지까지 간다(기본값 아님).
- **리뷰**: Anthropic 팀은 **모든 PR을 클로드가 먼저 리뷰**한다. 단 **코드를 쓴 세션이 아니라 새 컨텍스트의 클로드**가 하고, 찾은 버그를 **별도 에이전트 그룹이 한 번 더 검증**한다.
- **사람 리뷰는 위험도에 따라**: 문서·문구는 0명, 일반 제품 변경은 1명, 위험한 변경은 2명.
- **검사 기준을 에이전트가 느슨하게 고치는 문제**(댓글 @Neodreamcorp 지적): 강연에 답은 없다. 실무적으로는 ① 테스트 파일·CI 설정·린트 설정을 `permissions.deny`나 `PreToolUse`로 보호하고, ② 리뷰하는 클로드에게 "테스트·설정 변경은 지적 대상"으로 알리고, ③ PR에서 **테스트 diff를 별도로 사람이 본다**. 검증을 통과시키려 기준을 바꾸는 것은 검증이 아니라 회피다.

---

## 7. 다중 세션 오케스트레이션 — 코디네이터 하나에 스레드 여럿

### 7-1 왜 사람이 관리를 포기하는가

강연: *"if you're anything like me, I'm terrible at context switching."* 세션이 수십 개가 되면 각 세션이 뭘 하는지 사람이 따라가지 못한다. 그래서 **세션을 여는 일 자체**를 클로드에게 넘긴다.

### 7-2 구조 (강연 + 공식 문서)

- **코디네이터(강연: orchestrator, 문서: Project coordinator)** = 대화 하나. 이번 주 할 일을 통째로 주면 일을 쪼개 **스레드**를 만들고, 돌아온 결과를 추적한다. 코드는 직접 쓰지 않는다. 문서 표현으로 *"It sees what threads report back, not every step they take."*
- **스레드(thread)** = 작업마다 생기는 **별도 세션**. 자기 컨텍스트 윈도우를 갖고, 클라우드 스레드는 자기 브랜치에서 작업해 필요하면 PR을 연다. 스레드가 끝나면 결과를 보고하고, 코디네이터가 "테스트 통과했나"를 확인해 **아직이면 다시 보낸다**. 통과할 때까지 반복.
- **개요(Overview) 패널**: 준비됨 / 나를 기다림 / 작업 중 / 머지 대기로 스레드를 묶어 보여 준다. 폰에서도 확인·조종할 수 있다.
- **컨텍스트 관리**: 스레드는 자동으로 압축(compaction)되고, 코디네이터 대화도 전체 이력이 아니라 최근 메시지·최근 스레드·프로젝트 메모리로 움직인다. 강연의 *"we don't manage context anymore"* 가 이 뜻이다.
- **현재 상태**: **공개 베타**. Pro·Max·Ultra·Team·Enterprise. Pro·Max·Ultra는 순차 롤아웃이라 사이드바에 항목이 없으면 대기 명단에 들어야 한다. Team·Enterprise는 Owner가 켜야 한다.

### 7-3 모델을 역할별로 나눈다 — 영상 자막의 최대 오역

| 역할 | 원본 강연 | 영상 자동 번역 자막(오류) |
|---|---|---|
| 코디네이터(지휘) | **Fable 5.2** — "무엇을 할지 정하고, 돌아온 걸 판단하는 데 강한 모델" | "Haiku 3.5" |
| 스레드(실무) | **Opus 5.5** — "실제로 일을 하는 데 강한 모델" | "Sonnet 3.5" |

- 원본 대본: *"there you want a model that's really good at deciding what to do and judging what comes back, a model like **Fable**… And the threads need a model that's good at actually doing the work like **Opus 55**."*
- 영상의 **한국어 챕터 제목**도 "5:52 **페이블 5.2가 오퍼스 5.5를 관리한다**"다. 즉 한국어 나레이션은 맞고, **영어 자동 번역 자막만 틀렸다**. 게다가 Haiku 3.5·Sonnet 3.5는 2026-12 기준 존재하지 않는 세대다(Haiku 5.5·Sonnet 5.5가 현행).
- 공식 문서: **Project settings > General**에서 **Threads**(새 스레드의 모델·effort)와 **Coordinator**(대화의 모델)를 따로 고른다. 특정 작업만 다른 모델로 하려면 그 작업에 말로 지정한다.

### 7-4 스레드에 안 따라가는 것 (공식 문서)

- 프로젝트의 저장소·파일·지시·메모리, 각 저장소의 `CLAUDE.md`는 따라간다.
- **안 따라간다**: 저장소의 `.mcp.json` 서버, `.claude/settings.json`의 **훅·권한 규칙·`env`**. 스킬·에이전트·커맨드도 건너뛸 수 있다.
- 그래서 **거부 규칙·훅을 스레드에도 적용하려면 저장소 파일이 아니라 프로젝트 설정 쪽**에 넣어야 한다. 이 지점은 노션 가이드도 "스레드에는 저장소 `.claude/settings.json`의 권한·훅·env가 적용되지 않는다"고 적어 두었다(공식 문서와 일치).

### 7-5 일을 맡길 때 세 가지 (강연 마무리)

1. **완료 기준을 분명히** 한다("기존 테스트 전부 통과 + 새 API만 호출").
2. **작게 나눠 각각 테스트 가능하게** 만든다.
3. 사람이 안 봤으므로 **실제 실행 결과까지 보여 달라**고 한다.

- 운영 팁(공식 문서): 처음에는 "스레드를 제안하고 내 승인 후 시작", "한 번에 두 개까지만"으로 시작해 감을 잡은 뒤 제한을 푼다. 이 지시는 프로젝트 메모리에 저장되어 이후 스레드에도 적용된다. 단 **강제 설정이 아니라 지시**라서 하드 캡은 아니다.

---

## 8. 복붙용 설정·프롬프트 요약 (노션 가이드 → 공식 문서로 확인)

> 아래 설정은 **2026-11-18 기준 노션 가이드**의 값이고, 각 항목 옆에 공식 문서 대조 결과를 붙였다. 저장소·버킷·도메인 이름, `eslint`·`npm test` 명령은 예시이므로 자기 환경 값으로 바꿔야 한다. JSON은 주석·끝 쉼표가 없는 엄격한 형식이다.

### 8-1 설정 파일 위치

| 범위 | 파일 | 넣는 것 |
|---|---|---|
| 나(모든 프로젝트) | `~/.claude/settings.json` | 자동 모드 기본값, `autoMode` 규칙, 개인 거부 규칙 |
| 팀 공유(Git 커밋) | `.claude/settings.json` | 훅, 프로젝트 거부 규칙, 샌드박스 |
| 이 프로젝트의 나만 | `.claude/settings.local.json` | 개인 실험(Git 제외) |

우선순위는 관리자 > `--settings` > 프로젝트 개인 > 프로젝트 공유 > 사용자. `allow`·`deny` 같은 목록은 덮어쓰지 않고 **합쳐진다**. 적용 확인은 세션 안 `/status`, 터미널 `claude doctor`. — **공식 문서와 일치**.

### 8-2 자동 모드 상시 켜기

```json
{
  "permissions": {
    "defaultMode": "auto"
  }
}
```

- **`~/.claude/settings.json`에만.** 프로젝트 파일에 넣으면 무시된다(공식 문서 확인).
- 세션 중에는 `Shift+Tab`으로 모드를 돌려 auto 선택, 시작 시에는 `claude --permission-mode auto`.

### 8-3 신뢰·금지 규칙을 평문으로 (`autoMode`)

```json
{
  "autoMode": {
    "environment": [
      "$defaults",
      "Source control: github.com/my-org and all repos under it",
      "Trusted cloud buckets: s3://my-build-artifacts",
      "Trusted internal domains: *.corp.example.com"
    ],
    "allow": [
      "$defaults",
      "Pushing to the staging deploy repo github.com/my-org/deploy-staging"
    ],
    "soft_deny": [
      "$defaults",
      "Deleting cloud resources"
    ],
    "hard_deny": [
      "$defaults",
      "Pushing to any production branch"
    ]
  }
}
```

- `environment`=믿는 저장소·버킷·도메인, `allow`=늘 허용, `soft_deny`=조건부 거부(사용자 의도로 풀림), `hard_deny`=절대 금지. **`"$defaults"`를 빼면 기본 규칙이 사라진다.** — **공식 문서와 일치**.
- 확인: `claude auto-mode defaults` / `config` / `critique`. 초안 생성: 세션 안 `/auto-mode-setup`(수락 시 `~/.claude/settings.json`에 기록).

### 8-4 비밀 파일 거부 규칙

```json
{
  "permissions": {
    "deny": [
      "Read(./.env)",
      "Read(./.env.*)",
      "Read(./secrets/**)",
      "Bash(git push *)"
    ]
  }
}
```

- 팀 전체면 `.claude/settings.json`, 내 모든 프로젝트면 `~/.claude/settings.json`. `Read(./secrets/**)`는 폴더 예시다.
- 막지 말고 묻게 하려면 `"ask": ["Bash(git push *)", "Bash(gh pr create *)"]`.
- `.claudeignore`는 효과 없음. Bash 규칙은 `git -C … push` 같은 변형을 놓치므로 **샌드박스를 함께 켠다**. — **공식 문서와 일치**.

### 8-5 샌드박스

```json
{
  "sandbox": {
    "enabled": true,
    "filesystem": {
      "allowWrite": ["/tmp/build"],
      "denyRead": ["~/.ssh"]
    },
    "network": {
      "allowedDomains": ["github.com", "*.npmjs.org"]
    }
  }
}
```

- 세션에서 `/sandbox`로 켜고 모드(자동 허용/일반 권한)를 고를 수 있다.
- 공식 문서의 정석 예시는 **홈 전체를 막고(`denyRead: ["~/"]`) 프로젝트만 여는(`allowRead: ["."]`)** 조합이다. 좁은 경로의 규칙이 넓은 규칙을 이긴다.
- 다른 키: `sandbox.autoAllowBashIfSandboxed`(샌드박스 안이면 Bash 자동 허용), `excludedCommands`, `network.deniedDomains`.
- **주의**: 샌드박스는 셸 명령만 감싼다. 파일 도구(Read/Edit)는 거부 규칙이, MCP·훅은 각자 담당한다.

### 8-6 훅 2종 — 파일 수정 시 lint, 종료 전 테스트

파일을 고칠 때마다 검사(`PostToolUse`, 공식 예시는 prettier 자동 정리):

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "f=$(jq -r '.tool_input.file_path') && npx prettier --write --ignore-unknown \"$f\""
          }
        ]
      }
    ]
  }
}
```

린트 실패를 클로드에게 돌려보내려면 명령만 이렇게 바꾼다(실패를 **2로 번역**):

```bash
f=$(jq -r '.tool_input.file_path'); npx eslint "$f" 1>&2 || exit 2
```

끝내기 전 테스트(`Stop`, 공식 예시는 에이전트가 직접 확인):

```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          {
            "type": "agent",
            "prompt": "Verify that all unit tests pass. Run the test suite and check the results. $ARGUMENTS",
            "timeout": 120
          }
        ]
      }
    ]
  }
}
```

- 실패하면 클로드가 멈추지 않고 계속 고친다. **연속 8회**까지만 턴을 늘린다(공식 문서).
- 단순하게 하려면 `"type": "command"`로 `npm test 1>&2 || exit 2` 형태를 써도 된다(예시).
- 지금 걸린 훅 보기: 세션 안 `/hooks`.

### 8-7 "클로드에게 이렇게 말하세요" — 그대로 붙여넣는 요청문 (노션 가이드 원문)

**① CLAUDE.md 다이어트**

```text
/doctor prompt-audit 돌리고, 결과 중에 코드만 보면 알 수 있는 내용이랑 IMPORTANT·NEVER 강조는 지워 줘. 코드로는 알 수 없는 사실(레거시 의존, 숨은 규칙)만 남기고 200줄 아래로 맞춰 줘. 지우기 전에 목록 먼저 보여 줘.
```

**② 자동 모드 환경 규칙**

```text
/auto-mode-setup 해 줘. 우리 회사 저장소는 github.com/○○ 아래 전부, 스테이징 배포 저장소 푸시는 허용, 프로덕션 브랜치 푸시와 클라우드 리소스 삭제는 금지야. $defaults 는 유지하고 ~/.claude/settings.json 의 autoMode 에 넣어 줘.
```

**③ 비밀 파일 거부 규칙**

```text
이 저장소에 .env 읽기 거부 규칙을 추가해 줘. .env, .env.* , secrets 폴더 전부 Read 거부로, .claude/settings.json 의 permissions.deny 에 넣고 기존 설정은 건드리지 마.
```

**④ 샌드박스**

```text
이 프로젝트에 샌드박스 켜 줘. 쓰기는 프로젝트 폴더랑 /tmp 만, ~/.ssh 와 ~/.aws 는 읽기 금지, 네트워크는 github.com 이랑 npm 레지스트리만 허용. .claude/settings.json 에 넣고, 켠 다음 npm test 가 그대로 도는지 확인해 줘.
```

**⑤ 훅 2종 + 실제로 막히는지 검증**

```text
이 저장소에 훅 두 개 만들어 줘. ① 파일을 Edit/Write 할 때마다 그 파일에 eslint 돌리기 ② 작업 끝내기 전에 npm test 돌리기. 둘 다 실패하면 에러를 stderr로 내고 종료 코드 2로 끝나게 해 줘. .claude/settings.json 의 hooks 에 넣고, 일부러 테스트 하나 깨뜨려서 실제로 막히는지 확인해 줘.
```

**⑥ 프로젝트(코디네이터)에 일 맡기기**

```text
이번 주 할 일은 ①로그인을 새 인증 API로 옮기기 ②결제 모듈 테스트 보강이야. 각각 스레드로 나눠 줘. 완료 기준은 기존 테스트 전부 통과 + 새 API만 호출하는 것. 스레드마다 실제 테스트 실행 결과를 붙여서 보고하게 해 줘.
```

### 8-8 오늘 바로 할 체크리스트 (노션 가이드)

- [ ] `/doctor prompt-audit`로 `CLAUDE.md` 다이어트(200줄 이하)
- [ ] `~/.claude/settings.json`에 `defaultMode: "auto"` + `autoMode` 신뢰·금지 규칙
- [ ] `.env`·비밀 폴더를 `permissions.deny`에
- [ ] `/sandbox` 켜기
- [ ] 훅: 수정 시 검사 + 종료 전 테스트, 실패는 **exit 2**
- [ ] 평소보다 훨씬 큰 일 하나를 맡기고, 어디서 사람이 필요했는지 본 뒤 그 부분을 하나씩 자동화

---

## 9. 자동 자막·영상 요약의 오류 정정표

영상은 한국어 나레이션 위에 **영어 자동 번역 자막**이 생성되는 구조다. 자막을 그대로 인용하면 아래처럼 틀린다. 왼쪽이 자막/요약, 오른쪽이 원문·공식 문서 기준 사실이다.

| 자막·영상의 표현 | 사실 |
|---|---|
| `clauderc.md` | **`CLAUDE.md`**. "Claude"를 "claud"로, "MD"를 "rc"로 잘못 인식한 것 |
| "Claude Code 5.2가 최근 출시되며" | **모델 Fable 5.2**가 그 주에 출시된 것. Claude Code의 버전 5.2가 아니다 |
| "lead 세션은 Haiku 3.5, 스레드는 Sonnet 3.5" | **코디네이터 Fable 5.2, 스레드 Opus 5.5**. 영상 한국어 챕터도 "페이블 5.2가 오퍼스 5.5를 관리" |
| "보통 테스트가 실패하면 exit code 2를 반환한다" | 대부분의 테스트 러너는 **1**. 훅 스크립트가 실패를 **2로 바꿔야** 클로드가 고치러 돌아간다 |
| "Cloud Code", "CloakCode" | **Claude Code**(자동 자막의 음성 오인식) |
| "ENV files" | **`.env` 파일** |
| "자동 모드가 승인 창을 대신한다" | 맞지만, **프로젝트 파일·테스트·의존성 설치 같은 안전한 명령**을 분류기가 통과시키는 것이고, 위험·파괴·환경 밖 행동은 막는다. 10%는 통과한다 |
| "거부 규칙은 자동 모드가 결정하기 전에 본다" | 맞다. 문서 표현으로 **deny 규칙이 걸리면 분류기는 그 호출을 보지도 못한다** |
| "샌드박스는 거부 규칙을 OS로 넘긴다" | 방향은 맞지만 정확히는 **OS가 파일·네트워크 경계를 강제**하고, 그 경계가 자식 프로세스까지 적용된다. 샌드박스 밖에서 도는 도구·MCP·훅은 별개다 |
| "클라우드 세션은 노트북을 덮어도 돈다" | 맞다. 다만 **푸시·메시지 전송은 되돌릴 수 없고**, 내 `~/.claude/settings.json`은 적용되지 않는다 |
| "세션 하나가 코디네이터가 되어 다른 세션에 일을 나눈다" | 맞다. 제품명은 **Claude Code 프로젝트(공개 베타)** 의 **코디네이터 + 스레드** 구조다 |

---

## 10. 출처·검증 범위·한계

### 10-1 1차 자료

- 영상: 「앤트로픽 개발자 리디아가 공개한 클로드 코드 최신 사용법 (상위 0.1%)」, AI학과 민둥이 | 요즘 AI 사용법, 2026-11-19, 8:19 — <https://www.youtube.com/watch?v=pFX8fQFZsfc>
- 고정 댓글(노션 링크·항목 6개) — <https://www.youtube.com/watch?v=pFX8fQFZsfc&lc=UgzAQR7WwtNo0i5RLGp4AaABAg>
- 노션 가이드(공개 열람) — <https://app.notion.com/p/41c25cf8ef0d81128a5eec0ecc401391>
- 원본 강연: Lydia Hallie, 「Rethinking Claude Code Best Practices」, AI Engineer CODE 2026, 2026-11-11 — <https://www.youtube.com/watch?v=vlfCjWuv4es> · 강연 페이지 <https://ai.engineer/code/2026/talks/lydia-hallie> · 대본 <https://ai.engineer/api/code/reading-download/transcripts/lydia-hallie.md>

### 10-2 공식 문서(2026-12-08 확인)

- `CLAUDE.md`·auto memory·`/doctor prompt-audit` — <https://code.claude.com/docs/en/memory>
- 베스트프랙티스(결정적/비결정적 지시 구분) — <https://code.claude.com/docs/en/best-practices>
- 권한 규칙(deny→ask→allow, `.claudeignore` 무효, Bash 규칙 한계) — <https://code.claude.com/docs/en/permissions>
- 권한 모드·자동 모드·분류기 기본 차단 목록 — <https://code.claude.com/docs/en/permission-modes>
- `autoMode` 설정(`$defaults`, soft/hard deny, `/auto-mode-setup`) — <https://code.claude.com/docs/en/auto-mode-config>
- 샌드박스(기본값, 범위 밖 도구, 경로 규칙) — <https://code.claude.com/docs/en/sandboxing>
- 훅 레퍼런스(exit code 0/2/그 외, Stop 8회 상한, `onFailure`) — <https://code.claude.com/docs/en/hooks>
- 클라우드 세션(격리·네트워크·시크릿·`--cloud`/`--teleport`) — <https://code.claude.com/docs/en/claude-code-on-the-web> · <https://code.claude.com/docs/en/cloud-environments>
- Claude Code 프로젝트(코디네이터·스레드·모델 분리) — <https://code.claude.com/docs/en/claude-projects>
- 모델 별칭(Opus 5.5·Sonnet 5.5·Haiku 5.5·Fable 5.2) — <https://code.claude.com/docs/en/model-config>
- 명령 목록(`/doctor` 별칭 `/checkup`, v2.1.283) — <https://code.claude.com/docs/en/commands>
- Anthropic 블로그, 「Auto mode is now the default in Claude Code…」(2026-08-07, 1,053명 실험 수치) — <https://claude.com/resources/articles/auto-mode-default-in-claude-code>
- Anthropic 블로그, 「Redesigning source control at Anthropic」(2026-10-13, 하루 2,500→3만 건) — <https://www.anthropic.com/research/redesigning-source-control>

### 10-3 한계와 주의

- **조회수·좋아요·댓글 수·노션 편집일은 시점 값**이다(2026-12-08 00:25 KST). 노션 페이지는 작성자가 언제든 수정하거나 비공개로 바꿀 수 있다. 이 글의 8장은 확인 시점 내용이고, 원문은 링크로 남겨 두었다.
- **영상은 요약본**이다. 8분 19초에 17분 31초 강연을 압축했으므로 생략·단순화가 있고, 영어 자동 자막에는 9장의 오류가 있다. 이 글은 **원본 대본과 공식 문서를 기준**으로 재구성했다. 대본 역시 기계 인식이라 고유명사 오류가 있으나(예: "Cloud Code"=Claude Code), 문장 맥락으로 확인 가능한 범위만 인용했다.
- **Anthropic 내부 관행**이다. 수십 세션·수 시간 실행·클라우드 스레드는 사내 사용량과 인프라를 전제한다. 개인 플랜에서는 토큰·사용량이 먼저 걸린다(영상 댓글의 최다 지적). 강연도 이 방식을 "고급 버전"으로 다루고, 먼저 워크플로에 맞는지 확인하라고 권한다.
- **수치는 회사 전체 지표**다. 하루 2,500→3만 건 머지는 모노레포 머지 수이고, 클로드 코드의 순효과로 분리되지 않았다.
- **14%·89% 실험은 벤더 자체 연구**다. 유료 테스터 1,053명, 통제 환경, 위험 명령 텍스트만 교체한 설계다. "자동 모드가 항상 89%를 막는다"는 뜻이 아니며, 같은 글도 "분류 시스템이므로 위험을 없애지는 못한다"고 밝힌다.
- **기능·명칭은 자주 바뀐다**. Projects는 공개 베타이고 플랜별로 순차 롤아웃 중이다. `/doctor prompt-audit`은 v2.1.283, Sonnet 5.5는 v2.1.284, Fable 5.2는 v2.1.321 이상이 필요하다. 적용 전 `claude update`로 버전을 맞추고 문서를 다시 확인해야 한다.
- **`CLAUDE.md` 다이어트는 삭제가 아니다**. 코드로 알 수 없는 맥락(레거시 의존·사내 규칙·특이한 빌드 명령)은 남긴다. 강연도 "프로젝트 문서를 다 지우라"고 하지 않았다.
- **샌드박스는 만능이 아니다**. 셸 명령과 자식 프로세스만 감싸고, 파일 도구·MCP·훅은 밖에서 돈다. Windows 네이티브는 지원하지 않는다. 완전 격리가 필요하면 컨테이너·VM·클라우드 세션까지 가야 한다.
- **검증 기준을 에이전트가 고치는 문제**는 강연에서 다루지 않았다. 6-4의 대응은 이 글의 제안이고, 팀 검증 절차로 확인된 방법이 아니다.
