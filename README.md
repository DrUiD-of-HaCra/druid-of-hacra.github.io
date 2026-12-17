# HaCra — website and devlog

The public website of **DrUiD / HaCra**, built with Jekyll and hosted on
GitHub Pages at <https://druid-of-hacra.github.io>.

- HaCra is the home for the author's projects and their development notes.
- OpenSynd was the first project on the site.
- Add other projects with their own pages and clearly identified devlog entries.

## Content

- `index.html`: home page.
- `roller-amiga.html` covers the public track 5 demo of Fatal Racing and local performance tests.
- `opensynd.html`: project overview and release status.
- `devlog.html`: development journal index.
- `_posts/`: blog entries written in Markdown.
- `about.md`: the author's motivation and approach.
- `getting-started.md`: requirements and setup instructions.
- `assets/images/`: screenshots and illustrations with project-specific provenance.
- `_layouts/` and `assets/site.css`: shared page structure and visual design.

## Add a post

Create `_posts/YYYY-MM-DD-short-title.md` with front matter:

```yaml
---
title: "Post title"
date: 2026-12-12 10:00:00 +0100
category_label: Development
description: "A short summary for the archive and feed."
image: /assets/images/example.png
image_alt: "Describe what is visible."
image_caption: "Identify the stage or version shown."
---
```

- Use bullet points for change lists.
- Keep screenshots tied to the version they actually show.
- Distinguish published features from local previews.
- Update the project and setup pages when a source stage or binary is released.

## Local preview

With Ruby and Bundler installed:

```sh
bundle install
bundle exec jekyll serve
```

GitHub Pages builds from `main`, at the repository root. Publishing a commit
updates the live site. `_site/` and local dependencies are not committed.

## Screenshot provenance

- Images named `stage3-*` were captured during OpenSynd V0.9.1 development.
- Source commit: `178c90177a953e28e67adbfa81750b2f0b900954137a8a5ac8ca17ea8a1d6217`.
- Captured on 2026-12-12 at 1280×800, integer 2× scaling, SDL software renderer.
- Original base-game data came from a locally owned GOG Syndicate Plus installation.
- Screenshots are unedited client captures. Source game data is not included.
- The game code shown is included in the published 0.9.1 release. Subsequent changes were README, licensing and Windows packaging only.
- Release: https://github.com/DrUiD-of-HaCra/OpenSynd/releases/tag/v0.9.1

Syndicate and its original assets belong to their respective rights holders.
OpenSynd is an independent fan project based on FreeSynd.

### ROLLER for Amiga

The first three images under assets/images/roller/ were captured in WinUAE on
15 December 2026. They show the RC1 68060 build at 320 × 200 with RTG.
The conversion from BMP to PNG preserves every pixel. The frame counter
in these automated runs is unsuitable for hardware comparisons.

* grid.png shows Full introsmoke frame setup15 with sixteen cars.
* start.png shows Full smoke frame 46 on track 5 with five cars.
* profile.png shows Demo smoke frame 29 with the timing display enabled.

Track5Cars SHA-256 for each capture group

* Full (JIT on) — 4dc4fdd5b2afe130d3d9fb91a1eec15653fa33ce8076b1ea1d5146b7c9c87449
* Demo (JIT off) — 35b68c408a8e3eaa774fb2450e4a9a8433ef46e53a9a7c579874fb6f282b7e34

The Full build used a local retail installation. Demo used the US Whiplash
playable demo. Fatal Racing and Whiplash belong to their respective owners.

The 17 December 2026 graphics comparison uses RC1-stereo Full on track 5
in WinUAE with SDL12RTG.library 1.7. The full, double and sprint PNGs
show the same scripted samples 036 and 143 with 16 cars. Full sample 190
shows the profiler. The capture build saves the 320 × 200 SDL surface
as BMP. The timing runs used the regular executable without BMP writes.

### ROLLER depth tests

The six z-*.png screenshots in assets/images/roller come from introcheck
in the local Full build with the switchable renderer on WinUAE. Each
320 by 200 capture uses its original pixel indices and the SDL display
palette. The HUD is drawn after capture. Track5Cars SHA-256 is
b08c6e396712c25bca731b2cfc99f30aad0341ac0ab60facfa1b061fbf84c062.
The data in assets/roller-z-buffer.csv groups the 20 Full runs from the
separate experimental builds and six runs of the public Demo executable.
