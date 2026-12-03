# Scene 6 — UGC ad (LIVE via film flow)

## Trigger
"UGC ad", "creator-style vertical ad", "testimonial", "unboxing", "problem-solution ad", "hook test for TikTok".

## Do this
1. Ask: product, the single promise, target viewer, and whether a real presenter face is needed.
2. Write a UGC script in first person: hook (0–3s) → problem → demo → payoff → CTA. 4–6 scenes, ≤18 words each, 9:16.
3. Use the `film.md` approval gates. Quote cost before generating.
4. Call `create_video_job` with your script and `tone` set to conversational.

## Adding a presenter
If the user wants an on-screen talking presenter, use `create_avatar` (consent gate required) with a photo + voice track, then offer the film flow. Default UGC ads are presenter-free (product shots, text, voiceover) unless they ask otherwise.
---

**Official reference**: UGC ad use cases — https://reelfinery.com/use-cases/
