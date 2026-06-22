Change Log
==========

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/)
and this project adheres to [Semantic Versioning](http://semver.org/).

## 2026-06-22 - [0.2.0](https://github.com/TangoMan75/ide-url-handler/releases/tag/0.2.0)
### Added
- AGENTS.md with project conventions and commands for IDE URL Handler
- Windsurf URL handler (install/uninstall support)
- `_default()` fallback function in entrypoint.sh
- `_get_functions_names()` with private function filtering and input validation
- Shoe Light Kernel with duplicate function detection in entrypoint.sh

### Changed
- Refactored entrypoint.sh with Shoe Shell Microframework
- Renamed `echo_*` functions to `_echo_*` and `alert_*` to `_alert_*`
- Renamed `_get_functions` to `_get_functions_names` with positional parameters
- Renamed `_main` to `_kernel` with improved argument parsing
- Replaced internal variables with `__`-prefixed names to avoid collisions
- Updated entrypoint.sh version from 0.1.0 to 0.2.0
- Updated install.sh version from 1.0.0 to 0.2.0
- Updated README.md copyright year to 2026 and refreshed tagline
- Removed `@version` from pre-commit hook docblock
- Updated screenshot

## 2025-07-11 - [0.1.0](https://github.com/TangoMan75/shoe/releases/tag/0.1.0)
### Changed
- README.md Added call to action

## 2021-09-02
### Added
- Test various operating systems with Docker.
- VSCode URL Handler.

### Changed
- Combined all url handler files into one handy installation script.
- LICENSE
- README.md
- screenshot.png

### Removed
- phpstorm-url-handler
- sublime-url-handler

## 2021-07-02
### Added
- Sublime Text URL Handler
- Install / uninstall script
- Unit tests with bash_unit
- Lint with Shellcheck
- doc with screenshot
- CHANGELOG.md
- CODE_OF_CONDUCT.md
- CONTRIBUTING.md
- ISSUE_TEMPLATE/bug_report.md
- ISSUE_TEMPLATE/feature_request.md
- .githooks/
- Github: workflows/bash_unit.yml
- Github: workflows/shellcheck.yml
