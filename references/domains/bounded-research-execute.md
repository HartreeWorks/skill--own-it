# Domain: bounded research-then-execute

**Source experiment:** Personal finance review Q1 2026. Full retro at `/Users/ph/Documents/Projects/ai-wow/work/ambitious-delegation/personal-finance-q1-2026/retro.md`.

## When this shape applies

Clear initial deliverable (quarterly review, market analysis, one-shot audit), a research phase followed by an action phase, handling sensitive or private data. The scope is bounded at kickoff but commonly grows as discoveries are made.

## Key success factors

1. **Schema/structure as the forcing function.** Design a canonical data schema early — it forces rigorous collection and becomes the foundation for dashboards, comparisons, and skills. Finance: snapshot JSON schema was frozen early, enabling the viewer dashboard and Q-over-Q comparison.
2. **Multi-LLM ensemble for high-stakes decisions.** Query 3–7 models with identical prompts. Use the research folder structure (`prompt.md` → `individual/` → `results.md`). Act on convergence; flag divergence.
3. **Day-by-day execution spec for high-stakes sequences.** When the research phase produces an actionable plan with real-world consequences (trades, deploys, customer actions), write a dated spec with scenario branches and pre-committed decision rules. This removes emotion from execution.
4. **Dashboard for complex state.** When tracking 10+ data points over time, build a visual dashboard rather than relying on markdown tables.
5. **Living README as session bridge.** A 100–200 line README with "how to continue" at the bottom. Updated every session. This was the primary context-transfer mechanism across 44 sessions.

## Supervision model

Medium: ~5–6 hours of human time for ~30 hours of output (roughly 5:1). The research phase is largely autonomous; the execution phase pulls Peter in for specific decisions and manual actions.

## Common failure modes

1. **"Bounded brief that grew tentacles."** A well-scoped task discovers something that changes the scope dramatically. The options windfall turned a 4-session review into a 44-session project. The fix: explicit scope-growth checkpoint when session count doubles.
2. **No sensitive-data convention.** Financial figures, account details, and position data were stored in plaintext without a policy on what gets committed, what stays local, what gets redacted. Declare this during pre-flight.
3. **Multi-currency / multi-format complexity.** Cross-platform data consolidation with different reporting currencies, date formats, and schema conventions creates ongoing friction. Budget time for this and don't treat FX as an afterthought.
4. **Human bottleneck on execution.** The agent can plan but often can't act — trades, bank transfers, platform logins all need Peter. Day-by-day execution specs help but don't eliminate the wait.
5. **Session fragmentation.** 44 sessions for a single review is excessive. Consider longer, less frequent sessions or a clearer session-planning convention.

## Assets to watch for

- Data schema (JSON or similar) — reusable across quarters/years
- Viewer/dashboard code — always extract into a reusable tool
- Multi-LLM research folder structure — the `prompt.md → individual/ → results.md` pattern
- Execution specs (day-by-day plans with scenario branches)
- Skills spawned during the project (finance: `quarterly-finance-review` skill)
- Decision plans (can become templates for future decisions of the same type)

## Time leverage ratio

Finance: ~5–6h human for ~30h output = roughly 5–6:1. Better than the open-creative-brief shape but worse than the structured-checklist shape. The research phase is efficient; the execution phase is bottlenecked on human availability.
