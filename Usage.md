## Environments

Every folder with a `compose.yaml` (or `compose.yml`, `docker-compose.yaml`,
`docker-compose.yml`) under one of the configured roots is an environment.
Roots can also be on other machines, over ssh: see
[Remote roots](Configuration#remote-roots).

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

## Groups

Folders are shown as a tree: a subfolder like `infra/monitoring/` is a
heading inside `infra/`, after the stacks of `infra/` itself. With more than
one root, each root is a heading too, in the order of `roots` in the config,
with its folders under it. Root and folder headings can be closed, and a
closed one hides everything below it:

- `j` / `k` stop on headings as on environments. `enter` or `space` on a
  heading opens or closes it; so does a click.
- `←` closes: on an environment its group, on a heading that heading, and on
  a closed group the root it is in. `→` opens a closed heading.
- A closed heading shows the running and total services of what is in it,
  red when something there has a problem, `↑` when an image update is
  waiting and `↻` when one is pulled but not running yet.
- On a heading, `u` `d` `r` `R` `p` run on every stack under it, one after
  the other, after asking: `u` and `p` on all of them, `d`, `r` and `R` on
  those that have containers. `U` updates the running ones under it, like
  update all. The log pane shows each result, and `esc` stops after the
  current stack.

The filter `/` and problems only `!` look into closed groups too.
lazycompose remembers which headings you closed.

A [remote root](Configuration#remote-roots) starts closed, and its host is
not contacted until you open it: then lazycompose connects, asks for your
key's passphrase in a popup if ssh needs it, and scans it. Until then its
environments in quick access show dim; `enter` on one connects too.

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
the services pane is focused: `u` up, `d` down (stop and remove its
containers), `r` restart, `R` force recreate, `p` pull and `l` logs.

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

`o` opens what the log pane shows in your [editor](Configuration), as plain
text without colours, so you can search it there or select and copy lines;
the mouse in lazycompose selects panes and rows, not text. You get the same
lines as the pane: the last 200 when the logs were fetched, plus every line
since. The text goes to a temporary file only you can read. It is removed
when the editor exits, or, for a graphical editor whose window keeps it
open, when lazycompose quits.

## Editing

`e` opens the compose file and `E` the `.env` file next to it in your editor
(see `editor` in the [configuration](Configuration#editor)). Every time you
save, lazycompose runs `docker compose config -q`. If the file is valid it
asks whether to apply the changes with `up -d`: `y`, or the `up` key (`u`),
applies them, `n` leaves them for later. If not, the error is shown in the
log pane. With `after_edit: apply` in the [config](Configuration) a valid
edit is applied right away, and with `after_edit: check` it is only checked.

Questions like this one, and those before down, restart and the other
actions that stop or change containers, show in a box in the middle of the
screen. Yes is the default, as in a shell's `[Y/n]`: `enter`, `y` or a
click on yes answers, `n`, `esc` or a click on no cancels. `confirm: false` in the config runs those actions
without asking.

A graphical editor like VS Code can stay open: keep editing and saving, and
each save is checked again. The file is watched until you edit another one
or quit lazycompose. With a terminal editor like vim, the file is checked
when you quit the editor.

On a [remote root](Configuration#remote-roots) the same works through a
copy of the file that is written back to the server on each save.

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

On a [remote root](Configuration#remote-roots) the folder is written like
the root, `ssh://host/path`, and the prompt starts with it. The same checks
run on the server, and a stack moves within its machine only.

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
you built yourself are skipped. After a pull the `↑` turns into `↻`: the new
image is there, but the container still runs the old one until it is
recreated with `u`. `U` does both. The header counts these as "to
recreate".

Set `update_check: 0` to turn it off.

## Status updates

The status updates as soon as Docker reports a change (from `docker events`),
with a check every 15 seconds that keeps uptimes current. If events are not
available it checks every 3 seconds instead.
