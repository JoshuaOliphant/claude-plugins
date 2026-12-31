**The work, as a verb:** making sure every inquiry a visitor submits reaches the venue, even when the email provider fails for minutes at a time.

**Principles that change it most:**
- Goal beyond the goal: aims at zero lost inquiries, not at one retry call.
- Test assumptions against raw data: checks that provider blips are really what loses inquiries before building the fix around them.
- Team of perspectives: borrows an accountant's reconciliation, so every stored inquiry is matched to exactly one delivered email.

**Original ask:**
> Add a retry to the webhook handler in my event venue directory site so we stop losing inquiry emails when the email provider has a blip.

**What it changes:** Aims at zero lost inquiries, not a retry; checks the cause in the logs first; reconciles inquiries against deliveries like an accountant.

**Better ask:**
> The goal is that no inquiry submitted on my event venue directory site is ever lost, whatever the email provider does. A retry in the webhook handler may be one piece of that; it isn't the goal. [Goal beyond the goal]
>
> Before changing code, find out how inquiries are actually being lost. Pull the last 90 days of stored inquiries, the webhook handler's logs and the provider's send and error logs, and count inquiries that never produced a delivered email. Sort each by cause: provider errors or timeouts, handler crashes, inquiries never saved, or something else. If provider blips aren't the main cause, say so and fix the main one. [Test assumptions against raw data]
>
> Build it the way an engineer who owns a payment flow would: save the inquiry before any email is attempted, send from that saved record with backoff and jitter, use an idempotency key so a retry never sends twice, and park sends that keep failing where they raise an alert instead of vanishing. [Deeper, not bigger]
>
> Add a daily reconciliation the way an accountant balances a ledger: every inquiry saved that day matches exactly one delivered email in the provider's log, and any that don't are listed and alerted on. [Team of perspectives]
>
> Target: zero lost and zero duplicated inquiries through a simulated one-hour provider outage, and through a replay of last month's real inquiries against a fake provider that fails at random. This is solvable with the design above; keep going until the tests show it. [Ambitious targets] [Believe the goal is possible]
>
> Prove it with a fault-injection test you run against that fake provider, not by reading the code. Stop at a branch that passes it; the production deploy, any schema migration and resending inquiries found lost are my decisions. [Outside judge]

**Measure:** inquiries per month that were stored but never delivered, from the reconciliation (baseline from the last 90 days, target zero); duplicate emails sent.
**Judge:** a fault-injection test suite against a failing fake provider, and the provider's own delivery log reconciled against the inquiry database.

**Your call (one-time):**
- Deploying the change to production.
- Running the schema migration for the saved-send records.
- Resending inquiries found lost in the last 90 days (emails go to venues).
