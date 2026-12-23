---
title: "The same street after dark"
seo_title: "Dynamic lighting in Syndicate with OpenSynd"
seo_description: "Compare the same street in Far East at noon, dusk and midnight. See how windows, streetlights and a pistol shot light up OpenSynd 0.9.4."
date: 2026-12-15 00:01:00 +0100
permalink: /devlog/the-same-street-after-dark/
category_label: Stage 6 · Released
description: "Far East at noon, dusk and midnight in OpenSynd 0.9.4."
image: /assets/images/stage6/far-east-midnight.png
image_alt: "Four agents on the elevated walkway in Far East, with lights visible in the street below."
image_caption: "Midnight in Far East, captured from OpenSynd 0.9.4 with Syndicate Plus data from GOG."
---

When I saw the preview of *Syndicate Wars* in *Secret Service*, I wanted to know what those lights would look like on a street in the original *Syndicate*. I had that question in mind when I started working on OpenSynd in September. For this part of the reveal, I went back to the walkway in Far East where I recorded the pistol in Stage 5.

[Download OpenSynd 0.9.4 for Windows](https://github.com/DrUiD-of-HaCra/OpenSynd/releases/download/v0.9.4/OpenSynd-0.9.4-Windows-x64.zip) · [Release notes](https://github.com/DrUiD-of-HaCra/OpenSynd/releases/tag/v0.9.4) · [Keyboard and mouse controls](https://github.com/DrUiD-of-HaCra/OpenSynd/blob/v0.9.4/README.md#controls)

I paused the mission with the four agents in place, left the weather clear and changed only the hour. Watch the windows below the walkway. At noon you can pick out the architecture around them. By midnight those windows are among the first things your eye finds.

<video controls playsinline preload="none" width="640" style="max-width:100%;height:auto" poster="{{ '/assets/images/stage6/far-east-noon.png' | relative_url }}">
  <source src="{{ '/assets/media/stage6/day-to-night.mp4' | relative_url }}" type="video/mp4">
</video>

- **Noon.** The regional weather renderer maps the scene into a palette derived from the original game data. The interface keeps its own colours.
- **19:00.** The agents' lights are halfway through the evening transition. That transition starts at 18:00 and ends at 20:00.
- **Midnight.** Agents light nearby surfaces according to their perception range. The shadow calculation uses the shapes of the map tiles. Windows, signs and fire have separate emission rules.

![The same paused frame at 19:00]({{ '/assets/images/stage6/far-east-dusk.png' | relative_url }})

I also captured the starting view in the previous release. Look at the windows below the walkway in both versions. [Far East in Stage 5]({{ '/assets/images/stage6/far-east-stage5.png' | relative_url }}) · [The same viewpoint at midnight in Stage 6]({{ '/assets/images/stage6/far-east-midnight.png' | relative_url }})

## A pistol in the rain

For the second clip I resumed the mission, selected rain and fired across the walkway. The pistol still has the quarter-tile trail from 0.9.3. In this build the shot carries a small light that fades at the point of impact.

<video controls playsinline preload="none" width="640" style="max-width:100%;height:auto" poster="{{ '/assets/images/stage6/far-east-rain.png' | relative_url }}">
  <source src="{{ '/assets/media/stage6/rain-and-pistol.mp4' | relative_url }}" type="video/mp4">
</video>

For a closer look I went to the Midwest at midnight. Watch the rain under the round streetlamp by the crossing, then follow the moving light across the road. I slowed the pistol round to 8 tiles per second for this take and kept the usual quarter-tile trail.

<figure>
  <img src="{{ '/assets/images/stage6/midnight-streetlamp.gif' | relative_url }}" alt="Rain falls by a glowing streetlamp in the Midwest as two shots cross the road at midnight." width="480" height="360" loading="lazy" style="height:auto">
  <figcaption>Midwest, 00:00 · 1.5× zoom · Real-time playback, pistol speed set to 8 tiles/s for this demonstration.</figcaption>
</figure>

## Trying the same scene

- Press **F** to center the squad and **Space** to pause with the street visible. Press **T** to cycle through noon, dusk, midnight and the campaign clock. The preview affects presentation only.
- With **WEATHER** enabled in Settings, press **W** to preview clear weather, rain and then the regional selection. Let the mission run for the weather transition. In normal play, the region and campaign season shape the weather when you enter a mission.
- Turning **WEATHER** off keeps the day and night cycle. **REVEAL AGENTS** controls the dithered opening in scenery that covers an agent on foot.

[Far East at midnight with weather disabled]({{ '/assets/images/stage6/far-east-weather-off.png' | relative_url }}) · [Western Europe at midnight]({{ '/assets/images/stage6/western-europe-midnight.png' | relative_url }}) · [Settings in 0.9.4]({{ '/assets/images/stage6/settings.png' | relative_url }})

OpenSynd is developed by DrUiD / HaCra.
