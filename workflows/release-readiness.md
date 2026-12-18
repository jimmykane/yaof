# Release readiness

Prepare an accurate private draft and an independent promotion assessment.

## Prerequisites and inputs

For a promotion route to [production review](../policies/verification.md) immediately. For notes require a configured repository, baseline, version policy, trusted tag event or authenticated live reconciliation, draft grant and authenticated access to prior releases including drafts.

## Authorized steps

Process eligible versions in ascending order. Verify origin, remote tag and peeled commit, mainline ancestry, package identity and version. Apply the profile’s registry gate. Compare against the immediately preceding eligible stable tag on this history, including unpublished drafts. Inspect full local `git log OLD..NEW`, `git diff --stat OLD NEW` and focused patches. Reconcile direct commits, merged PRs, reverts, dependencies and contributor credit. Read two or three earlier published releases for style. Describe net changes and rollout limits.

## When to stop

Hold on missing publication, ambiguous ancestry, moved tags, unknown draft access or incomplete diff. Check all release pages and open and closed items. Respect existing drafts and releases. An uncertain save or vanished draft needs investigation. Never overwrite or recreate.

## Verification

Claim one item per repository and tag, retaining its original SHA. Revalidate both refs, publication evidence, hold and absence immediately before a single `gh release create TAG --repo OWNER/REPO --draft --verify-tag --title TITLE --notes-file FILE` using validated values and private notes outside Git. Read back ID, draft flag, tag, body, title and commit. Send a private link to the owner. Never publish.

Apply [authority](../policies/authority.md), [verification](../policies/verification.md) and [private coordination](../policies/communication.md) throughout.
