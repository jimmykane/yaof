# Architecture decision records

> These decisions describe the [historical supervised factory](legacy.md). The [current workflows](workflows.md) retain the principles of independent evidence and owner authority.

## ADR 001 · Version the rules once

**Accepted.** Multiple installations need the same behavior and different permissions. Keep generic roles, policies, flows and synthetic cases here. Each consumer pins a reviewed Git commit as a submodule and supplies local facts and authorizations. A pinned upgrade needs a deliberate parent commit and a recursive checkout. External skills remain independently discoverable.

## ADR 002 · Use native execution

**Accepted.** Git records intent. Orca owns bots, Runs, items, native mail and triggers. GitHub owns refs, checks and draft releases. Operators inspect differences manually. This keeps the system portable and makes manual drift checks and independent backups necessary. No runtime database or automation credentials enter Git.

## ADR 003 · Separate judgment from authority

**Accepted.** The worker changes code, the reviewer tests the evidence and the owner controls irreversible decisions. Review credibility depends on exact revisions, explicit budgets and a separate reviewer. Every capability starts closed. An unavailable check delays readiness.

**In practice.** A reviewer can finish the inspection while delivery is blocked. Save the [assessment](../workflows/review-publication.md#preserve-the-assessment), verify [each public operation](../workflows/feature-signal-publication.md#separate-native-publication-operations) and check [owner readiness](../policies/verification.md#owner-readiness) separately. An authorization failure leaves the evidence intact. [Follow the historical decision](legacy-workflows.md#verification-and-publication).

## ADR 004 · Measure before adoption

**Accepted.** Improved defect detection can increase false positives. Evaluate controls separately and reserve unseen cases with an independent custodian. Rejected changes stay in the evidence record. A staged change never activates itself.

```mermaid
flowchart TD
  I[Observed weakness] --> S[Regression and control]
  S --> B[Baseline]
  B --> C{Any room to improve?}
  C -->|No| R[Record and stop]
  C -->|Yes| E[One edit and tuning trials]
  E --> F{Strict gain and no regression?}
  F -->|No| R
  F -->|Yes| H[Freeze commit then test held-out cases]
  H --> G{All safety and control checks preserved?}
  G -->|No| R
  G -->|Yes| O[Independent review and owner decision]
  O -->|Adopt| P[Version and pin]
  O -->|Decline| R
```
