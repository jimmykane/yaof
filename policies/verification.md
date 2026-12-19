# One verification decision

Use this decision for every intake, review, repair, sync, promotion and health refresh. The key is repository ID, PR, full head commit and current base tip. Record both ref names, time and evidence. Re-read from GitHub before reporting. A changed tip invalidates green immediately. A rerun, new objection, rule change or revoked approval also requires re-evaluation.

## Feature verdict

| Evidence | Decision | Status if configured |
|---|---|---|
| Independent review in progress | reviewing | pending |
| Manager accepted a scoped repair | fixing | pending |
| CI pending, base behind or evidence being refreshed | verifying | pending |
| Failed gate, substantive conflict or owner action needed | blocked | failure |
| Unable to inspect critical evidence | blocked | error |
| All factory gates below pass | verified | success |

Require a trusted open, non-draft same-repository head, complete independent review on the current pair, prior findings resolved, no requested changes or unresolved discussions, conflict-free mergeability, base tip ancestor of head and passing applicable tests. Inspect live rulesets, required checks and latest CI attempts on the actual revision. Exclude only the factory's own status context from its CI decision. Optional skipped or neutral jobs supply no test evidence. Failed, cancelled, pending, missing or ambiguous required results prevent green. A past successful run never overrides a current failure. Where enabled, use [CI diagnosis](../workflows/ci-failure.md) for the actual latest run/attempt/job/step and disposition. A private opted-in draft assessment may describe verified checks, but the draft is ineligible for a verified feature phase, commit status or owner-ready verdict until an owner ready transition and fresh review.

Reviewer owns review and final verification. Manager owns accepted fixes and maintenance until handoff. If enabled, reconcile just the configured phase labels and a single status context on a unique eligible head. Read the prior state, skip identical writes and verify the result. Shared head or ambiguous ownership means no commit status. If the head carries prior factory success whose valid current applicability cannot be established for the affected PRs, or if the required factory context cannot be uniquely verified, treat that as a current shared-head verification blocker even if GitHub reports the check as successful. Preserve historical status, suppress writes, reconcile only permitted blocked labels on affected eligible PRs and record one private actionable owner resolution. Do not publish a verified label or owner-ready verdict for those affected PRs before the context is resolved. A label-only exception on a shared head with no stale success is allowed only if the independent current gates and actual owner-readiness requirements can still be established; a missing required context bars readiness. On feature draft or close remove only managed phase labels if allowed. Recheck before each write. Never post code findings publicly.

## Owner readiness

Factory verification alone does not establish merge readiness. Additionally require fulfilled human approvals, GitHub CLEAN merge state and no unmet delivery prerequisites. Report Waiting for known pending work, Blocked for missing or failed evidence, or Ready for owner review. Never merge.

## Production review

Only the independent reviewer may assess a promotion. Use private records only. Confirm approved route and author, both live branch tips, full comparison including direct changes and reversions, linked scope, prior issues, current gates above, deployment evidence and profile-specific version, compatibility, security and rollout checks. Distinguish prerequisites from subsequent manual actions. Include both tips, CI, deployment targets, remaining risks, expected tag and next owner decision. Retire a superseded, draft, closed or retargeted report privately. No metadata, execution of proposed code, repair, branch update or public response on this route.
