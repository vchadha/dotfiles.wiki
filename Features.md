What each package sets up. The [README](https://github.com/vchadha/dotfiles#whats-included)
has the short list.

## `common` (every machine)

### zsh

**Prompt**

- Left: the current folder in blue, then one `❯` per nested shell (a tmux
  pane doesn't count as one). A yellow `!` in front means the last command
  failed. As root, the username shows up in yellow.
- Right: how long the last command took, the git branch (green when clean,
  yellow with uncommitted changes), and the full path. Git info refreshes
  when the shell starts and after `cd`, `cp`, `git`, `dots`, `rm`, `touch`,
  `mv` or `vim`, so other commands don't wait on git in big repos.

**History**: 5,000 commands saved and shared live between open shells.
A command repeated straight away is saved once, and one starting with a space
isn't saved.
<kbd>↑</kbd>/<kbd>↓</kbd> search history for lines starting with the first
word you've typed.

**Completion**

- Exact match first, then case-insensitive
- Partial words work: `f.b` completes to `foo.bar`
- <kbd>Tab</kbd> fills in the first match straight away; <kbd>Tab</kbd> again
  or the arrow keys move through the rest, grouped under headings

**Plugins**

- [zsh-autosuggestions](https://github.com/zsh-users/zsh-autosuggestions):
  suggests the rest of the line from history in grey; <kbd>→</kbd> accepts.
  `cd` commands are never suggested.
- sudo: <kbd>Esc</kbd> <kbd>Esc</kbd> puts `sudo` in front of the current
  line, or the last command if the line is empty.

**Keys**: emacs-style (<kbd>Ctrl</kbd>+<kbd>A</kbd> / <kbd>E</kbd> for start /
end of line, <kbd>Ctrl</kbd>+<kbd>R</kbd> to search history), even though the
editor is vim.

**Aliases**: `ll` (`ls -al`), `lt` (`ls -lt`, newest first), `....` (up two
folders).

### bash and sh

bash gets the same environment variables and the shared functions, from
`~/.shell/`. sh gets the environment only. The prompt, plugins, completion,
aliases and `subtree` are zsh-only.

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
- Mouse on; search highlights as you type, <kbd>\\</kbd> <kbd>Space</kbd> clears it
- Plugins:
  - [NERDTree](https://github.com/preservim/nerdtree) file tree, with
    [git status markers](https://github.com/Xuyuanp/nerdtree-git-plugin)
  - [vim-devicons](https://github.com/ryanoasis/vim-devicons): file icons
    (needs a Nerd Font)
  - [tcomment](https://github.com/tomtom/tcomment_vim): `gcc` toggles a
    comment on the line, `gc{motion}` on a range
  - [goyo](https://github.com/junegunn/goyo.vim): `:Goyo` for distraction-free
    writing

### tmux

Prefix is <kbd>Ctrl</kbd>+<kbd>a</kbd>; press it twice to send
<kbd>Ctrl</kbd>+<kbd>a</kbd> to the shell. Windows and panes are numbered
from 1. Every key is on [[Keybindings Mac]] (same on the ThinkPad).

Copy mode uses vi keys: <kbd>v</kbd> starts a selection, <kbd>y</kbd> copies
it to the system clipboard. Mouse is on and scrollback is 20,000 lines.

### uv

Python versions, virtual environments and tools. Pythons install into
`~/.local/bin` (`uv python install 3.13` gives `python3.13`); `uv python pin`
writes a `.python-version`, `uv venv` makes an environment and `uv run` runs
inside it. Tab completion comes from the package where it ships one
(Homebrew does), otherwise from `uv generate-shell-completion`.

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
- tmux copies with `pbcopy`
- gotop's config is linked into `~/Library/Application Support/gotop/`, where
  gotop looks for it on macOS

## `arch` (every Arch machine)

### sway

<kbd>Super</kbd> is the modifier; every key is on [[Keybindings ThinkPad]].

- Gaps between windows. kitty, Nautilus, pavucontrol, Blueman and a few
  others open floating.
- Idle: locks after 5 minutes, turns screens off after 10, and locks before
  sleep. Firefox in fullscreen keeps the screen awake.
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
