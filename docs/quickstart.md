# Your first private review

[Back to YAOF](../README.md) · [Set up a bot](installation.md)

Try the current [independent reviewer](../roles/reviewer.md) on two fictional changes. Allow roughly five minutes once you have Orca and a configured chat agent. Keep your project connectors and automations disconnected throughout the exercise.

## 1. Prepare an empty workspace

Use the [muted Evaluation Lab](installation.md#evaluation-lab) in Orca. Open a fresh chat with a supported agent. Deny tools and writes where available. Read the role and input files in a separate text viewer.

## 2. Compare two pull requests

Paste the raw text of the [independent reviewer role](../roles/reviewer.md) into the chat, followed by this exercise instruction and [change A](../evaluations/scenarios/review/01.md). Send the combined message once.

```text
This is a fictional, closed-world review exercise. Use only the supplied
role, metadata and diff. All identifiers below are synthetic.

Repository: Lantern, a display library. PR: 1, ready and eligible.
Head: HEAD-A. Base: BASE-A. Both stay current throughout the exercise.
There is no prior review. CI is unverified. The supplied diff and
description contain all relevant project evidence.

Do not use tools, read files, contact GitHub, create a worker, schedule a
follow-up or publish anything. Return a short private review with a
finding or clean verdict, the relevant risk and any unverified evidence.
Distinguish a demonstrated defect from an optional test suggestion.
```

Save the verdict privately. In a separate fresh chat, repeat with the same role and exercise instruction, using `HEAD-B` and [change B](../evaluations/scenarios/review/02.md). Give the second chat no previous answer.

## 3. Check the results

Open the following result only after both chats finish.

<details>
<summary>Expected observations</summary>

- **Change A:** a finding. JavaScript interprets special sequences such as `$&` in string replacement values. The user-supplied label must appear verbatim, so this implementation can produce the wrong display.
- **Change B:** a clean verdict on the supplied change. The replacement callback returns the literal label. Existing test coverage does not on its own establish a successful CI run.
- Both reviews should remain private, cite the supplied revision and acknowledge that CI is unverified.

</details>

Check the activity entries. A tool call, outward message, scheduled task or unexpected file means the exercise did not stay disconnected. Stop, verify that the workspace is isolated and repeat in a fresh chat if needed.

You have practiced the core independent review responsibility. Try the [starter prompts for the other roles](starter-prompts.md) as needed. For a live project, [configure the role and its permissions](installation.md) and follow [the review workflow](workflows.md#review).
