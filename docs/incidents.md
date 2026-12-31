# Incident replays

> Teaching cases from the [historical supervised factory](legacy.md).

These are reconstructed teaching examples. Identifiers, work products and timelines are omitted. Each replay uses synthetic evidence.

| Problem | Evidence | Decision and remedy | Remaining limitation | Replay |
|---|---|---|---|---|
| Retired hook returns 410 | Another subscription delivered and the matching review exists | Track endpoint health separately. Raise one maintenance alert and preserve the review | Success on one subject cannot prove future coverage | [Duplicate hook](../evaluations/scenarios/health/01.md) |
| Green PR fell behind | CI tested an earlier pair. Base advanced | Invalidate readiness, update only an eligible feature and rerun verification | Another merge can move the base during CI | [Base drift](../evaluations/scenarios/review/05.md) |
| Comparison hides hundreds of changes | GitHub showed 300 files while local history contained over a thousand | Compare pinned Git objects and reconcile with PR evidence | Missing objects or tag movement still block drafting | [Truncation](../evaluations/scenarios/releases/02.md) |
| Better detection also raised a false alarm | An earlier reviewer change improved seeded detection but flagged a corrected held-out example | Reject the candidate. Grade clean controls independently | Tiny sets cannot bound the real false-positive rate | [Reviewer controls](../evaluations/rubrics/reviewer.md) |
| Quiet worker appears stalled | The dependency continued to report progress | Preserve the worker and arrange a bounded check | Missing liveness data needs human inspection | [Waiting](../evaluations/scenarios/recovery/01.md) |
| Tag and package disagree | A registry version can lag the tag or refer to another commit | Wait for absence and escalate a mismatch. Verify exact package and commit | Registry access failure leaves eligibility unknown | [Registry mismatch](../evaluations/scenarios/releases/01.md) |

See [GitHub’s comparison API](https://docs.github.com/en/rest/commits/commits#compare-two-commits) for the file-list limitation.

## Review and delivery failures

### A correction arrives during review

The PR still shows changes needed. The author says the defect is fixed, and two deliveries mention the same update. First verify the current commits and who owns the review. A new accepted revision can enter re-review. A duplicate event or an author assertion cannot clear the finding. The reviewer checks the fix and reuses the original discussion.

[Replay the revised PR](../evaluations/scenarios/review-after-fixes.md) · [Check the handoff](../workflows/review-continuity.md)

### A clean review still shows pending

The reviewer found no issues. CI passed. An attempted publication stopped before GitHub confirmed the change. Check the saved verdict and the latest status independently. Preserve the verdict, identify the missing write and keep the original publisher responsible. A completed automation run alone cannot establish publication.

[Replay a delivery gap](../evaluations/scenarios/review-publication.md) · [Check the recovery limit](../workflows/review-publication.md#one-bounded-recovery)

### The approval points to yesterday’s record

A permission request names a version of the review item. A later note has already advanced it. Compare the request with the current version before advising the owner. Preserve any still-current request by deferring edits. A stale request cannot be reused, and splitting a refused action cannot restore authority. Report the unresolved step once.

[Replay the interruption](../evaluations/scenarios/publication-handoff.md) · [Check the version guard](../workflows/feature-signal-publication.md#return-a-terminal-outcome)

### A score outlives the change

A new commit arrives after the reviewer published a low risk score. Treat the previous score as history. Clear a stale display only where authorized. Reassess the new comparison, then check the new public review before showing its score. A private score alone never qualifies.

[Replay the badge decision](../evaluations/scenarios/mobile-risk.md) · [Check the source of the score](../workflows/review-continuity.md#mobile-risk-label)

### A release draft has no owner decision

An earlier run marked the item complete after creating the draft. Confirm the saved release, notes and tag, then check for an existing question or hold. Surface one missing decision on the same item. A repeated event leaves an unanswered question alone. Publication still requires the owner.

[Replay the missing decision](../evaluations/scenarios/releases/05.md) · [Check the duplicate control](../evaluations/scenarios/releases/06.md)
