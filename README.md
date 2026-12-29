# gitmng

A small CLI tool written in [Blood](https://github.com/anomalyco/blood) (`v0.0.26`) to scan, inspect, and update multiple Git repositories in a workspace.

Built as a hands-on evaluation of Blood's core features:
- **Typed effects** (`needs` / `fails` / `provide`) separating filesystem (`std.sys.Fs`) and process execution (`GitCmd` over `std.sys.Process`) for deterministic tests.
- **Ownership without GC** (borrows by default, explicit `mut` / `move`, linear `Task` handles).
- **Structured concurrency** (`scope`, `fork`, `Task.join_ok`) for parallel `status`, `fetch`, and `pull`.
- **Deterministic & property-based testing** (`std.sys.MemFs`, `std.sys.Stdio.Capture`, `std.tasks.Tasks.Deterministic`, and `std.Tape`).

## Project layout

```text
package.blood            Package manifest (entry: gitmng.main)
src/
  main.blood             CLI argument parsing, output formatting, and root capability wiring
  cmd.blood              GitCmd service abstraction and SystemGitCmd layer over std.sys.Process
  scanner.blood          Iterative recursive Git repository scanner over std.sys.Fs
  status.blood           git status --porcelain=v2 --branch parser and reporter
  batch.blood            Parallel fetch/pull/status runner using structured concurrency
tests/
  main_tests.blood       Deterministic end-to-end CLI tests (MemFs + Stdio.Capture + fake GitCmd)
  scanner_tests.blood    Scanner tests over MemFs
  status_tests.blood     Status parser tests, fake GitCmd tests, and std.Tape property test
  batch_tests.blood      Batch execution tests with Tasks.Deterministic and fake GitCmd
```

## Usage

Build the binary:

```bash
blood build
```

Run commands (defaults to `.` when `root` is omitted):

```text
gitmng - manage Git repositories in a workspace

Usage:
  gitmng scan [root]     List Git repositories under root (default: .)
  gitmng status [root]   Show branch, changes, and ahead/behind counts
  gitmng fetch [root]    Run git fetch --all --prune in parallel
  gitmng pull [root]     Run git pull --ff-only in parallel
  gitmng --help          Show this help message
```

Exit codes:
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
