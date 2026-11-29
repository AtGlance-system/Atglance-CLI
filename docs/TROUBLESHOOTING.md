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

## Scheduled runs

```bash
sudo atglance schedule status       # times and the last 5 log lines
journalctl -t atglance -n 50        # every scheduled run's output
sudo atglance check --scheduled     # run the daily key check by hand
sudo atglance sync --scheduled      # run the nightly sync by hand
```

A rejected service account key is named by its last four characters (`service account key atgsa-****abcd`).
Replace it with `sudo atglance system service-account set`.

## Agent

See [CLI agent troubleshooting](AGENT.md#troubleshooting).

## Still stuck

- Exit codes: `0` ok, `1` error, `2` usage error, `3` degraded (a service Failed or Restarting, or `config diff`
  found a difference).
- Known problems: [atglance.live/known-problems](https://atglance.live/known-problems).
- Console side: [Troubleshooting](https://github.com/AtGlance-system/atGlance/wiki/Troubleshooting) and [FAQ](https://github.com/AtGlance-system/atGlance/wiki/FAQ).
