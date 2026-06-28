# Shared Config

[Home](Home) · [TUI Manual](TUI-Manual) · [Torrents](Torrents) · [Automation & CLI](Automation-and-CLI) · [Shared Config](Shared-Config) · [Troubleshooting](Troubleshooting) · [Theme Reference](Theme-Reference) · [Repository Docs](Repository-Docs)

![Paths](https://img.shields.io/badge/Paths-89b4fa?style=flat-square&labelColor=313244) ![Cluster](https://img.shields.io/badge/Cluster-cba6f7?style=flat-square&labelColor=313244) ![Leader](https://img.shields.io/badge/Leader-a6e3a1?style=flat-square&labelColor=313244) ![Follower](https://img.shields.io/badge/Follower-74c7ec?style=flat-square&labelColor=313244)

Shared config mode lets multiple Superseedr nodes point at the same mounted shared root. One node is leader, consumes shared inbox requests, and writes cluster-wide desired state. Other nodes follow the shared desired state while continuing to seed.

Deep reference: [Shared Config Cluster Mode](https://github.com/Jagalite/superseedr/blob/main/docs/shared-config.md) and [Configuration and Backup Files](https://github.com/Jagalite/superseedr/blob/main/docs/configuration-and-backups.md).

## When To Use It

- multiple machines share the same NAS or mounted volume
- installed browser or OS protocol launches do not inherit shell environment
- you want one shared torrent catalog with automatic leader failover
- hosts mount the same data at different local paths

## Quick Start

```bash
# on each host, using that host's local mount path
superseedr set-shared-config /mnt/shared-drive/seedbox
superseedr show-shared-config
superseedr
```

Or use environment variables:

```bash
export SUPERSEEDR_SHARED_CONFIG_DIR=/mnt/shared-drive/seedbox
export SUPERSEEDR_SHARED_HOST_ID=seedbox-a
superseedr
```

Shared-config precedence:

1. `SUPERSEEDR_SHARED_CONFIG_DIR`
2. persisted launcher shared-config sidecar
3. standalone mode

Host-id precedence:

1. `SUPERSEEDR_SHARED_HOST_ID`
2. persisted launcher host-id sidecar
3. sanitized hostname fallback

## Layout

```text
/mnt/shared-drive/seedbox/
  superseedr-config/
    settings.toml
    catalog.toml
    torrent_metadata.toml
    cluster.revision
    hosts/
      seedbox-a/
        config.toml
        logs/
        persistence/
        status.json
      desktop-a/
        config.toml
        logs/
        persistence/
        status.json
    torrents/
    inbox/
    processed/
    staged-adds/
    status/
      leader.json
    superseedr.lock
  downloads/
  library/
```

## Useful Checks

```bash
superseedr show-shared-config
superseedr show-host-id
superseedr show-configs --all
superseedr status
superseedr journal
superseedr torrents
```

## Convert Existing Config

```bash
superseedr to-shared /mnt/shared-drive/seedbox
superseedr to-standalone
```

`to-shared` writes layered shared files from the current standalone config. `to-standalone` reads the active shared config and writes local standalone files. Neither command modifies launcher sidecars by itself.

## TUI Path Rows

The Help menu's Paths section shows the effective settings, log, watch, shared inbox, cluster role, and runtime role for the current run. For a scriptable version, use `superseedr show-configs`.
