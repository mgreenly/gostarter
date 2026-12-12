# __NAME__

__SUMMARY__

## Installing it

```sh
curl -fsSL https://raw.githubusercontent.com/__OWNER__/__NAME__/main/install.sh | sh
```

This installs the newest stable release (Linux and macOS, amd64 and arm64) to `~/.local/bin`. Set `INSTALL_VERSION=vX.Y.Z` to pin a version, or `BINDIR` to change the destination.

## Using it

```sh
__NAME__ --help
```

## Building it

`make build` builds `bin/__NAME__` from the checkout. `AGENTS.md` says how the program is developed and released.

## Licence

MIT. See `LICENSE`.
