---
image: "https://flylikeb.github.io/archive/assets/covers/2026-10-26-addyosmani-claude-code-code-review.webp"
title: "Claude Code 팀의 코드 리뷰 — 6개 층의 검증, 그리고 '읽었는가' 대신 '무엇이 잘못될 수 있는가'"
archive_category: review-security
date: 2026-10-26
summary: "Claude Code 팀이 코드 리뷰를 6개 층으로 검증하는 방식 — '읽었는가' 대신 '무엇이 잘못될 수 있는가'를 묻는 리뷰 설계."
tags: ["코드 리뷰", "가드레일", "Claude Code", "프롬프트"]
---

# Claude Code 팀의 코드 리뷰 — 6개 층의 검증, 그리고 '읽었는가' 대신 '무엇이 잘못될 수 있는가'

- **작성자**: Addy Osmani (@addyosmani) · Claude Code @ Anthropic
- **작성 시각**: 2026-10-26 15:27 (KST) · 오후 3:27 · 2026년 10월 26일
- **출처**: https://x.com/addyosmani/status/2114604912520921136
- **원문**: X 아티클 https://x.com/i/article/2114435487905808384 · Claude 블로그 https://claude.dev/blog/solving-code-review-at-anthropic/
- **첨부**: 본문 다이어그램 6장(FIG A~F)과 커버 이미지 1장 — 본문 해당 위치에 캡션만 남김
- **반응**: 좋아요 1만 4,373 · 리포스트 1,690 · 인용 493 · 북마크 3만 6,182 · 조회 283만 (2026-11-30 확인)

---

## 본문

We previously mentioned that Claude writes about 90 percent of the code for Claude Code. So how do we do code review at this scale? Who reads code anyway? What happens if code goes wrong?

This post describes our team's code review process at Claude Code and how we have improved it. Between June and September, we saw more than double the number of pull requests that were merged to the codebase for Claude Code, while the share of pull requests that had to be reverted fell by more than 40 percent.

We didn't stop doing code review. Instead, we've automated the majority of reading and tuned it to optimize for human time and effort. We've also made significant investments into improving the speed and ease of reverting mistakes.

### Rethinking the goal of code review

