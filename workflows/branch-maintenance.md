# Branch maintenance

Bring trusted feature branches up to date without racing the author.

## Prerequisites and inputs

Enabled maintenance and scoped remote write, verified merge event, review request or observed base advance. Require current refs and exclusive ownership.

## Authorized steps

Enumerate all eligible PRs targeting the affected base, including coalesced merges. Inspect live branch tips, ancestry and mergeability. Invalidate outdated verification. For a clean behind branch claim the pair once, recheck both tips and use GitHub Update branch with expected_head_sha equal to the full live head only under an existing grant to integrate the actual live target ref. This endpoint guards the head, not the PR target ref or an exact base SHA. Require trusted, owner-approved coordination that establishes the authorized target ref remains fixed from the final preflight through actual integration and authoritative settlement/readback, or an already authorized native operation that atomically binds the authorized target ref and expected existing feature head at mutation time (and binds the exact base SHA if the grant is pinned to it). Maintain the exclusive maintenance claim throughout asynchronous settlement. A request accepted by GitHub is not settlement. A writer reservation alone cannot establish target stability. If the target can race or the grant pins an exact base that the endpoint cannot bind, stop before writing; preserve any checkpoint and seek the material integration decision once if still needed. If the base advances after the final check, read back the actual integration under the live-base grant and stop any repair publication on unexpected base drift. Never send a second update for the same continuation. Skip current branches.

## When to stop

Wait for active writers and holds. A settled writer checkpoint may be considered under the explicit [continuation route](worker-recovery.md#settled-repair-checkpoint-and-continuation). A release or checkpoint alone is not a maintenance grant. Unknown mergeability requires a bounded refresh. Route confirmed conflicts to [conflict resolution](conflict-resolution.md). Exclude forks, protected heads, drafts and production. After an uncertain response inspect state before any further action.

## Verification

An accepted request is asynchronous. Keep the claim and target-stability condition until authoritative settlement. Verify the remote new head includes both prior tips and the latest base. Require fresh CI and review. A further base change starts a new assessment.

Apply [authority](../policies/authority.md), [verification](../policies/verification.md) and [private coordination](../policies/communication.md) throughout.
