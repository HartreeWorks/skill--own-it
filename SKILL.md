---
name: own-it
description: Lead, plan, unblock, or review projects delegated to the AI with explicit ownership or maximum autonomy; also use for stuck delegations and ownership retrospectives.
---

# Own it

Active coaching workflow for projects where the project owner wants the AI to operate as autonomously as possible — like briefing a highly competent human colleague, not babysitting an assistant. Grounded in real experiments across four delegation shapes.

## Before starting: check for updates

If `scripts/check-update.sh` exists in this skill's folder, run
`bash <this skill's folder>/scripts/check-update.sh` from the user's project
folder. It checks at most once a day and prints nothing when the skill is
current.

- **It reports an update:** run it with `--diff` and read the code changes.
  Show the user the release notes and a short summary of the changes, flagging
  anything the notes do not explain. Ask whether to update now, update now and
  automatically from now on, or not now. For the first run it with `--apply`;
  for the second run it with `--enable-auto`, then `--apply`; for the third
  carry on.
- **It reports an automatic update:** run it with `--diff` and read the
  changes. If they match the release notes and do nothing risky, run it with
  `--apply` and tell the user in one line. Otherwise show the user your
  concerns and ask.
- **After `--apply` succeeds:** re-read this SKILL.md before continuing.
- **It reports a migration conflict:** show the user the conflicting files
  and wait for them to choose which version to keep.

## When to invoke

1. **Starting** a new project where the project owner wants maximum AI autonomy
2. **Mid-stream** when a delegation feels stuck, scope is growing, or the agent keeps asking for permission
3. **After** a high-autonomy delegation project completes, to extract learnings

## Three phases

### Phase 1 — Pre-flight (project start)

Load `references/pre-flight-checklist.md`. Two modes:

