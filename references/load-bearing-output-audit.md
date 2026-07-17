# Load-bearing output audit

A **load-bearing output** is one the project owner will sign off on, spend money based on, deploy, communicate externally, or treat as a decision input — without having the time or tools to verify independently. Routine drafts and intermediate working documents are exempt.

Coding delegation has a natural failure loop: unjustified assumptions usually cause code to fail, and the agent notices and self-corrects automatically. Non-coding delegation doesn't — fluent prose reads the same whether claims are sourced or guessed. Without an explicit protocol, careful review of every output becomes the bottleneck on non-coding delegation.

## When this applies

**Triggers (narrow, not continuous):**
- Emails, letters, forms, or messages going to a third party (accountant, client, supplier, regulator)
- Strategy documents, pillar plans, recommendations the project owner will approve or fund
- Forecasts, pricing proposals, channel allocation, or other quantitative calls
- Copy to be published externally (landing pages, ads, blog posts)
- Weekly/monthly summaries that drive the project owner's decisions without them re-reading sources
- Code changes to production systems touching billing, user data, or external integrations

**Not triggered by:**
- Exploratory drafts the project owner will edit
- Intermediate research notes
- Local experiments, throwaway scripts
- Outputs consumed only by the agent itself

## Audit format by output size

### Short output (email, Slack, form reply)

Attach an **Assumptions** block alongside the draft. Every factual claim not directly pulled from provided context is tagged:

- **verified** — [cite source]
- **inferred** — project-owner confirmation needed
- **unknown** — need to ask before sending

Default: don't send until the project owner confirms the block. For `unknown` items, resolve before drafting further — don't fill the gap with a plausible guess.

### Long document (strategy doc, pillar, pricing memo)

Use **inline provenance tags** on load-bearing claims:

- `[source: <doc or §>]` — claim pulled from a specific document
- `[data: <query>]` — claim from a tool call (SQL, API, dashboard)
- `[inferred]` — reasoning from priors; claim isn't directly grounded
- `[consensus: N/M]` — from multi-model agreement; specify N/M, caveat that models may share priors
- `[unknown]` — no grounding; flagged for resolution

Example:
> "Competitors in this space charge $8–12/user [source: pillars/02-b2b-sales.md §4], supporting pricing at the lower end [inferred]. Current team customers pay $2–4/user [data: billing export 2026-04]."

Add a short summary at the top or end listing all `[inferred]` and `[unknown]` tags, so the project owner can scan for them rather than reading the whole document adversarially.

### Recommendation or decision proposal

Required fields:

- **Recommendation** — the proposed action
- **Basis** — source / data / inferred / consensus, with specifics
- **Confidence** — low / medium / high (if basis is "model prior" alone, default to low)
- **Evidence that would change this recommendation** — what you'd need to see to update. If the answer is "nothing I can think of", that's a calibration smell; re-examine.

## Resolution ladder

Before escalating an `[inferred]` or `[unknown]` claim to the project owner, try in order (~5 min per claim):

1. **Re-read provided context more carefully** — the fact is often there and wasn't indexed on first read. Free.
2. **Check project `MEMORY.md`, CLAUDE.md, past call notes** — cheap.
3. **Query accessible data** — SQL, `gog gmail search`, `gdoc pull`, calendar, WhatsApp bridge, Granola summaries.
4. **Ask a second model** whether the fact is inferable from the same context (catches obvious-in-hindsight misses).
5. **Only then escalate to the project owner** — with a specific question, not a generic "please confirm".

The goal is to reduce what reaches the project owner's eyeballs, not just to flag more. Most uncertainty is resolvable; the ladder makes the agent resolve it before asking.

## Adversarial review checkpoints

Multi-model adversarial review fires at specific checkpoints, not continuously (avoids zig-zagging). Trigger rules:

- Before any strategic pivot reaches the project owner for approval

- Before any piece of deployed code touching billing, auth, or user data

- Before any ad copy or external landing page goes live

Use a sharpened prompt, not generic review: *"Find the claim in this document that has the weakest evidentiary support. What would you need to see to believe it?"* Existing tools: the `codex:rescue` skill/agent, `ask-many-models`, `best-of-n`.

## Calibration feedback loop

For autonomous-employee delegation, the calibration loop is what gives strategic work something analogous to failing tests. In the decision journal, every approved decision gets a follow-up entry at 30/60/90 days:

- **Predicted outcome:** [what the agent claimed]
- **Actual outcome:** [what happened]
- **Calibration note:** [systematic bias to correct — e.g., "MRR forecasts run ~3x optimistic"]

Over six months this produces a track record future recommendations can cite: "Note: past MRR forecasts in this project have run 3x optimistic; discount accordingly."

## Why this matters

Without this protocol, non-coding delegation has no failure loop. The project owner's review becomes the only check on claim quality, which defeats <1hr/week oversight. The protocol shifts the burden from "the project owner verifies every claim" to "agent surfaces claims that need verification and resolves what it can before escalating".
