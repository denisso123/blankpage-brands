# Brief: A guide to keeping a food diary for bloating

- Keys: idea:new-page:food diary for bloating
- Path: /guides/food-diary-for-bloating/
- Type: guide (but see "What to check": the guide rules refuse this topic today, so it may need to be a site page)
- Verdict:
- Reason:

Answer with build, change (say what in Reason) or drop (Reason needed), then merge.

Written by hand on 21 Dec 2026 from the research the follow-ups runs bought on 17 Dec (pull requests 15 and 17, closed without merging). No new paid calls: $0 and 0 Ahrefs units this time. This line is no longer in triage.md (the audit rerun on Ahrefs numbers on 17 Dec did not list it again), which is why no follow-ups run wrote this brief. denis approved the page on 17 Dec.

## Searches

| Search | Volume | Traffic potential | Difficulty | CPC | Source |
| --- | --- | --- | --- | --- | --- |
| food diary for bloating | no data | no data | no data | no data | Ahrefs, 17 Dec 2026 |
| food and symptom diary | no impressions | not shown | not shown | not shown | Search Console, 7 days to 16 Dec 2026 |

Ahrefs has no volume for this search and found no variants (keyword_ideas, 17 Dec 2026). The first triage line said 27,100 a month, from Google Ads volumes, which group close searches together; denis reopened it on 17 Dec for exactly that reason. Ahrefs gives the same IBS search 30 a month against 6,600 on its line, so the 27,100 is very likely far too high. Treat demand as unknown and probably small.

"food and symptom diary" is a tracked search; the site had no impressions for it in the week to 16 Dec (and none the week before). Settle has no page on the topic, so that is expected, not a sign.

## Why one page

Not shown either way. The Ahrefs overlap check had no data for this search, so it could not compare it with "food diary for ibs" (Ahrefs serp_overlap, 17 Dec 2026). A rough check on the two top 10s (DataForSEO, 17 Dec 2026): they share two sites (bupa.co.uk and essentialsofibs.com), with a different Bupa page for each. The IBS results are mostly IBS diaries from patient groups; the bloating results are general food and symptom records. Weak evidence for two pages, and the demand above is weak for both, so one page that covers both is the cheaper bet (see the IBS brief).

## What the searcher wants

A diary they can use today. Top 10 (DataForSEO, 17 Dec 2026):
- Printable records from clinics: Stanford Health Care "Food/GI Symptoms Record" (1st), World Gastroenterology "Digestive Health Food Diary" (2nd), Gippsland Gastro "Seven day food & symptom diary" (8th), Essentials of IBS "Patient diary" (10th).
- Guides: Bupa "Feel unwell after eating? Try our food and symptom diary" (3rd), Gas-X on keeping a food journal (9th).
- Apps: mySymptoms' home page (4th) and a Healthify page about mySymptoms (6th).
- Forums: Reddit (5th) and Facebook (7th).

So: a template to print, or an app, plus a little on how to keep it. An app home page ranks 4th, so an app's page can place here.

## Questions people ask

People Also Ask (DataForSEO, 17 Dec 2026): What foods flush out bloating? What are the downsides of using a food diary? What is the best meal plan for bloating? What foods to eat to cure bloating? Google showed no AI Overview for the search.

Asked "Which app helps me find out which foods trigger my bloating?" three times on each of four engines (DataForSEO ai_answers, 17 Dec 2026): Settle was named in none of the 10 answers that came back. Cited most: monashfodmap.com (4), play.google.com (3), tract.health (3), apps.apple.com (2). ChatGPT put mySymptoms first.

Only "downsides of a food diary" is a question Settle can answer. The other three ask for cures and meal plans, which is advice Settle never gives.

## What the top pages cover and miss

Not read. Ahrefs outlines had nothing for this search (17 Dec 2026), and the pages were not bought again. From the titles: the clinic pages are forms with little explanation, and Bupa and Gas-X explain why a diary is useful. None of the printable forms does the comparing for you; that is the gap an app fills, and the only clear one.

## What only Settle can show

- The diary itself: meals, symptoms and bowel movements on the Bristol stool scale, logging free, on iPhone and iPad, entries on the device with optional sync through the user's own iCloud, no account.
- Possible patterns: Premium compares meals tagged in the 48 hours before a logged symptom and words them as possible links, never a diagnosis.
- Fiber per 100 g for 49 foods, each linked to USDA FoodData Central or the Danish Food Composition Database, which the page can link to.
- Not shown: no printable template, no clinician or dietitian, no study of its own. On trust the clinics win; the edge is only the app.

## What to check before building

- The page type. The guide check in settle-web (`pnpm guides:check`, `src/guides/check.ts`) refuses "bloating", "symptom", "IBS", "health" and "doctor" anywhere in a guide, so this guide cannot pass as written today. Two ways: build it as a site page (like /get-settle/ and /fiber/calculator/: a code change, a new slug and a migration; site pages are held only to the claim words such as cure, treat, diagnose), or change the guide rules for this one topic. Either is a settle-web change for denis.
- Demand. Ahrefs shows none. Decide whether the page is worth it as the page closest to the buyer (adults with bloating) rather than for traffic.
- Whether to offer a printable template. Most top results are one; Settle has none.
- Wording: "possible patterns" and "possible links", never "find your triggers" as a fact, never "cure". Answer the meal-plan and "foods that flush out" questions only by saying Settle shows possible links and gives no advice.
- Facts: iPhone and iPad only, iOS 17 or later, English only. Logging is free; Premium is billed by Apple. Never write a price.
- Rank checks: positions are from 17 Dec 2026; check the top 10 again before writing.
