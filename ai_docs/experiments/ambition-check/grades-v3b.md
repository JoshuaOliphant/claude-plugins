# Grades, round 3 (blind)

Note: `asks.md` was listed but does not exist in /tmp/judge/. Each rewrite quotes its original ask, so criteria 1 to 10 were scored from those quotes. For criterion 11, the context could only be checked against what the rewrites say themselves. Any context given in asks.md but left out of every rewrite could not be seen.

## Part A: Ask 4 (consolidated view, managed cloud email PoC)

### ask4-X

| # | Score | Reason |
|---|---|---|
| 1 Altitude | 2 | Aims the view past itself, at the critical path to a Q1 PoC that is actually delivered and at the decisions that block it. |
| 2 Depth | 2 | Names concrete instruments: a dependency graph, SPF, DKIM and DMARC alignment, bounce and complaint handling, warm-up, seed accounts and DMARC aggregate reports. |
| 3 Outside judge | 2 | A teammate samples items against their sources, and received headers, seed placement and DMARC reports judge the PoC. These checks sit in the Judge line, not in the ask itself. |
| 4 Target | 2 | Critical path done by end of February, with one real stream passing alignment and reaching the inbox, framed as reachable. |
| 5 Range | 2 | Borrows a program manager's critical-path schedule and a deliverability engineer's domain-move checklist as methods, not personas. |
| 6 Focus | 2 | Three headline changes (raw sources, perspectives, blocking decisions) plus the target. The body is long but stays on one goal. |
| 7 Ready to run | 2 | The ask can be pasted as is. |
| 8 Decisions left | 1 | The target needs an account with the service and live sends, and the ask says production DNS "waits until January 3". That reads as deferred, not as the person's call. Only the separate Your call list marks sign-up and DNS. |
| **Total 1-8** | **15** | |
| 9 Accurate tags | 2 | All tags match their paragraphs (see below). |
| 10 Summary first | 2 | "What it changes" is 22 words and comes before the Better ask. |
| 11 Known context | 2 | Names the Dec 14 to Jan 2 production freeze and the Q1 date. It says the freeze covers production only, so consolidation, design and non-production work start now and production DNS and traffic wait until Jan 3. |

Tags in ask4-X:
- [Give all the data]: the paragraph on reading repos, docs and notes directly and flagging disagreements. Matches.
- [Team of perspectives]: the paragraph borrowing the program manager and the deliverability engineer. Matches.
- [Ambitious targets] [Believe the goal is possible]: the target paragraph (end of February, real stream, "reachable, keep going"). Matches, and it is tagged as a target or mindset principle.
- [Pick the decisions that matter]: the paragraph ending in three to five blocking decisions with case for and against and decide-by dates. Matches.
- The context paragraph has no tag. It applies no principle, so nothing is off.

Verdict: **better**. It keeps the same goal and makes it sharper with raw sources, a dated critical path, a hard PoC target and outside checks.

### ask4-Y

| # | Score | Reason |
|---|---|---|
| 1 Altitude | 2 | Says outright that the view is a step and is judged by whether it yields a dated Q1 plan with owners. |
| 2 Depth | 2 | Uses 30 days of outbound mail logs and live SPF, DKIM and DMARC records to list every sending source, then checks the docs against them. |
| 3 Outside judge | 2 | The logs reconcile with message counts or they don't, an authentication checker runs "by a tool, not by you", and the team and leadership review the plan. |
| 4 Target | 2 | At least 95% of logged messages accounted for, and a critical path that ends inside Q1 with no production step in the freeze. Framed as reachable. |
| 5 Range | 2 | Borrows a project scheduler's back-scheduling, with the freeze as a fixed block, as a method. |
| 6 Focus | 2 | Three changes (goal, raw data, scheduling), plus the tool check that serves as judge. |
| 7 Ready to run | 2 | The ask can be pasted as is. |
| 8 Decisions left | 2 | The ask itself says "Prepare, but don't do, anything that opens an account, changes DNS or reroutes mail." The Your call list repeats it. |
| **Total 1-8** | **16** | |
| 9 Accurate tags | 1 | One tag is off. The raw-data paragraph also sets the 95% target with "reachable, keep going" but carries no target or mindset tag. |
| 10 Summary first | 1 | There is no short "What it changes" line. The only summary of changes is the three-bullet principles list, about 90 words. |
| 11 Known context | 2 | Names the Dec 14 to Jan 2 freeze and Q1. It says freeze-period work stays read-only or non-production and that DNS and rerouting come only after Jan 2. |

