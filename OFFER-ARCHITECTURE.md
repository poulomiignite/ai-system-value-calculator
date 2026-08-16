# Offer Architecture — audit → build month → monthly

## Context

Two offers were being presented side by side on discovery calls (€2,499 for 3 workflows, €5,397 for ~12). Prospects stalled on the comparison, not the price.

The Lavinia Maisey call (14 Aug, 91 min) confirms it, verbatim:

> *"Because you were going over it quite quickly. I don't think I still fully understand what each one includes."*
> *"Do I just go for the first month and then pay a bit more if I change my mind to add it on, or go for the [three months]?"*

That's a clarity problem, not a price problem. She also said *"this is really interesting and I think definitely will help me"* and *"the thing for me to go away and think about is how long I'd need you."*

Second pattern across Lavinia, Sophie and James: they don't know **where to start** or **what's even possible**, so they want another conversation before committing — which currently means ~2 hours of unpaid scoping per prospect.

Also worth noting: talk ratio on the Lavinia call was ~1,140 lines to 456 — about 70% of the call. Leaving more room is part of the fix.

Goals: one decision at a time, get paid for scoping, and never quote a fixed price on work that hasn't been sized.

**Strategy decision only — no repo changes.**

---

## The ladder

| Step | Price | What it is |
|---|---|---|
| Free sheet | — | "List what eats your time, and what you'd want AI to do." Plus: which tools do you use. |
| Audit | **€399** | 45-min call + **written roadmap** of what's possible, ranked. Credited against the build. |
| Build month | **€2,899**, less €399 credit = **€2,500** | Kickoff + 3 build sessions. Setup and connections in week 1, first system live within 2 weeks. |
| Monthly | **€1,599/mo**, or **€4,499** for three | 3 more automations, 3 sessions, renewable |
| Custom | **from €800/system** | Quoted separately — see guardrails |
| Care | **€297/mo** | Maintenance, async, monthly check-in, after building stops |

Net: €2,500 if they continue, €399 if they don't (vs €0 today). Better either way, since not everyone continues.

**Arithmetic matters here** — €2,799 − €399 = €2,400, not €2,499. €2,899/€2,500 keeps round numbers at both ends with the credit at full value.

**Three months at €4,499** against €1,599 × 3 = €4,797. €3,999 would be a 17% discount — too steep for the cash-flow benefit it buys.

### The audit unlocks the pre-build

The blocker was *"I can't pre-build if I don't know what it is."* After the audit you do know. Build the document-shaped one between the audit and the kickoff, and open session 1 with something already working.

### Sell the €399 with the downside stated

*"Worst case you find out it isn't worth doing — which saves you €2,899."* Makes it an easy yes, and it's true.

### Say the access requirement on the sales call

*"You'll need to be on the sessions to connect your own accounts — I never take your passwords."* Sounds professional and protects the timeline.

### Framing the complexity cap

"3–4 steps max" reads as a limit. Say instead: *"we start with quick wins; anything bigger gets scoped properly so it gets the time it needs."* Same rule, reads as judgment rather than a cap.

### The audit is the default first sale

It's what they're already asking for, and it's the smallest possible yes. It also:

- converts unpaid pre-sales scoping into paid work
- filters tire-kickers — anyone paying €399 is real
- gives the scope **before** committing to a fixed-price build, which removes the estimation risk

**Exception:** if someone is ready to buy the build on the first call, sell them the build. The audit is the default path, not a mandatory toll — never downgrade a ready buyer.

Deliverable: a written list of what can be automated, ranked by value, each marked simple / complex / not worth it. That document is also the build brief and the renewal pitch.

---

## Guardrails — what counts as a build

The single most important operational rule. From the Lavinia call: *"as long as it's more than three steps, it's more complex."*

**Inside the price (entry three, and the €1,599 three):**
- up to ~3–4 steps
- tools with existing connectors
- one trigger, no branching logic

**Quoted separately, from €800:**
- more than 4 steps, or branching/conditional logic
- chains across three or more systems
- tools with no connector — API work
- anything needing a database, repo, dashboard or deployment

**Setup is not a build.** Uploading contacts into Pipedrive, connecting accounts, tidying the CRM — that's session-1 groundwork. Never let a client spend one of their three slots on data entry.

### Pick easiest wins first, not highest value

Rank the roadmap by value, then **filter by buildability, and take the top three that pass.** Not the three most valuable.

