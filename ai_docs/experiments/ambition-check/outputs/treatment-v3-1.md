**The work, as a verb:** Making sure every inquiry a visitor submits reaches the venue, even when the email provider fails.

**Principles that change it most:**
- Goal beyond the goal: aims at "no inquiry is ever lost", so a failed send is stored and recovered, not just retried a few times.
- Test assumptions against raw data: checks from the logs that provider blips are really why inquiries go missing before building the fix.
- Team of perspectives: borrows the SRE practice of fault injection, so the fix is proven against a failing provider instead of assumed.

**Original ask:**
> Add a retry to the webhook handler in my event venue directory site so we stop losing inquiry emails when the email provider has a blip.

**What it changes:** Aims at zero lost inquiries, checks the cause in the logs first, and proves the fix by injecting provider failures.

**Better ask:**
> Inquiries on my event venue directory site sometimes never reach the venue, and I think it's when the email provider has a blip. Before changing code, go through the handler's logs and the stored inquiries for the last 90 days and count how many inquiries never produced a successful send, then sort them by cause: provider errors, timeouts, crashes in the handler, bad addresses, or anything else. If provider blips aren't the main cause, tell me what is. [Test assumptions against raw data]
>
> The goal isn't a retry; it's that no inquiry is ever lost and none is sent twice. Save each inquiry before any send is attempted, send from that saved record with an idempotency key, retry with backoff for transient errors, and move anything still failing after the retries to a dead-letter list that alerts me and can be replayed. Then find the inquiries from the last 90 days that were lost and list them so they can be resent. [Goal beyond the goal]
>
> Prove it the way an SRE would: write tests that put a fake provider in front of the handler and make it time out, return 5xx errors, and go down for ten minutes, plus a test where the handler crashes mid-send. [Team of perspectives]
>
> Replay a sample of real past inquiries through those failure tests. The target is zero lost and zero duplicate inquiries across every scenario. This is solvable with the pattern above, so keep going until the tests pass. [Ambitious targets] [Believe the goal is possible]
>
> Use the provider's sandbox or a test address for every send. Prepare the deploy and the list of lost inquiries to resend, then stop and show me both before anything goes to production or to a real venue.

**Measure:** Count of lost or duplicated inquiries across the injected-failure tests (target zero); lost inquiries per month in production after the deploy, against the 90-day count.
**Judge:** The fault-injection test suite run against replayed real inquiries, and the production logs and dead-letter list after release.

**Your call (one-time):**
- Deploying the change to production.
- Resending the recovered lost inquiries to real venues.
