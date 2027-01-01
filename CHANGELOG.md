# Changelog

## 0.2.0 · 2027-01-01

- Give concurrent tickets independent implementing agents, worktrees and branches, and finish applicable local verification before PR readiness.
- Check the full proposed change against its agreed scope and preserve unrelated work.
- Carry forward verified results for unchanged inputs, rerun affected or required checks, and retry failures when new evidence supports another attempt.
- Add synthetic verification and bounded-retry cases with a measured comparison.
- Clarify installation of the public upstream reference and a private consumer profile.

## 0.1.0 · 2026-12-31

- Three independent, focused roles for review, monitoring and release preparation.
- Optional acceptance testing for meaningful changed outcomes, with reuse of verified evidence.
- Optional weekly maintenance, measured workflow improvement and native workspace skill updates.
- Use owner-directed implementation, independent native bot responsibilities and project-owned CI and merge rules.
- Retain earlier design and evaluation materials as historical reference.
- Add a visual overview, disconnected independent-review quickstart, current installation guide and an explicit historical index.
- Add private starter exercises for every active bot, a project configuration template and read-only bootstrap checks with reviewed instruction updates.

## Historical design · pre-release reference

The former YAOF design contains two role guides, four shared policies and [18 workflows](docs/legacy-workflows.md). This entry preserves the earlier, unreleased staging candidate.

### Planning and implementation

- Validate issue events, prepare a bounded plan and keep one decision per material change. An optional Home workflow lets the owner answer where the manager will dispatch the work.
- Reserve isolated workers within a capacity limit. Preserve ownership and attempt history across interruptions. A partial merge can lead to a new proposal for the outstanding scope.
- Handle eligible branch updates, mechanical conflicts, failed CI and private draft diagnosis under separate grants.

### Review and publication

- Support consumer-controlled manual base synchronization, preserving independent reviews and CI while disabling automatic maintenance claims and writes.

- Reconcile ready PR events with live head and base commits. Support fresh independent reviews and narrowly defined reuse of analysis after a clean base update.
- Allow an opt-in correction when a private coordination edit demonstrably failed validation before taking effect. Keep permission refusals and uncertain outcomes on hold.
- Allow opted-in independent read-only review of a committed revision while its original writer and CI are active. Keep actual review holds, current-revision verification and exclusive writing intact.
- Track confirmed findings in review threads when enabled. Route approved repairs back to the original implementer. Verify corrections independently.
- Allow an opt-in owner conversation-resolution route when the limited review app cannot close independently cleared threads. A signed conversation update rechecks actual gates using valid same-pair evidence.
- Offer opt-in focused re-reviews with complete evidence-backed coverage and bounded correction rounds using the existing cumulative repair budget. Preserve full inspection when coverage or impact is uncertain.
- Complete an eligible final verified COMMENT once, independently of status recovery and cosmetic labels. Check actual inline reply bodies before treating an empty review header as missing feedback.
- Offer opt-in authoritative commit status with optional phase and risk displays. Retain all independent readiness checks and native refusals; reconcile old display labels before adding a competing phase.
- Save the verdict and risk before public delivery. Show an optional review phase, including an independently opted-in visible pending verification phase, and a single risk label based on a confirmed public score.
- Request and verify one write at a time. Preserve permission decisions and existing requests. Distinguish a failed delivery from a failed review and from an unmet merge requirement.

### Health, releases and learning

- Separate current work checks from historical audits. Track recurring incidents without counting duplicate deliveries.
- Present one owner decision for a verified release draft. The owner publishes manually.
- Add a [visual guide](docs/legacy-workflows.md), [practice lessons](docs/lessons.md), [incident replays](docs/incidents.md) and a [disconnected evaluation kit](evaluations/README.md).

### Adopting this revision

The earlier private defaults, [profile checklist](examples/profile.md), [event bindings](automations/README.md) and installation and rollback instructions are retained as [historical reference](docs/legacy.md).

See the [manual release policy](CONTRIBUTING.md#releases) for current versioning and publication.
