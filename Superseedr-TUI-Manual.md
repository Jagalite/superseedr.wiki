# superseedr Manual & Help

**Settings Path:** ~/.config/superseedr/settings.toml
**Log File:** ~/.local/share/superseedr/logs/app.log

---

## General Controls
* **Ctrl +**: Zoom in (increase font size)
* **Ctrl -**: Zoom out (decrease font size)
* **q**: Quit the application
* **m**: Toggle this help screen
* **c**: Open Config screen
* **z**: Toggle Zen/Power Saving mode

## List Navigation & Sorting
* **↑ / ↓ / k / j**: Navigate torrents list
* **← / → / h / l**: Navigate between header columns
* **s**: Change sort order for the selected column

## Torrent Actions
* **p**: Pause / Resume selected torrent
* **d / D**: Delete torrent (D includes downloaded files)
* **a**: Open file picker to add a .torrent file
* **v**: Paste a magnet link or local file path to add
* **x**: Anonymize torrent names

## Graph & Panes
* **t / T**: Switch network graph time scale forward/backward
* **[ / ]**: Change UI refresh rate (FPS)

## Peer Flags Legend
* **■ (Sapphire)**: You are interested (DL Potential)
* **■ (Maroon)**: Peer is choking you (DL Block)
* **■ (Teal)**: Peer is interested (UL Opportunity)
* **■ (Peach)**: You are choking peer (UL Restriction)

## Disk Stats Legend
* **↑ (Read)**: Data read from disk
* **↓ (Write)**: Data written to disk
* **Seek**: Avg. distance between I/O ops (lower is better)
* **Latency**: Time to complete one I/O op (lower is better)
* **IOPS**: I/O Operations Per Second (total workload)

## Self-Tuning Legend
* **Best Score**: Score measuring if randomized changes resulted in optimal speeds
* **Next seconds**: Countdown to try a new random resource adjustment
* **(+/-)**: Random setting change between resources (Green=Good, Red=Bad)

## Session Stats
* **Level Up**: Upload data or keep a large library seeding to level up