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
| `linux/atglance_3.1.0_amd64.deb` | `6a445f20691340d9d6f0a2d82c339b7dd23efefa27c471b84ba7accce1f6841b` |
| `linux/atglance_3.1.0_arm64.deb` | `ba5837d2968d75a45c9d256eebf9f55a48e973f5b9c0c4038889620d9038a988` |
| `linux/atglance_3.1.0_armhf.deb` | `463c74f0386780afb700f719c33bf4acc25e47161176421dde6105f2cefa2d45` |
| `linux/atglance-3.1.0-1.x86_64.rpm` | `72ab35234619006d237f03fd95afd4da2e1246d36aa0c9ae6567f7b2302b1882` |
| `linux/atglance-3.1.0-1.aarch64.rpm` | `3e2c6da7db47bb45fcf8251ba4d7471245f93c0f64ff45313f6f8c770e261f5f` |
| `linux/atglance-3.1.0-1.armv7hl.rpm` | `6c5f0e6345f3cf6cebe888f67ac23299602ba05a28dc5c847359b044b85db09a` |
| `linux/atglance_3.1.0_linux_amd64.tar.gz` | `afec300a7310fc21188c6844d94d55c7d8a3b61e061cb06e39181f2b2c6db986` |
| `linux/atglance_3.1.0_linux_arm64.tar.gz` | `53bd506aabefcbdf3e2f297cbf3f82358053ef5da71c0f1548efb03a933a536c` |
| `linux/atglance_3.1.0_linux_arm.tar.gz` | `c33f00c460276b59b773d6167dcff7487b06e1a77189baee13321c7f379a3228` |
| `windows/atglance_3.1.0_windows_amd64.zip` | `ffecfeea3970cc06571e875b29a44f9e4a77685f4a87cab1de557eba120633a5` |
| `windows/atglance_3.1.0_windows_arm64.zip` | `dc2c19680ff6d00b1c98330a6d3e898be61c9f6a6dd18a43e2eeea3ada30581e` |
| `mac/atglance_3.1.0_darwin_amd64.tar.gz` | `7ce0dbd36ec2e3dcd6e5ba9225e4c584a056bd6fdb7bc4edb5050c47a78558be` |
| `mac/atglance_3.1.0_darwin_arm64.tar.gz` | `0c69072be53ac10af021fdd3cad462a231e4bff82b00a7143f2fadcaead64782` |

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
