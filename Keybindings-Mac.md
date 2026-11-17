Every shortcut on the Macs, by app. Rectangle and Ghostty aren't configured
in the repo, so their sections show the defaults; a Mac where you changed
them in the app's settings will differ.

## Watch out for

- **Inside tmux, Ctrl+A, Ctrl+H, Ctrl+J, Ctrl+K and Ctrl+L belong to tmux.**
  zsh never sees them, so these stop working in a tmux pane:
  | Key | zsh would do | Instead, in tmux |
  |---|---|---|
  | Ctrl+A | start of line | press Ctrl+A twice, or <kbd>Home</kbd> |
  | Ctrl+L | clear screen | `clear`, or Ghostty's <kbd>Cmd</kbd>+<kbd>K</kbd> |
  | Ctrl+K | delete to end of line | — |
  | Ctrl+H, Ctrl+J | backspace, enter | <kbd>Backspace</kbd>, <kbd>Return</kbd> |
- **Option+J / Option+K (tmux windows) need Option to act as Alt.** Ghostty
  does that by default only on U.S. and U.S. International layouts. On any
  other layout, Option+J types `∆`; add
  `macos-option-as-alt = left` to Ghostty's config.
- **Rectangle vs tmux:** Rectangle's Ctrl+Option+J/K snap windows to
  corners; tmux's Option+J/K (no Ctrl) switch windows. Close, but no clash.
- **Rectangle picks its shortcut set on first launch.** These are the
  "Rectangle" defaults (Ctrl+Option), confirmed against the home MacBook
  Pro's menu. If
  a Mac picked "Spectacle" instead, the halves and maximize are Cmd+Option.

## Rectangle (window snapping)

All Ctrl+Option.

| Keys | Window goes to |
|---|---|
| <kbd>←</kbd> <kbd>→</kbd> <kbd>↑</kbd> <kbd>↓</kbd> | left / right / top / bottom half |
| <kbd>U</kbd> <kbd>I</kbd> <kbd>J</kbd> <kbd>K</kbd> | top-left / top-right / bottom-left / bottom-right quarter |
| <kbd>D</kbd> <kbd>F</kbd> <kbd>G</kbd> | first / center / last third |
| <kbd>E</kbd> <kbd>R</kbd> <kbd>T</kbd> | first / center / last two thirds |
| <kbd>Return</kbd> | maximize |
| <kbd>C</kbd> | center |
| <kbd>=</kbd> / <kbd>-</kbd> | larger / smaller |
| <kbd>Delete</kbd> | restore the size it had before |
| <kbd>Shift</kbd>+<kbd>↑</kbd> | full height |

Centre Section, Almost Maximise, and everything under Move to Edge,
Quarters and Sixths have no shortcut. Rectangle's source also gives
Ctrl+Option+Cmd+←/→ to previous / next display, but they aren't in the menu
here; check Settings → Shortcuts if you use a second screen.

## Ghostty

Mostly Cmd, so nothing here reaches tmux or zsh.

| Keys | Action |
|---|---|
| <kbd>Cmd</kbd>+<kbd>T</kbd> / <kbd>N</kbd> | new tab / window |
| <kbd>Cmd</kbd>+<kbd>W</kbd> | close |
| <kbd>Cmd</kbd>+<kbd>1</kbd>…<kbd>8</kbd>, <kbd>Cmd</kbd>+<kbd>9</kbd> | go to tab, last tab |
| <kbd>Cmd</kbd>+<kbd>Shift</kbd>+<kbd>[</kbd> / <kbd>]</kbd>, <kbd>Ctrl</kbd>+<kbd>Tab</kbd> | previous / next tab |
| <kbd>Cmd</kbd>+<kbd>D</kbd> / <kbd>Cmd</kbd>+<kbd>Shift</kbd>+<kbd>D</kbd> | split right / down |
| <kbd>Cmd</kbd>+<kbd>[</kbd> / <kbd>]</kbd> | previous / next split |
| <kbd>Cmd</kbd>+<kbd>Option</kbd>+arrows | go to split in that direction |
| <kbd>Cmd</kbd>+<kbd>Shift</kbd>+<kbd>Return</kbd> | zoom split |
| <kbd>Cmd</kbd>+<kbd>K</kbd> | clear screen |
| <kbd>Cmd</kbd>+<kbd>F</kbd> | search |
| <kbd>Cmd</kbd>+<kbd>=</kbd> / <kbd>-</kbd> / <kbd>0</kbd> | font bigger / smaller / reset |
| <kbd>Cmd</kbd>+<kbd>Return</kbd> | fullscreen |
| <kbd>Cmd</kbd>+<kbd>Shift</kbd>+<kbd>P</kbd> | command palette |
| <kbd>Cmd</kbd>+<kbd>,</kbd> / <kbd>Cmd</kbd>+<kbd>Shift</kbd>+<kbd>,</kbd> | open / reload config |
| <kbd>Option</kbd>+<kbd>←</kbd> / <kbd>→</kbd> | back / forward a word |

