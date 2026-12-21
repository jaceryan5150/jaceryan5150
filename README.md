## Jace Ryan

**For me, it's about the work.**

Simple at its heart: a customer's system, process, or situation throws off a problem. I use my methods, my tools, and the relationship to get to a solution — and I build something that transfers, so it outlasts me.

The domain changes every time — oilfield dispatch, construction contract-risk, healthcare operations, security incident response. The move doesn't: get in close, find the real problem before anyone's named it — or call it plainly when there isn't one — solve it in production, and hand back something the team can run and extend without me.

A lot of that work is instrumentation — building the part of a system that proves what's real: a check that fails the build when the output is wrong, a test that throws out its own best-looking answer when it can't back it up, a readout that makes a system report honestly on its own state. That's a method, not the point. The point is the customer keeps the capability after I leave.

I came to engineering through neuroscience (BS, Baylor). Precision estimation and prediction-error gating — how the brain decides which signals to trust — are where my instinct for building systems that calibrate their own confidence, and say when they can't back a claim, comes from. The science is the source; the engineering is the deliverable.

### The receipt
One flagship engagement: I rebuilt an inherited Express/MongoDB dispatch monorepo into a clean **Fastify · Drizzle · PostgreSQL + React 19** platform as the forward-deployed engineer. ~2,025 of ~2,085 production commits (97%) over 8 months — 59 migrations, 527 test files, 28 built-in diagnostics you can query from a URL.

The work:

- A billing tripwire I ran in **shadow** first — measured against the real numbers before it was allowed to act — then armed only the part I'd verified. It surfaced a four-figure monthly under-billing leak.
- A matching engine that was attaching the wrong record on a single weak signal. I found it in production and rebuilt it to hold back any match it can't prove, gated behind photo proof.
- A run of ~287 mis-attributed proof-photo pushes over 11 weeks. I measured the real rate on the slice I could verify, shipped a detector for it and swept the full history, and said the number out loud.
- The platform's highest-stakes action — writing money into the client's billing system — arms only under a stack of default-off safety gates, is reversible by one switch, and runs live at ~240 writes a day.

Then I handed it over: a lineage review gate, an operator handbook, and 12 failure-mode runbooks — so the team runs it without me. The hand-back is the deliverable.

### Read it yourself — no NDA, no walkthrough
**→ [Full case studies: `jaceryan5150/portfolio`](https://github.com/jaceryan5150/portfolio)** — git-grounded and client-anonymized, across all five domains.

Three of these run on synthetic data and show the method in code you can execute right now:

| Repo | What it shows |
|------|------------|
| [**reconciliation-engine-demo**](https://github.com/jaceryan5150/reconciliation-engine-demo) | A reconciliation engine where a wrong match fails the build. `moneyscalar demo` → *"zero false promotes."* The system refuses to look right while being wrong. |
| [**authority-drift-demo**](https://github.com/jaceryan5150/authority-drift-demo) | A companion to the reconciliation engine for a quieter failure: an alias that was right when it was learned and silently went stale. The detector contests and demotes the stale authority instead of resolving it at face value. |
| [**causal-forensics-eval**](https://github.com/jaceryan5150/causal-forensics-eval) | A root-cause eval that kills its own best-looking findings — walks Pearl's ladder of causation, throws out the planted false leads, and keeps the real causes. |

More public work:

| Repo | What it is |
|------|------------|
| [**gone-phishing**](https://github.com/jaceryan5150/gone-phishing) | AI incident-response engine for MSPs — NIST 800-61 playbooks, bring-your-own-model, 2,000-incident scenario corpus + 60 tests. |
| [**confluence-engine**](https://github.com/jaceryan5150/confluence-engine) | Open-core futures analytics — Python · DuckDB · FastAPI · React (AGPL-3.0). |
| [**claude-harness-starter**](https://github.com/jaceryan5150/claude-harness-starter) | A minimal four-layer scaffold for running Claude Code as a solo developer. |

**Stack:** TypeScript · Python · Elixir/Phoenix · PostgreSQL · DuckDB

**Email:** cjryan5150@gmail.com
