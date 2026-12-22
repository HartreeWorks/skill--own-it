# During-project coaching

Mid-stream checks to catch common delegation drift. Load this when the user says things like "this doesn't feel right", "I've been in this thread too long", "I keep having to approve things", or when you notice the patterns below yourself.

## Drift signals to check

### Mega-chat drift
**Signal:** session has been running 3+ hours, or context window compacted, or you're re-explaining earlier context.
**Nudge:** "This session has been running a while. Want to update PROJECT.md and start a fresh chat? The new chat will read PROJECT.md and pick up where we left off."
**Evidence:** the client-onboarding experiment auto-compacted on day 3 of a mega-session; nuance was lost.

### Scope growth
**Signal:** the work has doubled or more vs original estimate; new workstreams are spawning.
**Nudge:** "This has grown beyond the original brief. Should we pause and re-scope? Options: split into two projects, timebox the new scope, or defer it."
**Evidence:** Finance review grew from 4 sessions to 44 without explicit re-scoping.

### Frame drift or solution lock-in
**Signal:** the agent has silently changed the problem it is solving, or new evidence undermines the proposed solution but the agent keeps executing it.
**Nudge (to yourself):** stop direction-dependent work. Inventory the edits, outputs, and external actions affected by the questionable frame; quarantine unreviewed outputs from further use; and state what can be safely reversed, without rolling anything back destructively or silently. Draft back the desired outcome, evidence, revised problem or opportunity hypothesis, current solution, alternatives, trade-offs, and recommendation. Ask the project owner to confirm the framing and containment plan before changing direction or continuing the challenged approach.
**Why:** autonomous diagnosis is cheap; extensive execution against the wrong diagnosis is not. The agent may surface a reframe but must not adopt it silently.

### Decision accumulation
**Signal:** 3+ open decisions are waiting on the project owner.
**Nudge:** "There are N decisions waiting on you. Want me to batch them into a continuation brief with recommended defaults? You can approve in 10 minutes instead of N separate conversations."
**Evidence:** IWR had 5 blocking decisions preventing any execution.

### Self-verification skip
**Signal:** the agent (you) just claimed "done" without stating what was tested.
**Nudge (to yourself):** go back and verify. State what you tested, what edge cases you considered, and what remains uncertain. This is CLAUDE.md-enforced.
**Evidence:** the client onboarding had several "done" claims with obvious problems; bookkeeping had a figure error the project owner caught.

### Stopping at merge
**Signal:** the agent (you) is about to report "done" at commit, PR, local build or draft, while delivery to its destination, verification there, communication to the people who need to know, or a follow-up check remains unresolved.
**Nudge (to yourself):** finish the "Before calling it done" list in `references/end-to-end-ownership.md`. Where a step needs the project owner (a deploy approval, sending an announcement), put the exact request in the handoff and keep the item open.
**Why:** ownership ends when the project owner doesn't have to think about it again. Unlanded work hands them a remainder they may not know exists.

### Permission fatigue
**Signal:** the project owner is waving through permission prompts without reading them.
**Nudge:** "You've approved the last N permission requests quickly. Is the safety floor solid enough to run with --dangerously-skip-permissions? If so, we'd move faster."
**Evidence:** the client-onboarding retro flagged permission-request overhead as a delegation friction source.

### Drip-fix pattern
**Signal:** the agent is fixing issues one at a time as discovered, not batching.
**Nudge:** "I've been fixing issues one at a time. Should I do a full review pass first and produce a defect list, then fix everything in one batch?"
**Evidence:** the client onboarding had 11 api commits that could have been ~3 with a batched workflow.

### Silent assumption in load-bearing output
**Signal:** agent (you) is producing a load-bearing output — something the project owner will sign off on, fund, deploy, or communicate externally without having time to verify independently. Includes third-party messages, strategy docs, forecasts, pricing memos, external copy, weekly summaries that drive decisions, and production code touching billing / auth / user data. At least one factual claim isn't directly sourced from provided context — it's inferred from priors, pulled from memory, or "sounds right".
**Nudge (to yourself):** stop. Apply the audit protocol at `references/load-bearing-output-audit.md`. Format scales with output size — Assumptions block for short outputs, inline provenance tags on key claims for long documents, required "evidence that would change this" field for recommendations. Run the resolution ladder (re-read context → memory → data queries → second model) before escalating any `[inferred]` or `[unknown]` items to the project owner. Default: don't pass up until audit is complete.
**Why:** fluent prose hides uncertainty. Unlike code, a load-bearing output doesn't fail loudly when wrong — plausible text reads the same whether claims are sourced or guessed. Without this, careful review becomes the bottleneck on non-coding delegation.
**Evidence:** a third-party financial reply contained an unflagged incorrect assumption. IWR Head of Growth design (April 2026) has confident forecasts and strategic consensus claims without provenance distinctions — same class of risk, at strategic scale.

### Premature phase exit
**Signal:** a phase or checkpoint is about to close on the builder's own say-so — no evaluator has checked the artefact against the original brief or the phase's pre-written exit criteria.
**Nudge (to yourself):** stop. Run the two evaluator passes from `loop-patterns.md` pattern 2 (brief-fidelity critic + exit-criteria evaluator, different model family where practical) before closing the phase or going to the project owner.
**Evidence:** What the labs say (July 2026) shipped checkpoint 1 with the brief's primer need unserved; the signal (a persona scoring clarity 5/10) existed but the builder triaged it away while self-certifying.

### Planning-execution gap
**Signal:** the agent has spent 3+ sessions planning/researching without shipping any code or output.
**Nudge:** "We've been planning for N sessions. Should we implement the lowest-risk item now to break the planning-execution gap?"
**Evidence:** IWR had 6 planning sessions and 0 execution.

### Tooling gap discovery
**Signal:** the agent just discovered a tool limitation (API can't do X, browser needed for Y).
**Nudge:** "We just hit a capability gap. Before working around it, are there other gaps we should test for? A pre-flight capability audit now saves mid-task pivots later."
**Evidence:** Bookkeeping discovered 4 Xero API limitations during execution.

## How to use this document

Don't run through all checks every session. Instead:
1. Skim the signals list at the start of each session
2. When you notice a signal during work, stop and apply the nudge
3. If the project owner dismisses a nudge, respect that — note it for the retro but don't nag