Rationale: if you get stuck on a build, they don't get the result, and they don't continue. The job of month one is month two. Momentum beats magnitude.

Applied to Lavinia:
- Inquiry → Pipedrive deal + follow-up task on a fixed cadence — high value, ~3 steps. **In.**
- VAT receipts sorted from folders — she said *"even that would be brilliant."* File-based. **In**, and this is the pre-build.
- Contract → DocuSign → FreeAgent invoice — three systems chained. High value but **complex: quote separately.**
- Monthly customer check-in — draft only, never auto-send. She was firm: *"I wouldn't want anything AI contacting my customers."*

---

## Delivery rhythm

Confirmed pattern: **clarify steps in one session → next session shows it working → clarify steps for the one after.** You always leave a session holding the brief for what you build that week. Nothing is built on a guess.

| Session | Content |
|---|---|
| 1 — kickoff | Setup and tool connections. Reveal the pre-build. Confirm the three from the roadmap. Walk through #1. |
| 2 | Show #1 working, connect, teach. Walk through #2. |
| 3 | Show #2 working, connect, teach. Walk through #3. |
| 4 | Show #3, handover, scope next month. |

First system live within two weeks of kickoff.

**Session 4 is overloaded** — build #3, handover *and* next-month scoping in 90 minutes. Either run it at 2 hours or send the handover doc async and keep the session for the build and the scoping.

**Getting the brief: watch, don't ask.** *"Show me how you do this now"* — they share screen, do it live, you record. Fifteen minutes of watching gives every field, every decision, every hesitation. Better than any spec they'd write.

**Arrive with the prompts drafted.** No live back-and-forth with Claude while they watch. Prep the draft, refine it together in the session.

### Build for them, or with them — open

Deliberately unresolved. Working heuristic until it settles:

- **Fixed pipe they'll never touch** (inquiry → CRM) → build it for them.
- **Content that will change** (a skill that drafts contracts, a prompt) → build it with them, because they'll need to edit the wording.

That keeps the empowerment promise honest without making everything a slow co-build.

### Delivery mode by client, not by habit

- **Non-technical (most of them, incl. Lavinia):** skill uploaded to their Claude account; automations built in *their* Zapier/Make account via screen-share. **No GitHub.** Lavinia logs deals in a spreadsheet and pays £20/mo for Pipedrive — a repo makes handover fail and kills the empowerment promise.
- **Technical:** repo, MCP, the works.

### Ad hoc workflows

Things with no clean trigger that vary each time (Lavinia's phone dispatch across supplier portals — which she doesn't want touched anyway). Two legitimate non-automation deliverables:

- **A skill invoked manually** — no trigger, she runs it when needed.
- **A tracker that reminds.** She asked outright: *"I'll just need maybe a system that can just remind me."*

Real deliverables, cheaper to build. Saying "this one shouldn't be automated" on a call builds credibility.

---

## Access

You will not have their OAuth, API keys or logins. So:

- **Between sessions:** build the *logic* — skill files, blueprints, prompts.
- **In the session:** they import and connect, logged into their own accounts, screen-share. Fifteen minutes. It's also the teaching moment — they authorize it, so they know where it lives.
- Never take passwords. Guest/collaborator seats where supported (Make, Zapier, Notion, Slack).
- Session 1 hands them a written list of what access each build needs.

**Pre-build = the document-shaped one.** Can't pre-build an integration without credentials, but anything touching files and rules works. Intake at purchase is narrow: *what's the one repetitive thing you do with documents — send three examples.* If a client has nothing document-shaped, skip the pre-build for them.

---

## Scope control

**1. The list, written in session 1.** The three builds go in a shared doc. Everything thought of afterwards goes on a second list headed *next month*. The point isn't refusal — when they ask for a fourth thing, it's *"yes, that's next month's list."*

**2. One system per session, finished that week.** Never a bit of each; that ends the month with four half-built things needing "one more tweak," which is unpaid month two.

**3. The week test.** Size each build privately: buildable in a week? If not — split it, or quote it.

The next-month list is the renewal pitch, and the client wrote it.

---

## The guarantee

Completion, not results:

> *"The three systems we agree in session one will be live and working, as long as you can give access to the tools they run on. If a tool turns out not to allow it, we swap that build for something else on your list — no extra cost."*

