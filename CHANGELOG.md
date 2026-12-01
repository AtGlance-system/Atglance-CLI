# Changelog

## 3.1.0 (2026-11-30)

The first 3.x release in this repository. It includes everything from 3.0.0 (below): the **agent** for the
console's Agent Monitoring and builds for **Windows** and **macOS**. The agent works with **Management Console
3.0.0** (images `atglance/ce-atglance-*:3.0.0`). Everything else works with your current console as in 2.2.
Packages: [packages/3.1.0](packages/3.1.0) ([linux](packages/3.1.0/linux), [windows](packages/3.1.0/windows),
[mac](packages/3.1.0/mac)).

**Security rebuild (2026-12-01)**

The 3.1.0 packages were rebuilt on 2026-12-01 with the same version number. They are now built with Go 1.26.11
(Go 1.23 is end of life and no longer gets security fixes), with `golang.org/x/sys` 0.50 and `golang.org/x/term`
0.48; `govulncheck` reports no known vulnerabilities. Nothing else changed for users: same commands, settings and
behaviour. All 13 files and every `SHA256SUMS` were replaced, so the SHA-256 values differ from the first 3.1.0
build of 2026-11-30. Check a download against the current
[SHA256SUMS](packages/3.1.0/SHA256SUMS); if you installed the first build, install the package again to get the
rebuilt binary (`sudo atglance agent restart` afterwards if the agent runs).

**New**

- **Monitoring controls from the console.** The console can turn monitoring off for one server. The agent stays
  connected, sends nothing and its collectors idle. This stays off across reconnects until the console turns it
  on again. `atglance agent status` then shows `Monitoring: off for this server`.
- **Per-service ignore list** (`collectors.services.ignore` in the agent settings, filled by the console's
  per-service Monitor switch): these services are never reported, even when watched or in a reported category.
- **Supervised collectors.** Each collector (`system`, `disk`, `network`, `services`, `apps`) can be restarted on
  its own. A watchdog restarts a collector that has not finished a run for 3 intervals (at least 90 s) and tells
  the console (`collector.restarted` event).
- **`sudo atglance agent monitoring restart [--collector NAME | --services system|application|all]`** restarts
  the collectors without restarting the agent. The console can do the same (**Restart monitoring**).
- `atglance agent status` shows each collector's state, last run, restarts and last error.
- New packages: `.rpm` for 32-bit ARM (`armv7hl`), and one subfolder per operating system with its own
  `SHA256SUMS`.

**Fixed**

- A host that registered again (new system id) no longer sends messages buffered under its old id. The console
  closed every session of such a host ("agent_id does not match the token").
- `config backup --all` on a host with many services (Windows) waits and tries again when the console limits the
  upload rate (HTTP 429, Retry-After), instead of failing.
