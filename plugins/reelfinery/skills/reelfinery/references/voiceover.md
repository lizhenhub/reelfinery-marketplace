# Scene 8 — Voiceover (LIVE inside the pipeline)

## Trigger
"voiceover", "narration", "read this script", "multi-voice dialogue", "add a voice to my video".

## What works now
Voiceover is produced **as part of `create_video_job`** (stage ③): the engine narrates each scene's `text` line via ElevenLabs v4, with Omnivoice fallback. You cannot yet call a standalone voiceover-only tool.

## Do this
1. Ask for the script (or write it yourself for free if they give a topic).
2. For multi-voice or a specific voice: use `clone_voice` (consent gate) to make a saved voice from the speaker's sample, then reference it. Default pipeline uses one configured ElevenLabs v4 voice.
3. Quote `revoice_language` = 20 credits per language if re-voicing.
4. Produce via `create_video_job` with the script filled in, and deliver the MP4 (audio is muxed in).

## Voice quality
The configured engine is ElevenLabs v4 (commercial-use licensed). Never substitute a free/unlicensed demo voice for a paid job — the config forbids it.
---

**Official reference**: voice catalog — 251 named voices &amp; per-1k-char prices — https://reelfinery.com/voices/
