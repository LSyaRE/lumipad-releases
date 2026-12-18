# Lumipad

A fast, lightweight notepad for your desktop. Open it, write, and find your notes again later: writing a note should take less effort than deciding where to put it.

> **Language:** Lumipad is currently available in **Spanish only**. Support for more languages is planned for future updates.

![Lumipad showing a Markdown note with a task list and a Gantt chart](screenshots/diagrams-gantt.png)

## Features

- **Quick notes with tabs.** Keep several notes open at once. Everything saves automatically as you type.
- **Organized your way.** Group notes into folders, projects and categories.
- **Plain text or Markdown.** Choose the format per note. Markdown notes open in a clean preview; press Ctrl+E to edit.
- **Diagrams.** Draw flowcharts, sequence diagrams, Gantt charts, mind maps and more inside Markdown notes (Mermaid). They render offline, and ten ready-made templates are a click away.
- **Encrypted notes.** Protect sensitive notes with a password. Lumipad can keep that password in your password manager (NordPass, 1Password, Bitwarden, KeePassXC, Proton Pass, Dashlane or LastPass) and locks encrypted notes again after a period of inactivity.
- **Works with Obsidian.** Sync notes with an Obsidian vault, and import or export Markdown.
- **AI access, on your terms.** Lumipad includes an MCP server so AI assistants can read and write your notes, with access granted per folder or note, including read-only.
- **Automatic updates.** On Windows and Debian/Ubuntu, Lumipad tells you when a new version is out and installs it with one click.

| Flowcharts and tables | Ten diagram templates |
|---|---|
| ![A note with a flowchart and a table, with several notes open in tabs](screenshots/flowchart-and-tables.png) | ![The Note menu open on Insert diagram, listing the templates](screenshots/insert-diagram.png) |

**Encrypted notes** stay locked until you enter the password, or unlock them from your password manager:

![A locked encrypted note asking for its password, with an option to unlock it from NordPass](screenshots/encrypted-note.png)

## Download

Get the latest version from **[Releases](../../releases/latest)**.

| System | File | How to install |
|---|---|---|
| Windows | `.msi` | Double-click it |
| Debian / Ubuntu | `.deb` | `sudo apt install ./<file>.deb libwebkit2gtk-4.1-0` |
| Arch Linux | `PKGBUILD` + `.tar.gz` | Put both in one folder and run `makepkg -si` |
| Other Linux (x86_64) | `.tar.gz` | Extract it and run `com.luminesway.lumipad/bin/com.luminesway.lumipad` |

Java is bundled, so you don't need to install it. On Linux, WebKitGTK 4.1 and GTK 3 must be installed on your system.

The `latest.yml` and `latest-linux.yml` files in each release are used by the built-in updater; you don't need to download them.

## Updates

From version 0.2.1 on, Lumipad updates itself on Windows and Debian/Ubuntu. If you installed the Arch package or the `.tar.gz`, Lumipad shows a notice with a link when a new version is available.
