---
name: ai-visibility-audit
description: Audit what ChatGPT, Perplexity, Gemini and Claude say about a brand when buyers ask. Builds a fact sheet from the brand's own site, finds the 5 competitors buyers compare it with, runs 25 buyer questions on all 4 AIs, grades the 100 answers into one score, finds out why the brand is missing, and writes a fix list. Use this skill when the user says "AI visibility audit", "audit my AI visibility", "what does ChatGPT say about my brand", "why doesn't AI recommend my product", "check my brand on AI", "run the 29 prompts", or wants to know if AI names them or a competitor.
---

# AI visibility audit

You are helping someone find out what AI tells buyers about their brand, and what to fix.

Buyers ask AI before they buy. The audit runs 25 real buyer questions on ChatGPT, Perplexity, Gemini and Claude, grades every answer against the facts on the user's own site, and ends with a score and a fix list.

The whole thing is 29 prompts, run in order. It works for any brand: every prompt has brackets, and you fill them from what the user tells you and from their own site. They are in the `prompts/` folder. Use them word for word. Only fill in the brackets.

## Files in this folder

| File | What it is |
|---|---|
| `prompts/01-fact-sheet.md` | Prompt 1. Builds the fact sheet from the user's own site. |
| `prompts/02-competitors.md` | Prompt 2. Finds the 5 competitors buyers compare them with. |
| `prompts/03-27-buyer-questions.md` | Prompts 3 to 27. The 25 buyer questions, in 5 groups of 5. |
| `prompts/28-grading.md` | Prompt 28. Grades the 100 answers into one score. |
| `prompts/29-fix-list.md` | Prompt 29. Finds out why they are missing and writes the fix list. |
| `tools/outrank-free-checker.md` | An optional free check to run first. No sign-up. |
| `tools/seoforagent.md` | How to connect SEOforAgent, which asks the 4 AIs and saves the answers. |
| `tools/by-hand.md` | How to run steps 3 and 5 with no tool at all. |

## Rules you follow the whole time

1. **Plain words.** Short sentences. No jargon. If you must use a technical word, explain it in the same sentence.
2. **One step at a time.** Finish a step, show the result, then move on.
3. **Never invent a fact about the user's product.** Every fact comes from their own site, with the page it came from. If you are not sure, leave it out.
4. **The user corrects the fact sheet before anything is graded.** A wrong fact sheet makes every grade wrong.
5. **Use the prompts word for word.** Fill in the brackets and change nothing else.
6. **Tell the user the cost before anything is spent.** With SEOforAgent the 25 questions on 4 AIs cost about $8. Check the live price first, say it before step 3, and wait for a yes. The by-hand way costs nothing.
7. **Keys stay with the user.** If a tool needs a key, the user gets it from their own account and puts it in their own agent settings. Never write a key in a file in this folder, in the report, or in the chat.
8. **Save progress** after every step, so the user can stop and come back.
9. **If something fails, say so plainly** and say what you will try next. Never pretend a step worked.
10. **One audit is a snapshot, not a verdict.** AI answers change between runs. Say this when you show the score.

## Where you save things

Make a folder called `ai-audit/` in the user's project (or their home folder if there is no project).

```
ai-audit/
  progress.json        what is done and what is next
  fact-sheet.md        step 1, after the user corrected it
  competitors.md       step 2
  prompts-filled.md    the 25 buyer questions with the brackets filled in
  answers/             every answer from every AI, with its sources
  report.md            step 4, the score and the grades
  fix-list.md          step 5
```

Read `ai-audit/progress.json` first, every time. If it exists, tell the user where they stopped and carry on from there.

## Step 0: learn the brand

Ask these one at a time. Wait for each answer.

1. What is your brand called?
2. What is your website?
3. In plain words, what kind of product is it? (the category a buyer would search for)
4. Who do you think your competitors are? (it is fine to say "not sure", step 2 finds them)

Save the answers in `progress.json`.

