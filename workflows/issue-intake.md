# Issue intake

Turn a trusted label change into one planning request.

## Prerequisites and inputs

An allowed repository, actor and label, a signed delivery or authenticated reconciliation, issue number, immutable ID and current timeline.

## Authorized steps

Read the live issue and its latest label addition or removal. Verify actor ID, repository ID, type, open state and current label. Key the request by repository ID, issue ID and label event ID. Search all items and current work before opening a private planning item.

## When to stop

Ignore samples, PRs, stale, removed or foreign labels. Respect prior decisions, active work and holds. Missing actor or delivery proof requires live reconciliation.

## Verification

Read back one coordinator and a planning-only item. No assignment, public reply or label write. Continue to [planning](planning.md).

Apply [authority](../policies/authority.md), [verification](../policies/verification.md) and [private coordination](../policies/communication.md) throughout.
