Every shortcut on the ThinkPad (Arch + sway), by app. tmux, zsh and vim are
the same as on the Mac.

## Watch out for

- **Inside tmux, Ctrl+A, Ctrl+H, Ctrl+J, Ctrl+K and Ctrl+L belong to tmux**,
  so zsh's start of line, backspace, enter, delete to end of line and clear
  screen don't work in a tmux pane. Press Ctrl+A twice (or <kbd>Home</kbd>)
  for start of line, and use `clear` and the real <kbd>Backspace</kbd> /
  <kbd>Return</kbd>.
- **kitty's shortcuts use Ctrl+Shift**, tmux's use Ctrl or the prefix, and
  sway's use Super, so none of them clash.

## sway

<kbd>Super</kbd> is the modifier. Directions work with <kbd>H</kbd>
<kbd>J</kbd> <kbd>K</kbd> <kbd>L</kbd> or the arrow keys.

**Apps and session**

| Keys | Action |
|---|---|
| <kbd>Super</kbd>+<kbd>Return</kbd> | terminal (kitty) |
| <kbd>Super</kbd>+<kbd>D</kbd> | app launcher (rofi) |
| <kbd>Super</kbd>+<kbd>Shift</kbd>+<kbd>Q</kbd> | close window |
| <kbd>Super</kbd>+<kbd>Esc</kbd> | power menu: shut down, reboot, suspend, log out, lock |
| <kbd>Super</kbd>+<kbd>End</kbd> | lock |
| <kbd>Super</kbd>+<kbd>Home</kbd> | slideshow of `~/Pictures/background` |
| <kbd>Super</kbd>+<kbd>Print</kbd> | screenshot of everything |
| <kbd>Super</kbd>+<kbd>Shift</kbd>+<kbd>Print</kbd> | screenshot of a dragged area |
| <kbd>Super</kbd>+<kbd>Shift</kbd>+<kbd>C</kbd> | reload sway config |
| <kbd>Super</kbd>+<kbd>Shift</kbd>+<kbd>E</kbd> | exit sway (asks) |

Screenshots go to `~/Pictures/Screenshots/`.

**Windows**

| Keys | Action |
|---|---|
| <kbd>Super</kbd>+direction | focus |
| <kbd>Super</kbd>+<kbd>Shift</kbd>+direction | move |
| <kbd>Super</kbd>+<kbd>R</kbd> | resize mode: directions resize, <kbd>Return</kbd>/<kbd>Esc</kbd> leaves |
| <kbd>Super</kbd>+<kbd>F</kbd> | fullscreen |
| <kbd>Super</kbd>+<kbd>Shift</kbd>+<kbd>Space</kbd> | float / tile |
| <kbd>Super</kbd>+<kbd>Space</kbd> | switch focus between floating and tiled |
| <kbd>Super</kbd>+drag | move a floating window (right-drag resizes) |
| <kbd>Super</kbd>+<kbd>A</kbd> | focus the parent container |

**Workspaces and layout**

| Keys | Action |
|---|---|
| <kbd>Super</kbd>+<kbd>1</kbd>…<kbd>8</kbd> | go to workspace |
| <kbd>Super</kbd>+<kbd>Shift</kbd>+<kbd>1</kbd>…<kbd>8</kbd> | move window there |
| <kbd>Super</kbd>+<kbd>B</kbd> / <kbd>V</kbd> | next window opens beside / below |
| <kbd>Super</kbd>+<kbd>S</kbd> / <kbd>W</kbd> / <kbd>E</kbd> | stacked / tabbed / toggle split |
| <kbd>Super</kbd>+<kbd>Shift</kbd>+<kbd>-</kbd> | send window to the scratchpad |
| <kbd>Super</kbd>+<kbd>-</kbd> | show / cycle the scratchpad |

**Media keys**

| Keys | Action |
|---|---|
| volume keys, mic mute | PulseAudio volume / mute |
| brightness keys | ±5% |
| <kbd>Super</kbd>+<kbd>=</kbd> | play / pause |
| <kbd>Super</kbd>+<kbd>]</kbd> / <kbd>[</kbd> | next / previous track |

## kitty

kitty's defaults; the config doesn't change any.

| Keys | Action |
|---|---|
| <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>C</kbd> / <kbd>V</kbd> | copy / paste |
| <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>T</kbd> / <kbd>Q</kbd> | new / close tab |
| <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>→</kbd> / <kbd>←</kbd> | next / previous tab |
| <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>Return</kbd> / <kbd>W</kbd> | new / close kitty window (split) |
| <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>L</kbd> | next split layout |
| <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>=</kbd> / <kbd>-</kbd> / <kbd>Backspace</kbd> | font bigger / smaller / reset |
| <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>↑</kbd> / <kbd>↓</kbd> | scroll a line |
| <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>H</kbd> | scrollback in a pager |
| <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>E</kbd> | pick a URL on screen to open |

## tmux, zsh, vim

Same as the Mac: see [[Keybindings Mac]]. (tmux copies with `wl-copy` here
instead of `pbcopy`.)
