---
image: "https://flylikeb.github.io/archive/assets/covers/2026-11-29-leehyoyoul-page-source-check-skill.webp"
title: "'page-source-check' 스킬 — AI로 만든 홈페이지 페이지 소스에 남은 개인정보·비밀키 점검"
archive_category: qa-release
date: 2026-11-29
summary: "AI로 만든 홈페이지 소스에 남은 개인정보·비밀키를 훑어주는 page-source-check 스킬."
tags: ["보안", "개인정보", "스킬", "배포 점검"]
---

# 'page-source-check' 스킬 — AI로 만든 홈페이지 페이지 소스에 남은 개인정보·비밀키 점검

- **작성자**: 이효율 (@leehyoyoul)
- **작성 시각**: 2026-11-29 20:57 (KST) · 오후 8:57 · 2026년 11월 29일
- **출처**: https://www.threads.com/@leehyoyoul/post/DgUxoU3k3u6
- **관련 링크**: https://github.com/joobz-web/page-source-check
- **첨부**: 2·3·4번 글에 스크린샷 이미지 각 1장

---

## 본문

AI로 홈페이지 만들었는데 정보 줄줄 새고 있었습니다.. - 3탄

1탄이 이렇게 반응이 터질 줄 몰랐네요.🥹 여러분, 홈페이지 상담 폼으로 고객 이름, 전화번호 받고 계시죠?

AI로 만든 홈페이지 500곳 코드를 뜯어봤는데 경악했습니다. 고객 DB 그대로 보이고, key값까지 보이는 곳도 있어서 이대로는 안되겠다 싶어서 보안 점검 스킬 공유합니다.

---

## 작성자 타래

### 타래 1 (2/6)

제일 소름 돋았던 거. 관리자 화면 아이디, 비밀번호가 화면 코드에 그대로 있고, 신청자 명단은 로그인 확인 없이 불러오게 짜여 있었어요. 페이지 소스 보기로 그냥 보이더라구요.ㄷㄷ

(스크린샷 첨부)

### 타래 2 (3/6)

이런 것도 있었어요. 페이지가 열릴 때마다 저장된 문의를 불러와 개발자 화면(F12)에 찍는 테스트 코드가 그대로 올라가 있었어요. AI가 연결 잘 되나 확인하려고 넣은 코드를 안 지운 거예요.

(스크린샷 첨부)

### 타래 3 (4/6)

왜 이렇게 되냐면요. Supabase DB로 만든 사이트는 DB 주소랑 키가 소스에 원래 보여요. 그래서 표마다 RLS(잠금)를 걸어야 하는데, 이걸 빼먹으면 주소랑 키만으로 명단이 통째로 열립니다. 러버블로 만든 사이트 1,645개 중 170개가 이 RLS가 부실했어요.

(스크린샷 첨부)

### 타래 4 (5/6)

Claude Code나 Codex로 홈페이지 만든 프로젝트 폴더 열고 이렇게 복붙하세요. "이 스킬 설치해줘 github.com/joobz-web/page-source-check" 그다음 "우리 홈페이지 점검해줘 {홈페이지 주소}" 주소만 넣으면 이런 걸 잡아줘요. 1. 관리자 비밀번호가 코드에 적혀 있는지 2. 로그인 없이 고객 명단을 불러오게 짜였는지 3. 고객 정보를 콘솔에 찍는 테스트 코드가 남았는지 4. AI·메일 키가 코드에 박혀 있는지 결과는 표로 나오고, "고쳐줘" 하면 고칠 수 있는 건 고쳐 줍니다.

### 타래 5 (6/6)

AI한테 관리자 화면 만들어 달라고 할 때 이 한 줄 꼭 넣으세요. "고객 정보는 관리자만 볼 수 있게 잠가줘" 로그인 화면만 만들고 이걸 빼먹으면 소용없어요‼️

---

## 저장소 요약

