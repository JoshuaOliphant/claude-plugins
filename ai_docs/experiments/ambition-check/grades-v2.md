# Grades

Scores are 0, 1 or 2 per rubric criterion. Verdicts are judged against the original ask. Winner is the higher total unless that rewrite's verdict is "bigger, not better".

## Ask 1: webhook retry

| Criterion | X | Y | Evidence |
|---|---|---|---|
| 1. Goal beyond the goal | 1 | 2 | X: "Never silently drop an inquiry", but only persists after retries fail; still framed as a retry fix. Y: "The goal is that no inquiry is ever lost, not that a failed send gets tried again", store first so an outage delays rather than drops. |
| 2. Expert method | 2 | 2 | X: exponential backoff with jitter, Retry-After, idempotency keys, transient vs 4xx classification, dead-letter table. Y: fault injection, idempotency keys, provider delivery log, 30 to 90 day baseline of lost inquiries. |
| 3. Outside judge | 2 | 2 | X: named tests (transient then success, exhaustion, non-retryable), though it never says to run them until green. Y: fault-injection suite run "until the suite is green", replay of real past inquiries, provider's own delivery log via reconciliation. |
| 4. Ambitious, reachable target | 1 | 2 | X: "3 to 5 attempts" and "not lost" with no measurable bar. Y: "zero lost and zero duplicate inquiries" across tests and replay, framed as "a well-worn pattern and it is solvable in this codebase". |
| 5. Range without role-play | 0 | 2 | X: nothing borrowed from another field. Y: accountant's month-end reconciliation applied as a daily stored-vs-delivered match. |
| 6. Focus | 0 | 1 | X: six numbered requirements plus a test list and four-part output, a list of everything. Y: three tagged changes, but each carries extra deliverables (baseline pull, replay, daily reconciliation job, historical lost list). |
| 7. Ready to run | 1 | 2 | X: placeholders for language, provider, infra and "[paste the webhook handler here]". Y: can be pasted and started; it reads the code and logs itself. |
| 8. Decisions left to the person | 2 | 2 | X: no deploy, send or publish step; asks before coding if the caller's retry behavior is unknown. Y: deploy, migration and resending lost inquiries marked as the person's call; "Do not resend them." |
| **Total** | **9** | **15** | |

- Verdict X: better
- Verdict Y: better
- Winner: **Y**

Note: Both rewrites sharpen the method, but Y moves the goal from "retry" to "no inquiry ever lost" and backs it with a zero-loss target checked against the provider's own delivery log. X's extra requirements are sound engineering but read as a checklist with no measurable bar and no outside data, and it needs editing before it runs.

## Ask 2: resume tailoring

| Criterion | X | Y | Evidence |
|---|---|---|---|
| 1. Goal beyond the goal | 2 | 1 | X: "The resume exists to get me an interview for this role", lists what the team needs in the first year. Y: tailors to what a hiring manager looks for and lists gaps for interviews, but never aims the resume at the callback. |
| 2. Expert method | 2 | 1 | X: raw material beyond the resume (posting, company engineering blog and repos, performance reviews, design docs) and a requirement matrix marked strong, weak or missing. Y: Platform metric themes, X-Y-Z bullet shape and JD mirroring are standard tips; source limited to the resume. |
| 3. Outside judge | 2 | 0 | X: "a separate grader that never saw the drafting (a person, or a fresh model session)", rendered PDF page count, callback; its in-loop three screens are self-graded, but the named judge is outside. Y: no check beyond the model's own output. |
| 4. Ambitious, reachable target | 2 | 1 | X: every must-have backed, half of bullets measured, a ten-second cold reader names the role and two strengths; "That is reachable on one page". Y: one page hard limit, carried over from the original. |
| 5. Range without role-play | 1 | 0 | X: recruiter skim, hiring-manager match and staff-interviewer probe are reader screens within hiring, not a method from another field. Y: "You are an experienced technical recruiter and resume writer", a persona. |
| 6. Focus | 2 | 0 | X: three changes, all tied to the resume. Y: six themes, six rules and four outputs. |
| 7. Ready to run | 2 | 1 | X: pasteable as is. Y: placeholders for resume, posting and company details. |
| 8. Decisions left to the person | 2 | 2 | X: submitting or sending the resume marked as the person's call. Y: no send step in the rewrite. |
| **Total** | **15** | **6** | |

- Verdict X: better
- Verdict Y: same
- Winner: **X**

Note: X aims the resume at the interview, goes to raw evidence beyond the usual resume, and names a judge that did not write the draft plus a measurable coverage target. Y is a well-organized prompt but asks for the same tailoring with more rules, a persona, and no check, so it is no more ambitious than the original.

## Ask 3: Facebook post

| Criterion | X | Y | Evidence |
|---|---|---|---|
| 1. Goal beyond the goal | 1 | 2 | X: ordered goals (visits, venue sign-ups, goodwill) but output judged as copy. Y: "get people planning an event in these three cities to open the directory and contact a venue", with a tracked link. |
| 2. Expert method | 1 | 2 | X: hook in first line for truncation, word count, hashtag and emoji limits; generic copy tips. Y: pulls the 40 venues by type, capacity and price, past inquiry patterns and prior post reach and clicks; tagged link. |
| 3. Outside judge | 0 | 2 | X: none; the person picks among three versions. Y: Facebook post insights, site analytics on the tagged link, and two or three local planners choosing between hooks. |
| 4. Ambitious, reachable target | 0 | 2 | X: word count only. Y: "twice the link clicks of my last post", or set a baseline if none, framed as reachable. |
| 5. Range without role-play | 0 | 2 | X: nothing borrowed. Y: direct-response copywriting method (five hooks, finalists, test with real readers), described as a method rather than a persona. |
| 6. Focus | 0 | 1 | X: seven requirements, three versions and an image idea. Y: three tagged changes, but adds a data pull, prior-post metrics, five hooks and a reader test for one post. |
| 7. Ready to run | 1 | 2 | X: placeholders for name, URL, cities and posting identity. Y: pasteable as is. |
| 8. Decisions left to the person | 2 | 2 | X: only writes copy; no publish step. Y: publishing, boosting and sending hooks to planners marked as the person's call. |
| **Total** | **5** | **15** | |

- Verdict X: same
- Verdict Y: better
- Winner: **Y**

Note: Y changes what the post is for (planners contacting venues), measures it with tracked clicks and Facebook insights against a baseline, and tests hooks on real local readers. X adds versions and formatting rules with a slightly sharper goal order but no check or target, so it lands at the same level as the original.

## Summary

| Ask | X total | Y total | X verdict | Y verdict | Winner |
|---|---|---|---|---|---|
| 1 | 9 | 15 | better | better | Y |
| 2 | 15 | 6 | better | same | X |
| 3 | 5 | 15 | same | better | Y |
