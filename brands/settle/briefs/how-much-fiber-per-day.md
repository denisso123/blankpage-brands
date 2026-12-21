# Brief: How much fiber you need per day

- Keys: idea:new-page:how much fiber per day
- Path: /guides/how-much-fiber-per-day/
- Type: guide (but see "What to check": the site's guide rules keep intake questions out today)
- Verdict:
- Reason:

Answer with build, change (say what in Reason) or drop (Reason needed), then merge.

Written by hand on 21 Dec 2026 from the research the follow-ups runs bought on 17 Dec (pull requests 15 and 17, closed without merging). No new paid calls: $0 and 0 Ahrefs units this time. This line is no longer in triage.md (the audit rerun on Ahrefs numbers on 17 Dec did not list it again), which is why no follow-ups run wrote this brief. denis approved the page on 17 Dec.

## Searches

| Search | Volume | Traffic potential | Difficulty | CPC | Source |
| --- | --- | --- | --- | --- | --- |
| how much fiber per day | 39,000 | not pulled | 5 | $0.03 | Ahrefs, 17 Dec 2026 |
| how much soluble fiber per day | 1,500 | not pulled | 36 | $0.03 | Ahrefs, 17 Dec 2026 |
| how much fiber per day for a woman | 1,100 | not pulled | 56 | $0.03 | Ahrefs, 17 Dec 2026 |
| how much dietary fiber per day | 600 | not pulled | 50 | $0.03 | Ahrefs, 17 Dec 2026 |
| how much insoluble fiber per day | 500 | not pulled | 22 | $0.04 | Ahrefs, 17 Dec 2026 |
| how much fiber per day to lose weight | 2,200 | not pulled | 46 | $0.03 | Ahrefs, 17 Dec 2026 |
| how much fiber per day | no impressions | not shown | not shown | not shown | Search Console, 7 days to 16 Dec 2026 |

The biggest fiber search by far. The first triage line said 60,500 and difficulty 26 (Google Ads volumes); Ahrefs says 39,000 and 5. Traffic potential was not pulled on 17 Dec, and for a question this short Google often answers on the results page, so the visits a page can win will be a lot lower than 39,000. Check traffic potential before building if the size decides it.

"how much fiber per day" is a tracked search; the site had no impressions for it in the week to 16 Dec, nor the week before. The fiber calculator went live on 18 Dec, after that window.

Leave "to lose weight" out: it is weight advice.

## Why one page

One page, separate from the calculator. The overlap check found no shared page and no shared site between this search's top 10 and "fiber calculator" (Ahrefs serp_overlap, 17 Dec 2026): Google wants an explainer here and a tool there. The soluble, insoluble and "for a woman" searches are the same question with one more word; their overlap was not checked, so treat them as likely sections of this page, not shown.

## What the searcher wants

A number, from someone they trust. Top 10 (DataForSEO, 17 Dec 2026): Mayo Clinic "Chart of high-fiber foods" (1st), eatright.org (2nd), Dartmouth Health (3rd), OSF Healthcare (4th), UC Davis (5th), UNC Health (6th), UCSF Health (7th), a Mayo Clinic Minute video (8th), Benefiber (9th), Harvard Health (10th). Nine are hospitals, universities and dietitian groups; one sells a supplement. No tool and no app.

## Questions people ask

People Also Ask (DataForSEO, 17 Dec 2026): How can I hit 25 g of fiber a day? What does 30 g of fiber look like in a day? What is the highest fiber food? Is 1 apple a day enough fiber?

Google's AI Overview (DataForSEO, 17 Dec 2026): most adults need 25 to 38 g a day, about 14 g per 1,000 calories, citing Mayo Clinic.

Asked "How much fiber should I eat a day?" three times on each of four engines (DataForSEO ai_answers, 17 Dec 2026): Settle was named in no answer. Cited: mayoclinic.org (5), ccsmed.com (4), dartmouth-health.org (4), harvardhealth.org (4), eatright.org (3), healthy.ucdavis.edu (3), osfhealthcare.org (3), youtube.com (3), dietaryguidelines.gov (2).

"What 25 g looks like" and "Is 1 apple enough" are the questions only food numbers can answer: they become sections, using the site's own foods. "How can I hit 25 g" is advice and stays out.

## What the top pages cover and miss

From Ahrefs outlines (17 Dec 2026), 5 pages, 3 readable:
- OSF Healthcare (998 words): what fiber is, how much you need, high fiber foods, supplements, benefits, how much is too much.
- Dartmouth Health (1,058 words): why we fall short, why it matters, soluble and insoluble, how to eat more.
- Benefiber (1,440 words): what fiber is, how much, signs of too little, "fibermaxxing"; sells a product.
- Mayo Clinic and UC Davis: HTTP 403, not read.

Shared: what fiber is, the number, foods and tips. About 1,000 to 1,450 words, a check, not a target. Missing: per-food amounts with a named, linked source, and a way to add up what you ate.

## What only Settle can show

- The number, from the same source the calculator already uses: the Institute of Medicine's Dietary Reference Intakes, 14 g per 1,000 calories; women 25 g and men 38 g at 19 to 50, women 21 g and men 30 g at 51 and older (nap.edu/read/11537/chapter/11, already in settle-web `src/fiber/calculator.ts`).
- What that looks like in real food: fiber per 100 g and per portion for 49 foods, each linked to USDA FoodData Central or the Danish Food Composition Database, plus the soluble and insoluble lists.
- The fiber calculator at /fiber/calculator/ (live since 18 Dec): add up a day's foods and read the total against those amounts.
- Not a differentiator: the number itself. Every page above gives it.

## What to check before building

- The site's own rule. settle-web's guide rules say intake questions ("how much fiber do I need a day") stay out of guides until a registered dietitian writes them (`content/guides/README.md`), and the guide check refuses "daily intake", "recommended", "health" and "you should". So a guide at this path cannot ship as the rules stand. Ways through, each denis's call:
  - a site page that states the reference amounts with their source, held to the same wording as the calculator (a reference to read a total against, never a goal for the reader);
  - an answer section on the calculator page instead of a new page (cheaper, but the overlap check says Google wants an explainer here, so it may not rank for this search);
  - wait for a dietitian.
- Trust: the top 10 is hospitals and universities, and Settle has no clinician or dietitian. Do not imply one. Expect a slow climb.
- No advice: no "eat more fiber", no "too much fiber" warnings, nothing for gut conditions. State the reference amounts with their source and stop.
- Links: the soluble and insoluble lists, the fiber explorer and the calculator should link to the page, and it to them.
- Positions are from 17 Dec 2026; check the top 10 again before writing.
