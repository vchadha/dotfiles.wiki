The Mac-only shortcuts, by app. Rectangle and Ghostty use their default
shortcuts. The repo changes one Ghostty setting: the left Option key works as Alt.

## Watch out for

- **tmux takes five Ctrl keys from zsh.** [[Keybindings Shared]] lists them and
  what to press instead.
- **Only the left Option key works as Alt.** The right one still types special
  characters, so use the left one for tmux's Option+J/K.
- **Rectangle vs tmux:** Rectangle's Ctrl+Option+J/K snap windows to
  corners; tmux's Option+J/K (no Ctrl) switch windows. Close, but no clash.
- **Rectangle asks which shortcuts to use the first time it runs.** This page
  lists the "Rectangle" set (Ctrl+Option). If you picked "Spectacle", the
  halves and maximize use Cmd+Option instead.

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
Fourths and Sixths have no shortcut. Rectangle's source also gives
Ctrl+Option+Cmd+←/→ to previous / next display, but they aren't in the menu
here; check Settings → Shortcuts if you use a second screen.

## Ghostty

Mostly Cmd, so nothing here clashes with tmux or zsh.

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
| <kbd>Cmd</kbd>+<kbd>K</kbd> | clear screen (does nothing inside tmux) |
| <kbd>Cmd</kbd>+<kbd>F</kbd> | search |
| <kbd>Cmd</kbd>+<kbd>=</kbd> / <kbd>-</kbd> / <kbd>0</kbd> | font bigger / smaller / reset |
| <kbd>Cmd</kbd>+<kbd>Return</kbd> | fullscreen |
| <kbd>Cmd</kbd>+<kbd>Shift</kbd>+<kbd>P</kbd> | command palette |
| <kbd>Cmd</kbd>+<kbd>,</kbd> / <kbd>Cmd</kbd>+<kbd>Shift</kbd>+<kbd>,</kbd> | open / reload config |
| <kbd>Option</kbd>+<kbd>←</kbd> / <kbd>→</kbd> | back / forward a word |

Ghostty splits and tabs close with the window. tmux sessions survive it, and
SSH disconnects.

## tmux, zsh, vim

Same on every machine: see [[Keybindings Shared]].
