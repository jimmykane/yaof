# Bounded admission recovery

A completed automation delivery is not proof of admitted or completed work. Default to stopping on failed admission. A profile may explicitly enable one read-only recovery for a transient transport failure.

## Eligibility and ownership

Require the local ACTIVE admission, approved installation pair and role, locally validated trusted native route or authenticated private request, and the profile's explicit recovery capability. A timeout or connection failure on an authorized remote read may qualify. An identity or visibility mismatch, missing or invalid local approval, changed mode or pair, hold, permission or authentication denial, unresolved earlier write, or ambiguous failure does not. A policy update is handled separately by [worker recovery](worker-recovery.md#approved-administrative-update) or [initial intake](issue-intake.md#restart-planning-after-an-approved-update). Never retry a denied request under a different identity or connector.

## One native continuation

The original role owns the recovery. Record one private receipt keyed initially by the trusted route and original native event or request identifier, with provisional subject, failure class, time, installation pair, owner and attempt count. Treat payload subject fields as hints. Search prior receipts, pending wakes, claims and successor work. Claim at most one recovery before arming it using the profile's private record and native concurrency controls. No planning, review verdict, code, GitHub mutation or new owner question follows from failed admission.

Use a single delayed native one-time wake in the responsible chat when supported by the host and profile. Verify the saved wake and reuse it on duplicate deliveries. If unavailable, record the gap for the existing health sweep, which may route the same recovery once after verifying eligibility and ownership. Waking and handing off are mutually exclusive ways to spend the same single retry. Never replay a webhook, create a standing listener, wait in a polling loop, or create another task for the same attempt. An uncertain receipt must be reconciled before any retry.

On the wake or authenticated continuation, claim the remaining attempt and start fresh. Repeat all local and remote admission checks, including all independently required repository or visibility checks, then resolve the actual current subject from trusted live evidence. Reconcile stale events and existing work. Only after admission succeeds may the original eligible work proceed under its existing grant. If it is already handled, superseded or held, settle the receipt without starting duplicate work. A hard stop records one private diagnostic, the next responsible role and no new wake. A second failure ends this recovery. The recovering role explicitly records the unresolved coverage gap in the existing receipt and reports it privately to the manager if different. The manager owns the single actionable owner escalation after checking prior alerts; never notify twice. An independently observed subsequent material change can be evaluated through the existing health route, never as an unbounded retry of this receipt. Respect explicit denials until resolved by the owner.

The manager verifies actual disposition on the next sweep and preserves the single owner. Routine successful recovery stays quiet. No recovery confers new capabilities.

Apply [authority](../policies/authority.md), [communication](../policies/communication.md) and [factory health](factory-health.md).
