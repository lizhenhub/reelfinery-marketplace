# Reelfinery — Gemini CLI context

Reelfinery exposes 52 hosted AI media tools over one MCP endpoint at `https://reelfinery.com/mcp` (Streamable HTTP). Authentication is OAuth 2.0 with dynamic client registration + PKCE — Gemini CLI discovers and registers automatically on first 401. A Bearer `rfk_` key from https://reelfinery.com/account/ also works via the `Authorization` header.

## Rules

1. Before any paid generation, call the free `estimate_generation` tool with the exact tool name and planned args. Show the returned credits + USD to the user and wait for approval.
2. Writing scripts, storyboards and shot lists is free and is your job — only synthesis is billed.
3. Call `route_model` first when unsure which tool fits. `list_voices` and `preview_voice` are free.
4. Only successful generations are charged. 100 free credits on signup, credits never expire, no seat fees.
5. Never claim a file was generated unless a tool actually returned it. Voice cloning, avatars, lipsync and character saving require the user's consent confirmation.

Full skill and 35-scene router: `skills/reelfinery/SKILL.md` in this extension. Prices: https://reelfinery.com/pricing.json
