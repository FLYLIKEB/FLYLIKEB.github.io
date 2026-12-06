---
image: "https://flylikeb.github.io/archive/assets/covers/2026-12-03-aibrary_ai-mobile-agent-testers.webp"
title: "「앱 출시 전 AI 20명이 폰 20대로 테스트」 — 무료 오픈소스 mobile-agent-testers (Claude Code 에이전트 · MIT)"
archive_category: qa-release
date: 2026-12-03
summary: "앱 출시 전 AI 페르소나 20명이 폰 20대로 테스트하는 무료 오픈소스 mobile-agent-testers."
tags: ["테스트", "모바일", "에이전트", "오픈소스"]
---

# 「앱 출시 전 AI 20명이 폰 20대로 테스트」 — 무료 오픈소스 mobile-agent-testers (Claude Code 에이전트 · MIT)

- **작성자**: 아이브러리 (@aibrary_ai) — 소개 "AI 구독 국내 최저가" · 팔로워 3,727명 (확인 시점)
- **작성 시각**: 2026-12-03 15:47 (KST) · 스레드 2개 글(본문 + 저장소 링크 답글), 이미지 5장
- **출처**: https://www.threads.com/@aibrary_ai/post/DgehU2fEzqf — 공유 링크 `https://www.threads.com/share/BAWNC2CO0d`가 이 글로 리다이렉트된다
- **원문 저장소**: https://github.com/pierridotite/mobile-agent-testers — Pierre Raffalli · MIT · 저장소 생성 2026-11-16 · 최신 릴리스 v0.2.0 (2026-11-25)
- **공식 데모/대시보드**: https://pierridotite.github.io/mobile-agent-testers/ (LocalSend 화면 지도 정적 데모)
- **반응**: 조회 9.7천 · 마음 55 · 답글 4 · 리포스트 21 · 공유 70 (2026-12-03 20:45 KST 확인). 링크 답글: 마음 3 · 리포스트 2 · 공유 7
- **확인 시각**: 2026-12-03 20:41~21:10 (KST). 게시물·이미지 5장·답글을 브라우저로 열어 확인하고, 저장소를 클론(main `9cefc10`, 2026-12-03 07:03 UTC)해 `README.md`·`docs/examples.md`·`docs/faq.md`·`docs/configuration.md`·`docs/compare.md`·`PRIVACY.md`·`CHANGELOG.md`·`personas.json`을 직접 읽었다. 스타·포크·이슈·릴리스는 GitHub API, 안드로이드 테스트 요건은 Google Play 고객센터 공식 문서로 대조했다. **워크플로를 실제로 돌려 결과를 본 것은 아니다.**

---

## 본문 (원문)

> 앱 출시 전에 AI 20명이 폰 20대로 직접 테스트해 주는 오픈소스가 나왔습니다.
>
> 테스트 코드를 따로 짤 필요 없이, 에이전트한테 주소만 넘기면 iOS·안드로이드 20대를 동시에 돌려서 버그랑 화면 깨짐을 스크린샷으로 뽑아줍니다.
>
> 실제 오픈소스 앱에 돌려보니 69분 만에 버그 46개를 잡아냈고, 스웨덴어·최대 글자 크기에서만 문자 전송이 막히는 오류까지 찾아냈네요.
>
> 무료 · ★3.3K
>
> (1/2)

두 번째 글(2/2)은 본문 없이 저장소 링크 카드 하나다: `github.com/pierridotite/mobile-agent-testers` — "20 AI testers on 20 different phones, in parallel, on GitHub's free runners …".

## 카드 이미지 5장

| 장 | 제목 | 담긴 내용 |
| --- | --- | --- |
| 01/05 | AI 20명이 내 앱을 폰 20대로 직접 테스트함 | GITHUB · ★ 3.3K, 아이보리 톤의 폰 20대 부감, 하단 `pierridotite/mobile-agent-testers` |
| 02/05 | 테스트 코드 없이 AI 20명이 동시 실행 | 보라색 화면의 폰 부감 · 칩 "iPhone SE · 스웨덴어", "Pixel 7 · 글씨 200%", "iPad · 독일어" |
| 03/05 | 실제 앱에서 69분 만에 버그 46개 | 46개 발견한 버그 / 69분 20대 동시 테스트 / 14개 함께 점검한 언어 · 치명 "스웨덴어·큰 글씨에서 문자 전송 불가", 높음 "화면 밖으로 잘린 버튼", 보통 "태블릿 레이아웃 깨짐" |
| 04/05 | 잡은 버그는 클릭 한 번으로 재검사 | SCREEN MAP "화면 지도 & 터치 히트맵, 20대가 누른 모든 화면을 한눈에" · REPLAY "버그 경로 자동 재실행, 수정 후 AI 없이 바로 판정" (`01 앱 열기 → 02 로그인 → 03 문자 전송`, `bug → fixed`) |
| 05/05 | AI 에이전트한테 주소만 남기면 끝 | AGENT · PROMPT 입력창에 "이 주소로 내 앱 테스트 돌려줘" + `github.com/pierridotite/mobile-agent-testers` · 칩 "Claude Code 플러그인 / iOS · Android / 무료 오픈소스" |

