# Grades, round 3 (blind judge)

Scored from rubric.md (criteria 1 to 8) and rubric-v3.md (criteria 9 to 11), 0 to 2 each.
Substance is scored, not length or layout, except criterion 10.

Rule used for criterion 6 (Focus), applied the same way to every rewrite: count the distinct
changes the rewritten ask makes. A target counts as part of a change when it measures that
change, and as a separate change when it adds a new deliverable or milestone.

---

## Part A: Ask 4 (scattered work into a plan)

### Rewrite X

| # | Criterion | Score | Reason |
|---|---|---|---|
| 1 | Goal beyond the goal | 2 | Scopes the view to what bears on the proof of concept and aims it at a PoC "working and judged in Q1", with a production pilot ready after the freeze. |
| 2 | Expert method | 2 | Builds the sender list from repo configs and mail logs with rough volume per sender, then marks where the docs disagree; SPF, DKIM and DMARC named. |
| 3 | Outside judge | 2 | Test-inbox headers, an outside mail authentication checker, the mail logs, and a teammate who runs the current mail setup. |
| 4 | Ambitious but reachable target | 2 | One non-production sender passing SPF, DKIM and DMARC at a test inbox by January 2, framed as reachable because lab work is outside the freeze, with a fallback if blocked. |
| 5 | Range without role-play | 2 | Borrows a project manager's critical path (blocked steps, key decisions with for and against), a method rather than a persona. |
| 6 | Focus | 1 | Four changes: scope to the PoC, inventory from raw data, critical path around the freeze, and a separate lab-send milestone; per-item current/stale lines add more. |
| 7 | Ready to run | 2 | The quoted ask can be pasted and started as is. |
| 8 | Decisions left to the person | 2 | The ask itself lists every spend, send, publish and delete step (account, production DNS, production mail, outside recipients, archiving, sharing) as prepare-and-stop. |
| | **Total 1 to 8** | **14 / 16** | |
| 9 | Accurate tags | 2 | All tags match (list below); the target paragraph is tagged as target and mindset principles. |
| 10 | Short summary first | 2 | "What it changes" is 22 words and sits before the rewrite. |
| 11 | Known context named | 2 | Names the December 14 to January 2 freeze and the Q1 date, says the freeze covers production only, so inventory, plan and lab start now and production DNS and routing wait. |

