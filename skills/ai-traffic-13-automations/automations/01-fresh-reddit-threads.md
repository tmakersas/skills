# Automation 1: fresh Reddit threads, every morning
**Runs:** daily · **Needs:** Bazzly (free version available)

## What it does
Finds new Reddit posts where someone is asking for what the product does ("what's the best tool for X"), scores how well each one fits, and keeps a list of the good ones to reply to.

## Why it brings users from AI
AI assistants read the Reddit threads where people already asked the same question. A genuinely useful answer that names the product is one more page that says its name.

## Setup (paid, Bazzly connected)
1. Create a project in Bazzly for the product, using `product.site` and `product.buyer_searches`.
2. Pull today's matched threads and show the top 5 to the user.
3. Ask: replies on autopilot from Bazzly's accounts, from the user's own accounts with Bazzly's extension, or both?

## Recurring prompt (daily)
"Pull today's top Reddit opportunities for [product] from Bazzly. For the 5 best, draft a helpful reply that answers the question first and mentions [product] only where it truly fits. Show me the drafts. Post nothing without my yes."

## Free version
1. Search the web for each buyer search plus "reddit" (for example `best website analytics tool reddit`), past month.
2. Many search tools return few or no Reddit links. If you get fewer than 3 threads, ask the user: "Search Google for `site:reddit.com [buyer search]`, set Tools > Past week, and paste me the reddit.com links." Set the status to `needs_input` until they do.
3. For each thread, draft a reply that answers the question first and mentions the product only where it truly fits. Save the drafts in `ai-traffic/drafts/`. The user posts them by hand.

What the free version doesn't do: watch Reddit around the clock, score each thread for fit, or post from aged accounts.
