# Domain: autonomous employee

**Source experiment:** IWR Head of Growth (Mar–Apr 2026). The primary project artefacts are no longer available on disk (as of 2026-07-06) — the patterns summarised in this file stand on their own.

**Status:** design 80% complete, execution 0%. This domain file is based on the design phase only; update after the first execution cycle.

## When this shape applies

The agent operates as a persistent, autonomous role — "Head of Growth", "Marketing Manager", "Operations Lead". Ongoing, not one-shot. Target: <1hr/week of founder oversight. The agent needs to run between the project owner's attention, make decisions within defined bounds, and report results.

## Key success factors

1. **Scope of authority document.** The "employment contract" — must be written before the first autonomous action. Enumerates categories (code changes, spend, external communications, pricing) with per-category authority levels (act freely / act then report / propose and wait for approval). Without this, the agent asks about everything, defeating the autonomy goal.
2. **Scheduled execution.** An agent that only runs when the project owner starts a session will never achieve autonomous operation. Hermes cron jobs are table stakes: daily micro-session (metrics check + next task) + weekly full session (log update + the project owner's summary). This is not a nice-to-have; it's the defining infrastructure.
3. **KPI dashboard.** Observable state, not just logs. A structured weekly table (MRR, subscriptions, conversion, spend by channel) that the project owner can scan in 60 seconds. Red/amber/green signals. Without this, neither the agent nor the project owner can tell if anything is working.
4. **Persistent decision journal.** Structured log: date, decision, status (approved / rejected / deferred), conditions, source. Every session consults this to avoid re-discovering the same open questions.
5. **Batch decision interface.** Present decisions as a checklist with recommended defaults and a "silence means default" deadline. Five decisions in one 10-minute review, not five separate conversations.
6. **Launch session forcing function.** The planning-execution gap is the critical failure point. The first session after design should implement one low-risk item (not defer everything for batch approval).

## Supervision model

Designed for <1hr/week. Untested at execution time. The weekly review should be a 5-line summary at the top of the weekly log: MRR delta, key action taken, key result observed, decisions needed, next priority. The project owner reads it in 2 minutes and replies with approvals.

## Common failure modes

1. **Planning-execution gap.** IWR produced excellent strategy over 6 sessions and shipped zero changes. The risk is that "design more" always feels safer than "ship something". The launch-session forcing function addresses this.
2. **No mechanism for continuity between sessions.** Without hermes cron, the agent only runs when the project owner remembers. If they forget for 3 weeks, the experiment dies of inattention.
3. **Authority ambiguity.** Every session re-discovers "can I push code?", "can I change pricing?", "can I email prospects?". The scope-of-authority document is the fix.
4. **Decision accumulation without batching.** Open decisions pile up without a batch interface. By the time the project owner looks, there are 10 questions and they don't have the energy to address them. Batch into a continuation brief with defaults.
5. **No observable progress.** Without a KPI dashboard, the weekly review devolves into "so what happened?" instead of "are the numbers moving?".

## Infrastructure to build at pre-flight

1. `AUTHORITY.md` — scope of authority, per-category
2. `DECISIONS.md` — persistent decision journal
3. `tracking/kpis.md` — weekly KPI table
4. `WEEKLY-LOG.md` — reverse-chronological log, 5-line summary at top
5. Hermes cron: daily micro-session (07:00 UTC) + weekly full session (Monday 07:00 UTC)
6. `STATE.md` — strategy and execution state (already exists in IWR)

## Assets to watch for

- Strategy documents and pillar playbooks (IWR: 5 pillar docs)
- AMM/multi-model research (IWR: 7-model consensus)
- Campaign templates, email drafts, landing page copy
- KPI dashboards and tracking infrastructure
- Domain-specific scoring models (lead scoring, channel economics)

## Time leverage ratio

Unknown. Design phase: ~10h human for ~30h strategy work (3:1). Execution phase: target 1h/week for continuous autonomous operation. Measure after the first 4-week execution cycle.

## Claim authority and calibration

Autonomous-employee delegation produces many load-bearing outputs — strategy docs, forecasts, pricing proposals, external copy, production code — without obvious failure loops. Fluent text hides uncertainty. Without an audit protocol, careful review of every output defeats the <1hr/week goal.

Apply the load-bearing output audit at `references/load-bearing-output-audit.md` as default protocol. Autonomous-employee-specific extensions:

1. **Claim authority matrix** in the scope-of-authority document. The action-authority matrix (what the agent can *do*) should be paired with a claim-authority matrix (what claims the agent can *make* without citing a source). Example rows:

   | Claim type | Requirement |
   |---|---|
   | Operational data (today's MRR, subscriber count from Mixpanel) | Act freely — queryable; name the query |
   | Benchmarks, competitor facts, compliance/legal claims | Inline source citation required |
   | Forecasts and predictions | Confidence tier (low/med/high) + basis (data / comparable / model prior). Basis "model prior" alone = low confidence |
   | Strategic pivots (positioning, target market, pricing model) | Adversarial multi-model review + explicit approval |

2. **Decision journal calibration follow-up.** Every approved decision gets 30/60/90-day follow-up entries: predicted outcome, actual outcome, calibration note. Over 6 months this produces a track record that future recommendations reference — e.g., "past MRR forecasts in this project have run 3x optimistic; discount accordingly". This is the closest thing autonomous-employee delegation has to the failure loop coding gets for free.

3. **Weekly report honesty pass.** Before the 5-line weekly summary reaches the project owner, the agent runs a self-critique: *"what claim here would a skeptical reader challenge first? what's the single most likely error?"* Results appear inline or as a note alongside the summary.

The point of all three: reduce what reaches the project owner's eyeballs, not increase it. Surface uncertainty so the project owner scans for it rather than reading every claim adversarially.

## IWR as canonical example

The continuation brief showed the concrete shape of how to unblock an autonomous-employee experiment, and the scope-of-authority document showed the claim-authority matrix applied. Those files are no longer available (see note at top) — use the structural descriptions in this file (batch decisions with defaults and deadlines; per-category authority levels paired with claim-authority rows) as the template instead.
