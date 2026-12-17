---
title: "Sixteen cars on track five"
date: 2026-12-16 00:01:00 +0100
permalink: /devlog/roller-amiga-track-five/
category_label: ROLLER for Amiga · RC1
description: "The view from the back of the grid gave me a useful test for the Amiga renderer."
image: /assets/images/roller/grid.png
image_alt: "The back of a red car fills the centre of the screen. The position display reads 16."
image_caption: "Starting last on track 5. RC1 Full running in WinUAE with the original PC game data. The counter reads zero at the start of this automated run."
---

The first thing I wanted to do with *Fatal Racing* on the Amiga was drive it. Once I could get around the track, I found myself spending a surprising amount of time standing still on the starting grid.

Look at the red car in the middle of the picture. It takes up quite a bit of the screen. Further up the road the same car would cover a handful of pixels. If I want to find out what it costs to texture the cars, I need to keep the camera in the same place from one run to the next.

## Why track five?

It’s the track in the playable demo of *Whiplash*, the American release of *Fatal Racing*. There’s a recording of a race in the demo, too. I found the same recording in the full game under a different name. It’s `INTRO1.GSS` in the demo and `INTRO6.GSS` in my retail copy.

That gave me a repeatable test. I can stop on the same frame and look at the same group of cars after changing the renderer. The Amiga version reads the positions from the recording and follows one of the drivers with its own chase camera. I still have some work to do to reproduce the original camera cuts.

<figure>
  <img src="{{ '/assets/images/roller/start.png' | relative_url }}" width="320" height="200" alt="A five-car start on track 5 with the chequered line visible across the road.">
  <figcaption>RC1 Full, this time with five cars. Both pictures come from the Amiga build running in WinUAE.</figcaption>
</figure>

<h2 id="how-fast-was-a-pentium-100">How fast was a Pentium 100?</h2>

Before I started chasing frame rates on the Amiga, I wanted to know what it was like to play the original on a PC back then. I dug out the `READ.ME` from the *Whiplash* demo. It gives a 486 DX2/66 as the minimum and recommends a Pentium. How fast a Pentium? A [review in *Dziennik Bałtycki* from January 1996](https://bibliotekacyfrowa.eu/Content/61462/PDF/57447-0001.pdf#page=9) suggested 100 MHz for smooth play in SVGA.

I don’t have either PC here. I spent some time digging through old Dhrystone and Whetstone results, then looked at how quickly those machines could copy a block of memory. That was the interesting bit. In [one set of measurements from 1997](https://www.flashsear.net/fs/prof/papers/harvard-thesis-tr03-97.pdf#page=34), two PCs with the same Pentium 100 managed about 20 MB/s and 40 MB/s. The boards, cache and memory were different. That’s quite a gap when you have to move a whole screenful of pixels every frame.

I ran the same 16-car replay on track five in DOSBox-X with the sound muted and counted how often the picture changed. I measured 51 seconds on the 486 setting and 48 seconds on the Pentium setting.

- **486 DX2/66** averaged about **6.5 fps** in software VGA at 320 × 200. With an emulated 3dfx card at 640 × 400 it managed **15.2 fps**.
- **Pentium 100 MHz** averaged about **18.5 fps** in VGA and **34.7 fps** with 3dfx.

The VGA figures were the ones I took back to the Amiga. Both versions draw the scene in software at 320 × 200. Even on the same Pentium setting, the view mattered. In a separate VGA run I got about **24 fps** over two seconds at the race start. Looking at the same run in longer stretches, I counted **23 fps** from seconds 41 to 51 and **26 fps** from 51 to 61.

These are estimates from emulation. I used them to get a feel for the pace of the original. My WinUAE test covers different frames of the replay, so a direct speed comparison would be misleading.

## What can I leave out for one run?

In [DruidFire]({{ '/druidfire/' | relative_url }}) I can measure a single drawing operation. Here I want to know what happens to the rest of the frame when I take something away. I put a few switches on the keyboard.

- **B** keeps the cars and switches their textures on or off.
- **C** takes the cars out of the picture.
- **T** switches the road textures on or off.
- **F11** draws every other line of the scene and repeats it. The instruments still use all 200 lines.

<figure>
  <img src="{{ '/assets/images/roller/profile.png' | relative_url }}" width="320" height="200" alt="A timing panel over the right side of the road shows where the renderer spent the frame.">
  <figcaption>RC1 Demo with the profiler open. This is a single frame during an automated run in WinUAE.</figcaption>
</figure>

That last switch is interesting. The renderer can skip half the rows, but I still have to get a complete 320 × 200 picture onto the screen. I ran into a similar question while working on [the palette conversion in SDL12-RTG]({{ '/devlog/sdl12-rtg-r3/' | relative_url }}).

At 30 frames per second I get about **33 milliseconds** to do the lot. That’s the top end of my 25–30 fps goal for the Vampire V4. On a 100 MHz 68060 I’m aiming for a playable 10–15 fps. I’ve written up [what I measured with sixteen cars in WinUAE]({{ '/devlog/roller-amiga-frame-times/' | relative_url }}).

For now I’ve checked three views on each of the 24 tracks and run races with five and sixteen cars in WinUAE. Next I want to compare what happens when the car leaves the road and lands again. It’s quite easy to get a convincing still picture of a jump. You feel the difference as soon as you try to steer after landing.

[ROLLER for Amiga]({{ '/roller-amiga/' | relative_url }}) · [The original ROLLER project](https://github.com/FatalDecomp/ROLLER)

[Download the track 5 demo](https://github.com/DrUiD-of-HaCra/Roller-FatalRacing-Whiplash-68k/releases/tag/demo-rc1-stereo-r6) · [Amiga source on GitHub](https://github.com/DrUiD-of-HaCra/Roller-FatalRacing-Whiplash-68k)
