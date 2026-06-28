# Torrents

[Home](Home) · [TUI Manual](TUI-Manual) · [Torrents](Torrents) · [Automation & CLI](Automation-and-CLI) · [Shared Config](Shared-Config) · [Troubleshooting](Troubleshooting) · [Theme Reference](Theme-Reference) · [Repository Docs](Repository-Docs)

![Torrents](https://img.shields.io/badge/Torrents-a6e3a1?style=flat-square&labelColor=313244) ![Paste](https://img.shields.io/badge/Paste-94e2d5?style=flat-square&labelColor=313244) ![Queue](https://img.shields.io/badge/Queue-f9e2af?style=flat-square&labelColor=313244) ![Remove](https://img.shields.io/badge/Remove-f38ba8?style=flat-square&labelColor=313244)

## Add Torrents

| Method | How |
| :--- | :--- |
| TUI file picker | Press `a`, choose a `.torrent` file, then confirm with `Y`. |
| Paste | Paste a magnet link or torrent file path directly into the TUI. |
| CLI | Run `superseedr add` from another terminal. |
| Browser / OS handler | Use the installer-provided magnet or torrent file integration. |

```bash
superseedr add "/path/to/example.torrent"
superseedr add "magnet:?xt=urn:btih:..."
superseedr add --path "/downloads/linux" "/path/to/example.torrent"
superseedr add --validated "/path/to/already-checked.torrent"
```

Inputs may be `.torrent` paths, magnet links, or comma-joined magnet links with no whitespace between entries.

## Torrent Actions

| Key / Command | Action |
| :--- | :--- |
| `p` | Pause or resume the selected torrent. |
| `d` | Remove the selected torrent from the catalog. |
| `D` | Remove the selected torrent and delete files after confirmation. |
| `superseedr pause <target>` | Pause by info hash or unique file path. |
| `superseedr resume <target>` | Resume by info hash or unique file path. |
| `superseedr remove <target>` | Remove by info hash or unique file path. |
| `superseedr purge <target>` | Remove and delete files by info hash or unique file path. |

A target can be either an info hash or a unique file path belonging to the torrent. If a path matches more than one torrent, use the info hash.

## Table Control

| Key | Action |
| :--- | :--- |
| `h` / `l` or `Left` / `Right` | Move between table header columns. |
| `s` | Sort by the focused table column. |
| `S` | Clear manual sorting and resume automatic sorting. |
| `x` | Toggle anonymized names where available. |

## File Priorities

The file browser preview supports selective downloading before confirm:

| Key | Action |
| :--- | :--- |
| `Space` / `p` | Cycle the selected file or folder priority. |
| `P` | Cycle all file priorities. |
| `e` | Expand all preview folders. |
| `c` | Collapse all preview folders. |
| `Y` | Confirm the file-browser action. |

## Journal Replay

Open the event journal with `J`. Archived torrent, magnet, and path sources can be replayed with `Y`, which is useful for recovering from interrupted ingest or rebuilding catalog state.
