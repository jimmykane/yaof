# Install without a synchronization service

Start with the [disconnected exercise](quickstart.md). For an installation, initialize a separate private consumer repository with a reviewed copy of [the profile](../examples/profile.md). Replace uppercase placeholders with verified values. Use a local path to your copy of YAOF if you have no remote access. A portable shared installation needs a URL other operators can read.

```sh
git submodule add YAOF_URL yaof
git -C yaof switch --detach REVIEWED_COMMIT
git add .gitmodules yaof
git diff --cached --submodule=log
git commit -m "chore: pin reviewed factory instructions"
```

Keep a separate clean checkout. Use `git clone --recurse-submodules PRIVATE_URL INSTALL_PATH` and detach the approved parent. Compare `git ls-tree HEAD yaof` against `git -C yaof rev-parse HEAD`, inspect `git submodule status` for an unmodified pin, and require empty `git status --porcelain --ignore-submodules=none` in the parent and clean child. Never point a bot at a development branch.

Create separate manager and reviewer bots in Orca. In each SOUL.md specify the immutable installation path, the trusted approval record, the private profile path and only the appropriate role under `yaof/roles/`. Require a clean matching pin on every run. If anything is unavailable return a private diagnostic and stop. Test using synthetic data first. Configure only approved [native bindings](../automations/README.md), verify them independently and keep the previous settings backed up outside Git.

For upgrades, inspect the candidate diff, rerun affected cases, change the detached child commit in development and commit the new gitlink. Review the parent diff and record approval. Drain or account for active jobs before fetching and detaching the selected parent in the clean checkout, then `git submodule update --init --recursive`. An expressly owner-approved [administrative continuation](../workflows/worker-recovery.md#approved-administrative-update) can retain named settled assignments under an exact compatibility declaration. It cannot authorize or activate an upgrade. Repeat the checks. For rollback select the previous verified parent, update the child again and restore the corresponding native settings. Verify read-only behavior before resuming. Never use `submodule update --remote` in an installation.

Reference · [Git submodules](https://git-scm.com/book/en/v2/Git-Tools-Submodules).

## Verify the installation

For each enabled destination, keep an operator record outside the shared repository.

1. Compare the approved parent, shared revision and role instructions with the installed checkout. Verify that only intended bindings are active. A documentation commit does not change the running installation.
2. Check the identities used for reviews, labels and statuses independently. Verify the configured repository and label identifiers. A successful read establishes visibility only.
3. On the first eligible change, follow the [review and delivery guide](workflows.md#verification-and-publication). Compare each actual native decision and GitHub result with the intended operation. Check that duplicate events left one decision and one set of results.
4. Record blocked and untested operations separately. If no eligible change exists, carry the gap to a normal coverage check. Preserve refusals and pending requests during upgrades and rollback.

## Evaluation lab

Register one empty folder outside the private profile, shared checkout and application repositories as a native Orca folder workspace. Name it Evaluation Lab. Keep all evidence, fixtures for other trials, credentials and grader notes outside the folder. Leave project connectors and tool grants off for synthetic decision exercises. Use a fresh independent chat for every trial in this same workspace.

1. Right-click the lab in Orca and select **Mute Notifications**. Leave factory and global notifications alone. Before each batch, confirm the lab menu offers **Unmute Notifications** without selecting it.
2. At setup and after a host, workspace or notification change, run one harmless structured chat in the background. Ask for a fixed answer with no tools. Check the completed answer, zero tool calls and the workspace mute again. Confirm with the operator that neither the desktop nor the paired phone alerted. Record the workspace and the result privately.
3. If either device alerts or the checks are incomplete, pause evaluations and grading until the lab passes. Avoid global notification changes. An unread dot is expected. Structured chat completion ordinarily stays silent on desktop, so silence alone cannot establish that the workspace is muted. See [Orca notifications](https://orca.dev/docs/notifications).
