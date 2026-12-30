---
title: "How much does an empty dashboard cost?"
date: 2026-12-30 12:00:00 +0100
permalink: /devlog/roller-amiga-rc16/
category_label: ROLLER for Amiga · Demo RC16
description: "At 800 × 600 the software renderer spent more time putting the race on screen than drawing it. Checking 16 dashboard pixels at once changed that."
image: /assets/images/roller/rc16-800.png
image_alt: "The race on track 5 with the dashboard over the road at 800 × 600."
image_caption: "Demo RC16 at 800 × 600 on RTG. Both screenshots were saved from the SDL surface by a diagnostic build in WinUAE. The timing runs used the local Full build separately."
---

On the 800 × 600 grid the software renderer took about 176 ms to draw the scene. The next step, putting the result on screen, took **252 ms**. I wanted to know how much of that time went into talking to the graphics card.

I added timers around the individual steps. The SDL update took about 3.3 ms. Combining the race with the dashboard took nearly 249 ms in that instrumented run. Most of the dashboard was transparent.

## Sixteen pixels at a time

The dashboard artwork is 640 pixels wide. Colour index 253 means the road should show through. When all 16 pixels in a group have that value, I can copy the corresponding piece of the race directly.

At 640 × 400 the copy is 16 bytes. At 800 × 600 it’s 20. The road is already the right size. Only the overlay needs to stretch.

![Track 5 at 640 × 400 with the RTG software renderer](/assets/images/roller/rc16-640.png)

To stretch four overlay pixels into five, I read **A, A, B, C, D**. That gives the same positions as the old per-pixel division. If A is transparent, the two positions show two different road pixels underneath. Repeating the final composited pixel would smear the road.

## The same starting grid

I ran a 16-car start with music on track 5 in WinUAE, using the 68060/100 profile with JIT off and SDL12RTG.library 1.15. I tested each resolution once per build and averaged frames 6 through 50. The left number comes from the build immediately before the dashboard change. Both builds already include the earlier texture and depth work.

| RTG | Frame (ms) | Presentation (ms) | FPS |
| --- | ---: | ---: | ---: |
| 640x400 | 157.69 → 133.62 | 32.36 → 8.36 | 6.34 → 7.48 |
| 800x600 | 440.04 → 201.54 | 252.02 → 13.49 | 2.27 → 4.96 |

Presentation is part of the frame time. At 800 × 600 the whole frame took **54.2% less time**. The emulator still averaged just under five frames per second in this scene. The result is specific to high-resolution RTG software output. I haven’t measured a physical 68060.

For a separate image check I held the FPS label constant and hid the temporary CSV file message. All 100 scene hashes matched before the dashboard went on. All 100 composed frames matched too.

[Download the frame timings](/assets/data/roller/rc16-060.csv) · [Earlier AGA and RTG comparison](/devlog/roller-amiga-rc15/)

## Trying RC16

Choose **ROLLER Software** for RTG. In a race press **Esc → S**, select **Resolution** under **Display** and choose 640 × 400 or 800 × 600. Confirm with **Enter**, then press **Esc**. Press **H** to switch dashboards.

The lower resolutions also get the revised texture loops and polygon edge calculations. The 68060 still starts in FULL 1X1 at 320 × 200 with a fresh AGA profile.

[Download Demo RC16](https://github.com/DrUiD-of-HaCra/Roller-FatalRacing-Whiplash-68k/releases/tag/demo-rc16) · [Installation and controls](/roller-amiga/)

The public build covers track 5. Bring your own US *Whiplash* demo archive for the importer.
