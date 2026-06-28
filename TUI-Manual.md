# TUI Manual

[Home](Home) · [TUI Manual](TUI-Manual) · [Torrents](Torrents) · [Automation & CLI](Automation-and-CLI) · [Shared Config](Shared-Config) · [Troubleshooting](Troubleshooting) · [Theme Reference](Theme-Reference) · [Repository Docs](Repository-Docs)

![General](https://img.shields.io/badge/General-cba6f7?style=flat-square&labelColor=313244) ![Search](https://img.shields.io/badge/Search-74c7ec?style=flat-square&labelColor=313244) ![Open](https://img.shields.io/badge/Open-b4befe?style=flat-square&labelColor=313244) ![Danger](https://img.shields.io/badge/Danger-f38ba8?style=flat-square&labelColor=313244)

The TUI manual is available inside Superseedr with `m`. It is organized into the same sections shown here: General, Torrents, Graphs, Legends, Screens, Paths, and Build.

## General

### Help Navigation

| Key | Action |
| :--- | :--- |
| `m` | Open the full manual from the normal screen; close it from Help. |
| `Esc` / `q` | Close Help when search is not active. |
| `Tab` / `Shift+Tab` | Move between help sections. |
| `h` / `l` or `Left` / `Right` | Move to previous or next help section. |
| `Up` / `Down` or `k` / `j` | Scroll visible help rows. |

### Search

| Key | Action |
| :--- | :--- |
| `/` | Open search in Help or in the active searchable view. Help search scans all help contents. |
| `Tab` while searching | Toggle fuzzy or regex matching. |
| `Enter` | Keep the search results and close the prompt. |
| `Esc` | Clear the search prompt. |
| `Ctrl+u` | Clear the current search query. |

### Global Routes

| Key | Action |
| :--- | :--- |
| `Q` | Quit the application. |
| `c` | Open Config. |
| `r` | Open RSS. |
| `J` | Open the event journal. |
| `M` | Open torrent management. |
| `z` | Toggle Zen / Power Saving mode. |

## Torrents

### Adding Torrents

| Key / Method | Action |
| :--- | :--- |
| `a` | Choose a `.torrent` file. |
| Paste | Paste a magnet link or torrent file path. |
| CLI | Run `superseedr add` from another terminal. |

### Torrent Actions

| Key | Action |
| :--- | :--- |
| `p` | Pause or resume the selected torrent. |
| `d` / `D` | Remove the selected torrent; `D` also removes files after confirmation. |

### Table Control

| Key | Action |
| :--- | :--- |
| `h` / `l` or `Left` / `Right` | Move between table header columns. |
| `s` | Sort by the focused table column. |
| `S` | Clear manual sorting and resume automatic sorting. |

## Graphs

| Key | Action |
| :--- | :--- |
| `t` / `T` | Switch graph time scale forward or backward. |
| `g` / `G` | Switch chart panel view forward or backward. |
| `[` / `]` | Change UI refresh rate. |
| `<` / `>` | Cycle UI theme. |
| `x` | Anonymize torrent names. |

## Legends

### DHT Wave

| Row | Meaning |
| :--- | :--- |
| DHT panel | Power multiplier, active queries, and unique peers found in the last 10 seconds. |

### Peer Flags

| Marker | Meaning |
| :--- | :--- |
| Blue | You are interested; download potential. |
| Red | Peer is choking you; download blocked. |
| Teal | Peer is interested; upload opportunity. |
| Peach | You are choking peer; upload restricted. |

### Disk Metrics and Self Tuning

| Metric | Meaning |
| :--- | :--- |
| Read | Data read from disk. |
| Write | Data written to disk. |
| Seek | Average distance between I/O operations; lower is better. |
| Latency | Time to complete one I/O operation; lower is better. |
| IOPS | I/O operations per second; total workload. |
| Self-Tune | Tuning state and countdown to the next adjustment cycle. |
| Resource rows | Current limits for peers, reads, writes, and reserve capacity. |
| Session Level | Current session level and progress to the next level. |

## Screens

### RSS

| Key | Action |
| :--- | :--- |
| `Tab` / `h` | Move RSS focus or swap Explorer with History. |
| `s` | Sync feeds now. |
| `a` / `D` / `Space` | Add, delete, or toggle the focused RSS item. |
| `Enter` | Confirm add or search input. |
| `Y` | Download the selected Explorer item if it has not been downloaded. |

### Torrent Management

| Key | Action |
| :--- | :--- |
| `Up` / `Down` or `k` / `j` | Move selection through visible torrents. |
| `h` / `l` or `Left` / `Right` | Move between table columns. |
| `s` | Sort by the focused column. |
| `x` | Toggle anonymized torrent names. |
| `Space` / `A` | Select the current torrent or all visible torrents. |
| `p` | Queue pause or resume for the current target set. |
| `d` / `D` | Queue remove, or purge files with `D`, for the current target set. |
| `Y` | Review queued commands; press `Y` again to submit. |
| `u` | Clear draft commands for the current target set. |

### Journal, Config, Browser, Delete Confirm

| Screen | Key | Action |
| :--- | :--- | :--- |
| Journal | `Tab` / `Shift+Tab` | Cycle event journal filters. |
| Journal | `Y` | Replay selected archived torrent, magnet, or path source. |
| Config | `Enter` | Start or confirm editing. |
| Config | `h` / `l` | Decrease or increase the focused value. |
| File Browser | `Y` | Confirm the current file-browser action. |
| Delete Confirm | `Y` | Confirm delete. |

## Paths

The in-app Help page includes runtime-specific rows for settings, logs, watch directories, shared inboxes, cluster role, runtime role, and feature set. Use `superseedr show-configs` for the same path data from the CLI.

| Row | Meaning |
| :--- | :--- |
| Settings | Effective local or shared settings file. |
| Log Files | Runtime log location. |
| Watch Dir / Host Watch | Local or shared watch-folder ingress. |
| Shared Inbox | Cluster-wide inbox used by the leader in shared mode. |
| Cluster | Current cluster role when available. |
| Runtime | Current runtime role when available. |

## Build

Build rows report whether DHT and PEX are included. A normal public-tracker build includes both. A private-tracker build can disable public discovery by compiling without default features.

| Row | Meaning |
| :--- | :--- |
| DHT | Included in normal builds; omitted in private builds without the `dht` feature. |
| PEX | Included in normal builds; omitted in private builds without the `pex` feature. |
| Private mode | Normal public-tracker feature set when DHT and PEX are present; private-tracker feature set when public discovery is disabled. |
