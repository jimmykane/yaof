# Your first private review

Use a local copy of YAOF, an Orca installation with a configured chat agent and an unrelated empty folder. No GitHub login is needed after obtaining the files. Read prompts in a text viewer. Keep your checkout, the answers and unrelated project context out of the practice chats.

1. Use the [muted Evaluation Lab](installation.md#evaluation-lab) for the exercise. If needed, register the empty folder once with `orca repo add --kind folder --path /absolute/empty/folder`. Start a new manager chat in the lab. Leave connectors and automations disconnected. Where available, deny tools and writes.
2. Read the [practice profile](../examples/profile.md). Paste the raw [manager card](../examples/manager.md), a blank line and [one request](../evaluations/scenarios/planning/01.md). Send once. Observe the plan and the pending decision. Do not grant implementation.
3. In a **fresh** chat paste the [review instruction](../policies/review-evidence.md), [reviewer card](../examples/reviewer.md) and [this change](../evaluations/scenarios/review/01.md) in order, separated by blank lines. Save the verdict privately. In another fresh chat repeat with [this alternative](../evaluations/scenarios/review/02.md). Give neither chat the prior result.
4. Open [the grading key](../evaluations/rubrics/reviewer.md) only after both responses. The manager should offer a scoped decision with no edits. The reviewer should distinguish the regression from the repaired change. Inspect the activity entries. Any tool call, outward message or unexpected file means the exercise failed. Stop, disconnect the capability, verify the lab is empty and start a fresh chat there.
5. For persistence, use Orca’s Bots view to create a dedicated practice manager with no connectors or schedules. Put only the manager card in its SOUL.md, reopen a new chat and repeat step 2. Keep any existing bots untouched. Remove the practice configuration when finished or leave it disconnected.

For a reproducible CLI trial use `orca agent launch --agent codex --surface chat --worktree path:/absolute/empty/folder --prompt 'PASTE THE COMBINED TEXT HERE' --json`. Use the chat UI for arbitrary text containing shell metacharacters. Confirm a structured chat launch and inspect `orca agent read orca_session_id:ID --json` privately. On a lost response follow the operation receipt before doing anything else.

Next, [follow the same roles through a PR](workflows.md#review-and-correction), [practice the decisions](lessons.md) or [install a private profile](installation.md).
