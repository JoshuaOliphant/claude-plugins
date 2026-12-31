**The work, as a verb:** Making sure every inquiry a visitor sends through the directory reaches the venue, even when the email provider fails.

**Principles that change it most:**
- Goal beyond the goal: aims at "no inquiry is ever lost" rather than one retry around one call.
- Test assumptions against raw data: checks from the logs that provider blips really are what loses inquiries before building for them.
- Team of perspectives: borrows the payments engineer's practice of durable, idempotent delivery with a daily reconciliation.

**Original ask:**
> Add a retry to the webhook handler in my event venue directory site so we stop losing inquiry emails when the email provider has a blip.

**What it changes:** Aims at zero lost inquiries, not a retry; confirms the cause from logs first; proves it with injected provider outages.

**Better ask:**
> Inquiry emails from my event venue directory site are getting lost, and I think it happens when the email provider has a blip while the webhook handler is sending. Before changing anything, pull the last 30 to 60 days of application logs, the webhook handler's records and the email provider's delivery logs, and match them inquiry by inquiry. Count how many inquiries never produced a delivered email and sort each one by cause (provider timeout or 5xx, our own exception, a duplicate, something else). If provider blips are not the main cause, tell me before going further. [Test assumptions against raw data]
>
> The goal is not a retry: it is that no inquiry a visitor submits is ever lost, whatever the provider does. Save every inquiry durably before any send is attempted, and treat the email as a job that is delivered at least once and recorded exactly once. [Goal beyond the goal]
>
> Do it the way payments engineers handle money that must not vanish: an outbox record written in the same transaction as the inquiry, an idempotency key per inquiry so a retried send can't email the venue twice, retries with exponential backoff and jitter, a dead-letter state after the retries run out with an alert to me, and a daily reconciliation that compares inquiries saved against emails the provider confirms delivered. [Team of perspectives]
>
> Target: zero lost and zero duplicated inquiries while the provider is failing every request for 15 minutes, and every inquiry from that window delivered within 5 minutes of the provider coming back. This is solvable with the outbox pattern; keep going until the test proves it. [Ambitious targets] [Believe the goal is possible]
>
> Prove it with an automated test that runs the handler against a fake email provider scripted to time out, return 5xx and drop connections on a schedule, using a sample of real past inquiries (personal details scrubbed) as the test inputs. Also list the inquiries from the log review that were lost, ready to resend, but do not resend them.

**Measure:** Inquiries saved versus emails confirmed delivered (lost and duplicated counts) under a scripted 15-minute provider outage, and the same reconciliation on live traffic for the first two weeks.
**Judge:** The fault-injection test suite against the fake provider, and the email provider's own delivery logs in the daily reconciliation.

**Your call (one-time):**
- Deploy the change, including the database migration that adds the outbox table, to production.
- Resend the past inquiries the log review found were lost (emails to venues can't be unsent).
