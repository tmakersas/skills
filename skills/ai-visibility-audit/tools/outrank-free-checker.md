# Outrank's free AI Visibility Checker

**What it is:** an optional free check the user can run before the full audit. The audit works the same without it. It asks 3 buyer questions on ChatGPT, Perplexity, Gemini and Claude and shows how often your brand is named.

**Where:** https://www.outrank.so/ai-visibility-checker

**What to know:**

- No sign-up.
- 2 free checks a day.
- It runs in the browser. The user opens the page and types in their brand.

## What you tell the user

"Before the full audit, there is a free check. Open outrank.so/ai-visibility-checker, type in your brand, and it asks 3 buyer questions on all 4 AIs. It takes a minute and needs no sign-up. Tell me what it shows, or say skip."

## What you do with the result

Write what the user tells you in `ai-audit/progress.json` under `free_check_result`, and set the free check step to done (or skipped). Then go on to the fact sheet. The free check looks at 3 questions. The full audit looks at 25.
