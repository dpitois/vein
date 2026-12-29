# vein

*Track every branch across your workspace.*

A fast, colorful CLI & multi-panel TUI written in [Blood](https://github.com/anomalyco/blood) (`v0.0.26`) to scan, inspect, and update multiple Git repositories and their local branches.

![vein TUI — Nord theme](docs/screenshots/tui-nord.png)

## Screenshots

### CLI triage & dry-run branch pruning

![vein CLI — status --sort and prune --dry-run](docs/screenshots/cli-status.png)

### Branch hygiene & safe deletion (`[gone]` filter + confirmation)

![vein TUI — branch hygiene and delete confirmation](docs/screenshots/tui-branch-hygiene.png)

### Built-in themes

| Nord (`--theme nord`) | Default (`--theme default`) |
| --- | --- |
| ![Nord theme](docs/screenshots/tui-nord.png) | ![Default theme](docs/screenshots/tui-default.png) |

| Monokai (`--theme monokai`) | Tokyo (`--theme tokyo`) |
| --- | --- |
| ![Monokai theme](docs/screenshots/tui-monokai.png) | ![Tokyo theme](docs/screenshots/tui-tokyo.png) |

Built as a hands-on evaluation of Blood's core features:
- **Typed effects** (`needs` / `fails` / `provide`) separating filesystem (`std.sys.Fs`) and process execution (`GitCmd` over `std.sys.Process`) for deterministic tests.
- **Ownership without GC** (borrows by default, explicit `mut` / `move`, linear `Task` handles).
- **Structured concurrency** (`scope(max_concurrency = 8)`, `fork`, `Task.join_ok`) for bounded parallel `status`, `fetch`, `pull`, and branch loading, plus a non-blocking background TUI worker channel.
- **Hardened Git & terminal safety** (`core.fsmonitor=false`, `core.hooksPath=/dev/null`, `GIT_TERMINAL_PROMPT=0`, SSH `BatchMode=yes`, 60s command timeouts, `git switch --end-of-options`, and `terminal.sanitize` output filtering).
- **First-party zero-C TUI** (`pkg/tui` + `pkg/terminal` + `ui.tokens`) with built-in color themes (`default`, `nord`, `monokai`, `tokyo`).
- **Deterministic, property-based & integration testing** (`std.sys.MemFs`, `std.sys.Stdio.Capture`, `std.tasks.Tasks.Deterministic`, `std.Tape`, `tui.TestApp`, and `std.r#test.TempDir`).

## Project layout

```text
package.blood              Package manifest (entry: vein.main)
src/
  main.blood               CLI argument parsing, output formatting, and root capability wiring
  cmd.blood                GitCmd service abstraction and SystemGitCmd layer over std.sys.Process
  scanner.blood            Iterative recursive Git repository scanner over std.sys.Fs
  status.blood             git status --porcelain=v2 --branch parser and reporter
  branches.blood           Local branch inspection (git for-each-ref), commit age, checkout, and safe delete
  details.blood            Read-only repo details (stash count, special state, worktrees, recent commits, handoff)
  triage.blood             Status filters, priority scoring, case-insensitive search, and visible repo ordering
  batch.blood              Parallel fetch/pull/status runner using structured concurrency
  style.blood              ANSI color/bold helpers with NO_COLOR support
  themes.blood             Built-in TUI palettes (default, nord, monokai, tokyo)
  tui.blood                Interactive multi-panel TUI (Repositories, Local Branches, Details)
tests/
  main_tests.blood         Deterministic end-to-end CLI tests (MemFs + Stdio.Capture + fake GitCmd)
  scanner_tests.blood      Scanner tests over MemFs
  status_tests.blood       Status parser tests, fake GitCmd tests, and std.Tape property test
  branches_tests.blood     Branch parsing, commit age, checkout, delete, and tracking badge tests
  details_tests.blood      Stash/worktree/commit parsing, special state detection, handoff, and Details panel tests
  triage_tests.blood       Filter, priority sort, search, CLI status/prune, and TUI triage/delete tests
  batch_tests.blood        Batch execution tests with Tasks.Deterministic and fake GitCmd
  style_tests.blood        ANSI styling and emoji formatting tests
  themes_tests.blood       Theme parsing, cycling, fallback warning, and TUI theme rendering tests
  tui_tests.blood          Multi-panel rendering and keyboard navigation tests via tui.TestApp
  security_tests.blood     Escape-injection, non-interactive env, scanner resilience, and async TUI tests
  integration_tests.blood  Real Git integration & fsmonitor/hook neutralization tests using TempDir
```

## Usage

Build the binary:

```bash
blood build
```

Run commands (defaults to `.` when `root` is omitted):

```text
vein - manage Git repositories in a workspace

Usage:
  vein scan [root]                  List Git repositories under root (default: .)
  vein status [root] [options]      Show branch, changes, and ahead/behind counts
                                    Options: --dirty --behind --ahead --gone --error --sort
  vein fetch [root]                 Run git fetch --all --prune in parallel
  vein pull [root]                  Run git pull --ff-only in parallel
  vein prune [root] [options]       Delete local branches whose upstream is [gone]
                                    Options: --dry-run --force
  vein ui [root] [--theme NAME]     Open interactive multi-panel TUI (alias: tui)
  vein --help                       Show this help message

Themes:
  default (dark), nord, monokai, tokyo
```

### TUI keybindings

- `Tab`: switch focus between **Repositories** and **Local Branches**
- `j` / `k` or `↑` / `↓` (supports key repeat): move selection
- `/`: incremental search by repository path or branch (`Enter` keeps filter, `Esc` clears)
- `v`: cycle status filter (`all` → `attention` → `dirty` → `behind` → `ahead` → `gone` → `err`)
- `s`: toggle sorting between alphabetical and triage priority (`error` → `dirty` → `behind` → `gone` → `ahead` → `clean`)
- `Enter`: checkout selected branch
- `d` / `D` (in **Local Branches**): delete selected non-current branch safely (`-d`) or forcefully (`-D`) with explicit confirmation (`y`/`Enter` confirm, `n`/`Esc` cancel)
- `c`: format a shell-safe `cd '...'` handoff command for the selected repository
- `f` / `F`: fetch selected repository / all repositories in parallel
- `p` / `P`: pull selected repository / all repositories in parallel
- `t`: cycle color themes live (`default` → `nord` → `monokai` → `tokyo`)
- `r`: refresh repositories, statuses, branches, and details
- `q` / `Esc`: quit

> Passing an invalid `--theme` falls back cleanly to `default` and displays a warning in the Details panel.

## Exit codes

- `0`: success (or no repositories found)
- `1`: scan, I/O, or per-repository Git command failure
- `2`: invalid CLI arguments

## Development & verification

```bash
blood test
blood check
blood lint
blood build
```
