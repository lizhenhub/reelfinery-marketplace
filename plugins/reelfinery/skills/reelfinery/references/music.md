# Scene 10 — Music (LIVE, cost-gated)

## Trigger
"background music", "a jingle", "a song with these lyrics", "a music bed for the ad".

## Live tool — generate_music
ElevenLabs Music v2.5, commercial license. Params: `prompt`, `durationSec` (10–120), `instrumental`, `costConfirmed`.

🔴 **Cost gate: the elevenlabs tier bills 230 credits per STARTED minute (upstream $0.75/min) — a 30s request still bills 1 minute.** The MCP tool REJECTS elevenlabs calls without `costConfirmed:true`. You MUST state the per-minute cost and get an explicit yes before passing `costConfirmed:true`. Never silently set it. Cheap routes: `engine:"bgm"` 15cr flat (no gate) or `"lyria-pro"` 25cr flat.

## Do this
1. Write the music brief yourself (free): style, mood, tempo, duration, instrumental vs lyrics.
2. Tell the user the cost first — e.g. "bgm is 15 credits flat; elevenlabs long-form bills 230 credits per started minute. Which one?" Default engine is bgm.
3. Only on explicit yes → call `generate_music(..., costConfirmed:true)`.
4. Deliver the MP3 path.

## Note
Current pipeline does NOT auto-mix music into `create_video_job` output. If they want music + video combined, generate both and say the music file is separate (mixing is a follow-up wiring item). Be honest about this.


## Engine matrix (D-batch 2026-11-27)
| engine | USD | notes |
|---|---|---|
| bgm | 0.15 | Mureka v7.6 BGM — DEFAULT engine, 15cr flat, NO cost gate |
| lyria-pro | 0.25 | Google Lyria 3 Pro — cheapest full song |
| elevenlabs | 3.00 | Music v2.5 long-form — 🔴 cost gate |
generate_song engines: lyria-pro $0.25 (cheapest song) / minimax $0.45 / lyria $0.30 / mureka $0.70 (requires lyrics).
---

**Official reference**: music tiers &amp; exact credit costs — https://reelfinery.com/pricing/
