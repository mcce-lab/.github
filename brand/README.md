# The MCCE icon family

Every project in the organization has an icon from one family. Every member keeps the same frame and changes only its hub and, if it needs one, a corner mark. Seen side by side, they read as one family; at a glance, each one is its own.

## What every member keeps (the frame)

- A 512 × 512 view box with a cream tile (`#fff7e8`): 480 wide, corner radius 70, with an ink outline (`#1a1815`) 18 units wide.
- The four-node cross. The spokes are 16 units wide. The nodes are 70 units square, with corner radius 14 and a 12-unit outline: red `#e63946` at the top, yellow `#ffdc58` on the right, mint `#01ffcc` at the bottom, purple `#c4a1ff` on the left.
- Ink outlines on every shape. No gradients, no shadows, no text.

## What each member changes

| Member | Hub (what it is about) | Corner mark (what kind of project) | Source |
|---|---|---|---|
| Organization | a plain orange square (`#ff9f1c`) | none | `org-icon.svg` here |
| mcce | an orange browser window: the website | a purple globe: the web | `public/favicon.svg` |
| agentic-thesis-kit | an orange page with a folded corner: the thesis | a yellow spark: the agents | `assets/brand/thesis-icon.svg` |
| deck-kit | an orange 16:9 slide: the deck | a mint play triangle: presenting | `docs/brand/deck-kit-icon.svg` |

## Adding a member

1. Start from `org-icon.svg` and keep everything except the orange square.
2. Draw the hub inside roughly `178 178` to `334 334`, so the four spokes still meet it.
3. If the project needs a corner mark, keep it inside `364 56` to `456 148`, top right, and fill it with one palette colour.
4. Check it at 16 and 32 pixels next to the other members. The hub's outline is what tells them apart at that size, so pick a shape whose outline differs from the others.
5. Add a row to the table above and to the brand README in each repository.
6. Open the new repository's README with the header below.
7. Add a card to the organization profile: copy one of `profile/assets/project-*.svg` and change the
   nested icon, the accent colour (the corner mark's), the tag, the name, and the two lines of text.
   Keep each line short enough to fit, since SVG text does not wrap.

## README header

Every repository opens its README the same way, centred, in this order:

1. The repository's icon, 144 px.
2. The repository name exactly as GitHub shows it, as the only `h1`.
3. One sentence on what it is.
4. One row of three to six links, separated by `·`. The main action comes first, in bold: open
   the site, use the template, install.
5. `<sub>Part of <a href="https://github.com/mcce-lab">MCCE Lab</a></sub>`.

No badges. A picture, when the repository has one, comes right after the header and carries no
title or name of its own, since the header already says it.

```html
<p align="center">
  <img src="path/to/icon.svg" alt="What the icon shows" width="144" height="144">
</p>

<h1 align="center">repo-name</h1>

<p align="center">
  One sentence on what it is.
</p>

<p align="center">
  <a href="..."><b>Main action</b></a> ·
  <a href="...">Second link</a> ·
  <a href="...">Third link</a>
</p>

<p align="center"><sub>Part of <a href="https://github.com/mcce-lab">MCCE Lab</a></sub></p>
```

## Files

- `org-icon.svg`: the organization's icon.
- `org-avatar.png`: 512 px, for the organization's avatar. It drops the tile and its outline: the mark sits on a full cream square, and GitHub rounds the corners.
- `social-preview.png`: 1280 × 640, a card for sharing the organization.
