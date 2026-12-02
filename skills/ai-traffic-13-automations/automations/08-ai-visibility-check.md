# Automation 8: weekly AI visibility check
**Runs:** weekly · **Needs:** FREE

## What it does
Asks ChatGPT, Perplexity, Gemini and Claude the same buyer questions every week and logs: is the product named, is its site cited, which rivals are named instead, and which sources are cited.

## Why it brings users from AI
The cited sources are the to-do list. Every page AI cites that doesn't mention the product is a page to get on. Every rival it names is a comparison page to write.

## Setup
Agents usually can't ask ChatGPT, Perplexity or Gemini directly, so pick the first option that works:
1. **The agent has a browser tool:** open each assistant and ask the buyer searches yourself.
2. **Otherwise, the user does it once a week (about 5 minutes):** give them the 3 most important buyer searches. They ask each one in ChatGPT, Perplexity, Gemini and Claude and paste the answers back. Or they run the free checker at https://www.outrank.so/ai-visibility-checker (type the site, it shows what each assistant says and cites) and paste the result.
3. From the pasted answers, log: is the product named, is its site cited, which rivals are named, which sources are cited. Save it to `ai-traffic/snapshots/ai-visibility-YYYY-MM-DD.md` and the summary to `ai-traffic/reports/`.

Status is `needs_input` until the user pastes the first answers.

## Recurring prompt (weekly)
"Time for the weekly AI visibility check. [If no browser tool: ask me for this week's answers first.] Compare with the latest file in ai-traffic/snapshots/ai-visibility-*. List the cited pages that don't mention me (my outreach targets) and the rivals named (my comparison pages to write)."
