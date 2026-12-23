---
title: "Keeping the squad in view"
seo_title: "Camera zoom, pause and squad controls in OpenSynd"
date: 2026-12-13 00:01:00 +0100
permalink: /devlog/camera-and-squad-controls/
category_label: Stage 4 · Released
description: "A closer look at camera zoom, pause and squad selection in OpenSynd 0.9.2."
image: /assets/images/stage4/mission-1x.png
image_alt: "Four agents on a walkway in Far East, with the squad panel and minimap on the left."
image_caption: "Far East at 1×. Captured from the stage 4 Windows build using the original GOG game data."
---

I started working on OpenSynd in September. These posts are my way of opening up that work a stage at a time. For this one, I went back to Far East to show what changed about keeping track of four agents on an isometric street.

[Download OpenSynd 0.9.2 for Windows](https://github.com/DrUiD-of-HaCra/OpenSynd/releases/download/v0.9.2/OpenSynd-0.9.2-Windows-x64.zip) · [Setup guide]({{ '/getting-started/' | relative_url }}) · [Release notes](https://github.com/DrUiD-of-HaCra/OpenSynd/releases/tag/v0.9.2)

Watch the left side of the screen as the camera moves in. The agents get bigger, but their portraits and the minimap stay the same size. At half zoom the streets around the squad come into view. Both shots come from the same paused moment.

<video controls playsinline preload="none" width="640" style="max-width:100%;height:auto" poster="{{ '/assets/images/stage4/mission-1x.png' | relative_url }}">
  <source src="{{ '/assets/media/stage4/camera.mp4' | relative_url }}" type="video/mp4">
  <a href="{{ '/assets/media/stage4/camera.mp4' | relative_url }}">Watch the camera demonstration (MP4)</a>
</video>

- Roll the wheel over the street to move between 0.5× and 2× around the pointer. Home brings the map back to 1×.
- Press F to bring the selected agents back into view.
- Press Space to pause with the street visible. You can move the camera and drag a box around agents while time stands still. Press Space again to resume, then give the move order. P opens the familiar pause panel.
- Drag with the left mouse button to select agents. Hold Ctrl while dragging to add another group.
- Click the minimap to give a destination within a tile. The squad spreads around that point and keeps its spacing across open ground. Agents can adjust their position even within the same tile. At stairs and narrow passages the agents follow the available route.

In the next clip, the yellow box encloses all four agents. Their portraits light up together when I release the mouse. I resume the mission and send them across the walkway with one click.

<video controls playsinline preload="none" width="640" style="max-width:100%;height:auto" poster="{{ '/assets/images/stage4/selection-box.png' | relative_url }}">
  <source src="{{ '/assets/media/stage4/squad.mp4' | relative_url }}" type="video/mp4">
  <a href="{{ '/assets/media/stage4/squad.mp4' | relative_url }}">Watch the squad selection and movement demonstration (MP4)</a>
</video>

*Captured in OpenSynd 0.9.2, stage 4, commit `c233eb3b16b2`. OpenSynd is developed by DrUiD / HaCra.*

## Controls in the Windows release

### Mission camera and time

| Input | Action |
| --- | --- |
| Mouse wheel over the map | Zoom around the pointer in seven steps from 0.5× to 2×. The squad panel and minimap keep their size. |
| Home / F | Reset zoom to 1× / center the camera on the selected agents. Both work during a pause. |
| Arrow keys / pointer at the screen edge | Pan the map. Edge scrolling also works while paused. |
| Space / P | Pause or resume. Space keeps the street visible. P displays the pause panel. After mission success or failure, Space continues to the results. |
| Esc during a running, unpaused mission | Abort the mission and leave the map. |

### Squad and orders

| Input | Action |
| --- | --- |
| Left-drag / Ctrl + left-drag | Select agents on foot inside the box / add them to the selection. Works while paused. Resume play to issue orders. |
| 1–4 / Ctrl + 1–4 | Select that agent / toggle their place in the selection. Clicking a portrait supports the same modifier. |
| 0 or the group button | Switch between all available agents and the leader alone. |
| Left-click on the map | Move to the point, follow a person, pick up a weapon or use a vehicle, depending on the target. Hold Ctrl to queue a move, pickup or vehicle order. |
| Left-click on the minimap | Move to the clicked position within a tile. The squad forms around the destination. Agents can also reposition within their current tile. On open ground they keep separate paths through a tile. At doors and stairs they follow the available route. |
| Hold / release the right mouse button on the map | Fire with the selected agents / cease fire. |
| Left-click an inventory slot or press F5–F8 | Select or holster equipment. F5–F8 access slots 1–4. Click the icons for slots 5–8. Ctrl also applies a selected medikit or shield to equipped squadmates. |
| Right-click an inventory slot | Drop the leader’s item. Hold Ctrl to queue the action. |
| Click or drag an IPA bar | Adjust the agent’s stimulant level. Dragging a selected agent’s bar applies the level to the selection. |
| Ctrl + D | Order all selected agents to self-destruct. |

### Menus and audio

| Input | Action |
| --- | --- |
| F1 / F2 / F3 / F4 / F5 in the main menu | New Game / Continue Game / Load and Save / Settings / Quit. Continue requires a valid checkpoint. |
| Esc / highlighted menu letter | Return to the parent screen / activate the labelled option. Esc from squad preparation returns to the world map. |
| Left / Right in a briefing or on the world map | Read the previous or next briefing page / select the previous or next available region. |
| Up / Down on the world map | Raise or lower tax in a controlled region by one point. Ctrl + Up/Down or Page Up/Page Down changes it by ten points. |
| Up / Down in research | Increase or decrease funding when those controls are available. |
| Enter / Esc in the name and logo panels | Accept the edit / return without applying it. In text fields use Left, Right, Home, End, Backspace and Delete to edit. |
| Any key during a skippable sequence | Skip the current sequence or advance past a wait-for-key screen. |
| F9 / F10 | Toggle music / sound effects when the screen accepts audio shortcuts. |
| Numeric keypad + / − | Raise or lower sound volume. Hold Shift to change music volume. |