## 저장소가 실제로 하는 일

에뮬레이터·시뮬레이터 위에 **Claude Code 에이전트를 페르소나당 하나씩** 올려, 앱을 처음 쓰는 사람처럼 헤매게 하고 그 자리에서 버그 리포트를 쓰게 한다. 테스트 스크립트가 아니라 **탐색**이 입력이다.

- **한 사람 = 한 폰**: `personas.json`의 페르소나가 기기(모델·OS 버전), 언어, 글자 크기, 다크 모드, 대비·모션, 위치, 그리고 "무엇을 해보려는 사람인지" 목표까지 정한다.
- **준비된 페르소나 24명**: 모바일 20명(안드로이드 10 · iOS 10, 14개 언어, RTL 아랍어, 태블릿 4대, 글자 크기 최소~최대, 고대비·모션 감소, 색약 필터, 불안정 네트워크) + 웹 4명(iPhone SE·Pixel 7·iPhone 15 Pro Max·Galaxy S24 프로필). 한국어 페르소나는 **minjun** — iPad Pro 13인치(M4)·iOS 18·작은 글씨·다크 모드·한국어, 목표는 "큰 화면에서 낭비된 공간이나 늘어난 레이아웃 보고하기".
- **에이전트가 쓰는 도구 3개**: 화면 보기(탭 좌표 포함), 제스처, 타이핑. 화면마다 접근성 검사(이름 없는 컨트롤, 안드로이드 48dp·iOS 44pt 미만 터치 영역)를 붙여 준다.
- **실행 위치**: GitHub Actions. 안드로이드는 Linux 러너의 에뮬레이터, iOS는 macOS 러너의 시뮬레이터. 공개 저장소면 러너는 무료, 비용은 모델 사용료뿐이다(공개: 에이전트당 $0.15~0.55, 20대 약 $5).
- **여섯 가지 용도(한 실행에 하나)**: ① 신규 사용자처럼 탐색(기본) ② 기능 하나를 끝까지 ③ 버그 리포트 재현(yes/no/unclear) ④ 개선 리포트 ⑤ 두 버전 비교 ⑥ 폰 브라우저로 웹사이트 테스트.
- **결과물**: 스크린샷 번호가 붙은 리포트 → 로컬에서 복호화 → `SUMMARY.md`. `SUMMARY_GROUPING=1`이면 Claude가 같은 버그를 묶어 "몇 명이 각각 무엇을 냈는지"까지 정리한다. 화면 지도 대시보드, GitHub 이슈 초안 생성, Maestro 플로 변환(Android, 실험적)까지 붙는다.
- **모델**: 기본 Sonnet. `model=haiku` 또는 Anthropic 호환 API(OpenRouter·DeepSeek·Kimi·GLM·MiniMax·Qwen)로 바꿀 수 있고, 판정 품질은 모델의 스크린샷 독해력에 달린다.
- **언어**: README를 포함한 문서가 11개 언어로 번역돼 있고 **한국어판(`i18n/ko/README.md`)이 있다.**

## 실제 실행 기록 (저자가 공개한 것)

| 앱 | 폰 | 찾은 것 | 시간 · 모델 사용료 |
| --- | --- | --- | --- |
| LocalSend (Flutter, 10만 스타) | 20대: 안드로이드 10 · iOS 10, 14개 언어 | 리포트 103건 → **손으로 묶어 46개 고유 버그**(치명 1, 중대 15). 46개 중 29개는 폰 1대만 발견. 34개는 글자 크기·접근성과 무관(끊긴 흐름, 조용한 실패, 빠진 번역, 태블릿 레이아웃) | 69분, $4.62 |
| AnkiDroid (Kotlin, 1.2만 스타, 릴리스 APK) | 안드로이드 10대 | 리포트 83건 → 43개 이슈(2건은 낡은 에뮬레이터 WebView 탓). 200% 글씨에서 Again/Hard/Good/Easy 버튼 반쪽 절단, 포르투갈어·스페인어·일본어 기기에서 "Get started"만 영어 | 10분 이내, $4.69 |
| Flutter 공식 애니메이션 예제 | 2대(Pixel 7 · iPhone SE 프랑스어) | 두 에이전트가 각자 같은 오타 "Streamling your courses" 보고, 안드로이드는 다크 모드 무시까지 | 19분, $0.47 |
| 데모 앱(일부러 심은 버그 11개) | 4대 | 11개 중 9개 + 심지 않은 실제 문제(안드로이드 내비게이션 바에 가린 버튼, 재실행 후 데이터 소실) | 약 21분, $0.87 |