With agents writing code, the volume of changes increases rapidly. In our monorepo, we went from approximately 2,500 changes merging each day in May to over [30,000](https://www.anthropic.com/engineering/redesigning-source-control) in September of this year.

While Claude Code is not in our monorepo, it has a lot of pressure on it as well. When you're moving fast like that, it becomes increasingly hard, if not impossible, to do code review manually, line by line.

Code review serves two purposes:

1. Detect and correct bugs before they ship
2. Develop a shared understanding of the codebase

While this article focuses primarily on the first goal, we'll discuss the second goal toward the end of the post.

We view "did someone read the code?" as an imprecise measure of "what could go wrong with this change, and what check - automated or human - is the right one to catch it?"

This question also changed the timing of code review. Traditionally, code review was a check performed after the fact, when the code was written, the PR was filed, and someone waited for someone else to take a look. Instead, we've integrated code review into the workflow. It's more like a spellcheck that you continuously do while writing.

The majority of changes have already been reviewed and corrected by Claude, at least once, before a human is asked to take a look. In this way, we catch most of the routine bugs and reserve human attention for more high-level considerations.

### Human time and attention

We want to reserve human time and attention for things only humans can handle, while making sure we have enough automation to cover the rest. Even at our current pace, there is still an incredible amount of work for humans to do, and our team is encountering new and novel challenges almost every day.

For this reason, human time is a dual-sided cost. Not only do we count the time people spend doing code review, but also the time that they spend fixing bugs that are introduced by bad code. If we reduce the first without reducing the second, we're not really saving human time.

So, our goal is that the majority of pull requests in our Claude Code repos (the CLI, the desktop and web apps, and the mobile apps) should merge with a maximum of one person in the loop (who could be the author) without an increase in reverts or incidents.

We track our human time in terms of median human approvals per PR (along with the 95th percentile), the number of human comments, and how long a PR waits on a person. We use the revert and incident rates as a guardrail: if these metrics increase, we haven't reduced human time, just relocated it.

### What's the journey of a change?

A typical change, whether it's from an engineer's laptop or a Claude session in Slack, goes through multiple layers of review.

> [FIG A: The life of a change — 다이어그램 첨부]

Above is the typical Claude Code change, from the author's environment to production. Most of this process is automated, with human attention focused on the risky part.

We have six layers of checks with a rollback mechanism to handle any issues that get through.

> [FIG B: Layers, not one gate — 다이어그램 첨부]

Each layer catches some bugs while missing others. Few bugs get through all of the layers, and if some do, we have a rollback mechanism in place.

1.Pre-PR verification:

Most of our review is done before we create a PR. We ask Claude to do something runnable, such as running tests, the build, or comparing a screenshot to the design. Instead of saying the task is done, we ask it to show us the result. Then, a subagent reviews the diff with fresh context. Both these strategies are part of our [guide to best practices](https://code.claude.com/docs/en/best-practices).

Before opening a PR, many of us also run a handful of internal skills -- bug hunting, diff reduction, end-to-end validation, and checking our UI changes against our design guidelines.

According to Boris Cherny, who created Claude Code, equipping Claude with a [verification process](https://x.com/bcherny/status/2007179861115511237) is probably the biggest key to higher quality outcomes.

He estimates that a verification process improves the quality of Claude's output by a factor of two to three.

The verification process for any given domain can be very different:

Sometimes it's as simple as running a bash command. Sometimes it's running a test suite. Sometimes it's testing the app in a browser or phone simulator.

If the automated reviewer is consistently flagging the same issue, we fix it at the source -- via the skill itself, a lint rule, or updating documentation files like:

CLAUDE.md -- The project description file that you can use to give Claude context about the project (technology stack, conventions, goals, non-goals). Claude Code pulls this file in for every single review, so we keep it brief for large codebases and reference the rest of the documentation here. When code breaks a convention in this file, or an update makes something in it out of date, the reviewer flags it.

REVIEW.md -- The file where code owners tell the reviewer what matters in their part of the code. We separately verify whether the reviewer is actually following these guidelines. Good ones are brief and focus on:

Defining project failure (the docs should not lie; the config should not misroute) Limiting nitpicking Defining ignored paths Requiring file + line reference, not guessing filenames Requiring top-level summary including count and clear statement of "no issues"

2. AI review on every pull request

Every PR receives a Claude review before a human review.

The diff is analyzed against the entire codebase and the intent of the PR as stated by the PR author. It checks that: the change actually addresses the issue the change fits into the larger system the change does not break other parts of the codebase

When reviewing a bug fix, the bot tries to find the root cause.

Our public product, [Code Review for Claude Code](https://code.claude.com/docs/en/code-review), is now available to all Team and Enterprise customers. There is a lighter version for local use as well -- /code-review.

Since we released the research preview, the share of our internal PRs getting substantive review comments has gone from 16% to 54%. Code Review detects issues on the majority of PRs with more than 1,000 lines and returns clean results on most smaller PRs. Repos can be configured by admins to use Quick, Standard, or Deep modes. Deep is useful in cases where the cost of missing a single bug is higher than the time spent reviewing code.

Findings are vetted by multiple other agents before human review:

Multiple agents run in parallel to hunt for bugs

A separate vote decides if a finding is valid or a false positive, only confirming the findings that have enough votes

Findings that are only style/diagnostics/cleanup related are filtered out (we A/B tested these filters on our own PRs before rolling them out)

The remaining findings are presented as inline comments, ordered by severity level and marked as:

Important Nit Pre-existing (so we don't unfairly penalize the author for bugs that were not introduced by the PR)

All findings must be addressed -- fixed or the thread is resolved with a reason. In many cases, an agent will fix the problem overnight so the author returns to a PR that's already been through another review pass.

3. Security review that can block

We also run an automated security review. No PR can be merged while there is still an open finding (either from the code review or the security review). The author can either fix the issue or close the thread with a short reason (how we deal with a false positive).

A finding will be auto-closed if a subsequent commit addresses the problem. You can set up the same thing with the open-source security review GitHub Action, or the /security-review command. See automated security reviews in Claude Code for a guide on how to set this up.

4. Automated checks that block

Standard checks: lint, type checks, tests on all platforms, build. (We wrote about how we scaled CI here.) A typical CLI PR can have dozens of checks run before anyone looks at it. The PR template has questions about how the change was tested and how to revert it. Claude can answer those for you, but the author is responsible for reviewing them.

5. Human approval, scaled by risk

Some changes are more risky than others (e.g. a docs fix vs. an auto-updater change), so they require different levels of review.

> [FIG C — 다이어그램 첨부]

The tier is determined by the change, not the author. A classifier determines the risk level based on the change. Another classifier determines if a particular change actually requires another approval, even if the tier does not say it does. Some paths always require another approval -- anything marked as sensitive by owners, and any CI workflow file.

Only authors on the repo's trusted list receive relaxed review requirements, and that's generally the team that owns the repo. All others require a second person to approve. Agent approvals don't count as human approvals. Automated review can clear a low-risk change, but it can't stand in for a human when one is required.

The author of the change is responsible for it, so if an agent authors a PR the operator of the agent is always counted as one of the required reviewers. A PR approval is only good for one commit. If a new commit lands that can't be trusted (e.g. an agent pushed something, or someone resolved a merge by hand), the PR must be reapproved.

6. Merge queue, feature flags and staged rollouts

The merge queue ensures that all the checks run on main with the change applied. This prevents merging two successful PRs into a broken main. Typically, new features are rolled out behind a feature flag, with Anthropic employees getting access first. Because we use the product extensively, we often notice regressions before our users do.

When we roll out publicly, changes go to the latest channel first, and the stable channel trails behind.

7. Fast feedback and rollback

Some bad merges will inevitably make it through. This is our last line of defense, focused on identifying these as quickly as possible. Changes behind feature flags can be disabled without deploying.

Claude Code runs a weekly on-call rotation and any incident reviews involve looking back to see what layer should have caught the problem. It's still up to the author and on-call to notice bad merges, in addition to monitoring the revert and incident dashboards. We don't yet have circuit breaker mechanisms that adjust approval requirements based on these, but it's something we're looking into as we're making progress toward less human intervention in merging.

One team member noted that slowing down and reducing output can actually improve accuracy, but that's mostly because the amount of work being done decreases overall. Our priority is really on improving our ability to identify and correct issues quickly.

### How we make the reviewer better

Our code review process is an ongoing cycle of improvement:

We use incidents as an evaluation metric. The team collected incident-causing PRs, their fix-forwards and reverts, and had the engineers who understand the codebase verify the location and correctness of each bug. The review system is evaluated daily against this collection.

> [FIG D: Our incidents are the eval — 다이어그램 첨부]

Every incident adds to the collection and every change to the review system is evaluated against the entire collection.

To measure noise, we observe how humans react to the review comments. It's easy to improve our bug-finding rate if we're okay with reporting lots of non-bugs, so this needs to be regulated. We categorize each review comment into how the person on the PR handled it: fixed the issue, rejected it, clarified it as intentional, or decided it didn't matter. Additionally, we run the review system on PRs we know to be clean and observe how often the system reports something that would have resulted in a harmful change.

Our stated priorities are first, detecting real bugs, and second, reducing the number of review cycles.

It's more costly for an author to have to deal with a review comment when they're an agent. It only takes a second for a human to dismiss a nit, but when an agent has to address it, this results in another commit, and another cycle of review.

The review process must converge. It's possible for an agent author and an agent reviewer to cycle forever. We observed one PR in our CLI project cycle more than fifty times overnight, due to the back-and-forth between the agent author and the agent reviewer. This cycle was stopped manually, but it could have gone on indefinitely.

When we ran git blame on what the review system kept flagging, ~59% of it was code that had been there since its first pass. Essentially, the review system was rarely finding new bugs, but finding a few more old ones on each cycle.

We made this worse because we had gotten into the habit of running several review cycles by default, because each cycle can find a different bug. While it can be useful to iterate through several review cycles for a high-risk change, it's not needed for every PR. Our team started tracking the number of cycles-to-pass in addition to recall, and updated re-review to:

Limit the number of cycles. The review system asks the author to re-evaluate the approach after three cycles. Limit re-review to just diff after the initial cycles. Specify the class of bugs, so the author can correct all of them, not just one line. Avoid re-reporting issues already observed. The review agents are also run on the current codebase overnight, helping us identify historical bugs before they propagate.

> [FIG E: Review that converges — 다이어그램 첨부]

Reduction in the average number of review rounds per internal pull request after Convergence.

### Humans in the loop

Having a senior engineer stop working to review a common error is an expensive process compared to automating that process. Human reviewers are still essential for some tasks:

- Should we even build this? Deciding whether or not to build something, setting the vision, taste, and goals for the product.

One team that claims they have solved the bottleneck of code review still performs human review for changes from outside the team to ensure that it is the right thing to build.

- Auditing dangerous code (billing, auto-updater, CI workflows).
- Architecture review, because those choices set the conventions others follow.
- Verifying proofs (test output, commands run, screenshots, reviewer comments). If you can't describe what the checks would miss, don't ask for a 👍, you need a real review!
- Taking responsibility. A person answers for every change that ships, whoever typed it.

### Team context

Code review has always served the dual purpose of communicating codebase changes. Reading the diff of a colleague's change is how people usually understand what has changed, and how the codebase works. If the bulk of the reading is done by machines, what becomes the way to learn the codebase?

We don't have any formal mechanism for this. No member of the team has a full mental model of Claude Code in their head, nor do we think anyone needs to. Rather, when anyone wants to learn about a piece of the codebase, they ask Claude to generate an explainer about that exact slice. It only takes a few minutes and the explainer is always up to date.

> [FIG F: If machines do most of the reading, how does anyone learn the code? — 다이어그램 첨부]

For some of us, we go the extra step and have Claude generate a mini artifact that visualizes this area and teaches it in our preferred style.

This is a better way to focus our human attention than reading trivial diffs line by line, which teaches you very little (e.g. a one-line copy change). Creating an explainer about the module you're going to change teaches you a lot.

Plus, we're generally open by default, working in open Slack channels, and seeing what others are building as they build it.

### "You land it, you own it"

If you merge a small or medium change, and something still goes wrong, the general expectation is that you usually fix it yourself. There are a few reasons why this doesn't spiral out of control:

- Small changes that are easy to review, debug, and revert.
- Everything can be reverted. Feature flags, reverts, and staged rollouts can reverse most mistakes in minutes.
- Blast radius sets the bar. More expensive code gets more eyes and validation.
- Regressions are surfaced quickly by telemetry and internal usage.
- It's not a blame game. The person who fixes the issue owns it because they have the most context. Incident reviews consider the system.
- Plus, much of the team shares responsibilities by working in open channels. Anyone can see what others are building, join in on the conversation, or have Claude look for gaps. Feedback also comes from non-code owners. That openness is a big part of why quality stays high without a gate on every line.

### Changing course

With agents, it is cheap to start new work, but sometimes you shouldn't. This typically arises when someone in the channel calls out the proposed change as an invalid path (citing previous decisions or suggesting a better path), and the author either closes the PR or changes the implementation.

Because it was easy to write the code in the first place, it doesn't feel like a loss to close the PR. The key is to pivot early in the thread, instead of waiting until the end to make a blocking comment on a finalized PR.

### How to implement

Most of the components of this approach are already available to your team.

Before the pull request

- Give the agent a checklist of checks it can run. List these checks in a short CLAUDE.md file
- Set up the agent to call formatters and linters via hooks
- Run /code-review and /security-review locally or have a new-context subagent review the changes
- Create a REVIEW.md, and use it to track recurring review issues

On every pull request

- Enforce CI
- Update your PR template with "Testing", "Risk" and "How to revert"
- On one repo, add an AI reviewer (Code Review for Claude Code, or the Claude Code GitHub Action), and iterate on your REVIEW.md for a few weeks before rolling it out to more repos.
- Add an automated security review
- Require that all review threads be resolved before merging
- Apply review rigor according to risk: a quick pass for routine changes, and a thorough review for high-risk areas (where bugs are expensive). Code Review has Quick, Standard and Deep levels.
- Limit the number of review rounds, and after a few rounds, just review the new diff.

Approval

- Define risk levels, which are set based on the change, not the author. Start strict, and progressively relax as you see evidence.
- Reserve lenient approval paths for trusted authors.
- Bot approvals cannot be used to satisfy a required approval. Dismiss any approvals when new commits are pushed.
- Designate humans as the approvers for code and policies controlling auth, billing, CI, and release workflows, as well as installers. Use CODEOWNERS and branch protection for this.

Merging and post-merge

- Set up a merge queue
- Experiment with feature flags
- Launch to internal users first
- Roll out in stages
- Create a one-step revert mechanism
- Build a set of evals by logging incidents and reverts
- Rescore the reviewer any time you change its prompts, tools or model
- Track human effort, using reverts and incident rates as guardrails

### Where this is headed

Code Review was announced with the intention that the final approval decision would still be made by a human. All the product does is post its findings. But in our own repos, we are going further: Owners are deciding which low-risk changes can be merged automatically when the automated checks pass. And this boundary will continue to evolve.

So whenever our reviewers miss something, we ask ourselves what wasn't in the model's context, and turn that into a CLAUDE.md file, a skill or a new check. And we haven't changed our goal: To reduce the amount of human effort per change while keeping our revert rate no higher than it is now.

So if you also allow agents to create pull requests, please let us know what checks you've automated, what requires a human, and what we're getting wrong.

A rewrite of our original [article](https://claude.dev/blog/solving-code-review-at-anthropic/) and checked with Pangram.

---

## 정리 — 변경 하나가 지나는 7단계

1. **PR 전 검증**: 리뷰의 대부분을 PR을 만들기 전에 끝낸다. 테스트·빌드·디자인 대조 스크린샷처럼 실행 가능한 것으로 결과를 확인시키고("됐다"고 말하지 말고 결과를 보여주게 하고), 새 컨텍스트를 받은 서브에이전트가 diff를 리뷰한다. 버그 헌팅·diff 축소·E2E 검증·디자인 가이드 대조 같은 내부 스킬도 PR 전에 돌린다. Claude Code를 만든 Boris Cherny는 검증 절차를 붙이는 것이 품질을 2~3배 올리는 가장 큰 열쇠라고 본다. 같은 지적이 반복되면 스킬·린트 규칙·문서(`CLAUDE.md`, `REVIEW.md`)를 고쳐 원천에서 막는다.
2. **모든 PR에 AI 리뷰**: 사람 리뷰 전에 Claude 리뷰가 먼저 붙는다. diff를 코드베이스 전체와 PR 작성자가 밝힌 의도에 대조해, 변경이 실제로 이슈를 해결하는지·더 큰 구조에 맞는지·다른 부분을 깨지 않는지 본다. 여러 에이전트가 병렬로 버그를 찾고, 별도 투표로 오탐을 걸러내고, 스타일·진단·정리성 지적은 필터로 뺀다. 남은 발견은 심각도 순 인라인 코멘트로 Important / Nit / Pre-existing(이 PR이 만든 게 아닌 기존 버그)로 표시한다.
3. **차단형 보안 리뷰**: 코드 리뷰든 보안 리뷰든 열린 파인딩이 있으면 머지할 수 없다. 고치거나 짧은 이유를 적어 스레드를 닫아야 하고, 이후 커밋이 문제를 해결하면 자동으로 닫힌다. 오픈소스 보안 리뷰 GitHub Action이나 `/security-review`로 같은 구성을 만들 수 있다.
4. **차단형 자동 검사**: lint, 타입 체크, 전 플랫폼 테스트, 빌드. CLI PR 하나에 수십 개 검사가 붙기도 한다. PR 템플릿에 "어떻게 테스트했나", "어떻게 되돌리나"를 묻고, Claude가 답을 채울 수는 있어도 책임은 작성자가 진다.
5. **위험도에 비례한 사람 승인**: 등급은 작성자가 아니라 변경 내용으로 정해진다. 분류기가 위험도를 매기고, 다른 분류기가 등급과 별개로 추가 승인이 필요한지 판단한다. 소유자가 민감하다고 표시한 경로와 CI 워크플로우 파일은 항상 추가 승인이 필요하다. 신뢰 목록(보통 그 repo를 소유한 팀)에 있는 작성자만 완화된 요건을 받고, 나머지는 2인 승인이다. 에이전트 승인은 사람 승인으로 인정되지 않는다. 에이전트가 PR을 올렸다면 그 에이전트 운영자가 필수 리뷰어 중 하나로 계산되고, 승인은 커밋 하나에만 유효하다 — 신뢰할 수 없는 새 커밋이 올라오면 다시 승인받아야 한다.
6. **머지 큐·피처 플래그·단계적 롤아웃**: 머지 큐가 변경을 적용한 상태로 main에서 검사를 다시 돌려, 성공한 PR 두 개가 합쳐져 main이 깨지는 일을 막는다. 신기능은 보통 피처 플래그 뒤에서 Anthropic 직원이 먼저 쓰고, 공개 롤아웃은 latest 채널 → stable 채널 순서로 간다.
7. **빠른 피드백과 롤백**: 잘못된 머지는 결국 생긴다. 플래그로 배포 없이 끄고, 주간 온콜 로테이션이 돌고, 인시던트 리뷰에서 "어느 층이 잡았어야 했나"를 되짚는다. 아직 리버트·인시던트 비율에 따라 승인 요건을 자동 조정하는 서킷 브레이커는 없고, 검토 중이라고 밝힌다.

### 리뷰가 수렴하게 만든 규칙

에이전트 작성자와 에이전트 리뷰어는 끝없이 돌 수 있다. CLI 프로젝트에서 PR 하나가 밤새 50회 넘게 사이클을 돌았고, 계속 지적되는 코드를 `git blame`으로 보니 약 59%가 첫 리뷰 때부터 있던 코드였다(새 버그를 찾기보다 매 사이클에 오래된 버그를 조금씩 더 찾는 구조). 그래서 재리뷰를 이렇게 바꿨다.

- 사이클 수를 제한한다. 3회를 넘으면 접근 자체를 다시 평가하라고 요청한다.
- 초기 사이클 이후에는 새 diff만 리뷰한다.
- 버그의 부류(class)를 지정해, 한 줄만 고치지 말고 같은 부류 전체를 고치게 한다.
- 이미 지적한 이슈는 다시 보고하지 않는다.
- 리뷰 에이전트를 야간에 현재 코드베이스 전체에 돌려, 기존 버그를 퍼지기 전에 찾는다.

### 핵심 수치

- 2026년 6~9월: 머지된 PR 2배 이상, 리버트 비율 40% 이상 감소
- 모노레포 일일 머지: 5월 약 2,500건 → 9월 30,000건 이상
- 연구 프리뷰 공개 후 내부 PR 중 실질 리뷰 코멘트를 받는 비율: 16% → 54%
- 목표: Claude Code repo(CLI·데스크톱·웹·모바일 앱)의 대부분 PR이 사람 1명 이하만 거쳐 머지되면서, 리버트·인시던트는 늘지 않을 것

### 사람이 계속 맡는 일

무엇을 만들지 결정하는 비전·취향·목표, 위험한 코드(빌링·자동 업데이터·CI 워크플로우) 감사, 다른 사람들이 따를 관례를 정하는 아키텍처 리뷰, 증거(테스트 출력·실행한 명령·스크린샷·리뷰 코멘트) 검증, 그리고 머지된 모든 변경에 대한 책임. "이 검사가 무엇을 놓칠지 설명할 수 없다면 👍를 요구하지 말고 진짜 리뷰를 받아야 한다"고 적는다.

### 코드베이스를 배우는 방식

리뷰를 기계가 대신 읽게 되면 diff를 읽으며 코드베이스를 익히던 통로가 사라진다. 팀은 정식 절차를 두지 않았고, 팀원 누구도 Claude Code 전체를 머릿속에 담고 있지 않으며 담을 필요도 없다고 본다. 대신 배우고 싶은 부분이 생기면 Claude에게 그 부분만 설명하는 글(explainer)을 만들어 달라고 한다. 몇 분이면 되고 항상 최신이며, 원하면 그 영역을 시각화하는 미니 아티팩트로 받는다.

## 활용 메모

- 에이전트와 함께 쓰는 저장소에는 `AGENTS.md`·`CLAUDE.md`(스택·관례·목표·비목표)와 `REVIEW.md`(프로젝트 실패의 정의, nit 제한, 무시할 경로, 파일+라인 근거 요구, "이슈 없음"을 건수와 함께 최상단에 명시)를 두고, 리뷰가 같은 지적을 반복하면 문서·린트 규칙·스킬 쪽에서 고친다.
- CI에 lint·타입 체크·테스트·빌드를 걸고, PR 템플릿에 "테스트 방법 / 위험도 / 되돌리는 방법"을 넣는다. 로컬에서는 `/code-review`·`/security-review`를 먼저 돌린다.
- 에이전트 승인은 사람 승인으로 세지 않고, 새 커밋이 올라오면 승인을 무효화한다. 인증·빌링·CI·릴리스·인스톨러는 `CODEOWNERS`로 사람 승인을 고정한다.
- 리뷰 라운드 상한(3회)과 "이후엔 diff만" 규칙으로 에이전트끼리 무한 루프에 빠지는 것을 막는다. 리버트·인시던트 비율은 사람 시간을 줄였는지 판정하는 가드레일로 함께 본다.
