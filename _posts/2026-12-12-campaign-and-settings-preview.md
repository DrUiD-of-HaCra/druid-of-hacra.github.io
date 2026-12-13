---
title: "OpenSynd 0.9.1 is available: campaign and settings"
date: 2026-12-12 10:00:00 +0100
updated: 2026-12-13 10:00:00 +0100
category_label: Stage 3 · Released
description: "Download the first OpenSynd Windows release: campaign checkpoints, Continue Game and display settings with live APPLY."
image: /assets/images/stage3-menu.png
image_alt: "OpenSynd main menu with New Game, Continue Game, Load and Save Game, Settings and Quit to DOS."
image_caption: "OpenSynd V0.9.1 · Stage 3. Captured during development of this release."
---
**Update — 13 December 2026:** OpenSynd 0.9.1 is now available as a Windows x64 ZIP, alongside its source code. This post originally previewed the local build; it now describes the published stage 3 release.

- [Download OpenSynd 0.9.1 for Windows](https://github.com/DrUiD-of-HaCra/OpenSynd/releases/download/v0.9.1/OpenSynd-0.9.1-Windows-x64.zip).
- [Follow the setup guide]({{ '/getting-started/' | relative_url }}).
- [Release notes, checksums and source](https://github.com/DrUiD-of-HaCra/OpenSynd/releases/tag/v0.9.1).

This stage is about getting into a campaign, returning to it, and fitting the game comfortably on a modern display. These are practical changes to the flow around the original game.

## Ten changes from stage 2

1. **Main menu:** New Game and Continue Game provide direct campaign entry points.
2. **Campaign checkpoints:** automatic saves before a mission and after its debriefing;
   post-mission checkpoints return to the world map.
3. **Three rotating autosave slots:** Continue selects the latest valid saved checkpoint.
4. **Pre-mission preparation:** Continue opens squad preparation for pre-mission saves;
   Accept saves the updated equipment before loading the mission.
5. **Return to the world map:** WORLD MAP and Escape leave squad preparation
   and return directly to the campaign map.
6. **Save and mission-result fixes:** restore the campaign date and incomplete agent
   rosters correctly, validate saves, and prevent duplicate mission debriefing.
7. **Settings menu:** fullscreen, window scale 1–4×, music and sound volume.
   Selections are saved when changed; audio levels apply immediately.
8. **INTEGER / SCALE TO FIT:** whole-number or fractional scaling, both preserving
   aspect ratio. The saved window multiplier applies only to INTEGER mode.
9. **Live APPLY:** apply display settings without restarting the game.
10. **OpenSynd V0.9.1:** a shared version number in the window title and startup banner,
    continuing the FreeSynd 0.9 version line.

![Squad preparation with ACCEPT and WORLD MAP buttons.]({{ '/assets/images/stage3-preparation.png' | relative_url }})

<p class="image-caption">WORLD MAP makes the return destination explicit. Continue opens preparation for a pre-mission checkpoint.</p>

## Return to a campaign

- Pre-mission checkpoints preserve campaign preparation; Accept saves your updated equipment before loading the mission.
- Post-mission checkpoints return to the world map.
- Three rotating autosave slots keep recent checkpoints, with Continue selecting the latest valid one.
- These are campaign checkpoints, not saves of a running mission's exact state.

## Display settings that apply now

- INTEGER uses whole-number scaling for the 640×400 picture.
- SCALE TO FIT allows fractional scaling while preserving the aspect ratio.
- APPLY changes display settings without restarting the game.
- Selections are saved when changed. Audio levels apply immediately.

![Settings showing fullscreen, integer scaling, window scale, sound, music and APPLY.]({{ '/assets/images/stage3-settings.png' | relative_url }})

<p class="image-caption">Display and audio settings in OpenSynd V0.9.1.</p>

## What is included and checked

- The Windows ZIP includes the Release executable, runtime libraries, engine assets and a portable launcher.
- You need your own original Syndicate data. GOG Syndicate Plus support was established in stage 2; it is not a new stage 3 feature.
- The Windows x64 build passed all six included automated tests.
- The unpacked ZIP was checked with GOG data: startup, New Game, mission entry, checkpoint creation, Continue after relaunch, and live APPLY.
- The screenshots were captured from the actual game at 1280×800 using SDL's software renderer. They show the game code carried into this release.

This is an early development release for testing. Full-campaign verification and American Revolt remain open. Later lighting, weather, combat and AI work is not part of this package.

If you try it, [report a problem]({{ site.game_repository }}/issues) with the version, your Windows version and the steps that reproduce it.
