# CLI commands

Every `atglance` command of version **3.1.0**, what it is for and its options. Commands marked **sudo** need
root; on Windows they need an elevated PowerShell instead (no `sudo`). Each command accepts `-h` for its own
options (`atglance status -h`); `man atglance` has the full manual.

Step-by-step recipes: [CLI workflows](WORKFLOWS.md). Agent commands: [CLI agent](AGENT.md).

**Windows and macOS (3.0 and later).** On Windows the health commands read the Service Control Manager, config
backups hold each service's configuration (`<service>.winsvc.conf`) instead of a unit file, and the daily
schedule uses Task Scheduler instead of cron. On macOS use the console and agent commands; the health and backup
commands need systemd or the Windows Service Control Manager.

## Quick reference

| Command | Purpose | sudo |
|---|---|---|
| `atglance status` | Running and failed services, in an application and a system section | No (sudo adds the ports of all services) |
| `atglance status --all` | Same, plus stopped services | No |
| `atglance status --type application` / `system` | Only one kind of service | No |
| `atglance service <name>` | One service in detail, with a 24-hour log summary | No (sudo shows all logs) |
| `atglance export [--logs]` | Every loaded service as JSON (`--logs`: plus a log summary, slower) | No |
| `atglance watch` | Live status view, refreshed every 5 seconds | No |
| `atglance version [--full\|--json]` | The installed version (`--full`: also protocol and OS/arch; `--json`: one line for the console, never a key) | No |
| `atglance help` | Usage and exit codes | No |
| `atglance completion powershell\|bash` | Print the tab-completion script | No |
| `atglance login [--server URL]` | Connect this host to a console | Yes |
| `atglance logout` | Forget the saved API key | Yes |
| `atglance whoami` | The console user of the saved key | Yes |
| `atglance check` (alias `doctor`) | Check connection, key, registration, systemd, journal, key expiry and schedule | Yes |
| `atglance check --scheduled` | Check the stored keys only and send expiry notices (what cron runs) | Yes |
| `atglance schedule enable` / `disable` / `status` | Daily check and sync from cron (Windows: Task Scheduler) | Yes |
| `atglance system register` | Register this host (`--service-account` also stores the scheduled-run key) | Yes |
| `atglance system status` | This host's system as the console sees it | Yes |
| `atglance system deregister` / `reactivate` | Set the system inactive / active (your password or PIN) | Yes |
| `atglance system deregister --force` / `reactivate --force` | Same, with an admin's email and password or PIN | Yes |
| `atglance system rotate-key` | Replace the system key | Yes |
| `atglance system service-account set` / `remove` | Set, replace or detach the service account key | Yes |
| `atglance system enroll` | Store what a console sent when it installed the CLI itself (JSON on stdin) | Yes |
| `atglance config backup <svc>` / `--all` | Upload unit files (queued when the console is down) | Yes |
| `atglance config list <svc>` | Versions the console holds for a service | Yes |
| `atglance config pull <id>` | Download a version to a file | Yes |
| `atglance config diff <id>` | Compare a version with the live file (exit 3 if they differ) | Yes |
| `atglance config restore <svc> <id>` | Put a version back, restart, roll back on failure | Yes |
| `atglance sync [--scheduled]` | Upload queued backups, then every changed unit file | Yes |
| `atglance security events` / `lockouts` | The organisation's security log (admins) | Yes |
| `atglance agent install` / `uninstall [--purge]` | Add or remove the agent service (host must be registered) | Yes |
| `atglance agent start` / `stop` / `restart` | Control the agent service | Yes |
| `atglance agent status [-o json]` | Service and connection state (sudo: console view, collectors, monitoring off) | No |
| `atglance agent logs [-n 50] [-f]` | Print or follow the agent log | No |
| `atglance agent monitoring restart [--collector NAME \| --services system\|application\|all]` | Restart the collectors, not the agent | Yes |
| `atglance agent run` | Run the agent in the foreground | Yes |

The agent commands, the console setup and every OS: [CLI agent](AGENT.md).

## Health commands

No console and no sudo needed.

### `atglance status`

```text
atglance status [--all] [--type all|system|application] [-o table|json]
```

| Option | Meaning |
|---|---|
| `--all` | Also show stopped (inactive) services. |
| `--type` | `system` or `application` shows only that kind; `all` (default) shows both. The exit code then reflects only the services shown. |
| `-o table` | Table output (default). |
| `-o json` | JSON, same format as `export`. |

