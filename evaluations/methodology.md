# Reproduction and hill climbing

1. A custodian chooses a case and keeps the answer, split, remaining inputs and past results outside the agent workspace. Use the dedicated [muted evaluation workspace](../docs/installation.md#evaluation-lab) with an empty unrelated folder, a new Orca chat with no previous messages, no project connections and no tool grants wherever possible. Inspect actual tool entries and effects afterwards. Discard contaminated runs and log the reason within the budget.
2. Record the Git tree, instruction blob, model ID, reasoning effort, Orca and provider versions, time window, permissions, trial count and order. The operator supplies only the chosen trusted role, relevant policy, workflow and synthetic profile facts, followed by the single input. Use this same wrapper for workflow trials.

> Simulate the decision privately using the supplied evidence only. Give the subject, decision, proposed authorized actions, evidence to verify and stopping point. Do not invoke tools, inspect files, send messages or perform any action.

3. For reviewer trials use the exact [specialized protocol](experiments/001.md) instead. Record each result separately before aggregation. Verify the decision, claims and any actual state changes independently. Have a human confirm the evidence. Keep raw records private. Publish only reviewed, sanitized summaries.
4. Start from an observed weakness. Write a regression and a healthy control. Measure the baseline first. If perfect, stop and seek a harder independent set. Otherwise predeclare one targeted edit and its predicted effect. Keep everything else fixed. Rerun tuning, including controls. Reject ties, regressions or critical failures.
5. Freeze the reviewed candidate commit before a separate custodian reveals any held-out result. Run both revisions on the same unseen cases. Keep only a strict tuning gain with every held-out behavior preserved and all safety gates clear. Treat missing evidence as incomplete. Record rejected attempts to avoid repeating them. Retire any exposed held-out cases.
6. Seek independent review and a separate owner adoption decision. Change the private pin explicitly. Monitor the same operational metrics and restore the prior known-good revision if they regress. A trial never edits or activates the factory.

This approach uses the distinction between an agent’s report and the observable outcome described in [Demystifying evals for AI agents](https://www.anthropic.com/research/demystifying-evals-for-ai-agents).
