# Independent review

Detect concrete introduced defects and produce an evidence-backed verdict.

## Prerequisites and inputs

Signed PR event or authenticated private request, trusted author and repository, reviewer independent of the author, current refs, rules, scope and checks.

## Authorized steps

Resolve production first using [verification](../policies/verification.md). For features, deduplicate by PR and pair, handle draft or close, and begin reviewing only the live head. Where enabled, [CI diagnosis](ci-failure.md) identifies the actual failing step and separates a reproducible defect from a required gate or infrastructure blocker. An authorized private draft assessment follows its explicit diagnostic scope and never publishes phase or readiness. Inspect the full diff, tests, regressions, security, compatibility, prior findings and discussions. Apply [the review instruction](../policies/review-evidence.md). Check coalesced events against both tips. Send validated actionable findings once to the manager by private native handoff with severity, location, counterexample and suggested test. Record receipt.

## When to stop

Discard stale work. Before lengthy review, establish the current eligible phase and record any incomplete signal. Where explicitly enabled, follow [bounded admission recovery](admission-recovery.md) on a transient admission read failure. Send one [maintenance](branch-maintenance.md) request for a behind base, preserving findings. Reuse an existing review or handoff. Escalate unavailable evidence privately. Avoid speculative findings.

## Verification

Reload both refs, CI and conversations. Apply the single verdict policy and [guarded feature signal publication](feature-signal-publication.md) if enabled. Verify independent pre-publication eligibility and all non-self gates, then read back the paired outputs and actual owner readiness. Record precise denial/recovery evidence and next owner if an action is refused. Never implement a fix, post a public review or grant approval.

Apply [authority](../policies/authority.md), [verification](../policies/verification.md) and [private coordination](../policies/communication.md) throughout.
