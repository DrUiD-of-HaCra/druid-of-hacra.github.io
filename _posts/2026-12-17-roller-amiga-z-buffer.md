---
title: "What did I lose at 14 fps?"
date: 2026-12-17 14:30:00 +0100
permalink: /devlog/roller-amiga-z-buffer/
category_label: ROLLER for Amiga · RC1-zbuf
description: "Turning off the Z-buffer took the intro from 11.57 to 14.49 fps on my emulated 68060. Then I noticed an advert on the left wall."
image: /assets/images/roller/z-off-0072.png
image_alt: "An advert along the left wall and red chevrons on the right in frame 72 of the track five replay."
image_caption: "Frame 72 with depth testing off. WinUAE, local Full build, 320 × 200. Watch the wall on the left when you switch modes below."
---

I kept going back to frames **250 and 251**. The blue and white building above the road had disappeared. I’d been looking for missing scenery, but the building was already there. I was painting over it.

That gave me a better test than driving another lap. I could stop the recording on the offending frame, change the drawing order and see whether the windows came back. They did. A few seconds earlier in the same recording, though, I’d picked up a very different wall.

## Look to the left

Try **Off** on frame 72. Watch the grey wall turn into a row of adverts. Now try **Hybrid**, then switch to frame 250 and look above the tunnel entrance.

<div class="roller-compare z-test" id="compare-depth">
  <fieldset class="roller-scene"><legend>Track 5 replay</legend>
    <label><input type="radio" name="z-scene" checked="checked"> Frame 72</label>
    <label><input type="radio" name="z-scene" id="z-250"> Frame 250</label>
  </fieldset>
  <fieldset><legend>Depth testing</legend>
    <label><input type="radio" name="z-mode" checked="checked"> Z32</label>
    <label><input type="radio" name="z-mode" id="z-hybrid"> Hybrid</label>
    <label><input type="radio" name="z-mode" id="z-off"> Off</label>
  </fieldset>
  <div class="z-72">
    <img class="z32" src="{{ '/assets/images/roller/z-full-0072.png' | relative_url }}" width="320" height="200" alt="Z32, frame 72. A grey wall runs along the left side of the road.">
    <img class="hybrid" src="{{ '/assets/images/roller/z-hybrid-0072.png' | relative_url }}" width="320" height="200" alt="Hybrid, frame 72. The grey wall remains on the left.">
    <img class="off" src="{{ '/assets/images/roller/z-off-0072.png' | relative_url }}" width="320" height="200" alt="Off, frame 72. Red and yellow advertising panels cover the left wall.">
  </div>
  <div class="z-250">
    <img class="z32" src="{{ '/assets/images/roller/z-full-0250.png' | relative_url }}" width="320" height="200" alt="Z32, frame 250. Blue windows span the road above the entrance.">
    <img class="hybrid" src="{{ '/assets/images/roller/z-hybrid-0250.png' | relative_url }}" width="320" height="200" alt="Hybrid, frame 250. The building spans the entrance above two cars.">
    <img class="off" src="{{ '/assets/images/roller/z-off-0250.png' | relative_url }}" width="320" height="200" alt="Off after the sorting fix, frame 250. The building is visible again.">
  </div>
</div>

I compared the palette index of each of the 64,000 pixels before drawing the HUD. With depth testing off, **8,274 pixels** changed in frame 72. Hybrid changed **194**. In frame 250 the counts fell to 255 and 69. In the next frame they were 267 and 51.

Z32 is my reference here. The captures tell me where my renderers disagree. To settle what the original artists intended for that wall, I’d still want the same view from DOS.

## Where the time went

Z32 keeps a depth value for every pixel. A piece of road that’s already close to the camera can stop a more distant building from painting over it. At 320 × 200 that’s 250 KiB of depth values to clear and then read or write as the scene is drawn.

I tried halving the buffer to 125 KiB. The smaller values gave me less room to distinguish nearby surfaces and I lost the section priority I used to break ties. The intro gained just 0.02 fps. Unrolling the 68k loop to eight pixels, caching more opaque tiles and rejecting covered spans early also made little difference as a group.

With the buffer off I draw distant sections first. I put detached terrain behind the track and draw a large building before the nearby signs and barriers. Hybrid uses that ordering too. It skips depth testing and writes for terrain and the road centre where there’s no extra stretch of track to draw. It keeps Z32 on the shoulders, walls, cars and buildings.

## The replay and the grid

These are the **local Full builds** I tested before combining the three modes in one executable. I used the 100 MHz 68060 profile in WinUAE with JIT off, SDL12RTG.library 1.7, full detail at 320 × 200, sixteen cars, stereo effects and music. The emulator window stayed in the foreground.

| Renderer | Intro fps | Start fps |
|:---|---:|---:|
| Z32 | 11.57 | 7.82 |
| Z32 with the loop and cache changes | 11.63 | 7.79 |
| Z16 | 11.59 | 7.81 |
| Hybrid | 12.31 | 8.23 |
| Off, sorted | 14.49 | 10.13 |

After five warm-up frames I sampled 180 views, every tenth frame of the intro starting at frame 5. For the start I ran 45 frames with physics and AI. I ran each test twice, reversing the order on the second pass, and divided total frames by total time.

Turning depth testing off saved about **17 ms per intro frame**. On the grid, even the quickest version still took nearly 99 ms per frame. That’s why I want both measurements when I change the renderer. The replay makes it easy to spot a missing building. The start tells me how long I’ll wait to see the car respond.

## Try it in the track 5 demo

[Download RC1-zbuf on GitHub](https://github.com/DrUiD-of-HaCra/Roller-FatalRacing-Whiplash-68k/releases/tag/demo-rc1-zbuf). If you already have the previous Amiga demo, replace just `Track5Cars` with the one from `build/demo`. For a [first installation]({{ '/roller-amiga/' | relative_url }}), the kit includes the importer and source. The original US demo data is separate.

Run `Track5Cars intro 250` in AmigaShell. Step to 251 with the right arrow. **Z** turns depth testing off and back on. **Shift+Z** switches between hybrid and Z32. **Space** pauses or resumes the recording. You can also switch renderers while racing. F1 shows the mode and F2 logs it in the `zbuf` column. Each change starts a fresh FPS measurement.

I tested the **downloadable Demo** separately with the emulator visible in the background, stereo effects and no imported music. Across two runs of each command I got **11.02 fps** for Z32, **11.86** for hybrid and **13.87** with depth testing off. Those numbers belong to a different session from the Full table above. I still need measurements on a real 68060.

```text
Stack 2097152
Track5Cars maxbench zbuf
Track5Cars maxbench hybrid
Track5Cars maxbench noz
```

I’ve kept **Z32 as the default**. If you find a corner where the scenery changes, the most useful detail is the frame number and the pair of modes you compared.

[Download the 26 timed runs as CSV]({{ '/assets/roller-z-buffer.csv' | relative_url }}) · [Compare FULL, DOUBLE and SPRINT]({{ '/devlog/roller-amiga-frame-times/' | relative_url }})
