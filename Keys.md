Lowercase keys act on the selection; the capital of the same letter is the
stronger version (`r` restart, `R` force recreate). Press `?` in lazycompose to
search the keys you have set, with the exact command each one runs.

| Key | Action | Name in config |
| --- | --- | --- |
| `tab` / `shift+tab` | Next / previous pane | `next_pane`, `prev_pane` |
| `1` `2` `3` | Jump to environments, services, logs | `focus_environments`, `focus_services`, `focus_logs` |
| `j` `k` / arrows | Move, or scroll the log pane | `move_down`, `move_up` |
| `/` | Filter environments; in the log pane, search the logs | `filter` |
| `!` | Show only environments with problems | `problems` |
| `e` | Edit the compose file | `edit` |
| `E` | Edit the environment's `.env` file, created if it does not exist yet | `edit_env` |
| `c` | Edit the lazycompose config file, see [Configuration](Configuration) | `edit_config` |
| `n` | Create an environment, see [Usage](Usage#creating-and-moving-environments) | `new_env` |
| `m` | Move or rename the selected environment (asks first if it has containers) | `move_env` |
| `f` | Pin or unpin the selected environment, see [Usage](Usage#quick-access) | `pin` |
| `u` | `docker compose up -d` | `up` |
| `d` | `docker compose down` (asks first); on a service, stops and removes only its containers | `down` |
| `s` | Stop the selected service, or start it if it is not running | `stop_start` |
| `r` | `docker compose restart` (asks first; `r` again restarts) | `restart` |
| `R` | `docker compose up -d --force-recreate` (asks first) | `recreate` |
| `p` | `docker compose pull` | `pull` |
| `U` | Update all running environments: `pull`, then `up -d`, one at a time (asks first) | `update_all` |
| `P` | Remove old images no container uses, see [Usage](Usage#old-images) (asks first) | `clean_images` |
| `z` | Zoom the focused pane to full screen, or back; `esc` also goes back | `zoom` |
| `v` | Show the compose file in the log pane instead of the logs, or the logs again, see [Usage](Usage#compose-file) | `compose_view` |
| `l` | Fetch the logs again | `logs` |
| `o` | Open what the log pane shows in your editor, to search or copy from it, see [Usage](Usage#logs-and-command-output) | `open_logs` |
| `x` | Open a shell in the selected service (bash if it has it, otherwise sh) | `shell` |
| `X` | Open your shell in the environment's folder, see [Shell integration](Shell-integration#shell-in-the-folder) | `folder_shell` |
| `ctrl+r` | Refresh and rescan folders | `refresh` |
| `?` | Search all keys, with the command each runs, see [below](#keys-window-and-action-menu) | `help` |
| `:` | Search for an action and run it, see [below](#keys-window-and-action-menu) | `commands` |
| `q` | Quit | `quit` |
| `Q` | Quit and leave your shell in the selected folder, see [Shell integration](Shell-integration#change-directory-on-quit) | `quit_to_folder` |

`u`, `d`, `r`, `R`, `p` and `l` act on the whole environment, or on the
selected service when the services pane is focused. For a service, `d` runs
`docker compose rm --stop --force SERVICE`, which removes what `down` would
for that service and leaves the rest running.

## Keys window and action menu

The bottom line only shows `?`, `:`, `/` and `q`, and each can be clicked. The rest are in two
search windows:

- `?` lists every key, including the fixed ones below.
- `:` lists only the actions you can run, most recently used first.

Type to search, by key (`R`), by name (`restart`) or by another word for it
(`rename` finds move, `favourite` finds pin). `↑` / `↓` (or `ctrl+n` /
`ctrl+p`) move, `enter` runs the selected action as if you had pressed its
key, and `esc` or the same key again closes the window.

Each row shows the command the action runs on the current selection, like
`docker compose up -d web` when the services pane is focused. The line at the
bottom shows it in full, with the compose file, or why the action cannot run
right now, like a shell for a service that is not running.

## Fixed keys

These keep their meaning and cannot be rebound: `ctrl+c` always quits, `esc`
cancels, closes or clears (a filter, a search, a running update all), `enter` confirms
input and `y` / `n` answer questions. While searching in the log pane `n` / `N`
jump to the older / newer search match instead of creating an environment, `g` / `G` to the top / bottom, and page up / down
scroll.

In the environments list, `enter` or `space` on a heading opens or closes
it, `←` closes the group of the selection (on a closed group, its root) and
`→` opens a closed heading. On a heading, `u` `d` `r` `R` `p` and `U` run on
every stack under it, see [Usage](Usage#groups).

## Mouse

Everything can be done with the mouse:

- The wheel scrolls the pane under the pointer, and a click selects an
  environment or service and focuses its pane.
- `? keys`, `: run`, `/ filter` and `q quit` in the bottom line can be
  clicked.
- In the keys window and the action menu, the wheel moves, a click selects
  an entry and a second click runs it. A click outside closes the window.
- A question shows `y yes` and `n no` buttons to click.
- A click outside the folder box of `n` and `m` cancels it.

Turn it off with `mouse: false` in the config.

## Custom keys

Rebind any action under `keys` in the config, using the names from the table
above. Give one key or a list; an empty list turns the action off:

```yaml
keys:
  recreate: F
  quit: [q, ctrl+d]
  refresh: []
```

Keys are written the way the terminal reports them: letters (`a`, `A`),
`ctrl+` combinations (`ctrl+r`), and names like `tab`, `shift+tab`, `up`,
`down`, `pgup` and `f5`.

A key used by two actions, an unknown action name or a fixed key is reported
when lazycompose starts.
