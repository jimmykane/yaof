# Six lessons from failures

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
