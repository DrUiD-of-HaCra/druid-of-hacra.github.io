---
layout: post
title: Getting started with OpenSynd
permalink: /getting-started/
description: "Download OpenSynd 0.9.5 for Windows, point it at your Syndicate data, and start playing."
category_label: Setup guide
date: 2026-12-13 10:00:00 +0100
---
## Download OpenSynd 0.9.5

**Stage 7 is now available as a Windows x64 ZIP and public source code.** It is an early development release for testing.

- [Download OpenSynd 0.9.5 for Windows]({{ site.game_download }}).
- [Release notes and SHA256 checksums]({{ site.game_release }}).
- [Browse the source code]({{ site.game_repository }}/tree/v0.9.5).

## What you need

- Windows 10 or 11, x64.
- Your own original Syndicate game data. The GOG edition of **Syndicate Plus** is supported as a source of the base game's data.
- The latest [Microsoft Visual C++ x64 Redistributable](https://aka.ms/vc14/vc_redist.x64.exe). Install it if needed; no compiler or Visual Studio is required to play.

## Install and launch

1. Extract the **whole ZIP** to a writable folder, for example `C:\Games\OpenSynd-0.9.5`.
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

Download or clone the [OpenSynd source]({{ site.game_repository }}/tree/v0.9.5), open PowerShell in its directory, then run:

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

- I ran the packaged Windows x64 game with Syndicate Plus data from GOG and checked boarding, driving and leaving a car in Central Europe.
- Seven of eight automated suites passed. In the remaining suite, 84 of 85 cases passed.
- **Known issue P126.** A calm gangster picks up a weapon but leaves it holstered. The failing test expects immediate selection. We plan to resolve this in Stage 8.
- [Watch the city in motion]({{ '/devlog/whos-driving/' | relative_url }}) or [look up the controls](https://github.com/DrUiD-of-HaCra/OpenSynd/blob/v0.9.5/README.md#controls).

Full-campaign verification and American Revolt remain open. Linux and macOS have not been tested for this snapshot.

## Reporting a problem

Use the [OpenSynd issue tracker]({{ site.game_repository }}/issues). Include:

- The version or commit: **0.9.5** for this release.
- Your Windows version and game-data edition.
- What you did, what you expected and what happened.
- A screenshot or relevant error message, if available.

Please do not attach original game data. Report OpenSynd-specific problems to OpenSynd.
