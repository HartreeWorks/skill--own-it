# Post-project retro template

Run this after completing a high-autonomy delegation project. Goal: extract durable patterns, update takeaways.md, lift reusable assets.

## When to run

- Immediately after project completion (the "60-minute momentum window")
- Or at a natural milestone (~70% completion, as with the client-onboarding retro)

## Retro structure

Write to `<project-root>/retro.md`. If the legacy `$HOME/Documents/Projects/ai-wow/work/ambitious-delegation/<project-slug>/` workspace exists, it may remain the project root; otherwise use the current project folder or another projects area owned by the project owner.

### Required sections

1. **Shape** — one paragraph. What kind of delegation was this? Which of the four shapes? How did it differ from prior experiments?

2. **Timeline** — condensed table: date | sessions | what happened | mode (owner-did / supervised / AI-autonomous)

3. **What worked** — 5–7 bullets. Focus on **transferable patterns**, not just "it worked". What would apply to the next project regardless of domain?

4. **What didn't** — 3–5 bullets. Friction, unexpected blocks, supervision overhead, capability gaps.

5. **Durable patterns** — the most important section. 4–6 patterns that generalise. For each: pattern name, one-sentence rule, evidence from this project.

6. **Time saved estimate** — rough: what would this have taken the project owner manually? What did it actually take? Express as a ratio. **Record the model and harness generation** (e.g. "Opus 4.7, pre-Workflow harness" / "Fable 5, mid-2026 harness") — ratios are only comparable within a generation, and the calibration caveat in SKILL.md depends on these being logged.

7. **Assets produced** — table of reusable artefacts with paths.

8. **Open questions for the project owner** — 2–3 things the retro can't answer.

### Optional sections

- **Sensitive data handling** — if the project touched financial/medical/personal data, how was it handled? Were there gaps?
- **Harness lessons** — did the safety floor hold? Any near-misses?
- **Comparison to prior experiments** — how does this retro sharpen patterns from earlier ones?

## Evidence gathering

Launch parallel subagents:
- Session logs: sample head+tail of each .jsonl (don't read full transcripts)
- Commits: git log in relevant repos for the project window
- Time: Toggl + day tracker for the date range
- Artefacts: file tree of the project folder

## Updating takeaways.md

After writing the retro:

1. Read the current `takeaways.md` in full
2. Add a log entry with: date, project name, shape, time saved, key pattern
3. For each "durable pattern" in the retro, check if it matches an existing pattern in takeaways.md:
   - If yes: increment the evidence count (e.g. [3/5]) and add the new evidence
   - If no: add it to the log but **do not promote to the durable patterns section** unless it has evidence from 2+ experiments
4. Check "ongoing questions": mark any that this retro answers; add new ones that surfaced
5. **Sharpen, don't append.** The takeaways doc should get more precise with each entry, not just longer.

## Lifting reusable assets

Within 60 minutes of completing the retro:

1. List every reusable artefact (templates, schemas, scripts, skills, research formats)
2. For each: is it trapped in the project folder or already in a skill?
3. Extract trapped artefacts into the relevant skill's `references/`
4. If a new skill was spawned by the project, follow the `plugin-dev:skill-development` skill for proper SKILL.md structure

## Updating this skill

If the retro reveals a new delegation shape not covered by the existing domain files:
1. Create a new `references/domains/<shape>.md` file
2. Add it to the domain reference files list in SKILL.md
3. Add it to the pre-flight checklist's shape-selection table
