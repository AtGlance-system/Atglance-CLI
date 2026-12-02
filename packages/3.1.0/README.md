# atglance 3.1.0

Packages of the atglance CLI **3.1.0** (2026-11-30) for Linux, Windows and macOS. 3.1.0 is the first 3.x release
in this repository, so it also contains everything from 3.0.0: the **agent** for the console's Agent Monitoring
(one outbound WebSocket (WSS) connection to the console, no open ports), Windows and macOS builds, and
monitoring controls. What changed: [CHANGELOG](../../CHANGELOG.md#310-2026-11-30).

> **Security rebuild (2026-12-01).** The files in this folder were rebuilt with the same version number using
> Go 1.26.11 (with `golang.org/x/sys` 0.50 and `golang.org/x/term` 0.48; `govulncheck` clean). Nothing else
> changed for users. The SHA-256 values below and in every `SHA256SUMS` are those of the rebuilt files; a file
> from the first 3.1.0 build (2026-11-30) does not match them. Verify your download against the current
> [SHA256SUMS](SHA256SUMS) (see [Check the download](#check-the-download)), and install the package again if you
> have the first build.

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
| [`atglance_3.1.0_amd64.deb`](linux/atglance_3.1.0_amd64.deb) | Debian package: Debian, Ubuntu, Linux Mint, Pop!_OS | x86_64 | `6612537a46601a9969b1c4e2c75de714c8869792ff9bfb1051c327b4f06703fc` |
| [`atglance_3.1.0_arm64.deb`](linux/atglance_3.1.0_arm64.deb) | Debian package: Debian, Ubuntu, Raspberry Pi OS 64-bit | aarch64 | `a1ab21d2f9c7318bfffce8b21229e2385c81f40fe90d34791cf4197a92fbac2d` |
| [`atglance_3.1.0_armhf.deb`](linux/atglance_3.1.0_armhf.deb) | Debian package: Raspberry Pi OS 32-bit, Debian/Ubuntu armhf | armv6l, armv7l | `cf061a263d1a0bc264f30ebcf3cf61284cae0a993570b59da67fcb21fe5f41e1` |
| [`atglance-3.1.0-1.x86_64.rpm`](linux/atglance-3.1.0-1.x86_64.rpm) | RPM package: RHEL, Rocky, AlmaLinux, CentOS Stream, Fedora, Amazon Linux 2023, openSUSE | x86_64 | `0d4d8cd5b70546d8450c1d759de1ef8e6ad1b2287fd433c4645979823ad53a7a` |
| [`atglance-3.1.0-1.aarch64.rpm`](linux/atglance-3.1.0-1.aarch64.rpm) | RPM package, 64-bit ARM | aarch64 | `e73313c29a6a3d960a641bc4b8159e2b7e485c7ca4e2a7c9e9a3410cc895af02` |
| [`atglance-3.1.0-1.armv7hl.rpm`](linux/atglance-3.1.0-1.armv7hl.rpm) | RPM package, 32-bit ARM (new in 3.1.0) | armv7l | `0182d0bf7531676af1a6ee56388e8d24bb74b613515b664e3b64bde8f8c96e0d` |
| [`atglance_3.1.0_linux_amd64.tar.gz`](linux/atglance_3.1.0_linux_amd64.tar.gz) | Binary archive for any other Linux with systemd | x86_64 | `d8584fab5d44fbf1b7d68833d08d250e67817f88b9fdf4eee6bdbd984ffac8bb` |
| [`atglance_3.1.0_linux_arm64.tar.gz`](linux/atglance_3.1.0_linux_arm64.tar.gz) | Binary archive, 64-bit ARM | aarch64 | `c3cfad25c020d5beca7bd20a404751ac99e2941c27ed0d0af3f64c74adf0c63c` |
| [`atglance_3.1.0_linux_arm.tar.gz`](linux/atglance_3.1.0_linux_arm.tar.gz) | Binary archive, 32-bit ARM (was `_linux_armhf` up to 2.2.0) | armv6l, armv7l | `a2d3d773500f6bf33532dc04a7f6b58922681804c2b0a6d2999721a2581f0ccc` |

The `.deb` and `.rpm` install `/usr/bin/atglance`, the man page (`man atglance`), bash completion and the
licence. They add no service and no cron job: the agent service is added only by `atglance agent install`, the
daily schedule only by `atglance schedule enable`.

The `.tar.gz` holds one folder (`atglance_3.1.0_linux_<arch>/`) with `atglance`, `atglance.1` (man page),
`atglance.bash` (completion), `LICENSE` and `README.md`.

> **32-bit ARM:** the `armhf`, `armv7hl` and `linux_arm` builds run on ARMv6 and ARMv7 (`uname -m` shows
> `armv6l` or `armv7l`): Raspberry Pi 1, Zero and Zero W, and Pi 2, 3, 4, 5 and Zero 2 W on a 32-bit OS.

### Windows ([windows/](windows))

| File | What it is | CPU | SHA-256 |
|---|---|---|---|
| [`atglance_3.1.0_windows_amd64.zip`](windows/atglance_3.1.0_windows_amd64.zip) | ZIP for 64-bit Windows | x64 (amd64) | `9811efa27376c7950faa766e6fedaa968dda5dff695f581ef14805f4d593b861` |
| [`atglance_3.1.0_windows_arm64.zip`](windows/atglance_3.1.0_windows_arm64.zip) | ZIP for Windows on ARM | arm64 | `ea8f9b247b6887f5e4d46c5ef8e1a7a99b92bd307bddf70c5d1e80ab69efef34` |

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
| [`atglance_3.1.0_darwin_amd64.tar.gz`](mac/atglance_3.1.0_darwin_amd64.tar.gz) | Binary archive for Intel Macs | x86_64 | `0b5c5cc201aac5f42c3c1e9e1cf05a73d1a4df3104a01bf1ce5eba4cf81ccd08` |
| [`atglance_3.1.0_darwin_arm64.tar.gz`](mac/atglance_3.1.0_darwin_arm64.tar.gz) | Binary archive for Apple silicon (M1 and later) | arm64 | `5f49d73f5aba7bb7442e6fad0c5490acd28a965d05d8dd922a83fb2905cfa303` |

The archive holds one folder (`atglance_3.1.0_darwin_<arch>/`) with `atglance`, `atglance.1`, `atglance.bash`,
`LICENSE` and `README.md`. The macOS binaries are **not signed and not notarized**: Gatekeeper may block them
(see the install steps).

### Plain binaries (agent update from the console)

The bare `atglance` executable of each package, byte for byte the same file as in the `.tar.gz` and `.zip` above.
The console's **Servers › Update agent** downloads these (it replaces the running binary and restarts the agent);
to install a server, use a package above instead. They are listed in the per-OS `SHA256SUMS`.

| File | Folder | SHA-256 |
|---|---|---|
| [`atglance_3.1.0_linux_amd64`](linux/atglance_3.1.0_linux_amd64) | linux | `f2ef9e5bffcb9f2f21cc2d96bcc25fc78162ecd34b68e9d0e43e7b05f4968806` |
| [`atglance_3.1.0_linux_arm64`](linux/atglance_3.1.0_linux_arm64) | linux | `09f6ca1f4bc81faff07c5b59342df11791cb0e74d1ac8036677106982b768620` |
| [`atglance_3.1.0_linux_armhf`](linux/atglance_3.1.0_linux_armhf) | linux | `4b8338f53119a9a99e27b1345abf0b26e95283ad187bca780d174f21ac702e39` |
| [`atglance_3.1.0_windows_amd64.exe`](windows/atglance_3.1.0_windows_amd64.exe) | windows | `be0617e253eb8b32f023a2a4fff781f406031faf6dda265001569c499842b8d9` |
| [`atglance_3.1.0_windows_arm64.exe`](windows/atglance_3.1.0_windows_arm64.exe) | windows | `efa35620439a0942d87c766209a753c0f883445f3feaf02e10025ec6f0c70e76` |
| [`atglance_3.1.0_darwin_amd64`](mac/atglance_3.1.0_darwin_amd64) | mac | `21645adf5e30b85b46e49ed1926aae8d2488ad4811551138bf2baee3849c4bca` |
| [`atglance_3.1.0_darwin_arm64`](mac/atglance_3.1.0_darwin_arm64) | mac | `4e6e62cfb67e6b22966e13ba82c62ee05477ed1c15ec80240a936ce34ce03b9e` |

## Which file?

| System | Find the CPU with | Output | File |
|---|---|---|---|
| Debian, Ubuntu, Mint, Pop!_OS, WSL Ubuntu | `dpkg --print-architecture` | `amd64` | `linux/atglance_3.1.0_amd64.deb` |
| | | `arm64` | `linux/atglance_3.1.0_arm64.deb` |
| Raspberry Pi OS 32-bit (all models, incl. Pi 1 and Zero) | | `armhf` | `linux/atglance_3.1.0_armhf.deb` |
| RHEL 8/9, Rocky, AlmaLinux, CentOS Stream, Fedora, Amazon Linux 2023, openSUSE | `uname -m` | `x86_64` | `linux/atglance-3.1.0-1.x86_64.rpm` |
| | | `aarch64` | `linux/atglance-3.1.0-1.aarch64.rpm` |
| | | `armv7l` | `linux/atglance-3.1.0-1.armv7hl.rpm` |
| Any other Linux with systemd (Arch, Gentoo, NixOS, custom images) | `uname -m` | `x86_64` | `linux/atglance_3.1.0_linux_amd64.tar.gz` |
| | | `aarch64` | `linux/atglance_3.1.0_linux_arm64.tar.gz` |
| | | `armv7l`, `armv6l` | `linux/atglance_3.1.0_linux_arm.tar.gz` |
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
| CPU | x86_64, aarch64, armv7l, armv6l | amd64, arm64 | Intel, Apple silicon |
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
| **Agent** (Agent Monitoring) | **Management Console 3.0.0** (images `atglance/ce-atglance-*:3.0.0`) with the Agent Monitoring overlay and a licence that includes Agent Monitoring |

Login, registration, config backup and restore and sync use the same API as 2.2, so 3.1.0 works with your
current console for everything except the agent. A 2.x settings file works unchanged.

Upgrade and downgrade: [docs/UPGRADE-AND-DOWNGRADE.md](../../docs/UPGRADE-AND-DOWNGRADE.md).