- **저장소**: [joobz-web/page-source-check](https://github.com/joobz-web/page-source-check) · MIT (Copyright (c) 2026 이효율) · 별 4개·포크 3개 (2026-11-30 확인) · 2026-11-24 공개, 마지막 푸시 2026-11-29 20:18 (KST)
- **구성**: 스킬 본문 `skills/page-source-check/SKILL.md`, 점검 스크립트 `scripts/scan.py`(파이썬 3 표준 라이브러리만 사용, 710줄), 수정 가이드 `references/fixes.md`, 계정에서 직접 할 일 `references/account-checklist.md`, 수집·이용 동의 문구 `동의문구-템플릿.md`. 코드는 Readme·스킬·스크립트·참고 문서까지 전부 한국어로 쓰여 있다.
- **사용법**: `python3 skills/page-source-check/scripts/scan.py <주소|폴더>`로 직접 돌리거나, Claude Code는 `~/.claude/skills/`, Codex는 `~/.codex/skills/`(또는 프로젝트 `.agents/skills/`)에 폴더를 두고 "이 웹사이트 점검해줘 https://..." 형태로 요청한다. 주소를 주면 그 사이트를, 주소 없이 "우리 홈페이지"라고 하면 `netlify.toml`·`vercel.json`·`package.json`·README에서 주소를 찾아 시작하고, 폴더를 주면 빌드 결과물(`dist`·`build`·`out`·`public` 순)을 본다. 단일 페이지 앱과 러버블·볼트·v0 사이트는 내용이 JS에 있어 같은 사이트의 JS·CSS까지 모은다(페이지 20개, 파일 40개, 요청 타임아웃 15초).
- **점검 범위**: HTML·CSS·JS 주석 속 작업 메모와 코드에 직접 들어간 개인정보(휴대폰·주민번호 형식·개인 메일), 내부 경로·스테이징 주소, 공개된 소스맵과 그 안의 원본 코드. 비밀키는 OpenAI·Anthropic·Stripe·AWS·GitHub·Slack·메일 발송(SendGrid·Resend·Brevo·Mailgun) 키 형식과 Supabase 키의 역할(JWT를 풀어 공개용 `anon`과 관리자용 `service_role` 구분, `sb_secret_`)을 본다. 그 밖에 HTTPS·혼합 콘텐츠, 보안 헤더(HSTS·CSP·X-Content-Type-Options·Referrer-Policy·클릭재킹 방지·쿠키 `Secure`/`HttpOnly`/`SameSite`), 취약 버전 라이브러리(jQuery<3.5, Bootstrap<3.4.1, AngularJS 1.x, Lodash<4.17.21), 연락처 폼의 수집·이용 동의 고지(개인정보보호법 제15조)와 처리방침 링크(제30조), `console` 출력에 담긴 입력값과 오류 수집·세션 녹화 도구(Sentry·LogRocket·Hotjar·Clarity 등), 브라우저에서 AI API 직접 호출, `VITE_`·`NEXT_PUBLIC_` 같은 공개용 변수에 든 비밀값, robots.txt에 적힌 관리자 경로, CORS 전체 허용, 오류 화면의 서버 경로 노출을 본다.
- **관리자·명단 점검**: 관리자 로그인 아이디·비밀번호가 화면 코드에 글자로 박혔는지(압축된 코드 포함), 비밀번호 확인을 브라우저에서 하는지, 신청·문의 명단을 공개 키로 불러와 화면에 찍는지(`.from('문의').select()` 뒤 `console.log`, 폼 관련 표 이름 패턴)를 찾는다.
- **`--own`(자기 소유 사이트 한정)**: 숨은 파일(`.env`·`.git`·DB 백업) 노출, `/admin`·`/test` 같은 잊은 주소, API 문서·디버그 화면, 디렉터리 목록, 공개 키로 Supabase 표 조회(RLS), Supabase·Firebase Storage 목록, Firebase Realtime Database를 본다.
- **프로젝트 폴더 점검**: `.env`의 깃 추적·커밋 이력·`.gitignore`, 마이그레이션의 RLS 없는 표·`using (true)` 정책·`grant ... on all tables ... to anon`·공개 버킷, Firebase 규칙 `if true`, Stripe 웹훅 서명 검증 누락, 화면에서 보낸 금액을 그대로 믿는 결제, AI·문자·메일 호출의 사용량 제한, 서버 함수가 요청 본문을 통째로 로그에 남기는지를 본다.
- **출력**: 심각도(높음/중간/확인/낮음)별 표로 위치(파일:줄)·가린 증거·영향을 적고, 조치 주체를 "에이전트가 코드 수정"과 "사용자가 관리 화면에서 조치(키 교체·RLS·Firebase 규칙)"로 나눈다. 비밀키가 나오면 맨 위에 새 키 발급 → 사이트에 넣기 → 확인 → 옛 키 삭제 순서를 적고, 번호 뒷자리·키는 가리고 사람 이름은 성만 쓴다.
- **수정("고쳐줘")**: 원본을 `원본-백업/`에 복사한 뒤 원본 코드를 고치고, 빌드 결과물을 다시 점검해 0건인지와 화면이 그대로인지 확인한다. 배포는 하지 않는다. 스킬이 고치는 것은 메모·테스트 데이터 삭제, 소스맵 끄기, 보안 헤더 설정 파일, 폼 동의 문구와 처리방침 초안, 라이브러리 버전, `console` 출력 삭제, `.gitignore`에 키 파일 추가 등이고, 키 재발급·RLS 켜기·호스팅 설정처럼 관리 화면에서만 되는 일은 `references/account-checklist.md`·`fixes.md` D절 순서대로 안내만 한다.
- **한계**: 로그인 이후 화면, 다른 사용자 데이터 접근(IDOR) 같은 실제 권한 우회, Supabase·Firebase 외 백엔드, 서버 코드와 결제 로직은 범위 밖이다. DB는 읽기만 시험하고 쓰기·반복 호출은 하지 않는다. 폴더 점검의 "(확인 필요)" 항목은 코드 패턴으로 짐작한 결과라 직접 열어 확인해야 하며, 침투 테스트와 법률 검토를 대체하지 않는다고 명시한다.
- **사용 원칙**: 남의 사이트는 공개 응답만 수집하고 `--own`·수정 기능은 소유했거나 점검 권한을 받은 사이트에만 쓴다. 남의 사이트에서 찾은 문제는 그 회사에 알리라고 안내하는 데서 멈춘다.
- **참고한 공개 프로젝트**: raroque/vibe-security-skill, benavlabs/vibe-check, globalmpc/vibe-preflight, Perufitlife/supabase-security-skill의 점검 항목을 참고하고 코드는 새로 작성했다고 밝힌다.
- **본문 수치의 출처**: "AI로 만든 홈페이지 500곳", "러버블 사이트 1,645개 중 170개"는 작성자가 글에서 밝힌 수치이며 저장소 문서에는 별도 근거가 없다.
