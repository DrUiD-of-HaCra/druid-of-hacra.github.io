---
title: "How long can I wait for the next frame?"
date: 2026-12-17 00:01:00 +0100
permalink: /devlog/roller-amiga-frame-times/
category_label: ROLLER for Amiga · RC1
description: "The same start took me from 7.26 fps to 15.80 fps on the 68060 profile. Switch between the pictures and you can see what I left out."
image: /assets/images/roller/full190.png
image_alt: "The timing panel over the right side of the tunnel on track five in FULL mode."
image_caption: "RC1-stereo in WinUAE with the profiler open. I saved the screenshots in a separate run. The FPS counter in each picture is a snapshot."
---

When I turn into a corner, I want to see what the car did before I have to correct it. That’s why I’ve been looking at how long I have to wait for the next picture, especially with fifteen other cars on the track.

On a **100 MHz 68060** I’m aiming for a playable **10–15 fps**. That gives me roughly 67 to 100 milliseconds per frame. On a **Vampire V4** I’d like **25–30 fps**, which leaves about 33 to 40 milliseconds. I still need to drive the game on both machines to find out how close I am.

## What disappears at 15 fps?

Look above the barrier on the right as the green car crosses the line. In FULL you can see the stand and the clouds. Switch to DOUBLE and they’re still there. The edges of the cars and the chequered line get coarser because I draw every other line of the scene twice.

<div class="roller-compare" id="compare-modes">
  <fieldset class="roller-scene"><legend>Track 5</legend>
    <label><input type="radio" name="roller-view" checked="checked"> Start</label>
    <label><input type="radio" name="roller-view" id="roller-tunnel"> Tunnel</label>
  </fieldset>
  <fieldset class="roller-quality"><legend>Graphics mode and average fps at the start</legend>
    <label><input type="radio" name="roller-quality" checked="checked"> FULL <strong>7.26 fps</strong></label>
    <label><input type="radio" name="roller-quality" id="roller-double"> DOUBLE <strong>9.42 fps</strong></label>
    <label><input type="radio" name="roller-quality" id="roller-sprint"> SPRINT <strong>15.80 fps</strong></label>
  </fieldset>
  <div class="roller-start">
    <img class="view-full" src="{{ '/assets/images/roller/full036.png' | relative_url }}" width="320" height="200" alt="FULL at the start. The grandstand and clouds are visible on the right.">
    <img class="view-double" src="{{ '/assets/images/roller/double036.png' | relative_url }}" width="320" height="200" alt="DOUBLE at the start. The stand remains and the chequered line has doubled rows.">
    <img class="view-sprint" src="{{ '/assets/images/roller/sprint036.png' | relative_url }}" width="320" height="200" alt="SPRINT at the start. Blue sky replaces the stand and clouds on the right.">
  </div>
  <div class="roller-turn">
    <img class="view-full" src="{{ '/assets/images/roller/full143.png' | relative_url }}" width="320" height="200" alt="FULL in the tunnel. Red and white direction arrows follow the bend ahead.">
    <img class="view-double" src="{{ '/assets/images/roller/double143.png' | relative_url }}" width="320" height="200" alt="DOUBLE in the tunnel. The arrows around the bend are still visible.">
    <img class="view-sprint" src="{{ '/assets/images/roller/sprint143.png' | relative_url }}" width="320" height="200" alt="SPRINT in the tunnel. The far side of the bend is missing.">
  </div>
</div>

Now try SPRINT in the tunnel. The arrows around the bend disappear. I limit the view to twelve sections ahead, skip the extra sections specified by the track and leave out the clouds and outer terrain. If you want to keep the view and save some drawing time, try DOUBLE in the F10 menu. During a race, G switches between FULL and SPRINT.

I ran the same 16-car start twice per mode, from SPRINT through DOUBLE to FULL and then in reverse order. Each score above covers 90 timed frames in total. The 100 MHz 68060 profile had JIT off, SDL12RTG.library 1.7 (r6), stereo effects and no music. WinUAE stayed in the foreground throughout every timed start. The numbers above the pictures refer to the start in both views.

