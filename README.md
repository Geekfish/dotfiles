# Dotfiles & New Laptop Setup

## Table of Contents

<!-- TOC -->

- [Dotfiles & New Laptop Setup](#dotfiles--new-laptop-setup)
    - [Table of Contents](#table-of-contents)
    - [About](#about)
    - [General](#general)
        - [Essentials](#essentials)
        - [Might be needed later](#might-be-needed-later)
    - [Dotfiles](#dotfiles)
        - [New machine](#new-machine)
        - [Machine with the old symlinked dotfiles](#machine-with-the-old-symlinked-dotfiles)
        - [Everyday use](#everyday-use)
        - [Setup scripts](#setup-scripts)
        - [Linux dev VM](#linux-dev-vm)
        - [Agent plugins](#agent-plugins)
        - [Agent instructions](#agent-instructions)
        - [GPG](#gpg)
    - [Fonts](#fonts)

<!-- /TOC -->
## About

This is just my personal guide for keeping track of my configurations and facilitate setting up a new machine.

The TOC in this document is built with the [Auto Markdown TOC](https://marketplace.visualstudio.com/items?itemName=huntertran.auto-markdown-toc) VS Code extension.

## General

Before installing the dotfiles it may be a good idea to install some of the things below.

### Essentials

- ⌨️ [iTerm2](https://www.iterm2.com/)
- 🍺 [Brew](https://brew.sh/)
- 🐏 [Herdr](https://herdr.dev/)
- 🔑 [1password](https://1password.com/)<sup>1</sup>
- 🗃 [Google Drive](https://www.google.com/drive/download/)
- 📝 [Obsidian](https://obsidian.md/)

### Might be needed later

Usually don't need to be install straight away.

- 🖥️ [Flameshot](https://flameshot.org/)
- 🥞 [TablePlus](https://tableplus.com/)
- 💬 [Signal](https://signal.org/)
- 📽 [Deckset](https://www.deckset.com/)<sup>1</sup>
- 🗝 [Keybase](https://keybase.io/docs/the_app/install_macos)
- 💼 [Office 365](https://www.office.com/)<sup>1</sup>
- 🎧 [Spotify](https://www.spotify.com/de/download/mac/)<sup>1</sup>
- 💻 [Visual Studio Code](https://code.visualstudio.com/)
  Don't forget to sync settings!

## Dotfiles

The dotfiles are managed with [chezmoi](https://www.chezmoi.io/). The repo lives in `~/dotfiles`. Files under `home/` map to `$HOME`.

On the first run, chezmoi asks:

- if this is a work machine, and if so, the URL of the private work repo
- your name, emails and PGP signing key IDs for git

The answers stay in `~/.config/chezmoi/chezmoi.toml` on that machine. They are never written to this repo's files. Signing key IDs refer to public PGP keys.

Commits to this repo still carry an author email and a signature, like any git commit. That email is a separate choice per repo. It does not make the emails entered at the prompts public, and they do not have to match it.

Work machines also ask for the git URL of a private repo with work-only files. chezmoi clones it to `~/.local/share/dotfiles-work`, and this repo only links to its files. The clone needs an SSH key with access to that repo.

### New machine

1. Install [Brew](https://brew.sh/), then chezmoi:

```zsh
brew install chezmoi
```

2. Clone and apply. Answer the prompts.

```zsh
chezmoi init --apply --source ~/dotfiles Geekfish/dotfiles
```

### Machine with the old symlinked dotfiles

The old setup linked files from `~/dotfiles` into `$HOME`. chezmoi copies them instead.

1. Install chezmoi and update the repo. Some old links point to moved files and break until step 3.

```zsh
brew install chezmoi
cd ~/dotfiles && git pull
```

2. Create the machine config. Answer the prompts with the values from `~/.gitconfig_personal` and `~/.gitconfig_work`.

```zsh
chezmoi init --source ~/dotfiles
```

3. Review, then replace the old links with real files:

```zsh
chezmoi diff
chezmoi apply
```

4. Delete `~/.gitconfig_personal`. chezmoi now writes its values into `~/.gitconfig`. Keep `~/.gitconfig_work`, because chezmoi now writes that file.

### Everyday use

- Edit a file: `chezmoi edit ~/.zshrc`, or edit it under `~/dotfiles/home/` and run `chezmoi apply`.
- Pick up a change made directly in `$HOME`: `chezmoi re-add`.
- Pull and apply changes from another machine: `chezmoi update`.

### Setup scripts

`chezmoi apply` also runs these scripts from `home/.chezmoiscripts/`:

- **Brew packages:** runs `brew bundle --global` again whenever `Brewfile` changes. Brew packages and casks live in `Brewfile`. On work machines it also includes the private repo's `Brewfile`.
- **Herdr plugins:** installs the Herdr plugins listed in the script that are missing. Herdr keeps its own plugin state, so the repo only lists the plugins.
- **Agent plugins:** adds the agent-plugins marketplace and installs its plugins in Claude Code and Codex. Runs again when the plugin list changes.
- **Completions:** generates Heroku and Poetry completions into `~/.zfunc`, once per machine.

### Linux dev VM

On Apple Silicon, create the Ubuntu ARM64 VM once after applying the dotfiles:

```zsh
mise install lima
limactl start -y --name=dev ~/.config/lima/dev.yaml
```

Lima copies the [template](home/dot_config/lima/dev.yaml) at creation. Use `limactl edit dev` to change an existing VM.

Run `limactl start dev` when needed. From a project in `~/workspace` or `~/.t3/projects`, run `limactl shell dev nerdctl build -t myapp .` without `sudo`. Both directories are read-only in the VM. Use the guest home for writable files.

`limactl stop dev` frees memory and keeps images, volumes and build caches.

### Agent plugins

Own skills live in the [agent-plugins](https://github.com/Geekfish/agent-plugins) marketplace, not here. A setup script adds that marketplace and installs its plugins in Claude Code and Codex. OpenCode plugins need a separate install process, see the work setup.

The local sidebar plugins live in `home/dot_config/opencode/plugins/`. chezmoi installs them, and OpenCode discovers them automatically. No package install or extra configuration needed.

- [session-id](home/dot_config/opencode/plugins/session-id/tui.tsx) shows the current OpenCode session ID and the local date and time of its last user or assistant message.
- [session-links](home/dot_config/opencode/plugins/session-links/tui.tsx) lists the Linear tickets and MRs/PRs of the current session, grouped and rendered as clickable terminal links. MRs and PRs are auto-reported by a tool hook when a tool creates or pushes to one. Agents report Linear tickets via the plugin's `links_report` tool. No APIs are called. Links need a terminal with OSC 8 support; elsewhere they are plain text.

### Agent instructions

`home/.chezmoitemplates/agents.md` holds the shared rules for coding agents. chezmoi writes them into `~/.claude/CLAUDE.md`, `~/.codex/AGENTS.md` and `~/.config/opencode/AGENTS.md`, because Codex and OpenCode cannot import other files. Edit the shared file, not the generated ones, then run `chezmoi apply`.

Each generated file has its own secret word. Ask an agent for it to check that it loaded its file.

### GPG

1. To store GPG passphrases in the keychain, you need to run:

```zsh
mkdir -p -m 0700 ~/.gnupg
echo "pinentry-program $(which pinentry-mac)" | tee ~/.gnupg/gpg-agent.conf
pkill -TERM gpg-agent
```

and restart the terminal session.

Next time you're asked for the passphrase, it will be stored in the keychain.

2. Make sure you import a valid GPG key, see also [GPG, Github and Keybase guide](https://github.com/pstadler/keybase-gpg-github).

3. chezmoi sets the key and author details from the answers to its prompts.

## Fonts

`Fira Code` is a good monospace font for coding that supports [ligatures](https://www.wikiwand.com/en/Ligature_(writing)). It can be installed using `brew` (see above).
Further config might be required depending on the editor, [see here for VSCode](https://github.com/tonsky/FiraCode/wiki/VS-Code-Instructions).

---
<sup>1</sup> Requires license/subscription (but might also have a free plan)
