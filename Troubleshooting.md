# Troubleshooting

[Home](Home) · [TUI Manual](TUI-Manual) · [Torrents](Torrents) · [Automation & CLI](Automation-and-CLI) · [Shared Config](Shared-Config) · [Troubleshooting](Troubleshooting) · [Theme Reference](Theme-Reference) · [Repository Docs](Repository-Docs)

![Warning](https://img.shields.io/badge/Warning-f9e2af?style=flat-square&labelColor=313244) ![Error](https://img.shields.io/badge/Error-f38ba8?style=flat-square&labelColor=313244) ![Info](https://img.shields.io/badge/Info-89b4fa?style=flat-square&labelColor=313244) ![Success](https://img.shields.io/badge/Success-a6e3a1?style=flat-square&labelColor=313244)

## First Checks

Deep reference: [FAQ](https://github.com/Jagalite/superseedr/blob/main/docs/FAQ.md), [Configuration and Backup Files](https://github.com/Jagalite/superseedr/blob/main/docs/configuration-and-backups.md), and [Tuning Design Notes](https://github.com/Jagalite/superseedr/blob/main/docs/tuning.md).

```bash
superseedr show-configs
superseedr status
superseedr journal
```

Inside the TUI, press `m` and open the Paths section to see the active settings, logs, watch directory, shared inbox, cluster role, and runtime role.

## Connection or Disk Issues

- Check that your firewall allows outbound BitTorrent connections.
- Increase file descriptor limits where needed:

```bash
ulimit -n 65536
```

- For VPN users, verify the VPN container is running and connected.
- In Docker/Gluetun setups, check that dynamic port forwarding is configured and that Superseedr can read the forwarded-port file.
- Inspect logs from the path shown by `superseedr show-configs`.

## Slow Downloads

- Prefer torrents with healthy swarms.
- Enable VPN port forwarding if you are behind a VPN.
- Check swarm health, peer flags, and graph panels in the TUI.
- Avoid over-tight upload limits; peers tend to reciprocate better when you can upload.
- Use the self-tuning/resource rows in the TUI to see whether peers, reads, writes, or reserve capacity are constrained.

## Shared Mode Problems

- Confirm every host can read and write the same shared root.
- Use a dedicated folder inside the mounted volume, not the entire volume root.
- Run `superseedr show-shared-config` on every host and compare the resolved mount root.
- Check each host has a folder under `superseedr-config/hosts/<host-id>/`.
- If installed/protocol launches behave differently from terminal launches, persist the launcher sidecar with `superseedr set-shared-config <PATH>`.

## Private Tracker / Privacy Notes

Superseedr can be built without public discovery features by disabling default features. A private-mode build excludes DHT and PEX modules from the binary.

```bash
cargo build --release --no-default-features
```

For VPN isolation, the Docker Compose + Gluetun setup is the recommended path because it routes BitTorrent traffic through the VPN network namespace.

## Build Feature Rows

The Help menu's Build section reports:

| Row | Meaning |
| :--- | :--- |
| DHT | Whether Mainline DHT is included. |
| PEX | Whether Peer Exchange is included. |
| Private mode | Whether public discovery is disabled for private-tracker workflows. |