## Does window focus matter?

I also logged the active Windows process every 100 ms. Three 1,000-frame SPRINT runs with r6 in the foreground gave me **23.23, 23.12 and 24.85 fps**. A visible window in the background gave me 24.64 fps. With the window minimised for 565 of 576 samples I got 17.65 fps. I’ll keep the window visible for future tests. That one minimised run can’t explain all the variation in my earlier results.

The longer run includes faster sections after the start. I haven’t timed the same thousand frames in DOUBLE or FULL on this profile yet.

## Back to track five

I took the RC1-stereo sources and built the Full edition with `TOUR_BENCH` enabled. I used sixteen cars at 320 × 200 with stereo effects and left the music off. I ran SPRINT on the 68060 and V4 profiles and full detail on the two PiStorm profiles.

After five warm-up frames I timed the next thousand. The script advances the physics four steps per frame. Each run reached the second lap, with one jump, one landing and no resets. The game clock read 40.2 seconds.

## The 68060 and V4 profiles

For these runs I switched off JIT and used `TourBench racebench grid16 sprint`. SPRINT brings the horizon closer and draws alternate lines of the scene. I kept the sixteen cars, stereo effects and the same thousand frames.

**68060 at 100 MHz.** My first run with SDL r5 averaged **8.6 fps** over 1,000 frames. The median frame took 115 ms and the slowest five per cent took roughly 171 ms or more. Even the median was over the 100 ms I can afford for 10 fps.

**Vampire V4 profile.** I got **52.8 fps**. The median was 18 ms and the 95th percentile was 29 ms. Every frame came in under 40 ms. I’m still waiting to see what the actual V4 does. WinUAE is running a 68060 here and the V4 uses a 68080.

I also tried a separate setting intended to give me about 80 MWIPS in Whetstone. That run averaged **43.6 fps** with a median of 21 ms. The CPU test read 78.0 MWIPS before the race and 64.6 afterwards. On the 060 profile it went from 36.8 to 22.1, and on the V4 profile from 88.0 to 67.1. That much variation makes it difficult to predict how the game will run on hardware.

[Download the three SPRINT runs (CSV)]({{ '/assets/roller-sprint.csv' | relative_url }})

## Where did the 15 fps come from?

When I tried the development build of SDL12-RTG r6, I used the short test in the game itself. Run `Track5Cars racebench grid16 sprint` and it times just **45 frames** after the warm-up. With four 10 ms physics steps per frame, that’s only 1.8 seconds of driving.

I ran r5, r6, r6 and r5 in that order. On the 68060 profile the two starts with r5 averaged **15.08 fps** between them. The two with r6 averaged **15.60 fps**. I was already seeing 15 fps with the old library.

So I went back to the first long run and added up those same 45 frames. They took 4.28 seconds, or **10.51 fps**. The last hundred frames averaged **6.37 fps**. The part of the race I timed made a difference, and so did the session. Whetstone fell to 22.1 MWIPS after that first run. During the short tests my readings ranged from 36.1 to 40.9 MWIPS.

## Running the full test again

I repeated the thousand frames with each library, starting with r6. This time I also timed the first 45 frames **within each long run** so I could compare the start and the rest of the race without restarting the emulator.

- **First r5 run** — 10.51 fps at the start, 8.64 fps overall.
- **r6 development build** — 13.73 fps at the start, 9.79 fps overall.
- **Second r5 run** — 12.04 fps at the start, 20.33 fps overall.

<figure>
  <img src="{{ '/assets/images/roller/060-sprint.svg' | relative_url }}" width="640" height="350" alt="The second r5 run peaks near 29 fps in frames 301 to 400. The first r5 run and r6 both finish close to 6.5 fps.">
  <figcaption>Each point covers 100 frames. The dashed line marks 10 fps, the lower end of my goal for a 100 MHz 68060.</figcaption>
</figure>

