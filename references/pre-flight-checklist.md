# Pre-flight checklist

Two modes. Pick one at the start and say which is being used.

**Interactive mode (default):** walk through each section as a conversation with the project owner at project inception. Not a form — a conversation. Flag gaps, suggest defaults, push back on weak answers.

**Self-serve mode:** use when the brief already answers most checklist questions (a detailed voice note, a written spec), or when the project's explicit purpose is to maximise autonomy and minimise the project owner's time. Procedure:

1. Fill every checklist item from the brief without asking. Mark each item:
   - **answered** — the brief covers it; quote or paraphrase the answer and note where it came from
   - **defaulted** — the brief is silent; fill with a stated default the agent is confident the project owner would accept
   - **needs-owner** — can't be answered or safely defaulted (typically: scope of authority for external actions, spend limits, anything irreversible, credentials or accounts the agent cannot obtain, and device or permission gates that require the project owner's presence)
2. Write the filled checklist as a pre-flight document in the project folder.
3. Batch all needs-owner items into one short review (target: 10–15 minutes of the project owner's time), each with a recommended default and a "silence means default" deadline where appropriate.
4. Do not block on the review for items where work can proceed safely — start the answered/defaulted work immediately and fold in the project owner's responses when they arrive.

**Owner-presence rule:** before telling the project owner they can leave, dry-run the full operational access path. Identify every plausible owner-only gate: permission dialogues, credentials or API keys, account creation or login, connected hardware, USB debugging, unlock/wake state, and access that may expire when a device sleeps or a session locks. Batch those gates into the needs-owner review and complete them while the owner is present. If a gate cannot be exercised yet, explicitly agree how the dependency will remain available and how the owner will be reached. A clear outcome brief is not evidence that the execution environment is ready.

The problem-framing gate in section 3 is the exception to item 4: do not begin direction-dependent work until the project owner confirms the framing. Only the bounded invariant-work queue defined in `brief-refinement.md` may continue while waiting.

The interactive prompts below double as the self-serve field list.

## 1. What's the delegation shape?

Ask: "Which of these best describes this project?"

| Shape | Signal | Load |
|---|---|---|
| **Structured checklist** | External spec (accountant form, client rubric, compliance list) | `domains/structured-checklist.md` |
| **Bounded research-then-execute** | Clear deliverable, research phase then action phase, one-shot | `domains/bounded-research-execute.md` |
| **Open creative brief** | "Build this thing" / "onboard this client" / loose scope | `domains/open-creative-brief.md` |
| **Autonomous employee** | Ongoing, <1hr/week oversight, persistent goals, scheduled execution | `domains/autonomous-employee.md` |
| **Hybrid / transition** | Build phase of one shape leading into a run phase of another (commonly open creative brief → autonomous employee) | Load both domain files; name the expected transition point and set up run-phase infrastructure before the build phase ends |
| **New shape** | Doesn't fit above | Note it; create a new domain file after the project |

## 2. Harness readiness

Check each:

- [ ] **Self-verification convention** active in CLAUDE.md?
- [ ] **Safety floor** documented for this work context? Use `$HOME/Projects/ai-wow/work/ambitious-delegation/harness/safety-floor.md` when it exists; otherwise create a project-local `SAFETY.md` from `harness-checklist.md`. If this is a new context (not T3A, Xero, finance, IWR), define "production" now. Keep normal permission mode until concrete guard coverage is verified.
- [ ] **`PROJECT.md`** created from template? Use `$HOME/Projects/ai-wow/work/ambitious-delegation/PROJECT-md-template.md` when it exists; otherwise create the file directly. Four sections: Goal / Current state / Next up / Waiting on.
- [ ] **Toggl tracking** active? Tag set for this project?
- [ ] **Permission mode** decided? Use normal permission mode until the safety-floor checks and concrete guard coverage pass. Only then consider Claude Code auto mode, Codex `-a never`, or `--dangerously-bypass-approvals-and-sandbox`.
- [ ] **Owner-presence dependencies** exercised end to end? List permissions, credentials, accounts, connected devices, unlock/wake requirements and session-expiry risks. Complete the owner-only interactions now; for a device task, verify the actual tool can see and control the device before the owner leaves, and arrange how it will stay connected and awake for the expected run.
- [ ] **Load-bearing output audit?** If this project produces outputs the project owner will sign off on, fund, deploy, or communicate externally without easy verification — third-party messages, strategy docs, forecasts, pricing memos, external copy, production code touching billing — agree the audit protocol upfront. See `references/load-bearing-output-audit.md` for the full protocol (Assumptions block for short outputs, inline provenance tags for long documents, required "evidence that would change this" field for recommendations, resolution ladder before escalating to the project owner, adversarial-review checkpoints for strategic pivots / pricing / external copy / billing code).

## 3. Brief level

**Draft-back first:** if the kickoff input is a ramble (voice note, meeting, loose thread), run the draft-back before direction-dependent work — `loop-patterns.md` pattern 1 (canonical). In self-serve mode, the draft-back document is itself the batched review.

**Problem-framing gate:** before raising the brief's abstraction, apply the canonical protocol in `brief-refinement.md`. Add its framing fields to BRIEF.md when a draft-back is already required, then ask for one combined confirmation. Do not create two consecutive checkpoints.

Treat explicit methods and authoritative third-party specifications as binding unless the project owner authorises variation. Present the framing and recommendation to the project owner and wait for confirmation before direction-dependent work. Err towards running the gate; skip it only under the exceptions in `brief-refinement.md`. While waiting, continue only its bounded invariant-work queue.

Ask: "What's the brief?" Then push:

- "Can this be even higher-level? What if I just said '[one sentence version]'?"
- "Is there a past project that could serve as a template? Past project sheets, skills, or notes?"
- "What's the one architectural constraint that should shape everything?" (Bookkeeping: "API first". Client onboarding: "use the onboarding skill". Finance: "snapshot schema first".)

Record the brief and the one constraint.

## 4. Success criteria

Write per-phase "done means" criteria BEFORE each phase starts, and gate every phase close on the two evaluator passes — `loop-patterns.md` patterns 2–3 (canonical). The builder never certifies its own phase complete.

Ask:

- "What does 'done' look like? Be concrete."
- "How will you know this went well vs poorly?"
- "How many hours do you expect to spend on this?" (Anchor for scope-growth checkpoint.)
- "What's the scope-growth threshold? When should the agent pause and re-scope?" (Default: when session count doubles.)

Answer the before-building questions in `end-to-end-ownership.md` and allocate its before-calling-it-done criteria to the phases responsible for them; the project closes only when the outcome has **landed**. Infer who must be told, and what may be deployed or sent without asking, from the brief and existing instructions; batch only the unresolved questions into the needs-owner review.

## 5. Decision interface

For multi-day projects:

- "How should decisions be batched? Continuation-brief with defaults, or one-at-a-time?"
- "What's the weekly review cadence? (Default: one 10-minute review of a structured summary.)"
- **Check-in budget:** agree a count of quick check-ins (not minutes) — default ~8 quick + 2 checkpoints; format and sequencing rules in `loop-patterns.md` pattern 7.
- "What can the agent decide without asking?" (Enumerate categories: file edits, local tests, drafts, git ops on branches, reading prod data. What requires approval: deploys, outbound comms, spend, pricing, prod writes.)
- **Non-blocking review invitations:** whenever a reviewable artefact exists (wireframe, prototype, draft), proactively tell the project owner "take a look if you like — I'm continuing in the meantime" with a one-line pointer, and keep working. Never block on their reaction unless the next step depends on it; fold feedback in whenever it arrives. The project owner checking in mid-flight is a feature — surface artefacts early rather than saving them for checkpoints. (Adopted from What the labs say, July 2026.)

## 6. Skill-to-spawn

Ask: "What reusable skill should this project deliberately produce?"

If the project owner says "I don't know", suggest one based on the domain file. Every project should spawn at least one skill or template — name it now.

## 7. Multi-model checkpoints

Ask: "Where should we get a second opinion from another model?"

Default: before committing to an architecture, and before declaring the project done. Don't set up continuous critique. Load `multi-model-critique-checkpoints.md` for guidance.

## 8. Scheduled execution (autonomous employee shape only)

If the shape is "autonomous employee":

- "What hermes cron schedule should we set up? Daily micro-session + weekly full session is the default."
- "What does each session do?" (Default: daily = check metrics + execute next task + update KPI tracker. Weekly = update log + prepare the project owner's summary.)
- "What's the escalation rule?" (Default: stop and ask if spend exceeds $X, conversion drops below Y%, or a customer replies with a complaint.)

## Close

Summarise the pre-flight in 10 lines. If the shape is a hybrid, include the expected transition point. Save as the first `PROJECT.md` entry or as a brief document. Start the work.
