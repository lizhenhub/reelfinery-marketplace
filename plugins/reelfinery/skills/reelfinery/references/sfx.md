# Scene 11 — Sound effects (LIVE)

## Trigger
"sfx", "foley", "whoosh", "ambience", "UI sounds", "add impact sound".

## Live tool — generate_sfx
ElevenLabs SFX v3, commercial license. Params: `prompt`, `durationSec` (0.5–30), `loop`.

- Cost: **1 credit per second** (cap 30s, min 1cr) — upstream $0.002/s, ~90% margin.
- Real-tested 2026-11-27: ~6s, 33KB MP3.

## Do this
1. Write an SFX cue list yourself (free): timestamp | cue | description.
2. State cost (×N effects), call `generate_sfx` per cue, deliver MP3 paths.

## Note
SFX files are separate MP3s today — auto-muxing into a video at timestamps is a follow-up. If the user wants them in a video, say they'll receive the audio file and offer to wire muxing next.
---

**Official reference**: sound-effect pricing — https://reelfinery.com/pricing/
