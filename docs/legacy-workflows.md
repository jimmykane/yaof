# From an issue to a release

> Historical supervised factory walkthrough. See the [archive index](legacy.md) or the [active workflows](workflows.md).

[Plan](#issue-to-implementation) · [Review](#review-and-correction) · [Verify](#verification-and-publication) · [Operate](#health-and-release-decisions)

Follow a fictional change in Lantern, a display library. A user wants the last selected theme to survive a restart. These examples assume a private profile has enabled the capabilities shown. The [practice profile](../examples/profile.md) leaves them off. The linked workflows define the exact conditions.

## Issue to implementation

A planning label asks the manager to investigate. It grants no permission to edit files. In the optional Home workflow, the owner answers in the same private conversation that will assign the work.

```mermaid
flowchart TD
  accTitle: Planning and assignment
  accDescr: The manager checks the issue and proposes a plan. Rejection stops work, revision returns to planning and approval leads to separate execution checks before assignment.
  I["Verified issue event"] --> M["Manager checks prior work"]
  M -->|New request| P["Plan scope, tests and limits"]
  M -->|Already covered| K["Keep the existing decision"]
  P --> H{"Owner in Home"}
  H -->|Revise| P
  H -->|Decline| S["Stop"]
  H -->|Approve| A{"Can work start?"}
  A -->|No| B["Record the blocker"]
  A -->|Yes| W["Reserve an assignment"]
  W --> T["Implement and test"]
  T -->|If authorized| G["Feature PR"]
  classDef person fill:#fef3c7,stroke:#b45309,color:#451a03
  classDef ready fill:#dcfce7,stroke:#15803d,color:#14532d
  class H person
  class G ready
```

Before dispatch, the manager checks scope, capacity, current ownership and execution permissions. For Lantern, the approved plan covers local theme storage and a restart test. Adding account synchronization would change scope. A repeated event for the same plan should reuse the decision. A genuine change to the plan needs a new one. The platform still decides whether each operation may run.

| Responsibility | Workflow |
|---|---|
| Qualify the request and propose a bounded change | [Issue intake](../workflows/issue-intake.md) and [planning](../workflows/planning.md) |
| Route the decision and reserve capacity | [Owner dispatch](../workflows/owner-dispatch.md) and [parallel work](../workflows/parallel-implementation.md) |
| Isolate the implementation and verify delivery | [Implementation](../workflows/implementation.md) and [worker recovery](../workflows/worker-recovery.md) |
| Plan the remaining work after a partial merge | [Next-stage planning](../workflows/partial-merge-planning.md) |

## Review and correction

The reviewer checks the **pair** of commits that defines the comparison. The head is the proposed change. The base is the current tip of its target branch. A change to either invalidates the previous green result. An opted-in profile may reuse independently verified unchanged coverage for a [focused re-review](../workflows/independent-review.md#focused-review-of-a-corrective-revision). The manager uses the same [cumulative correction limit](../workflows/review-continuity.md#bounded-correction-rounds) even when the head changes.

```mermaid
flowchart TD
  accTitle: A finding returns to the original implementer
  accDescr: The reviewer checks the current change. A finding goes back through the manager and original coordinator. The original implementer pushes a fix. A fresh independent review checks it before closing feedback.
  A["Ready PR or new revision"] --> B["Claim the current pair"]
  B --> C["Independent review"]
  C --> D{"Findings?"}
  D -->|Yes| F["Track confirmed findings"]
  F --> M{"Repair covered and budget left?"}
  M -->|No| H["Pause and clarify"]
  M -->|Yes| K["Reserve the repair"]
  K --> O["Resume original implementer"]
  O -->|Push tested fix| A
  D -->|No| V["Check prior discussions"]
  V --> P["Verify CI and other gates"]
  classDef issue fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
  classDef review fill:#dbeafe,stroke:#1d4ed8,color:#172554
  classDef person fill:#fef3c7,stroke:#b45309,color:#451a03
  class F issue
  class B,C review
  class H person
```

Suppose an unknown saved theme leaves Lantern blank. The reviewer identifies the affected line, explains the failure and asks for a fallback test. With public feedback enabled, the reviewer posts a **COMMENT** review with one resolvable thread per new public finding. Reuse an existing open thread for the same problem. Keep sensitive details private.

- **Changes needed.** The manager checks the accepted plan, repair budget, permissions and original session. The original coordinator routes the fix. Missing ownership stops the handoff. A message receipt alone does not prove that the implementer resumed.
- **Under review.** On an eligible new head after requested changes, a profile can replace the changes-needed label with a blue review label. Preserve the findings. The independent reviewer verifies the fix before resolving its own thread, where authorized.
- **Waiting for CI.** When only checks remain, verify the waiting status before retiring the review label. A failed check needs [diagnosis](../workflows/ci-failure.md) before any [repair](../workflows/automatic-repairs.md).
- **Base moved.** Reassess the new comparison. Reuse analysis only under the explicit [clean-sync conditions](../workflows/independent-review.md#review-lifecycle-and-clean-sync-revalidation). A conflict resolution requires fresh review. Follow the [branch update](../workflows/branch-maintenance.md) and [conflict](../workflows/conflict-resolution.md) rules.

See [independent review](../workflows/independent-review.md), [review evidence](../policies/review-evidence.md) and [original implementer continuity](../workflows/review-continuity.md).

## Verification and publication

Lantern’s reviewer confirms the fallback works. A private score of **2/5, low** reflects the small change and focused tests. That evidence remains useful even if GitHub publication stops.

```mermaid
flowchart TD
  accTitle: Verified evidence, GitHub delivery and owner readiness
  accDescr: Save the verdict and risk privately. Check the current evidence and publish one permitted change at a time. Verify each result. A failure goes to reconciliation. A verified result still needs separate owner readiness checks.
  A["Save verdict and risk"] --> B{"Gates pass?"}
  B -->|No| W["Wait or record blocker"]
  B -->|Yes| C["Request one missing write"]
  C --> D{"GitHub result?"}
  D -->|Missing or refused| F["Check the gap privately"]
  D -->|Confirmed, more due| C
  D -->|Both signals confirmed| V["Verified"]
  V --> R["Check merge requirements"]
  V -->|If enabled| S["Publish and verify score"]
  S -->|Confirmed| L["Mirror one risk badge"]
  R -->|Ready| H["Notify owner once"]
  R -->|Blocked| U["Track the unmet rule"]
  classDef ready fill:#dcfce7,stroke:#15803d,color:#14532d
  classDef wait fill:#fef3c7,stroke:#b45309,color:#451a03
  class V ready
  class W,F,U wait
```

The diagram shows a feature with a unique head and both public signals enabled. The last two paths are separate checks. An optional badge never proves merge readiness. Apply the same permission and confirmation rules to optional writes.

1. Save the assessment, unresolved findings, uncertainty and CI evidence privately. If a score lacks support, record why it is unavailable.
2. Check the current pair, assignment, restrictions, discussions, signatures and required checks. Exclude only a positively identified pending status produced by this review itself.
3. For a profile using phase labels and a commit status, confirm the verified label, remove stale phases individually and publish success last. Give the permission reviewer the complete plan. Each request contains **one actor, one target and one write**. Recheck immediately before acting. Read back the result before continuing. Skip proven matches.
4. Only a public score confirmed on the same revision can supply the optional risk label. The scale runs from 1 (minimal) through 2 (low), 3 (moderate) and 4 (high) to 5 (critical). Keep an unpublished score private.
5. Check live merge requirements separately. Only the owner can merge. A production promotion follows a separate private assessment.

### If delivery stops

| What happened | What to do |
|---|---|
| A worker is active or CI is still running | Keep the current responsibility and wait for the relevant event. |
| A finished review has no public result | Check for a real wait or a refusal. After the configured grace period, resume a proven idle original publisher at most once if eligible. |
| A permitted operation provably failed before transmission | Only where enabled, reserve one recovery across all eligible effects for this exact pair. Verify no competing action or effect and obtain fresh permission. |
| The response was lost after sending | Read back the actual outcome. Never replay an uncertain write. |
| The platform refused a request | Preserve it. Never split the denied operation to resubmit it. Only a permitted material evidence correction can be proposed once. A second refusal stops that route. |
| A native approval is pending | Preserve the item version and the existing request. An obsolete control cannot authorize a newer operation. Avoid a second factory question. |

The manager records unresolved delivery once, with the actual next step. A private notice can explain a clean assessment and missing public result without claiming success. See [verification](../policies/verification.md), [individual operations](../workflows/feature-signal-publication.md#separate-native-publication-operations) and [publication recovery](../workflows/review-publication.md).

## Health and release decisions

The manager checks for missed work and, separately, prepares draft releases. An audit might discover a missing draft decision. It cannot grant publication permission.

```mermaid
flowchart TD
  accTitle: Routine health checks and manual releases
  accDescr: The manager reconciles missing work and groups recurring incidents. A verified draft reaches one owner decision. Only the owner publishes an accepted draft.
  H["Scheduled health check"] --> C["Compare Orca and GitHub"]
  C -->|Current or waiting| Q["Stay quiet"]
  C -->|Confirmed gap| G["Route once and verify"]
  G --> A["Audit repeat incidents"]
  C -->|Draft gap| D
  T["Eligible tag event"] --> D{"Draft verified?"}
  D -->|No| W["Wait or record the gap"]
  D -->|Yes| O{"Owner decision"}
  O -->|Changes or hold| P["Leave unpublished"]
  O -->|Accept| R["Owner publishes manually"]
  R --> V["Confirm publication"]
  classDef person fill:#fef3c7,stroke:#b45309,color:#451a03
  classDef ready fill:#dcfce7,stroke:#15803d,color:#14532d
  class O,R person
  class V ready
```

- **Current work.** A scheduled sweep compares open work, approvals, outstanding waits and external results. Its cadence and grace periods come from the private profile. A grace period does not create another timer.
- **Historical coverage.** Where enabled, a daily audit groups distinct incidents by cause. Multiple messages about one failure count once. Missing evidence stays visible as incomplete coverage.
- **Release.** Check the tag and commit, release baseline, notes and any package publication evidence. Read back the saved draft before asking the owner. Reuse the same decision until something material changes. Accepting a draft leaves publication to the owner.

See [factory health](../workflows/factory-health.md), [admission recovery](../workflows/admission-recovery.md), [draft decisions](../workflows/release-readiness.md#draft-ready-for-the-owner) and [private coordination](../policies/communication.md).
