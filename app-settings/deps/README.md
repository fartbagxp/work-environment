# deps

## dep-doctor

[dep-doctor](dep-doctor) checks every project under `~/code/self` (skipping `archive/`) and reports what is broken or out of step with the local mise setup: the node, pnpm, python and uv that resolve in `$HOME`, plus mise's `minimum_release_age`.

```bash
dep-doctor                   # check everything (read-only)
dep-doctor doge resume       # just these projects
dep-doctor --only python     # node, python, actions, dependabot
dep-doctor --offline         # skip actions-up and network lookups
dep-doctor -v                # also show INFO lines
dep-doctor --json            # machine-readable
dep-doctor --fix             # update deps, then re-check (never commits)
```

It exits 1 when there is any `FAIL`, so it works in a loop or a hook.

### What it checks

| Area | FAIL | WARN |
| --- | --- | --- |
| node | `pnpm-lock.yaml` fails `pnpm install --frozen-lockfile --lockfile-only`; `engines` excludes the setup's Node or pnpm | `packageManager` pins another pnpm major (pnpm then runs that version); `.nvmrc` / `.node-version` pins another Node major (mise switches to it); no or several lockfiles |
| python | `uv lock --check` fails; `requires-python` excludes the setup's Python; `.venv` points to a Python that is no longer installed | `.python-version` pins another minor; `.venv` built with another minor; no `uv.lock` |
| actions | zizmor high findings (offline audits); `pnpm/action-setup` `version` conflicts with `packageManager`; arbitre errors (`correctness` profile unless the repo config sets one) | zizmor medium/low findings; arbitre warnings; `actions-up --dry-run` finds updates older than the release-age; CI sets up another Node, Python, uv or pnpm than the setup |
| dependabot | | `dependabot.yml` misses an ecosystem the repo uses (`github-actions`, `npm`, `uv`, `cargo`) |

### --fix

For each repo with a clean working tree (`--allow-dirty` to override):

- `actions-up -y --min-age <mise minimum_release_age>` and `zizmor --fix=safe`
- pnpm projects: bump an older `packageManager` to the setup's pnpm, then `pnpm update --ignore-scripts` (stays within the ranges in `package.json`)
- uv projects: `uv lock --upgrade`, and `uv sync` where a `.venv` exists (rebuilds broken ones)

It does not change Python or Node pins (`.python-version`, `requires-python`, CI versions); those are left as WARN for you to decide. The release-age cooldown is passed only to actions-up: `uv lock --exclude-newer` would write the cooldown into `uv.lock`, and `uv sync --locked` in CI then fails. To give a uv project a cooldown, set it in its `pyproject.toml` so CI sees it too:

```toml
[tool.uv]
exclude-newer = "7 days"
```

### Notes

- `mise prune` (in `run-mise-update.sh`) removes old Pythons, which breaks every `.venv` built on them. Run `dep-doctor --fix --only python` after a mise upgrade.
- actions-up uses the `gh auth token` of the active account to avoid GitHub's anonymous rate limit.
- `DEP_DOCTOR_ROOT` or `--root` points it at another folder of projects.

### Install

```bash
cp dep-doctor ~/.local/bin/
chmod +x ~/.local/bin/dep-doctor
```