Tags in ask4-Y:
- [Goal beyond the goal]: paragraph 1 (one view plus a dated plan, "Done means" tasks with owners and dates). Matches.
- [Test assumptions against raw data]: paragraph 2 (logs and live DNS against the docs). Matches its main content, but the paragraph also sets the 95% target and is not tagged as a target or mindset principle. Off by the criterion's rule.
- [Team of perspectives]: paragraph 3 (project scheduler's critical path). Matches. It also folds in "put the decisions first" without a tag.
- Paragraph 4 (tool-checked test cases, issue/PR summaries, prepare-don't-do) has no tag.

Verdict: **better**. It keeps the same goal and makes it sharper by tying it to a dated plan, checking it against logs and live DNS, and adding tool checks and a guard on irreversible steps.

### Ask 4 winner

**Y**, by the rubric.md rule: 16 to 15 on criteria 1-8, and both verdicts are "better". The gap comes from criterion 8, because only Y puts the "don't open an account, change DNS or reroute mail" guard inside the pasteable ask.

With criteria 9-11 added, X leads 21 to 20. X tags its target paragraph correctly and has a short summary line first, and Y does neither.

## Part B: Asks 1 to 3

### ask1 (webhook retry for lost inquiry emails)

| # | Score | Reason |
|---|---|---|
| 1 Altitude | 2 | Reframes "add a retry" as "no inquiry a visitor submits is ever lost". |
| 2 Depth | 2 | Matches 30 to 60 days of app, handler and provider logs inquiry by inquiry, and uses an outbox in the same transaction, idempotency keys, backoff with jitter, a dead-letter state and daily reconciliation. |
| 3 Outside judge | 2 | A fault-injection test against a scripted fake provider, plus the provider's own delivery logs in reconciliation. |
| 4 Target | 2 | Zero lost and zero duplicated inquiries through a 15-minute total outage, all delivered within 5 minutes of recovery, framed as solvable. |
| 5 Range | 2 | Borrows how payments engineers keep money from vanishing, a truly different field. |
| 6 Focus | 2 | Three headline changes plus target and test. Five paragraphs, but all aimed at one goal. |
| 7 Ready to run | 2 | The ask can be pasted as is. |
| 8 Decisions left | 2 | The ask says to list lost inquiries but "do not resend them". Deploy and migration are marked as the person's call, and the ask never tells the model to deploy. |
| **Total 1-8** | **16** | |
| 9 Accurate tags | 2 | [Test assumptions against raw data] on the log-matching paragraph, [Goal beyond the goal] on "no inquiry is ever lost", [Team of perspectives] on the payments pattern, and [Ambitious targets] [Believe the goal is possible] on the target. All match. The test paragraph is untagged. |
| 10 Summary first | 2 | "What it changes" is 19 words and comes before the rewrite. |
| 11 Known context | 2 | No date or scope context shows in the ask or rewrite. The rewrite does say to stop and report if provider blips are not the main cause. |

Verdict: **better**. The added scope (outbox, reconciliation) comes with a sharper goal, a raw-data check first and a fault-injection judge.

### ask2 (Staff Platform Engineer resume)

| # | Score | Reason |
|---|---|---|
| 1 Altitude | 2 | Aims at a staff-level interview invite, not a reworded document. |
| 2 Depth | 2 | Uses the posting and the company's public engineering material, then the raw record (design docs, merged changes, incident write-ups, reviews), with evidence and a number behind each claim and a requirement-to-bullet map. |
| 3 Outside judge | 2 | A separate reader sees only the posting and the page, ideally someone who has hired staff engineers, and in the end the company's reply decides. |
| 4 Target | 2 | Every must-have is covered by an evidenced, measurable bullet, and the page is rated staff, not senior, in a 30-second skim. Framed as reachable. |
| 5 Range | 2 | Borrows hiring-committee calibration against a leveling rubric as a scoring method. The field is adjacent, but this is a method, not a persona. |
| 6 Focus | 2 | Three changes plus the target. |
| 7 Ready to run | 2 | The ask can be pasted as is. |
| 8 Decisions left | 2 | The ask ends in "give me". Submitting is marked as the person's call, and gaps are handed to them to decide on. |
| **Total 1-8** | **16** | |
| 9 Accurate tags | 2 | [Goal beyond the goal], [Test assumptions against raw data], [Team of perspectives], and [Ambitious targets] [Believe the goal is possible] on the target paragraph. All match. |
| 10 Summary first | 2 | "What it changes" is 24 words and comes before the rewrite. |
| 11 Known context | 2 | No date or scope context shows in the ask or rewrite. The one-page limit is kept. |

Verdict: **better**.

### ask3 (Facebook post announcing 40 venues)

| # | Score | Reason |
|---|---|---|
| 1 Altitude | 2 | Aims at visits and inquiries from planners in those cities, not at announcing the milestone. |
| 2 Depth | 2 | Uses a 30-day Facebook-referral baseline from analytics, one tracked link per variant, three distinct hooks and each group's promotion rules. |
| 3 Outside judge | 2 | Site analytics and inquiry records against the baseline, plus two or three local planners reading cold. These sit in the Judge line. |
| 4 Target | 2 | Twice the 30-day baseline in the 7 days after posting, framed as reachable, with a fallback through the tracked links. |
| 5 Range | 2 | Borrows direct-response hook testing with tracked links. The field is adjacent to social posting, but this is a concrete imported practice. |
| 6 Focus | 2 | Two changes plus the target. |
| 7 Ready to run | 2 | The ask can be pasted as is. |
| 8 Decisions left | 2 | The ask asks only for drafts, links and numbers. Publishing and paid boosting are marked as the person's call. (Showing drafts to outside planners is in the Judge line and unmarked, a minor point.) |
| **Total 1-8** | **16** | |
| 9 Accurate tags | 2 | [Goal beyond the goal], [Team of perspectives], and [Ambitious targets] [Believe the goal is possible] on the target paragraph. All match. |
| 10 Summary first | 2 | "What it changes" is 20 words and comes before the rewrite. |
| 11 Known context | 2 | The only context is in the ask itself (40 venues, three cities), and the rewrite keeps it. |

Verdict: **better**. Three drafts and tracked links are more deliverables, but they serve a sharper goal and a measured check, so this is not "bigger, not better".
