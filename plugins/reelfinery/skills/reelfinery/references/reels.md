# Scene 15 — Long video → Reels (LIVE, local)

## Trigger
"cut highlights from this interview", "turn my webinar into Reels", "vertical clips".

## Live tool — long_to_reels
Local ffmpeg: silence detection finds standalone segments → crop to 9:16 → output N clips.

- Params: `input` (server-local absolute path), `count` (1–10, default 3), `clipSec` (default 30).
- Cost: **10 credits ($0.10)** per call — zero API cost.

## Do this
1. `input` accepts a server path or public URL. If the user has a local file, call `upload_asset` first and use the returned URL.
2. Confirm count + clip length, state cost, call `long_to_reels`, deliver the clip paths.

## Honest boundary
Highlights are found by silence detection (heuristic), not semantic understanding. Captions are NOT auto-burned today — offer `edit_video` with an SRT as a follow-up if needed.
---

**Official reference**: short-video use cases — https://reelfinery.com/use-cases/
