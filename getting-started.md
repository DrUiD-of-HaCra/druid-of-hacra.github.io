---
layout: post
title: Getting started with OpenSynd
permalink: /getting-started/
description: "What is available now, what you need, and how to build the current public version."
category_label: Setup guide
date: 2026-12-12 10:00:00 +0100
---
## Available now: source code

The public repository currently contains **stage 2**, the OpenSynd foundation. There is no ready-to-play Windows download yet. The stage 3 screenshots on this site show a local review build; those campaign and settings improvements are not in the published source yet.

[Open the source repository](https://github.com/DrUiD-of-HaCra/OpenSynd)

## What you need

- Windows x64 for the currently checked build.
- Your own original Syndicate game data. The GOG edition of Syndicate Plus is supported as a source of the base game’s data.
- Visual Studio with Desktop development with C++, a Windows SDK and the CMake tools for Windows component.
- Python 3 available on PATH.
- An internet connection for the first build to download dependencies.

## Build and launch

Download or clone the [OpenSynd repository](https://github.com/DrUiD-of-HaCra/OpenSynd). Open PowerShell in its directory, then run:

```powershell
.\build.ps1
.\run.ps1 -GameData "C:\Games\Syndicate Plus\SYNDICAT\DATA" -SkipDataCheck
```

- Replace the example path with the `SYNDICAT\DATA` folder from your installation.
- The build script sets up Conan locally and fetches the required dependencies.
- `-SkipDataCheck` bypasses an inherited checksum check that can reject GOG files. It does not replace the game data or verify every mission.
- The executable is `build/windows-x64-release/game/opensynd.exe`.

## What has been checked

- A Windows x64 Release build of stage 2.
- Startup and audio with GOG base-game data.
- The automated tests included in that stage.

The entire campaign and American Revolt have not been fully verified. Linux and macOS have not been tested for this snapshot.

## Reporting a problem

Use the [OpenSynd issue tracker](https://github.com/DrUiD-of-HaCra/OpenSynd/issues). Include:

- The stage, version or commit you built.
- Your Windows version and game-data edition.
- What you did, what you expected and what happened.
- A screenshot or relevant error message, if available.

Please do not attach original game data. Report OpenSynd-specific problems to OpenSynd, rather than the upstream FreeSynd project.
