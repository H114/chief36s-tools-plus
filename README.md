# Chief36S Tools++

![Python 3.10+](https://shields.io)
![License: MIT](https://shields.io)
![Platform: Windows | macOS | Linux](https://shields.io)
![Version 2.0.0](https://shields.io)

One Python file with every tool you need for an R36S, R46H (and clones) games
card: parallel box art & game metadata without ScreenScraper, cross-folder
deduplication, 1G1R USA-first region filtering, corrupt ROM quarantine,
port cover auto-detection, SD filesystem repair, safe eject, backups,
reports, and ADB tools over a USB cable.

<img width="1024" height="914" alt="Screenshot" src="https://github.com/user-attachments/assets/c07cae1b-1ceb-4b51-a802-d3552315fca8" />


> **Credits:** Originally created by **ChiefByAD** ([Chief36S Tools v1.3.1](https://github.com)).
> Extended Edition (**Chief36S Tools++ v2.0.0**) modified and expanded by **H114**.

---

## What's New in `v2.0.0` (Extended Edition)

- **27 Supported Systems:** Expanded from 9 systems to 27 console, handheld, and arcade folders (`gb`, `gbc`, `gba`, `nes`, `snes`, `n64`, `nds`, `virtualboy`, `pokemini`, `mastersystem`, `megadrive`, `gamegear`, `sega32x`, `segacd`, `saturn`, `dreamcast`, `psx`, `psp`, `pcengine`, `ngp`, `wonderswan`, `atari2600`, `atari7800`, `lynx`, `neogeo`, `mame`, `fbneo`).
- **Zipped ROM Byte-Hashing:** Uncompressed `.zip` MD5 hashing matches identical ROMs even when one copy is zipped and another is unzipped (or compressed differently).
- **6× Parallel Cover Downloads & 3-Thread Metadata Scraping:** Uses `ThreadPoolExecutor` for fast cover fetching and Libretro DAT + Wikipedia metadata (`Fetch Game Details`).
- **1G1R Region Filter (`Keep 1 Region (USA First)`):** Keeps the best regional version per game (`USA`/`World` > `Europe`/`En` > `Japan`, favoring retail over `Beta`/`Proto`/`Demo`) and deletes extra regional copies and covers.
- **Corrupt ROM Quarantine:** Checks `.zip` archives (`testzip()`), 0-byte/unreadable files, PSP `.cso`/`.iso` headers, and `.cue`/`.bin` pairs, moving broken files safely into `<system>/corrupt/`.
- **Unified Cover & Media Cleanup:** Migrates valid `media/images/` and `media/boxes/` covers into `images/`, wipes bloated `media/` and `videos/` folders, and deletes orphan/duplicate images.
- **`[BETA]` Port Covers & Details:** Inspects `.port.json`, Android APK/OBB package names, `.exe` binaries, and `.sh` scripts in `ports/`, fetches covers and descriptions, standardizes `.png` covers to `480×640` (pure Python `tkinter` + `zlib`), and rebuilds `ports/gamelist.xml` in one click.
- **SD Card Repair & Deep Cleaning:** Includes **Repair Card Filesystem** (`chkdsk /f` with UAC elevation), **Clean `FOUND.000` Fragments**, **Clean Empty System Folders**, **Clean Backup Files**, **Delete Orphan Saves**, and **Clean Ports**.
- **AFK Batch Runner & Keep-Awake:** Select multiple tools in any order; automatically sorts them into the safest execution pipeline (`backup` → `organize` → `dedupe` → `1G1R` → `quarantine` → `cleanup` → `covers` → `details` → `verify`) while keeping Windows awake (`SetThreadExecutionState`).
- **1-Click Safe Eject (`⏏ Eject SD Card`):** Safely unmounts Card 2 directly from the sidebar.

---

## First run: choose your OS

The first time you start Chief36S Tools++, a setup screen asks which
system runs on your handheld: **dArkOS / Linux** or **andr36oid**. You then only
see tools that work on your system:

- **Linux / EmulationStation (`dArkOS`, `ArkOS`, `DAVOS`, `ROCKNIX`, `AmberELEC`, `Knulli`, `Batocera`):**
  All SD card management, cover/metadata scraping, port tools, and repair tools—plus
  Boot Logo Check, Theme Folder Check, and Custom Files Check.
- **andr36oid (Android):** All SD card tools plus ADB cable tools, Check andr36oid Update,
  Send Wallpaper, and the dashboard layout cards.

Your choice is saved in `~/.chief36s-tools.json` in your home folder
(never next to the script), together with your favorites, settings and
window size. Switch any time with the **YOUR OS** buttons in the
sidebar; tools re-filter instantly. **Reset Setup** in the sidebar
forgets the OS choice and shows the setup screen again (favorites and
settings are kept).

## Appearance, favorites, settings and shortcuts

- **Theme Dark / Light**, **accent Purple / Blue / Green**, **Grid /
  List view** and **Default / A-Z sort** for All Tools, in the row
  under the title. Everything applies instantly without restarting
  and is remembered. Both themes keep readable contrast; the Chief
  cloud (`++`) keeps its identity.
- **Command palette:** press **Ctrl+K**, type to filter, arrow keys
  to choose, Enter to run, Esc to close. Only tools for your OS show.
- **Recently Used** in the sidebar keeps the last 8 tools you ran,
  most recent first. The header shows your OS, how many tools are
  visible, your favorites count and the current appearance. A small
  toast banner confirms when a tool finishes, ok or error.

## Favorites and settings

- Tap the **star** on any tool card to pin it. Pinned tools appear in
  the **Favorites** group at the top of the sidebar, with a friendly
  hint when you have none yet. Sidebar groups show how many tools
  they contain for your OS.
- **Settings** in the sidebar: *Confirm removals* asks before
  destructive cleanup tools, app removal, Restart R36S and
  the Card Speed Test; *Auto-save log* appends every log
  line to `~/Documents/chief36s-log.txt`.
- **⏏ Eject SD Card** in the sidebar safely unmounts Card 2 when no
  task is running.
- The log shows timestamps, errors in red and successes in green. The
  status line shows the last tool you ran, whether it succeeded, and
  when. Hovering a card shows a tooltip, and the window remembers its
  size and position.

| Shortcut | Action |
| --- | --- |
| Ctrl+K | Command palette: search and run a tool |
| Ctrl+F | Focus the search box |
| Ctrl+L | Clear the log |
| Ctrl+1 to Ctrl+9 | Switch sidebar group |
| Esc | Clear the search box |

Group and clear-log shortcuts do not fire while you are typing in a
text field (the search box itself still accepts them).

## Features

**Games**

- List All Games: every game per system, with sizes, cover status and a total
- Find a Game: search your card by game name
- Rename One Game and Move Game to Folder: game, cover, save and
  state renamed/moved together, with a preview first and never
  overwriting an existing file
- Fix Wrong Folders: batch-move misplaced games, covers, saves and `.bin`/`.cue` pairs
- Remove Cross-Folder Dupes: byte-identical duplicate removal across all 27 folders (with uncompressed `.zip` ROM hashing)
- Clean Orphan & Dup Covers: unify `media/` into `images/`, wipe bloated `media/` & `videos/` folders, and remove orphan/duplicate covers
- Keep 1 Region (USA First): 1G1R region filter (`USA`/`World` > `Europe`/`En` > `Japan`)
- Quarantine Corrupt ROMs: move broken `.zip`, 0-byte, bad PSP `.cso`/`.iso`, and broken `.cue` files into `<system>/corrupt/`
- Card Info, Find Card, Largest Games, Recently Added, Games per System chart
- Install New Games from Downloads and Sort ROMs from Downloads

**Covers & Names**

- Covers for all systems or one folder (6× parallel downloads), from the libretro thumbnail
  repositories (box art first, then title screens, then snaps).
  Existing covers are skipped, duplicate cover files are cleaned up,
  and rerunning never creates duplicates.
- Fetch Game Details: populate `desc`, `developer`, `publisher`, `releasedate`, `genre` and `players` from Libretro DATs & Wikipedia without modifying images
- `[BETA]` Port Covers & Details: inspect `.port.json`, APK/OBB packages, `.exe` and `.sh` files in `ports/`, download covers & descriptions, standardize PNG covers to `480×640`, and rebuild `ports/gamelist.xml`
- Preview Name Fixes, then Fix Names for real (saves and covers are
  renamed along with the game)
- Find Duplicates (look only) and Remove Duplicates (only byte-identical
  files; the first copy always stays)
- Games Without Covers, Verify Gamelists, Wrong Folder Check

**Card**

- Back Up Card 2, Back Up Saves Only and Back Up Save States, into
  your Documents folder
- BIOS Check and Ports & Tools Check (look only)
- Orphan Saves Check: saves whose game file is gone (look only)
- Card Speed Test: write/read speed in MB/s; the temp file is always
  deleted afterwards, even on error
- Create Folders, Card Health Report (free space, size per system)
- Open Card Folder and Open Backups Folder in your file manager
- Repair Card Filesystem: run Windows `chkdsk /f` on Card 2 to fix directory & cross-link errors
- Clean `FOUND.000` Fragments: delete hidden `chkdsk` `FOUND.000` folders & `.CHK` files
- Clean Empty System Folders: remove ROM folders that contain 0 games and 0 saves

**Extra Tools**

- AFK Batch Runner: tick multiple tools—automatically sorted in optimal order (`backup` → `cleanup` → `covers` → `details` → `verify`) while keeping Windows awake
- Clean Backup Files (`.bak`, `.bac`, `.tmp`, `.part`, `gamelist.backup.xml`)
- Delete Orphan Saves (saves/states whose game no longer exists)
- Clean Ports (duplicate `.sh` scripts & orphan port covers safely)
- Create Games Page (HTML) and Export Games CSV
- Doctor Report: Python, adb, card, config and Documents health in
  one copyable report
- Export Settings / Import Settings (validated JSON), and Clear
  Cover Cache (only this tool's own thumbnail cache; covers on the
  card stay)
- Clean Junk Files (`.DS_Store`, `Thumbs.db`, `._*`; games are never touched)
- Create Music Folder, Open Downloads Folder
- andr36oid only: Check andr36oid Update, Send Wallpaper, Dashboard Layout

**dArkOS / Linux** (shown when dArkOS / Linux is your chosen OS)

- Boot Logo Check: finds `logo.bmp` on card 1 (BOOT) and verifies it
  is a 640x480 BMP
- Theme Folder Check: lists the themes installed on card 2
- Custom Files Check: loading image, wallpaper and screensaver files
- All three are look-only and never overwrite anything

**R36S via Cable (ADB)** (only shown when andr36oid is your chosen OS)

- Choose Apps to Remove (essential and system apps are protected)
- Take Screenshot, Record Screen 15s, R36S Info, View Errors
- Install APK, Send File to R36S, Restart R36S

## Requirements

- Python 3.10 or newer, with Tkinter (included in the standard
  python.org installers for Windows and macOS; on Linux install your
  distro's `python3-tk` package)
- No third-party packages: standard library only
- For the ADB tools: Android platform-tools (`adb`) on your PATH, or
  unzipped into your Downloads folder
- An internet connection for fetching box art, metadata and update checks

## How to run

Download `chief36s_tools_plus.py` (or `chief36s_tool++.py`), then:

**Windows**

```powershell
py chief36s_tools_plus.py
