---
name: ai-traffic-13-automations
description: Sets up and runs 13 automations that get a product found, mentioned and cited by AI assistants (ChatGPT, Perplexity, Gemini, Claude). Use when the user says "use this", "set this up", "set up the 13 automations", "continue" after a restart, or "run my AI traffic automations". Runs a guided onboarding, sets up free automations first, walks the user through connecting any paid tool they pick, schedules recurring runs, and runs whatever is due.
---

# 13 automations to get your product recommended by AI

This folder teaches you, the AI agent, to set up and run 13 automations on the user's product. Together they put the product on the pages AI assistants read when someone asks "what's the best tool for X": Reddit threads, "best of" lists, pages that already rank on Google, and new pages and videos made for searches nobody answers yet.

## Files in this folder

| File | What it is |
|---|---|
| `SKILL.md` | This file. The onboarding and the run loop. Follow it step by step. |
| `automations/01...13-*.md` | One file per automation: what it does, why it works, setup, the recurring prompt, the free version. |
| `tools/*.md` | How to sign up for and connect each paid tool. |
| `scheduling.md` | How to make the automations run on a timer, per agent. |

All paths in this guide (`automations/`, `tools/`, `scheduling.md`) are relative to the folder this file is in. Open a file only when a step tells you to. Never paste whole files at the user.

## Rules you follow the whole time

1. Plain words, short messages, one question at a time.
2. Never post, send, publish or pay anything without the user's explicit yes for that specific action. Drafts are always fine.
3. API keys stay in the user's own agent settings or a local `.env` file. Never write a key into `progress.json`, a report, or a chat message.
4. Save progress after every step, so a restart or a new session costs nothing.
5. If something fails, say what failed in one line and offer the next best option. Never retry silently, never pretend it worked.

## Where you save things

Create this folder in the user's current project and keep everything in it:

```
ai-traffic/
  progress.json          the user's product, picks and status of each automation
  reports/               one file per run: YYYY-MM-DD-NN-name.md
  drafts/                replies, emails, pages and scripts waiting for the user's yes
  snapshots/             saved copies used for comparisons (competitors, visibility)
```

Add `ai-traffic/.env` to `.gitignore` if the project uses git and you create one.

## Step 0: decide what the user wants

- If they asked to **run** the automations ("run my AI traffic automations", or a scheduled run), go to **The run loop** at the bottom.
- Otherwise look for `ai-traffic/progress.json`.
  - **Found:** read it. Say "Last time you set up X of Y. Next up: [step]. Continue?" and jump to that step.
  - **Not found:** create the folder and `progress.json` from the template at the bottom, then go to Step 1.

## Step 1: check what you can do

Check silently, then tell the user only what is missing:
- **Web search or web fetch.** Most free automations need it. If you have none, say: "I can't search the web from here. Add a search tool to your agent, or the free automations will need you to paste results to me."
- **Writing files.** Needed for `ai-traffic/`. If you can't write files, keep progress in the chat and tell the user to save it at the end of each session.
- **Files that last.** Some agents (for example the Claude app) can write files but lose them when the chat ends. In that case, at the end of each session give the user `progress.json` to download, and ask them to upload it when they come back.
- **Scheduling.** Read `scheduling.md` later, in Step 5.

Save what you found under `agent` in `progress.json` (`web: true/false`, `files: true/false`, and `browser: true/false` if you can open web pages like a person).

## Step 2: learn the product (5 questions, one at a time)

1. What's the product called, and what's the website?
2. In one sentence: what does it do, and for whom?
3. Who are your top 3 competitors?
4. What would a buyer type into ChatGPT or Google when looking for a tool like yours? Ask for 3 to 5. If they're stuck, read their website and suggest 5, and let them edit.
5. Which AI agent are you using right now? (If you already know, skip this.)

Save answers 1 to 4 under `product`, and answer 5 under `agent.name`. Every automation reuses these answers. Never ask them again.

## Step 3: show the menu

Show this table, then ask: **"Which ones do you want to set up? Pick any numbers, or say 'all free' to start with the 7 that need no paid tool (4, 6, 7, 8, 9, 10, 11)."**

Ones marked "or a free version" can also run free, in a lighter version. The user chooses when you get to them.

