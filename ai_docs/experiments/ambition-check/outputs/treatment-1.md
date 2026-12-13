**The work, as a verb:** Making sure every inquiry a visitor sends through the directory reaches the venue, even while the email provider is failing.

**Principles that change it most:**
- Goal beyond the goal: the target moves from "retry the send" to "no inquiry is ever lost": the inquiry is saved before any email is tried, and is either delivered or flagged, never dropped.
- Deeper, not bigger: start from the handler code and the logs of the blips that lost inquiries, and use the practitioner's pattern for this (save first, idempotent sends, backoff, dead-letter) instead of a retry loop wrapped around the API call.
- Outside judge: a fault-injection test that makes the provider fail, time out and stall, plus a replay of real past inquiries, decides whether anything is lost, not the model's reading of its own code.

**Original ask:**
> Add a retry to the webhook handler in my event venue directory site so we stop losing inquiry emails when the email provider has a blip.

**Better ask:**
> Inquiries sent through my event venue directory site are getting lost when the email provider has a blip. The goal is that no inquiry is ever lost: each one is saved before any email is attempted, and ends up either delivered to the venue or clearly flagged for me, never silently dropped. [Goal beyond the goal]
>
> Before changing anything, read the webhook handler and the code path from form submit to email send, and the app and provider logs from the times inquiries went missing. Find out exactly where they were lost: whether the handler acknowledges before the send succeeds, whether the inquiry is stored anywhere before the send, whether the provider was down, slow or rejecting, and whether the provider already retries or offers an idempotency key. Tell me what you found before you design the fix. [Deeper, not bigger]
>
> Then build what an engineer who runs email delivery would build, using the database and background-task tooling this project already has rather than adding new infrastructure: write the inquiry to the database in the same step that accepts it (an outbox row with a status), send from that row with an idempotency key per inquiry so a retry can never email a venue twice, retry with exponential backoff and jitter for transient errors only, and after the last attempt mark it failed and notify me with enough detail to resend by hand. Acknowledge the webhook only once the inquiry is safely stored. Add nothing beyond what this needs: no dashboard, no new queue service. [Deeper, not bigger]
>
> Prove it with tests in the project's own test runner, against a fake email provider you can make fail on demand: provider down for a full 10 minutes, 30% of calls failing at random, calls that time out after the provider actually sent, and a process restart mid-retry. Replay a sample of real past inquiries from the logs through this harness as test cases. The target is 1,000 inquiries through those failure modes with zero lost and zero duplicate emails to venues. This is a solved problem in delivery systems and it is reachable here; keep going until the tests show it. [Outside judge]
>
> Prepare, but do not run: any database migration against production, the production deploy, and resending any inquiries you find were lost in the past. List those for me with what each will do.

**Measure:** Inquiries lost and duplicate emails sent across the 1,000-inquiry fault-injection run (target zero for both); after release, stored inquiries with no delivered or flagged status after one hour (target zero).
**Judge:** The fault-injection test suite and the replay of real past inquiries, run by the project's test runner; in production, a reconciliation of stored inquiries against the provider's own delivery events.

**Your call (one-time):**
- Running the outbox migration against the production database and deploying the change.
- Resending any past inquiries found lost in the logs to their venues (this emails venue owners).
