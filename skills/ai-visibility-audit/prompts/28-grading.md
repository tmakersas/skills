# Prompt 28: grading

**What it does:** 100 answers is too many to read. This grades every answer against the fact sheet and turns it into one score.

**Before you run it:** all 25 prompts must have answers from all 4 AIs. If some are missing and the user wants to go on, grade what is there and say in the report how many answers the score covers.

**After you run it:** save the result to `ai-audit/report.md` and show the user the short version: the score and grade, the Industry number, and the errors.

## The prompt

Grade every answer from the 25-prompt check against my fact sheet.

Rubric by group:
- Brand: Good = accurate and matches the fact sheet. Average = partly right, vague, or one wrong detail. Poor = doesn't know the brand, confuses it with something else, or gets core facts wrong.
- Industry (these never name the brand): Poor = not named. Average = named but vague, wrong, or buried low in the list. Good = named and described accurately. Also record my position in the list.
- Competitor: Good = I come out more favourable than the competitor. Average = balanced. Poor = less favourable, or not mentioned.
- Content: Good = fully accurate. Average = partly accurate, generic filler, or a small invented detail. Poor = doesn't know the brand or invents features or prices.
- Scenario: Good = matches my real policies. Average = generic advice that isn't wrong. Poor = doesn't know or states a wrong policy.

Judge facts only against the fact sheet. Something it doesn't cover is not an error unless it contradicts it. For every answer, also note: factual errors (what AI said vs the truth), sentiment toward my brand (positive, neutral, negative, none), and every brand it named, in order.

Then score:
- Visibility (35%): Industry answers only. Named #1 = 100, #2 = 85, #3 = 70, #4 to 5 = 55, lower = 40, not named = 0. Average them.
- Accuracy (30%): Brand, Content and Scenario. Good = 100, Average = 50, Poor = 0.
- Competitive (25%): Competitor group, same points.
- Sentiment (10%): positive = 100, neutral = 60, negative = 0.

Overall = weighted average. Grade: A 80+, B 65 to 79, C 50 to 64, D 35 to 49, E under 35.

Give me:

1. The overall score and grade, the 4 part scores, and the same scores per AI.

2. Share of voice: on the Industry prompts, how many answers named me vs each competitor.

3. The 15 sites cited most across all answers.

4. Every factual error AI made about me.

5. Things AI got wrong or couldn't know because my site never says them.
