# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.5.3] - 2026-12-18

### Security

- Use Go 1.27.5 to fix GO-2026-7038 in `encoding/json`, GO-2026-7049 and GO-2026-7051 in `net/http`, and GO-2026-7052 in `net/http/internal/http2`.

## [1.5.2] - 2026-11-17

- Handle unavailable Docker and VM services and distinguish them from empty inventories. Validate reads against the Unraid API 4.37.12 schema.

## [1.5.1] - 2026-10-24

### Added

- Validate operations against the Unraid API 4.37.7 schema. The 4.37.6 and 4.37.7 schemas are identical to 4.37.5.

### Security

- Use Go 1.27.3 to fix GO-2026-6809 in `crypto/x509`.

## [1.5.0] - 2026-10-10

### Added

- Add GraphQL subscriptions over WebSocket: `--watch` for CPU, memory, temperature, and network metrics, `metrics cpu-telemetry`, `docker stats`, `log show --follow`, and `notification watch`.
- Add VM start, stop, pause, resume, force-stop, reboot, and reset, and show VM IDs in `vm list`.
- Add parity check start, pause, resume, and cancel.
- Add notification archive, unarchive, delete, delete-archived, create, and recalculate, and show notification IDs.
- Add `docker check-updates` and multi-container `docker update`.
- Add `system services`, `server`, `interfaces`, `plugins`, `time`, `timezones`, and `set-time`.
- Add `ups config`, `ups set`, and `flash backup`.
- Require `--yes` for notification deletion, UPS changes, and time changes.
- Validate operations against the Unraid API 4.37.5 schema.
- Gate cognitive and cyclomatic complexity with cccc in `make check` and CI.

## [1.4.0] - 2026-10-10

- Add mutation-safe dry runs, configurable request timeouts, and redacted HTTP traces.
- Add JSON version output and plain table output.
- Preserve exact JSON numbers in settings updates and limit responses to 64 MiB.
- Replace unit and fixture-server suites with live read-only executable checks.
- Keep credential-free CI limited to builds, lint, and static checks.
- Keep static validation against released GraphQL schemas.

- Use Go 1.27.2 for security fixes and align pre-commit tooling.

## [1.3.1] - 2026-10-06

### Fixed

- Replace config files through private temporary files and reject symlink or nonregular destinations.
- Report config read failures other than a missing file.
- Report module versions for `go install` builds when no linker version exists.

### Changed

- Use Go 1.27.1 and pin release tools.
- Gate publication on native platform tests, CLI fixture flows, race checks, lint, and security scans.

## [1.3.0] - 2026-09-20

### Added

- API health reports with raw UPS alarms, array devices, parity history, container status, and unread alert counts.
- UPS status, physical disk inventory, parity status/history, and CPU, memory, and temperature metrics.
- Deduplicated notification alerts and complete pagination for unread and archived notifications.
- Offline validation of every GraphQL operation against the released API 4.37.3 and 4.37.4 schemas.

### Fixed

- Replace the invalid notification `ALL` enum with separate unread and archive requests.
- Include parity, cache, and boot devices in array status.
- Correct decimal capacity conversion and binary unit labels; identify share capacity as storage capacity, not folder usage.
- Report exact Unraid, API, and kernel versions.
- Explain when VM Manager is unavailable without hiding other API errors.
- Parse GraphQL fields in API mocks instead of matching query substrings.
- Correct the Go installation path and document the implemented exit codes.

### Changed

- Retire direct disk removal. The command now directs users to the Unraid WebGUI without a server request.
- Health reports exit with status 1 for alerts, warnings, or incomplete data. JSON still contains the available results.
- Ignore the upstream hard-coded UPS battery health value. Preserve raw UPS status and explain diagnostic limits.

## [1.2.0] - 2026-08-19

### Added

- Network interface metrics from Unraid API 4.35 and later.
- Docker container restart support from Unraid API 4.36 and later.

### Changed

- Documented API version checks and the Unraid Connect plugin update path.

## [1.1.0] - 2026-05-29

### Added

- **API key management** (`unraidctl apikey`)
  - List, create, update, and delete API keys
  - Add/remove roles and inspect available roles/permissions
- **Array operations** (`unraidctl array`)
  - Start and stop the array
  - Add/remove disks, mount/unmount disks, and clear disk statistics
- **Docker operations** (`unraidctl docker`)
  - Inspect rich container metadata
  - Read container logs
  - Start, stop, pause, unpause, update, update all, remove, and configure autostart
- **Log access** (`unraidctl log`)
  - List and read Unraid API log files
- **Settings and SSO/OIDC** (`unraidctl settings`, `unraidctl sso`)
  - Inspect/update API settings
  - List OIDC providers, public login providers, OIDC configuration, and validate OIDC session tokens

### Changed

- Expanded Docker list responses with newer Unraid API metadata fields.
- Updated CI/release GitHub Actions dependencies.
- Dropped the invalid Go 1.21 CI job because the module requires Go 1.22+.
- Release builds now inject version, commit, and build date into `unraidctl version`.

## [1.0.0] - 2025-01-25

### Added

- Initial release of unraidctl CLI
- **System Information** (`unraidctl info`)
  - Display hostname, OS version, platform, uptime
  - CPU information (manufacturer, brand, cores, speed)
  - JSON output support
- **Array Management** (`unraidctl array`)
  - View array status and state
  - Display capacity (total, used, free)
  - List all disks with device, type, size, status, and temperature
- **Docker Containers** (`unraidctl docker`)
  - List all containers with state, status, image, and autostart setting
- **Shares** (`unraidctl share`)
  - List user shares with used/free space and comments
- **Notifications** (`unraidctl notification`)
  - List unread notifications with importance and timestamp
  - Option to show all notifications (`--all`)
- **Virtual Machines** (`unraidctl vm`)
  - List VMs with name and state (when VM manager is enabled)
- **Configuration**
  - Config file support (`~/.config/unraidctl/config.yaml`)
  - Environment variable support (`UNRAID_SERVER`, `UNRAID_API_KEY`)
  - Command-line flags (`--server`, `--api-key`)
  - Interactive configuration wizard (`unraidctl configure`)
- **Output Formats**
  - Human-readable table output (default)
  - JSON output (`--json`) for scripting
  - Quiet mode (`--quiet`)
  - Color output with `--no-color` and `NO_COLOR` support

### Technical

- GraphQL client for Unraid API communication
- Tested against Unraid 7.2
- Cross-platform support (macOS, Linux, Windows)

[1.3.0]: https://github.com/jwmoss/unraidctl/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/jwmoss/unraidctl/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/jwmoss/unraidctl/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/jwmoss/unraidctl/releases/tag/v1.0.0