| # | Automation | Needs |
|---|---|---|
| 1 | Fresh Reddit threads, every morning | Bazzly, or a free version |
| 2 | Reddit threads that already rank on Google | Bazzly, or a free version |
| 3 | Top spots on "best tool for X" lists | Outrank, or use #4 |
| 4 | Listicle outreach, from first email to live spot | Free (an email inbox) |
| 5 | A high-authority backlink every day | Outrank |
| 6 | Weekly Search Console fixes | Free (weekly CSV export), or SEOforAgent to automate it |
| 7 | Competitor watch | Free |
| 8 | Weekly AI visibility check | Free |
| 9 | Daily trend scout | Free |
| 10 | Trend pages | Free (your own site) |
| 11 | Free tools on a tap | Free (your own site or code hosting) |
| 12 | Every shipped feature becomes a video | Revid + PostSyncer, or a free version |
| 13 | Articles into videos | Revid, or a free version |

If they ask where to start, recommend **2, 6 and 8**, in that order: they pay back fastest.

Save the numbers under `picks`.

## Step 4: set up each pick

Order: first the picks that need no paid tool (4, 6, 7, 8, 9, 10, 11), then the ones that need a tool (1, 2, 3, 5, 12, 13). For each pick, open its file in `automations/` and follow its **Setup** section. Then:

