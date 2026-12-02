# Revid
**Unlocks:** automations 12 and 13 · **What it does here:** turns features and articles into videos.

## 1. Sign up
https://www.revid.ai/?ref=x13automations

## 2. Connect it (sign in with your browser, no key to copy)

**Claude Code**
```
claude mcp add --transport http revid https://www.revid.ai/api/mcp --scope user
```
Then restart Claude Code, type `/mcp`, and sign in to Revid.

**Codex**
```
codex mcp add revid --url https://www.revid.ai/api/mcp
codex mcp login revid
```

**Cursor**
Add to `~/.cursor/mcp.json`:
```json
{ "mcpServers": { "revid": { "url": "https://www.revid.ai/api/mcp" } } }
```

**Claude app (claude.ai or desktop)**
Customize > Connectors > Add custom connector. Name: `Revid`. URL: `https://www.revid.ai/api/mcp`.

**Any other agent**
Add an MCP server with URL `https://www.revid.ai/api/mcp` (sign in when asked).
If the agent can't do browser sign-in, add header `Authorization: Bearer YOUR_KEY`. The key is on your Revid account page: revid.ai/account#api-key.

## 3. Restart, then check
Restart the agent and type **continue**. You should now see Revid tools (for example `calculate_credits`, `render_video`). Call `list_voices` to confirm.
