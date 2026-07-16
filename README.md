# Ambitious delegation

A Claude Code skill for planning, coaching, and reviewing ambitious AI delegation projects — kickoff pre-flights for maximum-autonomy projects, mid-stream drift coaching (scope growth, permission fatigue, decision pile-up, mega-chat drift), and post-project retros.

## Documentation

See [SKILL.md](./SKILL.md) for complete documentation and usage instructions.

## Adapting this skill

This skill was written for its author's setup, so it names some personal tooling and local file paths. The concepts are portable — substitute your own equivalents:

- **Time tracking** (Toggl) → any timer or none
- **Scheduled execution** (hermes cron) → cron, launchd, scheduled cloud agents
- **Second-model critique** (`codex:rescue`, `ask-many-models`, `best-of-n`) → any way of querying a different model family
- **Annotation tooling** (Lavish, Roughdraft) → any way of commenting on a draft artefact
- **Takeaways doc and templates** (paths under `/Users/ph/...`) → create your own takeaways doc and PROJECT.md template; SKILL.md explains the fallback

## Installation

```bash
# Run install
npx skills add HartreeWorks/skill--ambitious-delegation

# When asked "Which agents do you want to install to?", select "Claude Code"
# in addition to the default "Universal" list.
```

If you get "command not found", [install Node](https://github.com/HartreeWorks/skills/blob/main/how-to-install-node.md) then try again.

## About

Created by [Peter Hartree](https://x.com/peterhartree). For updates, follow [AI Wow](https://wow.pjh.is), my AI uplift newsletter.

Find more skills at [HartreeWorks/skills](https://github.com/HartreeWorks/skills).
