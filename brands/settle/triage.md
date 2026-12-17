# Triage: settle

Last written by the onboarding audit (run 50042775929) on 2026-12-17. Give each line under "To decide" a verdict and merge this pull request; the next night's run applies it.

- **do**: the loop works it, in its own order, up to 5 lines a run.
- **dismiss**: never suggested again. Reason needed.
- **later**: set aside, back on its own after 90 days. Reason optional.

Leave a line blank to decide it later. Lines under "Decided" are the record: change one there only to correct it.

## To decide

### 1. Authors page kept out of Google on purpose (1 job)

- Step: unblock
- Pages: 1, such as /authors/
- Evidence: /authors/: medium, Meta robots noindex; crawl of 2026-12-17
- Thinker: dismiss. The site's own rule says /authors/ is noindex until a second person has a published profile (site/src/editorial/seo.ts, authorsIndexSeo: indexable only when two or more people). Today there is one author, so the live page correctly says noindex, follow and Google has no record of it. Only one page is affected, so it does not need a crawl: by_design pattern; the rule lifts itself when a second profile is published.
- Verdict: later
- Reason: To do (owner denis, who TBD): create a second author profile in Payload. The page lifts its own noindex once it is published, so nothing else is needed. Later, not do, so this line does not hold the loop on unblock.
- Key: crawl:noindex:/authors
- Jobs: fdeaced1

### 2. Popcorn page: win clicks for 'fiber in a bag of popcorn' (3 jobs)

- Step: improve
- Pages: 1, such as /foods/popcorn/
- Evidence: "how much fiber in a bag of popcorn" on /foods/popcorn/: position 8.5, 49 impressions, 0 clicks, CTR 0% against 1.5% expected / "how much fiber is in a bag of popcorn" on /foods/popcorn/: position 9.3, 39 impressions, 0 clicks, CTR 0% against 1.5% expected / "fiber in bag of popcorn" on /foods/popc…
- Thinker: do. 269 views in 4 weeks, 0 clicks. The three main searches are all about a bag of popcorn and the page sits at position 8 to 10. The page already has the bag answer, but only in the lower question list; the title and description talk about 'amounts by preparation' and 'single serving bags', and the opening says nothing about a whole bag.
- Fix: Put the bag answer in the title and description (for example 'Fiber in a bag of popcorn: 3.2 g small, 6.5 g medium, 9.7 g large') and add one opening sentence with the bag sizes. Numbers are already on the page (USDA). Edit in Payload (page copy), no code change.
- Route: content
- Verdict: do
- Reason: 
- Key: page:https://settleyourgut.com/foods/popcorn/
- Jobs: 4d7227e1, 866fa7b7, a361c69d

### 3. Cucumber page: 'cucumber with skin' search (1 job)

- Step: improve
- Pages: 1, such as /foods/cucumber/
- Evidence: "how much fiber in cucumber with skin" on /foods/cucumber/: position 10.3, 11 impressions, 0 clicks, CTR 0%
- Thinker: later. Only 11 views in 4 weeks at position 10, no clicks. The page already says the numbers are for cucumber with the peel (0.5 g per 100 g), so there is little to add. A tiny search; not worth a release slot in the next three months. Revisit if views grow.
- Verdict: later
- Reason: 
- Key: page:https://settleyourgut.com/foods/cucumber/
- Jobs: 2c1757c0

### 4. Potato page: 'baked potato without skin' search (1 job)

- Step: improve
- Pages: 1, such as /foods/potato/
- Evidence: "how much fiber in a baked potato without skin" on /foods/potato/: position 10.1, 10 impressions, 0 clicks, CTR 0%
- Thinker: later. 10 views in 4 weeks at position 10, no clicks. The page already has the no-skin number (1.5 g per 100 g, 0.9 g in half a cup). Too small to act on now. Revisit with the next batch of food page edits.
- Verdict: later
- Reason: 
- Key: page:https://settleyourgut.com/foods/potato/
- Jobs: 286dd48c

### 5. A guide to keeping a food diary for bloating

