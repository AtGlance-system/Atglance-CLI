# CLI troubleshooting

Start with the health check. It prints one line per check (`ok`, `warn` or `fail`) and exits 1 on any fail:

```bash
sudo atglance check            # alias: sudo atglance doctor
sudo atglance -v whoami        # one debug line per request (no keys, tokens or query strings)
```

![sudo atglance check](https://atglance.live/screenshots/cli/cli-check.png)

## What `check` says

| `check` says | What to do |
|---|---|
| `fail settings ... run: sudo chmod 600 ...` | Run the shown `chmod`. The file holds the API key. |
| `fail settings not logged in` | `sudo atglance login` |
| `fail console ... cannot reach the console` | Check the URL and port (`:8002` for the gateway), the firewall, and that the console runs. |
| `warn console ... old API only` | The console is older than API v1. It still works, but upgrade the console. |
| `fail token ... rejected the token` | The key is invalid, revoked or expired. Create a new one and run `sudo atglance login`. |
| `warn clock ... differs from the console` | Fix time sync (NTP) on the host. |
| `warn system not registered` | `sudo atglance system register` |
| `warn system ... is inactive` | The system is deregistered. `sudo atglance system reactivate`, or reactivate it in the console. |
| `warn journal journalctl not found` | Log counts show as unknown. Install systemd's journal tools. |
| `warn queue cannot read <dir>: ...` | The queue directory `/var/lib/atglance/queue/` cannot be read. Check its owner (root) and mode (0700). |
| `warn pat ... days left` | Your personal API key expires in 15 days or fewer. Create a new one and log in again. |
| `warn sa no service account key` | `sudo atglance system service-account set` |
| `warn schedule not enabled` | `sudo atglance schedule enable` |

## Common errors

| Message or symptom | Cause and fix |
|---|---|
| `Connection refused` or a time-out | Port 8002 is closed between the server and the console host. Open it, or use the HTTPS address. |
| HTTP 404 on login | The URL points at port 8000 or ends in `/api`. Use `http://<host>:8002` (a URL with a path is refused). |
| `this needs a console with API v1; upgrade the console` | Config, security and service account commands need a newer console. Upgrade it ([Upgrade](https://github.com/AtGlance-system/atGlance/wiki/Upgrade)). |
| `this is a service account key (atgsa-); log in with a personal API key (atgla-)` | `login` takes a personal key. Use the `atgsa-` key with `system register --service-account` or `system service-account set`. |
| `could not find this host's IP address; pass --ip ADDRESS` | Pass the address the console should show: `sudo atglance system register --ip 10.0.0.5`. |
| `note: console unreachable; queued (run 'sudo atglance sync')` | The backup is safe in the queue. Run `sudo atglance sync` when the console is back. |
| `note: N backups waiting; run 'sudo atglance sync'` | Queued backups. Run `sudo atglance sync`. |
| `another sync is running` | A sync or backup held the lock for more than 60 seconds. Wait, then run again. |
| Backup refused with 409 | The system is deregistered. `sudo atglance system reactivate`. |
| `<path> is not owned by root` / `resolves outside the systemd unit directories` | The unit file is not a root-owned file under the systemd directories. atglance refuses it on purpose. |
| `restoring the SSH service over SSH can lock you out` | Restore `ssh` from a local or out-of-band console, or pass `--allow-ssh-restart` if you have one. |
| `restore failed; previous file restored (backup kept at <path>)` | The service did not stay up with the restored file. The old file is back. Check `systemctl status <unit>`. |
| `the console locked force actions for this admin account ...` | Too many failed `--force` attempts (HTTP 423). Wait until the time in the message. |
| `cron is not installed; install the cron package` | Install cron, then `sudo atglance schedule enable`. |
| `atglance: connect to systemd over D-Bus: ...` | The system has no systemd. The CLI needs systemd 230 or newer. |
| `PORTS` shows `-` | Run with sudo to see the ports of services owned by other users. |
| Log counts look low | The user reads only part of the journal. Run with sudo. |

## Windows and macOS

| Message or symptom | Cause and fix |
|---|---|
| `Run this from an elevated PowerShell (Run as administrator).` | `install.ps1` and `uninstall.ps1` need an elevated prompt. So do the console and agent commands. |
| `... cannot be loaded because running scripts is disabled on this system` | The execution policy blocks `install.ps1`. Run `Set-ExecutionPolicy -Scope Process Bypass` in the same window, then `.\install.ps1`. |
| `atglance` is not recognised after install | The system PATH changed: open a new terminal. |
| `schedule status` shows `not run yet` (Windows) | The task has not run since `schedule enable`. Wait for its time, or start it in Task Scheduler (`\AtGlance\`). |
| `config backup --all` on Windows was slow | 3.1.0 waits and tries again when the console limits the upload rate (HTTP 429), instead of failing. |
| `uninstall.ps1 -Purge` and the Management Console on the same Windows host | From 3.1.0, `-Purge` deletes only `config.json`, `state\` and `logs\` in `C:\ProgramData\AtGlance`; the console's `docker-compose.yml`, `.env` and backups there are kept. |
| macOS: "cannot be opened because the developer cannot be verified" | The 3.1.0 macOS binary is unsigned. `sudo xattr -d com.apple.quarantine /usr/local/bin/atglance` |
| macOS: `status`, `service`, `watch` or `export` fail | The health and backup commands need systemd. On macOS use the console and agent commands. |

## Scheduled runs

```bash
sudo atglance schedule status       # times and the last 5 scheduled-run log lines
journalctl -t atglance -n 50        # every scheduled run's output
sudo atglance check --scheduled     # run the daily key check by hand
sudo atglance sync --scheduled      # run the nightly sync by hand
```

A rejected service account key is named by its last four characters (`service account key atgsa-****abcd`).
Replace it with `sudo atglance system service-account set`.

A service account key that is valid but refused for this server usually means the server is in no workspace or in
a workspace the service account does not have. `sudo atglance system status` shows the workspace. Management
Console 3.0.0 moves a server without a workspace to the service account's only workspace by itself; otherwise
move the server in the console, then run `sudo atglance system service-account set` again.

## Agent

See [CLI agent troubleshooting](AGENT.md#troubleshooting).

## Still stuck

- Exit codes: `0` ok, `1` error, `2` usage error, `3` degraded (a service Failed or Restarting, or `config diff`
  found a difference).
- Known problems: [atglance.live/known-problems](https://atglance.live/known-problems).
- Console side: [Troubleshooting](https://github.com/AtGlance-system/atGlance/wiki/Troubleshooting) and [FAQ](https://github.com/AtGlance-system/atGlance/wiki/FAQ).
