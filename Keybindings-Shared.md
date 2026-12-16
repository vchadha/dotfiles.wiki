tmux, zsh and vim shortcuts. They're the same on every machine. On a PC
keyboard, read <kbd>Option</kbd> as <kbd>Alt</kbd>.

## Watch out for

Inside tmux, these Ctrl keys belong to tmux, so zsh never sees them:

| Key | zsh would do | Instead, in tmux |
|---|---|---|
| Ctrl+A | start of line | press Ctrl+A twice, or <kbd>Home</kbd> |
| Ctrl+L | clear screen | `clear` |
| Ctrl+K | delete to end of line | no replacement |
| Ctrl+H, Ctrl+J | backspace, enter | <kbd>Backspace</kbd>, <kbd>Return</kbd> |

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
| prefix <kbd>[</kbd> | copy mode, to scroll back and select text: <kbd>v</kbd> select, <kbd>y</kbd> copy to clipboard, <kbd>q</kbd> quit |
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
