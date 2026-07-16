# Harness checklist

Quick verification that the delegation infrastructure is in place. Run during pre-flight.

## Self-verification convention

- [ ] CLAUDE.md has the self-verification rule (added 2026-04-16; should persist)
- [ ] Test: after the first non-trivial task in this session, check that the agent states what was tested

## Safety floor

Full analysis at `/Users/ph/Documents/Projects/ai-wow/work/ambitious-delegation/harness/safety-floor.md`.

For the current project's work context:

- [ ] "Production" is defined concretely — what can the agent NOT touch without asking?
- [ ] Bash safety hooks cover this context's production surfaces
- [ ] If browser-based: is the MCP browser guard in place? (Was a critical gap as of 2026-04-16 — no hook coverage on `mcp__claude-in-chrome__*`. Verify current hook coverage at pre-flight rather than trusting this note.)
- [ ] If database-touching: is the prod Supabase write guard in place?
- [ ] If involving Xero: is the Xero write guard active?

## Permission mode decision

If the safety floor covers this context:
- Recommend running with `--dangerously-skip-permissions`
- Keep a "moments I felt nervous" log for gap-finding in the retro

If there are known gaps:
- Run in normal permission mode
- Note the specific gaps and plan to patch them for next time

## PROJECT.md

- [ ] Created from template at `/Users/ph/Documents/Projects/ai-wow/work/ambitious-delegation/PROJECT-md-template.md`
- [ ] Four sections present: Goal / Current state / Next up / Waiting on
- [ ] Peter has written the Goal section (the AI should never author this from scratch)

## Time tracking

- [ ] Toggl timer active with project tag
- [ ] Day tracker running (passive — just confirm the machine is on)

## Sensitive data

For projects touching financial, medical, or personal data:

- [ ] Convention declared: what can be committed to git?
- [ ] Convention declared: what stays local-only?
- [ ] Convention declared: what gets redacted before sharing context across projects?
- [ ] No financial figures, account numbers, balances, or personal information appear in skill files, shared templates, or retro docs

## Gaps identified

| Gap | Severity | Workaround for now | Fix for next time |
|---|---|---|---|
| *fill in during pre-flight* | | | |
