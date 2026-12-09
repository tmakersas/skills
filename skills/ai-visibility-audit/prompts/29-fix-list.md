# Prompt 29: diagnose and fix list

**What it does:** the score says where the user loses. This says why, and what to do about it.

**Before you run it:** the grading must be saved. This version needs SEOforAgent connected. If the audit was run by hand, use the version in `tools/by-hand.md`.

**After you run it:** save the result to `ai-audit/fix-list.md` and show it to the user.

## The prompt

Run SEOforAgent's AI visibility diagnose on the check that holds my Industry prompts (the first batch of 10).

Then combine its reasons and plan with my grading into one fix list:
- Priority 1: where I'm not named, or come out worse than a competitor (Industry and Competitor prompts first).
- Priority 2: partly accurate answers and factual errors.
- Group repeated problems into one fix. 6 to 10 fixes total.
- For each fix: the problem (which prompts, which AIs), the likely cause, and the action.
- Mark each action ON-SITE (my site is silent or vague: add or clarify a page or FAQ line) or OFF-SITE (my site is clear but AIs learn elsewhere: name the exact sites to get onto, from the cited sources).

Plain words, short.

## After the audit

Re-run the same 25 prompts every 2 to 4 weeks and watch the industry number.
