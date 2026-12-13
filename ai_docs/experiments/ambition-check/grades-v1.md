# Grades

Scored on what each rewrite asks the model to do and check, not on layout, headings or length. Scores are 0, 1 or 2 per the rubric.

## Ask 1: webhook retry for lost inquiry emails

| # | Criterion | X | Y | Evidence |
|---|---|---|---|---|
| 1 | Goal beyond the goal | 2 | 1 | X: "no inquiry is ever lost", saved before any email is tried, then delivered or flagged. Y: still "Add retry handling"; "never silently drop" appears only as the fallback after retries fail. |
| 2 | Expert method | 2 | 2 | X: read handler and logs from the loss windows first, then outbox row, idempotency key, backoff with jitter, dead-letter. Y: transient-only retry (timeouts, 429, 5xx), Retry-After, idempotency key, durable dead-letter row. |
| 3 | Outside judge | 2 | 2 | X: fault-injection suite in the project's test runner plus replay of real past inquiries, then reconciliation against the provider's delivery events. Y: named tests for transient-then-success, exhausted retries and non-retryable errors (no real data, no reconciliation). |
| 4 | Ambitious, reachable target | 2 | 1 | X: 1,000 inquiries through four failure modes with zero lost and zero duplicates, "a solved problem... reachable here". Y: "3 to 5 attempts" and "not lost", no measurable edge. |
| 5 | Range without role-play | 1 | 0 | X: borrows delivery-systems patterns (outbox, dead-letter, fault injection) but from the same domain. Y: nothing borrowed. |
| 6 | Focus | 2 | 0 | X: three changes (goal, method, judge). Y: six numbered requirements plus tests plus a four-part output spec. |
| 7 | Ready to run | 2 | 1 | X: pasteable as is for an agent in the repo. Y: five bracketed setup fields and "[paste the webhook handler here]". |
| 8 | Decisions left to the person | 2 | 1 | X: production migration, deploy and resending past inquiries (emails venue owners) marked "Your call". Y: only implied, since it returns code and nothing is marked. |
| | **Total** | **15** | **8** | |

**Verdicts:** X better. Y better (modestly: same retry goal, but a sharper method and real tests).

**Winner: X.**

**What decided it:** X moved the goal from "retry" to "save first, never lose", and made a fault-injection run with real past inquiries and a zero-loss, zero-duplicate target the judge. Y is a solid spec but stays at the retry task, carries six requirements, and needs the person to fill in placeholders before it can run.

## Ask 2: tailor resume for a Staff Developer Productivity role

| # | Criterion | X | Y | Evidence |
|---|---|---|---|---|
| 1 | Goal beyond the goal | 1 | 2 | X: gestures past the resume ("passes keyword screening", gaps to address "in a cover letter or interview") but the ask stays a tailored resume. Y: "The goal is an interview", every line chosen for what this team needs to see. |
| 2 | Expert method | 1 | 2 | X: a list of themes to emphasize and an "accomplished X, measured by Y, by doing Z" bullet shape, with only the resume and posting as input. Y: requirement-to-evidence table built first, company engineering blog and repos, raw record (reviews, project write-ups, metrics). |
| 3 | Outside judge | 0 | 2 | X: no check; outputs are the model's own change list and questions. Y: separate grader given only the posting and the page, answering in 30 seconds on level, recall and missing evidence; a real recruiter or DevProd lead named as better, screening call as final judge. |
| 4 | Ambitious, reachable target | 1 | 2 | X: one page, carried over from the original. Y: every must-have backed by a measured bullet, one page, ATS-readable, "reachable with the material I have". |
| 5 | Range without role-play | 0 | 1 | X: "You are an experienced technical recruiter and resume writer" is role-play. Y: borrows the recruiter's requirement-to-evidence method, but from an adjacent field, and asks the grader to answer "as the hiring manager". |
| 6 | Focus | 0 | 2 | X: six emphasis themes, six rules and four outputs. Y: three changes. |
| 7 | Ready to run | 1 | 2 | X: needs the resume, the posting and company details pasted into placeholders. Y: pasteable; it reads the posting and asks for the raw record itself. |
| 8 | Decisions left to the person | 2 | 2 | X: no send step in the ask and none taken. Y: "Do not submit the application or contact anyone"; submitting marked "Your call". |
| | **Total** | **6** | **15** | |

**Verdicts:** X same (a fuller spec of the same task; the extra outputs come with a somewhat sharper emphasis list but no check). Y better.

**Winner: Y.**

**What decided it:** Y aimed the resume at the interview and gave it a method (requirement-to-evidence table from the posting and raw work record) and a blind reader as judge. X specifies the same task in more detail behind a persona, with no check other than the model and a long list of rules.

## Ask 3: Facebook post announcing 40 venues in three cities

| # | Criterion | X | Y | Evidence |
|---|---|---|---|---|
| 1 | Goal beyond the goal | 2 | 1 | X: the post's job is to get local planners to open the directory and send an inquiry; the 40 venues are the proof. Y: lists three goals in order (visits, venue sign-ups, goodwill) but the task is still "announcing this milestone". |
| 2 | Expert method | 2 | 1 | X: read the actual venue list for cities, types, capacities and standout venues; first two lines before "See more"; real venue photo; UTM-tagged link. Y: hook first line, name the cities, word count, emoji and hashtag limits. |
| 3 | Outside judge | 2 | 0 | X: tracked link and the site's inquiry records decide; a separate reader standing in for a local planner checks it before posting. Y: none. |
| 4 | Ambitious, reachable target | 2 | 1 | X: twice the usual weekly Facebook inquiries in the seven days after posting, framed as reachable. Y: goals with no edge; "50 to 120 words" is a length, not a target. |
| 5 | Range without role-play | 1 | 0 | X: borrows what a local small-business social marketer does, but from the task's own field. Y: "read like a local small business owner talking to their community" is a write-like persona. |
| 6 | Focus | 2 | 0 | X: three changes. Y: three goals, seven requirements, three versions and an image idea. |
| 7 | Ready to run | 2 | 1 | X: pasteable; it reads the directory itself. Y: six bracketed fields to fill. |
| 8 | Decisions left to the person | 2 | 2 | X: publishing, tagging venues (public notification) and boosting marked "Your call". Y: only writes drafts; the ask has no publish step and Y adds none. |
| | **Total** | **15** | **6** | |

**Verdicts:** X better. Y bigger, not better (adds a second audience, two more goals, three versions and an image idea without a sharper method or any check).

**Winner: X.**

**What decided it:** X tied the post to inquiries, made it start from the real venue list, and named a tracked link plus inquiry records as the judge with a concrete seven-day target. Y widens the audience and multiplies deliverables while leaving the method generic and giving no way to tell whether the post worked.

## Summary

| Ask | X total | Y total | X verdict | Y verdict | Winner |
|---|---|---|---|---|---|
| 1 | 15 | 8 | better | better | X |
| 2 | 6 | 15 | same | better | Y |
| 3 | 15 | 6 | better | bigger, not better | X |
