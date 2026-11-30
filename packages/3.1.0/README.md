# atglance 3.1.0

Packages of the atglance CLI **3.1.0** (2026-11-30) for Linux, Windows and macOS. 3.1.0 is the first 3.x release
in this repository, so it also contains everything from 3.0.0: the **agent** for the console's Agent Monitoring
(one outbound WebSocket (WSS) connection to the console, no open ports), Windows and macOS builds, and
monitoring controls. What changed: [CHANGELOG](../../CHANGELOG.md#310-2026-11-30).

```text
packages/3.1.0/
  SHA256SUMS          all 13 files (paths linux/..., windows/..., mac/...)
  linux/              .deb, .rpm, .tar.gz  + SHA256SUMS
  windows/            .zip                 + SHA256SUMS
  mac/                .tar.gz              + SHA256SUMS
```

## Files

### Linux ([linux/](linux))

| File | What it is | CPU | SHA-256 |
|---|---|---|---|
| [`atglance_3.1.0_amd64.deb`](linux/atglance_3.1.0_amd64.deb) | Debian package: Debian, Ubuntu, Linux Mint, Pop!_OS | x86_64 | `574e457bf82804b931d762c4aa694f0806681a9d59874972cba959d121d89728` |
| [`atglance_3.1.0_arm64.deb`](linux/atglance_3.1.0_arm64.deb) | Debian package: Debian, Ubuntu, Raspberry Pi OS 64-bit | aarch64 | `1057fcd4aeb8104afe0e649a19a216447576dff05a18de9b0ad952f434f78515` |
| [`atglance_3.1.0_armhf.deb`](linux/atglance_3.1.0_armhf.deb) | Debian package: Raspberry Pi OS 32-bit, Debian/Ubuntu armhf | armv7l | `666ae71b92fb1da69045aa38a4e01be12b535f9b19a2c5f2bf7c494fdd5f9668` |
| [`atglance-3.1.0-1.x86_64.rpm`](linux/atglance-3.1.0-1.x86_64.rpm) | RPM package: RHEL, Rocky, AlmaLinux, CentOS Stream, Fedora, Amazon Linux 2023, openSUSE | x86_64 | `c82d343a5dc27b89737ee2025e56cf5356442fec5cc82e8233cc504f232c9ecf` |
| [`atglance-3.1.0-1.aarch64.rpm`](linux/atglance-3.1.0-1.aarch64.rpm) | RPM package, 64-bit ARM | aarch64 | `d4d4e6e883f1cf802b9d113cd9676278e7c54a8d8b6f3737064e6e12a057a1b9` |
| [`atglance-3.1.0-1.armv7hl.rpm`](linux/atglance-3.1.0-1.armv7hl.rpm) | RPM package, 32-bit ARM (new in 3.1.0) | armv7l | `bcbf1105d16622ed3cb7e67abee176dea7e292699bac621b0e049a5a43412ee4` |
| [`atglance_3.1.0_linux_amd64.tar.gz`](linux/atglance_3.1.0_linux_amd64.tar.gz) | Binary archive for any other Linux with systemd | x86_64 | `bb6b0a71576b42c08e0b56af0a8516df5be04f6d818c8f3af8e114c76fb51111` |
| [`atglance_3.1.0_linux_arm64.tar.gz`](linux/atglance_3.1.0_linux_arm64.tar.gz) | Binary archive, 64-bit ARM | aarch64 | `a39ba792c7ac6b15dc874756fab1a28db211ca8a47b290a92e3f4d07c5330af8` |
| [`atglance_3.1.0_linux_arm.tar.gz`](linux/atglance_3.1.0_linux_arm.tar.gz) | Binary archive, 32-bit ARM (was `_linux_armhf` up to 2.2.0) | armv7l | `198c79ce0d993864b964cf4840c462f56ad888045eaca8f43137a3fba3cf7f12` |

The `.deb` and `.rpm` install `/usr/bin/atglance`, the man page (`man atglance`), bash completion and the
licence. They add no service and no cron job: the agent service is added only by `atglance agent install`, the
daily schedule only by `atglance schedule enable`.

The `.tar.gz` holds one folder (`atglance_3.1.0_linux_<arch>/`) with `atglance`, `atglance.1` (man page),
`atglance.bash` (completion), `LICENSE` and `README.md`.

> **32-bit ARM needs ARMv7 from 3.1.0.** The `armhf`, `armv7hl` and `linux_arm` builds of 3.1.0 run on
> ARMv7 and newer (Raspberry Pi 2, 3, 4, 5 and Zero 2 W on a 32-bit OS). ARMv6 boards (`uname -m` shows
> `armv6l`: Raspberry Pi 1, Zero, Zero W) are not supported by 3.1.0: keep them on
> [2.2.0](../2.2.0).

### Windows ([windows/](windows))

| File | What it is | CPU | SHA-256 |
|---|---|---|---|
| [`atglance_3.1.0_windows_amd64.zip`](windows/atglance_3.1.0_windows_amd64.zip) | ZIP for 64-bit Windows | x64 (amd64) | `8ba71d144eccaf5ef7a4e31ffdc1b72483364fac22f78850fafa703937fc9865` |
| [`atglance_3.1.0_windows_arm64.zip`](windows/atglance_3.1.0_windows_arm64.zip) | ZIP for Windows on ARM | arm64 | `6213ee0bfceeba518d2bb0c3742652e4872674e11148150c8601ee56f1f5ee2e` |

Each ZIP holds:

| File | Purpose |
|---|---|
| `atglance.exe` | The CLI and agent |
| `install.ps1` | Installs `atglance.exe` to `C:\Program Files\AtGlance` and adds it to the system PATH. `-Agent` also installs and starts the agent service; `-Completion` adds tab completion to your PowerShell profile |
| `uninstall.ps1` | Removes the agent service, the program and its PATH entry. `-Purge` also deletes the atglance settings and state |
| `atglance.ps1` | PowerShell tab completion |
| `LICENSE`, `README.md` | Licence and the CLI's readme |

The Windows binaries are not code-signed: Windows SmartScreen or your security policy may ask before running
them. Check the SHA-256 first (below).

### macOS ([mac/](mac))

| File | What it is | CPU | SHA-256 |
|---|---|---|---|
| [`atglance_3.1.0_darwin_amd64.tar.gz`](mac/atglance_3.1.0_darwin_amd64.tar.gz) | Binary archive for Intel Macs | x86_64 | `8435a34b7e454feac46509782c8dacf7e5ceb31d5ed9c9911f0a71d11a81987d` |
| [`atglance_3.1.0_darwin_arm64.tar.gz`](mac/atglance_3.1.0_darwin_arm64.tar.gz) | Binary archive for Apple silicon (M1 and later) | arm64 | `564108e5284beca58349f65da2f4a8c1baa3c3fa994a78f44daf122d4fcb1f6d` |

The archive holds one folder (`atglance_3.1.0_darwin_<arch>/`) with `atglance`, `atglance.1`, `atglance.bash`,
`LICENSE` and `README.md`. The macOS binaries are **not signed and not notarized**: Gatekeeper may block them
(see the install steps).

## Which file?

| System | Find the CPU with | Output | File |
|---|---|---|---|
| Debian, Ubuntu, Mint, Pop!_OS, WSL Ubuntu | `dpkg --print-architecture` | `amd64` | `linux/atglance_3.1.0_amd64.deb` |
| | | `arm64` | `linux/atglance_3.1.0_arm64.deb` |
| Raspberry Pi OS 32-bit (Pi 2 and newer) | | `armhf` (and `uname -m` = `armv7l`) | `linux/atglance_3.1.0_armhf.deb` |
| RHEL 8/9, Rocky, AlmaLinux, CentOS Stream, Fedora, Amazon Linux 2023, openSUSE | `uname -m` | `x86_64` | `linux/atglance-3.1.0-1.x86_64.rpm` |
| | | `aarch64` | `linux/atglance-3.1.0-1.aarch64.rpm` |
| | | `armv7l` | `linux/atglance-3.1.0-1.armv7hl.rpm` |
| Any other Linux with systemd (Arch, Gentoo, NixOS, custom images) | `uname -m` | `x86_64` | `linux/atglance_3.1.0_linux_amd64.tar.gz` |
| | | `aarch64` | `linux/atglance_3.1.0_linux_arm64.tar.gz` |
| | | `armv7l` | `linux/atglance_3.1.0_linux_arm.tar.gz` |
| Linux on ARMv6 (Pi 1, Zero, Zero W) | `uname -m` | `armv6l` | not supported by 3.1.0: [2.2.0](../2.2.0) |
| Windows Server 2019 or later, Windows 10/11 | `$env:PROCESSOR_ARCHITECTURE` | `AMD64` | `windows/atglance_3.1.0_windows_amd64.zip` |
| | | `ARM64` | `windows/atglance_3.1.0_windows_arm64.zip` |
| macOS 13 or later | `uname -m` | `x86_64` | `mac/atglance_3.1.0_darwin_amd64.tar.gz` |
| | | `arm64` | `mac/atglance_3.1.0_darwin_arm64.tar.gz` |

Download address of every file:

```text
https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/3.1.0/<linux|windows|mac>/<file>
```

## Check the download

Every folder has a `SHA256SUMS` file for its own files; `packages/3.1.0/SHA256SUMS` lists all 13 with their
folder. Compare before you install.

**Linux:**

```bash
curl -fsSLO https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/3.1.0/linux/SHA256SUMS
sha256sum -c SHA256SUMS --ignore-missing      # prints "<file>: OK" for each file you downloaded
```

**macOS:**

```bash
curl -fsSLO https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/3.1.0/mac/SHA256SUMS
grep darwin_arm64 SHA256SUMS | shasum -a 256 -c   # prints "<file>: OK" (darwin_amd64 on an Intel Mac)
```

**Windows (PowerShell):**

```powershell
$f = 'atglance_3.1.0_windows_amd64.zip'
$expected = (Invoke-WebRequest -UseBasicParsing https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/3.1.0/windows/SHA256SUMS).Content -split "`n" |
  Where-Object { $_ -match [regex]::Escape($f) } | ForEach-Object { ($_ -split '\s+')[0] }
(Get-FileHash $f -Algorithm SHA256).Hash.ToLower() -eq $expected   # True = the file is intact
```

Or compare `(Get-FileHash .\atglance_3.1.0_windows_amd64.zip -Algorithm SHA256).Hash` with the table above
(PowerShell prints it in upper case).

## Install or upgrade

The same commands install a new host and upgrade 1.x, 2.x or 3.0. Settings, login, system id and key, service
account key, offline queue and schedule are kept, so the host does not register again.

### Linux

```bash
# Debian, Ubuntu, Raspberry Pi OS (replace amd64 with arm64 or armhf)
curl -fsSLO https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/3.1.0/linux/atglance_3.1.0_amd64.deb
sudo apt install -y ./atglance_3.1.0_amd64.deb

# RHEL, Rocky, AlmaLinux, Fedora, Amazon Linux, openSUSE (replace x86_64 with aarch64 or armv7hl)
curl -fsSLO https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/3.1.0/linux/atglance-3.1.0-1.x86_64.rpm
sudo rpm -Uvh atglance-3.1.0-1.x86_64.rpm          # or: sudo dnf install -y ./atglance-3.1.0-1.x86_64.rpm

# Any other Linux with systemd (replace amd64 with arm64 or arm)
curl -fsSLO https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/3.1.0/linux/atglance_3.1.0_linux_amd64.tar.gz
tar -xzf atglance_3.1.0_linux_amd64.tar.gz
sudo install -m 0755 atglance_3.1.0_linux_amd64/atglance /usr/local/bin/atglance

atglance version                  # 3.1.0
sudo atglance agent restart       # only if the agent was already installed (upgrade from 3.0)
```

### Windows

In an **elevated** PowerShell (Run as administrator):

```powershell
Invoke-WebRequest -UseBasicParsing -OutFile atglance_3.1.0_windows_amd64.zip `
  https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/3.1.0/windows/atglance_3.1.0_windows_amd64.zip
Expand-Archive .\atglance_3.1.0_windows_amd64.zip -DestinationPath .\atglance-3.1.0
cd .\atglance-3.1.0
.\install.ps1                     # or: .\install.ps1 -Agent   (also installs and starts the agent service)
```

Open a new terminal so the PATH change applies, then `atglance version`. If the agent service runs, `install.ps1`
stops it while it replaces the file and starts it again. If PowerShell refuses the script because of the execution
policy, run `Set-ExecutionPolicy -Scope Process Bypass` in that window first. `-Agent` needs a registered host
(`atglance login` and `atglance system register` first).

### macOS

```bash
curl -fsSLO https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/3.1.0/mac/atglance_3.1.0_darwin_arm64.tar.gz
tar -xzf atglance_3.1.0_darwin_arm64.tar.gz
xattr -d com.apple.quarantine atglance_3.1.0_darwin_arm64/atglance 2>/dev/null   # unsigned binary: let Gatekeeper run it
sudo install -m 0755 atglance_3.1.0_darwin_arm64/atglance /usr/local/bin/atglance
atglance version
```

Use `darwin_amd64` on an Intel Mac. If macOS still says the binary "cannot be opened", run
`sudo xattr -d com.apple.quarantine /usr/local/bin/atglance`.

## Connect to the console and start the agent

```bash
sudo atglance login --server http://<console>:8002      # or https://console.example.com; personal API key (atgla-)
sudo atglance system register
sudo atglance agent install && sudo atglance agent start
sudo atglance agent status
```

On Windows run the same commands without `sudo` in an elevated PowerShell. Full guide:
[docs/AGENT.md](../../docs/AGENT.md).

## Uninstall

```bash
# Debian, Ubuntu
sudo atglance agent uninstall           # if the agent is installed (--purge: also its token and buffer)
sudo apt remove atglance                # purge also removes /etc/cron.d/atglance

# RHEL, Fedora, openSUSE
sudo atglance agent uninstall
sudo rpm -e atglance                    # or: sudo dnf remove atglance

# .tar.gz (Linux) and macOS
sudo atglance agent uninstall
sudo atglance schedule disable          # Linux only
sudo rm /usr/local/bin/atglance
```

Settings stay in `/etc/atglance` and `/var/lib/atglance`; delete them only if the host should lose its login and
system identity.

**Windows** (elevated PowerShell, in the unpacked folder or in `C:\Program Files\AtGlance`):

```powershell
.\uninstall.ps1             # removes the agent service, the scheduled tasks, the program and its PATH entry
.\uninstall.ps1 -Purge      # also deletes atglance's config.json, state\ and logs\ in C:\ProgramData\AtGlance
```

`-Purge` deletes only those three atglance items. Other files in `C:\ProgramData\AtGlance` (the Management
Console's default install folder on Windows: `docker-compose.yml`, `.env`, backups) are kept.

The console keeps the system in every case. To retire it there too, run `atglance system deregister` before you
uninstall.

## Requirements

| | Linux | Windows | macOS |
|---|---|---|---|
| System | systemd 230 or newer (kernel 3.2+); agent tested on Ubuntu 22.04+, Debian 12, RHEL/Rocky/Alma 9 | Windows Server 2019 or later, Windows 10/11 | macOS 13 or later |
| CPU | x86_64, aarch64, armv7l | amd64, arm64 | Intel, Apple silicon |
| Rights | sudo for console and agent commands; `status`, `service`, `export`, `watch` without | elevated PowerShell for console and agent commands | sudo for console and agent commands |
| Health commands | systemd services | Service Control Manager services | not available (use the agent) |
| Config backups | unit files | service configuration (`.winsvc.conf`) | not available |
| Daily schedule | cron | Task Scheduler (`\AtGlance\`) | not supported |
| Agent service | `atglance-agent.service` | `AtGlanceAgent` | `com.atglance.agent` (launchd) |

No Python and no other packages. The agent opens no port: it connects out to the console.

## Console compatibility

| Feature | Console |
|---|---|
| Health commands (`status`, `service`, `watch`, `export`) | none needed |
| `login`, `system register` and the other system commands | any console; API v1 from console 2.0 |
| Config backups, `sync`, security log | console 2.0 or later (API v1) |
| Service accounts, key checks, daily schedule | console 2.1.2 or later |
| **Agent** (Agent Monitoring) | **Management Console 3.0** (images `atglance/ce-atglance-*:3.0.0`) with the Agent Monitoring overlay and a licence that includes Agent Monitoring |

Login, registration, config backup and restore and sync use the same API as 2.2, so 3.1.0 works with your
current console for everything except the agent. A 2.x settings file works unchanged.

Upgrade and downgrade: [docs/UPGRADE-AND-DOWNGRADE.md](../../docs/UPGRADE-AND-DOWNGRADE.md).
