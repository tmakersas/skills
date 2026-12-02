# Outrank
**Unlocks:** automations 3 and 5 · **What it does here:** wins top spots on "best tool for X" lists and builds a backlink every day.

## 1. Sign up
https://www.outrank.so/?ref=x13automations

## 2. Connect it (sign in with your browser, no key to copy)

**Claude Code**
```
claude mcp add --transport http outrank https://www.outrank.so/api/mcp --scope user
```
Then restart Claude Code, type `/mcp`, and sign in to Outrank.

**Codex**
```
codex mcp add outrank --url https://www.outrank.so/api/mcp
codex mcp login outrank
```

**Cursor**
Add to `~/.cursor/mcp.json`:
```json
{ "mcpServers": { "outrank": { "url": "https://www.outrank.so/api/mcp" } } }
```

**Claude app (claude.ai or desktop)**
Customize > Connectors > Add custom connector. Name: `Outrank`. URL: `https://www.outrank.so/api/mcp`.

**Any other agent**
Add an MCP server with URL `https://www.outrank.so/api/mcp` (sign in when asked).
If the agent can't do browser sign-in, add header `Authorization: Bearer YOUR_KEY`. Get the key in Outrank: avatar menu > API Keys (an org admin creates it; it's shown once).

## 3. Restart, then check
Restart the agent and type **continue**. You should now see Outrank tools (for example `auth_whoami`, `products_list`). Call `auth_whoami` to confirm.
