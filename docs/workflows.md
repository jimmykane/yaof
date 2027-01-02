# Independent bot workflows

[Back to YAOF](../README.md) · [Installation](installation.md) · [Historical design](legacy.md)

The owner assigns implementation. Each enabled bot handles its own bounded responsibility.

Use one implementing agent, isolated worktree and branch per concurrent independent ticket. Before opening or marking a PR ready, check the full diff against scope and finish applicable local checks. Preserve unrelated work. Carry verified results forward without rerunning when inputs and environment are proven unchanged; cite tested revisions and gaps. Run affected, unverified or project-required fresh checks. Retry only with a grounded new remedy or changed conditions; otherwise report the blocker once and finish independent work. Use authorized drafts for unfinished work.

## Review

An owner or contributor opens a ready PR, pushes a revision, or retargets a ready PR into an eligible base. Keep native retargeting events scoped to a verified base change; if the event filter only supports an action list, include edited and return immediately on ordinary metadata edits. Formatting-only, lint-only, documentation-only and test-only revisions receive one evidence-backed review under the owner-authorized App scope. The native event starts one reviewer. Check the current head and the actual diff; skip drafts, closed PRs and duplicate current-head reviews. Publish one evidence-backed review with actionable findings or a clean verdict and brief risk assessment. CI continues independently. The owner can ask the original implementing agent to address findings. A later meaningful code revision starts a fresh review. If the revision changes while a review is running, the same chat performs one immediate restart using the latest eligible revision. Repeated movement triggers one deduplicated native one-shot follow-up after three minutes. The follow-up reads the live revision and only re-arms when another actual revision change occurs during its review. For a base-only update with a proven unchanged effective change, reuse a prior published review. An unpublished assessment cannot satisfy review coverage. Synthetic cases: stable review, stale event, one coalesced change, repeated movement, already-reviewed head, ineligible PR, uncertain publication and a private promotion.

Optional interrupted-review recovery uses a one-shot native deadline in the original reviewer chat, armed before expensive analysis and cancelled on normal completion. Only a verified interrupted run with an eligible exact unreviewed revision, no competing reviewer and no prior publication attempt may resume once. Check native receipts and GitHub before resuming; leave genuine denial or publication uncertainty private. An interruption before registration or after the deadline can still require manual native recovery. No recurring sweep or new bot is required.

## Optional independent product acceptance

When the owner enables an acceptance tester, a meaningful feature with agreed observable checks and a clean independent review may register one native PR-specific wait on CI passing. Bind it to the PR and expected head; deduplicate existing acceptance results and pending waits. On wake re-read the live ready PR, exact head and required CI before testing. The tester exercises the agreed outcomes in a trusted synthetic environment, reports one acceptance result and evidence, and stops. A stale/closed or duplicate subject is a no-op. On an expired wait or missing evidence, report the gap privately. New meaningful revisions can register a fresh wait; no recurring polling.

Acceptance is advisory by default. The project keeps its native CI and merge gates. See [the optional role](../roles/acceptance-tester.md). Synthetic checks cover meaningful feature, routine formatting skip, pending CI, current successful CI, stale head, duplicate wait, passing and failing criteria, missing test environment and untrusted code.

## Monitor

Run bounded production checks on the agreed schedule and on verified deployment signals where supported. Report confirmed material incidents with sanitized evidence and one useful next step. Leave fixes and operational mutations to an explicitly assigned task. A concise daily report can reuse recent coverage and fill only uncovered intervals.

## Release

An eligible tag or an explicit owner request starts release preparation. Verify the tag, source, applicable CI and registry requirements, then prepare one draft and show its link and release notes. Request the owner's publication decision using the native Needs you state. Never publish, deploy, merge or create a release tag automatically. Deduplicate by repository and version.

## Optional workspace skill updater

Use one standalone native Orca bot when an owner wants automatic upgrades of a shared engineering skill. Bind its trigger to the trusted upstream repository's authenticated GitHub release-published webhook. Ignore drafts, prereleases, unrelated repositories and already installed revisions. Independently resolve the published version to its verified immutable commit, review the release notes and preview the upstream's official installer from that commit. Apply a conflict-free personal update only under the owner's standing, narrowly scoped permission. Verify the installed lock and managed files, then send one private completion notification. A conflicting or untrusted update needs one owner decision. Fresh agent sessions discover the updated skill.

Verify event provenance through the native signed adapter and the accepted call paired with its actual automation run. The individual call record may omit the signature field; use the signature summary only when its receipt timestamp matches the call. Stop on an unsigned adapter, mismatched receipt or a negative matching signature. When a receipt-format check incorrectly stops an accepted release, correct the automation and resume the original bot once through Orca's native agent messaging and wait; verify the installed pin before any retry.

