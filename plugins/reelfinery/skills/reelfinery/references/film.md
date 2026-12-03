# Scene 5 — Multi-shot film (LIVE, approval-gated)

## Trigger
"ad", "explainer", "short story", "music video", "launch film", "a film with several shots".

## Steps — three approval gates
1. **Write script (free)** — 4–6 scenes, hook first. Show it. **STOP. Wait for approval.**
2. **Show the shot list + visual descriptions (free)** — tell them which shots will be real video (65cr) vs still-cam (50cr film). **STOP. Wait for approval.**
3. **Per-shot generation** — for each shot, state its credit cost, then produce. On long films, **pause after each shot** if the user asked to approve every shot. Do not batch all shots silently.
4. **Final assembly** — subtitles burned, MP4 delivered. Report total credits used.

## Cost control
- Offer the cheap path first: all still-cam = `finish_720p` 50 credits total.
- Real video costs 65/shot — always ask before upgrading a shot to motion.
- If the user says "just make it", one approval covering the full stated estimate is enough; still quote the total first.

## Never
Never start step 3 without an explicit yes. Never exceed the quoted estimate without asking.

## One-shot finished campaign (NEW 2026-12-01) — create_campaign_video
For "just make me the whole ad" requests, use `create_campaign_video` instead of the per-shot flow above:
1. Quote first: `estimate_generation` with action="create_campaign_video", args={engine, shots, durationPerShot} (min 4s/shot).
2. Write `script.scenes[]` yourself (2-8 shots, free), then call `create_campaign_video` once. It renders REAL video clips (Seedance 2.5 / Kling 4.0 / economy flash), keeps one character consistent via `character`, adds voiceover + burned captions, and assembles the MP4. Failed shots are never charged.
3. Optional: `save_brand` + pass `brand` so every shot carries the same visual style; pass `anchorImage` (public URL) to fix the hero look.
4. Poll with `get_campaign` (jobId). Takes 3-10 min — tell the user before starting.
Engines: seedance-2.5 (108cr/s, best consistency) | kling (47cr/s, 4K) | economy (42cr/s, Seedance Flash) | kling-flash (29cr/s, cheapest). Real quote for 4 shots x 4s: flagship $17.74 / kling $7.98 / economy $7.18 / flash $5.10 (flags +40cr +6cr anchor). Always use estimate_generation — never quote from memory.
---

**Official reference**: film engines compared with real prices — https://reelfinery.com/models/
