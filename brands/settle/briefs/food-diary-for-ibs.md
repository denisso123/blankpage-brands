# Brief: A guide to keeping a food diary for IBS

- Keys: idea:new-page:food diary for ibs
- Path: /guides/food-diary-for-ibs/
- Type: guide (but see "What to check": the guide rules refuse this topic today, so it may need to be a site page)
- Verdict:
- Reason:

Answer with build, change (say what in Reason) or drop (Reason needed), then merge.

Written by hand on 21 Dec 2026 from the research the follow-ups runs bought on 17 Dec (pull requests 15 and 17, closed without merging). No new paid calls: $0 and 0 Ahrefs units this time. This line is no longer in triage.md (the audit rerun on Ahrefs numbers on 17 Dec did not list it again), which is why no follow-ups run wrote this brief. denis approved the page on 17 Dec.

## Searches

| Search | Volume | Traffic potential | Difficulty | CPC | Source |
| --- | --- | --- | --- | --- | --- |
| food diary for ibs | 30 | not pulled | 6 | not shown | Ahrefs, 17 Dec 2026 |
| food diary for ibs printable | 10 | not pulled | not shown | $0.00 | Ahrefs, 17 Dec 2026 |
| food diary for ibs template | 10 | not pulled | not shown | $0.00 | Ahrefs, 17 Dec 2026 |
| food diary app for ibs | 10 | not pulled | 12 | $0.90 | Ahrefs, 17 Dec 2026 |
| how to keep a food diary for ibs | 10 | not pulled | not shown | not shown | Ahrefs, 17 Dec 2026 |
| food and symptom diary | no impressions | not shown | not shown | not shown | Search Console, 7 days to 16 Dec 2026 |

About 70 searches a month across all five, by Ahrefs. The first triage line said 6,600 a month for the main search, from Google Ads volumes; denis reopened the line on 17 Dec for that reason, and Ahrefs does not back it up. Traffic potential was not pulled on 17 Dec. Difficulty is low, but so is the prize: this is a small search.

"food diary app for ibs" is the one with a CPC ($0.90): someone pays for that click, so it is the buyer's search, even at 10 a month.

## Why one page

Not shown either way (see the bloating brief: the Ahrefs overlap check had no data for the bloating search, 17 Dec 2026). It is not the same page as the fiber calculator, how much fiber per day or poop tracker app: the overlap check found no shared page or site between this search and those (Ahrefs serp_overlap, 17 Dec 2026).

With 70 searches here and no measured demand for the bloating search, one page that serves both, worded for bloating and IBS alike, is cheaper than two thin ones. That is a judgment, not a measured overlap.

## What the searcher wants

Top 10 (DataForSEO, 17 Dec 2026): Essentials of IBS patient diary (1st), Bupa IBS symptom diary (2nd), Kaiser Permanente "IBS food, stress and symptom diary" (3rd), an Amazon food diary book (4th), a PMC paper on measuring diet and symptoms (5th), About IBS symptom diary (6th), Bowelle's app page (7th), NHS Leicester "Keeping a food diary when you have symptoms of IBS" (8th), IFFGD "Personal daily diary (IBS)" (9th), thecalmandhappygut.com "How to keep an IBS food diary" (10th).

Mostly printable diaries from patient groups and health systems, two how-to guides and one app (Bowelle, 7th; the triage line said 3rd). mySymptoms is not in this top 10.

## Questions people ask

People Also Ask (DataForSEO, 17 Dec 2026): What is the best meal plan for IBS? How to do a food diary for IBS? What are 5 foods to avoid if you have IBS? Is Diary good for IBS?

Google's AI Overview (DataForSEO, 17 Dec 2026): an IBS food diary tracks food and drink alongside symptoms, bowel habits, stress and sleep, to spot patterns over 2 to 4 weeks, and lists what to log each day. It cites aboutibs.org; the other sources were not readable.

Asked "Should I keep a food diary for IBS?" three times on each of four engines (DataForSEO ai_answers, 17 Dec 2026): Settle was named in none of the 10 answers that came back. Cited: essentialsofibs.com (2), monashfodmap.com (2), pmc.ncbi.nlm.nih.gov (2). ChatGPT said yes and listed what to track: food and drink, time, portion size, symptoms and more.

"How to do a food diary" and "what to log" become sections. Meal plans and foods to avoid are advice; Settle does not answer them.

## What the top pages cover and miss

From Ahrefs outlines (17 Dec 2026), 5 pages: Essentials of IBS (a PDF form), About IBS (HTTP 403, not read), Bowelle's home page, a PMC paper (21 words read) and a Kaiser Permanente PDF. Only Bowelle had headings: keep a record of your day, find your triggers, charts, AI meal recognition, bring real data to your appointment, track what matters to you (about 1,244 words; a check, not a target).

Missing: the forms give no how-to and do no comparing. Bowelle sells the app but says "find your triggers", a claim Settle does not make. The how-to guides (NHS Leicester, thecalmandhappygut.com) were not read.

## What only Settle can show

- A diary on the phone: meals, symptoms and bowel movements on the Bristol stool scale, logging free, no account, entries on the device with optional iCloud sync.
- Possible patterns (Premium): meals in the 48 hours before a logged symptom, worded as possible links, never a diagnosis. The 48-hour window answers "how long after eating" plainly, without advice.
- Fiber per 100 g for 49 foods, linked to USDA FoodData Central or the Danish Food Composition Database.
- Not shown: no clinician or dietitian, no study, no printable form. The ranking pages come from patient groups and clinics; Settle's edge is the app only.

## What to check before building

- The page type. The guide check in settle-web refuses "IBS", "symptom", "health" and "doctor" anywhere in a guide (`src/guides/check.ts`, using the food copy's banned list), so this guide cannot pass as written today. Build it as a site page (a code change, a new slug and a migration, like the calculator), or change the guide rules for this topic. Both are settle-web changes for denis.
- One page or two: decide together with the bloating brief.
- Demand: about 70 searches a month by Ahrefs. Worth it only as a page for the buyer, not for volume.
- Wording: possible patterns, never triggers as fact, no diagnosis, no medical review claim. No meal plans, no foods to avoid.
- Facts: iPhone and iPad only, iOS 17 or later, English only. Logging is free; Premium adds the patterns and is billed by Apple. Never write a price.
- Positions are from 17 Dec 2026; check the top 10 again before writing.