대표 사례(치명): iPhone SE · 스웨덴어 · iOS 최대 글자 크기에서 메시지 대화상자가 149px 넘쳐 텍스트 입력칸과 Confirm이 화면 밖으로 나가 **문자 전송 자체가 불가능**했다. Pixel 7 200% 글씨에서는 Send 버튼 6개가 전부 라벨째 잘렸고, iPad Air 독일어 큰 글씨에서는 "Hinzufügen"이 카드 밖으로 114px 넘쳤다.

## 원문 주장 대조

| 원문 주장 | 확인 결과 | 근거 |
| --- | --- | --- |
| "AI 20명이 폰 20대" | **부분 사실** | 20대는 실물 폰이 아니라 **iOS 시뮬레이터 10 + 안드로이드 에뮬레이터 10**이다. 저장소도 "iOS Simulators and Android emulators"라고 명시한다 |
| "테스트 코드를 따로 짤 필요 없이" | **사실** | 스크립트 대신 페르소나를 고른다. 다만 저자들은 회귀 테스트용 Maestro·Appium은 그대로 두라고 말한다(에이전트는 매번 같은 길을 가지 않는다) |
| "에이전트한테 주소만 넘기면" | **대체로 사실, 전제 있음** | Claude Code 플러그인 경로에서는 URL만 주면 된다(5번째 카드의 문구). 다만 `gh` CLI와 **Claude 구독 또는 API 키**, `setup.sh`(키 쌍·시크릿·토큰 설정)가 먼저 필요하다. Free 플랜만으로는 Claude Code 경로 자체가 열리지 않는다 |
| "iOS·안드로이드 20대를 동시에" | **부분 사실** | 20개 작업이 한꺼번에 뜨지만, 무료 플랜은 macOS 작업을 **5개씩**만 돌린다. LocalSend가 69분 걸린 이유도 빌드 대기와 이 5개 제한이다(에이전트 자체는 1~18분) |
| "69분 만에 버그 46개" | **프로젝트 자체 집계로 사실** | 103건의 리포트를 **저자가 손으로 묶어** 46개로 정리한 수치다. 자동 중복 제거 결과가 아니고, 독립 검증도 아니다. 46개 중 29개는 1대만 보고, 치명 1건·중대 15건 |
| "스웨덴어·최대 글자 크기에서 문자 전송이 막히는 오류" | **사실** | iPhone SE · sv-SE · accessibility-extra-extra-extra-large에서 대화상자가 149px 오버플로, 입력칸·Confirm이 화면 밖. `docs/examples.md`에 스크린샷과 함께 실려 있다 |
| "무료" | **부분 사실** | 코드는 MIT, 공개 저장소의 GitHub 러너는 무료. **모델 사용료는 따로**다(20대 $4.62, 데모 4대 $0.87). Claude 구독이면 요금 대신 플랜 사용량에서 차감 |
| "★3.3K" | **사실(확인 시점)** | GitHub API 3,337 스타·포크 355·열린 이슈 9 (2026-12-03 20:47 KST). 게시물 작성 시점 값도 3.3K로 표기 |
| "Claude Code 플러그인" | **사실** | `/plugin marketplace add pierridotite/mobile-agent-testers` → `/plugin install mobile-agent-testers@mobile-agent-testers`. 다른 Anthropic 호환 모델도 지원 |

## 설치와 실행

**① 템플릿으로 저장소 만들기 (권장 경로)**

```bash
gh repo create my-testers --public --template pierridotite/mobile-agent-testers --clone
cd my-testers && ./setup.sh           # 키 쌍 + 시크릿 + Claude 토큰 (Windows: .\setup.ps1)
gh workflow run agent-testers.yml     # 데모: 안드로이드 2 + iOS 2, 약 20분
bash scripts/collect.sh <run id>      # 리포트 복호화 → runs/<id>/SUMMARY.md
```

**② 내 앱에 돌리기**

```bash
gh workflow run agent-testers.yml -f source_repo=you/app -f app_id=com.you.app \
  -f android_personas=anna,malik -f ios_personas=clara,jonas
# 20대 전부: -f android_personas=all -f ios_personas=all
```

**전제**: Claude Code는 Pro·Max·Ultra·Team·Enterprise 또는 Console 계정이 있어야 하고, **free claude.ai 플랜에는 포함되지 않는다**(Anthropic 문서).

**프레임워크 자동 감지**: Flutter · React Native/Expo · 네이티브 Kotlin/Java · Swift/Objective-C · Kotlin Multiplatform · Capacitor/Ionic · NativeScript(베타) · .NET MAUI(베타). 그 밖에는 `android_build`/`ios_build`에 빌드 명령과 산출물 경로를 직접 준다.

