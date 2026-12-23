---
title: "From FreeSynd to OpenSynd — what changed?"
permalink: /devlog/from-freesynd-to-opensynd/
date: 2026-12-23 21:40:00 +0100
category_label: OpenSynd · Field notes
description: "FreeSynd 0.9 already knew who was driving. What should happen when one of the passengers gets out? That little question takes us from the original code to OpenSynd 0.9.6."
image: /assets/images/stage7/driver.png
image_alt: "A car on a wet road at midnight. The seat display shows 3 and 4 above 2 and 1."
image_caption: "Central Europe · OpenSynd 0.9.5 · Agent 3 has the wheel. Agent 2 is in the lower left square."
---

I’d like agent 2 to get out here. The other three have somewhere to be.

Look at the four green numbers above the car. Number 3 is in the top left square, so he’s the one I need to select if I want to change the destination. What happens to his orders if I select just number 2 and click the car?

## One click in two versions

In [FreeSynd 0.9](https://github.com/DrUiD-of-HaCra/OpenSynd/blob/46f172c12d1951bd8f2cba54a311f7c2704bef204d70104eb8c327b5f77b82a2/game/menus/squadselection.cpp#L251-L303), getting out of a moving car cleared its destination and cancelled the driver’s actions. Any passenger could do it. Further down in the very same file, the code for giving a driving order already checked who was behind the wheel.

In [OpenSynd 0.9.6](https://github.com/DrUiD-of-HaCra/OpenSynd/blob/d42ff690fa626cdb2253994af155ff001239ae949bfc15b206e2c8b37ac58457/game/menus/squadselection.cpp#L345-L373), I use that distinction when someone gets out, too. Number 2 steps onto the street. Number 3 keeps his route.

The case that made this interesting for me was a civilian in the Iraq mission. He has his own journey to make. I can put an agent in his car, go along for the ride and get out again. I want to be able to stand on the pavement and watch him carry on.

<figure>
  <img src="{{ '/assets/images/stage7/night-traffic.gif' | relative_url }}" alt="A car passes the shop windows in Iraq and turns back towards the camera, lighting the road ahead." width="440" height="320" loading="lazy" style="height:auto">
  <figcaption>Iraq · OpenSynd 0.9.5 · Street traffic at midnight. Watch the headlights as the car turns.</figcaption>
</figure>

Taking the wheel is a separate decision. Holster your weapon and right-click an occupied car to try it. Some drivers and vehicles are protected by the mission. With a gun drawn, that same click opens fire. I wrote more about [reading the seat display and driving through traffic]({{ '/devlog/whos-driving/' | relative_url }}).

## Why the file is still called freesynd.ini

If you’ve just unpacked OpenSynd, the first file I ask you to edit still has the old name. It’s a good clue to how the three pieces fit together.

- **Syndicate** supplies the streets you recognise. The maps, graphics and sounds come from your own copy of the game.
- **FreeSynd** gave me a working open-source engine that could read those files, load missions and run the squad. I kept an [unchanged copy of FreeSynd 0.9]({{ site.game_repository }}/tree/upstream/freesynd-0.9) in the repository so you can trace the work back to the [original contributors]({{ site.game_repository }}/blob/upstream/freesynd-0.9/AUTHORS).
- **OpenSynd** is my fork of that engine. I kept the configuration name and the [original data path settings]({{ site.game_repository }}/blob/upstream/freesynd-0.9/data/freesynd.ini). With the GOG edition of *Syndicate Plus*, I point `data_dir` at `SYNDICAT/DATA`. The Windows ZIP includes the engine, so there’s no separate FreeSynd install.

For a comparison with Bullfrog’s DOS game, [switch between three views of the first mission]({{ '/devlog/whats-different-from-syndicate/' | relative_url }}). The two code links above answer a different question. They show exactly where I changed a rule I inherited from FreeSynd.

## Try it with your own squad

Pick a long stretch of road and an empty car. Here’s how I’d check the passenger’s order in 0.9.6.

1. Select the squad with **0** and left-click the car. Wait for all four numbers. Check who got the top left seat this time.
2. Select the driver and click a spot well down the road. Press **Space** while the car is moving. [Zoom in with the mouse wheel]({{ '/devlog/camera-and-squad-controls/' | relative_url }}) and pick out a passenger’s number.
3. Resume with **Space**, select just that passenger by clicking their portrait and left-click the car. Keep the camera on the passenger for a moment. Does the car continue towards the spot you picked?

If the car stops, there’s a lovely little problem to solve. Did the driver lose the order, or is someone standing in the road? In 0.9.6 you can open the console during the mission and enter `debug.record` **after** you’ve seen it happen. The recording goes back to the start of the mission. [Replay the drive from another angle]({{ '/devlog/a-second-look/' | relative_url }}) and watch the pavement ahead of the car.

[Download OpenSynd on itch.io]({{ site.game_itch }}) · [Set up Syndicate on Windows]({{ '/getting-started/' | relative_url }}) · [OpenSynd FAQ]({{ '/opensynd/' | relative_url }}#faq)