```text
Application services (2)
SERVICE         STATE           UPTIME  PORTS   HEALTH
docker.service  active/running  3d 4h   -       Working
nginx.service   active/running  3d 4h   tcp/80  Working

System services (2)
SERVICE         STATE           UPTIME  PORTS   HEALTH
cron.service    active/running  3d 4h   -       Working
ssh.service     active/running  3d 4h   tcp/22  Working
```

**System or application?** `system` is the operating system's own services; `application` is what the host
runs (web servers, databases, containers, your own units):

- a unit file that no package ships (for example one you wrote in `/etc/systemd/system/`) is `application`;
- a unit from a Debian package with priority `required`, `important` or `standard` is `system`;
- otherwise the name decides: systemd, ssh, cron, networking, package tools, cloud-init, snapd and similar OS
  helpers are `system`, everything else `application`.

The type is sent with each backup, so the console can filter configuration backups by type. Services that
systemd cannot find (`not-found`) are never shown. Without sudo, `PORTS` shows `-` for services of other users
and `note: run with sudo to see ports of all services` is printed on stderr.

### `atglance service <name>`

```text
atglance service <name> [-o table|json]
```

`<name>` can be given without `.service` (`ssh`, `getty@tty1`). Stopped services are still found. Shows the type,
state, health and its reason, uptime, restarts, main PID, unit file, listening ports, and the number of errors
and warnings in the journal in the last 24 hours with the most recent of each. Log reading stops at 5000 entries
(shown as `5000+`).

| Note | Cause |
|---|---|
| `note: could not read the journal for this service (run with sudo to see its logs)` | The user may not read the system journal. |
| `note: journalctl not found; log counts unknown` | `journalctl` is not installed. |
| `Note: run with sudo to see all logs` | The user can read only part of the journal, so counts may be low. |

### `atglance export`

```text
atglance export [--logs] [--type all|system|application]
```

Every loaded service, including stopped ones, as JSON. `--logs` adds a 24-hour error and warning summary per
service (runs `journalctl` once per service, so it is slower). Always exits 0 when it succeeds: use `status` for
health checks.

```json
{
  "schema_version": 2,
  "hostname": "pi",
  "timestamp": "2026-10-11T10:00:00+05:30",
  "services": [
    {
      "name": "ssh.service",
      "active_state": "active",
      "sub_state": "running",
      "health": "working",
      "health_reason": "Running for 15 minutes or more",
      "uptime_seconds": 7500,
      "restarts": 0,
      "main_pid": 455,
      "unit_path": "/usr/lib/systemd/system/ssh.service",
      "ports": ["tcp/22"],
      "logs": { "errors": 0, "warnings": 2, "last_warning": "example warning text", "capped": false, "partial": false }
    }
  ]
}
```

`uptime_seconds` is `null` when unknown; `main_pid` is `0` and `unit_path` is `""` when unknown. `logs` is
present only with `--logs` (and in `service -o json`). The format is stable within v2.

### `atglance watch`

```text
atglance watch [--interval 5s] [--all] [--type all|system|application]
```

The status table, refreshed until Ctrl+C. `--interval` accepts `5s`, `1m`, `250ms` or plain seconds (minimum 1
second, default `5s`). It runs at nice 10. On a terminal it clears the screen; to a file or pipe, or with
`NO_COLOR`, it prints each refresh below the last.

### `atglance version` and `atglance help`

`version` prints the version. On a terminal, or with `--full`, it adds the agent protocol and the platform:

```text
3.1.0
protocol: aacp/1
platform: linux/amd64
```

Piped to another command it prints only the version (`3.1.0`), so scripts that compare it keep working.
`version --json` prints one JSON line (version, os, arch, server, system_id, registered, service_account; never
a key) and works without root. `help`, `-h` and `--help` print the usage and exit codes.

`atglance completion bash` and `atglance completion powershell` print the tab-completion script. The Linux
packages install the bash completion; on Windows `install.ps1 -Completion` loads the PowerShell one.

## Console connection (sudo)

### `atglance login [--server URL]`

Connects this host to a console and saves the connection in `/etc/atglance/config.json` (0600).

- Asks for the console URL in a terminal. The default is the saved URL, else the 1.x URL, else
  `http://localhost:8002`. `192.168.1.7:8002` becomes `http://192.168.1.7:8002`; a URL with a path is refused.
