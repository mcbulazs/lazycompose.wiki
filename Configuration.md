On first run lazycompose creates its config file with the defaults and a
comment for every option. It never overwrites an existing file; delete it to
get a fresh commented copy.

| System | Config file |
| --- | --- |
| Linux, macOS | `~/.config/lazycompose/config.yaml`, or `$XDG_CONFIG_HOME/lazycompose/config.yaml` |
| Windows | `%AppData%\lazycompose\config.yaml` |

`c` (or `:` and "config") opens it in your editor and shows its path. After
saving, lazycompose reads it again and tells you if something in it is wrong;
the changes apply from the next start. `lazycompose -help` also shows the path,
as the default of `-config`.

```yaml
roots:
  - /srv/stacks
  - ~/projects
max_depth: 0
editor: nvim
mouse: true
quick_access: true
update_check: 6h
theme: terminal
```

| Key | Default | Description |
| --- | --- | --- |
| `roots` | your home folder | Folders to scan for compose files. `~` is your home folder. A root like `ssh://server/srv/stacks` is on another machine, see [Remote roots](#remote-roots). |
| `max_depth` | `0` | How many folders deep to look under each root. `0` means no limit. |
| `editor` | `vim`, `""` on Windows | Editor for `e`, `E`, `c` and `o`, e.g. `nvim` or `code`, see [Editor](#editor). Set it to `""` to use `$VISUAL`, then `$EDITOR`, then nvim or vi (or notepad on Windows). |
| `mouse` | `true` | Scroll and click with the mouse. Hold shift to select text while it is on. |
| `confirm` | `true` | Ask before actions that stop or change containers: down, restart, force recreate, update all, removing old images, moving, and actions on a folder. `false` runs them right away. |
| `after_edit` | `ask` | After an edit is saved and checked: `ask` whether to apply it with `up -d`, `apply` it right away, or only `check` it (apply later with `u`). |
| `quick_access` | `true` | Show the 5 environments you use most at the top of the list, see [Usage](Usage#quick-access). Pinned environments show even when it is off. |
| `update_check` | `6h` | How often to look for newer images in the registries, like `6h` or `30m`. `0` turns it off. See [Usage](Usage#image-updates). |
| `version_check` | `true` | Once a day, look on GitHub for a newer lazycompose release and mention it in the header. `lazycompose -update` installs it. Development builds never look. |
| `new_compose_filename` | `docker-compose.yml` | The compose file name of new environments (`n`): `compose.yaml`, `compose.yml`, `docker-compose.yaml` or `docker-compose.yml`. Other names are refused, since the scan would not find them. |
| `new_env_template` | | A compose file that new environments (`n`) start from. Without it they get a starter with one service. |
| `new_env_create_dotenv` | `false` | Also create an empty `.env` in new environments. |
| `theme` | `terminal` | A built-in theme or one of your own, see [Themes](Themes). |
| `themes` | | Your own themes, see [Themes](Themes). |
| `colors` | | Change single colours of the active theme, see [Themes](Themes). |
| `keys` | | Rebind keys, see [Keys](Keys#custom-keys). |

## Full example

Every option in use. All of them are optional; leave out what you do not need.

```yaml
# Folders to scan for compose files.
roots:
  - /srv/stacks
  - ~/projects

# No depth limit.
max_depth: 0

# Editor for e and E.
editor: nvim

# Scroll and click with the mouse.
mouse: true

# Restart and down without asking first, and apply edits as soon as they
# are saved.
confirm: false
after_edit: apply

# Most used environments at the top of the list.
quick_access: true

# Look for newer images twice a day.
update_check: 12h

# New environments get a compose.yaml, start from this file and get an
# empty .env.
new_compose_filename: compose.yaml
new_env_template: ~/stacks/template.yml
new_env_create_dotenv: true

# Use one of the themes defined below.
theme: homelab

themes:
  homelab:
    base: onedark
    focus: "#ff9e64"
    select_bg: "#3b3052"
  plain:
    base: terminal
    border: "8"

# Applied on top of whichever theme is active.
colors:
  red: "#ff5555"

keys:
  recreate: F          # force recreate on F instead of R
  quit: [q, ctrl+d]    # two keys for quit
  folder_shell: T      # shell in folder on T instead of X
  refresh: []          # no refresh key
```

## Editor

The editor can include arguments, and any editor works:

```yaml
editor: code
```

lazycompose watches the file while you edit it, so every save is checked and
offered to apply, see [Editing](Usage#editing). A terminal editor like vim
ends the edit when you quit it. A graphical one like `code` returns at once
and keeps the file in its window, which can stay open: the file is watched
until you edit another one or quit lazycompose. `code --wait` works too; the
edit then ends when you close the tab.

## Scanning

Each folder below a root that has a compose file is one environment. Folders
inside an environment are not scanned, so app data folders are left alone.
Hidden folders, `node_modules`, `vendor`, `testdata` and the Go module cache
are always skipped.

A large root with no depth limit can take a moment to scan; lazycompose opens
right away and fills the list in when the scan is done.

## Remote roots

A root can be a folder on another machine, reached over ssh:

```yaml
roots:
  - "~"
  - ssh://bulazsserver/srv/stacks          # a Host from ~/.ssh/config
  - ssh://me@192.168.0.100:2222/mnt/data   # user, address and port
```

The stacks there show up in the list under `host:folder`, next to the local
ones, and work like them: `u` `d` `r` `R` `p` `s` `l` `U`, the services
table, live status, the compose view `v`, `o`, editing with `e` / `E`, the
shells `x` / `X`, and creating and moving with `n` / `m`. lazycompose runs
your own
`ssh`, so `~/.ssh/config`, your keys and ssh-agent are used as they are; the
other machine needs Docker with the compose plugin. With only remote roots,
Docker does not have to be installed here.

- **Logging in.** Next to other roots, a remote root starts closed and its
  host is not contacted until you open it in the list, see
  [Groups](Usage#groups). As the only root, it connects right at the start.
  lazycompose first tries without questions. If ssh needs to ask something,
  like your key's passphrase, a password, or whether to trust a host key it
  has not seen, lazycompose asks in a popup, the way lazygit does: ssh runs
  lazycompose as its `SSH_ASKPASS` program, which passes the question to the
  open screen over a socket only you can reach, and your answer goes
  straight back to ssh. A passphrase or password is typed hidden and never
  stored or logged. `esc` cancels the login. That login stays open for
  everything after it, so you are asked once per start.
  A key in ssh-agent needs no questions at all. A host key that changed is
  never accepted this way; ssh's error says what to do. On Windows, whose
  ssh cannot keep the login open, add the key to ssh-agent with `ssh-add`.
- **One connection.** All commands to a host share one ssh connection, kept
  for a minute after lazycompose exits, so status updates stay quick. Windows'
  ssh cannot share connections; it works there, just slower. lazycompose
  keeps to about 8 sessions on it at once; the server's `MaxSessions` in
  `sshd_config` (10 by default) must allow that, or lazycompose says the
  server refused a session.
- **Offline hosts.** A host that does not answer keeps its last known state
  and shows its error once at the bottom; the rest keeps working, and it is
  picked up again when it answers.
- **Editing.** `e` and `E` open a copy of the file in your own editor, in a
  folder on this machine only you can read. Each save is written back to the
  server, into the file that is there so its owner and permissions stay, and
  then checked and offered to apply as for a local file. If the file changed
  on the server since you opened it, the save is not written and lazycompose
  says where your version is. The copy is removed when the edit ends, or
  when lazycompose quits; copies left by a crash are removed at the next
  start. A `.env` made on the server this way is readable by its owner only.
- **Shells.** `x` opens a shell in the container and `X` your login shell in
  the stack's folder on the server, both over `ssh -t`; inside tmux, `X`
  opens a new window.
- **Creating and moving.** `n` and `m` work there too: type the folder as
  `ssh://host/path`, as in the root. The checks are the same as for a local
  folder, run on the server; a stack moves within its machine, not to
  another one.
- **Not on remote stacks:** `Q` quitting to the folder, since your shell
  cannot change into a folder on another machine; `X` opens a shell there
  instead. `P` cleans images on this machine only.

The folder is an absolute path on that machine. The scan uses `find` there,
with the same rules as for local roots.

## Flags

Flags override the config:

| Flag | Description |
| --- | --- |
| `-root DIR` | Folder to scan, or a remote root like `ssh://server/srv`. Repeat or comma separate for several. |
| `-max-depth N` | How many folders deep to look, `0` for no limit. |
| `-theme NAME` | Colour theme. |
| `-config FILE` | Use a different config file. |
| `-cd-file FILE` | Where `Q` writes the selected folder, see [Shell integration](Shell-integration). |
| `-version` | Print the version and exit. |
| `-update` | Update to the latest release and exit. Use `sudo` when the binary is in a folder only root can write, like `/usr/local/bin`. A binary from a package manager (in `/usr/bin`, Homebrew, nix, Scoop or winget) is left alone. |

## Default config file

This is the file lazycompose writes on first run. To get it again, for
example after an upgrade added new options, delete your config and start
lazycompose once.

```yaml
# lazycompose config
#
# This file was created on first run. Delete it to get the defaults back.
# Command line flags (-root, -max-depth, -theme) override these values.

# Folders to scan for compose files. Every folder below a root that has a
# compose.yaml, compose.yml, docker-compose.yaml or docker-compose.yml is
# shown as one environment. "~" is your home folder; keep it in quotes.
roots:
  - "~"
#  - /srv/stacks
#  - ssh://user@server/srv/stacks   # over ssh, see the wiki on remote roots

# How many folders deep to look under each root. 0 means no limit.
# Hidden folders, node_modules, vendor, testdata and the Go module cache are
# always skipped, and folders inside an environment are not scanned.
max_depth: 0

# Editor for the e key. It can include arguments. Graphical editors like
# "code" can stay open: every save is checked and offered to apply.
# Set it to "" to use $VISUAL, then $EDITOR, then nvim or vi (or notepad on
# Windows, where it is "" to begin with).
editor: vim

# Scroll and click with the mouse. While it is on, hold shift to select
# text in most terminals.
mouse: true

# Ask before actions that stop or change containers: down, restart, force
# recreate, update all, removing old images, moving, and actions on a
# folder. false runs them right away.
confirm: true

# After an edit is saved and checked: ask whether to apply it with up -d
# (ask), apply it right away (apply), or only check it (check).
after_edit: ask

# Show up to 5 environments you use most, by how often and how recently, at
# the top of the list. Running an action on an environment counts as a use.
# Environments pinned with f always show first, with a star, even when this
# is off. Uses and pins are kept in ~/.local/state/lazycompose/history.json.
quick_access: true

# How often to ask the image registries whether a newer image exists for a
# service, like 6h or 30m. Services with an update get a ↑ marker, which
# turns into ↻ once the image is pulled and only a recreate is left. Only
# the image digest is fetched, which does not count against Docker Hub's
# pull limit. Private registries are skipped. Set it to 0 to turn it off.
update_check: 6h

# Once a day, look on GitHub for a newer lazycompose release and mention it
# in the header. lazycompose -update installs it.
version_check: true

# The compose file name of new environments (the n key): compose.yaml,
# compose.yml, docker-compose.yaml or docker-compose.yml.
new_compose_filename: docker-compose.yml

# New environments get their compose file from this file. Left out, they get
# a starter with one service. "~" works here too.
# new_env_template: ~/stacks/template.yml

# Also create an empty .env file in new environments.
new_env_create_dotenv: false

# Colour theme. Built in: terminal, onedark, tokyonight, catppuccin, gruvbox
# and nord. "terminal" uses your terminal's own colours; the others use fixed
# colours. The terminal background is never changed.
# You can also use the name of one of your own themes from below.
theme: terminal

# Your own themes. Each one starts from a built-in theme given by "base"
# (terminal if left out) and changes the colours you list. Colours are hex
# values like "#ff9e64" or terminal colour numbers from 0 to 255; quote them.
#
# Colour keys:
#   border      borders of panes that are not focused
#   focus       border and title of the focused pane, keys in the footer
#   text        normal text
#   dim         secondary text and group names
#   green       running services
#   yellow      partly running environments and questions
#   red         errors
#   select_bg   background of the selected row
#   select_fg   text of the selected row
#
# themes:
#   sunset:
#     base: onedark
#     focus: "#ff9e64"
#     select_bg: "#3b3052"

# Change single colours of whichever theme is active, using the same keys.
# colors:
#   focus: "#7aa2f7"

# Key bindings. Give an action one key or a list of keys, or [] to turn it
# off. ctrl+c, esc and enter cannot be rebound. Actions and their defaults:
#
#   move_up: [k, up]          move_down: [j, down]
#   next_pane: tab            prev_pane: shift+tab
#   focus_environments: "1"   focus_services: "2"     focus_logs: "3"
#   filter: /                 problems: "!"
#   edit: e                   edit_env: E             edit_config: c
#   new_env: n                move_env: m             pin: f
#   up: u                    down: d                 stop_start: s
#   restart: r                recreate: R             open_logs: o
#   pull: p                   update_all: U           clean_images: P
#   logs: l                   shell: x                folder_shell: X
#   zoom: z                   compose_view: v         refresh: ctrl+r
#   help: "?"                 commands: ":"
#   quit: q                   quit_to_folder: Q
#
# keys:
#   recreate: F
#   quit: [q, ctrl+d]
```
