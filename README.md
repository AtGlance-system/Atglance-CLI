# AtGlance CLI

`atglance` shows the health of every service on a server and connects the server to the
[AtGlance Management Console](https://github.com/AtGlance-system/atGlance).

- **Health on its own:** which services run, how long they have been up, which ports they listen on, and
  whether they logged errors or warnings in the last 24 hours. No console, no account, no sudo.
- **With a console:** register the server, back up every service's configuration as a version, compare and
  restore versions safely, and run a daily check and sync.
- **Agent (from 3.0):** the server shows live in the console's **Agent Monitoring** (heartbeat, CPU, memory,
  disk, services, alerts) over one outbound encrypted WebSocket (WSS) connection. No inbound port is opened.

One static binary of about 3 MB, written in Go, for **Linux, Windows and macOS**. No Python, no libraries.
Without the agent it runs no daemon, opens no ports and uses no resources when it is not running.

**Current release: 3.1.0** (2026-11-30). Packages for every release are in [`packages/`](packages):
3.1.0 for [Linux](packages/3.1.0/linux), [Windows](packages/3.1.0/windows) and [macOS](packages/3.1.0/mac)
([what each file is](packages/3.1.0/README.md)).

![atglance status: application and system services with state, uptime, ports and health](https://atglance.live/screenshots/cli/cli-status.png)

## Install

The same commands install a new host and update an existing one (1.x, 2.x or 3.0). The host keeps its login
and system, so it does not register again.

### Linux

Find your CPU with `uname -m` (or `dpkg --print-architecture` on Debian and Ubuntu), then run the lines for
your system.

```bash
# Debian, Ubuntu, Raspberry Pi OS (replace amd64 with arm64 or armhf if needed)
curl -fsSLO https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/3.1.0/linux/atglance_3.1.0_amd64.deb
sudo apt install -y ./atglance_3.1.0_amd64.deb

# RHEL, Rocky, AlmaLinux, CentOS Stream, Fedora, Amazon Linux 2023, openSUSE (replace x86_64 with aarch64 or armv7hl)
curl -fsSLO https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/3.1.0/linux/atglance-3.1.0-1.x86_64.rpm
sudo rpm -Uvh atglance-3.1.0-1.x86_64.rpm

# Any other Linux with systemd (replace amd64 with arm64 or arm if needed)
curl -fsSLO https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/3.1.0/linux/atglance_3.1.0_linux_amd64.tar.gz
tar -xzf atglance_3.1.0_linux_amd64.tar.gz
sudo install -m 0755 atglance_3.1.0_linux_amd64/atglance /usr/local/bin/atglance

atglance version
```

The 32-bit ARM builds (`armhf`, `armv7hl`, `linux_arm`) run on ARMv6 and ARMv7: Raspberry Pi 1, Zero and Zero W
(`armv6l`) as well as Pi 2, 3, 4, 5 and Zero 2 W on a 32-bit OS.

### Windows

In an elevated PowerShell (Run as administrator). Use `windows_arm64` on Windows on ARM.

```powershell
Invoke-WebRequest -UseBasicParsing -OutFile atglance_3.1.0_windows_amd64.zip `
  https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/3.1.0/windows/atglance_3.1.0_windows_amd64.zip
Expand-Archive .\atglance_3.1.0_windows_amd64.zip -DestinationPath .\atglance-3.1.0
cd .\atglance-3.1.0
.\install.ps1          # to C:\Program Files\AtGlance, on the system PATH; -Agent also installs the agent service
```

Open a new terminal, then `atglance version`. Remove it with `.\uninstall.ps1` (`-Purge` also deletes the
atglance settings, state and logs in `C:\ProgramData\AtGlance`; other files there are kept).

### macOS

Use `darwin_arm64` on Apple silicon and `darwin_amd64` on Intel. The binary is not signed or notarized, so
remove the quarantine flag before you run it.

```bash
curl -fsSLO https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/3.1.0/mac/atglance_3.1.0_darwin_arm64.tar.gz
tar -xzf atglance_3.1.0_darwin_arm64.tar.gz
xattr -d com.apple.quarantine atglance_3.1.0_darwin_arm64/atglance 2>/dev/null
sudo install -m 0755 atglance_3.1.0_darwin_arm64/atglance /usr/local/bin/atglance
atglance version
```

On macOS the CLI is for the agent and the console commands; the health and backup commands need systemd
(Linux) or the Windows Service Control Manager.

Check the download first: [checksums](docs/INSTALL.md#check-the-download). Which package fits which system:
[docs/INSTALL.md](docs/INSTALL.md).

## First commands

```bash
atglance status                # running and failed services
atglance service nginx         # one service in detail
atglance watch                 # live view, Ctrl+C to stop
```

## Connect the server to your console

You need the console address and a personal API key from the console (**Settings > API keys**, starts with
`atgla-`). No console yet? [Install the Management Console](https://github.com/AtGlance-system/atGlance).

```bash
sudo atglance login --server http://<console>:8002   # or the console's HTTPS address; your API key, hidden
sudo atglance system register                         # the server joins the console with its own system key
sudo atglance config backup --all && sudo atglance check
```

Then, with a service account key (`atgsa-`), a daily check and sync: `sudo atglance schedule enable`.
Step by step: [docs/WORKFLOWS.md](docs/WORKFLOWS.md). On Windows, run the same commands without `sudo` in an
elevated PowerShell.

## Live monitoring with the agent

With **Management Console 3.0.0** and Agent Monitoring turned on, install the agent on the registered server:

```bash
sudo atglance agent install       # systemd, Windows service or launchd, starts at boot
sudo atglance agent start
sudo atglance agent status        # Service: running, Connection: connected
```

| Command | What it does |
|---|---|
| `atglance agent install` / `uninstall [--purge]` | Add or remove the agent service |
| `atglance agent start` / `stop` / `restart` | Control the agent service |
| `atglance agent status [-o json]` | Service, connection, collectors, and whether the console turned monitoring off |
| `atglance agent logs [-n 50] [-f]` | Print or follow the agent log |
| `atglance agent monitoring restart [--collector NAME \| --services system\|application\|all]` | Restart the collectors without restarting the agent |
| `atglance agent run` | Run the agent in the foreground (testing) |

The agent connects out over WSS and opens no port. Console setup and every OS: [docs/AGENT.md](docs/AGENT.md).

## Features

| Feature | What it does | Commands |
|---|---|---|
| Health | Every running or failed service: state, uptime, ports, health. Application services first, then system services. Exit code 3 when a service is Failed or Restarting. Linux (systemd) and Windows (Service Control Manager). | `status`, `watch` |
| Service detail | Type, unit file or program, main PID, restarts, ports, errors and warnings in the last 24 hours | `service <name>` |
| JSON | Every loaded service as JSON, with an optional log summary | `export`, `status -o json` |
| Registration | Log in with a personal key, then register; the server keeps its own key, root only | `login`, `whoami`, `logout`, `system ...` |
| Config backups | Every change to every unit file (on Windows: each service's configuration), versioned in the console; unchanged files skipped; offline queue | `sync`, `config backup`, `list`, `pull`, `diff` |
| Safe restore | Diff, confirm, copy of the live file, restart, rollback on failure, SSH lock-out guard | `config restore` |
| Health check | Settings, console, key, clock, system, systemd, journal, queue, key expiry, schedule | `check` (alias `doctor`) |
| Daily schedule | Check around 06:00 and sync at night, with a service account key: cron on Linux, Task Scheduler on Windows | `schedule enable` |
| Security log | Failed, successful and locked force actions, for organisation admins | `security events`, `lockouts` |
| Agent (3.0+) | Live heartbeat, metrics, services and app checks in the console's Agent Monitoring; outbound WSS, no open ports; Linux, Windows, macOS | `agent ...` |
| Monitoring controls (3.1+) | The console turns monitoring off per server or ignores single services; collectors restart on their own or on request | `agent monitoring restart`, `agent status` |
| Moves from 1.x | Settings imported, system id and key kept, old flags still work | automatic |

## Documentation

| Guide | Contents |
|---|---|
| [Install](docs/INSTALL.md) | Packages for Linux, Windows and macOS, checksums, install, register, remove |
| [Upgrade and downgrade](docs/UPGRADE-AND-DOWNGRADE.md) | From 1.x, 2.x or 3.0 to 3.1.0; back to 2.2.0, 2.0.0 or 1.2; breaking changes |
| [Workflows](docs/WORKFLOWS.md) | Connect a server, scripts and monitoring, backup and restore, schedule, switch console |
| [Commands](docs/COMMANDS.md) | Every command and option, health states, exit codes, environment variables, 1.x flags |
| [Agent](docs/AGENT.md) | The agent (CLI 3.0 and later) for the console's Agent Monitoring (Linux, Windows, macOS) |
| [Troubleshooting](docs/TROUBLESHOOTING.md) | What `atglance check` says and how to fix it, common errors |
| [Changelog](CHANGELOG.md) | What changed in each release |

The same guides are in the **[wiki](https://github.com/AtGlance-system/Atglance-CLI/wiki)**, with a [Releases](https://github.com/AtGlance-system/Atglance-CLI/wiki/Releases) page of every package and its SHA-256.

The full manual is installed with the package: `man atglance`. Online: [atglance.live/cli](https://atglance.live/cli)
and the [CLI reference](https://atglance.live/docs/cli). Console wiki:
[github.com/AtGlance-system/atGlance/wiki](https://github.com/AtGlance-system/atGlance/wiki).

## Releases in this repository

| Version | Packages | Needs |
|---|---|---|
| [3.1.0](packages/3.1.0) (current, 2026-11-30) | [linux](packages/3.1.0/linux): `.deb` amd64, arm64, armhf; `.rpm` x86_64, aarch64, armv7hl; `.tar.gz` amd64, arm64, arm. [windows](packages/3.1.0/windows): `.zip` amd64, arm64. [mac](packages/3.1.0/mac): `.tar.gz` amd64, arm64 | Linux with systemd 230+ (also ARMv6); Windows Server 2019+ or Windows 10/11; macOS 13+ |
| [2.2.0](packages/2.2.0) | `.deb` amd64, arm64, armhf; `.rpm` x86_64, aarch64; `.tar.gz` amd64, arm64, armhf | Linux with systemd 230+ (also ARMv6) |
| [2.1.0](packages/2.1.0) | `.deb` arm64, armhf only | Linux with systemd 230+ |
| [2.0.0](packages/2.0.0) | the same set as 2.2.0 | Linux with systemd 230+ |
| [1.2](packages/1.2) (legacy) | one `.deb` for all architectures | Debian or Ubuntu with Python 3.8+ |

Each folder has a `SHA256SUMS` file (3.1.0: one per OS folder and one for all files). Going back to an older
release:
[docs/UPGRADE-AND-DOWNGRADE.md](docs/UPGRADE-AND-DOWNGRADE.md#downgrade).

## Requirements

- **Linux** with systemd 230 or newer (kernel 3.2+), on x86_64, aarch64 or 32-bit ARM (ARMv6 and ARMv7). No Python or other packages.
- **Windows** Server 2019 or later, or Windows 10/11, on amd64 or arm64.
- **macOS** 13 or later, Intel or Apple silicon: the agent and the console commands.
- Root or sudo (on Windows an elevated prompt) for the console and agent commands. `status`, `service`,
  `export` and `watch` run without root.
- For the console commands: a Management Console reachable from the host, usually on the CLI gateway port
  **8002**. Console 2.0+ has API v1. Service accounts, key checks and scheduled runs need console 2.1.2.
- For the agent: **Management Console 3.0.0** (images `atglance/ce-atglance-*:3.0.0`) with Agent Monitoring and a
  licence that includes it. A 2.x settings file works unchanged.
- FreeBSD is not supported.

## Support

- Known problems: [atglance.live/known-problems](https://atglance.live/known-problems)
- Contact: [atglance.live/contact](https://atglance.live/contact)

## Licence

MIT. See [LICENSE](LICENSE).
