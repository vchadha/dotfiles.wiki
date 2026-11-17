What each package sets up. The [README](https://github.com/vchadha/dotfiles#whats-included)
has the short list.

## `common` (every machine)

### zsh

**Prompt**

- Left: the current folder in blue, then one `❯` per nested shell (a tmux
  pane doesn't count as one). A yellow `!` in front means the last command
  failed. As root, the username shows up in yellow.
- Right: how long the last command took, the git branch (green when clean,
  yellow with uncommitted changes), and the full path. Git info only
  refreshes after `cd`, `cp`, `git`, `rm`, `touch`, `mv` or `vim`, which keeps
  the prompt fast in big repos.

**History**: 5,000 commands saved and shared live between open shells.
Duplicates are dropped, and a command starting with a space isn't saved.
<kbd>↑</kbd>/<kbd>↓</kbd> search history for lines starting with the first
word you've typed.

**Completion**

- Exact match first, then case-insensitive
- Partial words work: `f.b` completes to `foo.bar`
- Menu you can move through with the arrow keys, grouped under headings

**Plugins**

- [zsh-autosuggestions](https://github.com/zsh-users/zsh-autosuggestions):
  suggests the rest of the line from history in grey; <kbd>→</kbd> accepts.
  `cd` commands are never suggested.
- sudo: <kbd>Esc</kbd> <kbd>Esc</kbd> puts `sudo` in front of the current
  line, or the last command if the line is empty.

**Aliases**: `ll` (`ls -al`), `lt` (`ls -lt`, newest first), `....` (up two
folders).

### bash and sh

Same environment variables and functions as zsh, from `~/.shell/`. The prompt,
plugins and completion are zsh-only.

### Functions

| Function | What it does |
|---|---|
| `dots status` | git for the dotfiles repo, from any folder |
| `lookup '*.js' pattern` | grep every file under `.` whose name matches |
| `scratch` | opens a shell in a new temp folder, deletes it on exit |
| `subtree '*.js' src` | `tree` showing only matching files (zsh) |
| `append_path DIR`, `prepend_path DIR` | add `DIR` to `PATH` without duplicates |

### vim

- 4-space indent with spaces, text wraps at 75 columns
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

Prefix is <kbd>Ctrl</kbd>+<kbd>a</kbd>. Windows and panes are numbered from 1.

| Keys | Action |
|---|---|
| prefix <kbd>v</kbd> / <kbd>h</kbd> | split side by side / stacked, in the current folder |
| <kbd>Ctrl</kbd>+<kbd>h</kbd><kbd>j</kbd><kbd>k</kbd><kbd>l</kbd> | move between panes (no prefix) |
| prefix <kbd>+</kbd> | zoom the pane |
| prefix <kbd>w</kbd> / <kbd>n</kbd> | new window / rename window |
| <kbd>Alt</kbd>+<kbd>j</kbd> / <kbd>k</kbd> | previous / next window (no prefix) |
| prefix <kbd>x</kbd> / <kbd>X</kbd> | close pane / window |
| prefix <kbd>Ctrl</kbd>+<kbd>x</kbd> | close every other window (asks first) |
| prefix <kbd>Q</kbd> | end the session (asks first) |
| prefix <kbd>Ctrl</kbd>+<kbd>s</kbd> | show/hide the status bar |
| prefix <kbd>r</kbd> | reload the config |

Copy mode uses vi keys: <kbd>v</kbd> starts a selection, <kbd>y</kbd> copies
it to the system clipboard. Mouse is on and scrollback is 20,000 lines.

### gotop

Per-core CPU graph across the top, disk and memory below it, then network and
processes. Temperatures in °C.

## `macos` (every Mac)

- **Homebrew** on `PATH`
- **Toolchains**, each set up only if it's installed: Rust (cargo), Lean
  (elan), Bun, .NET, nvm, pyenv, opam, SDKMAN, VS Code's `code` command
- **Colima**: `DOCKER_HOST` points at Colima's socket, once `~/.colima` exists
- **AWS SAM CLI** telemetry off
- **`og [remote]`**: opens the repo's remote (default `origin`) in the browser
- tmux copies with `pbcopy`
- gotop's config is linked into `~/Library/Application Support/gotop/`, where
  gotop looks for it on macOS

## `arch` (every Arch machine)

### sway

<kbd>Super</kbd> is the modifier.

| Keys | Action |
|---|---|
| <kbd>Super</kbd>+<kbd>Enter</kbd> | terminal (kitty) |
| <kbd>Super</kbd>+<kbd>d</kbd> | app launcher (rofi) |
| <kbd>Super</kbd>+<kbd>Esc</kbd> | power menu: shut down, reboot, suspend, log out, lock |
| <kbd>Super</kbd>+<kbd>Shift</kbd>+<kbd>q</kbd> | close window |
| <kbd>Super</kbd>+<kbd>Shift</kbd>+<kbd>e</kbd> | exit sway (asks first) |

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

- **ssh-agent**: one agent shared by every shell; asks for your key once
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
- **nom** RSS reader on `PATH`
- **Unity CLI** environment
