# Domain: structured checklist

**Source experiment:** HartreeWorks accounts (Feb 2026). Full retro at `$HOME/Documents/Projects/ai-wow/work/ambitious-delegation/hartreeworks-accounts/retro.md`.

## When this shape applies

A third party has provided a structured spec with a defined endpoint: accountant checklist, compliance form, client rubric, regulatory questionnaire, audit template. The agent's job is execution, not design.

## Key success factors

1. **The spec IS the brief.** Don't re-interpret it. Satisfy each item, mark it done, move on.
2. **One architectural constraint early.** The 7 words "API first, Chrome fallback" shaped 10 days of work. Find the equivalent constraint for this project.
3. **Plan documents as session handoffs.** Paste a complete plan (with done/not-done status) at session start. This beats re-explaining context. Critical when context limits force new sessions.
4. **Minimal guardrails suffice.** When the spec is rigid, you need fewer supervision guardrails. "Check with me before [system] changes" plus the architectural constraint may be enough.

## Supervision model

Very light. The bookkeeping experiment needed ~2–3 hours of the project owner's time over 10 elapsed days. The accountant's checklist constrained scope so tightly that the agent rarely needed guidance.

## Common failure modes

1. **Tool capability gaps discovered during execution.** The bookkeeping agent hit 4 Xero API limitations mid-task. Pre-flight capability audit prevents this: test the tool against 2–3 representative items from the checklist before committing to the full run.
2. **Bulk operations create problems.** Creating 159 transactions via API caused double-bookings that took hours to untangle. Always check for existing duplicates before bulk creation.
3. **No nudge mechanism during gaps.** A 6-day pause in the bookkeeping project went unnoticed. For time-sensitive checklists, set a hermes reminder if no activity for N days.
4. **Unflagged assumptions in replies back to the third party.** Checklists often end in a deliverable that goes to the accountant / regulator / client — where fluent prose hides uncertainty and an inferred figure reads the same as a sourced one. Apply the load-bearing output audit at `references/load-bearing-output-audit.md` — Assumptions block format (verified / inferred / unknown) attached to every draft, resolution ladder before escalating to the project owner. Evidence: a third-party financial reply contained an unflagged incorrect assumption.

## Assets to watch for

- Completed checklist answers (the submission doc)
- Phase plans (reusable for next year's run)
- API scripts and browser workarounds (reusable if the same system is used again)
- Any "creative workarounds" (the Ext.js dialog injection, the PH Mods auto-reconcile pattern)

## Time leverage ratio

Bookkeeping: ~7–8 hours avoided, ~2–3 hours supervision = roughly 3:1. The structured spec makes this the most efficient delegation shape.