- Step: new pages
- Idea: new-page
- Suggestion: food diary for bloating
- Path: /guides/food-diary-for-bloating/
- Evidence: 27,100 searches a month, difficulty 12 of 100, no CPC given. mySymptoms ranks 4th for it with its home page. The site has no page on it. Free check of the site's own pages: no match. The results page was not read for this search, so the kind of page that ranks is unchecked.
- Thinker: do. This is the buyer: adults with bloating hunting for trigger foods. A guide that explains what to log and links to the app is the closest page to the app's job. Never medical advice, per the context.
- Verdict: do
- Reason: denis wants to see the brief before work starts
- Follow-up: brief waits for your verdict (briefs/food-diary-for-bloating.md)
- Key: idea:new-page:food diary for bloating

### 6. A guide to keeping a food diary for IBS

- Step: new pages
- Idea: new-page
- Suggestion: food diary for ibs
- Path: /guides/food-diary-for-ibs/
- Evidence: 6,600 searches a month, difficulty 5 of 100, CPC $1.14. Bowelle ranks 3rd and mySymptoms 14th to 17th. No page on the site. Likely the same results as the bloating search, so check with the serp overlap before building two pages.
- Thinker: do. Very easy to rank for and the CPC shows buyers. If the results match the bloating search, build one guide and cover both.
- Verdict: do
- Reason: denis wants to see the brief before work starts
- Follow-up: brief waits for your verdict (briefs/food-diary-for-ibs.md)
- Key: idea:new-page:food diary for ibs

### 7. A fiber calculator: how much fiber you need and how much you ate

- Step: new pages
- Idea: new-page
- Suggestion: fiber calculator
- Path: /fiber/calculator/
- Evidence: 2,900 searches a month, difficulty 0, CPC $1.69; 'fiber intake calculator' adds 480. Google's AI answer for it points to Omni and other calculator tools, so tools are what ranks. The site has no calculator.
- Thinker: do. A tool on a fiber reference site, using the food numbers the site already has. It reaches people tracking fiber, who are close to the app's buyers. Note /fiber/compare/ is noindex by design; this page must be indexable.
- Verdict: do
- Reason: denis wants to see the brief before work starts
- Follow-up: brief waits for your verdict (briefs/calculator.md)
- Key: idea:new-page:fiber calculator

### 8. How much fiber you need per day

- Step: new pages
- Idea: new-page
- Suggestion: how much fiber per day
- Path: /guides/how-much-fiber-per-day/
- Evidence: 60,500 searches a month, difficulty 26, CPC $0.62. Google's AI answer cites Mayo Clinic, Harvard Health and Dartmouth. No such page on the site.
- Thinker: do. Largest fiber search by far and the site already holds food data to back it. Quote the public guideline (about 25 to 38 g) with the source; no medical claims. Competes with big health sites, so expect a slower climb.
- Verdict: do
- Reason: denis wants to see the brief before work starts
- Follow-up: brief waits for your verdict (briefs/how-much-fiber-per-day.md)
- Key: idea:new-page:how much fiber per day

### 9. The Bristol stool chart explained, with a way to log it

- Step: new pages
- Idea: new-page
- Suggestion: bristol stool chart
- Path: /guides/bristol-stool-chart/
- Evidence: 135,000 searches a month, difficulty 40, CPC $0.05. The page one results and Google's AI answer are Cleveland Clinic, Stanford, GoodRx and other clinics. No page on the site.
- Thinker: later. Huge volume and the app logs this scale, but the results are clinics and the site must not give medical advice or claim review. Winning is a stretch for a new site. Do it after the first four pages, as a plain explainer that stays on the scale and leaves meaning to a doctor.
- Verdict: dismiss
- Reason: denis, 17 Dec
- Key: idea:new-page:bristol stool chart

### 10. A page for people looking for a poop tracker app

