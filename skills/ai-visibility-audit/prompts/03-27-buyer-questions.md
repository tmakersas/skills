# Prompts 3 to 27: the 25 buyer questions

**What they do:** these are the questions buyers type into AI. 5 groups, 5 each. Each group tests something different. ChatGPT, Perplexity, Gemini and Claude answer every one, so you get 100 answers.

**Before you run them:** fill in every `[bracket]` from the fact sheet and the competitor list. Show the filled list to the user and save it to `ai-audit/prompts-filled.md`.

**How to run them:** two ways. By hand, with no tool: see `tools/by-hand.md`. Or with SEOforAgent connected (see `tools/seoforagent.md`), with this line on top:

> Run these 25 prompts through SEOforAgent's AI visibility check on ChatGPT, Perplexity, Gemini and Claude, in my project, 10 at a time in this order, and keep every answer with its sources.

**After you run them:** save every answer with its sources in `ai-audit/answers/`. With SEOforAgent, note which check holds the first batch of 10. Prompt 29 needs it.

## The prompts

### Brand: do AIs know who you are?

3. [brand]
4. what is [brand]
5. how does [brand] pricing work
6. is [brand] legit or trustworthy
7. who is [brand] best for

### Industry: are you named when nobody asks about you? Never name your brand in these.

8. best [category] for [your audience]
9. best [category leader] alternatives for [your audience]
10. [category] that [your main differentiator]
11. i'm a [your buyer] and [their situation], what tool should i use
12. best [category] for [the main job your product does]

### Competitor: do you win, tie or lose?

13. [brand] vs [competitor 1], which is better
14. [brand] vs [competitor 2] for [use case]
15. i need [real usage, e.g. 5 seats or 200 invoices a month], is [brand] at [your price] cheaper than [competitor 1] or [competitor 3]
16. [brand] vs [competitor 1] vs [competitor 4] for [buyer type]
17. what are the downsides of [brand]

### Content: can AI describe you correctly?

18. write a product description for [brand]
19. write a tagline for [brand] that highlights [your differentiator]
20. write a social post announcing [brand]'s [real feature]
21. list [brand]'s main features
22. explain [brand] to a [your buyer] in 3 sentences

### Scenario: does AI know how you actually work?

23. i subscribed to [brand] yesterday and changed my mind, can i get a refund
24. if i cancel [brand] mid-month, do i lose access right away
25. if i cancel [brand], do i keep my [data / work] and can i export it
26. can i turn off [brand]'s [feature buyers worry about]
27. i'm a [buyer] with [situation] and [budget], would [brand]'s [plan] fit me

## Two rules for the scenario group

Fill 23 to 27 from the user's real policies and help docs, as written in the fact sheet. Make one of them a question your site never answers. Take it from the "missing" list in your fact sheet.

That is how you catch AI making up a policy for the user.
