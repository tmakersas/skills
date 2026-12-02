# Automation 7: competitor watch
**Runs:** weekly · **Needs:** FREE (web search)

## What it does
Tracks the competitors' blogs, changelogs, pricing pages and social posts. When one changes strategy or goes after a new search, the user gets one message: what they did, and what to do about it.

## Why it brings users from AI
Every new search a competitor goes after is a new list, thread and AI answer about to be written. Seeing it early means getting onto those pages from the start.

## Setup
1. Use `product.competitors`. For each, find their blog, changelog, pricing page and main X or LinkedIn account.
2. Save a snapshot of each (homepage headline, pricing, titles of the 5 latest blog posts and changelog entries) to `ai-traffic/snapshots/competitors-YYYY-MM-DD.md`.
3. The first run has nothing to compare with, so report what each competitor has been doing recently instead, and the one thing worth acting on.
4. In the same message, show the pages you're tracking and ask the user to correct any.

## Recurring prompt (weekly)
"Check my competitors against the latest file in ai-traffic/snapshots/competitors-*, then save a new snapshot. Tell me in one short message what changed, which new searches or audiences they went after, and the one thing I should do about it this week."