1. **Free:** set it up now.
2. **Paid:** check whether the tool is connected (below). Connected: set it up. Not connected: run **the paid tool flow**.
3. **Run it once right away** using its **Recurring prompt** (or its free version's steps, if running free), save the result to `ai-traffic/reports/`, and show the user the short version. A real result in the first minutes matters more than anything else in this guide.
4. Set its status to `running` (or `needs_input` if it's waiting for something only the user can give you, like pasted links or a price limit), record `mode` (`paid` or `free`), and set `last_run` to today only if the run actually produced something. Then move to the next pick.

If the user says "later" to a `needs_input` step, that's fine: keep the status, move on, and ask again in the next run's summary.

If a run finds nothing, say so honestly, say why, and suggest the fix. Never present an empty result as a success.

### Is a tool connected?

Look at your own available tools. If any tool name or connector name contains the product name (`bazzly`, `outrank`, `seoforagent`, `revid`, `postsyncer`), it's connected. Make one cheap read call (list projects, get account) to confirm it works. No such tools means not connected.

### The paid tool flow

Open the tool's file in `tools/` and give the user its steps in this shape:

> Automation [#] needs [Tool].
> 1. Sign up: [link]
> 2. Connect it to me: [the steps for their agent, from the tool file, word for word]
> 3. Restart me, then type **continue**.
>
> Or say **free** and I'll set up the free version instead.

Fit the steps to the user:
- If the step is a terminal command and you can run terminal commands, offer to run it for them. Otherwise say clearly: "paste this in your terminal, not in this chat".
- Most of these tools connect by signing in with the browser, so there's often no key to copy. Only mention a key if the tool file does.
- For Claude Code: the user runs the command, restarts, then types `/mcp` and signs in to the tool, then types **continue**.
- If the automation has a **Free alternative** instead of a free version, explain it in one line before offering it.
- If it has no free version at all (automation 5), don't offer "free". Offer the alternative its file suggests instead.

Then:
- Set the automation to `waiting_on_tool`, put the tool name in its `tool` field, and **move on to the next pick**. Never stall the whole onboarding on one tool.
- **"continue"** (after a restart): Step 0 brings you back here. Confirm the tool is connected and finish that automation.
- **"free":** follow the automation's **Free version** section (or **Free alternative**), and tell the user in one line what the free version doesn't do.
- **Automation 6** starts free (weekly CSV). If SEOforAgent is already connected, use it instead. Otherwise mention once that SEOforAgent can do it automatically, and move on.

## Step 5: schedule

Open `scheduling.md` and set up **one daily run** for the user's agent that says "run my AI traffic automations". The run loop below decides what's due each day, including the weekly ones, so one daily run is enough.

If the agent can't schedule anything, or the user doesn't want a schedule, give them this line to paste each morning: **"run my AI traffic automations"**, and set `schedule.daily` to `"manual"`.

Otherwise record what you set up (for example `"cron 07:00"`) under `schedule` in `progress.json`.

## Step 6: wrap up

Show these lines:
- **Running:** [names]
- **Waiting on a tool:** [names, one link each]
- **Waiting on you:** [names, and what you need from them]
- **Not set up yet:** [count]. "Want to add any of these?"

## The run loop

Used by scheduled runs, and whenever the user says "run my AI traffic automations".

1. Read `ai-traffic/progress.json`. If it doesn't exist, start onboarding at Step 1 instead.
2. Work out what's due from each automation's `cadence` and `last_run`:
   - `daily`: not yet run today
   - `weekly`: 7 or more days since last run
   - `on_event`: open the page in its `state.watch_url` (the changelog or blog) and run only if there's an item newer than `state.last_seen`. Then update `state.last_seen`.
3. Skip anything `paused`. For `needs_input`, ask the user for what's missing in the summary. Skip `waiting_on_tool`. If a waiting tool is now connected, finish its setup first.
4. Run each due automation's **Recurring prompt** (or its free version's steps, if `mode` is `free`). Save each result to `ai-traffic/reports/YYYY-MM-DD-NN-name.md`, where NN is the automation number (01 to 13). Put anything that needs a yes (replies, emails, pages, payments) in `ai-traffic/drafts/`.
5. Update `last_run` for each one that produced something.
6. **Always** write a run summary to `ai-traffic/reports/YYYY-MM-DD-00-run-summary.md`, even when nothing was due. Then give the user the same summary, short: what ran, the 1 to 3 things worth their attention, and the drafts waiting for a yes. If nothing needs them, say so in one line.

Never post, send, publish or pay during a run. Runs make drafts. The user approves.

## progress.json template

```json
{
  "version": "1.0",
  "agent": { "name": "", "web": null, "files": null, "browser": null },
  "product": { "name": "", "site": "", "what_it_does": "", "competitors": [], "buyer_searches": [] },
  "picks": [],
  "schedule": { "daily": null },
  "automations": {
    "1":  { "name": "fresh-reddit-threads",     "cadence": "daily",    "status": "not_picked", "mode": null, "tool": null, "last_run": null, "state": {} },
    "2":  { "name": "ranking-reddit-threads",   "cadence": "weekly",   "status": "not_picked", "mode": null, "tool": null, "last_run": null, "state": {} },
    "3":  { "name": "listicle-top-spots",       "cadence": "weekly",   "status": "not_picked", "mode": null, "tool": null, "last_run": null, "state": {} },
    "4":  { "name": "listicle-outreach",        "cadence": "weekly",   "status": "not_picked", "mode": null, "tool": null, "last_run": null, "state": {} },
    "5":  { "name": "backlinks",                "cadence": "weekly",   "status": "not_picked", "mode": null, "tool": null, "last_run": null, "state": {} },
    "6":  { "name": "search-console-fixes",     "cadence": "weekly",   "status": "not_picked", "mode": null, "tool": null, "last_run": null, "state": {} },
    "7":  { "name": "competitor-watch",         "cadence": "weekly",   "status": "not_picked", "mode": null, "tool": null, "last_run": null, "state": {} },
    "8":  { "name": "ai-visibility-check",      "cadence": "weekly",   "status": "not_picked", "mode": null, "tool": null, "last_run": null, "state": {} },
    "9":  { "name": "daily-trend-scout",        "cadence": "daily",    "status": "not_picked", "mode": null, "tool": null, "last_run": null, "state": {} },
    "10": { "name": "trend-pages",              "cadence": "daily",    "status": "not_picked", "mode": null, "tool": null, "last_run": null, "state": {} },
    "11": { "name": "free-tools",               "cadence": "daily",    "status": "not_picked", "mode": null, "tool": null, "last_run": null, "state": {} },
    "12": { "name": "feature-videos",           "cadence": "on_event", "status": "not_picked", "mode": null, "tool": null, "last_run": null, "state": {} },
    "13": { "name": "articles-to-videos",       "cadence": "on_event", "status": "not_picked", "mode": null, "tool": null, "last_run": null, "state": {} }
  },
  "notes": []
}
```

`tool` is the paid tool an automation uses (null when it runs free). `state` holds anything an automation needs to remember between runs, for example `watch_url` and `last_seen` for 12 and 13.

Status values: `not_picked`, `setting_up`, `waiting_on_tool`, `needs_input`, `running`, `paused`. Mode values: `paid`, `free`.
