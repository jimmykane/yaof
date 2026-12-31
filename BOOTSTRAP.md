# Bootstrap YAOF

Open a reviewed YAOF checkout in an Orca workspace and start a fresh agent chat. Send this request to the agent.

```text
Read BOOTSTRAP.md and help me initialize YAOF from this reviewed checkout.
```

The setup uses Orca's native bots and the role instructions in this repository. Begin with a private setup plan.

## 1. Identify the reviewed source

Read [README.md](README.md), [installation](docs/installation.md) and [the current workflows](docs/workflows.md). Verify that the selected role files match the reviewed Git revision and report that revision. For a downloaded archive, establish its reviewed release or commit with the owner. Stop setup if the instruction source cannot be verified. Use the independent roles below as the only bot instruction sources.

## 2. Choose the bots

Propose the independent reviewer as the initial bot. Ask which additional roles the owner wants, along with the intended host and agent. Inspect existing bots to detect naming conflicts and avoid replacing any of their configuration. Use the [private project profile template](examples/project-profile.md) to record the selected scope and reviewed source in the owner's private configuration.

| Bot | Instruction source |
|---|---|
| Independent reviewer | [roles/reviewer.md](roles/reviewer.md) |
| Production monitor | [roles/production-monitor.md](roles/production-monitor.md) |
| Release assistant | [roles/release-assistant.md](roles/release-assistant.md) |
| Acceptance tester (optional) | [roles/acceptance-tester.md](roles/acceptance-tester.md) |

Implementation remains with the ordinary coding agent assigned by the owner. The optional upkeep routines can be configured later through the [workflow guide](docs/workflows.md).

## 3. Initialize the selected roles

After the owner approves the proposed selection, guide them through native Orca bot creation. Where the current chat supports bot creation cards, propose the selected bots and let the owner confirm each creation. Otherwise follow [Orca's bot setup](https://orca.dev/docs/bots) with the owner.

Copy the exact reviewed role file into each newly created bot's own `SOUL.md`. Verify the installed text against the source. Keep private repository details and operational configuration outside YAOF.

Check the settings of the new bots individually. Begin with owner-only requests, approval mode where supported, disconnected project connectors, disabled automations and background routines, and worker delegation off. Preserve existing bots and their settings. The owner can approve additional capabilities separately after the private exercise.

## 4. Verify setup

Report each bot's name, role, host, agent, source revision, instruction verification and connection status. Record the approved instruction snapshot for each initialized bot. Identify blocked or unverified steps. Use the [starter prompts](docs/starter-prompts.md) for each selected role in the muted Evaluation Lab before enabling live repository events.

The bootstrap finishes with a privately testable setup. Follow [installation](docs/installation.md#enable-an-event) and [Orca's security guide](https://orca.dev/docs/bots/security) when the owner chooses a live event and its permissions.

For example, the fictional Lantern project selects only the reviewer. The setup proposes one reviewer with the reviewed `roles/reviewer.md` instruction, waits for the owner's native creation confirmation and verifies the installed text with all project connectors and schedules disabled. A conflicting existing bot name requires the owner to choose a new name.

## Check an existing installation

For a read-only check, send this request from the reviewed checkout.

```text
Read BOOTSTRAP.md and check my existing YAOF installation against
this reviewed checkout.
```

Use the owner's private project profile to identify the exact installed bots. Verify the previous approved source revision and installed instruction snapshot, the current `SOUL.md` text and the candidate role file. Compare the configured scope and bindings with the private profile. Report unchanged roles, available updates, local edits, missing or mismatched bots and unverified settings. Keep native state and files untouched.

## Prepare an update

```text
Read BOOTSTRAP.md and prepare an update of my existing YAOF
installation from this reviewed checkout.
```

First perform the read-only check. Show the proposed instruction diff for each exact bot and identify the new source revision. If its installed instructions match the previously approved shared text, propose the candidate shared text. Where local customization exists, preserve it and show the proposed merged text or report the conflict. A missing prior source, unknown bot identity or unreviewed local edit requires reconciliation before update.

Save the current instruction text and configuration reference privately. Exercise the exact proposed text with the [starter prompts](docs/starter-prompts.md). Leave an update pending while the selected bot has an active run or unresolved owner decision. After owner approval of the exact proposed text, recheck the bot identity and installed source against the preview. Apply only the approved instruction changes through native Orca. Verify the installed text, update the private profile's approved revision and snapshot, and retain the saved version for rollback. Existing bindings, memory and permissions follow their separately approved configuration. Report any uncertain result for reconciliation. To roll back, preview the saved approved instruction snapshot and use the same target, approval and readback checks.

For example, an installed reviewer that exactly matches its previous approved role can receive a proposed shared update. A monitor with a local instruction change remains unchanged until its customized text is reviewed and reconciled. A check request alone produces a report and leaves both bots untouched.
