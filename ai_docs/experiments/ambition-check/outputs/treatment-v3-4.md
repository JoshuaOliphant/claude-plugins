**The work, as a verb:** Getting a working proof of concept for sending our outbound email through a managed cloud email service in Q1, by sorting scattered material into what we know, what we don't and what comes next.

**Principles that change it most:**
- Goal beyond the goal: the consolidated view exists to land the proof of concept in Q1, so it covers only what bears on that and ends in a plan.
- Test assumptions against raw data: builds the list of what sends outbound mail from configs and mail logs, not from what the docs say.
- Team of perspectives: borrows a project manager's critical path, so the plan is sequenced around the freeze and the Q1 date.

**Original ask:**
> We have a lot of repos, docs and notes scattered across various places at this point. Let's work toward a consolidated view of what is going on and what needs to happen, particularly for building out a proof of concept that moves our outbound email onto a managed cloud email service.

**What it changes:** Aims the view at a working Q1 proof of concept, checks docs against real configs and logs, and plans around the freeze.

**Better ask:**
> Our repos, docs and notes on outbound email are scattered. Pull together only what bears on a proof of concept that sends our outbound email through the managed cloud email service, and turn it into a plan for getting that proof of concept working and judged in Q1, which is when leadership wants it. For each repo, doc or note, give one line on what it is and whether it's current or stale, and wherever you cite an issue or pull request, say in a few words what it's for. [Goal beyond the goal]
>
> Don't trust the docs about what sends mail today. Build the list of systems that send outbound mail from the actual configs in the repos and from the mail logs, with rough volume for each, then mark where the docs disagree. [Test assumptions against raw data]
>
> Plan it the way a project manager does: lay out the steps on a critical path, mark which ones are blocked and by what, and name the three or four decisions that must be made to move forward, each with the case for and against. The production change freeze runs from December 14 to January 2; it covers production only, so the inventory, the plan and the lab setup start now, and anything that touches production DNS or production mail routing waits until after January 2. [Team of perspectives]
>
> The target is that by January 2 one non-production sender delivers test mail through the managed service with SPF, DKIM and DMARC all passing at a test inbox, and the plan has a production pilot ready to start the first week after the freeze. That's reachable, since the lab work isn't covered by the freeze, so keep going. If something blocks that date, a clear report of what blocked it and the next earliest date is a fine result. [Ambitious targets] [Believe the goal is possible] [Permission to fail]
>
> Prepare, but stop before doing, any of these: creating or paying for the managed service account, changing DNS on a production domain, routing any production mail, sending mail to anyone outside test inboxes, archiving or deleting old repos or docs, and sharing the plan beyond me.

**Measure:** Share of the senders found in configs and mail logs that the plan accounts for (target all); the date the lab send passes SPF, DKIM and DMARC.
**Judge:** The test inbox's message headers and an outside mail authentication checker, the mail logs for the sender list, and a teammate who runs the current mail setup reviewing the inventory.

**Your call (one-time):**
- Creating or paying for the managed cloud email service account.
- Changing DNS records on a production domain, after January 2.
- Routing any production mail through the managed service.
- Archiving or deleting stale repos or docs.
- Sharing the plan with leadership or the wider team.
