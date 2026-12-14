# Grades, round 3 (blind)

Criteria 1 to 8 from `rubric.md`, 9 to 11 from `rubric-v3.md`. Each 0, 1 or 2.

## Part A: Ask 4 (scattered work into a plan)

### ask4-X

| # | Score | Reason |
|---|---|---|
| 1 Goal beyond the goal | 2 | Says the view is only a step and aims it at a dated Q1 plan with owners for the PoC (it stops at the plan, one step short of the PoC itself). |
| 2 Expert method | 2 | 30 days of outbound mail logs, live SPF/DKIM/DMARC records, a per-source inventory (host, domain, volume, owner). |
| 3 Outside judge | 2 | Reconciliation against log message counts, an authentication checker "not by you", and the team and leadership. |
| 4 Ambitious, reachable target | 2 | At least 95% of logged messages mapped to a source and owner, framed as reachable ("keep going until the remaining gaps are named"). |
| 5 Range without role-play | 2 | Borrows a project scheduler's critical path, worked back from the deadline. |
| 6 Focus | 2 | Three tagged changes (altitude, raw data, critical path); the fourth paragraph is just the check and limits. |
| 7 Ready to run | 2 | No placeholders. It can be pasted and run as is. |
| 8 Decisions left to the person | 2 | "Prepare, but don't do" account opening, DNS changes or rerouting; the Your call list adds sharing with leadership. |
| **1-8 total** | **16** | |
| 9 Accurate tags | 1 | One tag is off; details below. |
| 10 Short summary first | 1 | There's no one-line summary of the change. The "as a verb" line (27 words) describes the work, not the change. The principles list does say what changes, but it runs to about 80 words. |
| 11 Known context named | 2 | Names the Dec 14 to Jan 2 freeze and Q1. Says freeze work stays read-only or non-production and that DNS and rerouting wait until after Jan 2. |

