# Set up YAOF in Orca

[Back to YAOF](../README.md) · [Private review exercise](quickstart.md)

Clone or download YAOF from this repository's Code menu. Use a reviewed revision, an up-to-date Orca installation and a configured agent. Start with one role in a private environment. The owner supplies repository instructions, permitted actions and the actual event filters.

For guided initialization, open the checkout in an Orca chat and use [BOOTSTRAP.md](../BOOTSTRAP.md). To create each bot yourself, follow the manual steps below.

## Create a dedicated bot

1. In Orca's Bots area, create a bot from scratch for the [independent reviewer](../roles/reviewer.md). Choose its host and agent. See Orca's [bot setup](https://orca.dev/docs/bots).
2. Set its purpose to the reviewed Markdown for that role (in the bot's instruction file, or `SOUL.md`). Keep a copy of the exact approved revision. Use the same approach for the [production monitor](../roles/production-monitor.md), [release assistant](../roles/release-assistant.md) and optional [acceptance tester](../roles/acceptance-tester.md), one bot per responsibility.
3. Review its native access, who can ask, approval mode and any default background routines. Start with project connectors and automations disabled. Keep worker delegation off for these bounded advisory roles. Read [Orca's bot security guide](https://orca.dev/docs/bots/security) before granting tools.
4. Run the [starter prompts](starter-prompts.md) for each selected role first. Then give the bot one manual, authorized read-only job in a disposable or trusted repository. Verify the result and actual tool activity before allowing any external writes.

Copy the [private project profile template](../examples/project-profile.md) into your private configuration. Store repository selectors, event action filters and account identities privately. Keep credentials in their native approved credential mechanism and operational endpoints and real evidence in the owner's private environment. Avoid loading bot instructions from a feature PR. An instruction file describes intended behavior. Use native access controls and GitHub repository rules to enforce the available permissions.

## Enable an event

Choose the relevant [workflow](workflows.md) and add a native connector or schedule only when it is needed. Orca documents [connectors](https://orca.dev/docs/bots/connectors) and [scheduled automations](https://orca.dev/docs/cli/automations).

| Role | Typical native trigger | Initial exercise |
|---|---|---|
| Reviewer | Ready pull request or eligible revision event | Verify repository, head and base, then report a private finding or clean verdict |
| Production monitor | Owner-defined schedule or verified deployment signal | Inspect a bounded window of authorized synthetic or sanitized evidence |
| Release assistant | Eligible release tag or owner request | Inspect eligibility and draft requirements |
| Acceptance tester (optional) | A PR-specific wait for successful required CI after a clean review | Evaluate one agreed meaningful outcome in isolation |

If publication is enabled, verify the identity and allowed destination for each role. Confirm that duplicate events do not produce duplicate results. A permission refusal or uncertain publication requires a private disposition. Ordinary GitHub merge rules remain authoritative.

## Version and upgrade

Keep the approved role text and pinned YAOF commit in your [private project profile](../examples/project-profile.md). Record the expected immutable repository identities and visibility of the generic upstream and private consumer separately. Public upstream distribution is compatible with a private consumer profile. Verify the approved exact revisions, signatures where required, clean detached checkouts and any dependency gitlink before live use. A visibility mismatch against the owner-approved expectation requires a private stop; never infer authority from public availability. Keep consumer identities, settings and operational evidence private. Use the bootstrap's [read-only check](../BOOTSTRAP.md#check-an-existing-installation) to compare installed instructions and native bindings, and [prepare an update](../BOOTSTRAP.md#prepare-an-update) to preview changes and preserve local customizations. Exercise affected roles and obtain owner approval before replacing role instructions. Retain the previous approved text and configuration for rollback.

## Evaluation lab

Register one empty folder outside the private profile, shared checkout and application repositories as a native Orca folder workspace. Name it Evaluation Lab. Keep all evidence, fixtures for other trials, credentials and grader notes outside the folder. Leave project connectors and tool grants off for synthetic decision exercises. Use a fresh independent chat for every trial in this same workspace.

1. Right-click the lab in Orca and select **Mute Notifications**. Leave factory and global notifications alone. Before each batch, confirm the lab menu offers **Unmute Notifications** without selecting it.
2. At setup and after a host, workspace or notification change, run one harmless structured chat in the background. Ask for a fixed answer with no tools. Check the completed answer, zero tool calls and the workspace mute again. Confirm with the operator that neither the desktop nor the paired phone alerted. Record the workspace and the result privately.
3. If either device alerts or the checks are incomplete, pause evaluations and grading until the lab passes. Avoid global notification changes. An unread dot is expected. Structured chat completion ordinarily stays silent on desktop, so silence alone cannot establish that the workspace is muted. See [Orca notifications](https://orca.dev/docs/notifications).
