# HaCra — website and devlog

The public website of **DrUiD / HaCra**, built with Jekyll and hosted on
GitHub Pages at <https://druid-of-hacra.github.io>.

- HaCra is the home for the author's projects and their development notes.
- OpenSynd is the first project presented on the site.
- Add other projects with their own pages and clearly identified devlog entries.

## Content

- `index.html`: home page.
- `opensynd.html`: project overview and release status.
- `devlog.html`: development journal index.
- `_posts/`: blog entries written in Markdown.
- `about.md`: the author's motivation and approach.
- `getting-started.md`: requirements and setup instructions.
- `assets/images/`: real screenshots of identified OpenSynd builds.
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
