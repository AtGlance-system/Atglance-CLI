# CLI agent and Agent Monitoring

From CLI **3.0**, `atglance` includes an agent. The agent keeps **one outbound, encrypted connection** to the
console, so the server shows live in the console's **Agent Monitoring**: heartbeat, CPU, memory, disk, uptime,
the state of system and application services, events and alerts. No inbound port is opened on the server.

It runs on Linux (systemd), Windows Server (service `AtGlanceAgent`) and macOS (launchd). It starts at boot and
reconnects by itself after a network or console restart.

> Agent Monitoring needs **Management Console 3.0.0** or later (images `atglance/ce-atglance-*:3.0.0`) and a licence
> that includes **Agent Monitoring** (Premium Features, or a custom licence). Console 2.x does not include it.
>
> The agent is in CLI **3.0 and later**. The current release is **3.1.0**: [packages/3.1.0](../packages/3.1.0)
> ([linux](../packages/3.1.0/linux), [windows](../packages/3.1.0/windows), [mac](../packages/3.1.0/mac)).

The agent uses the AACP v1 protocol (`aacp/1`, shown by `atglance version --full`): a hello and welcome, a
heartbeat every 60 seconds, settings pushed by the console, and a disk buffer that sends what was collected while
the connection was down, oldest first, once the console is back. The agent token is readable only by root
(Windows: SYSTEM and Administrators) and is never written to the log.

