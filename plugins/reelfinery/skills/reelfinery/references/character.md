# Scene 13 — Recurring character (LIVE — competitor's strongest differentiator)

## Trigger
"same face in every shot", "keep the character consistent", "a series with the same host", "save this character".

## Live tool — character_consistency
Seedance reference-to-video. Params: `prompt`, `character` (saved name from the character library — recommended) OR `referenceImages[]` (public HTTPS URLs), `aspect`, `duration`.

- Cost: **60 credits per second (min 180cr, cap 8s)** — upstream ≤$0.36/s, ~67% margin. A default 5s shot ≈ 300cr ($3.00).
- How it works: pass the SAME reference image(s) each time → the model keeps the face/outfit consistent across shots. This is the technical core of CreativeClaw's "Character" feature.

## Do this
1. Ask for the character's reference photo(s). If the user has local images, call `upload_asset` on each to get public URLs before generating.
2. For a series: reuse the SAME `referenceImages[]` in every shot's call.
3. State cost per shot, generate each shot, then assemble via the film flow.

## Honest boundary
Consistency is strong but not pixel-perfect — different poses/lighting can drift. If the user needs an exact character sheet saved per account, use the persistent character library: `save_character` stores named characters, then pass `character:"Mia"` — the stored stills and appearance notes are re-applied automatically.
---

**Official reference**: character consistency guide — https://reelfinery.com/docs/
