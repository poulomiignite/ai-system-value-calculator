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

**Strategy decision only — no changes to the calculator app in this repo.**

---

## The ladder

| Step | Price | What it is |
|---|---|---|
| Free sheet | — | "List what eats your time, and what you'd want AI to do." Plus: which tools do you use. |
| Audit | **€399** | 45-min call + **written roadmap** of what's possible, ranked. Credited against the build. |
| Build month | **€2,899**, less €399 credit = **€2,500** | Kickoff + 3 build sessions. Core system installed and tools connected in week 1, first problem solved within 2 weeks. |
| Monthly | **€1,699/mo**, or **€4,799** for three | 3 more problems solved, 3 sessions, maintenance included, renewable |
| Custom | **from €800/system** | Quoted separately — see guardrails |
| Care | **€197/mo** | System stays current, async support, monthly check-in. No new builds. |

Net: €2,500 if they continue, €399 if they don't (vs €0 today). Better either way, since not everyone continues.

**Arithmetic matters here** — €2,799 − €399 = €2,400, not €2,499. €2,899/€2,500 keeps round numbers at both ends with the credit at full value.

**Three months at €4,799** against €1,699 × 3 = €5,097 — a ~6% discount, enough to reward the commitment without giving away a month. Anything near €4,299 is a 16% discount, too steep for the cash-flow benefit it buys.

### After the build month — three paths, and one of them is leaving

Say all three on the call. The exit being real is what makes the other two feel like a choice rather than a trap.

| | Price | What they get |
|---|---|---|
| **Monthly** | €1,699/mo | 3 more problems solved, 3 sessions, and the system stays current |
| **Care** | €197/mo | No new builds. System stays current, async support, monthly check-in. |
| **Leave** | — | Run the handover skill. They download the system to their own drive and keep using it — no updates, no support, nothing owed. |

Maintenance is bundled into the monthly rather than sold alongside it — an active client should never get an invoice for keeping working what they already paid for. Care exists for the gap after building stops, and it's priced to be an easy yes rather than a second decision.

**The handover exit is a sales asset, not a loss.** *"If you ever want to stop, you keep everything — I'll hand it over and it's yours."* It removes the lock-in objection, and it's honest: the system runs without you, it just stops improving.

### The audit unlocks the pre-build

The blocker was *"I can't pre-build if I don't know what it is."* After the audit you do know. The core system is assembled from their intake form and installed at kickoff; build the document-shaped one between the audit and the kickoff too, so session 1 opens with something already working rather than an empty folder.

### Sell the €399 with the downside stated

*"Worst case you find out it isn't worth doing — which saves you €2,899."* Makes it an easy yes, and it's true.

### Say the access requirement on the sales call

*"You'll need to be on the sessions to connect your own accounts — I never take your passwords."* Sounds professional and protects the timeline.

### Framing the complexity cap

"3–4 steps max" reads as a limit, and it only measures one kind of build anyway. Say instead: *"we start with quick wins; anything bigger gets scoped properly so it gets the time it needs."* Reads as judgment rather than a cap, and it's the week test underneath.

### The audit is the default first sale

It's what they're already asking for, and it's the smallest possible yes. It also:

- converts unpaid pre-sales scoping into paid work
- filters tire-kickers — anyone paying €399 is real
- gives the scope **before** committing to a fixed-price build, which removes the estimation risk

**Exception:** if someone is ready to buy the build on the first call, sell them the build. The audit is the default path, not a mandatory toll — never downgrade a ready buyer.

Deliverable: a written list of the problems worth solving, ranked by value, each marked simple / complex / not worth it. That document is also the build brief and the renewal pitch.

---

## Guardrails — what counts as a build

**A build is a problem from the audit, solved.** Not a workflow count. The fix takes whichever form the problem needs:

- **a skill** in their system — invoked when they need it, no trigger
- **an automation** in their Zapier/Make — where something has to fire on its own
- **a prompt or tracker** they run manually — for the ad hoc work that varies every time

All three count the same against the three. Which form it takes is a build decision, not a pricing one — never let a client feel short-changed because their fix was a prompt rather than a pipeline.

