# Install the Runtime

The Runtime is a single static binary plus a systemd unit. It has no runtime dependencies and does not need a container.

## Requirements

ItemRequirement

Architecturex86_64 or arm64
Initsystemd
Privilegesroot for install; the service runs as a dedicated user
NetworkOutbound HTTPS on 443
DiskUnder 100 MB, including buffered history

## Install

curl -fsSL https://get.brasier.dev | sudo sh

The script detects the architecture, verifies the checksum, installs to
/usr/local/bin/brasier, and enables brasier.service.

## Verify

sudo brasier version
sudo systemctl status brasier

## Local mode

Installed but not connected, the Runtime runs in local mode: it collects and
serves a local dashboard, and nothing leaves the machine. See
[Local mode](../../runtime/local-mode/).

> Pin the version in productionFor fleets, install a pinned version rather than the moving latest. The install script accepts --version. Upgrades are described in Upgrading.
