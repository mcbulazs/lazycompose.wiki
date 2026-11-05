A terminal UI for managing Docker Compose stacks on a server. It scans your
app folders for compose files, shows what is running, and lets you start, stop,
restart, pull, edit and tail logs without leaving the terminal.

![lazycompose showing environments, services and live logs](https://github.com/mcbulazs/lazycompose/raw/main/docs/screenshot.png)

## Getting started

Install the latest release (Linux amd64; use `arm64` for ARM boards):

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
Releases before v0.3.1 do not have `-update` yet; install those with the
commands above.

Point it at the folder that holds your stacks:

```sh
lazycompose -root /srv/stacks
```

The first run creates `~/.config/lazycompose/config.yaml` with a comment for
every option. Set `roots` there to make the folder permanent. Press `?` inside
lazycompose to search all keys, or `:` to find an action by name and run it.

## Pages

- [Usage](Usage): environments, problems, services, logs, editing, update all
- [Configuration](Configuration): the config file and flags
- [Keys](Keys): every key, and how to change them
- [Themes](Themes): built-in and custom themes
- [Shell integration](Shell-integration): change directory on quit, tmux
- [Development](Development): building, tests, releasing