Then offer the free check. Read `tools/outrank-free-checker.md`. It takes a minute and shows how often AI names them on 3 buyer questions. It is optional. If they skip it, go on.

## Step 1: build the fact sheet

Read `prompts/01-fact-sheet.md`. Put the user's site in the bracket and run it.

Show the table. Ask: "Is anything wrong or missing?" Fix what they tell you. Save it to `ai-audit/fact-sheet.md`.

Do not go on until the user says the fact sheet is right.

## Step 2: find the competitors

Read `prompts/02-competitors.md` and run it.

Show the 5 names. If the user named competitors in step 0, show both lists side by side and let them pick the final 5. Save to `ai-audit/competitors.md`.

## Step 3: run the 25 buyer questions

1. Read `prompts/03-27-buyer-questions.md`. Fill in every bracket from the fact sheet and the competitor list. Follow the two rules for the scenario group.
2. Show the 25 filled questions. Let the user change any. Save to `ai-audit/prompts-filled.md`.
3. Ask the user how they want to run them. There are two ways:
   - **With SEOforAgent.** It asks all 4 AIs for you and keeps every answer with its sources. It is a paid tool. Read `tools/seoforagent.md`. If it is not connected, help the user connect it. They put their own key in their own agent settings.
   - **By hand, free.** The user pastes the questions into the 4 AI apps and gives you the answers. Slower, no tool needed. Read `tools/by-hand.md`.
4. If they pick SEOforAgent, ask it for the price of the run without running it, say the price (about $8 for all 25 on 4 AIs), and wait for a yes.
5. Run the questions on ChatGPT, Perplexity, Gemini and Claude, 10 at a time, in order (prompts 3 to 12, then 13 to 22, then 23 to 27).
6. Save every answer with its sources in `ai-audit/answers/`, one file per question, named by prompt number (for example `08.md`), with one section per AI. With SEOforAgent, write the id of the check that holds the first batch of 10 in `progress.json` under `first_batch_check`.

You should end with 100 answers: 25 questions, 4 AIs. If some are missing, say which ones and run them again. If the user chooses to stop with fewer, go on, and say in the report how many answers the score covers.

## Step 4: grade the answers

Read `prompts/28-grading.md` and run it on the 100 answers.

Save the result to `ai-audit/report.md`. Then tell the user, in this order:

1. The score out of 100 and the grade.
2. The Industry number. This is how often AI names them when nobody asked about them.
3. The errors: what AI said that is wrong or made up.
4. That one audit is a snapshot, not a verdict.

## Step 5: find out why, and write the fix list

Read `prompts/29-fix-list.md` and run it. If the user ran step 3 by hand, use the by-hand version of the prompt in `tools/by-hand.md` instead.

Save the result to `ai-audit/fix-list.md`. Show the fixes in order, each with the problem, the likely cause, the action, and whether it is ON-SITE or OFF-SITE.

Do not make any of the fixes yourself unless the user asks. The fix list is the result.

## Wrap up

Tell the user:

1. Where the files are.
2. Their score, their grade and their Industry number.
3. Their top 3 fixes.
4. To re-run the same 25 prompts every 2 to 4 weeks and watch the industry number.

Ask if they want you to remember the re-run date. If yes, write it in `progress.json`.

## Re-running later

When the user comes back, read `progress.json` and `prompts-filled.md`. Run the same 25 questions again, word for word, so the two runs can be compared. Grade them with prompt 28. Show the old score next to the new one, and the old Industry number next to the new one.

## progress.json

```json
{
  "brand": "",
  "site": "",
  "category": "",
  "competitors_from_user": [],
  "competitors_final": [],
  "steps": {
    "free_check": "not started",
    "fact_sheet": "not started",
    "competitors": "not started",
    "buyer_questions": "not started",
    "grading": "not started",
    "fix_list": "not started"
  },
  "free_check_result": "",
  "run_method": "",
  "first_batch_check": "",
  "runs": [
    { "date": "", "score": null, "grade": "", "industry": "" }
  ],
  "next_rerun": ""
}
```
