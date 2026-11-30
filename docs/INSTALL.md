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
| Raspberry Pi OS 32-bit on Pi 2, 3, 4, 5, Zero 2 W; Debian/Ubuntu armhf | armv7l | `linux/atglance_3.1.0_armhf.deb` |
| RHEL 8/9, Rocky, AlmaLinux, CentOS Stream, Fedora, Amazon Linux 2023, openSUSE (64-bit) | x86_64 | `linux/atglance-3.1.0-1.x86_64.rpm` |
| RHEL / Rocky / Alma / Fedora / Amazon Linux on 64-bit ARM (Graviton, Ampere) | aarch64 | `linux/atglance-3.1.0-1.aarch64.rpm` |
| RPM distribution on 32-bit ARM | armv7l | `linux/atglance-3.1.0-1.armv7hl.rpm` |
| Other Linux with systemd (Arch, Gentoo, NixOS, custom images) | x86_64 | `linux/atglance_3.1.0_linux_amd64.tar.gz` |
| Other Linux with systemd | aarch64 | `linux/atglance_3.1.0_linux_arm64.tar.gz` |
| Other Linux with systemd | armv7l | `linux/atglance_3.1.0_linux_arm.tar.gz` |
| Raspberry Pi 1, Zero, Zero W (32-bit ARMv6) | armv6l | not supported by 3.1.0: use [2.2.0](../packages/2.2.0) (`atglance_2.2.0_armhf.deb`) |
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
| `linux/atglance_3.1.0_amd64.deb` | `574e457bf82804b931d762c4aa694f0806681a9d59874972cba959d121d89728` |
| `linux/atglance_3.1.0_arm64.deb` | `1057fcd4aeb8104afe0e649a19a216447576dff05a18de9b0ad952f434f78515` |
| `linux/atglance_3.1.0_armhf.deb` | `666ae71b92fb1da69045aa38a4e01be12b535f9b19a2c5f2bf7c494fdd5f9668` |
| `linux/atglance-3.1.0-1.x86_64.rpm` | `c82d343a5dc27b89737ee2025e56cf5356442fec5cc82e8233cc504f232c9ecf` |
| `linux/atglance-3.1.0-1.aarch64.rpm` | `d4d4e6e883f1cf802b9d113cd9676278e7c54a8d8b6f3737064e6e12a057a1b9` |
| `linux/atglance-3.1.0-1.armv7hl.rpm` | `bcbf1105d16622ed3cb7e67abee176dea7e292699bac621b0e049a5a43412ee4` |
| `linux/atglance_3.1.0_linux_amd64.tar.gz` | `bb6b0a71576b42c08e0b56af0a8516df5be04f6d818c8f3af8e114c76fb51111` |
| `linux/atglance_3.1.0_linux_arm64.tar.gz` | `a39ba792c7ac6b15dc874756fab1a28db211ca8a47b290a92e3f4d07c5330af8` |
| `linux/atglance_3.1.0_linux_arm.tar.gz` | `198c79ce0d993864b964cf4840c462f56ad888045eaca8f43137a3fba3cf7f12` |
| `windows/atglance_3.1.0_windows_amd64.zip` | `8ba71d144eccaf5ef7a4e31ffdc1b72483364fac22f78850fafa703937fc9865` |
| `windows/atglance_3.1.0_windows_arm64.zip` | `6213ee0bfceeba518d2bb0c3742652e4872674e11148150c8601ee56f1f5ee2e` |
| `mac/atglance_3.1.0_darwin_amd64.tar.gz` | `8435a34b7e454feac46509782c8dacf7e5ceb31d5ed9c9911f0a71d11a81987d` |
| `mac/atglance_3.1.0_darwin_arm64.tar.gz` | `564108e5284beca58349f65da2f4a8c1baa3c3fa994a78f44daf122d4fcb1f6d` |

## Register this host

Connect the host to your Management Console. You need the console address and an API key from the console
(**Settings > API keys**).

```bash
sudo atglance login --server http://<console>:8002          # or the HTTPS address; your API key, hidden
sudo atglance system register                              # register the host
sudo atglance config backup --all && sudo atglance check   # back up every running service, check the connection
```

With Management Console 3.0 and Agent Monitoring, add the agent: `sudo atglance agent install && sudo atglance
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
  Management Console 3.0.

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
