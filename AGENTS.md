# IDE URL Handler

Installs Linux desktop URL handlers so browsers can open files at specific line numbers in IDEs
via URLs like `phpstorm://open?url=file:///path&line=42`.

## Key files

- `install.sh` — system installer (writes scripts to `/usr/bin/` and `.desktop` files to
  `/usr/share/applications/`). Run with `sudo`.
- `entrypoint.sh` — dev/CI entrypoint: lint, test, Docker runners.

## Commands

### Install / uninstall (requires root)

```sh
sudo sh install.sh install          # auto-detect installed IDEs and install handlers
sudo sh install.sh uninstall        # remove all handlers
sudo sh install.sh install_code     # install single IDE (atom, code, nano, phpstorm,
                                    #   pycharm, pycharm_community, subl, vim, webstorm, windsurf)
sh install.sh help                  # print help
```

### Dev / CI

```sh
./entrypoint.sh lint                # shellcheck on all .sh files
./entrypoint.sh bash_unit tests     # download bash_unit then run tests
./entrypoint.sh tests               # run tests (bash_unit must already exist in tests/)
```

### Docker test runners

```sh
./entrypoint.sh alpine              # run tests in Alpine container
./entrypoint.sh busybox             # run tests in Busybox container
./entrypoint.sh ubuntu              # run tests in Ubuntu container
./entrypoint.sh macos               # run tests in macOS container
```

## Testing

- Framework: [bash_unit](https://github.com/pgrange/bash_unit) (TAP output via `-f tap`)
- Tests in `tests/test_*.sh` — currently basic status-code checks
- Pre-commit hook (`.githooks/pre-commit`) runs `lint && tests`

## Conventions

- POSIX `sh` (not bash) via `#!/bin/sh` + `set -e`
- Docblock-based CLI framework (commands are functions with `##` comments)
- TangoMan color helper functions available in both scripts
- CI: lint must pass before tests. GitHub Actions: `shellcheck.yml`, `bash_unit.yml`

## Dependencies

Runtime: `cat`, `awk`, `sed`. CI: `shellcheck`, `docker` (optional), `curl`/`wget` (for
bash_unit download).
