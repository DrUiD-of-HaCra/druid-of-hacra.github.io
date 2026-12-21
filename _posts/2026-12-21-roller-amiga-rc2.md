---
title: "One Amiga executable, two ways to draw the starting grid"
date: 2026-12-21 00:01:00 +0100
permalink: /devlog/roller-amiga-rc2/
category_label: ROLLER for Amiga · Demo RC2
description: "The 16-car start now runs at 8.25 fps in FULL on my WinUAE 68060 profile. I ran RC1 again to see how much the result varies, then tried the same grid through MiniGL."
image: /assets/images/roller/guard-sprite.png
image_alt: "The chase camera follows a red car along track five, with the other cars visible in the distance."
image_caption: "Track 5 in the previous Guard12 build. RC2 keeps the switch to sprites for distant cars in the software preset."
---

The most useful question for this build was a practical one. Can I put sixteen cars on the same starting grid, switch from the 68060 to MiniGL and leave the rest of the installation alone?

With RC2 I can do that by quitting the game and clicking a different Workbench icon. **ROLLER Software** forces the CPU path. **ROLLER OpenGL** asks for MiniGL and reports an error if it cannot start. **ROLLER Auto** tries MiniGL first and falls back to software when setup fails. All three run the same Track5Cars executable and use the same SDL12RTG.library 1.10.

## How fast is the 16-car start now?

In FULL, RC2 drew **8.25 fps** on my 100 MHz 68060 profile in WinUAE. [The first test]({{ '/devlog/roller-amiga-frame-times/' | relative_url }}#compare-modes) gave me **7.26 fps**. DOUBLE now clears 10 fps by drawing every other line twice. SPRINT also shortens the view and drops the clouds and outer terrain. Its score is almost exactly where it was in the first test.

<table class="roller-cpu">
  <caption>Track 5 at 320 × 200, average frames per second over 90 timed frames per mode</caption>
  <thead>
    <tr><th scope="col">Build</th><th scope="col"><small>FULL</small></th><th scope="col"><small>DOUBLE</small></th><th scope="col"><small>SPRINT</small></th></tr>
  </thead>
  <tbody>
    <tr><th scope="row">RC1 stereo<small>Original test</small></th><td>7.26</td><td>9.42</td><td>15.80</td></tr>
    <tr><th scope="row">RC2 Demo<small>21 Dec</small></th><td><strong>8.25</strong></td><td><strong>10.23</strong></td><td><strong>15.79</strong></td></tr>
    <tr><th scope="row">RC1 stereo<small>21 Dec repeat</small></th><td>6.52</td><td>8.17</td><td>14.01</td></tr>
  </tbody>
</table>

The repeat matters. In the first test WinUAE had focus. On 21 December the emulator window stayed visible in the background for both builds. Even with the original executable, FULL came out at 6.52 fps this time. That gives me a sense of how much the result can change between sessions.

I used the original profile with JIT off, stereo effects and no music. Each run skipped five warm-up frames and timed the next 45. I ran SPRINT, DOUBLE and FULL, then reversed the order and divided 90 by the total time in seconds for each mode.

RC1 used my retail data and SDL12RTG.library 1.7. RC2 used the US demo, library 1.10 and the Software icon settings, including mipmaps and distant car sprites. The track geometry file matched byte for byte. The texture archive and one sound sample differed. These figures describe the two builds in WinUAE. I still need a physical 68060 to measure the actual frame rate.

[Download the frame times and focus counts (CSV)]({{ '/assets/roller-rc2-grid16.csv' | relative_url }})

## Where the detail goes

A road marking and a cloud have very different jobs on a 320×200 screen. A little blur high in the sky is easy to live with. Lose the edge of a road marking as it reaches the bottom of the screen and I notice it on every bend.

The importer now prepares smaller versions of the textures on the PC. In the software preset, road textures can use up to 128 texels across, cars and walls up to 64 and the background up to 32. During a race, Shift or Ctrl with the number keys 1 to 4 changes one group at a time. The order is background, walls, road, cars.

The 68060 rasterizer also has a table of reciprocals for spans up to 320 pixels wide. Bringing the larger video modes into the same build exposed a boundary worth checking. A line across an 800-pixel display can be much longer than the table. The rasterizer now calculates the gradient directly for those longer spans.

## The forty depth values

One regression test draws the same geometry in two orders and compares both the colour and the depth of every pixel. Twelve frames at 320×200 give 768,000 comparisons. The software preset produced these results in WinUAE.

| CPU configuration | Different depth values | Different colours |
| --- | ---: | ---: |
| 68060 without JIT | 0 | 0 |
| JIT with compiled FPU | 40 | 0 |
| JIT with compiled FPU disabled | 0 | 0 |

A second run with the compiled FPU gave the same forty differences. A screenshot would have missed every one of them. This narrows down the conditions for reproducing the result. It still leaves open what a physical 68060 will do.

## Three sizes for the same grid

The 16-car start ran in 320×200, 640×400 and 800×600 on the CPU and through QuarkTex. Wazp3D completed all three in separate sessions. After the automated intro test, some later launches stalled at 320×200 or 640×400. A clean run through all three sizes in Auto completed. If the driver stops responding, restart and choose Software. Auto can only fall back when the driver returns control.

The race geometry takes the OpenGL path on MiniGL. The intro, sky and HUD still come from a 320×200 image. For testing on a real Amiga, I'd start at 320×200, then try the higher modes. I'd especially like to know whether a second launch works on your card and driver.

[Get the RC2 release on GitHub](https://github.com/DrUiD-of-HaCra/Roller-FatalRacing-Whiplash-68k/releases/tag/demo-rc2) or check the version on [Aminet](https://aminet.net/package/game/race/ROLLER-Demo). The ZIP and LhA release assets include the executable, importer, SDL library and sources. Import the original US Whiplash demo into a fresh directory so the new texture files are generated. The game data stays on your machine.
