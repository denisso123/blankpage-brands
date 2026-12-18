# Brief: A fiber calculator (daily fiber from the site's own food numbers)

- Keys: idea:new-page:fiber calculator
- Path: /fiber/calculator/
- Type: tool (a new tool page beside the fiber lists under /fiber/)
- Verdict: build
- Reason: denis, 18 Dec (PR 29 comment). Build on top of the existing /fiber/compare/ tool (earlier decision); bare page indexable, tool states noindex.

Answer with build, change (say what in Reason) or drop (Reason needed), then merge.

## Searches

| Search | Volume | Traffic potential | Difficulty | CPC | Source |
| --- | --- | --- | --- | --- | --- |
| fiber calculator | 2,800 | 600 | 2 | $0.80 | Ahrefs, 18 Dec 2026 |
| fiber intake calculator | 300 | 600 | 4 | $0.70 | Ahrefs, 18 Dec 2026 |
| daily fiber calculator | 100 | 500 | 2 | $0.70 | Ahrefs, 18 Dec 2026 |
| how much fiber do i need calculator | 40 | 500 | 1 | not shown | Ahrefs, 18 Dec 2026 |
| how much fiber per day calculator | 40 | 200 | 2 | not shown | Ahrefs, 18 Dec 2026 |

The same numbers as the triage line, now on the day of this brief. Traffic potential is the lead figure: the top page for these searches gets about 600 visits a month in total, so that is the realistic size, not the 2,800 volume. Difficulty is low (1 to 4). No Search Console impressions for these searches were given with the line.

## Why one page

The triage line already records that "fiber intake calculator" and "how much fiber per day calculator" share 4 to 6 of their top 10 pages with "fiber calculator" (Ahrefs serp_overlap, 17 Dec 2026). Only one brief was due this run, so I did not run the overlap again. "daily fiber calculator" and "how much fiber do i need calculator" are the same question worded differently; I did not check their overlap, so treat them as likely, not shown, to belong on the same page.

## What the searcher wants

A tool. On Google's top 10 for "fiber calculator" (DataForSEO, 18 Dec 2026), the results are calculator pages: Omni Calculator, NeuroFiber, GlobalRPH, Coachway, Tate & Lyle, a weight-loss clinic's tool, Everyday Health and Lose It (the last is a guide with a number), plus a Nutricost calculator. The searcher wants a number for themselves fast, and then what it means.

Two kinds of calculator rank: a target (age, sex, calories gives a daily goal, the Omni and Coachway kind) and a tally (add up the fiber in foods you ate, the GlobalRPH kind). Nobody on that page one is both from sourced food data.

## Questions people ask

From Google's People Also Ask for "fiber calculator" (DataForSEO, 18 Dec 2026):
- How do I calculate how much fiber I need?
- What does 25 g of fiber look like in a day?
- Is 40 g of fiber a day too much?
- Is 2 bananas a day enough fiber?

Google's AI Overview for the search (DataForSEO, 18 Dec 2026) gives about 14 g per 1,000 calories (roughly 22 to 34 g a day), an age and sex baseline, and a food-by-food tally. It names Omni Calculator, NeuroFiber, Coachway and GlobalRPH as sources. It also tells people with IBS to raise fiber gradually; Settle must not give that kind of advice (see "What to check").

Asked "How much fiber should I eat a day and is there a fiber calculator" three times each (DataForSEO ai_answers, 18 Dec 2026): ChatGPT, Gemini and Google AI Mode answered all three times and none named settleyourgut.com. The sites cited most were mayoclinic.org and omnicalculator.com (5 answers each), then alma.food, medlineplus.gov, nutrition.va.gov, platelens.app and pmc.ncbi.nlm.nih.gov (2 each). The searches ChatGPT ran were about the recommended daily intake by age and sex, 14 g per 1,000 calories, and "fiber calculator". These become sections or answers on the page, not pages.

## What the top pages cover and miss

From the pages I could read (Ahrefs outlines, 18 Dec 2026; 4 of 5 were readable, GlobalRPH returned HTTP 403, and the clinic page showed only its cookie text, 226 words):
- Shared: the calculator first, then a short explainer ("what is fiber", "how to calculate", foods high in fiber), then FAQs. Omni runs 2,051 words, Coachway 2,401, Tate & Lyle 1,279. This is a check, not a target.
- Missing: they use rules of thumb or a label-style tally, not per-food numbers with a named source. None links the result to a food diary.

## What only Settle can show

- The site's own food numbers: fiber per 100 g for 49 foods from USDA FoodData Central and the Danish Food Composition Database, each linked to its source. A calculator that adds up what you ate from those sourced numbers is something the top pages do not do.
- The next step: a way to log meals and symptoms in Settle (iPhone and iPad, logging free), worded as possible patterns, never a diagnosis.
- Not a differentiator: the daily target itself. Every page above gives the same 14 g per 1,000 calories rule; Settle would restate it.

## What to check before building

- The target formula and its source: the 14 g per 1,000 calories rule and the age and sex values should each be linked to a named source before they go on the page. I have not checked them against the primary source.
- Coverage: the tally only works for the 49 foods on the site; people will type foods that are not there. Decide how that shows.
- Rules from the context: Settle never diagnoses, treats or gives medical advice, and no page claims a medical review. No "increase fiber if you have IBS" lines, no "too much fiber" warnings that read as advice; keep the Premium and price wording to the approved facts (never a price).
- Indexing: the triage line needs a person's yes on tool-state rules: states stay noindex, the bare /fiber/calculator/ page is indexable (the site already treats /fiber/compare/ the same way).
- The earlier decision was reopened on 17 Dec because it used Google Ads volumes; these are Ahrefs numbers, and they match what the line already had.
- Fit: the page sits in the fiber reference, the part of the site that reaches people looking up fiber, not the app's core buyer (adults with bloating). Decide whether 600 visits a month of traffic potential is worth the build.
