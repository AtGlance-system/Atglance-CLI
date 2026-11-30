# CLI workflows

Step-by-step recipes for common tasks. Every option is in [CLI commands](COMMANDS.md).

## Check a server's health

```bash
atglance status                # running and failed services
sudo atglance status           # same, with the ports of every service
atglance status --all          # include stopped services
atglance service nginx         # one service: health, uptime, ports, last 24 h of errors and warnings
atglance watch                 # live view; Ctrl+C to stop
```

Look at the `HEALTH` column first. `Failed` and `Restarting` need attention. `Error` and `Warning` (in
`service`) point at the journal.

![atglance service ssh: one service in detail](https://atglance.live/screenshots/cli/cli-service.png)

## Use atglance in monitoring or scripts

```bash
atglance status >/dev/null; echo $?          # 0 ok, 3 a service failed or is restarting
atglance status -o json | jq '.services[] | select(.health=="failed") | .name'
atglance export > /var/tmp/services.json     # full snapshot, all loaded services
atglance export --logs > /var/tmp/services-with-logs.json   # slower: reads the journal per service
```

Output is plain text without colours when it goes to a pipe or file, and with `NO_COLOR=1`. JSON has
`"schema_version": 2`.

## Connect a new server to the console

Before you start: the console is installed ([Install on Linux](https://github.com/AtGlance-system/atGlance/wiki/Install-on-Linux) or
[Install on Windows](https://github.com/AtGlance-system/atGlance/wiki/Install-on-Windows)), and the server reaches it on port **8002** (or its HTTPS address).

1. In the console, create a personal API key: **Settings > API keys**. It starts with `atgla-`.
2. [Install the CLI](INSTALL.md) on the server.
3. Log in. Paste the key when asked; it is not shown:

   ```bash
   sudo atglance login --server https://console.example.com
   # API token (atgla-...): (hidden)
   # logged in to https://console.example.com as jane (API v1)
   ```

   Without HTTPS, use the gateway: `--server http://<console-host>:8002`.
4. Check everything:

   ```bash
   sudo atglance check
   ```

5. Register the server. Tags and workspace are optional:

   ```bash
   sudo atglance system register --tags prod --workspace 3
   # registered as system 4057010410 (web-01, status active)
   ```

   The name defaults to the hostname (`--name` to change it). The server generates its own system key and keeps
   it in `/var/lib/atglance/identity.json` (0600). It is never printed.
6. Back up every service:

   ```bash
   sudo atglance sync
   ```

The server appears under **Systems** in the console, with its configuration backups.

![sudo atglance system register](https://atglance.live/screenshots/cli/cli-register.png)

## Log in from a script or automation

Do not type the key into a command: it ends up in the shell history and the process list. atglance never
accepts it as an argument.

```bash
# key piped on stdin from a protected file
sudo cat /root/atglance.token | sudo atglance login --server https://console.example.com

# key from the environment
export ATGLANCE_TOKEN="$(sudo cat /root/atglance.token)"
sudo --preserve-env=ATGLANCE_TOKEN atglance login --server https://console.example.com
```

`sudo` drops `ATGLANCE_TOKEN` from the environment unless you pass `--preserve-env=ATGLANCE_TOKEN`.

## Back up and restore service configuration

Needs a console with API v1.

```bash
sudo atglance config backup ssh        # upload the ssh.service unit file (queued if the console is down)
sudo atglance config backup --all      # every running or failed service
sudo atglance config list ssh          # versions stored in the console
sudo atglance config diff <id>         # compare a stored version with the live file
sudo atglance config restore ssh <id>  # put it back, restart the service, roll back if the restart fails
sudo atglance sync                     # upload backups queued while the console was down
```

If the console is down, `config backup` queues the file and exits 0. Run `sudo atglance sync` later. While the
queue is not empty, other console commands print `note: N backups waiting; run 'sudo atglance sync'`.

To restore safely:

1. Find the version: `sudo atglance config list nginx`, or in the console under **Systems**.
2. Look at the change first: `sudo atglance config diff <id>`.
3. Restore it: `sudo atglance config restore nginx <id>`. Answer `y` after reading the diff.
4. If the service does not stay up, atglance puts the old file back by itself and exits 1.

Do not restore `ssh` over SSH. If you must, have console access to the server and pass `--allow-ssh-restart`.

![sudo atglance sync](https://atglance.live/screenshots/cli/cli-sync.png)

## Schedule a daily check and sync

Scheduled runs use a **service account** key (`atgsa-...`), never your personal key. Create a service account in
the console with permission to register systems in the server's workspace, and create a key for it.

```bash
sudo atglance system register --service-account   # new server: asks for the key (atgsa-...)
# or, on a server that is already registered:
sudo atglance system service-account set          # asks for the key (atgsa-...)

sudo atglance schedule enable                     # check daily at 06:MM, sync daily at 02:MM or 03:MM
sudo atglance schedule status                     # times and the last 5 log lines
sudo atglance check                               # the pat, sa and schedule lines should be ok
```

`system service-account set` keeps the system id, key and config history. On an older console without that
route, `sudo atglance system register --force-new --service-account` registers again with the key instead.
Turn the schedule off with `sudo atglance schedule disable`. Logs: `journalctl -t atglance`.

When a key nears its expiry (15 days or fewer), `check` warns and the daily run asks the console to send an
expiry notice. Replace a service account key with `sudo atglance system service-account set`.

A service account works in a workspace, so the server must be in one: register with `--workspace ID`, and check
with `sudo atglance system status` (`Workspace:` must not be `none`). If a registered server has no workspace and
the service account has exactly one, Management Console 3.0.0 moves the server to that workspace when the key is
set. If the account has several workspaces, move the server to the right one in the console first.

## Switch to another console or key

```bash
sudo atglance login --server https://console.example.com:8002   # replaces URL and key after both check out
sudo atglance logout                                            # removes the key; system id and key stay
```

`logout` does not revoke the key in the console: revoke it under **Settings > API keys**. Changing only the
address of the same console (a new port, HTTP to HTTPS) keeps the system. On another console, `login` moves the
old identity aside and you register again.

## Rotate the system key

```bash
sudo atglance system rotate-key          # asks for your console password (--pin: your PIN)
```

## Retire or bring back a server

```bash
sudo atglance system deregister          # set it inactive (your password or PIN)
sudo atglance system reactivate          # set it active again
sudo atglance system deregister --force --id 4057010410   # an admin, for any system, without a login key
```

An inactive system stays visible in the console with its history, but new backups are refused.

## Read the security log (admins)

```bash
sudo atglance security events --type force.failed --since 2026-10-01
sudo atglance security lockouts
```

## Live monitoring with the agent

From CLI 3.0, with Management Console 3.0.0 and Agent Monitoring turned on, install the agent so the server shows
live in the console's Agent Monitoring. The host must be logged in and registered (above).

```bash
sudo atglance agent install
sudo atglance agent start
sudo atglance agent status          # Service: running, Connection: connected, and each collector
```

When a collector misbehaves, restart the collectors without restarting the agent (3.1.0):

```bash
sudo atglance agent monitoring restart                          # every collector
sudo atglance agent monitoring restart --collector disk         # one collector
sudo atglance agent monitoring restart --services application   # the service collector; reads the service lists again
```

To stop alerts from a server during maintenance, turn its **Monitoring** switch off in the console: the agent
stays connected and sends nothing until it is turned on again.

Full steps for Linux, Windows and macOS: [CLI agent](AGENT.md).

## Use atglance on Windows

Install from the ZIP ([Install: Windows](INSTALL.md#windows)), then run the same commands without `sudo` in an
elevated PowerShell:

```powershell
atglance status                              # Windows services, application and system sections
atglance service W32Time                     # key or display name ("Windows Time")
atglance login --server http://<console>:8002
atglance system register --service-account
atglance config backup --all                 # each service's configuration as <service>.winsvc.conf
atglance schedule enable                     # Task Scheduler: \AtGlance\check and \AtGlance\sync
atglance agent install; atglance agent start
```

Settings, state and logs are in `C:\ProgramData\AtGlance` (readable only by SYSTEM and Administrators).
