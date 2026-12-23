---
title: "A second look"
seo_title: "How to record and replay a Syndicate mission in OpenSynd"
permalink: /devlog/a-second-look/
date: 2026-12-20 20:20:00 +0100
category_label: Stage 8 · Released
description: "How a traffic problem in Iraq led me to the lights in the windows, and how to send a mission replay in OpenSynd 0.9.6."
image: /assets/images/stage8/on-the-move.png
image_alt: "The squad crosses a square in Iraq with the first agent’s route and equipment visible."
image_caption: "Iraq, noon preview. OpenSynd 0.9.6 with Syndicate Plus data from GOG."
---

I was trying to find out why a car in Iraq had stopped. I had a recording of the mission, the orders I’d given and the exact time between updates. I could even tell you the number of the car. Thirteen.

The recording played back for just over a minute. Then the game stopped it. At tick 1831, the city on my screen had started to disagree with the one I’d played in.

<figure>
  <img src="{{ '/assets/images/stage8/on-the-move.gif' | relative_url }}" alt="Four agents move across the pavement in Iraq. The cyan line shows the first agent’s route." width="640" height="400" loading="lazy" style="height:auto">
  <figcaption>A fresh recording in Iraq · Noon preview · Live play with agent and route overlays.</figcaption>
</figure>

## The windows

The car had its own problem. A driver already sitting at the destination was trying to line up with the lane again. That little manoeuvre could turn the car the wrong way for the next order.

The replay sent me looking elsewhere. In a new test I compared two runs at the same tick. The pedestrians and cars were in the same places, following the same routes. One run had used an extra random number.

I’d missed four little calls in the window animations. The length of time a light stayed on depended on a random sequence started when the program launched. When the animation finished, the window drew its next decision from the same sequence as the people in the street. Open the game again and a light could go out a fraction earlier, changing the next decision down on the pavement.

Each window now has its own repeatable sequence. The old recording didn’t save those timings. I kept it as a failure case. In a new five-minute run, all 4,485 checks matched twice in the same process and once after restarting the game.

## Let me see what you saw

I started working on OpenSynd in September. This is the eighth part of sharing that work, and it includes a tool I wanted for the moment when something odd has *just happened* and I wish I’d been recording.

- Open the console with the key below Esc during a campaign mission.
- Enter `debug.record`. It includes the orders from the start of the mission.
- Enter `debug.record stop` to close the recording.
- Zip the indicated `session-N` folder. Check the contents first, as it includes your campaign save from before the mission. Keep the original game data out of the report.
- Tell me the build, mission, what you expected and roughly when to look.

<figure>
  <img src="{{ '/assets/images/stage8/second-look.gif' | relative_url }}" alt="The same squad follows its route during replay, with the camera moved and the route still visible." width="640" height="400" loading="lazy" style="height:auto">
  <figcaption>The same orders replayed at 2× with a different camera and the campaign clock. The noon preview belongs to the live view.</figcaption>
</figure>

You can try it yourself. In a campaign mission, enter `debug.replay session-1` with the folder number you got. Close the console. Pause with Space, move the camera and use `debug.replay step` to advance a single update. Exiting takes you back to mission preparation. You lose the interrupted live attempt, so finish anything you want to keep first.

<figure>
  <video controls playsinline preload="none" width="640" height="400" style="width:100%;height:auto" poster="{{ '/assets/images/stage8/on-the-move.png' | relative_url }}" aria-label="The squad in Iraq during replay">
    <source src="{{ '/assets/images/stage8/second-look.mp4' | relative_url }}" type="video/mp4">
  </video>
  <figcaption><a href="{{ '/assets/images/stage8/second-look.mp4' | relative_url }}">Watch the longer replay clip (MP4)</a></figcaption>
</figure>

Try `debug.id on` to see who is who, then `debug.pathfinding ped:0` to follow the first agent’s route. For all 41 commands, 86 settings and the script syntax, [open the console reference (TXT)]({{ '/assets/opensynd-0.9.6-console.txt' | relative_url }}).

<figure>
  <img src="{{ '/assets/images/stage8/after-dark.gif' | relative_url }}" alt="The agent overlay shows ranges and status beside a car on a rainy street at night." width="640" height="400" loading="lazy" style="height:auto">
  <figcaption>Central Europe · Midnight and rain previews · Agent 1 selected for inspection.</figcaption>
</figure>

## One loose end from Stage 7

A calm gangster who finds a pistol keeps it holstered. Point a weapon at him and he can draw his without firing. Once he loses sight of the threat or you put your gun away, he waits two seconds and puts his away too. Gunfire is a different story.

The failing Stage 7 test (P126) expected him to draw the moment he found a gun. I’ve kept the behaviour you saw in 0.9.5 and added a test that follows him through the whole encounter.

## Try Stage 8

- [Download OpenSynd 0.9.6 for Windows x64](https://github.com/DrUiD-of-HaCra/OpenSynd/releases/download/v0.9.6/OpenSynd-0.9.6-Windows-x64.zip). You’ll need your own original Syndicate data. The base game from GOG works.
- [Release notes and checksums](https://github.com/DrUiD-of-HaCra/OpenSynd/releases/tag/v0.9.6)
- [Keyboard and mouse controls](https://github.com/DrUiD-of-HaCra/OpenSynd/blob/v0.9.6/README.md#controls)
- [Browse console commands by topic](https://github.com/DrUiD-of-HaCra/OpenSynd/blob/v0.9.6/README.md#console-reference)

OpenSynd is developed by DrUiD / HaCra.
