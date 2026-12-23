---
title: "Who’s driving?"
seo_title: "Cars, traffic and pedestrian AI in OpenSynd"
seo_description: "See how OpenSynd handles drivers, passengers and pedestrians in Syndicate. Watch four agents board a car in the rain and a crowd react to a shot."
permalink: /devlog/whos-driving/
date: 2026-12-16 12:00:00 +0100
updated: 2026-12-20
category_label: Stage 7 · Released
description: "Four agents, one car and a short drive through Central Europe in OpenSynd 0.9.5."
image: /assets/images/stage7/driver.png
image_alt: "The four agents ride together in the rain. Agent 3 occupies the top left square."
image_caption: "Central Europe at midnight, captured from OpenSynd 0.9.5 using Syndicate Plus data from GOG."
---

I selected all four agents, clicked the car and watched number three get behind the wheel. The number in the top left square tells me whose orders will move the car.

<figure>
  <img src="{{ '/assets/images/stage7/four-seats.gif' | relative_url }}" alt="Four agents board a car and drive down a rain-soaked street in Central Europe." width="480" height="320" loading="lazy" style="height:auto">
  <figcaption>Central Europe at midnight · 1.5× zoom · Rain preview, real-time playback.</figcaption>
</figure>

[Download OpenSynd 0.9.5 for Windows](https://github.com/DrUiD-of-HaCra/OpenSynd/releases/download/v0.9.5/OpenSynd-0.9.5-Windows-x64.zip) · [Release notes](https://github.com/DrUiD-of-HaCra/OpenSynd/releases/tag/v0.9.5) · [Keyboard and mouse controls](https://github.com/DrUiD-of-HaCra/OpenSynd/blob/v0.9.5/README.md#controls)

**Known issue P126.** In 0.9.5 a calm gangster picks up a weapon but leaves it holstered. One automated test expects the gangster to equip it immediately. In [Stage 8]({{ '/devlog/a-second-look/' | relative_url }}) I kept the behaviour and corrected the test.

I started working on OpenSynd in September. This part of the reveal brings together some changes to the way people get around the city. I went back to the same stretch of road with the previous build to see how much I could tell about a parked car before sending anyone over.

[Stage 6, 0.9.4]({{ '/assets/images/stage7/central-europe-stage6.png' | relative_url }}) · [Stage 7, 0.9.5]({{ '/assets/images/stage7/central-europe-stage7.png' | relative_url }})

## A passenger can stay a passenger

One of the best tests for this was a civilian in the Iraq mission. His car already has a route. If I send an agent to join him, I want to be able to ride along and see where he goes. Getting out should leave him free to carry on.

- **Look first.** A clear view and a short distance let you see inside. Eyes upgrades extend that range. The driver occupies the top left square. Your agents have numbers. White marks a civilian, grey a gangster, blue a police officer and red an enemy agent.
- **Left-click** to get in or out. With the driver selected, click on the street or minimap to drive. If you miss the road, the driver looks for a reachable point on a nearby lane.
- **Holster first** if you want to take over an occupied car. Then right-click it. Some mission targets and scripted journeys are protected. The displaced driver can flee or fight back.

<video controls playsinline preload="none" width="640" style="max-width:100%;height:auto" poster="{{ '/assets/images/stage7/driver.png' | relative_url }}">
  <source src="{{ '/assets/media/stage7/four-seats.mp4' | relative_url }}" type="video/mp4">
</video>

## Two sides of the crossing

In Yukon, follow the pedestrian on the upper pavement, just to the left of the squad. They’re walking towards the agents. A moment later they turn and run back the way they came. Now watch the people on the other side of the road. They don’t all turn at once.

<figure>
  <img src="{{ '/assets/images/stage7/crowd-reaction.gif' | relative_url }}" alt="A pedestrian approaching the squad turns back as a shot crosses the intersection in Yukon." width="480" height="360" loading="lazy" style="height:auto">
  <figcaption>Yukon at noon · 1× zoom · Watch the upper pavement as the shot lands.</figcaption>
</figure>

- A pedestrian can change direction when an agent points a weapon their way. A nearby impact can send people running even when the shooter is much farther away.
- Civilians remember a body they have already seen. A gangster may stop to look. A police officer can check several nearby spots.
- Enemy agents can pursue an attacker or look for equipment after a fight. A fresh threat interrupts the search.

## Under the blue sign

In Iraq I moved the camera away from the squad and left it on a stretch of road under a blue sign. The car goes out of view. For a moment there’s just a pedestrian and a row of lit windows. Then the headlights come back into the picture from the right.

<figure>
  <img src="{{ '/assets/images/stage7/night-traffic.gif' | relative_url }}" alt="A car passes lit shop windows and returns with its headlights facing the camera as a sign flashes above the pavement." width="440" height="320" loading="lazy" style="height:auto">
  <figcaption>Iraq at midnight · 1× zoom · Clear weather, real-time playback.</figcaption>
</figure>

- Cars and trains cast light ahead after dark. The beam moves with the vehicle.
- Drivers slow down for bends, wait behind other cars and watch for pedestrians and traffic signals. Some drivers on scripted journeys involving mission targets can break those rules.

These are my choices for OpenSynd. I haven’t verified these behaviours against the DOS original.

## How I set up the first shot

In Central Europe I pressed **F** to centre the squad and **0** to select everyone. With weather enabled, I tapped **T** three times and **W** twice from the normal campaign view. I let the rain settle, then clicked the car.

![The squad moves away after getting out of the car.]({{ '/assets/images/stage7/exit.png' | relative_url }})

OpenSynd is developed by DrUiD / HaCra.
