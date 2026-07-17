# Loop patterns for high-autonomy delegation

Applying loop-workflow discipline (Ralph Wiggum / stop-hook / evaluator patterns) at project scale. Grounded in the "What the labs say" experiment (July 2026), where the project shipped its first checkpoint with a core brief need unserved — a project-scale premature exit passed by worker self-assessment. Web research summary: the 2026 loop discourse converges on (a) an unchanging re-injected prompt as the anti-drift device, (b) a separate evaluator — never the worker — checking pre-written completion criteria, (c) hard iteration/cost caps, (d) "machine-verifiable → loop; else → human".

## The core mapping

| Task-scale loop concept | Project-scale equivalent |
|---|---|
| Unchanging prompt re-fed each iteration | BRIEF.md, verbatim, re-read at every phase gate |
| Stop hook intercepting exit | Phase gate: no phase closes until evaluators pass |
| Completion promise | Per-phase "done means" criteria, written before the phase starts |
| Evaluator model (never self-assessment) | Brief-fidelity critic + exit-criteria evaluator agents |
| progress.txt committed per iteration | PROJECT.md updated per session (existing 4/4 pattern) |
| --max-iterations | Scope-growth checkpoint; per-loop iteration caps |

**Status:** one experiment (What the labs say, July 2026) plus external research — validate on the next project before promoting patterns to durable (per the 2+ rule in takeaways.md).

## Pattern 1 — Brief draft-back (pre-flight, mandatory)

When the kickoff input is a ramble (voice note, meeting, loose thread), do not treat it as the brief. Draft back to the project owner, for a ~10-minute review: (a) BRIEF.md — the needs as understood, ranked, verbatim-quoting the project owner where possible; (b) per-phase exit criteria — what "done" means for each planned phase. The review anchors the loop prompt; unranked rambles otherwise get silently re-weighted by downstream pressures (e.g. a risk-focused critique deleting a core need). Model capability reduces the need for procedural detail (how), never for goal specification (what) — that information exists only in the project owner's head.

## Pattern 2 — Phase-gate stop hook (every phase)

Before any phase closes or any checkpoint goes to the project owner, run two evaluator passes:

1. **Brief-fidelity critic.** An agent given ONLY BRIEF.md verbatim plus the current artefact (not the working context, not the plans), asked: "Which stated needs does this artefact not serve? Quote the brief." One paragraph out. Near-free; catches spec drift that accumulates invisibly between planning documents and built artefacts.
2. **Exit-criteria evaluator.** Checks the phase's pre-written "done means" list against the artefact. The worker never certifies its own phase complete.

If either fails, the phase continues — that is the point. Log the evaluator verdicts.

## Pattern 3 — Evaluator diversity

Default evaluators to a different model family than the builder (Codex/Gemini/Grok judging Claude's work, or vice versa). Same-family evaluation correlates blind spots; the marginal cost of a cross-family evaluator is cents. Reserve same-model evaluation for mechanical checks where a script is better anyway.

## Pattern 4 — Loop-vs-checkpoint triage

- **Loop** anything with checkable criteria, including LLM-judged qualitative criteria (entailment checks, persona task-completion tests graded against ground truth). Semi-verifiable is loopable; write the criteria before starting; cap iterations (default 3–5 for qualitative loops); track pass-rate per iteration and stop on no-progress.
- **Checkpoint** (multi-model, discrete) one-shot judgement calls: architecture, positioning, pricing. Continuous open-ended critique causes zig-zag — see `multi-model-critique-checkpoints.md`, which governs opinion-seeking; criteria-checking evaluator passes are exempt and run at every gate.
- **Human** only what has neither criteria nor a decomposition into them — plus everything irreversible or outward-facing per the safety floor.

## Pattern 5 — Task-completion tests over opinion tests

When user-testing with synthetic personas, force artefact-grounded task outputs ("You have 90 seconds; write down the answer you got to X"), then grade the outputs against ground truth with a judge. "Would you cite this?" measures trust; "did you get the answer?" measures whether the product works. Panels composed only of expert personas structurally under-weight synthesis/primer needs — always include a persona built from the project owner's own brief (the commissioner persona).

## Pattern 6 — Production loops (autonomous-employee shape)

Scheduled/maintenance loops additionally need: hard iteration and spend caps in the job itself; no-progress detection (unchanged output state → exit and report); circuit breakers on tool-call retries; visible degradation (stale-date banners beat silent staleness); conservative evaluator defaults on judgement calls (when unsure, do less and flag). An unattended loop's worst-case behaviour matters more than its average behaviour.

## Pattern 7 — Check-in economics

Denominate the project owner's attention budget in **check-ins, not minutes** — a quick check-in costs them ~2 minutes; the scarce resource is interruptions, not reading time. Defaults for a multi-week project: ~8 quick check-ins + 2 checkpoints. A quick check-in is always: one artefact, one question, a stated default, silence past a deadline = default. Track spend in the project's input ledger.

Rules that make check-ins cheap and safe:
1. **Front-load a placeholder-data prototype.** For any user-facing artefact, wireframe with placeholder data in the first phase — before data-scale work — and spend an early check-in on it. Concept risk is retired in hours, not days; AI proxies (personas, model panels) are weakest exactly where the project owner's taste matters most.
2. **Contingency sequencing.** While a check-in is pending on artefact X, do only work that survives every plausible verdict on X (there is almost always a verdict-independent queue). Never idle-wait; never build on the unreviewed thing.
3. **Autonomy stays maximal where criteria exist.** Early check-ins are for taste-laden, user-facing calls; anything with checkable criteria runs the loop instead. (Evidence: What the labs say, July 2026 — a 9-topic fan-out launched during a pending review of the exemplar it depended on, when a verdict-independent queue existed.)

## Failure modes this guards against

1. **Premature exit** — phase declared done by the builder (the exact failure observed July 2026).
2. **Spec drift** — artefact diverges from brief through chains of locally-sensible decisions.
3. **Evaluator capture / reward hacking** — worker learns to satisfy the evaluator, not the brief; mitigate with evaluator diversity and periodic human spot-checks of the evaluator itself.
4. **Loop cost blowup** — multi-agent loops run ~an order of magnitude hotter than chat; caps are not optional.
