# Multi-model critique checkpoints

When to get a second opinion from another model — via the `codex:rescue` skill/agent, `ask-many-models`, `best-of-n`, or a direct model call — and when not to.

## The case for second opinions

Two experiments used multi-model consensus successfully:
- **Finance Q1**: 7 models queried on a stock-options sell strategy. Convergence (all recommended selling 50–80% of the position) gave confidence on a high-stakes decision.
- **IWR strategy**: 7-model AMM produced growth strategy with unusual consensus across pillars.

Both used the **ensemble pattern**: identical prompts → individual responses → aggregated results. This is structurally different from asking a single second model "what do you think?" — it's statistical, not conversational.

## When to get a second opinion

### Always (hard-coded checkpoints)
1. **Before committing to an architecture or major approach** — ask another model to propose 2–3 alternatives. Catches the "first idea is not the best idea" failure mode.
2. **Before declaring a major refactor done** — ask "does this plausibly solve the stated problem, and is there a simpler way?"

### Sometimes (judgement-based)
3. **After a dead end** — ask "what would you do differently?" The second model often sees a framing the first got stuck inside.
4. **For high-stakes irreversible decisions** — use the full ensemble pattern (3+ models, identical prompts, aggregate). Trade decisions, pricing changes, public communications.

### Never
5. **Continuously during normal work** — this causes zig-zagging. Confidence without alternatives is a smell, but alternatives without convergence is worse. Distinguish this from **criteria-checking evaluator passes** (brief-fidelity critic, exit-criteria evaluation): those verify pre-written conditions rather than solicit open-ended opinions, and run at every phase gate under `loop-patterns.md` pattern 2 without causing zig-zag. Checkpoint 2 above is largely subsumed by the brief-fidelity critic.
6. **For aesthetic or style disagreements** — the second model's style preference isn't better, just different. You lose coherence without gaining quality.
7. **As an authority override** — if the second model disagrees, that's data, not a verdict. Peter (or the primary agent) still decides.

## How to implement

### For checkpoint-based critique (cases 1–3)
Use the `codex:rescue` skill (or spawn the `codex:codex-rescue` agent) with a prompt like:
```
I'm about to [describe approach]. Before I commit, what are 2-3 alternative approaches I should consider? What's the simplest version that would work?
```

### For high-stakes ensemble (case 4)
Use `/ask-many-models` or the research folder pattern from the finance review:
```
research/<query-slug>/
  prompt.md          — the identical prompt
  individual/
    claude.md
    gpt.md
    gemini.md
    ...
  results.md          — aggregated synthesis
```

### Decision framework

| Signal | Action |
|---|---|
| All models agree | High confidence. Act. |
| Most agree, 1–2 dissent | Medium confidence. Read the dissent carefully; it might catch an edge case. |
| No convergence | Low confidence. Don't act until you understand the disagreement. |
| Only 1 model consulted | No convergence signal at all. Fine for low-stakes decisions; insufficient for high-stakes. |

## Status

As of 2026-04-16 no tracked experiment on checkpoint-based critique had been run — check `takeaways.md` for anything more recent before assuming this still holds. The ensemble pattern has evidence from 2/4 experiments. The recommendation is to try the checkpoint pattern on the next project and measure whether it catches real problems or just produces noise. Update this file with findings.
