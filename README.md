# dotfiles

Personal dotfiles for macOS and Fedora. Includes Neovim, Kitty, Zsh, and Git config.

## What's included

- **nvim** — [LazyVim](https://lazyvim.org) with configs for Python, Ruby, Rust, SQL
- **kitty** — Catppuccin Mocha theme, FiraCode Nerd Font
- **zsh** — oh-my-zsh, pyenv, rbenv, direnv
- **git** — global gitconfig, difftastic as difftool
- **Brewfile** — all personal tooling (macOS)
- **packages-fedora.txt** — the same tooling via dnf (Fedora); Lazy* tools and the Nerd Font are fetched from their GitHub releases

## Fresh install

```bash
git clone https://github.com/mau5mat/dotfiles ~/dotfiles
~/dotfiles/install.sh
```

Existing configs are moved to `<file>.bak.<timestamp>` before being symlinked.

## Machine-specific config

`~/.zshrc.local` and `~/.secrets` are sourced if present and not tracked. For example, on the Mac:

```bash
export DEV_DIR="$HOME/Development"
```

Git reads `~/.gitconfig.local` last, so it overrides the tracked `.gitconfig`. To use a work email only for repos under a work folder:

```ini
# ~/.gitconfig.local
[includeIf "gitdir:~/Development/work/"]
	path = ~/.gitconfig-work

# ~/.gitconfig-work
[user]
	email = you@work.com
```

## Manual steps after install

- **Ruby**: `rbenv install <version>` then `rbenv global <version>`
- **Python**: on Fedora, first `git clone https://github.com/pyenv/pyenv ~/.pyenv`; then `pyenv install <version>` and `pyenv global <version>`
- **Rust**: `curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh`
- **Haskell**: on Fedora, first install ghcup with `curl --proto '=https' --tlsv1.2 -sSf https://get-ghcup.haskell.org | sh`; then `ghcup tui` to install GHC + Cabal, and install `haskell-language-server` via Mason in Neovim
- **Neovim**: launch and run `:Lazy` to install plugins, then `:TSInstall all` for treesitter parsers
- **Hex** (voice dictation): installed by the Brewfile via the `anomalyco/tap` tap on macOS, and by `install.sh` on Fedora (rpm checked against the SHA-256 in Hex's release manifest). Open it once to grant permissions and download a speech model.
- **herdr** (agent control center): not in Homebrew. On macOS, download the app from https://herdr.dev, or read the installer script on its download page before running it. On Fedora, `install.sh` runs that vendor installer (saved to a file, not piped) into `~/.local`; it trusts releases.herdr.dev, and the app updates itself. Its config lives in `~/.config/herdr-app`.
