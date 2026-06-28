# Automation and CLI

[Home](Home) · [TUI Manual](TUI-Manual) · [Torrents](Torrents) · [Automation & CLI](Automation-and-CLI) · [Shared Config](Shared-Config) · [Troubleshooting](Troubleshooting) · [Theme Reference](Theme-Reference) · [Repository Docs](Repository-Docs)

![CLI](https://img.shields.io/badge/CLI-89b4fa?style=flat-square&labelColor=313244) ![JSON](https://img.shields.io/badge/JSON-74c7ec?style=flat-square&labelColor=313244) ![Journal](https://img.shields.io/badge/Journal-fab387?style=flat-square&labelColor=313244) ![RSS](https://img.shields.io/badge/RSS-b4befe?style=flat-square&labelColor=313244)

Superseedr's automation model is local and file-oriented. Commands write control requests for a running client, route through the shared inbox in shared mode, or apply supported offline mutations directly.

Deep reference: [CLI Guide](https://github.com/Jagalite/superseedr/blob/main/docs/cli.md), [Configuration and Backup Files](https://github.com/Jagalite/superseedr/blob/main/docs/configuration-and-backups.md), and [Synthetic Benchmark and Load Testing](https://github.com/Jagalite/superseedr/blob/main/docs/synthetic-benchmark.md).

## Quick Commands

```bash
superseedr --json status
superseedr status --follow
superseedr torrents
superseedr journal
superseedr show-configs
superseedr stop-client
```

## Add and Control

```bash
superseedr add "/path/to/example.torrent"
superseedr add "magnet:?xt=urn:btih:..."
superseedr pause <INFO_HASH_HEX_OR_PATH>
superseedr resume <INFO_HASH_HEX_OR_PATH>
superseedr remove <INFO_HASH_HEX_OR_PATH>
superseedr purge <INFO_HASH_HEX_OR_PATH>
superseedr priority <INFO_HASH_HEX_OR_PATH> <FILE_INDEX_OR_PATH> <skip|normal|high>
```

## Watch Folder

When a watch folder is configured, Superseedr archives processed files after handling them so the queue stays deterministic and auditable.

| File Type | Action |
| :--- | :--- |
| `.torrent` | Adds a torrent from a torrent file. |
| `.magnet` | Adds a magnet link stored as text. |
| `.path` | Adds a torrent from a referenced torrent-file path. |
| `.control` | Applies queued control requests such as pause, resume, remove, purge, and priority changes. |
| `shutdown.cmd` | Requests graceful shutdown of the running client or shared leader. |

## Status API

Superseedr periodically writes runtime state to JSON for health checks, dashboards, and lightweight automation.

```bash
superseedr status
superseedr status --follow
superseedr status --interval 5
superseedr status --stop
```

In Docker, set the update interval with:

```bash
SUPERSEEDR_OUTPUT_STATUS_INTERVAL=5
```

## RSS

Open RSS in the TUI with `r`.

| Key | Action |
| :--- | :--- |
| `s` | Sync feeds now. |
| `a` | Add a feed or rule where focused. |
| `D` | Delete the focused RSS item. |
| `Space` | Toggle the focused RSS item. |
| `Y` | Download the selected Explorer item if it has not already been downloaded. |

RSS download history is persisted and capped at 1000 entries; oldest entries are pruned first.
