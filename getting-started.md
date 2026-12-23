---
layout: post
title: Getting started with OpenSynd
seo_title: "How to play Syndicate on Windows 10 and 11 with OpenSynd"
seo_description: "Set up OpenSynd with your original Syndicate data or GOG Syndicate Plus. Find the DATA folder, configure freesynd.ini and keep your campaign saves."
permalink: /getting-started/
description: "Download OpenSynd 0.9.6 for Windows, point it at your Syndicate data, and start playing."
category_label: Setup guide
date: 2026-12-13 10:00:00 +0100
---
New to the project? See [what changed since FreeSynd 0.9]({{ '/devlog/from-freesynd-to-opensynd/' | relative_url }}) or check the [OpenSynd FAQ]({{ '/opensynd/' | relative_url }}#faq).

## Download OpenSynd 0.9.6

**Stage 8 is now available as a Windows x64 ZIP and public source code.** It is an early development release for testing.

Both downloads contain the same executable. Only the starting settings in `user/user.conf` differ. Choose either ZIP and use its own SHA-256 checksum.

- [Download on itch.io]({{ site.game_itch }}) for fullscreen with Scale to Fit, the intro on first launch and music volume 90. To download for free, choose **Download Now**, then **No thanks, just take me to the downloads**. [itch.io checksum]({{ '/assets/opensynd-0.9.6-itch-sha256.txt' | relative_url }})
- [Download the GitHub ZIP]({{ site.game_download }}) for a 2× window with the intro off and music volume 100. [GitHub release notes and checksums]({{ site.game_release }})
- [Browse the source code]({{ site.game_repository }}/tree/v0.9.6).

## What you need

- Windows 10 or 11, x64.
- Your own original Syndicate game data. The GOG edition of **Syndicate Plus** is supported as a source of the base game's data.
- The latest [Microsoft Visual C++ x64 Redistributable](https://aka.ms/vc14/vc_redist.x64.exe). Install it if needed; no compiler or Visual Studio is required to play.

## Install and launch

1. Extract the **whole ZIP** to a writable folder, for example `C:\Games\OpenSynd-0.9.6`.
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
- **INTEGER** and **SCALE TO FIT** both preserve the picture’s 16:10 aspect ratio. On a 16:9 screen, fullscreen leaves a narrow bar on each side.
- Use **APPLY** to change display settings without restarting. Audio volume changes apply immediately.

## Building from source

Building is optional. It requires Visual Studio with Desktop development with C++, a Windows SDK, the CMake tools for Windows component, Python 3 on PATH, and an internet connection for the first dependency download.

Download or clone the [OpenSynd source]({{ site.game_repository }}/tree/v0.9.6), open PowerShell in its directory, then run:

```powershell
.\build.ps1
.\run.ps1 -GameData "C:\Games\Syndicate Plus\SYNDICAT\DATA" -SkipDataCheck
```

- Replace the example path with your installation's `SYNDICAT\DATA` folder.
- The build script sets up Conan locally and fetches the required dependencies.
- `-SkipDataCheck` bypasses the inherited data checksum check for GOG files.
- The executable is `build/windows-x64-release/game/opensynd.exe`.
- The source launcher keeps its default profile in `build/playtest-profiles/review/`, separate from the downloaded ZIP's portable profile.

## Using the console

- In a campaign mission, open the console with the key below Esc. Enter `help` or try `help debug.replay`.
- [Open the full console reference (TXT)]({{ '/assets/opensynd-0.9.6-console.txt' | relative_url }}) or [browse it by topic](https://github.com/DrUiD-of-HaCra/OpenSynd/blob/v0.9.6/README.md#console-reference).
- Use `debug.record` after something interesting happens. It includes the orders from the start of the mission. Enter `debug.record stop` to finish.
- In the Windows ZIP, recordings are under `user/console/sessions/`. Each includes a campaign save. Check the contents before sharing a session.
- [Watch a replay and learn how to inspect a mission]({{ '/devlog/a-second-look/' | relative_url }}) or [look up the controls](https://github.com/DrUiD-of-HaCra/OpenSynd/blob/v0.9.6/README.md#controls).

## Using the console

- In a campaign mission, open the console with the key below Esc. Enter `help` or try `help debug.replay`.
- [Open the full console reference (TXT)]({{ '/assets/opensynd-0.9.6-console.txt' | relative_url }}) or [browse it by topic](https://github.com/DrUiD-of-HaCra/OpenSynd/blob/v0.9.6/README.md#console-reference).
- Use `debug.record` after something interesting happens. It includes the orders from the start of the mission. Enter `debug.record stop` to finish.
- In the Windows ZIP, recordings are under `user/console/sessions/`. Each includes a campaign save. Check the contents before sharing a session.
- [Watch a replay and learn how to inspect a mission]({{ '/devlog/a-second-look/' | relative_url }}) or [look up the controls](https://github.com/DrUiD-of-HaCra/OpenSynd/blob/v0.9.6/README.md#controls).

## Using the console

- In a campaign mission, open the console with the key below Esc. Enter `help` or try `help debug.replay`.
- [Open the full console reference (TXT)]({{ '/assets/opensynd-0.9.6-console.txt' | relative_url }}) or [browse it by topic](https://github.com/DrUiD-of-HaCra/OpenSynd/blob/v0.9.6/README.md#console-reference).
- Use `debug.record` after something interesting happens. It includes the orders from the start of the mission. Enter `debug.record stop` to finish.
- In the Windows ZIP, recordings are under `user/console/sessions/`. Each includes a campaign save. Check the contents before sharing a session.
- [Watch a replay and learn how to inspect a mission]({{ '/devlog/a-second-look/' | relative_url }}) or [look up the controls](https://github.com/DrUiD-of-HaCra/OpenSynd/blob/v0.9.6/README.md#controls).

## What has been checked

- All 16 automated suites passed on Windows x64, including 122 kernel cases.
- With Syndicate Plus data from GOG, a new five-minute recording in Iraq matched at all 4,485 steps in three runs, including one after restarting OpenSynd.
- Older recordings can diverge. Start a new recording with 0.9.6 and use the same build and game data for playback.
- The Stage 7 issue P126 is resolved. A calm gangster keeps a collected gun holstered until threatened.

Full-campaign verification and American Revolt remain open. Linux and macOS have not been tested for this snapshot.

## Reporting a problem

Use the [OpenSynd issue tracker]({{ site.game_repository }}/issues). Include:

- The version or commit: **0.9.6** for this release.
- Your Windows version and game-data edition.
- What you did, what you expected and what happened.
- A screenshot or relevant error message, if available.

Please do not attach original game data. Report OpenSynd-specific problems to OpenSynd.
