# Scene 9 — Clone a voice (LIVE, consent-gated)

## Trigger
"clone my voice", "use this 1-minute recording", "my voice reading the script".

## 🔴 Consent gate — NON-NEGOTIABLE (enforced in code)
The MCP tool REJECTS calls without `consentConfirmed:true`. Before passing it:
- Only clone the user's OWN voice, or a speaker who explicitly agreed. Ask plainly: "Is this your voice or do you have permission?"
- Never clone a public figure. If no consent → refuse the clone, offer stock voice via `voiceover.md`.
- Passing `consentConfirmed:true` when consent does not exist is a policy violation.

## Live tool — clone_voice
- `audio`: public HTTPS URL of a clean ≥1min voice sample (WaveSpeed fetches it). If the user has a local recording, call `upload_asset` first.
- `text`: what to say. `referenceText`: what the sample says (improves quality).
- `tier`: `cheap` = $0.15 (15 cr, Omnivoice) / `pro` = $5.00 (500 cr, MiniMax HD, needs `customVoiceId`, upstream $1.6, ~68% margin).

## Do this
1. Consent check → 2. state cost → 3. call `clone_voice` → 4. deliver MP3 path.
---

**Official reference**: voice catalog &amp; live pricing — https://reelfinery.com/voices/
