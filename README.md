# dotfiles

My dotfiles for macOS and Linux servers, managed with [mise][mise] — one declarative `mise.toml` handles
symlinks, tools, packages, and macOS defaults. Shell is [zsh][zsh] with
[Powerlevel10k][p10k]; editor is [Helix][helix]; terminal is [Ghostty][ghostty]
(iTerm kept as a backup).

## Setup

One repo, every machine. On a fresh Mac or Linux server:

```sh
curl -fsSL https://mise.run | sh
~/.local/bin/mise bootstrap --from https://github.com/JSaterdalen/dotfiles.git --from-dir ~/.dotfiles
```

Or, with mise already installed: clone to `~/.dotfiles`, `mise trust`, `mise bootstrap`.

`mise bootstrap` does, in order:

| Step | macOS | Linux |
| ---- | ----- | ----- |
| `[bootstrap.packages]` | – | `zsh`, `git`, `curl` from the system package manager |
| `[dotfiles]` | all symlinks | all except Karabiner and Ghostty |
| `[bootstrap.settings.macos.defaults]` | iTerm prefs folder | skipped |
| `[bootstrap.user]` | login shell → zsh | login shell → zsh |
| `[tools]` | `java`, `node` | `helix`, `lazygit`, `eza`, `fzf`, `ripgrep`, `fd`, `jq`, `gh` |
| `bootstrap` task | `macos-defaults` (sudo, prompts once), then `brew bundle` | no-op |

zsh plugins clone themselves on first shell start.

### Homebrew

`Brewfile` is the core set every Mac gets. `Brewfile.personal` holds the
extras (media tools, drivers, games, most App Store apps) and is opt-in:

```sh
mise run personal     # install Brewfile.personal
mise run brew-drift   # what's installed but in neither file
```

After installing something new, add it to whichever file fits.

### Per-machine overrides

Untracked, picked up if present: `~/.gitconfig.local`, and
`~/projects/{work,personal}/.gitconfig.local` for per-directory git identity.

## Layout

| Path                | What                                             |
| ------------------- | ------------------------------------------------ |
| `mise.toml`         | tools, settings, dotfile symlinks, macOS defaults, brew task |
| `Brewfile` `Brewfile.personal` | Homebrew: core set, and personal-machine extras |
| `zsh/`              | `zshenv` / `zprofile` / `zshrc` / `path.zsh`, aliases, functions, plugins, p10k |
| `git/` `helix/` `karabiner/` `ghostty/` `iTerm/` | app configs        |
| `macos/wakeup`      | run by sleepwatcher on wake (restarts the Dock)  |
| `raycast-scripts/`  | Raycast script command (clipboard → keystrokes)  |

Everyday changes are made directly in `~/.dotfiles` (the symlinks point here);
re-run `mise bootstrap dotfiles apply` if you add a new dotfile entry.

## zsh startup

`~/.zshenv` (also linked as `$ZDOTDIR/.zshenv`, since zsh stops consulting
`~/.zshenv` once `ZDOTDIR` is exported) sets XDG vars, `ZDOTDIR`, and `$EDITOR`,
then sources `path.zsh`. It runs for *every* zsh, so it forks nothing.

`.zprofile` runs once per login shell and owns anything that shells out. It
re-sources `path.zsh` because macOS's `/etc/zprofile` runs `path_helper`, which
rebuilds `PATH` with the system entries first; `typeset -U path` makes the
second pass reorder rather than duplicate.

`.zshrc` is interactive-only: completions, plugins, prompt, history.

Config lives in `$ZDOTDIR`; anything zsh *generates* does not — history goes to
`$XDG_STATE_HOME/zsh`, the completion dump to `$XDG_CACHE_HOME/zsh`, and cloned
plugins to `$XDG_DATA_HOME/zsh/plugins`.

[mise]: https://mise.jdx.dev/
[zsh]: https://www.zsh.org/
[p10k]: https://github.com/romkatv/powerlevel10k
[helix]: https://helix-editor.com/
[ghostty]: https://ghostty.org/
