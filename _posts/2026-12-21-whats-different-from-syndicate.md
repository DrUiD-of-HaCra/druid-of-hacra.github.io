---
title: "What’s different from the original Syndicate?"
seo_title: "Syndicate on DOS and OpenSynd compared in Western Europe"
permalink: /devlog/whats-different-from-syndicate/
date: 2026-12-21 11:38:00 +0100
category_label: OpenSynd · Field notes
description: "I went back to the first mission in DOS and OpenSynd 0.9.6. Here’s what you’ll notice before you fire your first shot."
image: /assets/images/western-europe/team.png
image_alt: "The OpenSynd team selection screen with a pistol, the agent’s stats and the World Map button."
image_caption: "OpenSynd 0.9.6 · Team selection before the first mission in Western Europe."
---

See the little line of figures below the pistol? That’s the first thing I’d point out to someone coming back to *Syndicate*. Compare it with the [original team screen]({{ '/assets/images/western-europe/dos-team.png' | relative_url }}). In OpenSynd I can check the load and speed here, then press **Esc** to go straight back to the world map.

## Four agents and a tree

When I think of *Syndicate*, I see a city. Then I start a new campaign and remember where Bullfrog actually put me. I’m standing in a field, with four agents and a tree.

I ran the DOS game from *Syndicate Plus* on GOG, then loaded Western Europe in the Windows build of OpenSynd 0.9.6 from itch.io. Here’s the starting position in both games. Use the buttons to switch views.

<fieldset class="western-europe">
  <legend>Western Europe · Mercenary Camp</legend>
  <input type="radio" name="view" id="original" checked><label for="original">DOS</label>
  <input type="radio" name="view" id="noon"><label for="noon">Noon</label>
  <input type="radio" name="view" id="midnight"><label for="midnight">Midnight</label>
  <figure>
    <img src="{{ '/assets/images/western-europe/dos.png' | relative_url }}" width="640" height="480" alt="The DOS squad in a diagonal line beside a tree, with the entrance to the camp on the left.">
    <figcaption>Syndicate · DOSBox capture from the GOG edition. The black borders are part of the original output.</figcaption>
  </figure>
  <figure>
    <img src="{{ '/assets/images/western-europe/noon.png' | relative_url }}" width="640" height="400" alt="The same four starting positions beside the tree in the daylight palette.">
    <figcaption>OpenSynd 0.9.6 · Noon preview. Look at the ground around the agents’ feet.</figcaption>
  </figure>
  <figure>
    <img src="{{ '/assets/images/western-europe/midnight.png' | relative_url }}" width="640" height="400" alt="The four agents light a patch of ground around them while the edges of the field fade into darkness.">
    <figcaption>OpenSynd 0.9.6 · Midnight preview. I kept the mission paused and changed the hour.</figcaption>
  </figure>
</fieldset>

The DOS camera shows more of the entrance to the camp. The two OpenSynd shots line up exactly. At midnight you can see where the agents’ light falls off. Walk one of them away from the others and you can take that light with you.

OpenSynd grew out of FreeSynd 0.9. I’m comparing the current build with the DOS game here. For a closer look at what I inherited from the FreeSynd team, see [From FreeSynd to OpenSynd]({{ '/devlog/from-freesynd-to-opensynd/' | relative_url }}).

## Where did the fourth agent go?

The original already let you select a group, move agents with the scanner and centre the view on someone by right-clicking their portrait. The [PC manual](https://www.mocagh.org/origin/origincompilation.pdf#page=76) is worth a look if you’ve forgotten just how much you could do from that little panel.

I wanted to be able to stop in the middle of a fight, find one agent behind a wall and get the others back in sight.

- Press **Space** to freeze the action with the street still visible. **P** brings up the pause panel.
- Roll the **mouse wheel** over the spot you’re looking at. The map goes from 0.5× to 2× in seven steps. The portraits and scanner stay the same size.
- Drag a box around agents on foot. **Ctrl-drag** adds to the selection. **F** brings the camera back to them and **Home** resets the zoom. Resume to give orders.
- Turn on **Reveal Agents** to see a dithered opening in the scenery where an agent would otherwise disappear.

## Back in the city

<figure>
  <img src="{{ '/assets/media/stage6/day-to-night.gif' | relative_url }}" alt="The windows below the Far East walkway light up as the same view shifts from noon through dusk to midnight." width="640" height="400" loading="lazy" style="height:auto">
  <figcaption>Far East · OpenSynd 0.9.4. Three time previews on one paused frame. Watch the windows below the walkway.</figcaption>
</figure>

This is the bit I used to imagine when I read about the lighting in *Syndicate Wars* in *Secret Service*. I wanted to see the streets I already knew from the first game after dark.

- **Time and weather.** The campaign clock drives daylight. The season and region influence the weather across the 50 territories of the base game. You can get rain, snow or fog.
- **Light.** Walls, roofs and stairs shape the shadows. Windows and signs glow. A burning tree becomes a light source of its own.
- **Gunfire.** With **Flying Bullets** enabled, bullets and laser bolts take time to reach their target. A wall or another person can get in the way. The small ring around the cursor shows when the squad leader can fire again.
- **People.** A pedestrian can quietly turn away from a gun. A nearby impact can send them running even when the shooter is further down the street. Police can investigate a body.

Try it on a running mission with **Weather** enabled. Tap **T** until midnight, then **W** until it rains. These are visual previews. The next mission goes back to campaign time and regional weather.

## I only wanted a lift

The [DOS manual](https://www.mocagh.org/origin/origincompilation.pdf#page=77) covers boarding cars and trains. The question I kept coming back to was what should happen to a civilian’s journey when my agent gets into the car.

<figure>
  <img src="{{ '/assets/images/stage7/four-seats.gif' | relative_url }}" alt="Four numbered agents board a car in the rain. Number three takes the top left seat." width="480" height="320" loading="lazy" style="height:auto">
  <figcaption>Central Europe · OpenSynd 0.9.5. Midnight, rain preview and 1.5× zoom. Number 3 is driving.</figcaption>
</figure>

- **Look inside.** Get close with a clear view. The top left square in the four-seat display is the driver. Eyes upgrades let you check from further away.
- **Ride along.** Left-click to board. If a civilian is driving, they can carry on with their route. Ordinary traffic brakes for pedestrians, traffic lights and other vehicles.
- **Take the wheel.** Holster the leader’s weapon, then right-click an occupied car to attempt a takeover. The driver may fight back. Some mission targets and scripted journeys are protected. With a firearm drawn, that same click opens fire.

## Coming back tomorrow

The [original game](https://www.mocagh.org/origin/origincompilation.pdf#page=82) let you save a campaign from the main menu. OpenSynd also rotates three automatic checkpoints. **Continue Game** can put you back at squad preparation before a mission or on the world map after debriefing. It won’t put you halfway through a firefight.

If you want to see how a fight unfolded, 0.9.6 also lets you [record and replay a mission]({{ '/devlog/a-second-look/' | relative_url }}). I can follow one agent during play and watch another on the replay.

[Download OpenSynd on itch.io]({{ site.game_itch }}) · [Set up your original game data]({{ '/getting-started/' | relative_url }}) · [Full controls for 0.9.6](https://github.com/DrUiD-of-HaCra/OpenSynd/blob/v0.9.6/README.md#controls)

Which mission do you remember well enough to spot a difference straight away? [Tell me on itch.io]({{ site.game_itch }}). I’d like to know where to take the camera next.
