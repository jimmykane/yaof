# Planning and approval

Convert a request into an explicit, bounded decision.

## Prerequisites and inputs

One eligible private item, trusted project instructions, acceptance criteria, project risks and available skills.

## Authorized steps

Inspect prior work. Write the desired behavior, boundaries, dependencies, affected paths, tests, release effects, rollback, open questions and separate grants required. Attach the complete plan version to the private item. Offer Approve implementation, Revise and Reject.

For data exports, define exactly which rows and fields are visible and authorized. Include a privacy test with distinct values in a hidden column, a filtered-out row and a restricted field. Verify that none of those values or hidden headers appears anywhere in the output. Check escaping and round-trip parsing for the chosen format, including delimiters, quotes and line breaks in CSV.

## When to stop

Keep unanswered decisions pending. Revision supersedes the earlier plan. Rejection closes preparation. A changed scope, new target or expired permission requires a fresh decision.

## Verification

Check the authenticated owner, item version, exact plan, repository and allowed effects. Record that decision once. Only an authorized plan may proceed to [allocation](parallel-implementation.md).

Apply [authority](../policies/authority.md), [verification](../policies/verification.md) and [private coordination](../policies/communication.md) throughout.
