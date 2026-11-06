Built-in themes: `terminal`, `onedark`, `tokyonight`, `catppuccin`, `gruvbox`
and `nord`. Pick one with `theme` in the config, or try one with
`lazycompose -theme nord`.

The default `terminal` theme uses your terminal's own colours, like lazygit
does: a green border on the active pane and a blue selected line. The others
use fixed colours. None of them change the terminal background, so transparent
terminals keep working.

## Your own themes

Add a theme under `themes` and select it with `theme`. It starts from the
built-in theme in `base` (`terminal` if left out) and changes only the colours
you list:

```yaml
theme: sunset
themes:
  sunset:
    base: onedark
    focus: "#ff9e64"
    select_bg: "#3b3052"
```

You can define several and switch between them with `theme`.

## Changing single colours

`colors` changes colours of whichever theme is active, on top of the theme:

```yaml
theme: nord
colors:
  focus: "#ebcb8b"
```

## Colours

Colours are hex values (`"#ff9e64"`, quoted) or terminal colour numbers from
0 to 255.

| Key | Used for |
| --- | --- |
| `border` | Borders of panes that are not focused |
| `focus` | Border and title of the focused pane, keys in the footer |
| `text` | Normal text |
| `dim` | Secondary text and group names |
| `green` | Running services |
| `yellow` | Partly running environments, questions and search matches |
| `red` | Errors and environments with problems |
| `select_bg` | Background of the selected row |
| `select_fg` | Text of the selected row |

A typo in a colour name or value is reported when lazycompose starts.

Hex colours need a terminal with truecolor. Where there is none, for example
in tmux without truecolor turned on, lazycompose picks the closest of the 256
colours instead. With only 16 colours, `red`, `green` and `yellow` use the
terminal's own red, green and yellow, `text` is white, `border` and `dim` are
grey, and `focus` and `select_bg` go by their hue. To get the exact colours in
tmux, add this to `~/.tmux.conf`:

```
set -as terminal-features ",*:RGB"
```
