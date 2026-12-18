# Triage: settle

Last written by the onboarding audit (run 50068789008) on 2026-12-17. Give each line under "To decide" a verdict and merge this pull request; the next night's run applies it.

- **do**: the loop works it, in its own order, up to 5 lines a run.
- **dismiss**: never suggested again. Reason needed.
- **later**: set aside, back on its own after 90 days. Reason optional.

Leave a line blank to decide it later. Lines under "Decided" are the record: change one there only to correct it.

## To decide

### 1. A fiber calculator: how much fiber you eat in a day, from the site's own food numbers

- Step: new pages
- Idea: new-page
- Suggestion: fiber calculator
- Path: /fiber/calculator/
- Evidence: 'fiber calculator' volume 2,800, KD 2, CPC $0.80, traffic potential 600 (Ahrefs, 17 Dec 2026). 'fiber intake calculator' (300, TP 600) and 'how much fiber per day calculator' (40, TP 200) share 4 to 6 of their top 10 pages with it, so one page covers all three (Ahrefs serp_overlap, 17 Dec 2026). Th…
- Thinker: do. People who count fiber are the app's likely buyers, and the site already holds 49 foods with sourced amounts a calculator can use. Needs a person's yes on the tool state rules: tool states stay noindex, the bare /fiber/calculator/ page is indexable.
- Verdict: do
- Reason: Reopened 17 Dec: sized with Google Ads volumes; decide again on Ahrefs numbers (denis)
- Follow-up: brief waits for your verdict (briefs/calculator.md)
- Key: idea:new-page:fiber calculator

### 2. A page that says what Settle is for people comparing food and symptom diary apps

- Step: new pages
- Idea: new-page
- Suggestion: symptom tracker app (and food and symptom tracker app)
- Path: /get-settle/ or a new /compare/ page
- Evidence: 'symptom tracker app' volume 400, KD 27, CPC $1.10, traffic potential 1,400; 'food and symptom tracker app' volume 50, KD 1, CPC $0.70 (Ahrefs, 17 Dec 2026). Competitors earn from these: bearable.app ranks 1 for 'symptom tracker app' (est. 78 visits a month), mysymptoms.net and bowelle.com rank 1 f…
- Thinker: later. This is the money search but the site cannot show proof yet: the business context has no 'Why buyers choose it' section (see question 01). A comparison page built without proof would repeat what the competitors say. Build it after that section is confirmed.
- Verdict: later
- Reason: 
- Key: idea:new-page:symptom tracker app (and food and symptom tracker app)

### 3. A poop tracker page for the Bristol scale diary

- Step: new pages
- Idea: new-page
- Suggestion: poop tracker app
- Path: /poop-tracker/
- Evidence: volume 400, KD 24, CPC $0.40, traffic potential 300 (Ahrefs, 17 Dec 2026). plopdiary.com ranks 1 for it (est. 38 visits a month). Top organic results are App Store and Google Play listings, then plopdiary.com (Ahrefs serp, 17 Dec 2026). 'bristol stool chart' was dismissed by denis on 17 Dec, so a p…
- Thinker: later. App listings fill the top, so a web page is hard to place, and the search sits on the edge of what denis already ruled out. Check again once the App Store listing exists to compare against.
- Verdict: later
- Reason: Reopened 17 Dec: sized with Google Ads volumes; decide again on Ahrefs numbers (denis)
- Key: idea:new-page:poop tracker app

### 4. ChatGPT mentions the site, Google AI Overviews almost never

- Step: other
- Idea: ai
- Suggestion: Settle is named in ChatGPT answers about fiber, but almost not at all in Google AI Overviews
- Evidence: ChatGPT: settleyourgut.com 66 mentions (49% of the four sites compared), cara.care 64 (47%), mysymptoms.net 3, bowelle.com 3. AI Overviews: cara.care 887 (92%), mysymptoms.net 52 (5%), bowelle.com 27 (3%), settleyourgut.com 1 (DataForSEO LLM mentions, 17 Dec 2026, $0.20). Other pages cited beside t…
- Thinker: later. The reference pages are already working in ChatGPT. The gap is Google's AI Overviews, which need the pages to rank first. Re-read after the improve step has run a month.
- Verdict: later
- Reason: 
- Key: idea:ai:settle is named in chatgpt answers about fiber, but almost not at all in google ai overviews

### 5. SaaSHub list of Cara Care alternatives

- Step: links
- Idea: link
- Suggestion: https://www.saashub.com/cara-care-alternatives
- Evidence: Domain rank 79, dofollow, links cara.care and mysymptoms.net, not Settle (DataForSEO link_gap, 17 Dec 2026).
- Thinker: do. A free directory listing is cheap, high rank and fits a new app that has no links yet. Page not read here; check that Settle can be added before asking a person to do it.
- Verdict: do
- Reason: 
- Follow-up: draft waits for you to send (outreach/saashub-com-cara-care-alternatives.md)
- Key: idea:link:https://www.saashub.com/cara-care-alternatives

## Decided

### Authors page kept out of Google on purpose (1 job)

- Step: unblock
- Pages: 1, such as /authors/
- Evidence: /authors/: medium, Meta robots noindex; crawl of 2026-12-17
- Thinker: dismiss. The site's own rule says /authors/ is noindex until a second person has a published profile (site/src/editorial/seo.ts, authorsIndexSeo: indexable only when two or more people). Today there is one author, so the live page correctly says noindex, follow and Google has no record of it. Only one page is affected, so it does not need a crawl: by_design pattern; the rule lifts itself when a second profile is published.
- Verdict: later
- Reason: To do (owner denis, who TBD): create a second author profile in Payload. The page lifts its own noindex once it is published, so nothing else is needed. Later, not do, so this line does not hold the loop on unblock.
- Key: crawl:noindex:/authors
- Jobs: fdeaced1

