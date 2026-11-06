## Build

Requires Go 1.27 or newer.

```sh
go install github.com/mcbulazs/lazycompose/cmd/lazycompose@latest
```

Or from a clone:

```sh
CGO_ENABLED=0 go build -trimpath -ldflags="-s -w" -o bin/lazycompose ./cmd/lazycompose
```

With `CGO_ENABLED=0` the result is a static binary you can copy to another
machine:

```sh
sudo install -m 755 bin/lazycompose /usr/local/bin/lazycompose
```

To stamp a version into the binary, add `-X main.version=v0.1.0` to
`-ldflags`. Check it with `lazycompose -version`.

## Tests

```sh
go test ./...
```

CI runs them on Linux, macOS and Windows. The tests need neither Docker nor a terminal: `docker compose` output is read
from fixtures in `internal/compose/testdata`, and the UI is driven by sending
key presses and Docker results to the model.

## Layout

| Package | What it does |
| --- | --- |
| `cmd/lazycompose` | Flags, config file, starting the UI |
| `internal/discover` | Finding environments under the roots |
| `internal/compose` | Running `docker compose` and parsing its JSON |
| `internal/history` | Uses, pins and the log pane tab, for quick access |
| `internal/registry` | Asking registries for image digests, for update markers |
| `internal/stackfs` | Creating, moving and checking environment folders |
| `internal/selfupdate` | Finding and installing a new lazycompose release |
| `internal/ui` | The Bubble Tea models, keys and themes |

## README screenshot and demo

`docs/screenshot/make.sh` makes `docs/screenshot.png`, `make.sh gif` makes
`docs/demo.gif` (the demo at the top of the README) and `make.sh all` both.
It starts the demo stacks in `docs/screenshot/testdata` (alpine containers
named like real apps, in projects called `shot-*`) and runs lazycompose
against them in a container with the hostname `homeserver`.

The screenshot is rendered with headless Chromium and needs docker, tmux, go,
python3, chromium and ImageMagick. The GIF is recorded by
[vhs](https://github.com/charmbracelet/vhs) in its Docker image, from the
keys in `docs/screenshot/demo.tape`, and needs only docker and go. Both clean
up after themselves. Run it whenever the main screen changes.

## Releasing

Push a tag starting with `v` and GitHub Actions builds the binaries for
Linux, macOS and Windows (amd64 and arm64 each) and publishes a release with
checksums:

```sh
git tag v0.1.0
git push origin v0.1.0
```

`lazycompose -update` depends on this layout: tags like `v1.2.3` (other tags
are not offered as updates), archives called
`lazycompose_<os>_<arch>.tar.gz` with the `lazycompose` binary inside (a
`.zip` with `lazycompose.exe` on Windows), and a
`checksums.txt` next to them. Keep those names when changing the workflow;
`install.sh` uses them too.
