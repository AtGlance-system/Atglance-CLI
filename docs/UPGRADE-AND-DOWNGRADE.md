# Upgrade and downgrade

## Upgrade to 3.1.0

Install 3.1.0 over 1.x, 2.x or 3.0 with the same command as a new install ([INSTALL.md](INSTALL.md)). The
login, the system id and key, the service account key, the offline queue and the daily schedule are kept, so
the host does not register again. A 2.x settings file works unchanged: the new `agent` section is optional.

Optional backup first:

```bash
sudo tar -czf /var/backups/atglance-before-3.1.tar.gz /etc/atglance /var/lib/atglance
```

| Installed now | What to do | After the upgrade |
|---|---|---|
| 3.0.x with the agent | Install the 3.1.0 package, then `sudo atglance agent restart` | The agent supports the console's monitoring controls (turn monitoring off per server, ignore single services, **Restart monitoring**) and `atglance agent monitoring restart`. `agent status` lists each collector. |
| 2.0.x, 2.1.x or 2.2.x | Install the 3.1.0 package | Everything works as before. The `agent` commands are new: install the agent when your console runs Management Console 3.0 ([AGENT.md](AGENT.md)). Scripts that read the 2.1 `TYPE` column should use `-o json` (field `category`) or `--type`. |
| 1.x (Python) | Install the 3.1.0 package, then run one console command with sudo | The first console command imports the 1.x settings and keeps the system id and key. The 1.x files stay in place. |
| ARMv6 (Pi 1, Zero, Zero W) | Stay on 2.2.0 | The 32-bit ARM builds of 3.1.0 need ARMv7. |

```bash
# Debian, Ubuntu, Raspberry Pi OS (pick your architecture)
sudo apt install -y ./atglance_3.1.0_amd64.deb && atglance version && sudo atglance check

# RHEL, Rocky, Alma, Fedora
sudo rpm -Uvh atglance-3.1.0-1.x86_64.rpm && atglance version && sudo atglance check

# Other Linux (.tar.gz)
tar -xzf atglance_3.1.0_linux_amd64.tar.gz && sudo install -m 0755 atglance_3.1.0_linux_amd64/atglance /usr/local/bin/atglance && atglance version

# Only if the agent is installed
sudo atglance agent restart && sudo atglance agent status
```

**Windows:** unpack the new ZIP and run `.\install.ps1` again in an elevated PowerShell. A running agent service
is stopped while the file is replaced and started again. **macOS:** install the new binary over
`/usr/local/bin/atglance`, then `sudo atglance agent restart`.

Changes to note in 3.x:

- `atglance version` on a terminal (or with `--full`) prints three lines: the version, `protocol: aacp/1` and
  `platform: <os>/<arch>`. Piped output is still only the version, so scripts that compare it keep working.
- The 32-bit ARM archive is now `atglance_3.1.0_linux_arm.tar.gz` (was `_linux_armhf.tar.gz`), and the `.tar.gz`
  holds the man page as `atglance.1` (not gzipped).
- Package files are in per-OS folders: `packages/3.1.0/linux/`, `windows/`, `mac/`.

### Coming from 1.x

The first console command run with sudo (for example `sudo atglance whoami`) imports the 1.x settings:

```text
note: moved 1.x settings from /home/pi/.config/atglance/config.json to /etc/atglance/config.json (old files left in place)
```

A 1.x URL without a port (for example `http://192.168.1.7`) becomes `http://192.168.1.7:8002`. Confirm with
`sudo atglance check`: the `system` line must show the host as `active`.

