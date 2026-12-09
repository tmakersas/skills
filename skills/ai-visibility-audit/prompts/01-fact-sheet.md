# Prompt 1: fact sheet

**What it does:** your agent reads the user's own site and writes down only the facts, each tied to the page it came from. Every answer in the audit gets graded against this table.

**Before you run it:** replace `[your site]` with the site from `progress.json`.

**After you run it:** show the table to the user and ask them to fix anything wrong. Save the corrected version to `ai-audit/fact-sheet.md`. Do not go on until they say it is right.

## The prompt

Build a fact sheet for my brand from my own website: [your site].

This fact sheet is the ground truth we will use to grade whether AI assistants describe my brand correctly.

Read my homepage, pricing, features, FAQ, about, refund/terms and help pages.

Rules:
- Facts only: what it is, what it does, prices, plans, free tier, features, who it is for, policies (refunds, cancellation, trials, credit expiry), security and compliance, integrations, company facts.
- Ignore marketing copy: slogans, superlatives, "easiest", "loved by teams". Those are not facts.
- Every fact cites the exact page URL it came from. Never invent a fact. If unsure, leave it out.
- One fact per row, short values.
- Add "missing": up to 8 things a buyer would ask an AI that my site does NOT clearly say (e.g. "do credits expire?"). Write each as a question.
- Add "conflicts": anywhere two of my pages say different things about the same fact. Quote both, with URLs.
- Add "category": the plain market category a buyer would search for.

Show it to me as a table so I can correct it before we go on.
