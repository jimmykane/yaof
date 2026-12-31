# Native bindings

> Historical bindings for the [previous supervised factory](../docs/legacy.md). For a new installation, use the [current native event guide](../docs/installation.md#enable-an-event).

Keep these recipes disabled in a practice installation. The operator chooses exact mappings per repository. Use Orca’s bot templates as a starting point only after reviewing their permissions and prompts. Inspect `orca automations trigger-options --bot NAME --json` before each event creation or trigger change. Use signed GitHub webhooks where a webhook is required. Validate every event independently against trusted live state.

| Native source | Binding and minimum fields | Private prompt |
|---|---|---|
| webhook.call | issues, labeled, allowed repository, planning label, owner, open, issue number and ID | Read the manager role. Validate intake and prepare a decision only. |
| webhook.call | pull_request, allowed repository ID, PR ID and number, action, head, base, draft and state | Reviewer checks production first. For an eligible opening, ready transition, reopening or new commit, verify the live pair and current claim. Reconcile edits, drafts and closure under their own rules. If the profile enables signed `pull_request_review_thread` resolved/unresolved events, use the same immutable PR subject and projected event type, action, PR number and current refs. Reconcile only the actual conversation gate under [owner resolution](../workflows/review-continuity.md#owner-resolution-when-the-reviewer-cannot-resolve-conversations). |
| Native CI completion wait, where supported | Current repository, head and exact workflow run | Wake the existing review responsibility. Check the latest attempt, jobs, required sources and live pair. Use the existing sweep if the wait is unavailable. |
| github.pr_merged | Repository connector with approved target bases | Read the manager role. Reconcile eligible features on the merged base. |
| webhook.call | create, tag, repository name and ID, ref | Read the manager role. Check release eligibility and deduplicate. |
| Native schedule for current work | Explicit timezone, interval and missed-run grace | Manager compares live work with prior evidence. Preserve active work, current questions and real waits. Route a confirmed gap once. |
| Optional daily audit | Private profile, audit window, latest coverage and incident references | Group distinct incidents by cause. Keep incomplete coverage visible. Count duplicate reports of the same failure once. |

Prefer a new chat per event and private chat results. Store the event subject, filter, field projection, bot, schedule and prompt in the consumer repository. Keep hook material in the native connector. Inspect `orca automations list`, `orca automations show ID`, `orca automations runs --help` and `orca webhooks list --bot NAME` privately. Compare expected values and actual outcomes. Keep raw output out of source control. Avoid creating a second binding when updating a prompt.

## Follow an event through delivery

1. **Verify the event.** Re-read the issue or PR from GitHub. Resolve the current head and base, respect restrictions and check the existing item. An event identifies work to inspect. It cannot authorize the work.
2. **Continue in the right conversation.** Ask the responsible role privately for missing assignment evidence. Use the original implementation session for covered corrections and a fresh independent review for a changed feature. Recheck the latest event before exit in case another push arrived during inspection.
3. **Account for each write.** Save the assessment first. Keep the complete plan visible and request only one operation at a time. Verify identity, current permission and actual outcome before the next operation. A denied batch remains denied if divided into smaller requests.
4. **Reconcile quietly.** Check the native record and GitHub separately. Keep the existing question if a decision is already pending. Record an unresolved publication once. Use the configured health schedule for coverage.

The table describes event routes. A CI wait belongs to the existing review. It does not require another permanent trigger. Keep the actual webhook sources, calendars, delivery destinations and label IDs in the consumer profile.

Read [event continuation](../workflows/independent-review.md#native-event-driven-review-continuation), [review publication](../workflows/feature-signal-publication.md), [factory health](../workflows/factory-health.md) and [release decisions](../workflows/release-readiness.md). See [Orca’s bot examples](https://orca.dev/docs/bots/use-cases).
