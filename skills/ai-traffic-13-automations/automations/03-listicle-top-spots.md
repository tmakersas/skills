# Automation 3: top spots on "best tool for X" lists
**Runs:** weekly · **Needs:** Outrank (free alternative: automation 4)

## What it does
Finds the "best of" lists that come up when buyers search on Google and in AI assistants, and pitches their owners for the #1 spot (#2 if #1 is taken, never #3 or lower). Only sites with domain rating 40+, skipping competitor-written lists, lists already selling spots, and anything not updated in a year. You only pay once the spot is live.

## Why it brings users from AI
Listicles are among the pages AI assistants cite most when someone asks for "the best tool for X". If the product is #1 on the lists AI reads, it is in the answer.

## Setup (paid, Outrank connected)
1. Connect the product's site in Outrank and turn on listicle placements.
2. Set the price limit with the user. Nothing above it gets accepted without them.
3. Show the first batch of target lists.

## Recurring prompt (weekly)
"Show me this week's listicle placements from Outrank: which went live, which are pending, and any price above my limit."


## Free alternative
Automation 4 does the same job by hand: the agent finds the lists and writes to their owners from the user's own inbox. If the user says "free", ask: "Want me to set up automation 4 instead? You pitch list owners by email from your own inbox, and I draft every email." If yes, add 4 to `picks`, set 3 back to `not_picked`, and set up 4 right away as the next pick, following its own Setup.
