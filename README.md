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
| `[dotfiles]` | all symlinks | all except Karabiner, Ghostty, and the wakeup script |
| `[bootstrap.settings.macos.defaults]` | iTerm prefs folder | skipped |
| `[bootstrap.user]` | login shell → zsh | login shell → zsh |
| `[tools]` | `java`, `node` | `helix`, `lazygit`, `eza`, `fzf`, `ripgrep`, `fd`, `jq`, `gh` |
| `bootstrap` task | `macos-defaults` (sudo, prompts once), then `brew bundle` | no-op |

zsh plugins clone themselves on first shell start.

### After the first bootstrap

A few things bootstrap can't do for you:

- **Start a new login session** so zsh becomes the shell; plugins clone on that first start.
- **`gh auth login`** – git uses `gh` as its GitHub credential helper.
- **`~/.gitconfig.local`** – optional per-machine git settings (see below).
- macOS only:
  - `brew services start sleepwatcher` – runs `~/.wakeup` on wake.
  - Raycast → Settings → Extensions → Script Commands → Add Directories → `~/.dotfiles/raycast-scripts`.
  - 1Password → Settings → Developer → turn on the SSH agent. `~/.ssh/config` is not tracked here.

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

## Day to day

Everything is symlinked into `~/.dotfiles`, so editing a tracked file takes
effect immediately – commit and push when you're happy with it.

**Update a machine** to the latest version of this repo:

```sh
cd ~/.dotfiles && git pull && mise bootstrap
```

Config edits apply as soon as they're pulled; `mise bootstrap` picks up anything
new (links, tools, packages). `mise bootstrap status` shows what's applied and
`mise bootstrap --dry-run` previews changes.

**Add a dotfile**: put it in the repo, add a line to `[dotfiles]` in `mise.toml`,
then run `mise dotfiles apply`. Append `variants = [{ os = "macos" }]` to keep
it off Linux:

```toml
"~/.config/foo" = { source = "~/.dotfiles/foo", mode = "symlink" }
"~/.config/bar" = { source = "~/.dotfiles/bar", mode = "symlink", variants = [{ os = "macos" }] }
```

**Add a tool or package**:

| Where it should exist | How |
| --------------------- | --- |
| Macs | add a line to `Brewfile` (or `Brewfile.personal`), then `brew bundle --file ~/.dotfiles/Brewfile` |
| Linux, as a CLI tool | `[tools]` in `mise.toml`: `name = { version = "latest", os = ["linux"] }`, then `mise install` |
| Linux, from the distro | `[bootstrap.packages]` in `mise.toml`: `name = { os = "linux" }`, then `mise bootstrap` |
| Everywhere | `[tools]` without the `os` key |

**Machine-specific shell bits** shouldn't go in the repo. The docker/Caddy
aliases, for example, only define themselves on hosts that have
`~/docker/compose.yml`; follow that pattern (guard on a file or command
existing) rather than adding per-host files.

## Layout

| Path                | What                                             |
| ------------------- | ------------------------------------------------ |
| `mise.toml`         | tools, settings, dotfile symlinks, macOS defaults, brew task |
| `Brewfile` `Brewfile.personal` | Homebrew: core set, and personal-machine extras |
| `zsh/`              | `zshenv` / `zprofile` / `zshrc` / `path.zsh`, aliases, functions, plugins, p10k |
| `git/` `helix/` `karabiner/` `ghostty/` `iTerm/` | app configs        |
| `macos/wakeup`      | run by sleepwatcher on wake (restarts the Dock)  |
| `raycast-scripts/`  | Raycast script command (clipboard → keystrokes)  |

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
