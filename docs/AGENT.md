# CLI agent and Agent Monitoring

From CLI **3.0**, `atglance` includes an agent. The agent keeps **one outbound, encrypted connection** to the
console, so the server shows live in the console's **Agent Monitoring**: heartbeat, CPU, memory, disk, uptime,
the state of system and application services, events and alerts. No inbound port is opened on the server.

It runs on Linux (systemd), Windows Server (service `AtGlanceAgent`) and macOS (launchd). It starts at boot and
reconnects by itself after a network or console restart.

> Agent Monitoring needs **Management Console 3.0** or later and a licence that includes **Agent Monitoring**
> (Premium Features, or a custom licence). The current public console release (2.4.0) does not include it.
>
> **CLI 3.0 is not published in this repository yet.** The current release here is 2.2.0, which has no
> `agent` commands. This page describes the agent for when the 3.0 packages are added to [packages](../packages).

## Agent commands

| Command | Purpose | sudo |
|---|---|---|
| `atglance agent install` | Install the agent as a system service | Yes |
| `atglance agent uninstall [--purge]` | Remove the service (`--purge`: also delete its local data) | Yes |
| `atglance agent start` / `stop` / `restart` | Control the agent service | Yes |
| `atglance agent status [-o json]` | Service and connection state | No |
| `atglance agent run` | Run the agent in the foreground (for testing) | Yes |
| `atglance agent logs [-n 50] [-f]` | Show or follow the agent log | No |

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
   sudo apt install ./atglance_3.1.0_amd64.deb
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

In an elevated PowerShell, after `atglance login` and `atglance system register`:

```powershell
atglance agent install      # service AtGlanceAgent: Automatic (Delayed Start), restarts on failure
atglance agent start
atglance agent status
```

On Windows the health commands (`status`, `service`, `watch`, `export`) read the Service Control Manager.
`config backup`, `restore`, `diff` and `sync` work on systemd unit files, so they are Linux only.

## macOS

```bash
sudo install -m 0755 atglance_3.0.0_darwin_arm64 /usr/local/bin/atglance
sudo atglance login --server https://console.example.com
sudo atglance system register
sudo atglance agent install     # writes /Library/LaunchDaemons/com.atglance.agent.plist
sudo atglance agent start
```

## Servers without a public IP

Servers do not need a public IP: the agent connects out. If a server cannot reach the console's address at all
(for example private VMs behind a bastion), use the console's **Reverse tunnel** (Remote Tunnel, console 3.0).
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

Guides on the site: [Set up Agent Monitoring](https://atglance.live/docs/agent-monitoring-setup) and
[Turn Agent Monitoring on or off](https://atglance.live/docs/agent-monitoring-on-off).
