<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Jagalite/superseedr-assets/main/superseedr_logo_transparent.gif">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Jagalite/superseedr-assets/main/superseedr_logo.gif">
  <img alt="Superseedr Logo" src="https://raw.githubusercontent.com/Jagalite/superseedr-assets/main/superseedr_logo.gif">
</picture>

# Superseedr Wiki

[Home](Home) · [TUI Manual](TUI-Manual) · [Torrents](Torrents) · [Automation & CLI](Automation-and-CLI) · [Shared Config](Shared-Config) · [Troubleshooting](Troubleshooting) · [Theme Reference](Theme-Reference) · [Repository Docs](Repository-Docs)

![General](https://img.shields.io/badge/General-cba6f7?style=flat-square&labelColor=313244) ![Torrents](https://img.shields.io/badge/Torrents-a6e3a1?style=flat-square&labelColor=313244) ![Graphs](https://img.shields.io/badge/Graphs-94e2d5?style=flat-square&labelColor=313244) ![Legends](https://img.shields.io/badge/Legends-fab387?style=flat-square&labelColor=313244) ![Screens](https://img.shields.io/badge/Screens-74c7ec?style=flat-square&labelColor=313244) ![Paths](https://img.shields.io/badge/Paths-89b4fa?style=flat-square&labelColor=313244) ![Build](https://img.shields.io/badge/Build-f9e2af?style=flat-square&labelColor=313244)

Superseedr is a Rust BitTorrent client for the terminal: high-performance TUI, realtime swarm observability, Docker/VPN workflows, file-based automation, RSS ingestion, and shared cluster mode.

This wiki mirrors the in-app help menu: same sections, same action colors, and the same practical controls. In the TUI, press `m` to open the manual and use `Tab` / `Shift+Tab` to move through the sections.

```text
╭──────────────────────── Superseedr Help ────────────────────────╮
│ General   Torrents   Graphs   Legends   Screens   Paths   Build │
│                                                                  │
│  key / signal             action                                 │
│  ─────────────────────────────────────────────────────────────   │
│  [m]                      open or close the full manual          │
│  [/]                      search help and active list views      │
│  [<] [>]                  cycle UI themes                       │
╰──────────────────────────────────────────────────────────────────╯
```

## Start Here

For the opt-in directory layout introduced in v1.0.16, see [XDG Directories](XDG-Directories).

| Need | Page | Shortcut |
| :--- | :--- | :--- |
| Run Superseedr and learn the keyboard | [TUI Manual](TUI-Manual) | `superseedr`, then `m` |
| Add torrents, magnets, and files | [Torrents](Torrents) | `a`, paste, or `superseedr add` |
| Script or inspect a running client | [Automation & CLI](Automation-and-CLI) | `superseedr status`, `journal`, `torrents` |
| Use one shared catalog across hosts | [Shared Config](Shared-Config) | `set-shared-config`, `status` |
| Diagnose speed, paths, Docker, or privacy | [Troubleshooting](Troubleshooting) | `show-configs`, `journal` |
| Match the TUI help/menu palette | [Theme Reference](Theme-Reference) | `<` / `>` in the TUI |
| Jump into deeper repo docs | [Repository Docs](Repository-Docs) | architecture, CLI, config, fuzzing, benchmarks |

## Install

Download installers from the [releases page](https://github.com/Jagalite/superseedr/releases), or install with a package manager:

```bash
cargo install superseedr
brew install superseedr
# Arch Linux / AUR
yay -S superseedr
```

Then launch:

```bash
superseedr
```

## Core Workflows

| Workflow | Summary |
| :--- | :--- |
| TUI-first desktop client | Run `superseedr`, add torrents with `a`, paste magnets or torrent paths, and watch swarm health in realtime. |
| Browser / OS integration | Release installers include magnet and torrent file handler support. |
| Headless automation | Use `superseedr add`, `status`, `journal`, `pause`, `resume`, `remove`, `purge`, and `priority` from another terminal. |
| Docker + VPN | Route traffic through Gluetun with dynamic forwarded-port reloads. |
| Shared cluster | Point every host at the same shared root; one leader consumes shared commands while followers keep seeding. |
| Private builds | Build with public discovery disabled by omitting default DHT/PEX features. |

## Deeper Repository Docs

The wiki keeps the TUI-style manual concise. For deeper reference material, see [Repository Docs](Repository-Docs), which links the relevant files from the main repository and separates current docs from planning/history docs.

## Visual Language

The wiki uses the default TUI help palette as visual anchors:

| Help Section | Color | Meaning |
| :--- | :--- | :--- |
| General | `#cba6f7` | mode changes, global navigation |
| Torrents | `#a6e3a1` | add/confirm/replay workflows |
| Graphs | `#94e2d5` | chart, refresh, and theme controls |
| Legends | `#fab387` | peer flags, disk metrics, self-tuning labels |
| Screens | `#74c7ec` | screen-specific controls |
| Paths | `#89b4fa` | runtime paths and config locations |
| Build | `#f9e2af` | feature set and private/public mode notes |
