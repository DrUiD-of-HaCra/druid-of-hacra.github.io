---
title: "Six sprites for the dashboard"
date: 2026-12-29 12:00:00 +0100
permalink: /devlog/roller-amiga-rc14/
category_label: ROLLER for Amiga · Demo RC14
description: "How six sprites and a new road converter took the AGA start from 12.91 to 17.74 fps in WinUAE while keeping the map sharp."
image: /assets/images/roller/rc14-grid.png
image_alt: "The starting grid on track 5 with the circuit map on the left and compact gauges on the right."
image_caption: "Track 5 on AGA in WinUAE. All screenshots here use FULL 1X1 at 320 × 200. The performance tests below use FULL 2X4."
---

The white line at the bottom left traces the circuit. At 320 × 200 I can move it one pixel at a time, just like the cars. The interesting problem was keeping that line thin when I turned down the resolution of the road.

My first attempt worked, but the 16-car start in FULL 2X4 dropped to **12.91 fps** on my 68060/100 WinUAE profile.

## The cost of one thin line

The fastest fullscreen setting in ROLLER uses 160 samples across and 50 down. Doubling each sample horizontally gives me a 320-pixel row. The Amiga’s Copper then tells the display to read each road row four times. That fills a 320 × 200 screen.

The Copper repeats the **whole** line. Draw a little white dot on the map in that buffer and it grows four pixels tall. So I gave every row touched by the map or the instruments its own place in the bitmap. The car stayed chunky, the map looked sharp and the converter went from handling 50 rows to 114.

That was a lot of work to draw a line in one corner.

![The large instrument panel and track map in FULL 1X1 on track 5](/assets/images/roller/rc14-detail.png)

*Press H to switch to the full instruments. This panel still draws into the bitmap.*

## Two sprites for each corner

For the small panel I asked the Amiga for three pairs of 64-pixel-wide sprites. One pair draws the circuit and cars. Another handles the gauges. The last shows the lap, position and remaining cars. I left channels 0 and 1 alone.

The sprites share colours with the race. Moving the dashboard colours into the sprite bank would also change parts of the scenery. I swapped the same palette indices in the road converter, then checked the result against the software version. In the 16-car test frame the only difference was one pixel in the frame-rate counter.

With the map out of the bitmap, I could reserve a few rows for the start lights, messages and counter. The display now uses 65 rows in FULL 2X4. Keeping a boundary at the top of the start lights also let me keep the same Copper list when the lights go out.

## What the cars leave behind

The next step was to take 16 samples from the road and produce 32 pixels directly in the eight Amiga bitplanes. The converter keeps the last set of samples. If the next block matches, the old pixels are already in the right place.

That extra comparison takes time. On my 030 profile I got better results with the SDL converter, so that’s what RC14 selects there. On the 040 and 060 it selects the new routine.

| WinUAE profile | Cars | Earlier AGA build | RC14 |
| --- | ---: | ---: | ---: |
| 030/50 + 68882 | 5 | 13.53 fps | **15.82 fps** |
| 040/25 | 16 | 12.87 fps | **17.59 fps** |
| 060/100 | 16 | 12.91 fps | **17.74 fps** |

I ran the same track 5 start with sound and FULL 2X4, using SDL12RTG.library 1.15. I let five frames pass, then timed 90. The figures include the HUD and converter changes together. Each race ran in real time, so the cars covered different distances. The earlier build used the software HUD. The 040 and 060 results are very close in WinUAE. I’d especially like to hear how far apart they are on real cards.

![The 16-car field leaving the grid on track 5 in FULL 1X1](/assets/images/roller/rc14-sharp.png)

*The 16-car field gets away in FULL 1X1. The clock in this capture comes from a separate run with full scenery.*

## Try a lap

Open **ROLLER AGA** to start a five-car race. For a full grid, open **ROLLER Auto** and choose 16 cars in Race Setup. On an Amiga with a graphics card, AUTO tries RTG first.

During the race press **Esc**, then **S**. Choose **Video Driver** to switch to AGA. Press Enter, then Esc to get back on the road. Go back into Display to try **AGA Scale**. Choose FULL 1X1 for the resolution shown here. I enabled the scenery and textures for these shots. For the faster settings in the table, start with the default AGA profile in FULL 2X4.

![Amiga Settings on AGA with FULL 1X1 and the Video Driver control](/assets/images/roller/rc14-driver.png)

[Download Demo RC14](https://github.com/DrUiD-of-HaCra/Roller-FatalRacing-Whiplash-68k/releases/tag/demo-rc14) · [Installation notes](/roller-amiga/) · [ROLLER on itch.io](https://druids-cave.itch.io/roller-for-amiga-68k)

Use a fresh directory to import your copy of the US *Whiplash* demo. The ZIP and LhA downloads include the same Amiga executable, SDL library, SDK and source. Supply the original game data separately.
