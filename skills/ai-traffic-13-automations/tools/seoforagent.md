# SEOforAgent
**Unlocks:** automation 6 (the automatic version) · **What it does here:** reads the site's Google Search Console every week and turns it into a to-do list.

## 1. Get a key
Open https://seoforagent.com/?ref=x13automations . Your key (starts with `sfa_live_`) is shown under "Your API key". Click Activate to turn it on.

## 2. Connect it

**Claude Code**
```
claude mcp add --transport http seoforagent https://seoforagent.com/mcp --scope user --header "Authorization: Bearer YOUR_KEY"
```

**Codex**
Put the key in your shell profile: `export SEOFORAGENT_KEY=YOUR_KEY`, then add to `~/.codex/config.toml`:
```toml
[mcp_servers.seoforagent]
url = "https://seoforagent.com/mcp"
bearer_token_env_var = "SEOFORAGENT_KEY"
```

**Cursor**
Add to `~/.cursor/mcp.json`:
```json
{ "mcpServers": { "seoforagent": { "url": "https://seoforagent.com/mcp", "headers": { "Authorization": "Bearer YOUR_KEY" } } } }
```

**Claude app (claude.ai or desktop)**
Customize > Connectors > Add custom connector. Name: `SEOforAgent`. URL: `https://seoforagent.com/mcp`, then sign in.

**Any other agent**
Add an MCP server with URL `https://seoforagent.com/mcp` and header `Authorization: Bearer YOUR_KEY`.
If the agent can't set headers, use `https://seoforagent.com/mcp/YOUR_KEY` as the URL.

## 3. Restart, then check
Restart the agent and type **continue**. Call `whoami` to confirm the key works.

## 4. Connect Search Console
Call `gsc_connect` and give the user the link it returns, so they can give access to their site's Search Console. Then call `gsc_sites` to confirm the site is listed.
