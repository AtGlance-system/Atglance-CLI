# Changelog

## 2.2.0 (2026-11-10)

**New: application and system services.** `status` and `watch` show your applications and the system's own
services in separate sections. `--type application` or `--type system` shows one only, also for `export`. The
type is sent to the console with every backup (console 2.3 and later can filter backups by type).
`cups`, `cups-browsed` and `triggerhappy` count as system services.

- `export` and `status -o json` have the type in each service's `category` field.
- A new address of the same console (another port, HTTP to HTTPS) keeps the host's system on `login`
  (2.0.0 moved the system aside and asked to register again).

Upgrade: scripts that read the 2.1 `TYPE` column should use `-o json` (field `category`) or `--type`.
Packages: [packages/2.2.0](packages/2.2.0).

## 2.1.0

Added the service type: a `TYPE` column (system or application) in one table. 2.2.0 replaced it with separate
sections and `--type`. Only the ARM Debian packages (arm64, armhf) are published:
[packages/2.1.0](packages/2.1.0).

## 2.0.0

Rewrite in Go. One static binary with no dependencies, for any Linux with systemd. Replaces the 1.x Python
CLI and installs over it. Packages: [packages/2.0.0](packages/2.0.0).

**New**

- Clearer health: separate Failed, Stopped, Done and Starting states. Exit code 3 when a service failed or is
  restarting, for monitoring.
- Console commands: `login`, `logout`, `whoami`, and `check` for console, token, clock, registration and key
  expiry.
- System commands: `system register`, `status`, `deregister`, `reactivate`, `rotate-key`, admin `--force` and
  service accounts.
- Config backup and restore: `config backup`, `list`, `pull`, `diff`, `restore` with a backup, a restart check,
  rollback and an SSH lock-out guard.
- Offline queue and sync: backups made while the console is unreachable upload later with `sync`. Unchanged
  files are skipped.
- Daily schedule: `schedule enable` runs a daily check and sync from cron with a service account key.
- Security log: `security events` and `security lockouts` for organisation admins.
- Automatic 1.x import: the first console command imports 1.x settings and keeps the system id and key.

**Fixed (from 1.2)**

| In 1.2 | In 2.x |
|---|---|
| Service list showed "●" rows instead of names; failed services had no name | missing units hidden; failed services named |
| `--app ssh` said "not found" (needed `ssh.service`) | `service ssh` works |
| "Latest backup file" was always empty | one backup location, shown correctly |
| Uptimes like "144 days" after a clock change on boot | uptime measured from boot, unaffected by clock changes |
| Services that restarted long ago stayed "Restarting" | only recent restarts count |
| Logs read for every service, even to show one | read only for the service asked for, with a size limit |
| Each port listed twice (IPv4 and IPv6) | listed once |
| Regenerating the system key did not update the console | `system rotate-key` updates the console |

**Security (from 1.2)**

| In 1.2 | In 2.x |
|---|---|
| API token stored in a file other users could read | root-only files; looser files are refused |
| Predictable temporary file in `/tmp` written as root | safe temporary files |
| System key printed on screen during backups | keys and tokens are never printed |
| System key sent in the URL, so it appeared in server logs | sent in a request header (API v1) |
| Token check printed email, date of birth and tracebacks | short summary; optional `-v` output without secrets |
| Followed redirects with credentials attached | redirects are refused |
| Console messages printed as received | secrets hidden and control characters removed |

Breaking changes from 1.x: [docs/UPGRADE-AND-DOWNGRADE.md](docs/UPGRADE-AND-DOWNGRADE.md#coming-from-1x).

## 1.2 (legacy)

The Python CLI. One `.deb` for Debian and Ubuntu (`Architecture: all`), needs Python 3.8+ and systemd.
Service discovery, health classification, port mapping, log signal analysis, a single-screen overview, service
drill-down, watch mode and JSON export, with the 1.x flags (`--show-my-services`, `--app`, `--configure`,
`--system-register`, `--config-save`). Packages: [packages/1.2](packages/1.2).
