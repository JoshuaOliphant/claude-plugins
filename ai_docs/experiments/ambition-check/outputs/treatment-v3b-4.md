**The work, as a verb:** Turning scattered repos, docs and notes into one shared picture of where things stand and the critical path to a Q1 proof of concept of outbound email on a managed cloud email service.

**Principles that change it most:**
- Give all the data: builds the view from the repos, docs and notes themselves, with contradictions surfaced, not from anyone's summary.
- Pick the decisions that matter: ends in the few open decisions that block the proof of concept, each with the case for and against.
- Team of perspectives: borrows a program manager's critical-path schedule and a deliverability engineer's checklist for moving a sending domain.

**Original ask:**
> We have a lot of repos, docs and notes scattered across various places at this point. Let's work toward a consolidated view of what is going on and what needs to happen, particularly for building out a proof of concept that moves our outbound email onto a managed cloud email service.

**What it changes:** Builds from raw sources, ends in the blocking decisions, and plans the Q1 proof of concept by critical path around the freeze.

**Better ask:**
> Build a consolidated view of what is going on and what needs to happen for a proof of concept that moves our outbound email onto the managed cloud email service. Read the repos, docs and notes directly rather than relying on anyone's summary. For each item, record what it says, where it lives and how recent it is, and flag where two sources disagree or where something is assumed but nowhere written down. [Give all the data]
>
> Context: the production change freeze runs December 14 to January 2 and leadership wants the proof of concept in Q1. The freeze covers production only, so the consolidation, the design and any non-production work start now; production DNS records for the sending domain and any production traffic wait until January 3.
>
> Plan it the way a program manager and a deliverability engineer would together: a dependency graph with the critical path marked, and on it the steps a sending-domain move needs (account and sending limits, SPF, DKIM and DMARC alignment, bounce and complaint handling, a warm-up plan for volume). [Team of perspectives]
>
> Target: a critical path that finishes the proof of concept by the end of February, leaving March as slack inside Q1, with one real outbound mail stream from a non-production environment delivered through the managed service, passing SPF, DKIM and DMARC alignment and landing in the inbox at the major mailbox providers on seed accounts. That is reachable in the time left; keep going until the plan shows how. [Ambitious targets] [Believe the goal is possible]
>
> End with the three to five open decisions that block the critical path (for example which mail stream goes first and who owns the account), each with the case for and against, a recommendation and the date it must be made by to hold the schedule. [Pick the decisions that matter]

**Measure:** Every item in the view traces to a source, and the critical path's finish date against the end of Q1; for the proof of concept itself, authentication pass rate and inbox placement on seed accounts.
**Judge:** A teammate who didn't build the view checks a random sample of items against their sources; the received mail headers, seed-account placement and DMARC aggregate reports judge the proof of concept.

**Your call (one-time):**
- Sign up for the managed email service and accept any costs or terms.
- Change production DNS records for the sending domain (after the freeze ends January 2).
- Send any mail through the managed service from a production domain.
- Share the consolidated view with leadership.
