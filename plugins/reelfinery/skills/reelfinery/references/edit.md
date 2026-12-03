# Scene 14 — Edit existing video/audio (LIVE, local)

## Trigger
"trim this", "reframe to vertical", "add captions to my clip", "combine these clips".

## Live tool — edit_video
Local ffmpeg. Params: `input` (server-local absolute path), `ops[]`:
- `{type:'trim', start, end}`
- `{type:'reframe', ratio:'9:16'|'16:9'}` (scale + pad)
- `{type:'caption', srt:'/path/to.srt'}` (burn subtitles)
- `{type:'concat', files:[...]}`

- Cost: **5 credits ($0.05)** — zero API cost.
- **Original file is never modified** — output goes to a new path.

## Do this
1. `input` accepts a server path or a public URL. If the user has a local file, call `upload_asset` first and use the returned URL. Do not pretend you can access their local disk directly.
2. Confirm the ops sequence, state cost, call `edit_video`, deliver the new path.
---

**Official reference**: editing tools &amp; pricing — https://reelfinery.com/docs/