- Step: new pages
- Idea: new-page
- Suggestion: poop tracker app
- Path: /get-settle/poop-tracker/
- Evidence: 1,000 searches a month, difficulty 34, CPC $2.25, buying intent. Plop ranks 4th to 5th with its home page; Bowelle 18th for 'bowel movement tracker'. The site has no such page.
- Thinker: do. Highest buying intent of all, and the app is exactly this. Lead with the Bristol scale log and privacy (data stays on the phone). Fits the conversion goal.
- Verdict: do
- Reason: denis wants to see the brief before work starts
- Follow-up: brief waits for your verdict (briefs/poop-tracker.md)
- Key: idea:new-page:poop tracker app

### 11. Settle is named in ChatGPT answers but almost never in Google's AI Overviews

- Step: other
- Idea: ai
- Suggestion: AI Overviews rarely name Settle
- Evidence: DataForSEO counts: ChatGPT 66 answers cite settleyourgut.com (cara.care 64, mySymptoms 3, Bowelle 3). AI Overviews: 1 for Settle against 887 for cara.care, 52 mySymptoms, 27 Bowelle. The questions that cite cara.care are mostly medical (gastritis, pregnancy symptoms), not the buyer's. Only 11 of 12…
- Thinker: do. The pages above (food diary, per day, calculator) are the way into AI Overviews. No separate work; recheck after they are live.
- Verdict: do
- Reason: 
- Follow-up: recheck 28 days after the new pages are live (5 to go)
- Key: idea:ai:ai overviews rarely name settle

### 12. Best food and symptom tracker apps list that links all three rivals

- Step: links
- Idea: link
- Suggestion: https://www.tract.health/compare/food-symptom-tracker-apps
- Evidence: Links mySymptoms, Bowelle and Cara Care, followable, domain rank 27.
- Thinker: do. A list of apps Settle fits. Ask for a listing; the app is iPhone only and private, say that.
- Verdict: do
- Reason: 
- Follow-up: draft waits for you to send (outreach/tract-health-food-symptom-tracker-apps.md)
- Key: idea:link:https://www.tract.health/compare/food-symptom-tracker-apps

### 13. Best gut health apps 2026 comparison linking all three rivals

- Step: links
- Idea: link
- Suggestion: https://guttrace.com/blog/best-gut-health-apps-2026
- Evidence: Links all three; the link is not followable (domain rank 26).
- Thinker: later. The link would not pass authority. Worth it only as a mention that AI answers may read.
- Verdict: do
- Reason: 
- Follow-up: draft waits for you to send (outreach/guttrace-com-best-gut-health-apps-2026.md)
- Key: idea:link:https://guttrace.com/blog/best-gut-health-apps-2026

### 14. IBS apps comparison linking two rivals

- Step: links
- Idea: link
- Suggestion: https://www.nervahealth.com/compare/ibs-apps
- Evidence: Links two rivals, followable, domain rank 39.
- Thinker: do. Direct fit: IBS tracker apps, the target search.
- Verdict: do
- Reason: 
- Follow-up: draft waits for you to send (outreach/nervahealth-com-ibs-apps.md)
- Key: idea:link:https://www.nervahealth.com/compare/ibs-apps

### 15. Best IBS apps list linking two rivals

- Step: links
- Idea: link
- Suggestion: https://www.appswerecommend.com/best-ibs-apps
- Evidence: Links two rivals, domain rank 47, not followable.
- Thinker: later. Not followable; lower value.
- Verdict: do
- Reason: 
- Follow-up: draft waits for you to send (outreach/appswerecommend-com-best-ibs-apps.md)
- Key: idea:link:https://www.appswerecommend.com/best-ibs-apps

### 16. A trade article on IBS digital tools naming all three rivals

- Step: links
- Idea: link
- Suggestion: https://www.gastroenterologyadvisor.com/features/ibs-management-how-far-have-we-come-with-digital-tools/
- Evidence: Links all three, followable, domain rank 58; the strongest page on the list.
- Thinker: later. An editor-run site; it needs real data or a press angle. Settle has no study yet, so wait until it has something to show.
- Verdict: later
- Reason: 
- Key: idea:link:https://www.gastroenterologyadvisor.com/features/ibs-management-how-far-have-we-come-with-digital-tools/

## Decided

Nothing decided yet.
