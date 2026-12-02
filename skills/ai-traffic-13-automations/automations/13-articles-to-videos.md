# Automation 13: articles into videos
**Runs:** when a new article is published · **Needs:** Revid (free version available)

## What it does
Turns the best articles, especially comparisons ("[competitor] alternative: [competitor] vs [product]"), into videos for YouTube.

## Why it brings users from AI
Comparison searches are where buyers decide. When someone asks AI for "[competitor] alternatives", a comparison video is one more source with the product's name in it.

## Setup (both versions)
1. Ask for the blog's address, and save it as `state.watch_url`.
2. List the existing comparison and "best of" articles there. Pick the strongest one for the first video. Save the newest article's URL as `state.last_seen`.

## Paid version (Revid connected)
Make the first video in Revid from that article, with a YouTube title and description. Show it to the user. Nothing goes anywhere without their yes.

## Free version
Write the video script from that article (hook, 3 to 5 sections, a closing line), plus the YouTube title and description, into `ai-traffic/drafts/`. The user records it.

## Recurring prompt (on each new article)
"A new article went live: [url]. If it's a comparison or how-to, turn it into a video (in Revid if connected, otherwise as a script) with a YouTube title and description. Show me first."