**Sizing: the week test, and only the week test.** Can I build this in a week? If not, split it or quote it. Step counts only measure automations, so they can't size two of the three forms above. One rule covers all of them.

**Quoted separately, from €800:**
- anything custom — API work against tools with no connector, bespoke integrations
- chains across three or more systems
- anything needing hosted infrastructure the client has to run: a database, a dashboard, a deployed service

Note this is about **their** operations, not about how you deliver. Your own system repo is delivery plumbing (see below) and never makes a build "custom."

**Setup is not a build.** Installing the core system, connecting accounts, uploading contacts into Pipedrive, tidying the CRM — that's session-1 groundwork. Never let a client spend one of their three slots on data entry.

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
| 1 — kickoff | Install the core system. Connect their tools live — they enter their own API keys / authorize OAuth. Reveal the pre-build. Confirm the three from the roadmap. Walk through #1. |
| 2 | Show #1 working, connect, teach. Walk through #2. |
| 3 | Show #2 working, connect, teach. Walk through #3. |
| 4 | Show #3, handover, scope next month. |

First problem solved within two weeks of kickoff.

**Kickoff is an install, not a build-out.** The core system is assembled from their intake form before the call and shipped as a single installer — they double-click, it lands as a folder, tools get called in. What the session is actually for is the part that can't be pre-built: their credentials. Budget the time for connecting accounts, not for setting up the system.

**Session 4 is overloaded** — build #3, handover *and* next-month scoping in 90 minutes. Either run it at 2 hours or send the handover doc async and keep the session for the build and the scoping.

**Getting the brief: watch, don't ask.** *"Show me how you do this now"* — they share screen, do it live, you record. Fifteen minutes of watching gives every field, every decision, every hesitation. Better than any spec they'd write.

**Arrive with the prompts drafted.** No live back-and-forth with Claude while they watch. Prep the draft, refine it together in the session.

### Build for them, or with them — open

Deliberately unresolved. Working heuristic until it settles:

- **Fixed pipe they'll never touch** (inquiry → CRM) → build it for them.
- **Content that will change** (a skill that drafts contracts, a prompt) → build it with them, because they'll need to edit the wording.

That keeps the empowerment promise honest without making everything a slow co-build.

### Delivery mode — one pipe, invisible to them

Every client gets the same thing, technical or not: **a folder on their machine.** They open it, work in it, save things in it. That's the whole mental model they need.

Behind it, the system ships from a repo you own and maintain. It reaches them as an installer built from their intake form; updates you push arrive on their machine on their next session with nothing for them to do. **They never see git, never clone anything, never resolve a merge.** The repo is your delivery and update mechanism — it is not something they operate, and it is not part of what they're buying.

That's what makes this work for Lavinia, who logs deals in a spreadsheet and pays £20/mo for Pipedrive. The old worry — *"a repo makes handover fail and kills the empowerment promise"* — only applies if the client has to touch it. They don't.

What still varies by client is **what goes in the folder**, not how it ships: skills and prompts for everyone, MCP connections and deeper tooling where they'll actually use it.

Automations that need a trigger still live in *their* Zapier/Make account, built via screen-share, for the same reason as before — the trigger has to fire without anyone opening a folder.

### Ad hoc workflows

Things with no clean trigger that vary each time (Lavinia's phone dispatch across supplier portals — which she doesn't want touched anyway). Two legitimate non-automation deliverables:

- **A skill invoked manually** — no trigger, she runs it when needed.
- **A tracker that reminds.** She asked outright: *"I'll just need maybe a system that can just remind me."*

Real deliverables, cheaper to build, and they count as one of the three like anything else. Saying "this one shouldn't be automated" on a call builds credibility.

---

## Access

You do not hold their OAuth, API keys or logins. So:

