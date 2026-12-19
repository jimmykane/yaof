# Bounded parallel work

Increase throughput while keeping a single writer per scope.

## Prerequisites and inputs

Profile capacity, designated allocator, approved item, write set, dependencies, branch, worktree and active native Runs.

## Authorized steps

Only the allocator may grant a reservation. For a profile-enabled [Home owner decision](owner-dispatch.md), require the direct exact authorization in Home before claiming or starting new issue work there. An explicit platform denial is a stop, not an eligible retry; respect it on every route. Reconcile all pages of Runs, workers and items. Count grants, starting, uncertain, remote and reopened assignments once each. Serialize globally through the sole allocator, one reservation decision at a time, from the final authoritative all-Run capacity and overlap read through the versioned reservation write and its authoritative receipt. Individual item versions serialize only that item; they do not protect the global capacity or write set across different items. Require the native allocator conversation to have exclusive ownership of this sequence, with no parallel claim handlers or tool calls. If exclusivity cannot be established, stop before a claim. Recompute all capacity and scope conflicts after each confirmed reservation before considering the next. Count an uncertain reservation as occupied until authoritative readback resolves it. Queue once when full. Let independent work pass blocked tasks. Check the grant, tip and conflicts again at dispatch.

## When to stop

Shared paths, branches, worktrees, prerequisites, incompatible resources or unclear ownership block overlap. Missing observations never imply a free slot. Preserve the requesting coordinator and route an unanswered handoff privately.

## Verification

Record the receipt before starting. Release after confirmed settlement or verified unused grant. Wake the oldest eligible waiter. CI and private review consume no coding slot. Never let branch maintenance race a writer.

Apply [authority](../policies/authority.md), [verification](../policies/verification.md) and [private coordination](../policies/communication.md) throughout.
