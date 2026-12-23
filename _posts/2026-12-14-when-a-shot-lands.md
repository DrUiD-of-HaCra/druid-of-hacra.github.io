---
title: "When a shot lands"
seo_title: "Syndicate missions, agent equipment and combat in OpenSynd"
date: 2026-12-14 00:01:00 +0100
permalink: /devlog/when-a-shot-lands/
category_label: Stage 5 · Released
description: "Mission scripts, squad equipment and the time between pulling the trigger and hitting a target in OpenSynd 0.9.3."
image: /assets/images/stage5/far-east.png
image_alt: "An agent with a pistol selected in Far East, with the aiming cursor over the street."
image_caption: "Far East in the 0.9.3 Windows review build, using the original Syndicate Plus data from GOG."
---

I started working on OpenSynd in September. For this part of the reveal I took a pistol back to Far East. In 0.9.2, firing it resolved the hit immediately. In 0.9.3 the bullet crosses the street, and the game checks what it meets along the way. That short interval matters even when the shot is too quick to follow by eye.

[Download OpenSynd 0.9.3 for Windows](https://github.com/DrUiD-of-HaCra/OpenSynd/releases/download/v0.9.3/OpenSynd-0.9.3-Windows-x64.zip) · [Release notes](https://github.com/DrUiD-of-HaCra/OpenSynd/releases/tag/v0.9.3) · [Keyboard and mouse controls](https://github.com/DrUiD-of-HaCra/OpenSynd/blob/v0.9.3/README.md#controls)

## At street level

These two clips use the same starting squad, camera position, zoom and mouse input. Select the pistol with F5 and watch the pointer when the leader fires. The small ring follows the firing cycle. It fills, then fades when the leader is ready. Give a move order to clear the aiming cursor.

**Far East in 0.9.2**

<video controls playsinline preload="none" width="640" style="max-width:100%;height:auto" poster="{{ '/assets/images/stage5/far-east-stage4.png' | relative_url }}">
  <source src="{{ '/assets/media/stage5/far-east-stage4.mp4' | relative_url }}" type="video/mp4">
</video>

**Far East in 0.9.3**

<video controls playsinline preload="none" width="640" style="max-width:100%;height:auto" poster="{{ '/assets/images/stage5/far-east.png' | relative_url }}">
  <source src="{{ '/assets/media/stage5/far-east-stage5.mp4' | relative_url }}" type="video/mp4">
</video>

- Bullets and red laser bolts travel until they hit something or reach their limit. Uzi and Mini-Gun shots each get their own spread.
- With Friendly Fire off, team shots pass through squadmates and persuaded allies. An active energy shield is checked when the shot arrives.
- Aim Cursor and Cooldown Ring have independent switches. Space freezes both the shot in flight and the firing cycle.

For a closer look, I recorded the pistol at 8 tiles per second and gave it a trail one tile long. The clip plays at normal speed. The default pistol above travels at 60 tiles per second with a quarter-tile trail.

<video controls playsinline preload="none" width="640" style="max-width:100%;height:auto" poster="{{ '/assets/images/stage5/pistol-trail.png' | relative_url }}">
  <source src="{{ '/assets/media/stage5/pistol-trail.mp4' | relative_url }}" type="video/mp4">
</video>

## Preparing the squad

![Squad equipment before the Far East mission]({{ '/assets/images/stage5/squad-equipment.png' | relative_url }})

- Select several agents and drag one selected agent's IPA bar to change the whole selection. Perception, aim and reaction time respond to IPA and implants.
- The Chest model gives bullet protection of 10%, 25% and 40% at V1, V2 and V3. V3 also regenerates health. Ctrl+D orders the active leader to self-destruct with Chest V2 or V3.
- Trying to transfer an item to an agent with a full inventory now leaves it with its owner. Setting research funding to zero survives a save.
- The equipment screen shows the Mini-Gun's catalogue range of 2304. Its mission range is 2816. The Flamer costs 1500 and has range 512. The Persuadertron has range 256.

## What ends a mission?

- OpenSynd reads all eight objective records. A protection objective can wait for the mission script to signal completion.
- Scenario scripts can tell a passenger to leave a vehicle, check whether a character has entered a rectangle, or explicitly end the mission in success or failure.
- Evacuation checks the destination and who is carrying a required item.

In Settings, IPA Model, Chest Model, Flying Bullets, Aim Cursor and Cooldown Ring start on. Friendly Fire starts off. These switches expose my combat design choices separately from the work on the original mission data.

![The six combat switches alongside the display and audio settings]({{ '/assets/images/stage5/settings.png' | relative_url }})

OpenSynd is developed by DrUiD / HaCra.