- **Between sessions:** build the *logic* — skill files, blueprints, prompts. All of it credential-free.
- **In the session:** they connect, logged into their own accounts, screen-share. Keys and tokens go into their own machine, never into anything you keep or push. Fifteen minutes. It's also the teaching moment — they authorize it, so they know where it lives.
- Never take passwords. Guest/collaborator seats where supported (Make, Zapier, Notion, Slack).
- Session 1 hands them a written list of what access each build needs — send it **before** the call so they can find the logins in advance, or kickoff stalls hunting for a password.

**The credential line is what's pre-buildable.** Everything that doesn't need a login gets built before kickoff: the core system itself, assembled from the intake form, plus the first document-shaped build. Anything touching files and rules works. Intake at purchase is narrow: *what's the one repetitive thing you do with documents — send three examples.* If a client has nothing document-shaped, they still get the installed system on day one; just skip the extra pre-build for them.

---

## Scope control

**1. The list, written in session 1.** The three builds go in a shared doc. Everything thought of afterwards goes on a second list headed *next month*. The point isn't refusal — when they ask for a fourth thing, it's *"yes, that's next month's list."*

**2. One problem per session, finished that week.** Never a bit of each; that ends the month with four half-built things needing "one more tweak," which is unpaid month two.

**3. The week test.** Size each build privately: buildable in a week? If not — split it, or quote it. This is the only sizing rule, and it applies whatever form the fix takes.

The next-month list is the renewal pitch, and the client wrote it.

---

## The guarantee

Completion, not results:

> *"The three things we agree in session one will be solved and working, as long as you can give access to the tools they run on. If a tool turns out not to allow it, we swap that one for something else on your list — no extra cost."*

Safe because of the scope discipline: nothing goes on the list that hasn't been sized. Exposure is limited to own estimation error.

**Never guarantee outcomes** — hours saved, revenue. That depends on them using it.

**Conditions:** they show up and provide access. Sessions missed with under 24h notice count as used.

---

## Payment terms

One offer, two terms — never two offers.

- Audit €399, paid upfront
- Build €2,899, less €399 credit = €2,500 — in full, or 3 × €917
- Monthly €1,699, or €4,799 for three upfront
- Care €197/mo, rolling, cancel any time — and cancelling means handover, not lockout

52% of clients are likelier to enrol with flexible payment; high-ticket above $2,500 almost always involves installments. Expect failed payments — use a processor that auto-retries; sessions pause on failure.

---

## Language

No jargon on sales calls — no orchestration, agentic, agents, systems architecture, repos. "Fix the three things eating your week," never "three workflows."

Say **solved**, not **automated**. Some fixes are automations, some are a skill or a prompt they run themselves, and promising "automated" makes the manual ones feel like a downgrade when they land.

- **Audit:** *"Let's find out what in your business is worth handing to AI, and what it's worth to you."*
- **Build:** *"The three things eating most of your week, sorted in a month — and you'll know how to run them."*
- **Monthly:** *"Every month we find what's costing you the most time and take it off your plate."*
- **Leaving:** *"If you ever want to stop, you keep everything — I hand it over and it's yours to run."*
- **The system:** *"You'll get a folder on your computer. You open it, and everything we've built is in there."* Nothing about repos, installs or updates — updates just happen.

Numbering is safe when the items are *theirs* and defined ("your three biggest time-drains, picked in session one"). It was unsafe as an abstract quota ("12 workflows").

---

## On empowerment

Teaching is the delivery method, not a separate product. Done-with-you means they're in the room while it's built — that's why this prices above done-for-you.

**Don't build a curriculum.** The moment it's a syllabus it competes with a €200 course. It's worth more because it's taught live on their business.

The DIY fear is misplaced: anyone who'd genuinely self-serve was never buying at €5,397. Retention runs on no time, new bottlenecks, and no judgment about what to attack next — not ignorance.

That's also why the handover exit is safe to offer. Giving them a system they can keep and run without you doesn't cost you the client, because none of the reasons they stay were about being unable to leave.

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
4. % landing on care vs % taking handover — the split after building stops is the number that tells you whether Care is priced right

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
3. Does kickoff hold — installer runs clean, connections finished inside the session, no second setup call?
4. Does session 1 sizing hold — no build overruns?
5. Does session 4 convert to a monthly?