### Popcorn page: win clicks for 'fiber in a bag of popcorn' (3 jobs)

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

### Cucumber page: 'cucumber with skin' search (1 job)

- Step: improve
- Pages: 1, such as /foods/cucumber/
- Evidence: "how much fiber in cucumber with skin" on /foods/cucumber/: position 10.3, 11 impressions, 0 clicks, CTR 0%
- Thinker: later. Only 11 views in 4 weeks at position 10, no clicks. The page already says the numbers are for cucumber with the peel (0.5 g per 100 g), so there is little to add. A tiny search; not worth a release slot in the next three months. Revisit if views grow.
- Verdict: later
- Reason: 
- Key: page:https://settleyourgut.com/foods/cucumber/
- Jobs: 2c1757c0

### Potato page: 'baked potato without skin' search (1 job)

- Step: improve
- Pages: 1, such as /foods/potato/
- Evidence: "how much fiber in a baked potato without skin" on /foods/potato/: position 10.1, 10 impressions, 0 clicks, CTR 0%
- Thinker: later. 10 views in 4 weeks at position 10, no clicks. The page already has the no-skin number (1.5 g per 100 g, 0.9 g in half a cup). Too small to act on now. Revisit with the next batch of food page edits.
- Verdict: later
- Reason: 
- Key: page:https://settleyourgut.com/foods/potato/
- Jobs: 286dd48c

### The Bristol stool chart explained, with a way to log it

- Step: new pages
- Idea: new-page
- Suggestion: bristol stool chart
- Path: /guides/bristol-stool-chart/
- Evidence: 135,000 searches a month, difficulty 40, CPC $0.05. The page one results and Google's AI answer are Cleveland Clinic, Stanford, GoodRx and other clinics. No page on the site.
- Thinker: later. Huge volume and the app logs this scale, but the results are clinics and the site must not give medical advice or claim review. Winning is a stretch for a new site. Do it after the first four pages, as a plain explainer that stays on the scale and leaves meaning to a doctor.
- Verdict: dismiss
- Reason: denis, 17 Dec
- Key: idea:new-page:bristol stool chart

### Settle is named in ChatGPT answers but almost never in Google's AI Overviews

- Step: other
- Idea: ai
- Suggestion: AI Overviews rarely name Settle
- Evidence: DataForSEO counts: ChatGPT 66 answers cite settleyourgut.com (cara.care 64, mySymptoms 3, Bowelle 3). AI Overviews: 1 for Settle against 887 for cara.care, 52 mySymptoms, 27 Bowelle. The questions that cite cara.care are mostly medical (gastritis, pregnancy symptoms), not the buyer's. Only 11 of 12…
- Thinker: do. The pages above (food diary, per day, calculator) are the way into AI Overviews. No separate work; recheck after they are live.
- Verdict: do
- Reason: 
- Follow-up: recheck 28 days after the new pages are live (1 to go)
- Key: idea:ai:ai overviews rarely name settle

### Best food and symptom tracker apps list that links all three rivals

- Step: links
- Idea: link
- Suggestion: https://www.tract.health/compare/food-symptom-tracker-apps
- Evidence: Links mySymptoms, Bowelle and Cara Care, followable, domain rank 27.
- Thinker: do. A list of apps Settle fits. Ask for a listing; the app is iPhone only and private, say that.
- Verdict: do
- Reason: 
- Follow-up: draft waits for you to send (outreach/tract-health-food-symptom-tracker-apps.md)
- Key: idea:link:https://www.tract.health/compare/food-symptom-tracker-apps

### Best gut health apps 2026 comparison linking all three rivals

- Step: links
- Idea: link
- Suggestion: https://guttrace.com/blog/best-gut-health-apps-2026
- Evidence: Links all three; the link is not followable (domain rank 26).
- Thinker: later. The link would not pass authority. Worth it only as a mention that AI answers may read.
- Verdict: do
- Reason: 
- Follow-up: draft waits for you to send (outreach/guttrace-com-best-gut-health-apps-2026.md)
- Key: idea:link:https://guttrace.com/blog/best-gut-health-apps-2026

### IBS apps comparison linking two rivals

- Step: links
- Idea: link
- Suggestion: https://www.nervahealth.com/compare/ibs-apps
- Evidence: Links two rivals, followable, domain rank 39.
- Thinker: do. Direct fit: IBS tracker apps, the target search.
- Verdict: do
- Reason: 
- Follow-up: draft waits for you to send (outreach/nervahealth-com-ibs-apps.md)
- Key: idea:link:https://www.nervahealth.com/compare/ibs-apps

### Best IBS apps list linking two rivals

- Step: links
- Idea: link
- Suggestion: https://www.appswerecommend.com/best-ibs-apps
- Evidence: Links two rivals, domain rank 47, not followable.
- Thinker: later. Not followable; lower value.
- Verdict: do
- Reason: 
- Follow-up: draft waits for you to send (outreach/appswerecommend-com-best-ibs-apps.md)
- Key: idea:link:https://www.appswerecommend.com/best-ibs-apps

### A trade article on IBS digital tools naming all three rivals

- Step: links
- Idea: link
- Suggestion: https://www.gastroenterologyadvisor.com/features/ibs-management-how-far-have-we-come-with-digital-tools/
- Evidence: Links all three, followable, domain rank 58; the strongest page on the list.
- Thinker: later. An editor-run site; it needs real data or a press angle. Settle has no study yet, so wait until it has something to show.
- Verdict: later
- Reason: 
- Key: idea:link:https://www.gastroenterologyadvisor.com/features/ibs-management-how-far-have-we-come-with-digital-tools/
