# Brief refinement

Patterns for raising the abstraction level of delegation briefs. The goal is to find the minimum viable brief — the fewest words that produce the right outcome.

## The abstraction ladder

From most specific to most abstract:

1. **Step-by-step instructions** — "do X, then Y, then Z". Agent follows orders. No delegation.
2. **Outcome with method** — "achieve X by doing Y". Agent executes the method. Light delegation.
3. **Outcome only** — "achieve X". Agent chooses the method. Real delegation.
4. **Goal with template** — "achieve something like what we did for [past project]". Agent infers scope from the template. Ambitious delegation.
5. **Goal only** — "make IWR grow 5x". Agent defines scope, method, and criteria. Maximum delegation.

Most people start at level 2 when they should start at 3–4.

## Examples from real experiments

**Bookkeeping (level 2 → effectively level 3):** Peter's explicit brief was "handle my accountant's 37-item checklist" (level 2), but the single constraint "API first, Chrome fallback" (7 words) is what made it effectively level 3 — the agent chose its own method within that constraint. The rigidity of the spec eliminated the need for a detailed brief.

**Client onboarding (level 3 with template):** The 10 April kickoff pasted the Google Doc scope and toggled `/fast`. This was "achieve the outcome described in this doc" — level 3. The onboarding skill served as the implicit template (level 4), but Peter didn't explicitly say "use the skill" — the agent found it.

**Finance (level 3 → grew to level 2):** Started as "do my quarterly portfolio review" (level 3) but grew tentacles. By the time stock options were being sold, the day-by-day execution spec (`sell-plan.md`) was level 1–2. The lesson: high-stakes sequential tasks pull the brief down the ladder, and that's correct — you don't want level 5 abstraction for share trades.

**IWR (level 5):** "Be the head of growth for IWR, achieve 5x MRR in 6 months." Maximum abstraction. The agent designed the strategy, pillars, and execution sequence. The problem: level 5 briefs need very strong harness infrastructure (scheduled execution, scope of authority, KPI dashboards) or they stall at planning.

## Refinement prompts

When Peter gives a brief, try these pushes:

- "What if the brief were just: '[one sentence, level 4]'? Would the agent get close?"
- "Is there a past project this is similar to? If I said 'do it like we did [past project]', would that be enough?"
- "What's the one architectural constraint?" (One sentence that shapes the whole project. Not the brief — the constraint.)
- "What specifically can't the agent decide on its own?" (This reveals where the brief needs to stay low-abstraction.)

## When NOT to go higher

- **High-stakes sequential tasks** (trades, deploys, customer-facing communications): stay at level 2–3. Execution specs with scenario branches.
- **Novel domains** where the agent has no template to infer from: start at level 3, not 4–5, until a template emerges.
- **Time-critical work** where Peter can't afford a wrong-path recovery: level 2–3 with tight checkpoints.

## The one-constraint pattern

The strongest finding across experiments: a single architectural constraint (7–15 words) is more powerful than a detailed brief. It shapes all downstream decisions without micromanaging.

- Bookkeeping: "API first, Chrome fallback"
- Client onboarding: "use the onboarding skill"
- Finance: "build a snapshot schema first, then analyse"
- IWR: "<1hr/week founder oversight" (constraint on the operating model, not the strategy)

Ask Peter: "What's the one constraint for this project?"
