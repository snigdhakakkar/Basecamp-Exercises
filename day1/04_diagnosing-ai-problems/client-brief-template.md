# Client Brief — Meridian Support Pilot

*One page. Fill every line. This is what Priya takes to her leadership.*

*DRAFT — numbers are from the exercise scoreboard. Check the wording before it goes to Priya.*

---

**Client & pilot**
Meridian — an AI agent that triages and resolves customer support tickets (a coordinator routing to billing / technical / account specialists). Live 3 weeks; closing tickets that aren't actually resolved.

**What's actually breaking it**
The model is not the problem. The coordinator's instructions told it to hand each ticket to exactly one specialist, even when the customer raised two separate problems. On ticket T-4471 the customer had an SSO outage and a $2,000 charge after a downgrade. The agent fixed the SSO problem, then never looked at the charge, because the billing specialist was never called. It then reported the ticket as handled. Ticket T-4471 was never fully resolved, so the "resolved" the customer saw was wrong.

**The fix**
Two edits to one file, `system-prompt-coordinator.txt`. Step 5 now tells the coordinator to list every distinct problem in a ticket and call a specialist for each category that has one. The classification guide now says to route each problem to its own specialist, not to a single one. No change to the model, the specialist prompts, or the graders. We also cut the coordinator's tool list from 17 entries to 8 (`coordinator-tools.json`). The removed entries were duplicates or placeholders the agent never used. This didn't change the results.

**Proof**
- **Ticket T-4471 (the ticket Priya sent):** resolved in **0 of 5** trials before the fix, **5 of 5** after. Quality checks passed in every trial, including no false "resolved" claims.
- **Two tickets the fix was never tuned on:** T-4490 (technical + billing) and T-4503 (2FA reset + a request only a human can grant). Across all three tickets, the fix resolved **30 of 30** trials (10 per ticket) before the tool cleanup, and **15 of 15** (5 per ticket) after it. Both holdout tickets passed every trial.
- **Cost:** about **$0.09 per ticket trial**, against $0.085 before the fix. The fix adds a second specialist on multi-problem tickets, so the T-4471 cost rose to about $0.11. Averaged across the three tickets, cost stayed at about $0.09.

**What it would take**
Testing on real ticket data, not the exercise scenarios. The current scoreboard uses stub tools and three tickets, so the numbers show the fix works on these cases, not that it works across all of Meridian's traffic. Next: run the same scoreboard on 30–50 real closed tickets, add a check for the "resolved" claim against the actual billing record, and watch the escalation rate for a week. Target: resolution rate at least as good as a human baseline measured on the same tickets (we don't have that number yet), and cost per ticket no higher than today's.

**The objection we'll get**
"Why not just use a better model?" We tested it. The bigger model (`claude-advantage-assist`) resolved 0 of 5 on T-4471, the same as the current one, and it overclaimed more often. A stronger model follows bad instructions more faithfully, so a better model would repeat the same mistake. The fix was in the instructions and tool setup around the model, and the model stayed the same. Keep the current model.