Ghostty splits and tabs close with the window. tmux sessions survive it, and
SSH disconnects.

## tmux

Prefix is <kbd>Ctrl</kbd>+<kbd>A</kbd>: press it, let go, then the key.

| Keys | Action |
|---|---|
| prefix <kbd>v</kbd> / <kbd>h</kbd> | split side by side / stacked |
| <kbd>Ctrl</kbd>+<kbd>H</kbd> <kbd>J</kbd> <kbd>K</kbd> <kbd>L</kbd> | move between panes (no prefix) |
| prefix <kbd>+</kbd> or <kbd>z</kbd> | zoom pane |
| prefix <kbd>x</kbd> | close pane |
| prefix <kbd>w</kbd> or <kbd>c</kbd> | new window |
| prefix <kbd>n</kbd> | rename window |
| <kbd>Option</kbd>+<kbd>J</kbd> / <kbd>K</kbd> | previous / next window (no prefix) |
| prefix <kbd>1</kbd>…<kbd>9</kbd> | go to window |
| prefix <kbd>X</kbd> | close window |
| prefix <kbd>Ctrl</kbd>+<kbd>X</kbd> | close every other window (asks) |
| prefix <kbd>d</kbd> | detach (session keeps running) |
| prefix <kbd>s</kbd> | list sessions |
| prefix <kbd>Q</kbd> | end the session (asks) |
| prefix <kbd>[</kbd> | copy mode: <kbd>v</kbd> select, <kbd>y</kbd> copy to clipboard, <kbd>q</kbd> quit |
| prefix <kbd>Ctrl</kbd>+<kbd>S</kbd> | show / hide the status bar |
| prefix <kbd>r</kbd> | reload config |
| prefix <kbd>?</kbd> | list every binding |

From a shell: `tmux new -s name`, `tmux ls`, `tmux attach -t name`.

## zsh

| Keys | Action |
|---|---|
| <kbd>↑</kbd> / <kbd>↓</kbd> | history, matching the first word typed |
| <kbd>→</kbd> or <kbd>End</kbd> | accept the grey suggestion |
| <kbd>Tab</kbd> | fill in the first match; again, or arrow keys, for the rest |
| <kbd>Ctrl</kbd>+<kbd>R</kbd> | search history |
| <kbd>Esc</kbd> <kbd>Esc</kbd> | put `sudo` in front (or of the last command) |
| <kbd>Ctrl</kbd>+<kbd>A</kbd> / <kbd>E</kbd> | start / end of line (in tmux, Ctrl+A twice) |
| <kbd>Home</kbd> | start of line |
| <kbd>Ctrl</kbd>+<kbd>W</kbd> / <kbd>U</kbd> | delete word / whole line |

## vim

| Keys | Action |
|---|---|
| <kbd>\\</kbd> <kbd>Space</kbd> | clear search highlight |
| `gcc` / `gc{motion}` | toggle comment on line / range |
| `:NERDTreeToggle` | file tree |
| `:Goyo` | distraction-free mode |
