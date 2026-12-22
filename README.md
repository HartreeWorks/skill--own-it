# Own it

A skill for handing your agent whole projects to run with as little supervision as possible. It sets the project up so the agent doesn't stall, coaches it out of drift mid-way, and turns each project into lessons for the next.

![A post-project retro produced by the skill: 3–4 hours of owner time against an estimated 40–70 hours of manual work, with what worked, what didn't and candidate durable patterns](./assets/own-it-retro-example.png)

An excerpt from the retro on a real four-day podcast app redesign the skill ran.

## What it does

1. **Pre-flight.** Identifies which of four delegation shapes the project is (structured checklist, bounded research-then-execute, open creative brief, autonomous employee), checks the safety floor and permission setup, refines the brief, and batches every question only you can answer into one short review before you step away.
2. **Mid-stream coaching.** Spots common delegation drift (scope growth, permission fatigue, decision pile-up, one chat running for days) and proposes the fix. It also catches work called done too early: a project closes when the result is live and checked, the people who need to know have been told, and any follow-up check is settled.
3. **Retro.** Writes up what worked, what didn't, time saved and candidate patterns, and promotes patterns that hold across two or more projects into a takeaways document that sharpens with each one.

## Adapting this skill

This skill was written for its author's setup, so it names some personal tooling and local file paths. The concepts are portable; substitute your own equivalents:

1. **Time tracking** (Toggl): any timer, or none.
2. **Scheduled execution** (Hermes cron): cron, launchd or scheduled cloud agents.
3. **Second-model critique** (`codex:rescue`, `ask-many-models`, `ensemble`): any way of querying a different model family.
4. **Annotation tooling** (Lavish, Roughdraft): any way of commenting on a draft artefact.
5. **Takeaways doc and templates** (paths under `$HOME/...`): create your own takeaways doc and PROJECT.md template; SKILL.md explains the fallback.

## Installation

```bash
npx skills add HartreeWorks/skill--own-it
```

## Try it

Ask your agent:

```text
Own it: migrate our docs site from Jekyll to Astro. I'm around for the next 20 minutes, then out until tomorrow.
```

Your agent runs the pre-flight: it names the delegation shape, fills what it can from your brief, and gives you one short list of decisions and access steps to settle before you leave. Then it works through the project on its own.

## Updates

At most once a day, the skill checks for a new release. When there is one, your agent shows what changed, reviews the code changes, and asks whether to update now, update automatically from now on, or not now. Automatic updates wait three days after a release first appears. To stop the checks, ask your agent to run `scripts/check-update.sh --off`.

## Documentation

See [SKILL.md](./SKILL.md) for complete documentation and usage instructions.

## About

Created by [Peter Hartree](https://x.com/peterhartree) of [AI Wow](https://wow.pjh.is).

Find more skills at [HartreeWorks/skills](https://github.com/HartreeWorks/skills).
