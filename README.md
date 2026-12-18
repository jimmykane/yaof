# YAOF 🐋
**Yet Another Orca Factory** · v0.1.0 staging candidate

Build, operate and continuously improve your own supervised AI software engineering team.

Start with a [ten-minute exercise](docs/quickstart.md). A manager turns an issue into a decision. A separate reviewer inspects a small change. Both work privately with synthetic inputs. You need Orca and an available chat agent. No project credentials, hooks or live repositories are needed for the exercise.

```mermaid
flowchart LR
  Y[YAOF commit] -->|Git submodule| P[Your private profile]
  P --> M[Manager]
  P --> R[Independent reviewer]
  S[Discovered skills] --> W[Isolated workers]
  M -->|Approved plan| W
  W -->|Verified revision| G[GitHub]
  G -->|Evidence| R
  R -->|Private finding| M
  R -->|Recommendation| H[Owner]
  H -->|Decision| M
  M -->|Reconcile| G
```

## Choose a starting point

| Goal | Start here |
|---|---|
| Teach a team | [Twelve practical lessons](docs/lessons.md) and [six incidents](docs/incidents.md) |
| Define responsibilities | [Manager](roles/factory-manager.md), [reviewer](roles/reviewer.md), [authority](policies/authority.md) |
| Operate safely | [Verification](policies/verification.md), [communication](policies/communication.md), [native bindings](automations/README.md) |
| Adapt to your project | [Example profile](examples/profile.md), [installation and rollback](docs/installation.md), [decisions](docs/decisions.md) |
| Measure quality | [Evaluation kit](evaluations/README.md) and [first experiment](evaluations/results/001.md) |

The factory consists of ordinary Markdown read by agents in Orca. Git pins the instructions. Orca owns execution, receipts and scheduling. The operator configures access and enables each capability separately. Prompts cannot enforce permissions. Keep credentials and action scopes as narrow as the task permits.

See [provenance](docs/provenance.md), [changes](CHANGELOG.md), [contribution guidance](CONTRIBUTING.md) and the [MIT license](LICENSE).
