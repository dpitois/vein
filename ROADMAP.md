# Roadmap

`vein` focuses on maintaining local Git workspaces across multiple repositories without trying to replace the `git` CLI.

## Completed

### 1. Triage & Filtering
- State filters in CLI (`vein status --dirty --behind --ahead --gone --error`) and TUI (`v`).
- Quick incremental search (`/`) in the TUI repository list (matching repository path or branch).
- Priority sorting (`--sort` in CLI, `s` in TUI) so repositories requiring action appear first.

### 2. Local Branch Hygiene
- Detect and highlight local branches whose remote upstream has been deleted (`[gone]`), with repo badges and header counts.
- Safe assisted branch deletion in the TUI using `git branch -d` by default with explicit confirmation (`d` / `D` for `-D`).
- Relative commit age indicator (`%(committerdate:relative)`) for local branches.
- CLI support for listing/pruning `[gone]` branches (`vein prune [--dry-run] [--force]`).

### 3. Better Read-Only Visibility in Details
- **Stash** entry count displayed in the Details panel.
- Special repository states (`MERGING`, `REBASING`, `CHERRY-PICKING`, `REVERTING`, `BISECTING`, `DETACHED HEAD`) and linked **worktree** count.
- Display the last 5 short commits (`git log -n 5 --oneline --no-decorate`) for the selected repository.
- Handoff shortcut (`c`) producing a shell-safe `cd '...'` command in the Details activity line.

## Planned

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
