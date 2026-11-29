# Install the CLI

Version **2.2.0** is one binary with no dependencies, for any Linux with systemd. The package installs
`/usr/bin/atglance`, the man page (`man atglance`) and bash completion. It adds no service and no cron job.

Download address of every file:

```text
https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/<version>/<file>
```

The same files are on [app.atglance.live/cli](https://app.atglance.live/cli/).

## Which package?

Find your CPU with `uname -m` on any Linux, or `dpkg --print-architecture` on Debian and Ubuntu.

| System | CPU | Package |
|---|---|---|
| Ubuntu 20.04+, Debian 11/12/13, Linux Mint, Pop!_OS, WSL Ubuntu (64-bit PC or server) | x86_64 | `atglance_2.2.0_amd64.deb` |
| Ubuntu / Debian on 64-bit ARM (AWS Graviton, Ampere, Raspberry Pi OS 64-bit) | aarch64 | `atglance_2.2.0_arm64.deb` |
| Raspberry Pi OS 32-bit (all Pi models, including Zero and Pi 1), Debian/Ubuntu armhf | armv6l / armv7l | `atglance_2.2.0_armhf.deb` |
| RHEL 8/9, Rocky, AlmaLinux, CentOS Stream, Fedora, Amazon Linux 2023, openSUSE (64-bit) | x86_64 | `atglance-2.2.0-1.x86_64.rpm` |
| RHEL / Rocky / Alma / Fedora / Amazon Linux on 64-bit ARM (Graviton, Ampere) | aarch64 | `atglance-2.2.0-1.aarch64.rpm` |
| RPM distribution on 32-bit ARM (no `.rpm` build) | armv7l | `atglance_2.2.0_linux_armhf.tar.gz` |
| Other Linux with systemd (Arch, Gentoo, NixOS, custom images) | x86_64 | `atglance_2.2.0_linux_amd64.tar.gz` |
| Other Linux with systemd | aarch64 | `atglance_2.2.0_linux_arm64.tar.gz` |
| Other Linux with systemd | armv6l / armv7l | `atglance_2.2.0_linux_armhf.tar.gz` |
| Alpine, Devuan (no systemd) | any | `.tar.gz`: installs, but the health commands need systemd |
| macOS, Windows, FreeBSD | | not supported by 2.2.0 |

## Debian, Ubuntu, Raspberry Pi OS

For Ubuntu 20.04+, Debian 11+ and Raspberry Pi OS. Replace `amd64` with `arm64` or `armhf` if needed.
The same command installs or updates.

```bash
curl -fsSLO https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/2.2.0/atglance_2.2.0_amd64.deb
sudo apt install -y ./atglance_2.2.0_amd64.deb
atglance version
```

## RHEL, Rocky, AlmaLinux, Fedora, Amazon Linux, openSUSE

For RHEL 8/9, Rocky, AlmaLinux, CentOS Stream, Fedora, Amazon Linux 2023 and openSUSE. Replace `x86_64`
with `aarch64` if needed.

```bash
curl -fsSLO https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/2.2.0/atglance-2.2.0-1.x86_64.rpm
sudo dnf install -y ./atglance-2.2.0-1.x86_64.rpm      # or: sudo rpm -Uvh atglance-2.2.0-1.x86_64.rpm
atglance version
```

## Any other Linux (binary archive)

For any other Linux with systemd. Unpack and copy one binary. Replace `amd64` with `arm64` or `armhf` if needed.

```bash
curl -fsSLO https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/2.2.0/atglance_2.2.0_linux_amd64.tar.gz
tar -xzf atglance_2.2.0_linux_amd64.tar.gz
sudo install -m 0755 atglance_2.2.0_linux_amd64/atglance /usr/local/bin/atglance
atglance version
```

The archive also holds the man page (`atglance.1.gz`), bash completion (`atglance.bash`) and the licence.

## Check the download

Compare the SHA-256 of your download before installing. To check every downloaded file at once:

```bash
curl -fsSLO https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/2.2.0/SHA256SUMS
sha256sum -c SHA256SUMS --ignore-missing
```

| Package | SHA-256 |
|---|---|
| `atglance_2.2.0_amd64.deb` | `aa859c7ae424e771f03f11d63420dcfc38f82453cbfea0a448c6557b010fdee8` |
| `atglance_2.2.0_arm64.deb` | `3bdff4f17836826eec027abc86559394e162dc58bacd25f0b265d7b2acd4b09e` |
| `atglance_2.2.0_armhf.deb` | `469a4c5d634cdaa0d2a95296f053bb081d0751b846d2f62294fc8fbafc2a0237` |
| `atglance-2.2.0-1.x86_64.rpm` | `5897f84d2045a7619f00f6e9bf341e26b3b9283f50fd0ddbf6b1674bf87de6e2` |
| `atglance-2.2.0-1.aarch64.rpm` | `9086d7d52263780ffa892c93e28c3ddcde5f30e1a774697d05796bb0af365e3e` |
| `atglance_2.2.0_linux_amd64.tar.gz` | `023f87f3dd73988a792175c2508f5102f03685cb5285659df1d83646e7d14330` |
| `atglance_2.2.0_linux_arm64.tar.gz` | `addc6e3c0fa1ea5cda4d43ed5206f73b7c9774f8e68baac061e3727b8cfa6d55` |
| `atglance_2.2.0_linux_armhf.tar.gz` | `24be99cc44992ccf40875e2f29caaf98734e925f3c60073dbe909f0cd1ae2efb` |

## Register this host

Connect the host to your Management Console. You need the console address and an API key from the console
(**Settings > API keys**).

```bash
sudo atglance login                                        # console address and key
sudo atglance system register                              # register the host
sudo atglance config backup --all && sudo atglance check   # back up every running service, check the connection
```

No console yet? [Install the Management Console](https://github.com/AtGlance-system/atGlance) first.
Every step: [WORKFLOWS.md](WORKFLOWS.md).

## Before you start

- Any Linux with systemd 230 or newer (kernel 3.2+). No Python or other packages needed.
- Root or sudo for the console commands. `atglance status`, `service`, `export` and `watch` run without root.
- The host must reach your Management Console, usually the CLI gateway on port **8002**.
- Console 2.0+ has API v1. Service accounts, key checks and scheduled runs need console 2.1.2.

## Remove the CLI

```bash
sudo apt remove atglance            # or: sudo dnf remove atglance / sudo rpm -e atglance
sudo rm -rf /etc/atglance /var/lib/atglance   # only to drop the console login and the system identity too
```

`purge` also deletes the schedule file `/etc/cron.d/atglance`. Removing `/var/lib/atglance/identity.json` loses
the host's system key: the host then has to register again. To retire the server in the console too, run
`sudo atglance system deregister` first.

Upgrading from 1.x, 2.0 or 2.1, or going back: [UPGRADE-AND-DOWNGRADE.md](UPGRADE-AND-DOWNGRADE.md).
