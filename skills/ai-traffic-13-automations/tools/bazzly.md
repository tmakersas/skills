# Bazzly
**Unlocks:** automations 1 and 2 · **What it does here:** finds Reddit threads asking for what the product does, scores them, drafts and queues replies, and gets the best answers upvoted.

## 1. Sign up
https://www.bazzly.ai/?ref=x13automations

## 2. Connect it (sign in with your browser, no key to copy)
Pick the user's agent:

**Claude Code**
```
claude mcp add --transport http bazzly https://api.bazzly.ai/mcp/connect --scope user
```
Then restart Claude Code, type `/mcp`, and sign in to Bazzly.

**Codex**
```
codex mcp add bazzly --url https://api.bazzly.ai/mcp/connect
codex mcp login bazzly
```

**Cursor**
Add to `~/.cursor/mcp.json`:
```json
{ "mcpServers": { "bazzly": { "url": "https://api.bazzly.ai/mcp/connect" } } }
```

**Claude app (claude.ai or desktop)**
Customize > Connectors > Add custom connector. Name: `Bazzly`. URL: `https://api.bazzly.ai/mcp/connect`.

**Any other agent**
Add an MCP server with URL `https://api.bazzly.ai/mcp/connect` (sign in when asked).
If the agent can't do browser sign-in, use URL `https://api.bazzly.ai/mcp` with header `Authorization: Bearer YOUR_KEY`. Get the key in Bazzly: Account Settings > API & MCP > MCP client > Create key. It's shown once.

## 3. Restart, then check
Restart the agent and type **continue**. You should now see tools like `list_projects` and `list_opportunities`. Call `list_projects` to confirm.
