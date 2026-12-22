# End-to-end ownership

Owning a delegated problem runs from "we have a problem" to "the project owner doesn't have to think about it again". Merged, committed or drafted is a midpoint. The outcome is **landed** when it has reached its destination and been confirmed working there, the people who need to know have been told, and any follow-up check has passed or has an owner. The agent owns finding the remaining steps: it resolves those within its authority, escalates the rest, and names who owns each step it is not doing.

## Before building

Run these after the problem-framing gate (`brief-refinement.md`) and record the answers in BRIEF.md or the relevant phase's "done means" list. Each answer is short; "not applicable" is a valid answer, an unasked question is not.

1. **Edge cases.** Which exist? Which matter, and which are deliberately ignored?
2. **Failures.** What fails as a matter of course (network, rate limits, expired sessions, missing inputs, an unresponsive person)? For each: how it is detected, whether a retry is safe (could it repeat an external action?), how often and for how long, recovery from partial completion, and escalation when retries run out. Unattended runs also follow `loop-patterns.md` pattern 6.
3. **Data and information flow.** Where do inputs come from, how are they transformed, and where do outputs go? How much data is involved; does any need migrating or cleaning up? Which invariants must hold at each step? Which assumptions about real inputs are unconfirmed, and how will real data be obtained to confirm them before relying on it?
4. **Verification plan.** How will the agent know the result is correct? Are automated tests enough, or does it need manual exercise, a before-and-after look at the data, a screenshot or a short recording? Decide before building, so the evidence is designed in.
5. **Communication.** Who will need to hear about this when it lands, and how does it fit the larger roadmap? Concerns found here go to the project owner now, not at handoff.

## Before calling it done

Allocate these to the phases responsible for them; intermediate phases (research, design) need not land the final result. Both evaluator passes in `loop-patterns.md` pattern 2 still apply; give the exit-criteria evaluator the verification evidence as well as the artefact.

1. **Exercised by hand.** Beyond the test suite, the agent used the result as its user would, or had a subagent run the test scenarios, and states the evidence (output, data before and after, screenshot). The question answered is "does this solve the problem?", not "do the tests pass?".
2. **Expert-ready.** The agent could hand this to a demanding expert with "here is what I built, under these constraints, with these trade-offs" and stand behind it. The handoff states the constraints and trade-offs.
3. **Landed.** The result has reached its agreed destination and been verified there: for software, the intended production rollout and feature-flag state, confirmed in production rather than on the branch; for other work, delivery, submission or adoption by the intended recipient or process. Where a step needs approval under the safety floor, put the exact request in the handoff and keep the item open until it is done.
4. **People told.** Use the brief to decide which audiences need a message: whoever reported the problem or is blocked on it; colleagues affected by a new convention, changed behaviour or gotcha (yesterday's change saves tomorrow's debugging); customers; the public. Prepare the exact messages and get the approvals that outbound messages require. A message counts as told once it is sent, or handed to a named sender who accepted it.
5. **Follow-up.** Where delayed failure is plausible, schedule a check—typically a week later—with the evidence to inspect (logs, usage, error rates, the reporter's confirmation), the pass criteria, and who acts if it fails. Confirm the scheduled job or reminder exists. Report "delivered; follow-up pending" until it passes. An ongoing service needs an accepted maintenance owner rather than one passing check.
