# Automation 6: weekly Search Console fixes
**Runs:** weekly · **Needs:** FREE with a CSV export, or SEOforAgent for the automatic version. Google Search Console is free.

## What it does
Reads the site's Search Console data once a week and turns it into a short to-do list with 3 jobs:
1. **Page-two rescue.** Searches sitting at positions 8 to 15: improve the page that ranks (a section that answers the search, the search in a heading, links from related pages).
2. **Searches with no page.** Searches the site shows up for where no page really answers them: turn each into a brief for a new article.
3. **Strong pages lift stuck pages.** Add one internal link from each winning page to a stuck page.

## Why it brings users from AI
Google's AI Overviews and AI Mode pull from pages that already rank, and ChatGPT search leans on Google's top results. Every page that moves from 9 to 3 becomes a page AI can find.

## Setup (paid, SEOforAgent connected)
1. Connect the site's Search Console in SEOforAgent.
2. Pull this week's insights and turn them into the 3-job list above.

## Recurring prompt (weekly)
"Build this week's Search Console to-do list: page-two rescues, searches with no page, and internal links to add. Draft the page edits and briefs for me to review."

## Free version
Each week the user exports Search Console Performance (last 28 days, queries and pages) as a CSV and drops it in the project folder. Read it and build the same 3-job list. Positions 8 to 15 with real impressions are page-two rescues. Queries with impressions but no matching page are new briefs.
Status is `needs_input` until the first CSV arrives. Each week, the run asks for the new one.

What the free version doesn't do: run on its own. The user exports the CSV each week.
