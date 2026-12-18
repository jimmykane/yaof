# Isolated implementation

Deliver one approved change with reviewable evidence.

## Prerequisites and inputs

Approved plan or validated repair, discovered skills, base SHA, branch, authorized paths, acceptance tests and an exclusive [reservation](parallel-implementation.md).

## Authorized steps

Create or select an isolated Orca worktree on the intended branch. Confirm origin, starting SHA and no foreign changes. Send a native worker the item, scope, verification, stop conditions and return address. Arm [supervision](worker-recovery.md). Run narrow checks after edits and project gates before committing. Stage only owned paths. With separate grants, push normally to the intended feature branch and create or update one draft PR with scope, evidence, limitations and issue links.

## When to stop

Preserve existing edits. Stop on unclear requirements, dirty overlap, denied permissions or failing gates. Record local-only results if push is disabled. A draft awaits a separately authorized transition.

## Verification

Read the final diff and test outcomes. Confirm commit and remote PR head, release the reservation on settlement, then route the eligible head to [independent review](independent-review.md).

Apply [authority](../policies/authority.md), [verification](../policies/verification.md) and [private coordination](../policies/communication.md) throughout.
