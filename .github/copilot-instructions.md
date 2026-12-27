# GitHub Copilot Instructions

Follow [AGENTS.md](../AGENTS.md) as the canonical guide and [CONTRIBUTING.md](../CONTRIBUTING.md) for contributor standards.

## Quick Reminders

- `macbroom` is a single-file, zero-dependency native `zsh` script for macOS. Do not add external runtimes or dependencies.
- Never require `sudo`, never operate outside the resolved `$HOME_DIR`, and never bypass `validate_home_target` / `remove_target` / `remove_dir`.
- Never touch persistent user data (passwords, Keychain, browser history/cookies/bookmarks, Git repos, SSH/GPG keys).
- Put aggressive or large caches behind explicit opt-in flags, update bundle flags (`--all-dev`, `--all-browsers`, `--all-apps`, `--full`), `show_help()`, and `README.md`, and guard desktop app caches with `check_app_running`.
- Never use `path` as a variable name in `zsh` (it is tied to `$PATH`). Always quote paths, use `[[ ... ]]`, and use the `(N)` null-glob qualifier.
- Verify changes with `zsh -n macbroom`, `./macbroom --help`, and `./macbroom --dry-run --full` (never run non-dry-run cleanup against the real `$HOME`).
