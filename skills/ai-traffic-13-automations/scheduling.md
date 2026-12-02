# Scheduling: making the automations run on their own

An agent only works while it's running. To make the automations run on their own, set up **one daily run** that sends this message:

> run my AI traffic automations

The run loop in `SKILL.md` decides what's due each day, including the weekly automations, so one daily run is all you need.

Ask the user what time they want (for example 8:00 in their timezone), then set it up for their agent below. If they don't want a schedule, skip to the last section.

**When you do schedule, finish with a test:** trigger one run now and check that a new `YYYY-MM-DD-00-run-summary.md` appeared in `ai-traffic/reports/`. Every run writes one, even when nothing is due. If it didn't appear, fix it before telling the user it's scheduled.

In all cron lines below, replace `/path/to/project` with the user's project folder. The `>> ai-traffic/run.log 2>&1` part saves any errors to a log so problems can be found later.

## Claude Code

**Option A, built-in (preferred):** Claude Code has scheduled tasks (desktop scheduled tasks run on the user's machine; cloud scheduled tasks run without it). Create one daily task with the message above, in the user's project folder (or walk the user through creating it, if you can't create it yourself).

**Option B, cron (Mac or Linux):** add these with `crontab -e`, replacing the path:
```
0 8 * * *  cd /path/to/project && claude -p "run my AI traffic automations" >> ai-traffic/run.log 2>&1
```
Headless runs can't ask for permission, so before adding the cron lines, you (the agent) add the tools the automations need to the project's `.claude/settings.json`, so the user doesn't have to:
```json
{ "permissions": { "allow": ["Read", "Write", "Edit", "WebSearch", "WebFetch", "mcp__bazzly", "mcp__outrank", "mcp__seoforagent", "mcp__revid", "mcp__postsyncer"] } }
```
Keep only the tools that are actually connected. Merge with any existing settings, never overwrite them. Then run the line once by hand and check a report appears.

## Codex

**Option A, built-in:** if the user has the Codex app, use its Automations with the message above. (A local automation needs the app running.)

**Option B, cron:**
```
0 8 * * *  cd /path/to/project && codex exec --skip-git-repo-check --sandbox workspace-write -c sandbox_workspace_write.network_access=true "run my AI traffic automations" >> ai-traffic/run.log 2>&1
```
Codex's `workspace-write` sandbox blocks the internet by default, and most automations need it, which is what the `network_access=true` setting turns on. Flags change between Codex versions, so check them against `codex exec --help` before adding the line, and run it once by hand.

## Gemini CLI

Cron:
```
0 8 * * *  cd /path/to/project && gemini -p "run my AI traffic automations" >> ai-traffic/run.log 2>&1
```

## Cursor and other agents

Check whether the agent has a scheduled or background mode. If it does, use it with the message above.
If it has a command-line mode (check its `--help` for a "print" or "prompt" flag), use cron with that, the same way as above.

## Windows

Use Task Scheduler instead of cron: create a basic task that runs daily, with the same command as the cron line (`cd` to the project, then the agent's command).

## If nothing can be scheduled

Tell the user plainly, and give them the one line to paste into their agent each morning:

> run my AI traffic automations

Record whatever was set up under `schedule` in `progress.json`.