Safe because of the scope discipline: nothing goes on the list that hasn't been sized. Exposure is limited to own estimation error.

**Never guarantee outcomes** — hours saved, revenue. That depends on them using it.

**Conditions:** they show up and provide access. Sessions missed with under 24h notice count as used.

---

## Payment terms

One offer, two terms — never two offers.

- Audit €399, paid upfront
- Build €2,899, less €399 credit = €2,500 — in full, or 3 × €917
- Monthly €1,599, or €4,499 for three upfront

52% of clients are likelier to enrol with flexible payment; high-ticket above $2,500 almost always involves installments. Expect failed payments — use a processor that auto-retries; sessions pause on failure.

---

## Language

No jargon on sales calls — no orchestration, agentic, agents, systems architecture. "Automate three things," never "three workflows."

- **Audit:** *"Let's find out what in your business can actually be automated, and what it's worth."*
- **Build:** *"The three things eating most of your week, automated in a month — and you'll know how to run them."*
- **Monthly:** *"Every month we find what's costing you the most time and get AI doing it."*

Numbering is safe when the items are *theirs* and defined ("your three biggest time-drains, picked in session one"). It was unsafe as an abstract quota ("12 workflows").

---

## On empowerment

Teaching is the delivery method, not a separate product. Done-with-you means they're in the room while it's built — that's why this prices above done-for-you.

**Don't build a curriculum.** The moment it's a syllabus it competes with a €200 course. It's worth more because it's taught live on their business.

The DIY fear is misplaced: anyone who'd genuinely self-serve was never buying at €5,397. Retention runs on no time, new bottlenecks, and no judgment about what to attack next — not ignorance.

---

## Who this is for

€2,899 works for a solopreneur at €100k+ or billing €75+/hour. Below that it's painful no matter the design. **Best buyer:** at the hiring threshold, turning away work, weighing a VA — they've already mentally committed €1,500–2,500/month, which makes this cheap by comparison. Lavinia priced it herself: *"two more mobile deals a week, which would pay for this."*

Don't discount below the line. €1,499 halves revenue and buys the hardest clients.

---

## Why this shape (research)

- Three months is the most common package length; 1:1 packages run $1,500 entry to $10,000+ established.
- Price scales with **depth of access and specificity of outcome, not duration** — a short container is not a cheap one.
- **Retention is won or lost in the first four to six sessions**, and the renewal conversation belongs in the final weeks — hence session 4 carrying it.
- Continuation offers are deliberately priced below the flagship. Paid low-ticket entry points (the audit) filter buyers and raise close rates on the main offer.

Sources: [Paperbell — packages](https://paperbell.com/blog/high-end-coaching-packages/) · [Paperbell — 2026 benchmarks](https://paperbell.com/blog/how-to-price-your-coaching-services/) · [Paperbell — payment plans](https://paperbell.com/blog/offer-payment-plans-to-customers/) · [Zanfia — retention](https://zanfia.com/blog/coaching-client-retention-systems-to-keep-clients-longer-2026/) · [PayFunnels — plans vs PIF](https://www.payfunnels.com/coaching-payment-plans-vs-pay-in-full/)

---

## Forecasting

Rolling months aren't guaranteed, but neither are packages — a 3-month container just relocates the uncertainty. Forecastability comes from **cohort averages**. Track from client one:

1. Audit → build conversion
2. Build → monthly attach rate
3. Average months per client
4. % landing on care

~10 clients gives a real model.

---

## Open

- **Build-for-them vs build-with-them** — deliberately unresolved; heuristic above until real sessions settle it.
- **Audit as default vs straight to €2,899** — test the audit on the next few calls. Lavinia's 24 Aug follow-up is the obvious first test: it's already scheduled as free scoping.

---

## Deferred — calculator

`index.html:396` hardcodes `BUILD = 5997`; `5397/index.html:396` uses `5397`. Figure also appears at `index.html:376`, `:487`, and the running-cost footnote `:388`.

With €2,899 as the lead offer, ROI on a call should run against that — a materially stronger payback. Mirror the existing variant pattern: a `2899/` folder alongside `5397/`.

**After** the framing is tested on 2–3 live calls.

## Verification

No code to test. The next few calls are the test:

1. Does the €399 audit close on the first call without deliberation?
2. Does the roadmap convert to the build?
3. Does session 1 sizing hold — no build overruns?
4. Does session 4 convert to a monthly?