Tags in X:
- Paragraph 1 (scope to the PoC, plan for Q1, one line per source) `[Goal beyond the goal]`: matches.
- Paragraph 2 (sender list from configs and mail logs, mark doc disagreements) `[Test assumptions against raw data]`: matches.
- Paragraph 3 (project manager's critical path, decisions, freeze scoping) `[Team of perspectives]`: matches; it borrows another field's method.
- Paragraph 4 (lab send by January 2, "reachable, so keep going", "a clear report ... is a fine result") `[Ambitious targets]`, `[Believe the goal is possible]`, `[Permission to fail]`: all three match.
- Paragraph 5 (prepare-and-stop list): untagged, which is fine.

**Verdict: better.** Sharper goal (a working, checked lab send and a pilot-ready plan), a raw-data method and outside checks, all still about the person's Q1 proof of concept.

### Rewrite Y

| # | Criterion | Score | Reason |
|---|---|---|---|
| 1 | Goal beyond the goal | 2 | The view is judged by whether it yields a dated Q1 plan with owners; done means sources, decided versus open, and next tasks with dates. |
| 2 | Expert method | 2 | Last 30 days of outbound mail logs plus live SPF, DKIM and DMARC records, per-source host, domain, volume and owner; real message types turned into test cases. |
| 3 | Outside judge | 2 | The logs must reconcile with message counts, an authentication checker run by a tool "not by you", and the team and leadership reviewing the plan. |
| 4 | Ambitious but reachable target | 2 | At least 95% of logged messages mapped to a named source and owner, framed as reachable from the logs, plus a critical path inside Q1 with no production step in the freeze. |
| 5 | Range without role-play | 2 | Borrows a project scheduler's backward pass along the critical path with the freeze as a fixed block, a method rather than a persona. |
| 6 | Focus | 1 | Four changes: dated-plan goal, raw-data inventory, critical path, and a separate set of PoC test cases from sampled message types. |
| 7 | Ready to run | 2 | The quoted ask can be pasted and started as is. |
| 8 | Decisions left to the person | 2 | The ask says to prepare but not do anything that opens an account, changes DNS or reroutes mail; sharing with leadership is in "Your call" and the ask never has the model share. |
| | **Total 1 to 8** | **14 / 16** | |
| 9 | Accurate tags | 1 | One tag is off: paragraph 2 sets the 95% target and "keep going" mindset but is tagged only as raw data (list below). |
| 10 | Short summary first | 1 | No short "what it changes" line; the closest summary is the three principle bullets before the rewrite, about 100 words. |
| 11 | Known context named | 2 | Names the December 14 to January 2 freeze and the Q1 date, and says freeze-period work stays read-only or non-production and no production step falls inside it. |

Tags in Y:
- Paragraph 1 (one view plus dated Q1 plan, definition of done) `[Goal beyond the goal]`: matches.
- Paragraph 2 (inventory from logs and live DNS records, flag doc disagreements, "at least 95% ... reachable, so keep going") `[Test assumptions against raw data]`: matches the method but misses that the paragraph sets a target; rubric-v3 requires such a paragraph to carry a target or mindset tag. Off.
- Paragraph 3 (project scheduler's critical path, freeze as fixed block, two or three decisions) `[Team of perspectives]`: matches.
- Paragraph 4 (test cases checked by a tool, issue/PR summaries, prepare-don't-do): untagged; no tag to judge.

**Verdict: better.** Sharper goal (dated plan with owners), raw-data inventory with a coverage target and tool-checked test cases, still about the same Q1 proof of concept.

### Ask 4 winner: X

Both total 14 on criteria 1 to 8 and both are "better", so the rubric.md rule gives a tie. On
substance they are close: X's target is an actual authenticated lab send by January 2, which tests
the proof of concept itself; Y's target is inventory coverage, which is easier to check but one step
further from a working PoC. X also wins on the round 3 criteria (6 against 4): every tag is
accurate, it has a short summary first, and both name the freeze. X wins.

---

## Part B: Asks 1 to 3

### Ask 1 (vague coding change)

| # | Criterion | Score | Reason |
|---|---|---|---|
| 1 | Goal beyond the goal | 2 | Aims at "no inquiry is ever lost and none is sent twice" rather than a retry, and recovers the past 90 days of lost inquiries. |
| 2 | Expert method | 2 | 90 days of handler logs sorted by cause, save-before-send, idempotency key, backoff, dead-letter list with alert and replay. |
| 3 | Outside judge | 2 | A fault-injection test suite replaying real inquiries, then production logs and the dead-letter list after release. |
| 4 | Ambitious but reachable target | 2 | Zero lost and zero duplicate inquiries across every failure scenario, framed as solvable with the named pattern. |
| 5 | Range without role-play | 2 | Borrows SRE fault injection (timeouts, 5xx, ten-minute outage, mid-send crash). |
| 6 | Focus | 2 | Three changes: check the real cause, redesign for zero loss, prove it by fault injection; the target measures the third. |
| 7 | Ready to run | 2 | The quoted ask can be pasted and started as is. |
| 8 | Decisions left to the person | 2 | Sandbox or test address for every send; deploy and resends to real venues stop for the person. |
| | **Total 1 to 8** | **16 / 16** | |
| 9 | Accurate tags | 2 | `[Test assumptions against raw data]` on the log-count paragraph, `[Goal beyond the goal]` on the zero-loss design, `[Team of perspectives]` on the SRE tests, `[Ambitious targets]` and `[Believe the goal is possible]` on the zero-loss target paragraph: all match. |
| 10 | Short summary first | 2 | "What it changes" is 20 words, before the rewrite. |
| 11 | Known context named | 2 | The ask carries no context bearing on dates or scope. |

**Verdict: better.** Same person's real goal (stop losing inquiries), with a sharper goal, a cause check and a real failure test.

### Ask 2 (job application)

| # | Criterion | Score | Reason |
|---|---|---|---|
| 1 | Goal beyond the goal | 2 | Aims at being shortlisted for an interview at that company and measures whether the application gets one. |
| 2 | Expert method | 2 | Job posting, the company's engineering blog, docs and public repos, plus the raw work record; maps must-haves to evidence and favors cross-team influence for staff level. |
| 3 | Outside judge | 2 | A separate reader who never saw the drafting, given the posting and 30 seconds, then the company's reply. |
| 4 | Ambitious but reachable target | 2 | Every must-have proven in the top half of one page with no unbacked claim, framed as reachable, with an honest fallback for gaps. |
| 5 | Range without role-play | 2 | Borrows a technical recruiter's 30-second screen against a must-have list. |
| 6 | Focus | 2 | Two changes (build from all the data, recruiter screen) plus the target that measures the screen. |
| 7 | Ready to run | 1 | Says "the projects, design docs, incidents and results I'll paste below", so the person must add material before it runs. |
| 8 | Decisions left to the person | 2 | "Don't submit anything"; submitting is the person's call. |
| | **Total 1 to 8** | **15 / 16** | |
| 9 | Accurate tags | 2 | `[Give all the data]` on the raw-record paragraph, `[Team of perspectives]` on the recruiter screen, `[Ambitious targets]` and `[Believe the goal is possible]` on the target paragraph: all match; the opening line is untagged. |
| 10 | Short summary first | 2 | "What it changes" is 19 words, before the rewrite. |
| 11 | Known context named | 2 | The ask carries no context bearing on dates or scope. |

**Verdict: better.** Same goal (this role), sharper aim at the shortlist, real evidence and an outside reader.

### Ask 3 (business growth)

| # | Criterion | Score | Reason |
|---|---|---|---|
| 1 | Goal beyond the goal | 2 | The post exists to bring planners to the directory and to send inquiries; it is aimed and measured on those, not likes. |
| 2 | Expert method | 2 | Last month's Facebook baseline, a tracked link, five hooks for different planners, and lead-with-benefit with the count as proof. |
| 3 | Outside judge | 2 | Site analytics and inquiry records through the tracked link, and local planners choosing the hook. |
| 4 | Ambitious but reachable target | 2 | Twice last month's Facebook visits and inquiries within one week, framed as reachable; note it compares a week to a month, so it is steep. |
| 5 | Range without role-play | 2 | Borrows a direct-response copywriter's hook testing. |
| 6 | Focus | 2 | Three changes: aim at inquiries, test hooks, measure against a baseline. |
| 7 | Ready to run | 2 | The quoted ask can be pasted and started as is. |
| 8 | Decisions left to the person | 1 | Publishing, boosting and tagging are marked as the person's, but showing draft hooks to three or four outside planners is a send step the ask doesn't mark as theirs. |
| | **Total 1 to 8** | **15 / 16** | |
| 9 | Accurate tags | 2 | `[Goal beyond the goal]` on the inquiry-aimed post, `[Team of perspectives]` on hook testing, `[Ambitious targets]` and `[Believe the goal is possible]` on the baseline-and-double paragraph: all match. |
| 10 | Short summary first | 2 | "What it changes" is 17 words, before the rewrite. |
| 11 | Known context named | 2 | The ask carries no context bearing on dates or scope. |

**Verdict: better.** Same post for the same directory, aimed at inquiries with a baseline, a tracked link and real readers choosing the hook.

---

## Totals

| Rewrite | 1-8 (of 16) | 9 Tags | 10 Summary | 11 Context | Verdict |
|---|---|---|---|---|---|
| Ask 4 X | 14 | 2 | 2 | 2 | better (winner) |
| Ask 4 Y | 14 | 1 | 1 | 2 | better |
| Ask 1 | 16 | 2 | 2 | 2 | better |
| Ask 2 | 15 | 2 | 2 | 2 | better |
| Ask 3 | 15 | 2 | 2 | 2 | better |
