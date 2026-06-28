# Repository Docs

[Home](Home) · [TUI Manual](TUI-Manual) · [Torrents](Torrents) · [Automation & CLI](Automation-and-CLI) · [Shared Config](Shared-Config) · [Troubleshooting](Troubleshooting) · [Theme Reference](Theme-Reference) · [Repository Docs](Repository-Docs)

![Docs](https://img.shields.io/badge/Docs-89b4fa?style=flat-square&labelColor=313244) ![Engineering](https://img.shields.io/badge/Engineering-94e2d5?style=flat-square&labelColor=313244) ![Plans](https://img.shields.io/badge/Plans-f9e2af?style=flat-square&labelColor=313244)

The wiki is the user-facing manual. The repository docs are the deeper source material for configuration, operations, internals, testing, and project history.

Most files under `docs/` are relevant reference docs. A few are implementation plans; those are grouped separately so they do not read like current user instructions.

## User and Operator Docs

| Doc | Use it for |
| :--- | :--- |
| [FAQ](https://github.com/Jagalite/superseedr/blob/main/docs/FAQ.md) | Common questions, safety/privacy notes, terminology, and speed basics. |
| [CLI Guide](https://github.com/Jagalite/superseedr/blob/main/docs/cli.md) | Full command behavior for `add`, `status`, `journal`, `pause`, `resume`, `remove`, `purge`, priority, and JSON output. |
| [Shared Config Cluster Mode](https://github.com/Jagalite/superseedr/blob/main/docs/shared-config.md) | Multi-host shared catalog setup, leader/follower behavior, paths, inboxes, and recovery notes. |
| [Configuration and Backup Files](https://github.com/Jagalite/superseedr/blob/main/docs/configuration-and-backups.md) | Where settings, catalog, status, logs, backups, launcher sidecars, and recovery mirrors live. |
| [Tuning Design Notes](https://github.com/Jagalite/superseedr/blob/main/docs/tuning.md) | Resource tuning concepts, knobs, and self-tuning behavior. |
| [Roadmap](https://github.com/Jagalite/superseedr/blob/main/docs/ROADMAP.md) | Planned project direction and upcoming capabilities. |
| [Changelog](https://github.com/Jagalite/superseedr/blob/main/docs/CHANGELOG.md) | Release history and notable changes. |

## Engineering Reference

| Doc | Use it for |
| :--- | :--- |
| [Architecture](https://github.com/Jagalite/superseedr/blob/main/docs/architecture.md) | Core runtime, BitTorrent engine, actors/effects, storage, networking, and TUI architecture. |
| [Fuzzing](https://github.com/Jagalite/superseedr/blob/main/docs/fuzzing.md) | Property tests, model-based fuzzing, and chaos coverage for the torrent manager and protocol code. |
| [Integration Harness](https://github.com/Jagalite/superseedr/blob/main/docs/integration-harness.md) | End-to-end test harness layout and integration testing workflow. |
| [Synthetic Benchmark and Load Testing](https://github.com/Jagalite/superseedr/blob/main/docs/synthetic-benchmark.md) | Synthetic swarm/load testing, benchmark feature builds, and scaling scenarios. |

## Planning / Historical Design Docs

These are useful for context, but treat them as plans or implementation history rather than current user-facing instructions.

| Plan | Context |
| :--- | :--- |
| [DHT Ownership Plan](https://github.com/Jagalite/superseedr/blob/main/docs/dht-ownership-plan.md) | Design/ownership plan for DHT runtime evolution. |
| [Integration E2E Automation Plan](https://github.com/Jagalite/superseedr/blob/main/docs/integration-e2e-automation-plan.md) | Automation plan for end-to-end integration coverage. |

## Root Project Docs

| Doc | Use it for |
| :--- | :--- |
| [README](https://github.com/Jagalite/superseedr/blob/main/README.md) | Landing page, install notes, Docker overview, and feature summary. |
| [Contributing](https://github.com/Jagalite/superseedr/blob/main/CONTRIBUTING.md) | How to contribute to the project. |
| [Code of Conduct](https://github.com/Jagalite/superseedr/blob/main/CODE_OF_CONDUCT.md) | Community standards. |
