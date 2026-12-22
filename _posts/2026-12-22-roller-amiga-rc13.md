---
title: "Why the menu still looked like 320x200"
date: 2026-12-22 00:01:00 +0100
permalink: /devlog/roller-amiga-rc13/
category_label: ROLLER for Amiga · Demo RC13
description: "I had selected 640x400 in ROLLER. The first thing that made me check the setting again was the lettering on the left of the main menu."
image: /assets/images/roller/rc13-menu.png
image_alt: "The RC13 menu with the outline of track five and the list of options on the left."
image_caption: "The menu after the fix. RC13 Demo running in WinUAE at 640x400."
---

I could read CAR and TRACK well enough. By the time I got down to AMIGA SETTINGS, some of the letters had run together. Had the DOS version really looked like that on a 486?

## Where the pixels went

I went back to the [ROLLER source](https://github.com/FatalDecomp/ROLLER/tree/306ee81ea02e63f8271edc9e68b0057af5e1c0da). In `frontend_screens.c` the game switches to SVGA for the menu. Following that call into `3d.c` explains how you could race at 320x200 and still get a 640x400 menu. Even the Mode X path in `copyscreenmodex` skips alternate columns but keeps all 400 lines. That's what I found in the code. I still haven't tried it on an original PC.

On the Amiga I had already thrown away half the rows and half the columns while importing the artwork. By the time I selected 640x400, all I could do with each remaining pixel was draw it four times.

RC13 keeps the original menu graphics and font in `menu640.bin`. The shades along the edges of the letters survive the import. The garage uses the same artwork, with a separate area for the rotating car.

![A green car in the garage with the car list and performance gauges](/assets/images/roller/rc13-garage.png)

I still want to be able to run the whole game at 320x200 on the Amiga. For the small labels I used a 5x7 font. Look at the space between the letters in RACE SETUP and AMIGA SETTINGS in the low resolution version below.

![The compact lettering in the RC13 menu at 320x200](/assets/images/roller/rc13-low.png)

## Esc finally lets me keep the race

I used to have to start over if I pressed Esc out of habit. Now I can pause, change the detail settings and return to the same race. The Play button on a CD32 pad opens the same screen.

![Configuration with Continue selected](/assets/images/roller/rc13-pause.png)

I put the 16 entries in Graphical Detail back in DOS order. Two of them are particularly easy to confuse. **Display** sets the output resolution. **Screen Size** changes how much of that screen the race occupies. Try shrinking the view by one step while leaving Display at 640x400.

![Graphical Detail showing Screen Size at 100 percent and Display at 640x400](/assets/images/roller/rc13-detail.png)

The renderer, mipmaps and FPS counter live in Amiga Settings. Press G for the original detail page or S for the Amiga options.

![The Display tab in Amiga Settings](/assets/images/roller/rc13-settings.png)

## Leave it alone for half a minute

After the two logos the US demo runs a 16-car race for about 50 seconds. I can watch the cameras change again by pressing F11 in the main menu or just leave it there for 30 seconds.

![The Whiplash demonstration race under the press a key prompt](/assets/images/roller/rc13-intro.png)

At the other end of the race, the importer now keeps the original backgrounds for the results and winner screens. I moved the key hints above the table so the last driver still has a row on a full grid.

![Five cars in the results table on the original background](/assets/images/roller/rc13-results.png)

I checked the menus at 320x200, 640x400 and 800x600 in WinUAE. I also imported the US demo from both release archives. All 39 installed files matched. The [RC2 timing figures](/devlog/roller-amiga-rc2/) still belong to that earlier build. I'd like to hear how quickly the menus respond on a real 68060, especially when coming back from a race.

[Download Demo RC13](https://github.com/DrUiD-of-HaCra/Roller-FatalRacing-Whiplash-68k/releases/tag/demo-rc13) or see the [Amiga installation notes](/roller-amiga/). Pick either ZIP or LhA and import the US demo into a fresh directory. An older installation will be missing the new artwork. The package includes SDL12RTG.library 1.12 from SDL 1.2.15-RTG r11.