The second r5 run is the one that surprised me. Both r5 runs used the same executable and library. Both reached the second lap in exactly the same simulation time, yet one finished in 49 seconds of wall time and the other took 116. The CPU test after the repeats gave me 22.3 MWIPS with r6 and 37.5 with r5. Another WinUAE instance was running on the host for part of the retest. I can’t separate the effect of the library from the variation between sessions.

I also ran the short test again immediately after each long run and CPU check. Those starts came out at 5.74 fps with r6 and 13.85 fps with r5. A single number would give a misleading impression of how this will play on a real 060.

[Download all three 68060 runs (CSV)]({{ '/assets/roller-060-sprint.csv' | relative_url }})

## What changed with SDL r6?

The game draws into an 8-bit surface. Once the cars, road and dashboard are in place, I call `SDL_UpdateRect` to put the frame on screen. One change in r6 speeds up looking up palette colours for a 32-bit display. I wanted to time that last call on its own.

I used a separate build to time four updates of the same picture and divided the elapsed time by four. In a window on the 68060 profile the cost per update fell from **4.61 to 3.74 ms**. On the V4 profile it fell from **1.96 to 1.60 ms**. The regular in-game profiler also showed a drop in the window on the V4 profile, from 1.99 to 1.54 ms per frame.

In full screen the V4 profile took about **0.18 ms** per update with either library. Over 1,000 frames I got 64.50 fps with r5 and 63.22 fps with r6. Both runs had a median of 15 ms and a 95th percentile of 24 ms. If I want to save several milliseconds per frame in full screen, I’ll have to look elsewhere.

With JIT on, the short full-detail starts went from 33.3 to 30.7 fps on the PiStorm 3 profile and from 100.6 to 88.8 fps on the 4B profile. The CPU timings varied enough that I’d want to repeat those tests on real boards before blaming SDL.

[Download the short SDL tests and CPU readings (CSV)]({{ '/assets/roller-sdl-r5-r6.csv' | relative_url }})

## PiStorm profiles at full detail

For the following two runs I switched JIT back on and used full detail. Both settings affect the frame times, so I keep these results separate.

**PiStorm 3 profile (Pi 3A+).** The run took 50.5 seconds, an average of **19.8 fps**. The median frame took 42 ms. One frame in twenty took about 114 ms or longer. I counted 485 frames that fit into 40 ms.

**PiStorm 4B profile.** The same thousand frames took 9.4 seconds, or **106.2 fps**. The median was 9 ms and the 95th percentile was 16 ms. Only one frame took longer than 40 ms.

That 106.2 fps tells me how quickly the script finished. In an interactive race the simulation follows elapsed time. The monitor also has its own refresh rate.

## What happened on the last hundred frames?

On the PiStorm 3 profile the first hundred frames took 2.43 seconds and the last hundred took 8.05. I’d like to know how much of that was down to what I was drawing. There’s a problem with this run, though.

I ran a short Whetstone CPU test immediately before and after each race. On the PiStorm 3 profile it fell from 224 to 93 MWIPS. On the 4B profile it went the other way, from 356 to 585 MWIPS. Even the speed of the emulator changed enough to affect the comparison.

Both profiles use a 68060 with an FPU in WinUAE, a 16 MiB JIT cache, 128 MB of Fast RAM and 32 MB of RTG memory. I adjusted the CPU speed to approximate a Pi 3A+ or a Pi 4B. That leaves out the way Emu68, the Raspberry Pi and the Amiga bus work together on a real PiStorm.

For the hardware test I want to repeat the same race, then take the wheel myself. The part I’m most interested in is the first steering correction after landing.

[Download both PiStorm runs (CSV)]({{ '/assets/roller-rc1-stereo.csv' | relative_url }}) · [Why track five?]({{ '/devlog/roller-amiga-track-five/' | relative_url }}) · [ROLLER for Amiga]({{ '/roller-amiga/' | relative_url }})

[Download the track 5 demo](https://github.com/DrUiD-of-HaCra/Roller-FatalRacing-Whiplash-68k/releases/tag/demo-rc1-stereo-r6) · [Amiga source on GitHub](https://github.com/DrUiD-of-HaCra/Roller-FatalRacing-Whiplash-68k)
