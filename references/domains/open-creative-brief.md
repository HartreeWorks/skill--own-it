# Domain: open creative brief

**Source experiments:** a T3A client onboarding (Mar–Apr 2026, Opus 4.7 era), Podcatcher redesign (Jul 2026, Fable 5 + Opus 4.8 subagents), and Take a Nap Android app (Jul 2026, GPT-5/Codex desktop). Retros in `$HOME/Projects/ai-wow/work/ambitious-delegation/` (the T3A onboarding and `podcatcher-redesign` project folders); the Take a Nap retro is private.

## When this shape applies

"Build this", "onboard this client", "create this thing" — a loose spec where the agent has to define its own approach. Typical for creative work, client onboarding, product development, content creation.

## Key success factors

1. **Single big kickoff brief.** Paste the full scope (a Google Doc, a project sheet, a reference doc) and toggle `/fast`. Let the AI run. The 10 April client-onboarding kickoff was the cleanest delegation moment because it was comprehensive and then hands-off.
2. **Editorial skill extraction.** The human's taste and judgement calls are the bottleneck. Extract them into a skill reference (T3A onboarding: `narration-script-review` skill with 30 editorial rules, 7 categories, flag-case checklist) so the AI can apply the defaults autonomously and flag only the ambiguous cases.
3. **Template extraction after delivery.** Client-facing deliverables produced mid-project (script notes, pronunciations, handoff emails) are trapped in the project folder unless you extract them into skill references. This is the biggest compounding win.
4. **Per-client rules as data, not code.** Inline `if (client === X)` branches compound into a maintenance burden. Refactor into per-client adapters or config entries.
5. **Automated diffing for first-pass triage.** When the human is currently the first defect detector (proof-listening, visual comparison, manual review), build a cheap automated detector. Even 60% accuracy is a huge win. Podcatcher's version: the `visual-review` skill (screenshot matrix + alignment checklist) — after its adoption mid-project, human-found visual defects dropped from 9 per pass to 0.
6. **Generate the spec, then annotate it (Podcatcher).** For creative briefs, produce a concrete artefact (high-fidelity wireframes, a findings report) *before* implementation, and collect the human's decisions as in-situ annotations (Lavish/Roughdraft). Rejections cost nothing pre-build; 20 annotations steered 8 implementation phases.
7. **Orchestrator/implementer split (Podcatcher).** Top-tier model audits, plans, routes, reviews and commits; implementation runs on the cheaper strong model in file-disjoint parallel waves, each wave committed on landing. Quality held across ~20 subagents with no merge conflicts.
8. **Access-path dry run before the hands-off phase (Take a Nap).** A crisp product brief can still conceal owner-only execution gates. Exercise the real path—permissions, credentials, accounts, hardware connection, unlock/wake state and expected session longevity—while the project owner is present. Do not infer operational readiness from brief quality.

## Supervision model

The client onboarding (Opus 4.7 era): ~15–20 hours active for ~10 hours saved (roughly 2:1). Podcatcher (Fable 5 + Opus 4.8 subagents): ~3–4 hours active for ~40–70 hours-equivalent output (roughly 12–20:1). The gap is generational + methodological: annotate-the-artefact decision batching, native-medium verification, and the orchestrator/implementer split. Residual human involvement concentrates in taste checkpoints — which is where it should be.

## Common failure modes

1. **Mega-chat memory leak.** Open briefs encourage staying in one conversation to preserve context. Context windows fill; nuance is lost. Use many-chats + PROJECT.md.
2. **Drip-fix pattern.** Listen → find one issue → fix → re-listen → find next. Should be: listen once → produce full defect list → batch fix. The onboarding's 11 api commits could have been ~3.
3. **Tracking decay.** When the AI leads, the project owner's own time-tracking habits decay. Toggl was abandoned during the onboarding. Manual tracking discipline needed.
4. **Over-inclusive deliverables.** The 74-name pronunciation list was too long; only 10–15 needed review. Always split easy/hard.
5. **Context-window auto-compact mid-project.** Happened on day 3 of the onboarding mega-session. Some nuance was lost. Don't rely on one session across multiple days.
6. **Brief clarity mistaken for operational readiness.** Take a Nap had a complete outcome brief, but the agent started before batching USB-debugging approval, DND special access and the plan for keeping the Pixel connected, awake and unlocked. The build completed, but physical installation stalled until the owner returned. Treat owner-presence dependencies as a separate pre-flight dimension.

## Assets to watch for

- Skills spawned (T3A onboarding: 3 skills, plus the narration-script-review skill)
- Client-facing templates (script notes, pronunciations, site audit, handoff email)
- Editorial principles extracted from session transcripts
- Per-client transforms, adapters, or config entries
- Internal tooling improvements driven by the project

## Time leverage ratio

Client onboarding: ~15–20h human for ~10h saved = roughly 1.5–2:1 on the first project. But the compounding matters: the next similar project should be 3–4:1 thanks to extracted templates, skills, and editorial defaults.
