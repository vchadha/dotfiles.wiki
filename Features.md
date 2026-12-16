What each package sets up. To install them, see the
[README](https://github.com/vchadha/dotfiles#readme). Shortcuts are on
[[Keybindings Shared]], [[Keybindings Mac]] and [[Keybindings ThinkPad]].

## `common` (every machine)

### zsh

**Prompt**

- Left: the current folder in blue, then one `❯` per nested shell (a tmux
  pane doesn't count as one). A yellow `!` in front means the last command
  failed. As root, the username shows up in yellow.
- Right: how long the last command took, the git branch (green when clean,
  yellow with uncommitted changes), and the full path.
- The git branch only updates when the shell starts and after `cd`, `cp`,
  `git`, `dots`, `rm`, `touch`, `mv` or `vim`. That keeps the prompt fast in
  big repos.

**History**

- 5,000 commands, shared live between open terminals
- A command repeated straight away is saved once
- A command starting with a space isn't saved

**Completion**

- Exact match first, then case-insensitive
- Partial words work: `f.b` completes to `foo.bar`
- Matches are grouped under headings
- `dots install` and `./install.sh` complete their flags and profile names

**Plugins**

- [zsh-autosuggestions](https://github.com/zsh-users/zsh-autosuggestions):
  suggests the rest of the line from history in grey. It stops once you've typed
  more than 20 characters, and never suggests `cd` commands.
- sudo: a shortcut that puts `sudo` in front of the current line, or the last
  command if the line is empty.

**Keys**: emacs-style, even though the editor is vim.

**Aliases**: `ll` (`ls -al`), `lt` (`ls -lt`, newest first), `....` (up two
folders).

### bash and sh

bash gets the same environment variables and functions as zsh. sh gets the
environment variables only. The prompt, plugins, completion, aliases and
`subtree` are zsh-only.

### Functions

| Function | What it does |
|---|---|
| `dots status` | git for the dotfiles repo, from any folder |
| `dots install <profile>` | runs the repo's `install.sh`, from any folder |
| `lookup '*.js' pattern` | grep every file under `.` whose name matches |
| `scratch` | opens a shell in a new temp folder, deletes it on exit |
| `subtree '*.js' src` | `tree` showing only matching files (zsh; needs `tree`) |
| `append_path DIR` | add `DIR` to the end of `PATH`, unless it's already there |
| `prepend_path DIR` | put `DIR` first in `PATH`, moving it if it's already there |

### vim

- 4-space indent with spaces
- Prose (Markdown, plain text, commit messages) wraps at 75 columns; code doesn't
- Mouse on; search highlights as you type
- Plugins:
  - [NERDTree](https://github.com/preservim/nerdtree) file tree, with
    [git status markers](https://github.com/Xuyuanp/nerdtree-git-plugin)
  - [vim-devicons](https://github.com/ryanoasis/vim-devicons): file icons
    (needs a Nerd Font)
  - [tcomment](https://github.com/tomtom/tcomment_vim): comment and uncomment code
  - [goyo](https://github.com/junegunn/goyo.vim): distraction-free writing

### tmux

The prefix is <kbd>Ctrl</kbd>+<kbd>A</kbd>. Windows and panes are numbered from 1,
the mouse is on, and scrollback is 20,000 lines. Copy mode uses vi keys and copies
to the system clipboard.

### uv

Manages Python versions, virtual environments and tools. Tab completion works.

- `uv python install 3.13` installs `python3.13` into `~/.local/bin`
- `uv python pin` picks the version for a project
- `uv venv` makes an environment; `uv run` runs a command inside it

### gotop

Per-core CPU graph across the top, disk and memory below it, then network and
processes. Temperatures in °C.

### Claude Code

`~/.claude/CLAUDE.md`: instructions Claude Code follows in every project. The
rest of `~/.claude` (transcripts, memory, login) is never tracked.

## `macos` (every Mac)

- **Homebrew** on `PATH`
- **Toolchains**, each set up only if it's installed: Rust (cargo), Lean
  (elan), Bun, .NET, nvm, opam, SDKMAN, VS Code's `code` command
- **Colima**: `DOCKER_HOST` points at Colima's socket, once `~/.colima` exists
- **AWS SAM CLI** telemetry off
- **`og [remote]`**: opens the repo's remote (default `origin`) in the browser
- **[Ghostty](https://ghostty.org)**: the left Option key works as Alt, on every
  keyboard layout
- tmux copies with `pbcopy`
- gotop's config is linked into `~/Library/Application Support/gotop/`, where
  gotop looks for it on macOS

## `arch` (every Arch machine)

The programs, fonts and themes to install are on [[Arch Setup]].

### sway

- Gaps between windows. kitty, Nautilus, pavucontrol, Blueman and a few
  others open floating.
- Idle: locks after 5 minutes, turns screens off after 10, and locks before
  sleep.
- Firefox in fullscreen keeps the screen awake, but only when it runs as an X11
  app. The rule doesn't match Firefox running natively on Wayland.
- Monitors and input devices come from the host package's
  `~/.config/sway/host.conf`.

### Bar and the rest of the desktop

- [waybar](https://github.com/Alexays/Waybar): workspaces on the left; now
  playing, idle inhibitor, volume, network, battery and clock on the right
- [mako](https://github.com/emersion/mako) notifications
- [rofi](https://github.com/davatorium/rofi) with the "moon" theme
- GTK 3 settings, wallpaper and lock screen image
- Scripts in `~/.local/bin/scripts/`: `lock.sh`, `idle.sh`, `power.sh`, and
  `slideshow.sh` (full-screen slideshow of `~/Pictures/background`)

### Shell

- **ssh-agent**: reused across shells; asks for your key when it starts a new one
- **`update_mirrors`**: prints the 5 fastest pacman mirrors in France and the UK
- **`rsteam`**: starts Steam with the system GIO/GLib libraries preloaded,
  output logged to `/tmp/dumps/`
- tmux copies with `wl-copy`

## `host-thinkpad`

- **Monitors**: laptop screen at 1080p, 4K HDMI monitor to its right at 1.5×
  scale. Closing the lid turns the laptop screen off.
- **Touchpad**: tap to click, natural scrolling
- **[kitty](https://github.com/kovidgoyal/kitty)**: IBM Plex Mono, 75% opacity
- **[mpd](https://www.musicpd.org) + [ncmpcpp](https://github.com/ncmpcpp/ncmpcpp)**: music
- **[zathura](https://github.com/pwmt/zathura)**: PDF viewer
- **`bg_changer.sh`**: random wallpaper from `~/Pictures/background`
- **`battery_status`**: battery state, charge and time to full

## `host-macbookpro-home`

- **Playdate SDK**: `PLAYDATE_SDK_PATH` and its tools on `PATH`, if the SDK is
  in `~/Developer/PlaydateSDK`
- **nom** RSS reader on `PATH`, if it's in `~/Developer/RSS/nom`
- **Unity CLI** environment