The 1.x flags keep working and print the new command: `--show-my-services` becomes `atglance status`,
`--configure` becomes `atglance login`, `--system-register` becomes `atglance system register`. The full list
is in [COMMANDS.md](COMMANDS.md#old-1x-flags).

**Breaking changes from 1.x:**

- `config restore` needs the service name: `atglance config restore <service> <id>`.
- Only root-owned unit files under the systemd unit directories are backed up or restored. Move units linked
  from elsewhere (for example `/opt`) into `/etc/systemd/system/`.
- Console commands need `sudo`.
- The 1.x config flags (`--config-save`, `--config-show`, `--config-import`, `--restore -f`) print a usage
  error and are replaced by the `config` commands.

## Downgrade

To go back, install the older package over the newer one. The package manager needs a flag to accept a lower
version. `/etc/atglance` and `/var/lib/atglance` are kept, so a later upgrade continues where you stopped.

### To 2.2.0

2.x has no agent and runs on Linux only. **Remove the agent first**: its service runs `atglance agent run`,
which 2.2.0 does not know, so systemd would restart it over and over.

```bash
sudo atglance agent uninstall          # keeps the agent token and buffer; --purge deletes them too

# Debian, Ubuntu, Raspberry Pi OS (also the package for ARMv6 boards)
curl -fsSLO https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/2.2.0/atglance_2.2.0_amd64.deb
sudo apt install -y --allow-downgrades ./atglance_2.2.0_amd64.deb && atglance version

# RHEL, Rocky, Alma, Fedora
curl -fsSLO https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/2.2.0/atglance-2.2.0-1.x86_64.rpm
sudo rpm -Uvh --oldpackage atglance-2.2.0-1.x86_64.rpm && atglance version

# Other Linux (.tar.gz)
curl -fsSLO https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/2.2.0/atglance_2.2.0_linux_amd64.tar.gz
tar -xzf atglance_2.2.0_linux_amd64.tar.gz && sudo install -m 0755 atglance_2.2.0_linux_amd64/atglance /usr/local/bin/atglance && atglance version
```

The host keeps its login, system id and key, service account key, queue and schedule.

| Not in 2.2.0 | Effect after going back |
|---|---|
| The agent (`atglance agent ...`) | Unknown command (exit 2). The server shows **Delayed**, then **Offline** in Agent Monitoring: pause it there (Monitoring switch off) or remove it, so it does not alert. |
| Monitoring controls, `agent monitoring restart` | Gone with the agent. |
| Windows and macOS | No 2.x build. On Windows uninstall with `.\uninstall.ps1` (`-Purge` removes the atglance settings) instead of downgrading. |
| The `agent` section in `/etc/atglance/config.json` | Ignored by 2.2.0. A `login` on 2.2.0 rewrites the file and may drop it; a later 3.x `agent install` writes what it needs again. |

### To 2.1.0 (ARM only)

Only `atglance_2.1.0_arm64.deb` and `atglance_2.1.0_armhf.deb` are published. On other systems go back to 2.2.0
or 2.0.0. From 3.x, remove the agent first (`sudo atglance agent uninstall`).

```bash
curl -fsSLO https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/2.1.0/atglance_2.1.0_arm64.deb
sudo apt install -y --allow-downgrades ./atglance_2.1.0_arm64.deb && atglance version
```

2.1.0 shows the service type in one `TYPE` column, without the sections and `--type` of 2.2.0.

### To 2.0.0

From 3.x, remove the agent first (`sudo atglance agent uninstall`), as for [2.2.0](#to-220). The host keeps its
login, system id and key, service account key, queue and schedule.

```bash
# Debian, Ubuntu, Raspberry Pi OS
curl -fsSLO https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/2.0.0/atglance_2.0.0_amd64.deb
sudo apt install -y --allow-downgrades ./atglance_2.0.0_amd64.deb && atglance version

# RHEL, Rocky, Alma, Fedora
curl -fsSLO https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/2.0.0/atglance-2.0.0-1.x86_64.rpm
sudo rpm -Uvh --oldpackage atglance-2.0.0-1.x86_64.rpm && atglance version
```

| Not in 2.0.0 | Effect after going back |
|---|---|
| Service type and `--type` | One table without sections; `--type` is an unknown flag (exit 2). Backups no longer send the type, so the console decides it from the service name. |
| Login to a new address of the same console | 2.0.0 moves the system aside and asks you to register again. Change the console URL only on 2.2.0 or later. |

### To 1.x

1.2 is a `.deb` for Debian and Ubuntu only and needs Python 3.8+.

```bash
curl -fsSLO https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/1.2/atglance_1.2.deb
sudo atglance agent uninstall             # from 3.x only, if the agent is installed
sudo atglance schedule disable && sudo apt install -y --allow-downgrades ./atglance_1.2.deb && atglance --version && atglance --validate
```

Before going back to 1.x:

- 1.x reads its settings from `~/.config/atglance/config.json` of the sudo user and the system key from
  `atgla_validation_hash` in `/etc/environment`. Hosts that started on 1.x still have both.
- A host first registered by 2.x has neither: run `atglance --configure`, then register again with 1.x.
- 1.x has no service accounts, daily schedule or offline queue, so turn the schedule off before you downgrade.
- A server on a console older than API v1 should stay on 1.2 for config backups.

## What changed since 1.x

Version 2 is a rewrite in Go. It replaces the 1.x Python CLI and installs over it.

| | 1.2 | 2.x |
|---|---|---|
| Built with | Python 3 | Go, one static binary |
| Dependencies | Python 3 (about 18–23 MB) | none |
| Packages | one `.deb` | `.deb` (amd64, arm64, armhf), `.rpm` (x86_64, aarch64), `.tar.gz` |
| Distributions | Ubuntu / Debian with Python | any Linux with systemd |
| Console connection | fixed ports 8002 / 8000 | one console URL, API v1; older consoles still work for login and system commands |
| Commands | many flags (`--app X --config-save`) | clear subcommands (`config backup X`); 1.x flags still work |
| Settings | `~/.config/atglance`, readable by other users | `/etc/atglance` and `/var/lib/atglance`, root only |

Measured with 2.0.0 on a Raspberry Pi (armv7, 108 services). 2.2.0 on the same kind of Pi: `status` 0.15–0.19 s
CPU, about 7 MB memory.

| Command | 1.2 | 2.x |
|---|---|---|
| `status` (was `--show-my-services`) | 3.45 s CPU, 225 processes | 0.14 s, no extra processes |
| `service ssh` (was `--app`) | 8.5 s | 0.03 s |
| `export` | 8.8 s | 0.14 s |
| `watch`, 30 seconds | 10.8 s (36% of a core) | 0.28 s (about 1%) |
| `version` | 0.64 s | under 0.01 s |
| Memory | 17–24 MB | under 8 MB |
| Cost when not running | 0 | 0 (no daemon) |

Details per release: [CHANGELOG.md](../CHANGELOG.md).
