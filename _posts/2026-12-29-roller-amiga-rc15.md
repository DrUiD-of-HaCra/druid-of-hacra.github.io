---
title: "Where did those 40 milliseconds go?"
date: 2026-12-29 22:00:00 +0100
permalink: /devlog/roller-amiga-rc15/
category_label: ROLLER for Amiga · Demo RC15
description: "Switching from AGA to RTG barely moved the frame counter. I checked which driver had actually opened, then timed the same 90 frames twice."
image: /assets/images/roller/rc15-rtg.png
image_alt: "The green car on track 5 with RTG beside the frame counter."
image_caption: "Demo RC15 on RTG at 320 × 200. Both screenshots come from an accelerated WinUAE menu test. The measurements below use a separate 68060/100 profile."
---

I paused on track 5, switched from AGA to RTG and went back to the race. The frame counter barely moved. The first clue was in the startup log. CyberGraphX had failed to open and the game had gone back to AGA. I’d given that WinUAE configuration zero megabytes of RTG memory.

RC15 puts the active driver next to the frame counter. In the picture above you can see **RTG**. Here’s the same demo on **AGA** before the switch.

![The AGA label beside FPS above the starting grid on track 5](/assets/images/roller/rc15-aga.png)

Each driver has its own saved settings. You can see the difference in the skyline. That makes these two pictures a useful check on the switch, but a poor way to compare speed.

## Two starts on the same grid

I enabled a 32 MB Zorro III board and started twice with matching settings. For this test I used my local Full build, five cars on track 5, six sections of scenery and the software renderer at 320 × 200. I left the throttle alone. Sound and F2 logging were on, with JIT off.

I took frames 44 through 133 from each run. The section, command count, texture calls and flat fills matched frame for frame. Here are the averages on my WinUAE 68060/100 profile.

| Per frame | AGA | RTG |
| --- | ---: | ---: |
| Rendering | 128.22 ms | 127.40 ms |
| ↳ Textures within rendering | 106.73 ms | 106.22 ms |
| Presenting the image | 41.66 ms | 1.90 ms |
| Total frame interval | 192.96 ms | 149.61 ms |
| **Frames per second** | **5.18** | **6.68** |

RTG saved **39.76 ms** getting the finished image onto the screen. The CPU still spent about 106 ms drawing textures. My target of 15 fps allows 66.7 ms for the entire frame. Even an instant display update would leave me over budget on this grid.

The [previous dashboard test](/devlog/roller-amiga-rc14/) reached 17.74 fps on a 16-car start. In that run the road used 160 × 50 samples. Here it uses 320 × 200. That’s eight times as many sample positions. The scene and settings changed too, so comparing the two numbers can’t tell me whether the new build got slower.

[Download the 180 frame samples](/assets/data/roller/rc15-060.csv). These are emulator timings, including the cost of profiling. I still need measurements on a physical 68060.

## What you’ll see on a fresh install

On a 68060, **ROLLER AGA** starts a five-car race in **FULL 1X1**. The first time through, RC15 requests two display pages and keeps the current palette until the next frame is ready. I’d like to hear if you still see colours flash between frames.

The 060 saves its AGA settings in `VideoAGA060.cfg`. On 030 and 040 the game keeps using `VideoAGA.cfg`. A fresh 040 or 060 profile draws four sections of scenery. To change how early the buildings appear, press **Esc → S → Tab** and look for **Scenery Sections**.

To try the driver switch, press **Esc → S**, select **Video Driver**, press **Enter** to apply and **Esc** to resume. Check the letters beside FPS. In WinUAE you’ll need an RTG board and its monitor driver.

[Download Demo RC15](https://github.com/DrUiD-of-HaCra/Roller-FatalRacing-Whiplash-68k/releases/tag/demo-rc15) · [Installation and controls](/roller-amiga/)

The public demo covers track 5. Bring your own US *Whiplash* demo archive for the importer.