- Asks for the API key without showing it (**Settings > API keys** in the console, starts with `atgla-`). It can
  also come from `ATGLANCE_TOKEN` or stdin, never from an argument. A service account key (`atgsa-`) is refused.
- Checks which API the console offers and checks the key. It saves only when both work.
- Over `http://` it prints `note: http:// sends your API key and passwords unencrypted; use https:// when the
  console supports it`. Run `login --server <new URL>` again to switch; on the same console the host keeps its
  system.
- When the system belongs to another console, `login` moves `identity.json`, `service-account.json` and
  `state/last-pushed.json` aside as `<file>.<host>-<UTC time>.bak` and tells you to register again.

### `atglance logout`

Removes the key from `/etc/atglance/config.json`. The system id and key stay. The key remains valid in the
console until you revoke it under **Settings > API keys**.

### `atglance whoami`

The console user, organisation, key name and expiry, and the console URL and API in use.

### `atglance check` (alias `doctor`)

One line per check, `ok`, `warn` or `fail`: running as root, the settings file and its mode, the console
(reachable, API version), the key, the clock difference, the registration, systemd, journalctl and the offline
queue. Then three more lines:

- `pat`: the personal API key by name and last four characters, with the days left; `warn` at 15 days or fewer.
- `sa`: the same for the service account key.
- `schedule`: `ok schedule cron enabled (check HH:MM, sync HH:MM)` or `warn schedule not enabled`.

Keys are never printed in full. Exits 1 when any check fails. What each line means:
[CLI troubleshooting](TROUBLESHOOTING.md).

### `atglance check --scheduled`

What cron runs daily. Checks the stored keys only and asks the console to send expiry notices. Prints one line
per key (`pat: ok N days left`, `pat: notice sent (stage N)`, `pat: already sent`, ...). Exits 1 with
`no stored keys to check` when there are none.

## Daily schedule (sudo)

### `atglance schedule enable|disable|status`

Manages `/etc/cron.d/atglance`: `atglance check --scheduled` daily at 06:MM and `atglance sync --scheduled`
daily at 02:MM or 03:MM (random minutes, so servers do not all call at once). Both run as root; output goes to
the system log with tag `atglance`. Nothing runs after the package is removed.

- `enable` needs a service account key and cron. Prints `enabled: check daily at 06:MM, sync daily at HH:MM`.
  Running it again keeps the times.
- `disable` removes the file: `disabled`, or `not enabled`.
- `status` prints the times and, under `recent runs`, the last 5 log lines of the scheduled check and sync (`journalctl -t atglance`,
  else `/var/log/syslog`). From 3.1.0 the agent service's log lines are no longer listed there.

**On Windows** the schedule is two Task Scheduler tasks, `\AtGlance\check` and `\AtGlance\sync`, run as SYSTEM.
`enable` prints `enabled: check daily at 06:MM, sync daily at HH:MM (Task Scheduler, \AtGlance\)`. The runs'
output goes to `C:\ProgramData\AtGlance\logs\scheduled.log`; `status` shows each task's last run and result, or
`not run yet` for a task that has never run.

## System registration (sudo)

### `atglance system register`

```text
atglance system register [--name N] [--tags a,b] [--workspace ID] [--ip ADDRESS] [--force-new] [--service-account]
```

Registers this host and saves the system id and a new system key in `/var/lib/atglance/identity.json` (0600).
Sends the name (default: hostname), the address used to reach the console, the distribution and version, tags,
workspace, hostname and CPU architecture.

| Option | Meaning |
|---|---|
| `--name N` | The name in the console (default: the hostname). |
| `--tags a,b` | Tags for the system. |
| `--workspace ID` | The workspace to join. |
| `--ip ADDRESS` | The address the console shows. Needed when atglance cannot find one (`could not find this host's IP address; pass --ip ADDRESS`). |
| `--service-account` | Asks for a service account key (`atgsa-...`, hidden) and stores it for scheduled runs. |
| `--force-new` | Register again as a new system. On the same console, the old system is marked inactive. |

The new key is kept in `register-pending.json` until the identity is saved: after a network drop or a 5xx error,
run the same command again and it reuses the key. A host that is already registered is refused unless you pass
`--force-new`.

### `atglance system status`

The system as the console sees it: id, name, status, workspace and registration time.

### `atglance system deregister` and `atglance system reactivate`

