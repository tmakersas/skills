# Automation 2: the Reddit threads that already rank on Google
**Runs:** weekly · **Needs:** Bazzly (free version available)

## What it does
Finds the Reddit threads already ranking #1 or #2 on Google for the product's searches, with their monthly traffic, and gets a helpful answer to the top of them.

## Why it brings users from AI
These threads are read every day by Google, ChatGPT search and Perplexity. Being the top answer on a thread that already ranks #1 keeps working for years.

## Setup (paid, Bazzly connected)
1. Pull Bazzly's top-ranked threads for the product's searches.
2. Show the user the list: thread, Google position, monthly visits.
3. Ask whether to queue a reply on each thread with Bazzly (and use Bazzly's upvote feature, if the user wants it). Only after their yes.

## Recurring prompt (weekly)
"Show me the Reddit threads ranking top 2 on Google for my searches, what Bazzly did on them this week, and any new ones that appeared."

## Free version
1. Ask the user to search Google for each buyer search (3 to 5 searches, about 2 minutes) and paste every reddit.com link they see on page 1, with its position. Agents can't see Google's real rankings, so this one step needs the user. Status is `needs_input` until they paste.
2. If the agent has a browser tool that can open Google, it can do this step itself instead.
3. For each thread, read it and draft one strong answer. Save the drafts in `ai-traffic/drafts/`. The user posts from their own account.

What the free version doesn't do: find these threads on its own every week, estimate traffic per thread, or post from high-karma accounts.
