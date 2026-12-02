# PostSyncer
**Unlocks:** automation 12 · **What it does here:** schedules the finished videos to X, YouTube, TikTok, Instagram and the rest.

## 1. Sign up
https://postsyncer.com/?ref=x13automations . Then connect your social accounts inside PostSyncer.

## 2. Connect it (sign in with your browser, no key to copy)

**Claude Code**
```
claude mcp add --transport http postsyncer https://postsyncer.com/mcp --scope user
```
Then restart Claude Code, type `/mcp`, and sign in to PostSyncer.

**Codex**
```
codex mcp add postsyncer --url https://postsyncer.com/mcp
codex mcp login postsyncer
```

**Cursor**
Add to `~/.cursor/mcp.json`:
```json
{ "mcpServers": { "postsyncer": { "url": "https://postsyncer.com/mcp" } } }
```

**Gemini CLI**
```
gemini mcp add --transport http -s user postsyncer https://postsyncer.com/mcp
```

**Claude app (claude.ai or desktop)**
Customize > Connectors > Add custom connector. Name: `PostSyncer`. URL: `https://postsyncer.com/mcp`.

**Any other agent**
Add an MCP server with URL `https://postsyncer.com/mcp` (sign in when asked).
If the agent can't do browser sign-in, add header `Authorization: Bearer YOUR_KEY`. Create the key in PostSyncer: Settings > API (app.postsyncer.com/settings/api).

## 3. Restart, then check
Restart the agent and type **continue**. You should now see PostSyncer tools (for example `list-workspaces`, `list-accounts`). Call `list-accounts` to confirm the social accounts are there.
