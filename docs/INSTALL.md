# Install the CLI

Version **3.1.0** is one binary with no dependencies, for Linux (systemd), Windows and macOS. The Linux packages
install `/usr/bin/atglance`, the man page (`man atglance`) and bash completion. Nothing runs in the background
until you install the agent (`atglance agent install`) or turn on the daily schedule (`atglance schedule enable`).

The 3.1.0 files are in one folder per operating system:

```text
https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/3.1.0/linux/<file>
https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/3.1.0/windows/<file>
https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/3.1.0/mac/<file>
```

Older releases (2.2.0 and earlier) keep every file in `packages/<version>/<file>`. What each 3.1.0 file holds:
[packages/3.1.0](../packages/3.1.0/README.md).

## Which package?

Find your CPU with `uname -m` on Linux and macOS, `dpkg --print-architecture` on Debian and Ubuntu, or
`$env:PROCESSOR_ARCHITECTURE` in PowerShell.

| System | CPU | Package |
|---|---|---|
| Ubuntu 20.04+, Debian 11/12/13, Linux Mint, Pop!_OS, WSL Ubuntu (64-bit PC or server) | x86_64 | `linux/atglance_3.1.0_amd64.deb` |
| Ubuntu / Debian on 64-bit ARM (AWS Graviton, Ampere, Raspberry Pi OS 64-bit) | aarch64 | `linux/atglance_3.1.0_arm64.deb` |
| Raspberry Pi OS 32-bit (Pi 1, Zero, Zero W, Pi 2, 3, 4, 5, Zero 2 W); Debian/Ubuntu armhf | armv6l, armv7l | `linux/atglance_3.1.0_armhf.deb` |
| RHEL 8/9, Rocky, AlmaLinux, CentOS Stream, Fedora, Amazon Linux 2023, openSUSE (64-bit) | x86_64 | `linux/atglance-3.1.0-1.x86_64.rpm` |
| RHEL / Rocky / Alma / Fedora / Amazon Linux on 64-bit ARM (Graviton, Ampere) | aarch64 | `linux/atglance-3.1.0-1.aarch64.rpm` |
| RPM distribution on 32-bit ARM | armv7l | `linux/atglance-3.1.0-1.armv7hl.rpm` |
| Other Linux with systemd (Arch, Gentoo, NixOS, custom images) | x86_64 | `linux/atglance_3.1.0_linux_amd64.tar.gz` |
| Other Linux with systemd | aarch64 | `linux/atglance_3.1.0_linux_arm64.tar.gz` |
| Other Linux with systemd | armv6l, armv7l | `linux/atglance_3.1.0_linux_arm.tar.gz` |
| Alpine, Devuan (no systemd) | any | `.tar.gz`: installs, but the health commands need systemd |
| Windows Server 2019+, Windows 10/11 | AMD64 | `windows/atglance_3.1.0_windows_amd64.zip` |
| Windows on ARM | ARM64 | `windows/atglance_3.1.0_windows_arm64.zip` |
| macOS 13+ on Intel | x86_64 | `mac/atglance_3.1.0_darwin_amd64.tar.gz` |
| macOS 13+ on Apple silicon | arm64 | `mac/atglance_3.1.0_darwin_arm64.tar.gz` |
| FreeBSD | | not supported |

What works where:

| | Linux | Windows | macOS |
|---|---|---|---|
| Health commands (`status`, `service`, `watch`, `export`) | yes (systemd) | yes (Service Control Manager) | no |
| Console commands (`login`, `whoami`, `check`, `system ...`) | yes | yes | yes |
| Config backup, restore and `sync` | unit files | each service's configuration | no |
| Daily schedule | cron | Task Scheduler | no |
| Agent | systemd service | Windows service `AtGlanceAgent` | launchd daemon |

## Debian, Ubuntu, Raspberry Pi OS

For Ubuntu 20.04+, Debian 11+ and Raspberry Pi OS. Replace `amd64` with `arm64` or `armhf` if needed.
The same command installs or updates.

```bash
curl -fsSLO https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/3.1.0/linux/atglance_3.1.0_amd64.deb
sudo apt install -y ./atglance_3.1.0_amd64.deb
atglance version
```

## RHEL, Rocky, AlmaLinux, Fedora, Amazon Linux, openSUSE

For RHEL 8/9, Rocky, AlmaLinux, CentOS Stream, Fedora, Amazon Linux 2023 and openSUSE. Replace `x86_64`
with `aarch64` or `armv7hl` if needed.

```bash
curl -fsSLO https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/3.1.0/linux/atglance-3.1.0-1.x86_64.rpm
sudo rpm -Uvh atglance-3.1.0-1.x86_64.rpm      # or: sudo dnf install -y ./atglance-3.1.0-1.x86_64.rpm
atglance version
```

