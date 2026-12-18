# Native bindings

Keep these recipes disabled in a practice installation. The operator chooses exact mappings per repository. Use Orca’s bot templates as a starting point only after reviewing their permissions and prompts. Inspect `orca automations trigger-options --bot NAME --json` before each event creation or trigger change. Use signed GitHub webhooks where a webhook is required. Validate every event independently against trusted live state.

| Native source | Binding and minimum fields | Private prompt |
|---|---|---|
| webhook.call | issues, labeled, allowed repository, planning label, owner, open, issue number and ID | Read the manager role. Validate intake and prepare a decision only. |
| webhook.call | pull_request, allowed bases and actions, number, SHA, base, draft and state | Read the reviewer role. Classify production first and verify the current pair. |
| github.pr_merged | Repository connector with approved target bases | Read the manager role. Reconcile eligible features on the merged base. |
| webhook.call | create, tag, repository name and ID, ref | Read the manager role. Check release eligibility and deduplicate. |
| Native schedule | Explicit timezone, interval and missed-run grace | Read the manager role. Reconcile current work once and report only actionable gaps. |

Prefer a new chat per event and private chat results. Store the event subject, filter, field projection, bot, schedule and prompt in the consumer repository. Keep hook material in the native connector. Inspect `orca automations list`, `orca automations show ID`, `orca automations runs --help` and `orca webhooks list --bot NAME` privately. Compare expected values and actual outcomes. Keep raw output out of source control. Avoid creating a second binding when updating a prompt.

See [Orca’s bot examples](https://orca.dev/docs/bots/use-cases).
