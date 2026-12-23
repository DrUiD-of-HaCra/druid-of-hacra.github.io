---
title: "OpenSynd starts with a working foundation"
seo_title: "Building OpenSynd on FreeSynd 0.9 with GOG Syndicate Plus"
date: 2026-12-12 09:00:00 +0100
category_label: Stage 2 · Published
description: "The FreeSynd baseline, the OpenSynd name, a Windows build, and startup and audio with GOG data."
image: /assets/images/stage3-world-map.png
image_alt: "The Syndicate campaign map running in OpenSynd."
image_caption: "The familiar campaign world, shown in the later stage 3 / V0.9.1 build. The stage 2 changes are described below."
---
OpenSynd starts from **FreeSynd 0.9**. The first source import preserves that baseline, and the next introduces the OpenSynd identity and the foundation needed to build and run it on Windows.

Publishing in stages makes the progression easier to follow. Each import builds on the previous one, with a specific list of changes.

## What is in stage 2

- The **OpenSynd** name and project identity, developed by **DrUiD / HaCra**.
- A Windows x64 build and scripts for building and launching the game.
- Fixes for loading VOC audio.
- Support for original Syndicate data from the GOG edition of **Syndicate Plus**, with startup and audio checked.
- Preserved FreeSynd authorship, source notices and licensing.

## Bring your own Syndicate

The engine needs the original game data. For GOG Syndicate Plus, use the base game’s `SYNDICAT/DATA` directory. Those assets are not included in the repository.

The inherited checksum check can reject GOG files, so the current launch instructions include `-SkipDataCheck`. This bypasses that check; it does not replace the required game data or certify every mission.

## The stage 2 source milestone

- [Browse OpenSynd on GitHub](https://github.com/DrUiD-of-HaCra/OpenSynd).
- [Read the build and launch guide]({{ '/getting-started/' | relative_url }}).
- The unchanged FreeSynd baseline is preserved under `upstream/freesynd-0.9`.
- The original stage 2 snapshot is preserved under `stages/02-opensynd`.

**Update — 13 December 2026:** [OpenSynd 0.9.1 is now available for Windows](https://github.com/DrUiD-of-HaCra/OpenSynd/releases/tag/v0.9.1). Stage 2 was a source-only milestone; stage 3 adds campaign flow and settings. The project remains early development: a complete campaign run and American Revolt have not been fully verified.

[Stage 3]({{ '/devlog/campaign-and-settings-preview/' | relative_url }}) focuses on campaign flow and settings. Later work will explore the lighting and presentation ideas that motivated the project in the first place.
