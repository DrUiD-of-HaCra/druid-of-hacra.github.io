---
title: "How much of track five do I actually need to draw?"
date: 2026-12-19 00:01:00 +0100
permalink: /devlog/roller-amiga-guard12/
category_label: ROLLER for Amiga · RC1-Guard12
description: "I spent nearly 287 KiB to save half a second on a replay. Then I lined up sixteen cars on the grid and got almost exactly the same time as before."
image: /assets/images/roller/guard-sprite.png
image_alt: "The camera follows a red car past the chevrons on track five. The other cars are already tiny."
image_caption: "Frame 36 of the replay in WinUAE. The nearest car is still a 3D model. Look along the road just to its right."
---

I could get a few more frames per second out of my 68060 profile by shortening the view. I’d already tried that with SPRINT. The trouble was that I liked having the scenery at the sides of the road. I wanted to keep all 200 lines, the full view distance and the [Z-buffer that fixed the wall on the left]({{ '/devlog/roller-amiga-z-buffer/' | relative_url }}#compare-depth).

So I tried two things. I changed how I draw the cars I can barely see, and I started checking which bits of the circuit I could safely skip.

## Seventy pixels

Take the cars up the road in frame 36. I drew the frame twice and compared all 64,000 palette indices. **Seventy changed.** All of them were inside a strip just 40 pixels wide and ten high.

<figure id="guard-cars">
  <label for="guard-split">Move the divider between polygon cars on the left and sprites on the right.</label>
  <input id="guard-split" type="range" min="0" max="100" value="61" style="width:100%" />
  <div style="position:relative;overflow:hidden">
    <img src="{{ '/assets/images/roller/guard-sprite.png' | relative_url }}" alt="Distant cars drawn as sprites" width="320" height="200" style="display:block;width:100%;height:auto;margin:0;image-rendering:pixelated" />
    <img id="guard-poly" src="{{ '/assets/images/roller/guard-full.png' | relative_url }}" alt="Same frame with polygon cars" width="320" height="200" style="position:absolute;inset:0;width:100%;height:auto;margin:0;image-rendering:pixelated;clip-path:inset(0 39% 0 0)" />
    <span id="guard-line" style="position:absolute;top:0;bottom:0;left:61%;border-left:1px solid white;box-shadow:1px 0 #111"></span>
  </div>
  <figcaption>Frame 36, local Full build, Guard64 in both shots. Move the slider between 55% and 68% to cross the distant pack. Use the arrow keys for small steps.</figcaption>
</figure>
<script>
// Reveal the same portion of the polygon frame as the slider position.
function updateGuardComparison( )
{
    const split = document.getElementById( 'guard-split' ).value;
    document.getElementById( 'guard-poly' ).style.clipPath = 'inset(0 ' + (100-split) + '% 0 0)';
    document.getElementById( 'guard-line' ).style.left = split + '%';
}
document.getElementById( 'guard-split' ).addEventListener( 'input', updateGuardComparison );
</script>

The Amiga builds the sprites from the car models as it runs. It can reuse a view from one of eight directions. I set the changeover at 12K in game units. That’s the 12 in Guard12. You can sometimes spot the switch as a car approaches. A still frame only tells half the story here.

## Can I skip a face behind a wall?

With FRONT I draw the terrain nearest the camera first. By the time I get to a small face further down the road, I may already have something closer at every pixel it could cover. Reading the depth buffer to find out costs time too.

I made a table for the 367 sections of track five. Each section gets 800 bytes of hints about which faces are worth checking. A car can take a different line through the bend from the one in the replay, so I still check the actual depth buffer before dropping a face. I limited the extra check to bounding boxes of at most 64 pixels. That’s where the name Guard64 in my test logs comes from.

The table takes **293,600 bytes**. In the local Full build the executable grew from 315,732 to 610,664 bytes. I compared fifteen replay frames with the check on and off, first with polygon cars and then with distant sprites. All thirty pairs matched. That comparison kept the car setting fixed within each pair.

## Where the extra memory paid off

I ran these tests in WinUAE with my 100 MHz 68060 profile, JIT off and SDL12RTG.library 1.7 (r6). Both local Full builds used FRONT and sprites at 12K. I reversed the order for the second pair and divided the total frames by the total time. The race starts included music and sixteen cars.

| Scene | Live11 | Guard64 |
| --- | ---: | ---: |
| Replay, twice through 180 views | 11.83 fps | 12.35 fps |
| Race start, twice through 45 frames | 10.29 fps | 10.26 fps |

The replay finished 574 ms sooner on the first pass and 719 ms sooner on the second. On the grid I lost 37 ms, then gained 14 ms. I’d call that a draw. The **4.4% gain** belongs to the replay. I still want to hear how the start feels on a real 060.

[Download the eight runs with times and frame counts]({{ '/assets/roller-guard12.csv' | relative_url }}). These measurements isolate the visibility check in my development builds. The downloadable demo below has its own single-track executable.

## What does SDL r7 change for ROLLER?

I tried the development build of SDL12RTG.library 1.8 with the same Guard12 executable I used for r6 (1.7). One of the changes in r7 lets SDL join neighbouring rectangles before sending them to an RTG window. A tile-based game can give SDL a whole row of small updates to combine.

I checked what ROLLER actually sends. At the end of each frame it calls `SDL_UpdateRect( screen, 0, 0, 0, 0 )` once. That tells SDL to update the entire 320 × 200 screen. The profiler confirmed an 8-bit fullscreen run with all 200 scene lines. There are no neighbouring rectangles to combine here.

I ran the intro and the start with sixteen cars, then repeated the start with the profiler recording. The `present_us` column measures the time inside that SDL call. It excludes drawing the road, cars and HUD, and it doesn't tell me when the monitor displays the pixels.

Both libraries completed the tests. I set the first timings aside because the Windows desktop was locked and a second copy of WinUAE was running during the measurements. The question of whether r7 changes the frame rate in ROLLER is still open.

## Try RC1-Guard12

[Download the track five demo on GitHub](https://github.com/DrUiD-of-HaCra/Roller-FatalRacing-Whiplash-68k/releases/tag/demo-rc1-guard12) ? [Installation and requirements]({{ '/roller-amiga/' | relative_url }}) ? [Aminet listing](https://aminet.net/package/game/race/ROLLER-Demo)

Check the version on Aminet before downloading. If it still lists RC1-stereo-r6, use the GitHub link for Guard12. The PC importer fetches the original US demo separately.

Already driving the previous demo? Save any changes you made to your launcher and copy **both** `Start` and `Track5Cars` from `build/demo` into your game directory. Run `Execute Start`. During a race, **4** cycles the distant car models and **5** changes the distance. Press **F1** for timings.

If you try it on hardware, I?d like to know your CPU, clock speed and RTG card, and whether you can spot the cars changing shape before the tunnel.
