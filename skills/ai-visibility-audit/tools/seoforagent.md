# SEOforAgent

**What it does here:** asks ChatGPT, Perplexity, Gemini and Claude the 25 buyer questions and keeps every answer with its sources (step 3). Then it looks at why a brand is missing from the answers (step 5).

It is a paid tool. You do not have to use it: `tools/by-hand.md` runs the same audit with no tool.

## 1. Get a key

Tell the user: "Go to https://seoforagent.com, sign up, and copy the API key from your account." The key is theirs. They paste it into their own agent settings in the next step, not into this chat.

## 2. Connect it

Replace `YOUR_KEY` with the user's key. The user does this in their own agent settings.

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

## 3. Restart, then check

Restart the agent. Call `whoami`. If it answers with the account, it is connected. If not, tell the user plainly and go through the steps again.

## What comes back, and what to do with it

- Each check returns one row per question per AI: whether the brand is named, its place in the list, the sources cited, and the opening part of the answer (a preview, not the full text).
- Each check also returns a `result_id`. Save it in `progress.json`. `results_get` reads a saved check again for free, so never pay twice for the same check.
- Grade from the preview, the place in the list and the sources. If a preview is too short to judge a fact (this happens most on the Scenario questions), do not guess. Mark it "could not judge" and ask the user to paste that one question into that AI by hand.
- No project is needed. If the user has no project, pass the brand name and the site with each check.
- If the brand is named in every answer of a check, the diagnose says there is nothing to fix and charges nothing. Then write the fix list with the by-hand prompt in `tools/by-hand.md`.
- If a plan offers a paid shortcut, list it as optional. Never buy anything without a clear yes from the user.

## Rules for the key

- The key belongs to the user and stays in their own agent settings.
- Never write the key in a file in this folder, in `ai-audit/`, or in the chat. If the user pastes it in the chat, tell them to put it in their agent settings instead.

## What it costs

The tool sets the price, and it can change. Before step 3, ask the AI visibility check for the price of the run without running it (a dry run), tell the user the number, and wait for a yes. As a guide, 25 questions on 4 AIs come to about $8.

## What you use it for in this skill

| Step | Tool | What it does |
|---|---|---|
| Step 3 | `ai_visibility_check` | Runs the buyer questions on the 4 AIs, up to 10 at a time. Give it the brand name and the site. It returns an id for each check: save it. |
| Step 5 | `ai_visibility_diagnose` | Takes the id of a check and says why the brand is missing, with a plan. |
