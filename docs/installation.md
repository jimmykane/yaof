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

For upgrades, inspect the candidate diff, rerun affected cases, change the detached child commit in development and commit the new gitlink. Review the parent diff and record approval. With no active jobs, fetch and detach the selected parent in the clean checkout, then `git submodule update --init --recursive`. Repeat the checks. For rollback select the previous verified parent, update the child again and restore the corresponding native settings. Verify read-only behavior before resuming. Never use `submodule update --remote` in an installation.

Reference · [Git submodules](https://git-scm.com/book/en/v2/Git-Tools-Submodules).
