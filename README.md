# AtGlance CLI

`atglance` shows the health of every systemd service on a Linux server and connects the server to the
[AtGlance Management Console](https://github.com/AtGlance-system/atGlance).

- **Health on its own:** which services run, how long they have been up, which ports they listen on, and
  whether they logged errors or warnings in the last 24 hours. No console, no account, no sudo.
- **With a console:** register the server, back up every service's unit file as a version, compare and
  restore versions safely, and run a daily check and sync.

One static binary of about 3 MB, written in Go. No Python, no libraries, no daemon, no open ports. It uses
no resources when it is not running.

**Current release: 2.2.0** (2026-11-10). Packages for every release are in [`packages/`](packages).

![atglance status: application and system services with state, uptime, ports and health](https://atglance.live/screenshots/cli/cli-status.png)

## Install

Find your CPU with `uname -m` (or `dpkg --print-architecture` on Debian and Ubuntu), then run the lines for
your system. The same commands install a new host and update an existing one.

```bash
# Debian, Ubuntu, Raspberry Pi OS (replace amd64 with arm64 or armhf if needed)
curl -fsSLO https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/2.2.0/atglance_2.2.0_amd64.deb
sudo apt install -y ./atglance_2.2.0_amd64.deb

# RHEL, Rocky, AlmaLinux, CentOS Stream, Fedora, Amazon Linux 2023, openSUSE (replace x86_64 with aarch64 if needed)
curl -fsSLO https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/2.2.0/atglance-2.2.0-1.x86_64.rpm
sudo dnf install -y ./atglance-2.2.0-1.x86_64.rpm

# Any other Linux with systemd (replace amd64 with arm64 or armhf if needed)
curl -fsSLO https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/2.2.0/atglance_2.2.0_linux_amd64.tar.gz
tar -xzf atglance_2.2.0_linux_amd64.tar.gz
sudo install -m 0755 atglance_2.2.0_linux_amd64/atglance /usr/local/bin/atglance

atglance version
```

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
sudo atglance login                          # console URL (port 8002 or HTTPS) and your API key, hidden
sudo atglance system register                # the server joins the console with its own system key
sudo atglance config backup --all && sudo atglance check
```

Then, with a service account key (`atgsa-`), a daily check and sync: `sudo atglance schedule enable`.
Step by step: [docs/WORKFLOWS.md](docs/WORKFLOWS.md).

## Features

| Feature | What it does | Commands |
|---|---|---|
| Health | Every running or failed service: state, uptime, ports, health. Application services first, then system services. Exit code 3 when a service is Failed or Restarting. | `status`, `watch` |
| Service detail | Type, unit file, main PID, restarts, ports, errors and warnings in the last 24 hours | `service <name>` |
| JSON | Every loaded service as JSON, with an optional log summary | `export`, `status -o json` |
| Registration | Log in with a personal key, then register; the server keeps its own key, root only | `login`, `whoami`, `logout`, `system ...` |
| Config backups | Every change to every unit file, versioned in the console; unchanged files skipped; offline queue | `sync`, `config backup`, `list`, `pull`, `diff` |
| Safe restore | Diff, confirm, copy of the live file, restart, rollback on failure, SSH lock-out guard | `config restore` |
| Health check | Settings, console, key, clock, system, systemd, journal, queue, key expiry, schedule | `check` (alias `doctor`) |
| Daily schedule | Check around 06:00 and sync at night from cron, with a service account key | `schedule enable` |
| Security log | Failed, successful and locked force actions, for organisation admins | `security events`, `lockouts` |
| Moves from 1.x | Settings imported, system id and key kept, old flags still work | automatic |

## Documentation

| Guide | Contents |
|---|---|
| [Install](docs/INSTALL.md) | Packages per system, checksums, install, register, remove |
| [Upgrade and downgrade](docs/UPGRADE-AND-DOWNGRADE.md) | From 1.x, 2.0 or 2.1 to 2.2.0; back to 2.0.0 or 1.2; breaking changes |
| [Workflows](docs/WORKFLOWS.md) | Connect a server, scripts and monitoring, backup and restore, schedule, switch console |
| [Commands](docs/COMMANDS.md) | Every command and option, health states, exit codes, environment variables, 1.x flags |
| [Agent](docs/AGENT.md) | The agent of CLI 3.0 for the console's Agent Monitoring (Linux, Windows Server, macOS) |
| [Troubleshooting](docs/TROUBLESHOOTING.md) | What `atglance check` says and how to fix it, common errors |
| [Changelog](CHANGELOG.md) | What changed in each release |

The same guides are in the **[wiki](https://github.com/AtGlance-system/Atglance-CLI/wiki)**, with a [Releases](https://github.com/AtGlance-system/Atglance-CLI/wiki/Releases) page of every package and its SHA-256.

The full manual is installed with the package: `man atglance`. Online: [atglance.live/cli](https://atglance.live/cli)
and the [CLI reference](https://atglance.live/docs/cli). Console wiki:
[github.com/AtGlance-system/atGlance/wiki](https://github.com/AtGlance-system/atGlance/wiki).

## Releases in this repository

| Version | Packages | Needs |
|---|---|---|
| [2.2.0](packages/2.2.0) (current, 2026-11-10) | `.deb` amd64, arm64, armhf; `.rpm` x86_64, aarch64; `.tar.gz` amd64, arm64, armhf | Linux with systemd 230+ |
| [2.1.0](packages/2.1.0) | `.deb` arm64, armhf only | Linux with systemd 230+ |
| [2.0.0](packages/2.0.0) | the same set as 2.2.0 | Linux with systemd 230+ |
| [1.2](packages/1.2) (legacy) | one `.deb` for all architectures | Debian or Ubuntu with Python 3.8+ |

Each folder has a `SHA256SUMS` file. Going back to an older release:
[docs/UPGRADE-AND-DOWNGRADE.md](docs/UPGRADE-AND-DOWNGRADE.md#downgrade).

## Requirements

- Linux with systemd 230 or newer (kernel 3.2+). No Python or other packages.
- Root or sudo for the console commands. `status`, `service`, `export` and `watch` run without root.
- For the console commands: a Management Console reachable from the host, usually on the CLI gateway port
  **8002**. Console 2.0+ has API v1. Service accounts, key checks and scheduled runs need console 2.1.2.
- macOS, Windows and FreeBSD are not supported by 2.2.0. The agent of CLI 3.0 adds Windows Server and macOS.

## Support

- Known problems: [atglance.live/known-problems](https://atglance.live/known-problems)
- Contact: [atglance.live/contact](https://atglance.live/contact)

## Licence

MIT. See [LICENSE](LICENSE).
