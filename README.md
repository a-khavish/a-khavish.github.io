<p align="center">
  <img src="docs/mark.png" width="96" alt="Khavish Auckaloo">
</p>

<h1 align="center">Khavish Auckaloo</h1>

<p align="center">
  <strong>My portfolio.</strong><br>
  One HTML file, no build step, nothing to install.
</p>

<p align="center">
  <a href="https://a-khavish.github.io"><img alt="Live at a-khavish.github.io" src="https://img.shields.io/badge/live-a--khavish.github.io-5FD4E4?style=flat-square"></a>
  <img alt="Build: none" src="https://img.shields.io/badge/build-none-333?style=flat-square">
  <img alt="Dependencies: none" src="https://img.shields.io/badge/dependencies-none-2ea44f?style=flat-square">
  <img alt="Checked from 280px to 2560px" src="https://img.shields.io/badge/checked-280px%20to%202560px-333?style=flat-square">
</p>

<p align="center">
  <img src="docs/preview.png" width="100%" alt="The hero: 'I build software and keep it running' in a white-to-violet gradient over falling code">
</p>

---

## The projects list

Pulls from the GitHub API on load and shows any public repo tagged `portfolio`, newest
push first. So adding a project is a topic on GitHub, not an edit in here.

The entries in the markup are the fallback. They show up with JS off, or if the API is
down, or once you've hit the rate limit. Search engines index those rather than the
fetched ones, so keep them roughly right.

## Working on it

Open `index.html` in a browser. There's nothing to install.

Colours, type scale and spacing are custom properties in the `:root` block at the top of
the stylesheet. Change one, it updates everywhere.

Push to `main` and it's live.

## Notes

Laid out for anything from a 280px phone up to a 2560px monitor. Header height is
measured at runtime rather than hardcoded, because a wrapped brand was pushing the tab
bar underneath it at 320px.

The background is canvas code rain, matching the profile banner. Glyphs are fixed per
cell and only scrolled, and the whole thing advances on a 78ms clock rather than once
per frame, so a redraw is a few hundred `fillText` calls batched by colour. Column count
scales with the viewport, columns near the cursor brighten, it pauses when the tab is
hidden, and it turns itself off under `prefers-reduced-motion`.
