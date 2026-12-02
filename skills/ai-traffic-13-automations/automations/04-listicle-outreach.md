# Automation 4: listicle outreach, from first email to live spot
**Runs:** weekly · **Needs:** FREE (an email inbox the agent can send from)

## What it does
Finds the "best of" lists that rank for every use case of the product, finds the real person behind each one, and drafts an email: here's your article, here's where we sit today, what would it take to be #1? Then it keeps track of every reply and brings the user each decision.

## Why it brings users from AI
Every use case has its own lists, and every list AI reads is a chance to be the first name it says.

## Setup
1. Ask the user two things: **their price limit per spot** (for offers above it, you draft a polite no, which goes out with the next batch they approve), and **which inbox to send from**. Connect it if the agent has an email tool (Gmail, Outlook or any email MCP). If not, the user sends the drafts themselves.
2. Build the search list: each use case of the product, combined with "best", "top" and "alternatives".
3. Find **5** ranking lists that don't include the product, or rank it below #2. Skip lists written by a direct competitor, lists not updated in the last year, and sites openly selling spots.
4. Find a contact for each list (author page, site contact page, LinkedIn).
5. Draft one email per list into `ai-traffic/drafts/`. Show the user the first one.

Status is `needs_input` until the user gives a price limit and an inbox.

## How sending and paying work
- Nothing is sent without the user's yes. Each week they approve that week's batch of emails in one go ("send all 5" is fine).
- When an owner names a price under the limit, draft an acceptance and bring it to the user. They say yes, then it's sent.
- The user always pays. Only once the spot is live, after the agent has checked the page. Anyone who wants payment up front gets a polite no.

## Recurring prompt (weekly)
"Find 5 new ranking listicles for my use cases and draft outreach for each. Check my inbox for replies to earlier emails and summarize them, with any prices. List spots that went live, checked, for me to pay. Send nothing without my yes."
