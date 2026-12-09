# AI visibility audit

Find out what ChatGPT, Perplexity, Gemini and Claude tell buyers about your brand, and what to fix.

Your AI agent asks you a few questions about your brand, then runs the whole audit for you: a fact sheet from your own site, the 5 competitors buyers compare you with, 25 buyer questions on all 4 AIs, a score out of 100, and a fix list.

It runs 29 prompts in order. They work for any brand: your agent fills in the brackets from your answers and your own site.

## What you need

- An AI agent: Claude, ChatGPT, Codex or Cursor.
- A way to ask the 4 AIs the 25 questions. Two choices:
  - SEOforAgent, a paid tool that asks all 4 AIs for you and saves the answers. The 25 questions on 4 AIs cost about $8. The skill walks you through connecting it.
  - By hand, free: you paste the questions into the 4 AI apps yourself and give the answers to your agent.

## How to use it

Pick one.

**Option 1: just point your agent at it**

Unzip the folder anywhere, open your agent in that place, and say:

```
read ai-visibility-audit/SKILL.md and follow it
```

**Option 2: install it as a skill**

Copy the `ai-visibility-audit` folder into your agent's skills folder:

- Claude Code: `~/.claude/skills/`
- Codex and other agents: `~/.agents/skills/`

Then say: `run the AI visibility audit`

**Option 3: Claude app**

Go to Settings, then Capabilities, then Skills, and upload the zip. Then say: `run the AI visibility audit`

## What is inside

| File | What it is |
|---|---|
| `SKILL.md` | The instructions your agent follows |
| `prompts/01-fact-sheet.md` | Prompt 1: the fact sheet |
| `prompts/02-competitors.md` | Prompt 2: your real competitors |
| `prompts/03-27-buyer-questions.md` | Prompts 3 to 27: the 25 buyer questions |
| `prompts/28-grading.md` | Prompt 28: the grading |
| `prompts/29-fix-list.md` | Prompt 29: why you are missing, and the fix list |
| `tools/outrank-free-checker.md` | An optional free check to run first |
| `tools/seoforagent.md` | How to connect SEOforAgent |
| `tools/by-hand.md` | How to run the audit with no tool |

## What you get

A folder called `ai-audit/` with your fact sheet, your competitors, every answer from every AI, your score, and your fix list.

## Good to know

- AI answers change between runs. One audit is a snapshot, not a verdict.
- Re-run the same 25 prompts every 2 to 4 weeks and watch the industry number.
- Your keys stay in your own agent settings. Nothing in this folder holds a key.
