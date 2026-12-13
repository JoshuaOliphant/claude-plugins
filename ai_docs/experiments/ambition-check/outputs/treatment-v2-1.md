**The work, as a verb:** Making sure every inquiry a visitor sends through the directory reaches the venue, even while the email provider is failing.

**Principles that change it most:**
- Goal beyond the goal: aims at zero lost inquiries rather than one retry, so the inquiry is saved before the email goes out and a provider outage delays the email instead of dropping it.
- Use the tools experts use: proves the fix with fault injection in the project's own test runner, idempotency keys and the provider's delivery log, instead of a hand-checked retry loop.
- Team of perspectives: borrows the accountant's month-end reconciliation, matching every stored inquiry to a delivered email so a lost one shows up as a count that doesn't balance.

**Original ask:**
> Add a retry to the webhook handler in my event venue directory site so we stop losing inquiry emails when the email provider has a blip.

**Better ask:**
> Before changing anything, read the webhook handler, how an inquiry is stored (if it is stored at all) and how its email is sent, and the email provider's API docs on errors, rate limits and idempotency. Then pull the last 30 to 90 days of inquiry records and the provider's send and delivery log, and count how many inquiries never produced a delivered email. That count is the baseline, and it tells us whether provider blips are the whole story or whether some losses come from elsewhere (timeouts, bounces, the handler returning success before the send finished).
>
> The goal is that no inquiry is ever lost, not that a failed send gets tried again. Save the inquiry durably before any email goes out, so a provider outage delays the email instead of dropping it. Retry failed sends with exponential backoff and jitter, only on errors the provider marks as transient, and send each inquiry under an idempotency key so a retry never emails a venue twice. An inquiry that still fails after the retry window moves to a dead-letter state that alerts me, not to a log line nobody reads. [Goal beyond the goal]
>
> Prove it the way a reliability engineer would. Add tests in the project's own test runner that inject provider failures (timeouts, 5xx responses, 429 rate limits, a connection reset mid-send, the process dying between saving the inquiry and sending it) and assert that every inquiry ends up delivered exactly once or dead-lettered with an alert. Then replay a sample of real past inquiries, with personal details scrubbed, through the handler against a fake provider that fails at random. [Use the tools experts use]
>
> Add a daily reconciliation, the way an accountant closes the books: every stored inquiry must match a delivered message in the provider's log, and any unmatched inquiry is reported by id. Run it once over the historical window and give me the list of inquiries that were already lost. Do not resend them. [Team of perspectives]
>
> Target: zero lost and zero duplicate inquiries across the fault-injection tests and the replay, and a reconciliation that balances. Store first, send with idempotent retries, reconcile: this is a well-worn pattern and it is solvable in this codebase, so keep going until the suite is green rather than stopping at a retry that only covers short blips.

**Measure:** Inquiries stored minus inquiries delivered or dead-lettered (target 0) across the replay and, once live, in the daily reconciliation; duplicate emails per inquiry (target 0).
**Judge:** The fault-injection test suite and the email provider's own delivery log, compared through the reconciliation, not the model's reading of its own code.

**Your call (one-time):**
- Deploying the change to production.
- Running any migration that adds a table or column for saved or dead-lettered inquiries.
- Resending any past inquiries the reconciliation finds were lost, which emails venues.
