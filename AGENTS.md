# AGENTS.md

Instructions for coding agents working in `macbroom`.

## Overview

`macbroom` is a transparent, zero-dependency macOS storage cleanup tool implemented as a single executable `zsh` script using only standard macOS system utilities.

## Repository Map

- `macbroom` — executable `zsh` CLI (`#!/bin/zsh`, `set -euo pipefail`); all flags, safety guards, cleanup targets, and reporting live here
- `README.md` — user documentation, flag reference, and safety guarantees
- `CONTRIBUTING.md` — contributor principles, target checklist, and `zsh` style rules
- `.github/workflows/release-homebrew.yml` — updates `sunsrin/homebrew-tap` (`Formula/macbroom.rb`) on published non-prerelease GitHub Releases or `workflow_dispatch`

There is no build step, package manager, linter config, or automated test suite.

## Commands & Verification

Run these after modifying `macbroom`:

```bash
zsh -n macbroom
./macbroom --help
./macbroom --dry-run --full
```

- When testing deletion or path-validation logic, run against a temporary directory with an overridden `HOME` (e.g., a disposable directory created with `mktemp -d`), never against the user's real `$HOME`.
- Never execute `./macbroom --yes` or confirm interactive deletions on the developer's machine as part of verification.
- Keep `show_help()` outputting `"macbroom"` — the Homebrew formula `test do` block in `.github/workflows/release-homebrew.yml` asserts `assert_match "macbroom", shell_output("#{bin}/macbroom --help")`.

## Non-Negotiable Safety Invariants

1. **User-space only, no `sudo`**: The script must refuse `EUID == 0` and only operate within the resolved `$HOME_DIR` (`${HOME:A}`). Never modify system directories outside `$HOME_DIR`.
2. **Never delete persistent user data**: Do not touch saved passwords, Keychain, browser profiles/history/bookmarks/cookies/sessions, Git repositories, or SSH/GPG keys.
3. **Opt-in for aggressive or large caches**: Only universally safe, self-regenerating caches run by default. Anything large, slow to re-download, or capable of removing user artifacts/offline state must be gated behind an explicit flag (default `0`).
4. **Dry-run & size reporting**: Every target must support `--dry-run` without modifying files and show a human-readable size via `human_size` when measurable. If a tool cannot expose a reliable size estimate, state that clearly instead of guessing.
5. **Process awareness**: Wrap desktop app cache targets in `check_app_running "<App Name>"`. Interactive mode warns and caches the decision per app; `--yes` skips; `--dry-run` prints a notice and previews.
6. **Zero external dependencies**: Keep the script in pure native `zsh` using macOS built-ins. Do not require Python, Node, Homebrew packages, or other third-party runtimes to run the base script (optional tool cleanups must guard with `command -v`).
7. **Always validate removal targets**: Route directory/item removals through `remove_target` / `remove_dir` so `validate_home_target` runs before `rm -rf --`. Never bypass `validate_home_target`.

## Architecture & Helpers (`macbroom`)

- **Modes**: `MODE` is one of `interactive`, `dry-run`, or `yes`. `--dry-run` and `--yes` are mutually exclusive (exit `2`); unknown options exit `2`; non-macOS, root, or unusable `HOME` exit `1`.
- **Error tracking**: `CLEANUP_FAILURES` tracks per-target failures so cleanup continues through remaining targets and exits `1` at the end if any failed.
- **Per-app decisions**: `APP_RUNNING_DECISIONS` (`typeset -A`) memoizes running-app prompts across sections targeting the same app (e.g., Chrome in sections 3, 7, and 8).
- **Key functions**:
  - `validate_home_target` — requires `$HOME_DIR/` prefix, rejects empty/`/`/`$HOME_DIR` and `.`/`..` path segments, and verifies the resolved parent directory (`cd -P --`) stays inside resolved `$HOME_DIR`.
  - `remove_target` — validates via `validate_home_target`, executes `rm -rf -- "$target_dir"`, increments `CLEANUP_FAILURES` on failure.
  - `remove_dir` — skips absent paths, validates, prints `human_size` and path, handles `dry-run`, calls `confirm`, deletes via `remove_target`.
  - `run_cleanup_command` — runs CLI cleanup commands (e.g., `brew cleanup`, `npm cache clean --force`), logs `[done]`/`[error]`, increments `CLEANUP_FAILURES` on failure.
  - `human_size` — wraps `du -sh`; returns `"0B"` if absent or `"unavailable"` if `du` produces no output (used to refuse blind Trash deletion without Full Disk Access).
  - `is_app_running` / `check_app_running` — matches exact process name or `$app.app/Contents/MacOS`.
  - `confirm` — returns `0` for `yes`, `1` for `dry-run`, prompts `[y/N]` for `interactive`.

## Adding or Modifying a Cleanup Target

Keep all of these in sync in one change:

1. Declare a `CLEAR_*=0` flag near the top of `macbroom`.
2. Handle the flag in the argument-parsing `case` block and add it to the appropriate bundle flags (`--all-dev`, `--all-browsers`, `--all-apps`, `--full`).
3. Add a numbered section using `remove_dir` (for directories) or `command -v` + `run_cleanup_command` (for official CLI cleanup commands), printing an `[info]` message in the `else` branch explaining the opt-in flag.
4. Call `check_app_running` if the target belongs to an active desktop app.
5. Update `show_help()` in `macbroom` and the flag/target tables in `README.md`.
6. Follow the verification commands above.

## `zsh` Conventions & Gotchas

- **Never name a variable `path`** (even `local path`): in `zsh`, `path` is tied to `$PATH` and overwrites binary lookup. Use `target_dir`, `item_path`, `as_path`, etc.
- Use `[[ ... ]]` for test conditions and double-quote paths (`"$target_dir"`).
- Use the `zsh` null-glob qualifier `(N)` for globs (e.g., `"$DIR"/*(N)`).
- Pass `--` before paths in `rm -rf --` and `cd -P --`.
- Preserve the existing output tag conventions: `[info]`, `[skip]`, `[warn]`, `[notice]`, `[dry-run]`, `[done]`, `[error]`.
- Keep `--old-android-studio` as a backwards-compatible alias for `--android-studio`.
- For `~/.Trash`, delete entries inside `"$TRASH_DIR"` (`*(N)` and `.*(N)`) rather than removing `$TRASH_DIR` itself, and abort the Trash section if `human_size` returns `"unavailable"`.
- Only change what the task requires; keep `macbroom` simple and readable. Do not comment obvious lines — comment only non-obvious logic.

## Release & CI Boundaries

- `.github/workflows/release-homebrew.yml` expects release tags matching `^v[0-9]+\.[0-9]+\.[0-9]+([.-][0-9A-Za-z.-]+)?$` and uses `secrets.HOMEBREW_TAP_GITHUB_TOKEN`.
- Never commit secrets, tokens, or personal paths into the repo.
- Do not modify `.github/workflows/release-homebrew.yml` unless explicitly requested.
