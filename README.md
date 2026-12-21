# Sprout — Downloads & Auto-Updating Launcher

Public download hub for **Sprout** builds and the auto-updating launcher. (Game source code is kept in a private repository.)

## Quick Start

Download the launcher for your OS from the **[Latest Release](https://github.com/ChupkithModder/sprout-releases/releases/latest)**:

### Windows
1. Put `SproutLauncher.exe` in its own folder (e.g. `Desktop\Sprout\`).
2. Double-click `SproutLauncher.exe`. It downloads the latest `Sprout-Windows.zip` automatically, unpacks it into `game\`, and launches Sprout.
3. Next time you run it, it updates automatically if a newer release is out.

### Debian / Linux
1. Download `SproutLauncher-Linux.sh` into its own folder:
   ```bash
   chmod +x SproutLauncher-Linux.sh
   ./SproutLauncher-Linux.sh
   ```
2. It requires only `curl` and `tar` (`sudo apt install curl tar`). It downloads the latest `Sprout-Linux.tar.gz`, marks `Sprout.x86_64` executable, and launches the game.

## Saves & Flags
- **Saves are preserved across updates** (they live in `%USERPROFILE%\AppData\LocalLow\...` on Windows and `~/.config/unity3d/...` on Linux).
- Launcher flags:
  - `--check` — show installed vs latest version and exit
  - `--force` — re-download the latest release
  - `--no-launch` — update without launching
  - Any other flags pass straight through to the game (e.g. `-screen-fullscreen 1`).

## Playing Together
Host via **Play together → Open my world** and share your LAN IP / room code (or join from **Nearby LAN Games**).