- A collector that hangs no longer stays "running" forever.
- Collectors no longer run (and use CPU) while the console has monitoring turned off.
- Windows: `uninstall.ps1 -Purge` deletes only the atglance files in `C:\ProgramData\AtGlance` (`config.json`,
  `state\`, `logs\`). It deleted the whole folder, which is also the Management Console's default install folder
  on Windows (`docker-compose.yml`, `.env`, database backups).
- Windows: every hint names the elevated prompt; some still said `sudo atglance ...` (login, `agent install`,
  `agent monitoring restart`, queue notes).
- Windows: `schedule status` says "not run yet" for a task that has never run, instead of a placeholder date
  (1999) and result 267011.
- `schedule status` lists only the scheduled check and sync runs under "recent runs". The agent service's log
  lines were listed too.

**Upgrade**

- Install the 3.1.0 package over 1.x, 2.x or 3.0 as usual. Login, system id and key, service account key, queue
  and schedule are kept; a 2.x settings file works unchanged.
- If the agent runs: `sudo atglance agent restart` after the upgrade (the Windows `install.ps1` does this itself).
- **32-bit ARM runs on ARMv6 and ARMv7**, as in 2.x: the `armhf`, `armv7hl` and `linux_arm` builds also run on
  Raspberry Pi 1, Zero and Zero W.
- The 32-bit ARM archive is now `atglance_3.1.0_linux_arm.tar.gz` (was `_linux_armhf.tar.gz`). The `.tar.gz`
  holds the man page as `atglance.1` (not gzipped) and the licence as `LICENSE`.
- The macOS binaries are not signed or notarized: see [packages/3.1.0](packages/3.1.0/README.md#macos).

Details: [docs/UPGRADE-AND-DOWNGRADE.md](docs/UPGRADE-AND-DOWNGRADE.md#upgrade-to-310).

## 3.0.0 (not published separately)

3.0.0 was not released as its own packages; all of it is in 3.1.0.

**New**

- **Agent mode.** `atglance agent install|uninstall|start|stop|restart|status|run|logs [-f]` runs atglance as a
  background service with **one outbound WebSocket (WSS) connection** to the console. It opens no port, so the
  server needs no inbound firewall rule. Guide: [docs/AGENT.md](docs/AGENT.md).
- **Protocol AACP v1:** hello and welcome, a heartbeat every 60 s, acknowledgements for messages that change
  state, settings pushed by the console (`config.update`), and revocation. A revoked agent tries its token again
  every 15 minutes, so a refusal sent by mistake does not stop it for good.
- **Service managers:** systemd unit `atglance-agent.service` (`Restart=always`), Windows service
  `AtGlanceAgent` (Automatic, Delayed Start, restarts on failure), launchd daemon `com.atglance.agent`
  (`KeepAlive`, `RunAtLoad`).
- **Connection:** an agent token from the console, readable only by root or SYSTEM; proxy through `proxy_url` or
  `HTTPS_PROXY`; a custom CA file; reconnects with backoff (1 to 60 s) and after 90 s of silence; incoming
  messages over 1 MiB or with the wrong format are dropped; clean shutdown.
- **Disk buffer** while disconnected: sent oldest first, deleted only after the console confirms, so each event
  arrives once and in order. When full, the oldest metrics go first; command results are never dropped.
- **Collectors:** system (CPU, load, memory, swap, processes, uptime), disk (per mount), network (per interface),
  watched services, and app checks set in the console (`http`, `tcp`, `tls_cert`, `process`). A failed collector
  is reported in the heartbeat and tried again.
- **Remote commands**, off by default (`remote_commands_enabled`): an allowlist only (`service.status`, `start`,
  `stop`, `restart`, `system.disk_usage`, `system.top_processes`, `agent.collect_diagnostics`, `agent.update`
  with a SHA-256 check, `agent.restart`), never through a shell; expired or repeated commands are refused.
- **Logging:** a JSON log rotated at 10 MB x 5 files in the system's log folder; tokens are never logged.
- **Windows:** `status`, `service`, `watch` and `export` read the Service Control Manager; `config backup`,
  `list`, `pull`, `diff`, `restore` and `sync` work on each service's configuration (`<service>.winsvc.conf`);
  `schedule enable` uses Task Scheduler with the service account key; settings and state in
  `C:\ProgramData\AtGlance`, readable only by SYSTEM and Administrators; "root" means an elevated prompt. A ZIP
  with `install.ps1` and `uninstall.ps1`.
- **macOS:** the agent as a launchd daemon, and the console commands (`login`, `system ...`).
- `atglance completion powershell|bash` prints the tab-completion script.

**Changed**

- `atglance version` on a terminal, or with `--full`, also prints the protocol (`aacp/1`) and the OS and CPU.
  Piped output is still only the version, so scripts that compare it keep working.
- The settings file may have an `agent` section. 2.x files without it load unchanged, and `login` keeps the
  section when it rewrites the file.

**Not changed**

- Login, registration, config backup and restore, sync and every other HTTPS call are the same as in 2.2.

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
