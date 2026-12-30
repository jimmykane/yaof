# YAOF · lightweight Orca workflows

A small set of native Orca bot instructions for development teams. Let the implementing agent own its task. Use independent bots for PR review, production monitoring and release preparation. GitHub and the project's CI handle merge rules. The owner makes merge and release decisions.

## Active reference

- [Independent PR reviewer](roles/reviewer.md)
- [Optional independent acceptance tester](roles/acceptance-tester.md)
- [Production monitor](roles/production-monitor.md)
- [Release assistant](roles/release-assistant.md)
- [Setup and workflow](docs/workflows.md)
- [Optional weekly maintenance bot](docs/workflows.md#optional-weekly-maintenance)
- [Optional continuous factory improvement](docs/workflows.md#optional-continuous-factory-improvement)
- [Optional workspace skill updater](docs/workflows.md#optional-workspace-skill-updater)

```mermaid
flowchart LR
    A[Owner assigns work] --> I[Implementing agent]
    I --> P[Pull request]
    P --> C[GitHub CI]
    P --> R[Independent reviewer]
    R -->|Findings| I
    C --> O[Owner]
    R --> O
    D[Deployment and scheduled checks] --> M[Production monitor]
    M --> O
    T[Release tag or owner request] --> L[Release assistant]
    L --> O
```

Each bot completes one bounded job and reports its result. There is no standing manager, automatic branch synchronization, repair loop, separate review status or label system, background reconciliation of agent state, or automatic issue intake. Existing platform permissions and project rules still apply.

[Previous supervised factory design](docs/legacy.md) is historical reference. It is not part of this active workflow.
