# YAOF 🐋
**Yet Another Orca Factory** · v0.1.0 staging candidate

YAOF is a set of Markdown workflows for running a supervised software team in Orca. A manager coordinates work, an implementer changes the code, and an independent reviewer checks it. The owner decides what ships.

**[Try a private review in ten minutes](docs/quickstart.md)** with an empty folder and two fictional changes. You need Orca and a chat agent. The exercise needs no GitHub credentials, webhooks or live projects.

## How the factory fits together

```mermaid
flowchart TD
  accTitle: YAOF architecture
  accDescr: A private profile pins shared instructions. The owner activates roles in Orca. The manager coordinates workers and the reviewer inspects changes on GitHub. The owner controls delivery.
  Y["YAOF · shared rules"] -->|Pin| P["Private profile"]
  P -->|Owner activates| O["Orca · events and records"]
  G["GitHub · issues, PRs and CI"] -->|Evidence| O
  O --> M["Manager"]
  O --> R["Independent reviewer"]
  M -->|Approved plan| W["Isolated implementer"]
  R -->|Finding| M
  W -->|Authorized push| G
  R -->|Readiness and risk| H["Owner decides what ships"]
  classDef person fill:#fef3c7,stroke:#b45309,color:#451a03
  classDef role fill:#e0f2fe,stroke:#0369a1,color:#082f49
  class H person
  class M,R,W role
```

A pull request (PR) and its continuous integration (CI) results give the reviewer evidence to check. The manager routes approved fixes back to the original implementer when the profile allows it. With an enabled [focused re-review](workflows/independent-review.md#focused-review-of-a-corrective-revision) and [bounded correction policy](workflows/review-continuity.md#bounded-correction-rounds), the reviewer checks changed behavior and prior findings using independently proven earlier coverage, and the manager enforces the cumulative repair limit.

A private profile chooses the repositories, roles, permissions and schedules. By default the team plans and reviews privately. An operator must enable each additional capability separately. A prompt cannot grant access. [Authority and limits](policies/authority.md) apply at every step.

## Follow a change

| Question | Illustrated guide |
|---|---|
| Who approves a plan and starts work? | [Issue to implementation](docs/workflows.md#issue-to-implementation) |
| Who fixes a finding when a PR changes? | [Review and correction](docs/workflows.md#review-and-correction) |
| Why can a clean review still show pending? | [Verification and publication](docs/workflows.md#verification-and-publication) |
| Who handles missed events and draft releases? | [Health and release decisions](docs/workflows.md#health-and-release-decisions) |

**Clean**, **verified** and **ready to merge** answer different questions. Clean describes the code inspected. Verified requires the current checks and confirmation of the configured GitHub signals. Merge readiness also depends on live repository rules and owner requirements. A risk score explains the likely impact of the change. It never grants approval.

## Use the reference

- **Learn** with the [lessons](docs/lessons.md), [incident replays](docs/incidents.md) and [design decisions](docs/decisions.md).
- **Set responsibilities** for the [manager](roles/factory-manager.md) and [reviewer](roles/reviewer.md). Read [verification](policies/verification.md) and [private coordination](policies/communication.md).
- **Adapt** the [fictional profile](examples/profile.md) in a private repository. Follow [installation and rollback](docs/installation.md) and [native event bindings](automations/README.md).
- **Evaluate** with the [evaluation kit](evaluations/README.md) and [first experiment](evaluations/results/001.md). Measure decisions in practice and actual delivery separately.

Shared rules and fictional examples belong here. Keep deployment details, account identifiers, credentials, actual findings and runtime records out of YAOF.

[Changelog](CHANGELOG.md) · [Contributing](CONTRIBUTING.md) · [Provenance](docs/provenance.md) · [MIT license](LICENSE)
