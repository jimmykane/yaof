# Release readiness

Prepare an accurate private draft, present a publication decision to the owner, and retain an independent promotion assessment.

## Prerequisites and inputs

For a promotion route to [production review](../policies/verification.md) immediately. For notes require a configured repository, baseline, version policy, trusted tag event or authenticated live reconciliation, draft grant and authenticated access to prior releases including drafts.

## Authorized steps

Process eligible versions in ascending order. Verify origin, remote tag and peeled commit, mainline ancestry, package identity and version. Apply the profile’s registry gate. Compare against the immediately preceding eligible stable tag on this history, including unpublished drafts. Inspect full local `git log OLD..NEW`, `git diff --stat OLD NEW` and focused patches. Reconcile direct commits, merged PRs, reverts, dependencies and contributor credit. Read two or three earlier published releases for style. Describe net changes and rollout limits.

## When to stop

Hold on missing publication, ambiguous ancestry, moved tags, unknown draft access or incomplete diff. Check all release pages and open and closed items. Respect existing drafts and releases. An uncertain save or vanished draft needs investigation. Never overwrite or recreate.

## Verification

Claim one manager item per repository and tag, retaining its original peeled SHA. Revalidate both refs, publication evidence, hold and absence immediately before a single `gh release create TAG --repo OWNER/REPO --draft --verify-tag --title TITLE --notes-file FILE` using validated values and private notes outside Git. Read back the immutable release ID, draft flag, private draft URL, tag, body, title and peeled commit. Record the verified evidence on the same item. The owner alone publishes.

## Draft ready for the owner

1. A verified, eligible, unpublished draft with complete notes and no unresolved gate or hold requires a publication decision. Confirm GitHub identity, current tag and registry evidence where applicable, the saved release ID and content, item ownership and prior owner decisions immediately before the item update. The draft must have a verified manager creation receipt or separately authorized adoption. A published release or a draft with uncertain ownership or notes is not a new ready decision.
2. Use the existing manager item. Set its current version to `needs-you` with a concise private comment containing the package or app name, version and authenticated GitHub draft link. Ask the owner to review the draft, with the options **Approve draft (publish manually)**, **Request changes**, and **Keep draft on hold**. Recommend the first only when every readiness criterion passes. Use native `orca bot item set ITEM --expected-version VERSION --status needs-you --comment CONTEXT --ask QUESTION --option OPTION ... --recommended 1`. Record the exact draft ID, tag, commit, notes evidence and decision receipt privately. Read back the version, Needs you status and unanswered question with its choices. This native question is the owner notification. Return `NO_REPLY` for the routine successful delivery; no second alert or external message.
3. Before any later tag event, health sweep or owner answer, reconcile the same release item and actual release state. Preserve an equivalent unanswered question, an approved draft awaiting manual publication, a revision request, an explicit hold, and owner closure or cancellation. Identical evidence and decision require read-only confirmation and `NO_REPLY`; do not edit the item, refresh evidence or send another receipt. Only when evidence materially changes but the decision remains identical, refresh the private evidence without changing the pending question or generating a notification. For a legacy manager-closed item that only recorded draft creation, reopen that same item once only when the exact tracked draft is still eligible and the history proves there was no owner closure, hold, answer, successor or pending equivalent decision. Re-read its version after reopening and then post the one Needs you decision. Never create a duplicate item, draft or question. If ownership or prior closure cannot be verified, report one private diagnostic and preserve the draft.

## After the owner answers

- **Approve draft (publish manually)** records acceptance of that exact draft; it grants no GitHub write. Revalidate the release and the authenticated answer. Keep the same item waiting for the owner's manual publication in GitHub and reconcile it on the existing health sweep. The approved notes and tag must still match.
- **Request changes** records the requested revisions privately. Clarify only missing scope; preserve the draft until any separately authorized exact revision is prepared, saved and read back. Ask once about a materially revised, verified draft. This workflow grants no new draft-edit authority.
- **Keep draft on hold** records the owner's explicit deferral, preserves the draft and remains quiet on unchanged sweeps. Wait for an authenticated new owner decision.
- When a fresh authenticated read confirms the same release ID is published (draft flag false, verified tag and commit, current notes match), retire the obsolete publication question and settle the manager item once, retaining the actual publication evidence. If it was closed by the owner, preserve that closure. Do not equate notes approval with publication, package publication, production deployment or activation.
- Missing, retagged, moved, mismatched or unverified draft evidence invalidates readiness. Keep the item from claiming readiness, preserve the draft, and issue one private diagnostic or specific decision for a materially new blocker. Do not recreate, move tags, overwrite, publish, merge or deploy. Do not release an unresolved hold.

Apply [authority](../policies/authority.md), [verification](../policies/verification.md) and [private coordination](../policies/communication.md) throughout.
