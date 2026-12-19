# Bounded repairs

Correct supported findings without an endless revision loop.

## Prerequisites and inputs

Enabled repair and implementation, a private native handoff from the designated reviewer, exact feature pair, open PR, remaining cumulative budget and agreed scope.

## Authorized steps

Manager independently reproduces each finding. Search historical attempts across chats, revisions and workers. Claim the head once. Reserve capacity, count the accepted attempt once before dispatch and follow [implementation](implementation.md) on the same feature branch. Include a regression check.

## When to stop

Skip stale or duplicate requests. A changed head, unverified claim, exhausted budget, scope expansion, failed check or hold stops the repair. Preserve evidence. If separately enabled, a settled checkpoint under an existing repair and maintenance grant may use the single [publication continuation](worker-recovery.md#settled-repair-checkpoint-and-continuation). Otherwise ask the owner once when progress needs a choice. A retry or continuation cannot reset the PR budget.

## Verification

Compare the resulting head remotely. Wait for normal review intake, then reconcile a proven gap once. A final read-only review is allowed even at the limit. Only the reviewer can restore verification.

Apply [authority](../policies/authority.md), [verification](../policies/verification.md) and [private coordination](../policies/communication.md) throughout.
