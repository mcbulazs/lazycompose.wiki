A terminal UI for managing Docker Compose stacks on a server. It scans your
app folders for compose files, shows what is running, and lets you start, stop,
restart, pull, edit and tail logs without leaving the terminal.

![lazycompose: moving through stacks with live logs, taking one down and up, editing and applying its compose file, zooming it, the command palette and the keys search](https://github.com/mcbulazs/lazycompose/raw/main/docs/demo.gif)

## Getting started

lazycompose runs on Linux, macOS and Windows, on x86_64 and ARM64. On Linux
and macOS, install the latest release with:

```sh
curl -fsSL https://raw.githubusercontent.com/mcbulazs/lazycompose/main/install.sh | sh
```

The script picks the archive for your machine, checks it against the
release's `checksums.txt` and installs `lazycompose` into `/usr/local/bin`,
with `sudo` if needed. Options go after `sh -s --`:

| Option | What it does |
| --- | --- |
| `-b DIR` | Install into `DIR`, like `~/.local/bin` |
| `-v VERSION` | Install a given release, like `v0.4.0` |

It works with curl or wget, and with busybox (Alpine).

Or with Homebrew, on macOS or Linux (update it with `brew upgrade lazycompose`):

```sh
brew install mcbulazs/tap/lazycompose
```

On Windows, download
`lazycompose_windows_amd64.zip` (or `arm64`) from the
[latest release](https://github.com/mcbulazs/lazycompose/releases/latest) and
put `lazycompose.exe` in a folder in your `PATH`. Without the script on Linux
(use `darwin` instead of `linux` on macOS):

```sh
curl -fsSL https://github.com/mcbulazs/lazycompose/releases/latest/download/lazycompose_linux_amd64.tar.gz | tar -xz lazycompose
sudo install -m 755 lazycompose /usr/local/bin/lazycompose
```

To update it later:

```sh
sudo lazycompose -update
```

It downloads the latest release, checks it against the release's
`checksums.txt` and replaces the binary; a failed download leaves the old one
in place. lazycompose mentions a new release in its header, once a day.
Releases before v0.4.0 do not have `-update` yet; install those with the
commands above.

A binary in `/usr/bin` (or `/bin`, the nix store, Homebrew, Scoop or winget)
was installed by a package manager, so `-update` refuses to replace it and the
header says to update it with the package manager instead.

lazycompose needs Docker with the compose plugin (`docker compose`). At
start it checks that `docker` is in `PATH`, that `docker compose` works and
that it can reach the Docker daemon, and if one of them fails it says what to
do instead of opening:

| Message | What to do |
| --- | --- |
| docker was not found in PATH | [Install Docker](https://docs.docker.com/engine/install/) |
| docker compose is not installed | Install the [compose plugin](https://docs.docker.com/compose/install/) (`docker-compose-plugin`) |
| no permission to use the Docker daemon | Add yourself to the `docker` group (`sudo usermod -aG docker $USER`, then log in again), or run it with `sudo` |
| cannot reach the Docker daemon | Start it (`sudo systemctl start docker`, or open Docker Desktop), or check `DOCKER_HOST` |

Point it at the folder that holds your stacks:

```sh
lazycompose -root /srv/stacks
```

The first run creates `~/.config/lazycompose/config.yaml` (`%AppData%` on
Windows, see [Configuration](Configuration)) with a comment for every option.
Set `roots` there to make the folder permanent; `c` opens it from inside
lazycompose. Press `?` inside
lazycompose to search all keys, or `:` to find an action by name and run it.

## Pages

- [Usage](Usage): environments, problems, services, logs, editing, update all
- [Configuration](Configuration): the config file and flags
- [Keys](Keys): every key, and how to change them
- [Themes](Themes): built-in and custom themes
- [Shell integration](Shell-integration): change directory on quit, tmux
- [Development](Development): building, tests, releasing
