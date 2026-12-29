# CLAUDE.md

Personal dotfiles for zsh (oh-my-zsh) and tmux, set up by a single bash script. No build step and no test suite.

## How it fits together

- The repo must live in `~/.dotfiles`: `install.sh`, `.zshrc` and `system/paths` all hardcode that path.
- `install.sh` symlinks **every** entry of `conf_files/` into `$HOME` under the same name. To add a config file, drop it there; no script change is needed. Anything already at the destination is renamed with a timestamp suffix.
- Because of the symlinks, `~/.zshrc`, `~/.tmux.conf` and `~/.global_gitignore` **are** the repo files: an edit is live for new shells immediately, and tools that append to `~/.zshrc` (nvm, deno, ...) leave uncommitted changes here.
- `.zshrc` sources **every** non-hidden file directly in `system/` (after oh-my-zsh) in alphabetical order, so `aliases.local` can override `aliases`. It then sources `~/.zshrc.local` if present.
- `.zshrc` loads nvm with `--no-use` and puts the default node on `PATH` itself, to keep startup fast.
- `bin/` is added to `PATH` by `system/paths`; its scripts must be executable.
- `bin/upgrade` upgrades the apt packages, runs `git pull --ff-only` on the checked-out branch, then `install.sh`. It must run as the user, not with `sudo`, or `$HOME` and file ownership would be wrong.

## Local vs shared

- `*.local` is gitignored. Machine-specific or private things go in `system/<name>.local` or `~/.zshrc.local`, never in tracked files.
- The GitHub repo is meant to be cloned on other machines: in tracked files use `$HOME` rather than absolute home paths, and guard optional tools (`[ -s file ] && . file`).
- `conf_files/.global_gitignore` is git's global `core.excludesfile`, so its patterns affect every repo on the machine, this one included. It ignores `CLAUDE.md`.

## Conventions

- `install.sh` must stay safe to re-run: check before installing, linking or cloning.
- It supports `apt` and `yum`. A new package manager needs an entry in `managers` plus a branch in both `case $manager` blocks.
- `install.sh` and `bin/` are bash; `system/` and `.zshrc` are zsh.
- tmux plugins are declared with `@plugin` in `.tmux.conf` and installed by tpm (from `install.sh`, or prefix + I). `catppuccin/tmux` lands in `~/.tmux/plugins/tmux` and is also `run` explicitly before the status line, which needs its options. The `run '~/.tmux/plugins/tpm/tpm'` line stays last.
- Work happens on `dev`, then is merged into `main`. The README one-liner clones the default branch.

## Checking changes

```bash
bash -n install.sh && bash -n bin/upgrade
zsh -n conf_files/.zshrc
zsh -i -c exit                                   # loads the real config
tmux -L test -f conf_files/.tmux.conf new -d     # separate server, leaves real sessions alone
tmux -L test kill-server
```

Don't run `install.sh` just to test it: it uses `sudo`, changes the login shell and modifies `$HOME`.