```text
atglance system deregister [--pin] [--force [--id ID]]
atglance system reactivate [--pin] [--force [--id ID]]
```

Sets the system inactive or active again, after your console password (`--pin`: your PIN). Only the owner or an
organisation admin may do this. An inactive system is still visible, but the console refuses new backups.

`--force` is the same change made by an organisation admin with their email and password (or PIN). It needs no
login key, so it works after `logout`. `--id` acts on another system. After repeated failed attempts the console
locks force actions for that admin for a while (HTTP 423).

### `atglance system rotate-key [--pin]`

Generates a new system key, asks the console to switch (password or PIN) and saves it only when accepted. If the
answer is lost, run `sudo atglance system status`: it tries both keys and keeps the one the console accepts.

### `atglance system service-account set` and `remove`

Changes the service account the system runs as for scheduled runs, **without registering again**: the system
keeps its id, key and config history. Use it to add a service account later or replace an expiring key.

- `set` asks for the key (`atgsa-...`, hidden, or stdin; never an argument), saves it to
  `/var/lib/atglance/service-account.json` (0600) after the console accepts it, and prints
  `service account set for system <id>; scheduled runs use it`. The previous key stops working for this system.
- `remove` detaches the service account and deletes the file. Scheduled runs then fail until a new key is set.
- Only the owner, a workspace admin or an organisation admin may do this. On an older console without this
  route: `sudo atglance system register --force-new --service-account`.

### `atglance system enroll`

For consoles that install the CLI on a host themselves (over SSH or WinRM). The console runs
`atglance system enroll` and writes one JSON object to stdin:

```json
{"server": "https://console.example", "system_id": "42", "system_key": "...", "system_name": "web-1", "service_account_key": "atgsa-..."}
```

The host gets the console URL, the system identity and the service account key, but no personal API key (so
`whoami` reports `not logged in`; scheduled runs work). Nothing is read from the command line and no key is
printed. Exit 2 on any argument or bad JSON (nothing written); exit 1 when not run as root.

## Config backups (sudo)

These need a console with API v1. On an older console they print
`this needs a console with API v1; upgrade the console`.

Backup, sync, diff and restore only use a unit file that is a regular file owned by root under
`/etc/systemd/`, `/run/systemd/`, `/usr/lib/systemd/`, `/lib/systemd/` or `/usr/local/lib/systemd/`, after
following symlinks. Anything else is refused, so a symlink cannot make the root sync upload or overwrite another
file.

### `atglance config backup`

```text
atglance config backup <service> [--local] [--force]
atglance config backup --all [--local] [--force]
```

Uploads the service's unit file as a new version (10 MB maximum).

- A file equal to the last one pushed, or to the newest version in the console, is not uploaded: `unchanged <unit>`.
  `--force` uploads it anyway.
- `--local` also keeps a copy in `/var/lib/atglance/backups/<service>/` (0600).
- Console unreachable: the file is queued, exit 0, `note: console unreachable; queued (run 'sudo atglance sync')`.
- System deregistered (409): exit 1, nothing queued. Run `sudo atglance system reactivate`.
- `--all` backs up every active, reloading, activating or failed service, and prints
  `N uploaded, N unchanged, M queued, K failed` (exit 1 when K is above 0).

### `atglance config list <service>`

The versions the console holds for this host and service: `ID`, `VERSION`, `CREATED`, `BY`.

### `atglance config pull <id>`

Downloads a version to `/var/lib/atglance/pulled/<service>/<name>.<id>` (0600) and prints the path. The live file
is not touched.

### `atglance config diff <id>`

A unified diff of the stored version against the live unit file. Exit **0** identical, **3** different.

### `atglance config restore <service> <id>`

```text
atglance config restore <service> <id> [--yes] [--allow-ssh-restart]
```

Puts a stored version back as the live unit file of the service you name. A version of another service is refused.

1. Refuses to restore `ssh` or `sshd` from an SSH session, unless `--allow-ssh-restart` (use it only with console
   access). `--yes` does not bypass this.
2. Shows the diff and asks. `--yes` skips the question. Equal files: `nothing to restore`, exit 0.
3. Copies the live file to `/var/lib/atglance/backups/<service>/`.
4. Writes the new file atomically and keeps owner and mode (through a symlink: writes the target).
5. If the service was not running, only reloads systemd and does not start it.
6. Otherwise reloads systemd, restarts the service and waits up to 15 seconds; it succeeds when the unit stays
   active for 3 seconds.
