# Finishing & effects — background removal, upscale, frame rate

These are P0 finishing tools that match CreativeClaw's headline features. All are real WaveSpeed models, verified by live API smoke tests on 2026-11-27. Inputs must be **public HTTPS URLs** — use `upload_asset` first if the user has a local file.

## Remove background
- `remove_background({ image })` — $0.06 (6cr). Bria remove-background-3.0. Returns a transparent PNG. Use for product cutouts, portraits, comps, overlays.
- `remove_video_background({ video, resolution: "480p"|"720p"|"1080p", pro })` — **6/12/30 cr per output second** by resolution (default 720p), min 3s, cap 120s. Returns a transparent-background video.

Say the cost first, then call. If the user wants the cutout composited onto a new background, chain `edit_video` (overlay) after.

## Upscale & frame rate
- `upscale_image({ image, target: '2k'|'4k'|'8k', output })` — $0.05 (5cr).
- `upscale_video({ video, target: '1080p'|'2k'|'4k' })` — **3 credits per output second** (cap 300s). This is the "4K finish" for a 720p draft.
- `interpolate_frames({ video, fps: 30|48|50|60|120, slowmo: 1|2|4|8, model, resolution })` — $0.60 (60cr). Topaz frame interpolation. `fps:120` and `slowmo:2+` are the headline 120fps / slow-motion feature. Upstream cost scales with resolution/frames; 60cr has margin built in.

## Workflow
1. If the user's asset is local → `upload_asset` → get public URL.
2. State the credit cost.
4. Call the tool, report the returned file + the `💳 Charged` line.

## Honest boundary
- These are single effects, not a node-based editor. Chaining is done by calling multiple tools in sequence.
- Upscale/interpolation do not create detail that was never captured; they reconstruct and sharpen. Do not promise "real 8K detail from 720p".
---

**Official reference**: exact per-unit pricing — https://reelfinery.com/pricing/
