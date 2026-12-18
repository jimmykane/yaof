# Factory health

Detect missed work and broken integrations independently of delivery success.

## Prerequisites and inputs

One scheduled manager, trusted scope, grace periods, last completed sweep, native runs, mail, items, hooks and live paginated GitHub reads.

## Authorized steps

Claim a single sweep. Compare enabled bindings and delivery metadata with current labeled issues, PRs, CI attempts, discussions, tags and releases. Check closed items and receipts too. Invalidate stale green immediately. After grace, route one missing plan, review, handoff, phase refresh or production reassessment to its owner. Reconcile eligible releases through [release readiness](release-readiness.md).

## When to stop

Respect holds. Deduplicate by subject, both tips, gap and material evidence. Record first observation if timing is unknown. A failed redundant hook is a separate incident. A delivered event alone proves no outcome. Avoid redelivery, connector edits, worker intervention or new approval. Escalate unresolved idle requests once on the next sweep.

## Verification

Record completion, coverage and gaps. Verify receipts and later outcomes, close resolved incidents and group actionable alerts privately by cause. Stay silent on healthy, duplicate and legitimately waiting work.

Apply [authority](../policies/authority.md), [verification](../policies/verification.md) and [private coordination](../policies/communication.md) throughout.