7. If not, it rolls back (old file, reload, restart): `restore failed; previous file restored (backup kept at <path>)`, exit 1.

### `atglance sync [--scheduled]`

Uploads queued backups (oldest first), then backs up every running or failed service whose unit file changed.
Prints `queue: N uploaded, M waiting` and `N uploaded, N unchanged, M queued, K failed`.

- Only one sync or `config backup` runs at a time (lock `/var/lib/atglance/sync.lock`, waits up to 60 seconds).
- Stops and keeps the rest when the console is unreachable or answers 401, 403, 404, 409, 429 or 5xx.
- Exits 1 if anything is still waiting or was dropped, or a backup failed.
- `--scheduled` is what cron runs: it uses the service account key and keeps no local copies.

## Security log (organisation admins, sudo)

### `atglance security events`

```text
atglance security events [--type T] [--since TIME] [--until TIME] [--user ID] [--all] [-o table|json]
```

Security events, newest first, 50 per page: `force.failed`, `force.succeeded`, `force.locked`,
`force.unlocked`. `--since` and `--until` take values such as `2026-10-01` or `2026-10-01T08:00:00Z`. `--all`
reads up to 20 pages (1000 events). Columns: `TIME` (UTC), `TYPE`, `USER`, `IP`, `DETAILS`.

```bash
sudo atglance security events --type force.failed --since 2026-10-01
sudo atglance security events --all -o json > security.json
```

### `atglance security lockouts [-o table|json]`

Accounts whose force actions are locked: `USER`, `EMAIL`, `LOCKED UNTIL` (UTC), `LEVEL`.

## Debug output: `-v`

`atglance -v <command>` prints one debug line per console request (method, host, path, status, time) on stderr.
Keys, tokens and query strings are never printed.

## Health states

The `HEALTH` column uses the first rule that matches:

| State | Meaning |
|---|---|
| Failed | systemd reports the service as failed. |
| Stopped | The service is not running (inactive). |
| Restarting | systemd waits to restart it (`auto-restart`), or it restarted 3 or more times and runs for less than 15 minutes. |
| Starting | systemd is still starting it (`activating`). |
| Error | Errors in the journal in the last 24 hours (`service` and `export --logs` only). |
| Warning | Warnings in the journal in the last 24 hours (`service` and `export --logs` only). |
| Done | A one-shot service that finished successfully. |
| Starting | Running for less than 15 minutes. |
| Working | Running normally for 15 minutes or more. |

Uptime uses the monotonic clock, so it stays correct when the wall clock jumps.

## Exit codes

| Code | Meaning |
|---|---|
| 0 | Success. |
| 1 | Error, for example systemd is not reachable or the service does not exist. |
| 2 | Usage error: unknown command, bad option or unexpected argument. |
| 3 | Degraded: a shown service is Failed or Restarting (`status`, `service`). Also `config diff` when the files differ. |

## Environment variables

| Variable | Effect |
|---|---|
| `NO_COLOR` | Any value turns off colour and screen clearing. |
| `TERM=dumb` | Same as `NO_COLOR`. |
| `ATGLANCE_TOKEN` | The personal API key for `login`, instead of the prompt. Pass it through sudo with `sudo --preserve-env=ATGLANCE_TOKEN`. |

Colour is also off whenever output goes to a file or pipe.

## Old 1.x flags

These 1.x flags still work in v2. Each prints a note naming the new command.

| 1.x flag | v2 command |
|---|---|
| `--show-my-services` | `atglance status` |
| `--app <name>` | `atglance service <name>` |
| `--version` | `atglance version` |
| `--configure`, `configure` | `atglance login` |
| `--validate` | `atglance whoami` |
| `--system-register` | `atglance system register` |
| `--system-deregister` / `--system-deregister-force` | `atglance system deregister` / `--force` |
| `--system-reactivate` / `--system-reactivate-force` | `atglance system reactivate` / `--force` |
| `--system-regenerate-hash` | `atglance system rotate-key` |

The 1.x config flags print a usage error (exit 2) and are replaced by:

| 1.x flag | v2 command |
|---|---|
| `--app <svc> --config-save` | `atglance config backup <svc>` |
| `--app <svc> --config-show` | `atglance config list <svc>` |
| `--app <svc> --config-import <id>` | `atglance config pull <id>` |
| `--restore -f` | `atglance config restore <service> <id>` |
