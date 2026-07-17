# Brief refinement

Patterns for checking the problem and then raising the abstraction level of delegation briefs. The goal is to find the minimum viable brief — the fewest words that produce the right outcome.

## Problem before solution

A solution-shaped brief can send a high-autonomy agent a long way in the wrong direction. Before refining the brief, separate:

- **Desired outcome** — what should become true?
- **Observed evidence** — what facts or symptoms indicate a problem?
- **Problem or opportunity hypothesis** — what does the agent think is causing the symptoms, or what opportunity is the project pursuing? Do not invent a pathology for opportunity-driven work.
- **Proposed solution** — what method, migration, feature, or intervention has been suggested?
- **Fixed constraints** — what is genuinely non-negotiable?
- **Credible alternatives** — what other approaches could achieve the outcome, and what are their trade-offs?
- **Authority to vary the method** — may the agent choose among alternatives, or only surface them for the project owner?

Analyse a prescribed method as a proposed solution, but treat an explicit imperative and an authoritative third-party specification as binding unless the project owner authorises variation. The agent may challenge the method at the gate; it may not silently substitute another. If the brief is ambiguous about whether a method is illustrative or binding, ask at the gate.

### Problem-framing gate

Default to running this gate for ambitious projects, even when the original brief sounds confident. If `loop-patterns.md` pattern 1 requires a BRIEF.md draft-back, include the framing below in that document and request one combined confirmation rather than creating a second checkpoint. Present:

1. The desired outcome
2. The evidence and problem or opportunity hypothesis
3. The proposed solution and credible alternatives
4. The recommendation, trade-offs, and main uncertainty
5. The fixed constraints and authority to vary the method

Wait for the project owner to confirm or correct the framing before direction-dependent work. While waiting, continue only a bounded invariant-work queue — work that remains useful under every plausible correction:

- Before the harness check: read supplied or local artefacts only.
- After the harness check: inspect systems read-only, inventory existing state, run bounded local feasibility tests, or prepare project-neutral checklists and environments.
- Keep framing investigation to the minimum needed for the checkpoint; default to at most 30 minutes unless the project owner authorised a deeper discovery phase.

Do not implement the proposed solution or an alternative, modify external or production state, send communications, spend money, deploy, perform bulk operations, or do work likely to be discarded after a plausible correction.

Skip the gate only when the brief already distinguishes the problem or opportunity from the solution **and** makes the method's status clear, the task is trivial and reversible, or the project owner explicitly waives it. If uncertain, run it. Once the project owner confirms the framing, do not reopen it without material new evidence. If such evidence appears, return to the gate rather than changing direction silently.

## The abstraction ladder

From most specific to most abstract:

1. **Step-by-step instructions** — "do X, then Y, then Z". Agent follows orders. No delegation.
2. **Outcome with method** — "achieve X by doing Y". Agent executes the method. Light delegation.
3. **Outcome only** — "achieve X". Agent chooses the method. Real delegation.
4. **Goal with template** — "achieve something like what we did for [past project]". Agent infers scope from the template. High-autonomy delegation.
5. **Goal only** — "make IWR grow 5x". Agent defines scope, method, and criteria. Maximum delegation.

Most people start at level 2 when they should start at 3–4.

## Examples from real experiments

**Bookkeeping (level 2 → effectively level 3):** the project owner's explicit brief was "handle my accountant's 37-item checklist" (level 2), but the single constraint "API first, Chrome fallback" (7 words) is what made it effectively level 3 — the agent chose its own method within that constraint. The rigidity of the spec eliminated the need for a detailed brief.

**Client onboarding (level 3 with template):** The 10 April kickoff pasted the Google Doc scope and toggled `/fast`. This was "achieve the outcome described in this doc" — level 3. The onboarding skill served as the implicit template (level 4), but the project owner didn't explicitly say "use the skill" — the agent found it.

**Financial review (level 3 → grew to level 2):** Started as "do a quarterly portfolio review" (level 3) but grew tentacles. By the time asset transactions were being executed, the day-by-day execution spec was level 1–2. The lesson: high-stakes sequential tasks pull the brief down the ladder, and that's correct — you don't want level 5 abstraction for financial transactions.

**IWR (level 5):** "Be the head of growth for IWR, achieve 5x MRR in 6 months." Maximum abstraction. The agent designed the strategy, pillars, and execution sequence. The problem: level 5 briefs need very strong harness infrastructure (scheduled execution, scope of authority, KPI dashboards) or they stall at planning.

## Refinement prompts

When the project owner gives a brief, try these pushes:

- "What if the brief were just: '[one sentence, level 4]'? Would the agent get close?"
- "Is there a past project this is similar to? If I said 'do it like we did [past project]', would that be enough?"
- "What's the one architectural constraint?" (One sentence that shapes the whole project. Not the brief — the constraint.)
- "What specifically can't the agent decide on its own?" (This reveals where the brief needs to stay low-abstraction.)

## When NOT to go higher

- **High-stakes sequential tasks** (trades, deploys, customer-facing communications): stay at level 2–3. Execution specs with scenario branches.
- **Novel domains** where the agent has no template to infer from: start at level 3, not 4–5, until a template emerges.
- **Time-critical work** where the project owner can't afford a wrong-path recovery: level 2–3 with tight checkpoints.

## The one-constraint pattern

The strongest finding across experiments: a single architectural constraint (7–15 words) is more powerful than a detailed brief. It shapes all downstream decisions without micromanaging.

- Bookkeeping: "API first, Chrome fallback"
- Client onboarding: "use the onboarding skill"
- Finance: "build a snapshot schema first, then analyse"
- IWR: "<1hr/week founder oversight" (constraint on the operating model, not the strategy)

Ask the project owner: "What's the one constraint for this project?"
