---
title: "What changed in ROLLER from RC2 to RC13?"
date: 2026-12-23 00:01:00 +0100
permalink: /devlog/roller-amiga-rc2-to-rc13/
category_label: ROLLER for Amiga · Development notes
description: "In RC2 I kept restarting track five to measure the first 90 frames. In RC13 I can save a race, rewind to a bend I took badly and have another go at it."
image: /assets/images/roller/rc2-on-track.png
image_alt: "A green car ahead of the player on a city street in the RC2 demo."
image_caption: "Track five in RC2. The public Amiga demo still uses this circuit."
---

When I [wrote about RC2]({{ '/devlog/roller-amiga-rc2/' | relative_url }}), I wanted to know how much time the 68060 spent drawing sixteen cars on the starting grid. I could run the same Amiga executable in software or through MiniGL, switch off the car textures and repeat the test.

That was handy for me. If you had just downloaded the game and wanted to pick a car, find out how it handled and beat your best lap, you had a lot less to work with.

The public builds were RC2, RC6 and RC13. Here’s what you’ll notice if RC2 was the last one you tried.

## Before the lights go out

<div class="roller-compare" id="compare-builds">
  <fieldset class="roller-quality"><legend>Choose a build to see how you set up a race</legend>
    <label><input type="radio" name="roller-build" checked="checked"> RC2 <strong>Race menu</strong></label>
    <label><input type="radio" name="roller-build" id="roller-double"> RC6 <strong>Race Setup</strong></label>
    <label><input type="radio" name="roller-build" id="roller-sprint"> RC13 <strong>Main menu</strong></label>
  </fieldset>
  <img class="view-full" src="{{ '/assets/images/roller/rc2-race-menu.png' | relative_url }}" width="320" height="200" alt="RC2 shows a small car above a list of track, team, grid, graphics and music settings.">
  <img class="view-double" src="{{ '/assets/images/roller/rc6-race-setup.png' | relative_url }}" width="320" height="200" alt="RC6 adds the circuit outline, race type and separate sound levels.">
  <img class="view-sprint" src="{{ '/assets/images/roller/rc13-menu.png' | relative_url }}" width="640" height="400" alt="RC13 uses the purple DOS menu with separate pages for the car, track, driver and race settings.">
</div>

In **RC2**, F10 brought up a small panel over the road. You could pick a team and race with 5, 8 or 16 cars. By **RC6** I’d added a two-car grid and drawn the outline directly from the track data. I kept that compact setup screen in **RC13**. Press **F2 in the main menu** if you prefer it.

The longer route is more fun. RC7 brought in the original menu graphics and palettes. In RC8 I could open the garage, watch the car turn and compare acceleration and top speed before choosing a team. The track page also shows the elevation profile. The outline tells you where the bend is. The side view gives you a clue about what happens to the road on the way there.

![The RC13 garage showing the rotating Auto Ariel and the performance gauges]({{ '/assets/images/roller/rc13-garage.png' | relative_url }})

## RC3 to RC6 · A second attempt at the same corner

One of my favourite additions is tucked away in the replay controls. Say I come into a bend too fast, hit the wall and lose three places. I want to try braking earlier, with the other cars in the same positions.

1. Choose one of four replay slots with the square bracket keys and press **N** to save the run.
2. Press **J** to play it back. Pause with **Tab** just before the bend. While paused, the full stop key advances the replay by 10 milliseconds.
3. Press **D** to take over the car. Try another line. If you want to keep that attempt, save it in a different slot.

Practice laps stay out of the record book. For a clean time, choose **Time Trial**. You get five laps on your own. Recovering the car invalidates the current lap, and the game remembers which car set the best time.

I also wanted to hear where the nearest rival was. In RC5 its engine moves across the stereo field as the car changes sides. Hold **V** to look back. With manual gears, **Q** shifts down and **E** shifts up. **A** puts the automatic gearbox back in charge. On a CD32 pad the shoulder buttons change gears.

## RC7 to RC12 · What happens when the road moves?

The interesting part of a moving ramp is the instant the tyres leave it. The car can reach the same spot at the same speed twice and find the road at a different angle.

In RC4 I started updating the moving sections at 36 ticks per second for the player and the other drivers. I came back to the same problem from two directions. In RC10 I changed how the chase camera follows the road as the car takes off. In RC11 I worked on the launch itself, taking the change in slope, speed and surface flags into account. The same landing damage calculation now applies to the other cars.

I use my own retail tracks to check these cases. The public demo is still limited to track five. I still need to compare jumps, collisions and the other drivers’ behaviour side by side with DOS.

RC9 put the field on the map and added driver labels. By RC12 I could follow the same cars all the way to the results screen. Press **Enter** at the finish to see the podium, then **Space** to continue.

## RC13 · The first 50 seconds

The US demo starts with two logos. Leave it running and you’ll see sixteen cars race around track five. The Amiga draws the road and the cars as the recording plays.

![Whiplash and the prompt to start playing over the opening race]({{ '/assets/images/roller/rc13-intro.png' | relative_url }})

My first pass stayed behind the same car. I’d read the race recording and missed the camera instructions in its header. Each entry takes just six bytes and tells the game when to change the view, which driver to follow and which camera to use. The positions of the cameras beside the road come from the track file.

Press **F11 in the main menu** and watch the first twenty seconds. Around seven seconds in, the view moves in behind the car. At twelve seconds it cuts back to the trackside. A few seconds later you’re in the car as it spins. I kept the benchmark camera fixed so I can still compare the same view between builds.

## Three things to know before upgrading

**Esc pauses the race.** CD32 Play does the same. You can change a setting and continue driving. Quit Race takes you back to the main menu.

**The graphics options have moved.** In the menu or during a pause, press **G** for Graphical Detail or **S** for Amiga Settings. The first page lets you change the view distance, scenery and textures. The second is where I put the renderer, mipmaps and FPS counter. I wrote about [why the lettering looked wrong at 640×400]({{ '/devlog/roller-amiga-rc13/' | relative_url }}) in the previous post.

**Import the demo again.** RC2 shipped with SDL12RTG.library 1.10. RC13 includes version 1.12 from SDL 1.2.15-RTG r11. Back up the old library and install the supplied one. The new importer also needs to extract the extra sounds, menu artwork and results screens into a fresh directory.

[Download Demo RC13](https://github.com/DrUiD-of-HaCra/Roller-FatalRacing-Whiplash-68k/releases/tag/demo-rc13) · [Installation and requirements]({{ '/roller-amiga/' | relative_url }})

I checked the menus at 320×200, 640×400 and 800×600 in WinUAE. The **8.25 fps** I reported for the 16-car start in FULL came from the RC2 test on the emulated 100 MHz 68060 profile. I haven’t repeated that comparison under identical conditions for RC13.

If you’re running it on a real 68060 or a Vampire V4, I’d like to know how the first bend feels with sixteen cars. Please include the CPU, graphics card, resolution and renderer. That will help me set up the next comparison.