- **Interactive (default):** walk through the checklist as a conversation with the project owner.
- **Self-serve:** when the brief already answers most checklist questions (e.g. a detailed voice note), or the project's explicit purpose is to maximise autonomy and minimise the project owner's time, fill the checklist from the brief without asking. Mark each item **answered** (with the answer and its source in the brief), **defaulted** (gap filled with a stated default), or **needs-owner** (can't be answered or defaulted safely). Batch the needs-owner items into one short review rather than asking one at a time. The checklist file has full instructions under "Self-serve mode".

Key areas:

1. **Identify the delegation shape** — which of the four domains best matches?
   - Structured checklist (accountant sends you a form)
   - Bounded research-then-execute (quarterly review, one-shot analysis)
   - Open creative brief (build/onboard/create something from a loose spec)
   - Autonomous employee (ongoing, <1hr/week oversight)
   Load the matching `references/domains/` file for shape-specific guidance.

   **Shape hybrids and transitions.** Many projects change shape over their lifetime — most commonly a build phase (open creative brief) that transitions into a run phase (autonomous employee). When a project spans shapes, load both domain files at pre-flight, but set up the run-phase infrastructure (scope of authority, scheduled execution, KPI dashboard) *before* the build phase ends — the transition point is where delegations stall, because build-phase momentum masks the missing run-phase harness. Name the expected transition point in the pre-flight summary.

2. **Check the harness** — load `references/harness-checklist.md`:
   - Is self-verification-before-done enabled in CLAUDE.md?
   - Is the safety floor documented and gaps patched? If the private safety-floor file exists, inspect it; otherwise use `references/harness-checklist.md` to create a project-local `SAFETY.md`. Do not enable permission bypass until guard coverage has been verified.
   - Is `PROJECT.md` set up from the template?
   - Is Toggl tracking active?

3. **Refine the brief** — load `references/brief-refinement.md`. Before raising the brief's abstraction, run the problem-framing gate, normally as part of the existing draft-back: separate the desired outcome, evidence, problem or opportunity hypothesis, proposed solution, fixed constraints, credible alternatives, and the agent's authority to vary the requested method. Present the framing and recommendation to the project owner, then wait for confirmation before direction-dependent work. Treat explicit methods and authoritative third-party specifications as binding unless the project owner authorises alternatives. Err towards running the gate; skip it only when the framing and method status are already clear, the work is trivial and reversible, or the project owner explicitly waives it. If the kickoff input is a ramble (voice note, meeting), run the draft-back first — BRIEF.md plus per-phase exit criteria (`loop-patterns.md` pattern 1):
   - Can the brief be higher-level? Suggest more abstract versions.
   - Is there a past project that could serve as a template?
   - Name the "skill-to-spawn" upfront.
   - Define success criteria and scope-growth threshold.
   - Think the work through end to end — edge cases, failures, data, verification plan, who needs to hear — per `references/end-to-end-ownership.md`. Allocate its completion criteria to the phases; the project is done when the outcome has **landed**.

4. **Set up decision interface** — if this is a multi-day project:
   - How will decisions be batched? (Continuation-brief pattern with defaults + deadlines)
   - What's the weekly review cadence?
   - What decisions can the agent make without asking?

5. **Multi-model checkpoints** — load `references/multi-model-critique-checkpoints.md`:
   - Identify 2–3 explicit moments where a second-model critique (`codex:rescue`, `ask-many-models`, `ensemble`) should fire
   - Don't set up continuous critique; pick architectural and pre-commit checkpoints only

### Phase 2 — Mid-stream coaching (during project)

Load `references/during-project-coaching.md`. Check for common delegation drift:

- **Mega-chat drift** — has this session been running for 3+ hours without a `PROJECT.md` update? Suggest splitting.
- **Scope growth** — has the work doubled vs original estimate? Pause and re-scope with the project owner.
- **Frame drift or solution lock-in** — has the agent silently changed the problem, or continued pursuing a proposed solution after evidence undermined its premise? Return to the problem-framing gate before proceeding.
- **Decision accumulation** — are there 3+ open decisions waiting on the project owner? Batch them into a continuation brief with defaults.
- **Self-verification skip** — did the agent just claim "done" without stating what it tested? Flag it.
- **Stopping at merge** — is the agent calling work done at commit, PR or draft, while delivery, verification, communication or follow-up remains unresolved? Apply `references/end-to-end-ownership.md`.
- **Premature phase exit** — is a phase/checkpoint closing on the builder's own say-so? Require the `loop-patterns.md` pattern-2 evaluator passes first.
- **Permission fatigue** — is the project owner waving through permissions reflexively? Check whether the safety floor covers these and suggest enabling `--dangerously-skip-permissions`.
- **Drip-fix pattern** — is the agent fixing issues one at a time as discovered rather than batching? Suggest a full review pass first.
- **Silent assumption in load-bearing output** — is an output the project owner will act on without easy verification resting on unsourced claims? Apply `references/load-bearing-output-audit.md` before passing it up.
- **Planning-execution gap** — 3+ sessions of planning/research with nothing shipped? Implement the lowest-risk item now to break the gap.

### Phase 3 — Post-project retro (after completion)

Load `references/post-project-retro.md`. Run the retro:

1. Gather evidence (session logs, commits, time data, artefacts)
2. Produce a retro doc (shape / timeline / what worked / what didn't / durable patterns / time saved / assets / open questions)
3. Update `takeaways.md` with new entries — patterns that appear in 2+ experiments get promoted to the durable patterns section; single-experiment patterns stay in the log
4. Lift reusable assets into skills within 60 minutes
5. Update the relevant domain reference file in this skill

## Domain reference files

Per-shape guidance lives in `references/domains/`. Each file covers: when this shape applies, key success factors, common failure modes, supervision model, assets to extract. Load the right one during pre-flight.

- `domains/structured-checklist.md` — from HartreeWorks accounts (Feb 2026)
- `domains/bounded-research-execute.md` — from a high-stakes financial review (Mar–Apr 2026)
- `domains/open-creative-brief.md` — from a T3A client onboarding (Mar–Apr 2026)
- `domains/autonomous-employee.md` — from IWR Head of Growth (Mar–Apr 2026)

New shapes should be added as new domain files when they emerge.

**Model calibration caveat.** Most supervision ratios, time-leverage numbers, and drift thresholds (e.g. "2:1 supervision for open briefs", "3+ hours = mega-chat drift") were measured on Opus 4.7-era models and the early-2026 harness; later entries note their model generation (e.g. the Podcatcher 12–20:1 ratio is Fable 5-era). Stronger models and harness improvements (multi-agent workflows, background agents, scheduled execution, better context summarisation) should shift these substantially. Treat the recorded numbers as upper bounds on required supervision, not targets — and record fresh numbers per model generation in each retro so the calibration updates.

## Cross-cutting references

- `references/pre-flight-checklist.md` — the full interactive checklist
- `references/during-project-coaching.md` — mid-stream nudges
- `references/post-project-retro.md` — retro template
- `references/brief-refinement.md` — patterns for raising brief abstraction
- `references/end-to-end-ownership.md` — what owning a problem covers, from pre-build think-through to landed and followed up
- `references/harness-checklist.md` — safety floor, permissions, verification
- `references/load-bearing-output-audit.md` — audit protocol for outputs the project owner will act on without easy verification
- `references/multi-model-critique-checkpoints.md` — when second-model critique helps vs causes zig-zagging
- `references/loop-patterns.md` — loop-workflow discipline at project scale: brief draft-back, phase-gate evaluator passes, loop-vs-checkpoint triage, production-loop guardrails

## Takeaways document

The evergreen wisdom doc lives at `$HOME/Projects/ai-wow/work/ambitious-delegation/takeaways.md`. It should grow sharper with each experiment, not just longer. Patterns need evidence from 2+ experiments before promotion to "durable". This skill is grounded in that document; read it before the first pre-flight. If that file doesn't exist (e.g. a fresh install of this skill), create an empty takeaways doc in your own projects area and use that path instead — the skill's compounding loop depends on having one.

## At the end of every phase

Always ask: "Anything from this session that should be promoted to `takeaways.md`?" The skill and takeaways compound together — neither is useful without updates.
