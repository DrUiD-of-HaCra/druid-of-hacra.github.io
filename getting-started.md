---
layout: post
title: Getting started with OpenSynd
permalink: /getting-started/
description: "Download OpenSynd 0.9.2 for Windows, point it at your Syndicate data, and start playing."
category_label: Setup guide
date: 2026-12-13 10:00:00 +0100
---
## Download OpenSynd 0.9.2

**Stage 4 is now available as a Windows x64 ZIP and public source code.** It is an early development release for testing.

- [Download OpenSynd 0.9.2 for Windows]({{ site.game_download }}).
- [Release notes and SHA256 checksums]({{ site.game_release }}).
- [Browse the source code]({{ site.game_repository }}/tree/v0.9.2).

## What you need

- Windows 10 or 11, x64.
- Your own original Syndicate game data. The GOG edition of **Syndicate Plus** is supported as a source of the base game's data.
- The latest [Microsoft Visual C++ x64 Redistributable](https://aka.ms/vc14/vc_redist.x64.exe). Install it if needed; no compiler or Visual Studio is required to play.

## Install and launch

1. Extract the **whole ZIP** to a writable folder, for example `C:\Games\OpenSynd-0.9.2`.
2. Open `freesynd.ini` in that folder with a text editor.
3. Set `data_dir` to the full path of your own game's `SYNDICAT\DATA` directory, without quotation marks. For example:

   ```ini
   data_dir = C:\Games\Syndicate Plus\SYNDICAT\DATA
   ```

4. Leave `freesynd_data_dir` empty, then run **Start-OpenSynd.cmd**.
5. Choose **New Game**. After a campaign checkpoint exists, **Continue Game** returns to the latest valid checkpoint.

The ZIP includes the executable, runtime libraries and engine assets. Original Syndicate assets are not included. The supplied profile skips an inherited checksum check that can reject GOG files; this does not remove the need for the original data.

## Settings and saves

- Settings are stored in `user/user.conf` beside the game.
- Campaign checkpoints are stored in `user/save/`. Keep that folder when upgrading; extract future releases into a new folder instead of overwriting your profile.
- These saves preserve campaign checkpoints, **not the exact state of a running mission**.
- **INTEGER** and **SCALE TO FIT** both preserve the picture's aspect ratio.
- Use **APPLY** to change display settings without restarting. Audio volume changes apply immediately.

## Building from source

Building is optional. It requires Visual Studio with Desktop development with C++, a Windows SDK, the CMake tools for Windows component, Python 3 on PATH, and an internet connection for the first dependency download.

Download or clone the [OpenSynd source]({{ site.game_repository }}/tree/v0.9.2), open PowerShell in its directory, then run:

```powershell
.\build.ps1
.\run.ps1 -GameData "C:\Games\Syndicate Plus\SYNDICAT\DATA" -SkipDataCheck
```

- Replace the example path with your installation's `SYNDICAT\DATA` folder.
- The build script sets up Conan locally and fetches the required dependencies.
- `-SkipDataCheck` bypasses the inherited data checksum check for GOG files.
- The executable is `build/windows-x64-release/game/opensynd.exe`.
- The source launcher keeps its default profile in `build/playtest-profiles/review/`, separate from the downloaded ZIP's portable profile.

## What has been checked

- The Windows x64 Release build passed all six included automated tests.
- The packaged executable was checked with GOG data in GAME01 and GAME02. Home restored the original camera view after zooming in and out on both maps.
- In Far East, the squad was box-selected while paused and moved together after play resumed. [See the recordings and control reference]({{ '/devlog/camera-and-squad-controls/' | relative_url }}).
- Campaign checkpoints, Continue and live display changes were exercised for the preceding 0.9.1 release. Their regression suites also passed for 0.9.2.

Full-campaign verification and American Revolt remain open. Linux and macOS have not been tested for this snapshot.

## Reporting a problem

Use the [OpenSynd issue tracker]({{ site.game_repository }}/issues). Include:

- The version or commit: **0.9.2** for this release.
- Your Windows version and game-data edition.
- What you did, what you expected and what happened.
- A screenshot or relevant error message, if available.

Please do not attach original game data. Report OpenSynd-specific problems to OpenSynd.
