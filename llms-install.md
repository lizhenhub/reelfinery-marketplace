# Installing Reelfinery in Cline

Reelfinery is a **hosted, remote MCP server**. There is no code to clone, build, or run locally. Cline only needs to register one remote endpoint and attach the user's API key. Follow these steps exactly.

## What to add

Add this entry under `mcpServers` in Cline's MCP settings file (`~/.cline/data/settings/cline_mcp_settings.json`), or use the MCP Servers → Remote Servers tab in the Cline panel.

```json
{
  "mcpServers": {
    "reelfinery": {
      "type": "streamableHttp",
      "url": "https://reelfinery.com/mcp",
      "headers": {
        "Authorization": "Bearer RFK_API_KEY"
      },
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

Replace `RFK_API_KEY` with the user's real key (see below). Do **not** paste a real key into this repository, an issue, or any public place.

## Getting the API key (user action, one time)

1. Open https://reelfinery.com and sign up. New accounts get **100 free credits, no credit card required**.
2. Go to **Account page → Create API key**.
3. Copy the `rfk_...` value and give it to Cline when prompted, or paste it into the `Authorization` header above.

Alternatively, Cline can use **OAuth 2.0** instead of a static key: add `https://reelfinery.com/mcp` via the Remote Servers tab as a Streamable HTTP server **without** an Authorization header, then run `cline mcp` → Authorize OAuth (or use the "Authorize" button in the MCP Servers panel). A browser sign-in opens and the connection is established automatically.

## Verify the install

After saving the config, confirm the connection works:

- In the Cline panel, open **MCP Servers** — `reelfinery` should show as connected with **57 tools** available.
- Or run `cline mcp` and check that `reelfinery` is enabled.
- Test with a cheap read-only tool first, e.g. `list_voices` or `get_account_balance`. A successful response means the key and transport are correct.

## Notes for agents

- **Transport type must be `streamableHttp`** (not `sse`) — omitting it defaults to the deprecated SSE transport and will fail.
- The endpoint is HTTPS and public; no local process, no `command`/`args`, no npm install.
- Billing is pay-per-use credits and **only successful generations are charged**. Failed jobs cost nothing. See https://reelfinery.com/docs/ for the full tool catalog and exact prices.
- OAuth discovery metadata is available at `https://reelfinery.com/.well-known/oauth-authorization-server` and `https://reelfinery.com/.well-known/oauth-protected-resource`.
- Full documentation: https://reelfinery.com/docs/ · Support: support@reelfinery.com
