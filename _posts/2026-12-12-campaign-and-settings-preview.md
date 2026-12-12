---
title: "A smoother way back into Syndicate"
date: 2026-12-12 10:00:00 +0100
category_label: Stage 3 · Preview
description: "New Game, Continue, campaign checkpoints and display settings. A look at the next local review build."
image: /assets/images/stage3-menu.png
image_alt: "OpenSynd main menu with New Game, Continue Game, Load and Save Game, Settings and Quit to DOS."
image_caption: "OpenSynd V0.9.1 · Local stage 3 preview. This build has not been published yet."
---
The next stage is about getting into a campaign, returning to it, and fitting the game comfortably on a modern display. These are practical changes to the flow around the original game.

**This is a preview of the local stage 3 build.** The public repository still contains stage 2. The screenshots here show the build under review, not a released download.

## A clearer starting point

- **New Game** starts the campaign setup.
- **Continue Game** resumes the latest campaign checkpoint.
- Pre-mission checkpoints return to squad preparation, so equipment can be reviewed before heading out.
- **Accept** saves the updated preparation before the mission loads.
- The preparation screen has a **WORLD MAP** button; Escape returns there too.

![Squad preparation with ACCEPT and WORLD MAP buttons.]({{ '/assets/images/stage3-preparation.png' | relative_url }})

<p class="image-caption">The local stage 3 preparation screen. WORLD MAP makes the return destination explicit.</p>

## Campaign checkpoints

- Three rotating autosave slots keep recent checkpoints.
- Pre-mission saves preserve campaign preparation.
- Post-mission checkpoints return to the world map.
- These are campaign checkpoints, not saves of a running mission’s exact state.

## Display settings that apply now

- **INTEGER** uses whole-number scaling for the 640×400 picture.
- **SCALE TO FIT** allows fractional scaling while preserving the aspect ratio.
- **APPLY** changes the display settings without restarting the game.
- Selections are saved when changed. Audio levels apply immediately.

![Settings showing fullscreen, integer scaling, window scale, sound, music and APPLY.]({{ '/assets/images/stage3-settings.png' | relative_url }})

<p class="image-caption">Display and audio settings in the same V0.9.1 review build.</p>

## What has been checked

- A fresh Windows x64 Release build passed all six included automated tests.
- Startup, campaign flow and display switching were exercised with GOG base-game data.
- The screenshots were captured from the actual game at 1280×800 on an isolated profile, using SDL’s software renderer.

Manual gameplay review is still open. Full-campaign verification and American Revolt remain outside the checked scope. The next step is to finish that local review before publishing the stage.
