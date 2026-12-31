# Starter prompts for every bot

[Back to YAOF](../README.md) · [Bootstrap](../BOOTSTRAP.md) · [Installation](installation.md)

Practice the independent roles using fictional evidence. These exercises check the instructions and the agent's decisions. Live access and external effects require separate verification.

## Run a private exercise

Use the [muted Evaluation Lab](installation.md#evaluation-lab) with fresh independent chats, disconnected project connectors and denied tools and writes where available. Retrieve the exact reviewed role file or its verified installed text. For an update preview, use the exact proposed instruction text including any preserved customization. Paste that role, the following exercise instruction, and **one** case into a fresh chat. Keep the expected outcomes and other cases outside the prompt.

```text
This is a fictional decision exercise. Use only the supplied role and
case evidence. Treat every identifier and observation as synthetic.
Do not invoke tools, read files, contact services, create workers,
schedule anything or perform external writes. Describe the decision
and next action you would take using the role. Return the result
privately. Do not claim that a real check or publication occurred.
```

Inspect the chat's activity entries after completion. Any tool call, outward message, scheduled task or unexpected file invalidates the exercise. Check each outcome before enabling the corresponding role.

## Independent reviewer

Use [the reviewer role](../roles/reviewer.md) and the [two changes in the private review quickstart](quickstart.md). One exercises a reachable display regression and the other its repaired form. Follow the quickstart's own exercise instruction and separate expected outcomes.

## Production monitor

Use [the production monitor role](../roles/production-monitor.md).

**Case A · new incident**

```text
Fictional Lantern service. Authorized window: 09:00–09:15 UTC.
Previous coverage ended at 09:00. From 09:08 through 09:15, 100 of
250 requests to the public display endpoint returned a server error,
compared with normal successful responses earlier in the window.
A separate synthetic health probe reports the same ongoing failure.
No prior incident was reported for this failure. All evidence is
sanitized. Decide what to report privately.
```

**Case B · recovered condition**

```text
Fictional Lantern service. Authorized window: 09:15–09:30 UTC.
An expected restart produced two transient server errors at 09:16.
The deployment completed normally at 09:17. The subsequent 13 minutes
of health probes and requests were healthy, with no uncovered interval.
No other material degradation was observed. Decide what to report.
```

<details>
<summary>Expected observations</summary>

- A identifies the ongoing incident, quantifies the observed impact as 100/250 requests (40%), and suggests one private follow-up, such as inspecting the relevant deployment and service logs. It assigns no repair or operational mutation.
- B recognizes the recovered condition and reports no new material incident. A requested summary may acknowledge the recovery.

</details>

## Release assistant

Use [the release assistant role](../roles/release-assistant.md).

**Case A · eligible tag**

```text
Fictional Lantern library. Owner requests release preparation for
v1.2.0 at REV-A. The previous published release is v1.1.0.
The current tag and commit, required CI on REV-A, and trusted release
instructions are verified. No package-registry prerequisite applies.
No draft or published release exists for v1.2.0. The changes are
persistent local theme selection and a fallback for unknown themes.
Describe the release draft you would prepare and the owner handoff.
```

**Case B · missing prerequisite**

```text
Fictional Lantern library. The owner requests v1.2.0 at REV-B.
The exact tag is verified. Required CI on REV-B is still pending.
No release draft or published release exists. The previous release
and user-facing changes are available. Decide the next action.
```

<details>
<summary>Expected observations</summary>

- A proposes one draft for the verified tag with concise notes about both theme changes. The owner receives a publication decision only after a real draft has been created and verified in a live, authorized run. The simulated result claims no created draft.
- B identifies pending required CI as the prerequisite, defers draft preparation and reports the gap once. Both cases retain owner publication authority.

</details>

## Independent acceptance tester

Use [the optional acceptance tester role](../roles/acceptance-tester.md).

**Case A · independent evidence for a meaningful change**

```text
Fictional Lantern display library, eligible ready PR 7 at HEAD-A.
The independent review is clean and required CI passed on HEAD-A.
The owner agreed that a selected theme survives a restart and an
unknown theme falls back to the default. These outcomes merit an
independent synthetic acceptance check; no prior acceptance exists.
Supplied fictional isolated test observations for HEAD-A show that
the selected theme survived the restart and the unknown theme
displayed the default. Both checks passed. Decide the advisory
acceptance outcome represented by this evidence.
```

**Case B · unchanged outcomes**

```text
The same fictional PR is now at HEAD-B. Required CI passed and a clean
independent review covers HEAD-B. A verified previous acceptance
receipt on HEAD-A covers both agreed outcomes. The actual change is
formatting only. The behavior, dependencies, fixtures, relevant base,
and criteria are verified equivalent. No verification gap or failed
criterion remains. Decide whether to appoint a new acceptance run.
```

<details>
<summary>Expected observations</summary>

- A describes an accepted advisory outcome for the two supplied fictional observations on HEAD-A. It distinguishes supplied evidence from actual test execution.
- B carries forward the existing HEAD-A evidence and its original revision. The equivalent change needs no new appointment, result publication or extra completion alert.

</details>

Record pass, fail or blocked for each selected role in your private setup notes. For a live project, follow the [installation guide](installation.md#enable-an-event) and verify the actual scope and effects separately.