A personal installation is shared by all eligible local repositories. A private repository with its own tracked project pin follows its normal reviewed update process. Skip a public repository's project installation when the upstream supports only private project pins. Do not write to repository branches or modify existing factory role permissions as part of a personal upgrade. Use the existing installer and native Orca automation; no separate helper or scheduled poll is needed.

Synthetic check: a published stable version advances the shared pin once; a repeated event is a no-op; a prerelease is ignored; a signed accepted call with an omitted per-call signature field advances normally while a mismatched receipt stops; and a preview conflict stops before installation and produces one Needs you decision. Test notifications privately with a manual no-op run of the same installed version.

## Optional weekly maintenance

Use one standalone native Orca bot with two weekly routines for verified flaky tests and measured CI performance. The owner defines the repositories, feature bases, schedule, and narrow standing permission. Start with recent CI failures, retries and comparable job timings. Identify one high-value root cause per run across the configured repositories. Skip unconfirmed evidence, already accepted fixes and equivalent open PRs.

For an authorized candidate, follow the project's trusted instructions in an isolated worktree. Preserve test coverage, CI gates and behavior. Demonstrate the failure or timing baseline, fix the root cause, apply the implementing-agent verification guidance above and provide before/after evidence in one signed feature PR. Push only the bot's own branch. The owner retains all merges, branch updates, releases and deployments.

The original maintenance chat owns its PR and uses Orca's native one-shot PR watcher for CI and feedback, with a bounded deadline. Re-read the current head, actual reviews and CI before acting. Address verified in-scope feedback from the owner or authorized reviewer in the same branch, at most twice, following the retry guidance above. Deduplicate feedback and stop on a substantive scope change, conflict, failed permission, repeated failure or closure. After a clean, green result, report readiness once and keep a bounded event-only feedback watch if the PR remains open. Use one private Needs you notification for a real owner decision. No continuous polling or new worker dispatch.

Synthetic cases: no credible candidate produces no PR; a confirmed retry-only failure produces one root-cause PR; a measured bottleneck preserves the test suite; equivalent open work is skipped; actionable trusted feedback is returned to the original chat; a conflicting or repeated repair stops privately; closure stops the watcher. Verify the schedules, a real read-only CI sample, native PR event routing and completion notifications before enabling write-capable runs.

## Optional continuous factory improvement

Add one weekly native routine to the existing maintenance bot when the owner authorizes it. Inspect the previous seven days of native run receipts, repository outcomes, owner corrections and available usage. Compare actual effects with expected workflow outcomes. Inspect detailed evidence only for a confirmed material failure or recurring inefficiency. Deduplicate accepted, rejected and open candidates. Select at most one improvement across the configured workflow repositories. A scheduled no-op quietly stops; an explicit owner-requested manual run returns one private summary even when no candidate exists. A verified full manual pass within the preceding seven days satisfies the next scheduled check, which skips before scanning; failed or partial runs do not count.

Predeclare one measurable objective and prefer deleting or consolidating redundant instructions, steps, checks or agent turns. Use the existing [evaluation methodology](../evaluations/methodology.md) and [scorecard](../evaluations/scoring.md): reproduce a confirmed problem or measure unnecessary work, compare the current baseline and a small candidate under the same conditions, retain healthy controls and validate on independent held-out cases. Simpler behavior at equal correctness is a gain when the reduction is demonstrable. Shorter wording alone is insufficient. Bound the effort and stop on incomplete evidence, critical regressions or a failed candidate. Use available telemetry honestly and keep actual incident evidence private.

Develop the candidate in one isolated branch of the owner-authorized workflow repository. Keep generic policies portable and product-specific facts private. Open at most one signed PR with the evidence, measured improvement, control results, limitations and rollback point. Request one owner decision when the candidate is verified and ready. Do not merge or activate it, change live bot settings, expand authority, or publish a release as part of this routine. Continue observing the same measure after an owner-approved adoption through the ordinary workflow. A previous unresolved improvement PR prevents starting another. Use native scheduling and the existing evaluation environment; no additional runner or service.

## Notifications and permissions

Use native Orca bot completion alerts and Needs you for a genuine owner action. Keep GitHub comments and any permitted release preparation within the configured account and scope. No additional polling, branch updates, status contexts, labels, or worker orchestration. Use the existing project instructions and avoid executing code from an untrusted PR. Fail quietly on duplicates; report a concrete blocked operation once.
