<p align="center">
  <img src="assets/icon.png" width="128" height="128" alt="Session Pouch hamster holding chat bubbles">
</p>

<h1 align="center">Session Pouch</h1>

<p align="center"><strong>Back up Claude Code, Codex and Antigravity conversations to your NAS, a disk or a folder on your Mac.</strong></p>

<p align="center">
  <img src="https://img.shields.io/github/v/release/Joowonoil/SessionPouch?label=Latest%20release&amp;color=orange" alt="Latest release">
  <img src="https://img.shields.io/github/downloads/Joowonoil/SessionPouch/total?label=GitHub%20Downloads&amp;color=green" alt="GitHub Downloads">
  <img src="https://img.shields.io/badge/Price-Free-green" alt="Free">
  <img src="https://img.shields.io/badge/macOS-13%2B-blue" alt="macOS 13+">
  <img src="https://img.shields.io/badge/Architecture-Apple%20Silicon-purple" alt="Apple Silicon">
</p>
<p align="center"><a href="https://github.com/Joowonoil/SessionPouch/releases/latest/download/SessionPouch.dmg">Download the DMG</a> · <a href="https://ramterstudio.com/session-pouch/">Website</a> · <a href="https://github.com/Joowonoil/SessionPouch/issues">Issues</a></p>
<p align="center"><a href="https://github.com/sponsors/Joowonoil"><img src="assets/sponsor-hamster.svg" height="74" alt="Feed the hamster on GitHub Sponsors"></a></p>

> This is the official distribution, documentation and issue-tracking repository for Session Pouch. The app is free. Its source code is private.

<p align="center"><img src="assets/screenshots/hero.webp" width="490" alt="The menu bar and Session Pouch showing a backup to the example garden-nas server"></p>

<p align="center"><img src="assets/screenshots/promo.jpg" width="900" alt="Session Pouch: keep your Claude Code chats past 30 days"></p>

## Installation

1. Download [SessionPouch.dmg](https://github.com/Joowonoil/SessionPouch/releases/latest/download/SessionPouch.dmg) and open it.
2. Drag Session Pouch to Applications, open it and click the hamster in the menu bar.
3. Choose the tools to back up and a destination. Use **Back Up Now** for the first copy.

## Why keep a backup?

Claude Code cleans up conversations older than 30 days by default. Losing a laptop or erasing it for a fresh install can also take your only copy. A backup on a separate disk or NAS gives you somewhere to recover from.

## Features

- **Incremental backups.** Save all three tools together in a folder on this Mac, on an external or shared disk, or on an SSH server such as a NAS. Appended transcripts send only new data. Deleting a local file leaves its archive intact.
- **Scheduled and session-end backups.** Enable the Claude session-end hook to save Claude conversations as you finish. With background backups enabled, an agent checks the schedule hourly even after the menu bar app quits. It backs up tools when they are due.
- **Claude retention.** A button in Settings sets the user preference `cleanupPeriodDays` to 3,650 days. A policy set by your administrator takes precedence.
- **Claude restore.** Search the archive and return a session to its original project while preserving existing files. Codex and Antigravity support backup only in 1.0.0.
- **Menu bar progress.** Follow the run next to the hamster icon, or open the panel to see overall, file and per-tool progress.
- **Appearance and updates.** Choose Studio or Paper and one of three hamster icons. Sparkle can check for and install updates automatically.

| Studio home | Backup in progress | Paper home |
| --- | --- | --- |
| <img src="assets/screenshots/home.webp" width="270" alt="Last backup and enabled tools"> | <img src="assets/screenshots/backup.webp" width="270" alt="Overall, current file and per-tool progress"> | <img src="assets/screenshots/paper.webp" width="270" alt="Paper theme in dark mode"> |

| Destination settings | Restore a Claude session |
| --- | --- |
| <img src="assets/screenshots/settings.webp" width="320" alt="Example SSH destination and Claude retention settings"> | <img src="assets/screenshots/restore.webp" width="320" alt="Search results for example garden conversations"> |

Menu bar progress · <img src="assets/screenshots/menu.webp" width="49" height="18" alt="Hamster and progress bar">

## Privacy

Session Pouch has no telemetry or analytics. Conversation data goes only to the backup destination you choose. The app contacts RamterStudio for the Sparkle update feed. Anyone with read access to your archive, including the NAS administrator, can read the contents, session titles and first questions.

## Recover files without Session Pouch

The archive contains standard gzip files. Open the folder for your Mac under `Session Pouch/` at the destination. Its `README.md` gives commands using actual paths in that archive. For an appended log, pick the desired generation (the highest number is the latest). For example, from that Mac’s archive folder:

```sh
cat "./claude/history.jsonl.d/g001/"*.gz | gunzip > "./restored-history.jsonl"
```

This reconstructs one generation of Claude’s history file in the current directory. Choose an unused output filename. For a versioned file such as a database, use `gunzip -c` on the desired timestamped gzip file, as shown in the archive README.

## FAQ

**Which files are backed up?**

Each enabled tool includes its root-level `history.jsonl` if present. Default roots and additional files are listed below.

| Tool | Default root | Additional files |
| --- | --- | --- |
| Claude Code | `~/.claude/` | `projects/<project>/*.jsonl`, the project’s `memory/` tree, and each session’s `subagents/` JSONL transcripts (recursive), direct `*.meta.json` files and `tool-results/` tree. |
| Codex | `~/.codex/` | `session_index.jsonl` and recursive `rollout-*.jsonl` or `rollout-*.jsonl.zst` files under both `sessions/` and `archived_sessions/`. |
| Antigravity CLI | `~/.gemini/antigravity-cli/` | `conversation_summaries.db`, `conversations/*.db` and the `brain/` tree. |

The scanner skips symbolic links, temporary and lock files, SQLite sidecar files and known credential filenames such as `auth.json`.

**How much space and time does a backup take?** In one measured first backup, about 36 GB of source files became about 20 GB of gzip data. Later runs with a few MB of changes finished in seconds. Results depend on your files, destination and connection.

**Can I continue after reinstalling or moving to a new Mac?** Select the same destination. With the same Mac name, Session Pouch can continue in the existing archive. A different name creates a new folder.

**What if I uninstall the app?** Your backup stays in the folder, on the disk or on the server you selected. The README and gzip files remain usable.

## System requirements

- macOS 13 or later on Apple Silicon.
- The 1.0.0 app interface is in English.

## License and feedback

Session Pouch and the materials in this repository are proprietary. See [LICENSE](LICENSE). For bugs or feature requests, [open an issue](https://github.com/Joowonoil/SessionPouch/issues). For private feedback, email [contact@ramterstudio.com](mailto:contact@ramterstudio.com).
