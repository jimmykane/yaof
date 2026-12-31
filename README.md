# YAOF 🐋

**Yet Another Orca Factory** · lightweight, owner-supervised engineering workflows

Assign implementation directly to a regular [Orca](https://orca.dev/) coding agent that owns its change. Dedicated bots handle independent reviews, production monitoring and release preparation. GitHub and CI supply evidence. You decide what ships.

[**Try your first private review**](docs/quickstart.md) · [Bootstrap YAOF](BOOTSTRAP.md) · [Explore the workflows](docs/workflows.md)

## How it works

```mermaid
flowchart TD
  accTitle: The independent review and acceptance workflow
  accDescr: The owner assigns a task to a regular coding agent. The agent prepares a pull request. CI and an independent reviewer bot assess it. An optional acceptance tester exercises meaningful agreed outcomes after a clean review and successful CI. The owner makes the merge decision.
  H["Owner assigns a task"] --> I["Coding agent opens PR"]
  I --> C["GitHub CI"]
  I --> R["Independent reviewer bot"]
  R -->|Findings or verdict| D["Owner decides what ships"]
  C -->|CI result| D
  R -->|Clean review| A["Optional acceptance test"]
  C -->|Required CI passes| A
  A -->|Advisory outcome| D
  D -->|Owner assigns a fix| I
  classDef owner fill:#fef3c7,stroke:#b45309,color:#451a03
  classDef agent fill:#e0f2fe,stroke:#0369a1,color:#082f49
  classDef evidence fill:#dcfce7,stroke:#15803d,color:#14532d
  classDef optional fill:#ede9fe,stroke:#7c3aed,color:#3b0764
  class H,D owner
  class I,R agent
  class C evidence
  class A optional
```

Each bot handles a bounded responsibility. Acceptance testing is opt-in and runs only when independent evidence adds meaningful confidence. The owner directs any repairs and retains merge, deployment and release authority.

## Choose your bots

Start with the reviewer and add other roles when you need them.

| Bot | When it helps | Result |
|---|---|---|
| [Independent reviewer](roles/reviewer.md) | An eligible pull request opens or changes | Evidence-backed findings or a clean verdict and risk assessment |
| [Production monitor](roles/production-monitor.md) | A scheduled check or verified deployment | Private incident report or daily summary |
| [Release assistant](roles/release-assistant.md) | An eligible tag or an owner request | Verified release draft for your decision |
| [Acceptance tester](roles/acceptance-tester.md) · optional | A meaningful reviewed change with agreed criteria and successful CI | Advisory acceptance result with evidence |

### Optional upkeep

- [Weekly maintenance](docs/workflows.md#optional-weekly-maintenance) identifies verified flaky tests and measurable CI bottlenecks.
- [Continuous factory improvement](docs/workflows.md#optional-continuous-factory-improvement) compares small workflow changes with controls before proposing them.
- [Workspace skill updates](docs/workflows.md#optional-workspace-skill-updater) track approved upstream releases using the native installer.

## Get started

1. Install [Orca](https://orca.dev/docs/install) and configure a supported chat agent such as Codex or Claude Code.
2. Try the [disconnected review exercise](docs/quickstart.md) with two fictional changes in an empty workspace. The exercise needs no GitHub connection.
3. Use the [bootstrap prompt](BOOTSTRAP.md) to select and initialize your bots, or follow the [manual installation guide](docs/installation.md). Keep your scope in the [private project profile](examples/project-profile.md) and try the [starter prompts](docs/starter-prompts.md) for the roles you select.
4. Enable only the native connections and events you have approved. Use the [read-only check and update prompts](BOOTSTRAP.md#check-an-existing-installation) when changing a reviewed installation.

YAOF consists of versioned Markdown instructions. Orca runs the agents and handles their native events. Your project supplies its own permissions, trusted configuration, CI checks and merge rules. Keep credentials, actual findings, deployment details and customer data in your private environment.

## Learn and contribute

The [historical supervised factory](docs/legacy.md) preserves earlier diagrams, experiments and synthetic regression cases for learning. The current workflow starts with the roles above.

[Changelog](CHANGELOG.md) · [Contributing](CONTRIBUTING.md) · [Evaluation method](evaluations/methodology.md) · [Provenance](docs/provenance.md) · [MIT license](LICENSE)
