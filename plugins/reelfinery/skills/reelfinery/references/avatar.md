# Scene 12 — Talking avatar (LIVE, consent-gated)

## Trigger
"talking avatar", "presenter from a photo", "a person on screen saying this".

## 🔴 Consent gate — NON-NEGOTIABLE (enforced in code)
The MCP tool REJECTS calls without `consentConfirmed:true`. Only avatars of the user or someone with explicit permission. Refuse public figures. Passing consent=true without real consent is a policy violation.

## Live tool — create_avatar
Seedance 2.5 talking-avatar. Params: `image` (portrait public HTTPS URL), `audio` (voice public HTTPS URL), `prompt` (optional expression guidance), `consentConfirmed`.

- Cost: **130 credits ($1.30)** — upstream $0.44.
- Needs both URLs publicly hosted. If the user has local files, call `upload_asset` first to get public URLs.

## Do this
1. Consent check → 2. get photo + voice URLs → 3. state cost → 4. call `create_avatar` → 5. deliver MP4 path.

## Note
If they don't have a hosted voice track, produce one first via `voiceover.md` flow, then feed the resulting file through `upload_asset` to get a public URL for the avatar.
---

**Official reference**: talking-avatar demos — https://reelfinery.com/showcase/
