# Issue intake

Turn a trusted label change into one planning request.

## Prerequisites and inputs

An allowed repository, actor and label, a signed delivery or authenticated reconciliation, issue number, immutable ID and current timeline.

## Authorized steps

Read the live issue and its latest label addition or removal. Verify actor ID, repository ID, type, open state and current label. Key the request by repository ID, issue ID and label event ID. Search all items and current work before opening a private planning item. When [Home owner decisions](owner-dispatch.md) are enabled, prepare and route one new-issue plan for Home's validation; Home creates the single canonical item when needed and requests the direct execution decision. No side-chat owner execution question. If the issue already has a verified partial-stage merge, an enabled [next-stage planning](partial-merge-planning.md) route takes precedence for that existing stage and item. Reconcile its native receipt and pending decision; a repeated label or new label event cannot create a duplicate plan or override a hold.

## Restart planning after an approved update

When the installed pair changes, abandon the stale attempt and discard its unsaved draft. Only an initial ACTIVE intake may try once more in the same run. A previously saved plan or submitted approval request disqualifies the request from restart, even if nobody has answered. Never transfer an earlier approval.

1. **Verify the replacement.** Read the independent owner record from the trusted location. Require ACTIVE mode, a matching approved pair, clean trees, correct role, grants and no hold. Reject inconsistent installations before loading their instructions. Reload the complete guidance from the verified pair and repeat every admission check required by the profile, including remote checks.
2. **Resolve uncertain writes first.** Before planning or changing an item, reconcile any uncertain earlier write against authoritative items and delivery receipts for the original key. Never assume a timeout means failure. If its outcome is still unknown, stop.
3. **Check eligibility and ownership.** Revalidate the original repository, open issue and same current owner label event. Stop on removal, replacement, closure or a hold. Search open and closed items, receipts, decisions, claims and work again. If another coordinator owns the request, work exists, a plan was saved or a decision is pending or recorded, preserve it and stop before replanning. Reuse an empty planning item only when this coordinator owns it for this exact key.
4. **Plan once.** Only after these checks pass, prepare a fresh plan immediately against the current project instructions and source revision. Immediately before each private write, recheck both revisions, live issue, label event, grant, holds, ownership, competing work and expected item version. Stop on lost eligibility or ownership. Save one private plan and request one owner decision in this run. Where the profile enables Home decisions and this is a side chat, verify one planning-only handoff to Home in the same run in place of requesting the decision here; Home completes the single canonical plan/decision with readback. Verify both on readback when acting in Home. The restart decision explicitly records the repeated search for existing plans, pending or recorded decisions, claims and workers before save, and the unchanged label event. If the save succeeds but the question is uncertain, reconcile that receipt without recreating the plan.

A second pair change, invalid installation or unavailable evidence ends this attempt. Produce one actionable private diagnostic for the original intake key within the current mode's limits. Leave unresolved eligible work to the existing health check. Never start a third attempt, replay a webhook or add a timer. No implementation, GitHub write, dispatch, merge, publication or deployment follows from this exception.

## When to stop

Ignore samples, PRs, stale, removed or foreign labels. Respect prior decisions, active work and holds. Missing actor or delivery proof requires live reconciliation.

## Verification

Read back one coordinator and a planning-only item. No assignment, public reply or label write. Continue to [planning](planning.md).

Apply [authority](../policies/authority.md), [verification](../policies/verification.md) and [private coordination](../policies/communication.md) throughout.
