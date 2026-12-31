![Three orcas at software coding, review and testing desks in an illustrated workshop, with a human overseeing the work](docs/images/yaof-cover.webp)

# YAOF

**Yet Another Orca Factory**

A lightweight collection of versioned Markdown workflows for owner-supervised engineering in [Orca](https://orca.dev/).

[**Bootstrap YAOF**](BOOTSTRAP.md) · [Try a private review](docs/quickstart.md) · [Explore the workflows](docs/workflows.md) · [MIT license](LICENSE)

Assign implementation directly to a regular coding agent. Independent Orca bots review the change, monitor production and prepare release drafts. GitHub and CI supply evidence. The owner directs repairs and decides what ships.

## Get started

1. [Install Orca](https://orca.dev/docs/install) and configure a supported chat agent such as Codex or Claude Code.
2. Clone or download YAOF and open the reviewed checkout in an Orca workspace.
3. Start a fresh chat and paste the following request.

```text
Read BOOTSTRAP.md and help me initialize
YAOF from this reviewed checkout.
```

The [bootstrap guide](BOOTSTRAP.md) helps you select bots, install the exact role instructions and verify their private setup. You confirm each bot's creation. The [manual installation guide](docs/installation.md) covers the same setup.

Try the [disconnected review exercise](docs/quickstart.md) in an empty workspace before enabling any live repository events. You can try it without a GitHub connection.

## How it works

The coding agent owns the change. Review and CI run independently. Acceptance testing is optional and exercises agreed, meaningful outcomes after a clean review and successful required CI.

```mermaid
---
config:
  flowchart:
    useMaxWidth: false
    nodeSpacing: 32
    rankSpacing: 28
---
flowchart TD
  accTitle: Owner-supervised review and acceptance
  accDescr: The owner assigns work to a regular coding agent. The resulting pull request receives independent review and CI. If both succeed and the change warrants independent acceptance, an optional tester provides advisory evidence. The owner assesses the results and decides whether to ship or assign a repair.
  I["Coding agent opens PR"] --> R["Reviewer bot"]
  I --> C["GitHub CI"]
  R -->|Verdict| D["Owner decision"]
  C -->|Checks| D
  R -.->|Clean| A["Acceptance bot (optional)"]
  C -.->|Pass| A
  A -->|Advisory| D
  classDef owner fill:#fef3c7,stroke:#b45309,color:#451a03,stroke-width:2px
  classDef coding fill:#e0f2fe,stroke:#0369a1,color:#082f49
  classDef bot fill:#ccfbf1,stroke:#0f766e,color:#134e4a
  classDef evidence fill:#f1f5f9,stroke:#64748b,color:#0f172a
  classDef optional fill:#ecfdf5,stroke:#0f766e,color:#134e4a,stroke-dasharray:4 3
  class D owner
  class I coding
  class R bot
  class C evidence
  class A optional
```

The owner retains merge, deployment and release authority. A finding returns to the implementing agent when the owner assigns a repair.

## Choose your bots

Start with the reviewer and add independent responsibilities as needed.

| Bot | When it runs | Result |
|---|---|---|
| [Independent reviewer](roles/reviewer.md) | Eligible pull request opens or changes | Actionable findings or a clean verdict and risk assessment |
| [Production monitor](roles/production-monitor.md) | Schedule or verified deployment | Private incident report or daily summary |
| [Release assistant](roles/release-assistant.md) | Eligible tag or explicit owner request | Verified release draft for your decision |
| [Acceptance tester](roles/acceptance-tester.md) · optional | Meaningful reviewed change with agreed criteria and successful CI | Advisory result tied to the tested revision |

### Optional upkeep

- [Weekly maintenance](docs/workflows.md#optional-weekly-maintenance) — address verified flaky tests and measurable CI bottlenecks.
- [Continuous factory improvement](docs/workflows.md#optional-continuous-factory-improvement) — compare small workflow changes with controls before proposing them.
- [Workspace skill updates](docs/workflows.md#optional-workspace-skill-updater) — track approved upstream releases using the native installer.

## Configure and maintain your setup

| Guide | Use it to |
|---|---|
| [Private project profile](examples/project-profile.md) | Keep per-project scope, identities, triggers and permitted effects in your private configuration. |
| [Starter prompts](docs/starter-prompts.md) | Practice all four bot roles with eight fictional cases before connecting to live projects. |
| [Check and update](BOOTSTRAP.md#check-an-existing-installation) | Inspect installed instructions, preview updates and preserve local customizations. |
| [Evaluation method](evaluations/methodology.md) | Measure proposed changes with independent controls and held-out examples. |

Orca supplies the native bots and events. Your project supplies trusted instructions, permissions, CI checks and GitHub merge rules. Keep credentials, actual findings, deployment details and customer data in your private environment.

## Learn and contribute

Explore the [historical supervised factory](docs/legacy.md) for earlier illustrated workflows, incident replays and experiments. The independent bots and guides above describe the current design.

[Changelog](CHANGELOG.md) · [Contributing](CONTRIBUTING.md) · [Provenance](docs/provenance.md) · [MIT license](LICENSE)