## 한계와 주의

1. **실기기가 아니다.** 에뮬레이터·시뮬레이터라 제조사 스킨, 실제 성능, 카메라·생체인식 같은 하드웨어 의존 문제는 잡지 못한다.
2. **오탐이 있다.** LocalSend에서 20명 중 3명이 시뮬레이터의 영어 키보드 시트를 앱 화면으로 오인해 보고했다. 모든 발견에 번호 붙은 스크린샷이 있으니 이슈로 올리기 전에 확인해야 한다.
3. **매번 결과가 다르다.** 같은 종류의 버그를 기대할 수는 있어도 같은 목록은 아니다. 그래서 회귀 테스트(Maestro·Appium·Detox)를 대체하지 않는다.
4. **시간·비용 한도.** 무료 플랜은 동시 20작업( macOS 5 ), 5시간 사용 한도가 있는 플랜에서는 20대가 그 한도를 약 15분에 쓸 수 있어 6~10대씩 나눠 돌리라고 권한다.
5. **비공개 앱은 비용 구조가 다르다.** 비공개 저장소의 Actions 분은 유료이고 macOS 분은 10배로 계산된다. 또는 미리 빌드한 APK/.app을 지정한다.
6. **공개 저장소의 로그는 공개다.** 그래서 리포트·스크린샷·영상은 러너를 떠나기 전에 사용자 공개키로 암호화되고, 개인키는 사용자 로컬에만 있다. 테스트 계정을 쓰고 실제 계정·실데이터는 넣지 말 것. `setup.sh`가 시크릿을 설정하고 푸시하는 점도 알고 쓸 것.
7. **초기 프로젝트다.** v0.1.0이 2026-11-19, v0.2.0이 11-25. 문서와 실사용 기록은 촘촘하지만 버전이 아직 낮다.

## 활용 메모

**① 구글 플레이 "12명 테스터" 요건을 대신하지 못한다.** 답글에서 바로 나온 질문(`bororobae`: "이거 안드로이드 출시전 테스트 12명이 해줘야하는 그거 대신할 수 있는거예요?", `armyroadkr`: "저도 이게 궁금")에 대한 답은 **아니오**다. Google Play 고객센터 문서는 2023-11-13 이후 생성된 개인 개발자 계정에 대해 "참여를 선택한 최소 12명의 테스터가 **14일 연속** 비공개 테스트에 참여"를 프로덕션 액세스 신청 조건으로 규정한다. 여기서 세는 것은 구글 계정으로 테스트에 참여를 선택한 사람이고, 에뮬레이터에서 도는 AI 에이전트는 테스터로 집계되지 않는다(문서 문언에 근거한 해석이며, 도구로 실측한 것은 아니다). 즉 이 도구는 **12명 테스트를 시작하기 전에 품질을 끌어올리는 단계**에 쓴다.

**② 안드로이드에는 Play Console의 사전 출시 보고서가 이미 있다.** 같은 문서가 **사전 출시 보고서**(pre-launch report)를 안내한다. 업로드한 앱을 Google 기기에서 돌려 안정성(크래시·ANR)·성능·접근성(콘텐츠 라벨, 터치 대상 크기, 저대비)·언어별 스크린샷을 기기 단위로 보여 준다. 다만 "일본어 기기에서 Get started만 영어", "최대 글자 크기에서 대화상자를 못 씀" 같은 **의미 판단**은 하지 않는다 — 이 도구가 메우는 빈칸이 정확히 그 층이다.

**③ 지우의 개인 프로젝트에 맞는 지점.** Flutter·React Native·네이티브면 자동 감지로 바로 돌아간다. 한국어 사용자 화면은 **minjun**(iPad Pro 13인치·한국어·작은 글씨·다크) 페르소나로 태블릿 레이아웃을, `grace`(Pixel 7 200% 글씨)로 큰 글씨 잘림을 먼저 볼 만하다. 개인 앱은 대개 사용자가 1명이라 사람 베타테스트로는 절대 도달하지 못하는 조합(스웨덴어+최대 글씨 같은)을 대신 훑어 주는 것이 이 도구의 값이다.

**④ 비용은 "코드 무료, 모델 유료"로 기억할 것.** 20대 한 판이 약 $5(한화 7천 원 안팎), 데모 4대가 $0.87. Claude 구독이 있으면 요금 대신 플랜 사용량이 줄어든다. 싸게 돌리려면 `model=haiku`.

**⑤ 결과를 그대로 믿지 말고 스크린샷으로 확인할 것.** 오탐 3/20 사례가 저장소 스스로 공개돼 있다. 발견 → 스크린샷 확인 → 이슈 초안(`scripts/draft_issues.py`) 순서가 안전하다.
