# Roadmap

`vein` focuses on maintaining local Git workspaces across multiple repositories without trying to replace the `git` CLI.

## In Progress

### 1. Triage & Filtering
- State filters in CLI (`vein status`) and TUI: `dirty`, `behind`, `ahead`, `error`, and `gone` (repos with orphaned local branches).
- Quick incremental search (`/`) in the TUI repository list (matching repository name, path, or branch).
- Priority sorting so repositories requiring action (errors, dirty, behind, gone) appear before clean, up-to-date ones.

### 2. Local Branch Hygiene
- Detect and highlight local branches whose remote upstream has been deleted (`[gone]`).
- Safe assisted branch deletion in the TUI using `git branch -d` by default with explicit confirmation (force `-D` only via a deliberate action).
- Show commit age / staleness indicator for local branches so inactive branches are easy to spot.
- CLI support for listing/pruning `[gone]` branches (`vein prune [--dry-run]`).

## Planned

### 3. Better Read-Only Visibility in Details
- Show **stash** entry count so shelved work is not forgotten before pulling.
- Surface special repository states (`MERGING`, `REBASING`, `CHERRY-PICKING`, `DETACHED HEAD`) and linked **worktrees**.
- Display the last 5–10 short commits for the selected branch.
- Shortcut to open a shell or `$EDITOR` in the selected repository (or copy its path) to hand off cleanly to the `git` CLI.

### 4. Persistent Workspace Configuration
- Lightweight user config file (e.g., `~/.config/vein/...`) for:
  - Favorite root directories / workspace groups (`personal`, `work`, `oss`).
  - Directory ignore patterns during scan (`target`, `node_modules`, archives, etc.).
  - Persisting the selected TUI theme (`t`).
  - Configurable scan depth and max concurrency.

### 5. Scriptability & Batch Feedback
- `--json` output on `scan` and `status` for shell scripts, prompts, or status bars.
- `--dry-run` mode for bulk mutating operations.
- Clear end-of-batch summary after global `fetch`/`pull` runs: *up to date / updated / skipped (dirty) / failed*.