| | Linux | Windows | macOS |
|---|---|---|---|
| Service | `atglance-agent.service` (systemd) | `AtGlanceAgent` | `com.atglance.agent` (launchd) |
| Settings | `/etc/atglance/config.json` | `C:\ProgramData\AtGlance\config.json` | `/etc/atglance/config.json` |
| Token, buffer, status | `/var/lib/atglance/` | `C:\ProgramData\AtGlance\state\` | `/var/lib/atglance/` |
| Log (JSON, 10 MB x 5) | `/var/log/atglance/agent.log` (also `journalctl -u atglance-agent`) | `C:\ProgramData\AtGlance\logs\agent.log` | `/Library/Logs/AtGlance/agent.log` |
| Tested on | Ubuntu 22.04+, Debian 12, RHEL/Rocky/Alma 9 | Windows Server 2019 and later | macOS 13 and later |

A 2.x settings file works unchanged: the `agent` section is optional and every field has a default.

## Agent commands

| Command | Purpose | sudo |
|---|---|---|
| `atglance agent install` | Install the agent as a system service | Yes |
| `atglance agent uninstall [--purge]` | Remove the service (`--purge`: also delete its local data) | Yes |
| `atglance agent start` / `stop` / `restart` | Control the agent service | Yes |
| `atglance agent status [-o json]` | Service and connection state; with sudo also the console's view, each collector and whether monitoring is off | No (sudo for the full view) |
| `atglance agent monitoring restart [--collector NAME \| --services system\|application\|all]` | Restart the collectors without restarting the agent (3.1.0) | Yes |
| `atglance agent run` | Run the agent in the foreground (for testing) | Yes |
| `atglance agent logs [-n 50] [-f]` | Show or follow the agent log | No |

On Windows run them in an elevated PowerShell, without `sudo`.

## 1. Prepare the console

In the console's folder, add two long random values to `.env` (once):

```bash
ATGLANCE_AGENT_GATEWAY_SECRET=$(openssl rand -hex 32)
TSDB_PASSWORD=$(openssl rand -hex 24)
```

Start the console with the Agent Monitoring overlay:

```bash
docker compose -f docker-compose.yml -f docker-compose.agents.yml up -d
```

| Container | What it does |
|---|---|
| `ce-atglance-agent-monitoring` | The Servers pages and the agents API |
| `ce-atglance-agent-gateway` | Takes the agents' connections (`/agent/v1/connect`) |
| `ce-atglance-agent-worker` | Stores what the agents send |
| `ce-atglance-tsdb` | The time series (metrics, check results, heartbeats) |

The installer and the updater keep this overlay once it is in use. Then, in the console:

1. **Site Settings > Plugins > Agent Monitoring > Enable.**
2. **Site Settings > Agents** (super admin), if needed:
   - **Communication:** *Bidirectional* (the console can push configuration and ask servers for details) or
     *Report only*.
   - **Server heartbeat:** interval 60 s, delayed after 90 s, offline after 180 s (defaults).
   - Watched services, notifications and data retention.

## 2. Install the agent on a Linux server

1. Install CLI 3.0 or later ([Install the CLI](INSTALL.md)), for example:

   ```bash
   curl -fsSLO https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/3.1.0/linux/atglance_3.1.0_amd64.deb
   sudo apt install ./atglance_3.1.0_amd64.deb     # RHEL family: sudo rpm -Uvh atglance-3.1.0-1.x86_64.rpm
   atglance version
   ```

2. Log in with a personal API key from **Settings > API keys**, at the address the server reaches:

   ```bash
   sudo atglance login --server http://<console-address>:8002
   ```

3. Register the server, then install and start the agent:

   ```bash
   sudo atglance system register
   sudo atglance agent install
   sudo atglance agent start
   ```

4. Check the connection:

   ```bash
   sudo atglance agent status
   # Service:     running (starts at boot)
   # Connection:  connected
   ```

## Windows Server

Install the CLI from the ZIP ([Install: Windows](INSTALL.md#windows)), then, in an elevated PowerShell:

```powershell
atglance login --server http://<console-address>:8002
atglance system register
atglance agent install      # service AtGlanceAgent: Automatic (Delayed Start), restarts on failure
atglance agent start
atglance agent status
```

Or, on a host that is already registered, let the installer do the last steps: `.\install.ps1 -Agent`.

The service runs as LocalSystem; its recovery actions restart it after 5 s, 10 s and 30 s. On Windows the health
commands (`status`, `service`, `watch`, `export`) read the Service Control Manager, and `config backup`, `list`,
`pull`, `diff`, `restore` and `sync` work on each service's configuration (`<service>.winsvc.conf`). The daily
schedule uses Task Scheduler (`\AtGlance\check`, `\AtGlance\sync`).

Remove the agent with `atglance agent uninstall`, or everything with `.\uninstall.ps1` (`-Purge` deletes only
`config.json`, `state\` and `logs\` in `C:\ProgramData\AtGlance`; the Management Console's files there are kept).

## macOS

The macOS binaries of 3.1.0 are not signed or notarized: remove the quarantine flag so Gatekeeper lets them run.

```bash
curl -fsSLO https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/3.1.0/mac/atglance_3.1.0_darwin_arm64.tar.gz
tar -xzf atglance_3.1.0_darwin_arm64.tar.gz       # darwin_amd64 on an Intel Mac
xattr -d com.apple.quarantine atglance_3.1.0_darwin_arm64/atglance 2>/dev/null
sudo install -m 0755 atglance_3.1.0_darwin_arm64/atglance /usr/local/bin/atglance
sudo atglance login --server https://console.example.com
sudo atglance system register
sudo atglance agent install     # writes /Library/LaunchDaemons/com.atglance.agent.plist
sudo atglance agent start
sudo atglance agent status
```

The launchd job has `RunAtLoad` and `KeepAlive`; `agent stop` unloads it (`launchctl bootout`). In the agent
settings, `watch` takes launchd labels of the system domain (for example `com.openssh.sshd`).

## Collectors and monitoring restart

The agent has five collectors: `system` (CPU, load, memory, swap, processes, uptime), `disk` (per mount),
`network` (per interface), `services` (watched services, and application or system services as set in the
console) and `apps` (app checks from the console: `http`, `tcp`, `tls_cert`, `process`). Each runs on its own.
`sudo atglance agent status` shows each one's state (`ok`, `failed`, `restarting` or `disabled`), its last run,
how often it was restarted and its last error:

```text
Collectors:
  system    ok         last run 2026-11-20 10:15:02
  services  failed     last run 2026-11-20 10:12:31, restarted 1× — service manager unavailable
