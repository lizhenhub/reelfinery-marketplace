# Scene 16 — Reelfinery for anything / account (LIVE)

## Trigger
"what can you do", "show my jobs", "how many credits left", "which model did you use", mixed requests spanning image/video/audio.

## Do this
1. **Capability overview** — read SKILL.md §1 router: 35 scenes are live via 57 tools (core pipeline + video finishing + dubbing/lipsync/transcription + 3D + character library + voice catalog/router/HTML + editing batch). List them honestly, including consent gates (voice/avatar/lipsync/character-save), the elevenlabs music tier cost gate (230cr/started minute), and the free tools (`upload_asset`, `list_voices`, `route_model`, character management). `route_model` is the best entry point for "what can you do" — call it with the user's intent. Never oversell beyond the 57 tools.
2. **Job status** — `list_jobs`, then `get_job_status` for details. Translate the report into plain language: status, output path, providers used, cost.
3. **Usage / cost** — `get_usage_report` gives provider share and cost-log path (ops-facing). For user-facing credit balance, direct them to the site — the assistant cannot see balances.
4. **Mixed request** — split into the component scenes, route each, apply approval gates to any paid step.

## Never
Never promise credit amounts you cannot verify, never expose API keys or cost logs to the end user, and never claim capabilities outside the 57 tools.
---

**Official reference**: capability overview &amp; full tool catalog — https://reelfinery.com/docs/
