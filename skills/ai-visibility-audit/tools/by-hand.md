# Running the audit by hand

**What it is:** the way to run steps 3 and 5 with no tool. It is free. It is slower, because the user asks the 4 AIs themselves.

## Step 3 by hand: the 25 buyer questions

1. Give the user the 25 filled questions from `ai-audit/prompts-filled.md`, numbered 3 to 27.
2. Ask them to open ChatGPT, Perplexity, Gemini and Claude. In each one:
   - Start a new chat for every question, so one answer does not shape the next.
   - Turn off memory or use a temporary chat, and be logged out if they can. A logged-in AI may already know their brand from past chats.
   - Turn web search on where there is a switch.
   - Paste the question exactly as written.
3. Ask them to paste each answer back to you with the question number, the AI's name, and the sources the AI listed (links), if any.
4. Save each answer in `ai-audit/answers/`, one file per question, with one section per AI.

It is fine to do it in parts. Save progress after each batch. If the user only wants a quick look, the 5 Industry questions (8 to 12) on all 4 AIs matter most. Say clearly in the report that the score covers fewer questions.

If you are an agent that can ask one of these AIs yourself (for example through a browser), you may run that part for the user. Say which answers you collected and which they did.

## Step 5 by hand: the fix list

Use this prompt in place of prompt 29.

### The prompt

Look at the Industry and Competitor answers where I am not named or come out worse.

For each one, read the sources the AIs cited. Tell me which sites they learned from, and whether my brand is on those pages.

Then check my own site: does robots.txt allow AI crawlers (GPTBot, ClaudeBot, PerplexityBot, Google-Extended), and can the homepage be read without JavaScript.

Then combine what you found with my grading into one fix list:
- Priority 1: where I'm not named, or come out worse than a competitor (Industry and Competitor prompts first).
- Priority 2: partly accurate answers and factual errors.
- Group repeated problems into one fix. 6 to 10 fixes total.
- For each fix: the problem (which prompts, which AIs), the likely cause, and the action.
- Mark each action ON-SITE (my site is silent or vague: add or clarify a page or FAQ line) or OFF-SITE (my site is clear but AIs learn elsewhere: name the exact sites to get onto, from the cited sources).

Plain words, short.
