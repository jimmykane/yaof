# Worker recovery

Distinguish a stopped worker from a legitimate wait.

## Prerequisites and inputs

Coordinator, reservation, current Run, Task, Dispatch, progress evidence, limits and a native reminder if enabled.

## Authorized steps

Handle completion and escalation mail immediately. Keep one next wake per active dispatch. On wake inspect worker-list, worker-show, bounded worker-read, dependencies, item and mail. Preserve known long operations. After the configured quiet period send one non-interrupting status request only to a confirmed live idle worker with authorized work remaining.

## When to stop

Ignore obsolete wakes. A hold, ambiguous liveness, human prompt or failed test cannot trigger a restart. Escalate once after the follow-up interval. Only the coordinator may retry a confirmed settled transient failure after the cause clears, within budget, using the same Task, preserved worktree and latest failed Dispatch as retry-of. Never kill or duplicate a worker for silence.

## Verification

Check that the predecessor has settled, the grant and approval remain valid and the new receipt refers to that Task. Re-arm supervision, maintain repair count and release on settlement.

Apply [authority](../policies/authority.md), [verification](../policies/verification.md) and [private coordination](../policies/communication.md) throughout.
