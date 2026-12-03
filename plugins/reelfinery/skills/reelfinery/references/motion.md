# Scene 7 — Motion graphics (LIVE — text animation)

## Trigger
"kinetic type", "title card", "animated explainer", "chart video", "launch title".

## Live tool — motion_graphics
Local ffmpeg text animation: title + subtitle, fade-in + rise motion on colored background → MP4.

- Params: `title`, `subtitle`, `durationSec` (default 5), `ratio` (9:16/16:9), `bgColor`.
- Cost: **5 credits ($0.05)** — zero API cost, pure local compute.

## Do this
1. Write tight copy yourself (free): title ≤ 40 chars, subtitle ≤ 60 chars.
2. Call `motion_graphics`, deliver MP4 path.

## Honest boundary
`motion_graphics` is a **text animation card** (fast, local) — call it an "animated title card", not pixel-exact HTML. If the user needs precise typography, charts or data-card layouts, use **`render_html`** instead (HTML/CSS rendered frame-by-frame via local browser, see `global.md` scene 26). It requires a local Chromium/Edge.
---

**Official reference**: motion models &amp; pricing — https://reelfinery.com/models/