```

- A failed collector is tried again on its next interval; meanwhile the agent reports itself `degraded`.
- A collector that has not finished a run for 3 of its intervals (at least 90 seconds) is restarted by the
  agent's watchdog, and the console gets a `collector.restarted` event.
- `sudo atglance agent monitoring restart` restarts every collector, `--collector disk` one of them, and
  `--services application` (or `system`, `all`) the service collector, which also reads the service lists again.
  The agent picks this up within 2 seconds and stays connected. The console can do the same (**Restart
  monitoring**).
- When the console turns monitoring off for the server, `agent status` shows `Monitoring: off for this server`:
  the agent stays connected, its collectors idle and it sends nothing, also after a reconnect, until the console
  turns it on again.
- Services whose **Monitor** switch is off in the console go on the agent's ignore list
  (`collectors.services.ignore`) and are never reported, even when they are watched.

## Upgrade the agent

Install the newer package as usual ([UPGRADE-AND-DOWNGRADE.md](UPGRADE-AND-DOWNGRADE.md#upgrade-to-310)), then
`sudo atglance agent restart`. On Windows, `.\install.ps1` of the new ZIP stops and starts the service itself.
Going back to 2.x: remove the agent first ([downgrade to 2.2.0](UPGRADE-AND-DOWNGRADE.md#to-220)).

## Servers without a public IP

Servers do not need a public IP: the agent connects out. If a server cannot reach the console's address at all
(for example private VMs behind a bastion), use the console's **Reverse tunnel** (Remote Tunnel, console 3.0.0).
The console then answers on the server's `127.0.0.1:8002`, and you log in with:

```bash
sudo atglance login --server http://127.0.0.1:8002
```

Guide: [Reverse tunnel](https://atglance.live/docs/tunnel-reverse-ssh).

## Watch your servers

- **Servers** (top bar): every server with heartbeat, uptime, CPU and memory. Tabs for online, offline and
  paused servers. Click a server for details and charts.
- **Service heartbeat:** system and application services of every server, running or stopped.
- **Alerts:** open and recent alerts; acknowledge or resolve them.
- **Requests:** details asked from servers (service status, disk usage, top processes, ports, diagnostics).

## Turn monitoring on or off

| Level | Where | Off means |
|---|---|---|
| The whole console | **Site Settings > Plugins**, or `docker exec ce-atglance-controller php artisan agents:plugin off` | No server is monitored; the Agent Monitoring containers stop |
| One or more servers | **Servers** page, the **Monitoring** switch | Those servers show **Paused**: no reports, no alerts |
| On the server | `sudo atglance agent stop` or `uninstall` | The agent does not run on that server |

History and settings are always kept. `agents:plugin on` and `agents:plugin status` turn it back on and show
each container. While the agent is stopped, the console shows the server as **Delayed**, then **Offline**, and
may alert: to stop a server on purpose without alerts, pause it in the console first.

| I want to | Do this |
|---|---|
| Stop all monitoring for a while | Plugins > Disable, or `agents:plugin off` |
| Stop alerts from one server during maintenance | Its Monitoring switch off; on again afterwards |
| Restart a misbehaving agent | `sudo atglance agent restart` |
| Retire a server | `sudo atglance agent uninstall --purge`, then **Servers > Remove old servers** |
| Bring a server back | `sudo atglance agent install && sudo atglance agent start`, and its Monitoring switch on |

## Troubleshooting

| Problem | Check |
|---|---|
| `agent status` shows *not connected* | The server reaches the console on port 8002: `curl -s -o /dev/null -w '%{http_code}\n' http://<console-address>:8002/api/v1/meta` |
| Server shows **Pending** | Registered, but the agent has not connected: `sudo atglance agent start`, then `sudo atglance agent logs -n 50` |
| Server shows **Paused** | Monitoring is off for that server: turn its Monitoring switch on |
| *Monitoring service unavailable* | `ce-atglance-agent-monitoring` is stopped: `docker ps`, or `docker exec ce-atglance-controller php artisan agents:plugin status` |
| "Agent Monitoring is not included in your licence" | The licence needs the Agent Monitoring feature (**Settings > Licence**) |
| `agent status` shows `Monitoring: off for this server` | The console turned monitoring off for this server: turn it on in the console. The agent stays connected meanwhile |
| A collector shows `failed` | `sudo atglance agent logs -n 50` for the error, then `sudo atglance agent monitoring restart --collector <name>` |
| `Connection: revoked` (exit 3) | The console revoked the agent token. `sudo atglance agent install` asks for a new one and restarts the agent |
| Server re-registered, console closes every session ("agent_id does not match the token") | Fixed in 3.1.0: upgrade, then `sudo atglance agent restart` |
| macOS: "cannot be opened because the developer cannot be verified" | The 3.1.0 binary is unsigned: `sudo xattr -d com.apple.quarantine /usr/local/bin/atglance` |

Guides on the site: [Set up Agent Monitoring](https://atglance.live/docs/agent-monitoring-setup) and
[Turn Agent Monitoring on or off](https://atglance.live/docs/agent-monitoring-on-off).
