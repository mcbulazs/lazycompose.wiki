## Environments

Every folder with a `compose.yaml` (or `compose.yml`, `docker-compose.yaml`,
`docker-compose.yml`) under one of the configured roots is an environment:

```
/srv/stacks
├── media/jellyfin/compose.yaml
├── monitoring/grafana/compose.yaml
├── monitoring/prometheus/compose.yaml
└── nextcloud/compose.yaml
```

Environments are grouped by their parent folder. The status dot shows
`●` all services running, `◐` some running, `○` down, followed by the number of
running services out of the total.

## Quick access

The top of the list shows up to 5 environments you use most, ranked by how
often and how recently you used them. Running an action on an environment
(up, down, restart, pull, logs, edit, shell and so on) counts as a use; just
moving the cursor over it does not. lazycompose starts on the first one.

Press `f` to pin the selected environment. Pinned environments come first,
with a `★`, in the order you pinned them, and the most used ones fill the
rest of the 5 places. Pins never drop out with age; `f` again unpins. If you
pin 5 or more, all of them show and none come from use. Pins follow an
environment when you move or rename it with `m`.

The section is worked out when lazycompose starts, after a rescan and when
you pin or unpin, so it does not move while you use it. It is hidden while
filtering. Turn the ranking by use off with `quick_access: false`; the
section is then called "pinned" and shows only your pins. Uses and pins are
kept in `~/.local/state/lazycompose/history.json` (or `$XDG_STATE_HOME`;
`%LocalAppData%` on Windows).

lazycompose runs on the host, not in a container, since it calls
`docker compose` and opens your editor. The user running it needs access to
Docker (the `docker` group, or root).

## Problems

Environments with a problem are shown in red, and the header counts them. A
problem is a container that is unhealthy, restarting in a loop, or exited with
an error. Exit codes 137 and 143 are left by a normal stop, so a stack you
stopped yourself does not count. Press `!` to show only environments with
problems.

## Services

The services table shows each container's state, health, CPU and memory use,
ports, image and uptime. Services that are defined but have no container are
listed as `not created`. CPU and memory are sampled every few seconds for the
selected environment only. On a narrow terminal the less important columns
are hidden.

Most actions work on the whole environment, or on the selected service when
the services pane is focused: `u` up, `r` restart, `R` force recreate, `p`
pull and `l` logs.

## Zoom

`z` makes the focused pane full screen, for long logs or many services on a
small terminal. Switching panes with `tab` or `1` `2` `3` shows the other pane
zoomed; `z` or `esc` goes back.

## Compose file

The log pane has two tabs, `Logs` and `Compose`. `v` (or a click on a tab)
switches between them, and the choice stays while you move around: in
Compose mode every environment you select shows its compose file, with line
numbers and colours. With the services pane focused it opens at the selected
service. A `compose.override.yaml` next to it is shown below the file.

The file is shown as written, so `${VARIABLES}` stay as they are and no
values from `.env` end up on screen. It is read again after you edit it with
`e` and on `ctrl+r`. Scrolling, `/` search and `z` zoom work like in the
logs, and `l` goes back to the logs. lazycompose remembers the tab for the
next start, and command output still takes over the pane while it runs.

## Logs and command output

The log pane follows the selected environment, or the selected service while
the services pane is focused. Logs are fetched once the selection rests for a
moment, so scrolling through the list stays quick.

While a command like `up -d` or `pull` runs, the pane shows its output live
instead, and keeps it after the command finishes until you press a key.
Switching panes and scrolling the log pane do not count, so you can read the
output first.

In the log pane, `/` searches. `n` and `N` jump to the older and newer match,
`esc` clears the search, and `g` / `G` jump to the top / bottom.

## Editing

`e` opens the compose file and `E` the `.env` file next to it in your editor
(see `editor` in the [configuration](Configuration)). When you close the
editor and the file changed, lazycompose runs `docker compose config -q`. If
the file is valid it asks whether to apply the changes with `up -d`: `y`, or
the `up` key (`u`), applies them, `n` leaves them for later. If not, the error
is shown in the log pane.

## Creating and moving environments

`n` asks for a folder, starting at the parent folder of the selected
environment. Enter creates the folder, missing parents included, with a
compose file, and opens it in your editor. The file is called
`docker-compose.yml` unless `new_compose_filename` says otherwise, for
example `compose.yaml`. The new environment is
selected but not started; after editing, lazycompose offers to start it like
any other edit. The compose file comes from `new_env_template` if set, or a
starter with one service. Set `new_env_create_dotenv: true` to also get an
empty `.env` (only readable by you).

`m` asks for a new folder for the selected environment, starting at its
current one. Change the last part to rename it, or more to move it. If the
environment has containers, lazycompose stops them with `docker compose down`
first and asks before doing so; start it again with `u` afterwards. It also
warns when:

- the folder name changes, since the compose project name comes from it and
  named volumes and networks do not carry over (set `name:` in the compose
  file to keep them)
- the compose file has paths starting with `../`, which point somewhere else
  after a move

Both refuse a folder that already exists, one outside the scanned roots
(also through a symlink), one inside another environment, one in a folder the
scan skips (hidden folders, `node_modules` and so on) and one deeper than
`max_depth`, since lazycompose would not find it again. The error shows in the
box; `esc` cancels.

## Update all

`U` updates every environment that has at least one running service: `pull`,
then `up -d`, one environment at a time. Each gets one line in the log pane:
`updated` (containers were recreated), `up to date` or `failed` with Docker's
error. `esc` stops after the current environment. Environments that are down
are skipped, since `up -d` would start them.

## Old images

A pull leaves the previous version of an image behind, untagged, and over
time they fill the disk. `P` lists the untagged images that no container uses,
running or stopped, with the image each was an older version of, its size
and age. After asking, it removes exactly those with `docker image rm`. An
image that a container started using in the meantime is refused by docker
and kept.

The size is an upper bound, since images can share layers; docker prints
what it removed. After update all, the status line says how many old images
there are.

## Image updates

A service gets a `↑` when the registry has a newer image for its tag than the
one its container runs. Its environment gets one in the list too, and the
header counts them. lazycompose asks the registries 5 seconds after starting
and then every `update_check` (6 hours by default).

Only the image digest is fetched, with a HEAD request, which does not count
against Docker Hub's pull limit. Images from private registries and images
you built yourself are skipped. After a pull the marker stays until the
container is recreated with `u`, since it still runs the old image; `U`
does both.

Set `update_check: 0` to turn it off.

## Status updates

The status updates as soon as Docker reports a change (from `docker events`),
with a check every 15 seconds that keeps uptimes current. If events are not
available it checks every 3 seconds instead.