## Any other Linux (binary archive)

For any other Linux with systemd. Unpack and copy one binary. Replace `amd64` with `arm64` or `arm` if needed.

```bash
curl -fsSLO https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/3.1.0/linux/atglance_3.1.0_linux_amd64.tar.gz
tar -xzf atglance_3.1.0_linux_amd64.tar.gz
sudo install -m 0755 atglance_3.1.0_linux_amd64/atglance /usr/local/bin/atglance
atglance version
```

The archive also holds the man page (`atglance.1`), bash completion (`atglance.bash`), `LICENSE` and `README.md`.
To install the man page: `sudo install -m 0644 atglance_3.1.0_linux_amd64/atglance.1 /usr/local/share/man/man1/`.

## Windows

The ZIP holds `atglance.exe`, `install.ps1`, `uninstall.ps1`, the PowerShell completion `atglance.ps1`,
`LICENSE` and `README.md`. Run these in an **elevated** PowerShell (Run as administrator). Use
`windows_arm64` on Windows on ARM.

```powershell
Invoke-WebRequest -UseBasicParsing -OutFile atglance_3.1.0_windows_amd64.zip `
  https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/3.1.0/windows/atglance_3.1.0_windows_amd64.zip
Expand-Archive .\atglance_3.1.0_windows_amd64.zip -DestinationPath .\atglance-3.1.0
cd .\atglance-3.1.0
.\install.ps1
```

| `install.ps1` option | Effect |
|---|---|
| (none) | Copies `atglance.exe` to `C:\Program Files\AtGlance` and adds that folder to the system PATH (once) |
| `-Agent` | Also runs `atglance agent install` and `agent start`. The host must be registered first |
| `-Completion` | Adds tab completion to your PowerShell profile |

Open a new terminal so the PATH change applies, then `atglance version`. Running `install.ps1` again upgrades:
a running agent service is stopped while the file is replaced and started again. Settings and state in
`C:\ProgramData\AtGlance` are kept. If the execution policy blocks the script, run
`Set-ExecutionPolicy -Scope Process Bypass` in the same window first.

On Windows, "sudo" in these guides means an elevated prompt: run `atglance login`, `atglance system register`
and the other console commands in an elevated PowerShell. Settings: `C:\ProgramData\AtGlance\config.json`;
identity, token and agent buffer: `C:\ProgramData\AtGlance\state\`; logs: `C:\ProgramData\AtGlance\logs\`
(readable only by SYSTEM and Administrators).

## macOS

Use `darwin_arm64` on Apple silicon, `darwin_amd64` on Intel.

```bash
curl -fsSLO https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/3.1.0/mac/atglance_3.1.0_darwin_arm64.tar.gz
tar -xzf atglance_3.1.0_darwin_arm64.tar.gz
xattr -d com.apple.quarantine atglance_3.1.0_darwin_arm64/atglance 2>/dev/null
sudo install -m 0755 atglance_3.1.0_darwin_arm64/atglance /usr/local/bin/atglance
atglance version
```

The 3.1.0 macOS binaries are **not signed and not notarized**. Gatekeeper may refuse to open them
("cannot be opened because the developer cannot be verified"). Removing the quarantine flag
(`xattr -d com.apple.quarantine`, also possible on `/usr/local/bin/atglance` with sudo) lets it run. Check the
SHA-256 first.

On macOS use the CLI for the agent and the console commands; see [AGENT.md](AGENT.md#macos).

## Check the download

Compare the SHA-256 of your download before installing. Each OS folder has its own `SHA256SUMS`;
`packages/3.1.0/SHA256SUMS` lists all 13 files with their folder (`linux/...`, `windows/...`, `mac/...`).

**Linux:**

```bash
curl -fsSLO https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/3.1.0/linux/SHA256SUMS
sha256sum -c SHA256SUMS --ignore-missing
```

**macOS:**

```bash
curl -fsSLO https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/3.1.0/mac/SHA256SUMS
grep darwin_arm64 SHA256SUMS | shasum -a 256 -c
```

**Windows (PowerShell):** compare the hash with the table below (PowerShell prints it in upper case).

```powershell
(Get-FileHash .\atglance_3.1.0_windows_amd64.zip -Algorithm SHA256).Hash.ToLower()
```

| Package | SHA-256 |
|---|---|
| `linux/atglance_3.1.0_amd64.deb` | `6612537a46601a9969b1c4e2c75de714c8869792ff9bfb1051c327b4f06703fc` |
| `linux/atglance_3.1.0_arm64.deb` | `a1ab21d2f9c7318bfffce8b21229e2385c81f40fe90d34791cf4197a92fbac2d` |
| `linux/atglance_3.1.0_armhf.deb` | `cf061a263d1a0bc264f30ebcf3cf61284cae0a993570b59da67fcb21fe5f41e1` |
| `linux/atglance-3.1.0-1.x86_64.rpm` | `0d4d8cd5b70546d8450c1d759de1ef8e6ad1b2287fd433c4645979823ad53a7a` |
| `linux/atglance-3.1.0-1.aarch64.rpm` | `e73313c29a6a3d960a641bc4b8159e2b7e485c7ca4e2a7c9e9a3410cc895af02` |
| `linux/atglance-3.1.0-1.armv7hl.rpm` | `0182d0bf7531676af1a6ee56388e8d24bb74b613515b664e3b64bde8f8c96e0d` |
| `linux/atglance_3.1.0_linux_amd64.tar.gz` | `d8584fab5d44fbf1b7d68833d08d250e67817f88b9fdf4eee6bdbd984ffac8bb` |
| `linux/atglance_3.1.0_linux_arm64.tar.gz` | `c3cfad25c020d5beca7bd20a404751ac99e2941c27ed0d0af3f64c74adf0c63c` |
| `linux/atglance_3.1.0_linux_arm.tar.gz` | `a2d3d773500f6bf33532dc04a7f6b58922681804c2b0a6d2999721a2581f0ccc` |
| `windows/atglance_3.1.0_windows_amd64.zip` | `9811efa27376c7950faa766e6fedaa968dda5dff695f581ef14805f4d593b861` |
| `windows/atglance_3.1.0_windows_arm64.zip` | `ea8f9b247b6887f5e4d46c5ef8e1a7a99b92bd307bddf70c5d1e80ab69efef34` |
| `mac/atglance_3.1.0_darwin_amd64.tar.gz` | `0b5c5cc201aac5f42c3c1e9e1cf05a73d1a4df3104a01bf1ce5eba4cf81ccd08` |
| `mac/atglance_3.1.0_darwin_arm64.tar.gz` | `5f49d73f5aba7bb7442e6fad0c5490acd28a965d05d8dd922a83fb2905cfa303` |

## Register this host

Connect the host to your Management Console. You need the console address and an API key from the console
(**Settings > API keys**).

```bash
sudo atglance login --server http://<console>:8002          # or the HTTPS address; your API key, hidden
sudo atglance system register                              # register the host
sudo atglance config backup --all && sudo atglance check   # back up every running service, check the connection
```

With Management Console 3.0.0 and Agent Monitoring, add the agent: `sudo atglance agent install && sudo atglance
agent start` ([AGENT.md](AGENT.md)).

No console yet? [Install the Management Console](https://github.com/AtGlance-system/atGlance) first.
Every step: [WORKFLOWS.md](WORKFLOWS.md).

## Before you start

- Linux with systemd 230 or newer (kernel 3.2+); Windows Server 2019+ or Windows 10/11; macOS 13+. No Python or
  other packages needed.
- Root or sudo (Windows: an elevated prompt) for the console and agent commands. `atglance status`, `service`,
  `export` and `watch` run without root.
- The host must reach your Management Console, usually the CLI gateway on port **8002**. The agent connects out
  to the console; no inbound port is opened.
- Console 2.0+ has API v1. Service accounts, key checks and scheduled runs need console 2.1.2. The agent needs
  Management Console 3.0.0.

## Remove the CLI

**Linux:**

```bash
sudo atglance agent uninstall       # if the agent is installed (--purge: also its token, buffer and history)
sudo apt remove atglance            # or: sudo dnf remove atglance / sudo rpm -e atglance
sudo rm -rf /etc/atglance /var/lib/atglance   # only to drop the console login and the system identity too
```

`purge` also deletes the schedule file `/etc/cron.d/atglance`. Removing `/var/lib/atglance/identity.json` loses
the host's system key: the host then has to register again. To retire the server in the console too, run
`sudo atglance system deregister` first.

**Windows** (elevated PowerShell, in the unpacked folder):

```powershell
.\uninstall.ps1             # removes the agent service, the scheduled tasks, C:\Program Files\AtGlance and its PATH entry
.\uninstall.ps1 -Purge      # also deletes config.json, state\ and logs\ in C:\ProgramData\AtGlance
```

`-Purge` deletes only those atglance items. `C:\ProgramData\AtGlance` is also the Management Console's default
install folder on Windows: its `docker-compose.yml`, `.env` and backups are kept.

**macOS:**

```bash
sudo atglance agent uninstall       # --purge: also its token, buffer and history
sudo rm /usr/local/bin/atglance
```

Upgrading from 1.x, 2.x or 3.0, or going back: [UPGRADE-AND-DOWNGRADE.md](UPGRADE-AND-DOWNGRADE.md).
