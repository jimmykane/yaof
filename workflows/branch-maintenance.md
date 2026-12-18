# Branch maintenance

Bring trusted feature branches up to date without racing the author.

## Prerequisites and inputs

Enabled maintenance and scoped remote write, verified merge event, review request or observed base advance. Require current refs and exclusive ownership.

## Authorized steps

Enumerate all eligible PRs targeting the affected base, including coalesced merges. Inspect live branch tips, ancestry and mergeability. Invalidate outdated verification. For a clean behind branch claim the pair once, recheck both tips and use GitHub Update branch with expected_head_sha equal to the full live head. Skip current branches.

## When to stop

Wait for active writers and holds. Unknown mergeability requires a bounded refresh. Route confirmed conflicts to [conflict resolution](conflict-resolution.md). Exclude forks, protected heads, drafts and production. After an uncertain response inspect state before any further action.

## Verification

An accepted request is asynchronous. Verify the remote new head includes both prior tips and the latest base. Require fresh CI and review. A further base change starts a new assessment.

Apply [authority](../policies/authority.md), [verification](../policies/verification.md) and [private coordination](../policies/communication.md) throughout.