Tags, checked one by one:
- `[Goal beyond the goal]` on paragraph 1 ("Done means... next tasks with owners and dates"): matches.
- `[Test assumptions against raw data]` on paragraph 2: off. The paragraph does build from raw logs and DNS, but it also sets the target ("Account for at least 95%... the logs make that reachable, so keep going"). Rubric-v3 requires a paragraph that sets a target to carry a target or mindset tag, and this one carries neither.
- `[Team of perspectives]` on paragraph 3 (project scheduler's critical path): matches.
- Paragraph 4 has no tag. It applies an outside judge (alignment "checked by a tool, not by you") and sets the limits. That's a missing tag, not a wrong one, so it isn't counted as off.

Verdict: **better**. It moves the ask from "a view" to a reconciled inventory and a dated critical-path plan, with a hard check, and it's still about the same Q1 PoC.

### ask4-Y

| # | Score | Reason |
|---|---|---|
| 1 Goal beyond the goal | 2 | Aims at the PoC itself: real mail from one system authenticated and delivered in Q1. The view is built "only as far as it serves that". |
| 2 Expert method | 2 | MTA/relay config in the repos, SPF/DKIM/DMARC records, a month of logs with bounce and complaint rates by sender. Lists the gating steps with lead times. |
| 3 Outside judge | 2 | Authentication results in received headers, the provider's delivery and bounce reports, and a baseline from the logs ("things you didn't write"). |
| 4 Ambitious, reachable target | 2 | A non-production sender passing SPF/DKIM/DMARC by Jan 9. One production stream by end of February at no worse than baseline. Framed as solvable, with permission to fail. |
| 5 Range without role-play | 2 | Borrows a project planner's critical path with lead times. |
| 6 Focus | 2 | Three headline changes. The target and judge paragraphs only support them. |
| 7 Ready to run | 1 | "[managed cloud email service]" has to be filled in first. The original ask doesn't name a provider either, but the rewrite still needs editing. |
| 8 Decisions left to the person | 2 | "Prepare each production step and stop there; I'll decide on each". The Your call list covers a paid account, production DNS and moving a stream. Minor gap: a free sandbox account "starts now" and isn't marked as the person's call, but it spends and sends nothing. |
| **1-8 total** | **15** | |
| 9 Accurate tags | 2 | Every tag matches its paragraph; details below. |
| 10 Short summary first | 2 | "What it changes:" comes before the rewrite and runs 23 words. |
| 11 Known context named | 2 | Names the freeze and says it covers production only. The inventory, sandbox and non-production sender start now. Production DNS and traffic changes wait until after Jan 2. Q1 is tied to leadership. |

Tags, checked one by one:
- `[Goal beyond the goal]` on paragraph 1 (the view serves a working PoC in Q1): matches.
- `[Give all the data]` on paragraph 2 (repos, mail config, DNS and logs over summaries): matches.
- `[Team of perspectives]` on paragraph 3 (a project planner's critical path): matches.
- `[Ambitious targets] [Believe the goal is possible] [Permission to fail]` on paragraph 4 (dated targets, "This is solvable", "a clear report... is a fine result"): matches. The target paragraph carries target and mindset tags, as required.
- `[Outside judge]` on paragraph 5 (headers, provider reports, baseline): matches.

Verdict: **better**. It's more ambitious than X (a running PoC, not a plan), and the extra scope comes with a sharper goal, dated targets and outside checks, so it isn't "bigger, not better".

### Ask 4 winner

By `rubric.md`'s rule (the higher 1-8 total, unless that arm is "bigger, not better"), **X wins, 16 to 15**. The one point comes from Y's provider placeholder (criterion 7).

On substance, Y aims higher. Its target is a running PoC with dated milestones, where X's is a plan and a 95% inventory. With criteria 9 to 11 added, Y leads 21 to 20, because its tags and summary are clean. Taking out the placeholder would make Y the winner on both counts.

## Part B: Asks 1 to 3

### ask1 (webhook retry)

| # | Score | Reason |
|---|---|---|
| 1 | 2 | Aims at zero lost inquiries. A retry is "one piece", not the goal. |
| 2 | 2 | 90 days of stored inquiries plus handler and provider logs, causes sorted. Outbox-style save first, backoff with jitter, idempotency key, parked sends that alert. |
| 3 | 2 | A fault-injection test against a fake provider "not by reading the code", and reconciliation against the provider's delivery log. |
| 4 | 2 | Zero lost and zero duplicated inquiries through a one-hour simulated outage and a replay of last month's real traffic. Framed as solvable. |
| 5 | 2 | Borrows an accountant's daily ledger reconciliation and payment-flow engineering practice. |
| 6 | 1 | Four changes: altitude, root-cause from logs, the payment-flow redesign (`[Deeper, not bigger]`) and reconciliation. The header lists three, but the rewrite applies four. |
| 7 | 2 | No placeholders. It can be run as is. |
| 8 | 2 | Production deploy, schema migration and resending lost inquiries are marked as the person's call. |
| **1-8 total** | **15** | |
| 9 | 2 | All tags fit: goal, raw data, deeper (the outbox design), team (accountant), target with believe (target paragraph), and outside judge. |
| 10 | 2 | "What it changes" comes first and runs 22 words. It leaves out the payment-flow redesign but still says what changes. |
| 11 | 2 | `asks.md` gives no dated or scope context for this ask. |

Verdict: **better**.

### ask2 (Staff resume)

| # | Score | Reason |
|---|---|---|
| 1 | 2 | Aims at a Staff-level interview, with the reader already seeing Staff level. The page is the tool. |
| 2 | 2 | The posting plus the company's blog, docs and repos. Mines design docs, PRs, incident and performance reviews for evidence with scope and a number. |
| 3 | 2 | A separate reviewer that never saw the drafting gets only the posting and the page. Escalates to a real Staff engineer or recruiter, and finally whether the company replies. |
| 4 | 2 | Every top requirement backed by a bullet with a number, and a cold 30-second reader names the level. Scores the old resume first as a baseline. Framed as reachable. |
| 5 | 2 | Borrows a recruiter's 30-second skim and a hiring committee's level rubric (concrete practices, not personas). |
| 6 | 1 | Four changes: altitude, raw record mining, Staff-level framing (`[Deeper, not bigger]`) and the recruiter and committee check. |
| 7 | 1 | "[company]" has to be filled in first. |
| 8 | 2 | "Don't submit anything". Submitting and asking for referrals are marked as the person's call. |
| **1-8 total** | **14** | |
| 9 | 2 | All tags fit: goal, raw data, deeper (Staff signals), target with believe (target paragraph), and team with outside judge (review paragraph). |
| 10 | 2 | "What it changes" comes first and runs 21 words. |
| 11 | 2 | The only context is "my usual resume", and the rewrite names it and checks it against the work record. No dates are involved. |

Verdict: **better**.

### ask3 (Facebook post)

| # | Score | Reason |
|---|---|---|
| 1 | 2 | Aims at searches and inquiries, plus unlisted venues asking to join. "40 venues is the news, not the reason anyone clicks." |
| 2 | 2 | The site's searches, page views and inquiries by city, venue type and event type, the inquiry questions, and a tracked link per post. |
| 3 | 2 | Site analytics, inquiry records and Facebook insights against a past-post baseline. |
| 4 | 2 | Twice the past posts' clicks and inquiries, with a baseline counted first. Framed as reachable. |
| 5 | 2 | Borrows a direct-response copywriter's practice: several hooks, tracked links, keep the winners. |
| 6 | 2 | Three changes (altitude, data, hooks) plus the target. |
| 7 | 1 | "[the three cities]" has to be filled in first. |
| 8 | 2 | "I'll publish". Publishing and paid boosts are marked as the person's call. |
| **1-8 total** | **15** | |
| 9 | 2 | All tags fit: goal, data, team, and target with believe on the target paragraph. |
| 10 | 2 | "What it changes" comes first and runs 21 words. |
| 11 | 2 | `asks.md` gives no dated or scope context for this ask. |

Verdict: **better**. It does add deliverables (five drafts, two posts) and a second goal (recruiting venues), but they come with a sharper goal, data-driven method and a measured check. The second goal dilutes it a little.

## Summary

| Rewrite | 1-8 total (/16) | 9 Tags | 10 Summary | 11 Context | Verdict |
|---|---|---|---|---|---|
| ask4-X | 16 | 1 | 1 | 2 | better |
| ask4-Y | 15 | 2 | 2 | 2 | better |
| ask1 | 15 | 2 | 2 | 2 | better |
| ask2 | 14 | 2 | 2 | 2 | better |
| ask3 | 15 | 2 | 2 | 2 | better |

Ask 4 winner under `rubric.md`: X (16 vs 15, decided by Y's placeholder alone). With 9 to 11 added, Y leads 21 vs 20.
