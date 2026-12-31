**The work, as a verb:** turning scattered repos, docs and notes into a sequenced plan that gets real outbound email flowing through a managed cloud email service in Q1.

**Principles that change it most:**
- Goal beyond the goal: aims at a working proof of concept, real mail sent through the managed service in Q1, not at a status view.
- Give all the data: builds the picture from the repos, mail config, DNS and mail logs themselves, not from the docs and notes that summarize them.
- Team of perspectives: borrows a project planner's critical path, worked back from the Q1 date and around the change freeze.

**Original ask:**
> We have a lot of repos, docs and notes scattered across various places at this point. Let's work toward a consolidated view of what is going on and what needs to happen, particularly for building out a proof of concept that moves our outbound email onto a managed cloud email service.

**What it changes:** Aims at real mail through the managed service in Q1; builds from raw configs and logs; plans by critical path around the freeze.

**Better ask:**
> The consolidated view exists to get one thing done: a proof of concept in which real outbound email from one of our systems goes through [managed cloud email service], authenticated and delivered, in Q1 as leadership wants. Build the view only as far as it serves that. [Goal beyond the goal]
>
> Build the picture from the source, not the summaries: the repos and their mail configuration (MTA and relay settings, which apps send mail and how), the DNS records for our sending domains (SPF, DKIM, DMARC), and a month of outbound mail logs for volume, bounce and complaint rates by sender. Use the docs and notes to explain what the code shows, and flag where they disagree with it. The result is one page: every system that sends mail, how it sends today, and what moving it would take. [Give all the data]
>
> Plan the way a project planner does: work back from the Q1 deadline and lay out the critical path, with the steps that gate the rest (provider account and sandbox, domain verification, DKIM keys, a non-production sender wired up, one low-risk production stream) and their lead times. The production change freeze runs December 14 to January 2 and covers production only, so the inventory, the sandbox and a non-production test sender start now, and any production DNS change or traffic shift is scheduled for after January 2. [Team of perspectives]
>
> Target: by January 9, a non-production sender delivers test mail through the managed service with SPF, DKIM and DMARC all passing; by the end of February, one low-risk production stream sends through it with bounce and complaint rates no worse than the baseline measured from our own logs. This is solvable on this timeline. If a step can't make its date, a clear report of which one and why is a fine result. [Ambitious targets] [Believe the goal is possible] [Permission to fail]
>
> Check against things you didn't write: the authentication results in the headers of received test mail, the provider's delivery and bounce reports, and the baseline from our logs. Prepare each production step and stop there; I'll decide on each. [Outside judge]

**Measure:** the date the first production message goes through the managed service with SPF, DKIM and DMARC passing, against the Q1 deadline; bounce and complaint rates for the moved stream against the current baseline.
**Judge:** authentication results in received message headers, the provider's delivery and bounce reports, and our own mail-log baseline; leadership's Q1 review of the proof of concept.

**Your call (one-time):**
- Opening a paid account or signing a contract with the managed email provider.
- Changing production DNS for the sending domains (SPF, DKIM, DMARC), after January 2.
- Moving any production mail stream onto the service (sends to real recipients; a production change).
