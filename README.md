# smart-home-updates (archived)

Retired on 2026-12-02. Release artifacts are published by CI in `smart-home` straight to
https://updates.svaroh.com (`scripts/updates-host.sh`); stations, cameras and installers read from there.

This repository keeps the history up to `firmware-v0.1.44` and `v0.2.158`. Nothing reads from it.

Install a station: `curl -fsSL https://updates.svaroh.com/install-agent.sh | sudo bash`
