# Triage: cutremur

Last written by a loop run (run 50109132685) on 2026-12-17. Give each line under "To decide" a verdict and merge this pull request; the next night's run applies it.

- **do**: the loop works it, in its own order, up to 5 lines a run.
- **dismiss**: never suggested again. Reason needed.
- **later**: set aside, back on its own after 90 days. Reason optional.

Leave a line blank to decide it later. Lines under "Decided" are the record: change one there only to correct it.

## To decide

### 1. Dismiss: two real quakes with the same title (Serbia, 26 Jan 2014, 21:06) (1 job)

- Step: unblock
- Pages: 1, such as /cutremur/26-ianuarie-2014-ora-21-06-serbia-2
- Evidence: /cutremur/26-ianuarie-2014-ora-21-06-serbia-2: medium, Cutremur de 4,1 în Serbia, 26 ianuarie 2014, ora 21:06; crawl of 2026-12-17
- Thinker: dismiss. Reason: this is not a fault on one page. The catalogue holds two separate entries for a magnitude 4,1 quake in Serbia at 21:06 on 26 January 2014. The site gives the second one the address ending in "-2" (the code adds a number when an address is taken, in `lib/quake/ingest.ts`). Both pages return 200, both are indexed by Google, and each has its own canonical address. Each page has 0 clicks and 0
- Verdict: dismiss
- Reason: Two separate real quakes in the catalogue, not a duplicate page: keep both pages, do not merge (denis, 21 Dec)
- Key: jobs:f56aae94
- Jobs: f56aae94

## Decided

### A 'quakes near you' page

- Step: new pages
- Idea: new-page
- Suggestion: cutremur în apropiere
- Path: /cutremur-in-apropiere
- Evidence: volume 3,300 in Ahrefs' ranking data for cutremur.live, 300 in Ahrefs keyword metrics (the two disagree; 17 Dec 2026). The site already gets 618 impressions at position 1.1 on the wrong page, the November report (Search Console, 28 days), CTR 3.9%. Top results are live-feed home pages: INFP positio…
- Thinker: do. Fits the goal of normal-day readers and the live data nobody else on page one explains. Sits on the data the site already has: list of the nearest recent quakes with distances, readable without JavaScript, geolocation as an enhancement. Needs a yes (question 2).
- Verdict: do
- Reason: 
- Follow-up: brief waits for your verdict (briefs/cutremur-in-apropiere.md)
- Key: idea:new-page:cutremur în apropiere

### PAD price: improve the existing guide, not a new page

- Step: new pages
- Idea: new-page
- Suggestion: pret asigurare obligatorie locuinta
- Path: /ghid/asigurare-pad
- Evidence: volume 350, traffic potential 800, KD 3, CPC 9 (Ahrefs, 17 Dec 2026). Top result is Groupama, with insurers and an AI Overview ahead (Ahrefs SERP, 17 Dec 2026). The guide /ghid/asigurare-pad exists and mentions price.
- Thinker: later. The site has the page. Insurers own the results; a price section on the existing guide is the only move, worth a look at the next improve round.
- Verdict: later
- Reason: 
- Key: idea:new-page:pret asigurare obligatorie locuinta

### A page on seismic waves

- Step: new pages
- Idea: new-page
- Suggestion: unde seismice
- Path: /ghid/unde-seismice
- Evidence: volume 500, traffic potential 350, KD 0 (Ahrefs, 17 Dec 2026). Top results are Wikipedia, school documents and the INFP page; Google's AI Overview answers it.
- Thinker: later. Textbook content with nothing only this site can show. Commodity page, no conversion path. Not worth it in the next three months.
- Verdict: later
- Reason: 
- Key: idea:new-page:unde seismice

### Mercalli scale: add to the Richter guide

- Step: new pages
- Idea: new-page
- Suggestion: scara mercalli
- Path: /ghid/scara-richter
- Evidence: volume 150, traffic potential 50, KD 0 (Ahrefs, 17 Dec 2026).
- Thinker: later. Too small for a page of its own; a section in the Richter guide at the next edit covers it.
- Verdict: later
- Reason: 
- Key: idea:new-page:scara mercalli

### News article that links INFP and Cutremur.net, not the site

- Step: links
- Idea: link
- Suggestion: https://www.cotidianul.ro/actualizare-cel-mai-puternic-cutremur-din-acest-an-57-grade/
- Evidence: links two of three rivals, dofollow, domain rank 74 (DataForSEO link gap, 17 Dec 2026). Page not read: the article text was not fetched in this audit.
- Thinker: do. News desks are the site's journalist audience. Offer the free embed and the felt-reports data. Read the page and its author before writing to them.
- Verdict: do
- Reason: 
- Follow-up: draft waits for you to send (outreach/cotidianul-ro-actualizare-cel-mai-puternic-cutremur-din-aces.md)
- Key: idea:link:https://www.cotidianul.ro/actualizare-cel-mai-puternic-cutremur-din-acest-an-57-grade/

### A 1940 quake article that links two rivals

- Step: links
- Idea: link
- Suggestion: https://descoperiri.ro/exploreaza/articol/cutremurul-din-10-noiembrie-1940-de-la-vrancea-la-prabusirea-blocului-carlton/
- Evidence: links infp.ro and cutremur.net, dofollow, domain rank 40 (DataForSEO link gap, 17 Dec 2026). Not read.
- Thinker: do. The site has a page on the 10 November 1940 quake (/cutremure-istorice/1940), a natural reader resource for this article. Read the page first.
- Verdict: do
- Reason: 
- Follow-up: draft waits for you to send (outreach/descoperiri-ro-cutremurul-din-10-noiembrie-1940-de-la-vrance.md)
- Key: idea:link:https://descoperiri.ro/exploreaza/articol/cutremurul-din-10-noiembrie-1940-de-la-vrancea-la-prabusirea-blocului-carlton/

### AI Overviews mention the site far less than INFP

- Step: other
- Idea: ai
- Suggestion: Share of AI Overviews that mention each site
- Evidence: mentions in AI Overviews: INFP 52 (67%), cutremur.live 16 (21%), the site 8 (10%), cutremur.net 2 (3%) (DataForSEO LLM mentions, 17 Dec 2026, partial). Cited beside the site: facebook.com, digi24.ro, ro.wikipedia.org.
- Thinker: later. Source of the gap is INFP being the official source. Not a quick fix; the guide pages (what to do, Richter scale) are the lever and are already in the improve list.
- Verdict: later
- Reason: 
- Key: idea:ai:share of ai overviews that mention each site

### The alert page is what AI engines cite for alerts

- Step: other
- Idea: ai
- Suggestion: https://cutremurromania.ro/alerta-cutremur
- Evidence: Gemini, ChatGPT and Google AI Overview cited /alerta-cutremur for 'Există o aplicație sau un site care trimite alerte de cutremur în România?' and 'Care e o alternativă la cutremur.live?' (DataForSEO AI answers, 17 Dec 2026, 3 questions, 1 sample each; Google AI Mode returned no answer). The page a…
- Thinker: do. Keep it as it is: do not change this page without checking AI answers first. It works.
- Verdict: do
- Reason: 
- Follow-up: draft to write
- Key: idea:ai:https://cutremurromania.ro/alerta-cutremur

### ChatGPT does not cite the site for 'last quake'

- Step: other
- Idea: ai
- Suggestion: Unde văd ultimul cutremur din România? (ChatGPT answer)
- Evidence: ChatGPT sources were infp.ro, dataportal.infp.ro and cutremure.rou.ro; Gemini cited the home page; AI Overview gave no answer (DataForSEO AI answers, 17 Dec 2026, 1 sample).
- Thinker: later. One sample per engine; answers vary run to run. Re-check in the monthly run before acting.
- Verdict: later
- Reason: 
- Key: idea:ai:unde văd ultimul cutremur din românia? (chatgpt answer)

### Small quakes kept out of Google on purpose (467 jobs)

- Step: unblock
- Pages: 467, such as /cutremur/1-aprilie-2008-ora-14-17-harghita, /cutremur/1-august-2008-ora-05-33-harghita, /cutremur/1-august-2010-ora-23-23-timis
- Evidence: /cutremur/1-aprilie-2008-ora-14-17-harghita: medium, Meta robots noindex; crawl of 2026-12-17 / /cutremur/1-august-2008-ora-05-33-harghita: medium, Meta robots noindex; crawl of 2026-12-17 / /cutremur/1-august-2010-ora-23-23-timis: medium, Meta robots noindex; crawl of 2026-12-17
- Thinker: dismiss. The site's SEO plan (docs/seo-plan.md, thin pages) and the quake page code (isIndexed in app/(site)/cutremur/[slug]/page.tsx) set noindex,follow for quakes under magnitude 2.5 with no felt reports. Suits a by_design pattern: /cutremur/*. Not checked: the Google index check covered 610 of 5,395 pages, so whether any felt or 2.5+ quake is wrongly noindex is unknown.
- Verdict: dismiss
- Reason: Noindex on purpose: quakes under 2.5 with no felt reports (docs/seo-plan.md), as recommended (denis, 17 Dec)
- Key: crawl:noindex:/cutremur/*
- Jobs: 0019b994, 0023bc8f, 01d9aba4, 02311a0e, 0320bcea, 0339dc22, 03f8dbb3, 04920998, 06174585, 0698280a, 06b2b412, 06d08682, 0707ee8b, 079972cc, 085d0d66, 08ae0a03, 08e03773, 09e37c90, 0a9c0f1e, 0bd36234, 0c49041d, 0ce4a626, 0dad8f2d, 0ef09cc2, 0f0ea2af, 104229b6, 12d18ec8, 1350f7a9, 139f5b00, 14120464, 14becf8e, 169ef3ea, 16f16f25, 1733fefa, 18340c31, 19ad3f63, 19d292b6, 19df3974, 19f079e3, 1a20265c, 1aa974dc, 1afd6c48, 1afea0fa, 1b04eb00, 1b40fc9f, 1b5ab07d, 1ba0c5a5, 1c53cf89, 1c786f8c, 1cabe294, 1ccde34f, 1cf22c04, 1dfd2744, 1e131b94, 1f3c687f, 1f771788, 214da359, 21867c50, 2310ed88, 233694ea, 243f5007, 24950a8f, 256098e2, 261a1804, 264d0322, 26517aaa, 2678fe0d, 270736d8, 277eff69, 28585084, 286b6d5e, 28a50abc, 28bb6266, 2951bda4, 298b4945, 2c188904, 2c532c57, 2cb44d3b, 2cd66419, 2d5b4b5c, 2d81d491, 2ec8edb0, 3133a3eb, 31387c0e, 3160d069, 316a871e, 31ce5328, 31fe0745, 3292a380, 32c39a98, 3399e478, 33a9a3ad, 3412ebb3, 341500f9, 3474c020, 35a814a9, 35e66544, 3619b121, 366604e3, 371ce315, 37ac8fd7, 37b5ee0b, 37c8a1c9, 37d2c3a6, 37d3f242, 38148830, 38561feb, 38b49f83, 38f7f6d7, 38fc14d3, 391a3b1c, 395fe4b0, 396d237e, 3a90d269, 3abf4a1f, 3b4b3401, 3be0ad29, 3c115cac, 3c620720, 3c784e4a, 3d1e8279, 3d6f160e, 3dc4e37f, 3dd8acc4, 3f1e0a58, 3f82c507, 3fa5413e, 3fd3683b, 3fd5481e, 3ff7eec6, 401aca4d, 407d47fd, 408b303f, 409e9804, 40a7953a, 40a832a6, 412119cc, 41aa5907, 41dc3749, 41ffc979, 4250367e, 43b35a69, 43ee89a5, 44b89181, 44fc95e0, 45409357, 469849a6, 46d752e1, 47679f31, 4835917b, 4acd6a6a, 4bb83fc5, 4be031e0, 4bfb4cbb, 4c6bac1e, 4d1bf02b, 4d9243a7, 4e65d5d1, 4f0e53f4, 4fe095e5, 508e4957, 50d2d881, 51182609, 519c80e3, 52fe8746, 53b71e93, 53badbb8, 540fdeab, 5436726c, 5488299a, 54cfa18b, 54e144fe, 55764f63, 564e5d2f, 5691edf0, 574f685b, 57a65fa9, 5831e494, 58838f4c, 596b1f0b, 59983647, 59b9c514, 59c77133, 5a6bcbea, 5c043932, 5c4e3906, 5cd69409, 5cdf0242, 5d29e03c, 5da684ce, 5dfad350, 5e9451f9, 5eb6d0fb, 6099b75c, 60e174ca, 610160c6, 62206318, 622c0476, 63ba9fc9, 65169545, 65535717, 65d2ac24, 66a74f78, 66c8634b, 67e59fc6, 685d5649, 6868050e, 68931485, 689d6bc8, 69159b18, 693de047, 69a08130, 69cd64d9, 6a2c1054, 6a598a5c, 6ae1a03a, 6bdb7db3, 6c63d35b, 6d8490f9, 6dabce6b, 6df2c1b8, 6e3b6d62, 6e638c73, 6e9620cb, 6e987899, 6ea55858, 6eacf039, 6f2a951e, 700d1c5b, 703a4a69, 703cfcb3, 7053bc7f, 70557ec3, 70aaa050, 7100f87c, 7181afe2, 71a83e67, 71e2ad10, 724ab95e, 72a286e4, 73e0725b, 748dc602, 74947e62, 75e01488, 76074ff9, 767df42d, 76f6b1e5, 77ef50e6, 78d495b0, 78e50e1d, 7a9d7460, 7b147e7a, 7b8af9c8, 7badcafb, 7bb61a64, 7bd8d9ca, 7c08ad42, 7d4da3e1, 7dc6b9db, 7dcb25b3, 7dd4b8ae, 7e762170, 7edca0f5, 7ef40bb9, 7f3344df, 7f52d466, 7fb35929, 800b8062, 8046c5ea, 808ade6a, 80d48540, 80f1a646, 827c969f, 8313d85a, 8315a3d4, 8330799e, 838afea8, 83956855, 83bc8ccd, 84053323, 84d40159, 853ef705, 85918a0f, 863cf788, 87b3af7a, 88b0e3d4, 88c0d7b2, 890ad85a, 899129e4, 89ed36eb, 8b62a120, 8cb25ec1, 8d66f5e9, 8db70226, 8de296dc, 8ed9e08a, 8fa71376, 8ffa4465, 900b3215, 90127179, 902ae7e1, 9064a578, 919effc4, 929598f7, 92db58f3, 93cb7db3, 944d059c, 94ebd724, 957ef8bb, 95ae405a, 96adf101, 975b5a07, 97c36c8e, 980819a4, 980b0867, 98bf259b, 98f886e6, 9910fa4d, 991ace55, 99a3cad9, 99b19073, 9a33c23c, 9a4ac09e, 9b43cc93, 9bd4e7d2, 9ca571be, 9d3449a8, 9d61b516, 9df04f2e, 9e07d386, 9e48a366, 9eeba81d, 9f0e9d3b, 9f73f8b0, 9fa9d9dc, a056c8ad, a06860bd, a08418e4, a0d8a361, a1422721, a147dfc7, a19a5f55, a2104116, a2e26a26, a336d178, a3993dda, a3a739ce, a3f10d5d, a57f8d78, a66afc52, a67bc0dd, a69e85ad, a7168a89, a72f7cec, a761c4e6, a80537cb, a85573b1, a8a5a5ee, a8f15dc9, a90ff868, a91dc695, a9e19d37, aa236755, aa27d5bf, aa6650d1, ab34f266, abdd04cf, abde7f74, abe234b3, ac11c289, ac2ac744, ac5d7ee8, acfe4975, ad9a8f0e, ae343221, aef007f6, b0384db8, b06b9507, b245b05f, b3262710, b3e8173d, b45c56cb, b4647b34, b496f8f9, b5079f70, b59389f5, b5a1fabd, b61709b8, b63ea530, b64f6ed5, b7ff16b0, b872ae3f, b899fae2, b8cda18d, b918b15f, b94c536b, b978c93c, b9bce8c9, ba8d7314, bb6ce64c, bc7d6db6, bca80380, bccb5b13, bd777b6a, beac1fd1, bf543d3b, bff0627c, c0081c0a, c03e8479, c041f963, c093dc7d, c1958414, c1d881ce, c201ef1c, c2076d90, c2469af3, c2b625fe, c33200b6, c437ad45, c4636092, c4ba2296, c513e270, c515778d, c5c0d3a0, c62f7346, c685f372, c6d60942, c6fd4a09, c713bece, c7374d17, c77a75a7, c853543d, c896670a, c9167b7d, c9a0cba3, ca221856, ca3aae41, cb68ed6a, cb982230, cb9ab870, cb9b6be9, cbaa9f81, cc5e6293, ccac7acd, ccb27367, cce7aba7, cd54f6a6, cd65002e, cdb82755, cee20ec2, cfddef3a, d0e3c306, d11e2627, d1769bbb, d1b2a940, d1e3aca7, d219b340, d25ea0a6, d3004c76, d317997d, d4271f36, d499b39d, d50d420b, d52fcd4d, d57f2cd5, d6ad81d5, d6aee8ef

### Three quakes share a title with another quake (3 jobs)

- Step: unblock
- Pages: 3, such as /cutremur/23-iunie-2014-ora-00-42-timis, /cutremur/23-iunie-2014-ora-00-42-timis-2, /cutremur/26-ianuarie-2014-ora-21-06-serbia
- Evidence: /cutremur/23-iunie-2014-ora-00-42-timis: medium, Cutremur de 3,2 în Timiș, 23 iunie 2014, ora 00:42; crawl of 2026-12-17 / /cutremur/23-iunie-2014-ora-00-42-timis-2: medium, Cutremur de 3,2 în Timiș, 23 iunie 2014, ora 00:42; crawl of 2026-12-17 / /cutremur/26-ianuarie-2014-ora-21-06-serbia: medium…
- Thinker: later. Two quakes in the same minute and place get the same title (e.g. the pair 23 iunie 2014 00:42 Timiș, and the -2 page). Pages are indexed but have no search impressions. Adding seconds or depth to the title is cheap but low value; revisit if it recurs on recent quakes.
- Verdict: later
- Reason: 
- Key: crawl:title_duplicate:/cutremur/*
- Jobs: 35d156d7, 74a17277, ce4418f4

### Home page: win more clicks for 'cutremur acum' searches (16 jobs)

- Step: improve
- Pages: 1, such as /
- Evidence: "a fost cutremur acum un minut" on /: clicks 2 to 0, impressions 34 to 40, position 4.2 to 4.5 / "cutremur acum iasi" on /: clicks 3 to 1, impressions 112 to 133, position 9.6 to 7.1 / "cutremur azi prahova" on /: clicks 2 to 1, impressions 88 to 75, position 7.4 to 7.6
- Thinker: do. The home page is the first thing to grow in the context. It ranks around 4 to 9 for place-based 'cutremur acum <oras>' searches but gets few clicks. Fix: add a short block on the home page that links the county pages and answers 'a fost cutremur acum' in plain words near the top, and keep the live title. Changes in the home page template.
- Fix: Add a short plain answer to 'a fost cutremur acum' and links to the county pages near the top of the home page template (app/(site)/page.tsx).
- Route: code
- Verdict: do
- Reason: 
- Key: page:https://cutremurromania.ro/
- Jobs: 18250de2, 1d3e86df, 1ddfc39f, 1f1ea843, 30249a2b, 5783c2f4, 6cca14c0, 9077b894, 975e97ac, 9ece4229, a18bdc53, a76a1cee, d72e7dad, d7778296, de4df0ec, f6713f76

### Bucharest page: low click rate on 46,000 impressions (4 jobs)

- Step: improve
- Pages: 1, such as /judet/bucuresti
- Evidence: "cutremur bucuresti" on /judet/bucuresti: position 8.7, 45979 impressions, 401 clicks, CTR 0.9% against 1.2% expected / "cutremur acum bucuresti" on /judet/bucuresti: position 10, 331 impressions, 6 clicks, CTR 1.8% / "cutremur bucuresti 18 noiembrie" on /judet/bucuresti: position 10.3, 278 impress…
- Thinker: do. 'cutremur bucuresti' gets 46,000 impressions at position 8.7 and 0.9% CTR against 1.2% expected. Fix: put the search words and a live fact (last felt quake in Bucharest) into the title and description in the county page's titles() function; the Bucharest title is a fixed string.
- Fix: In the county page's titles() (app/(site)/judet/[slug]/page.tsx) give Bucharest a title and description that carry 'cutremur bucuresti acum' and the latest felt quake.
- Route: code
- Verdict: do
- Reason: 
- Key: page:https://cutremurromania.ro/judet/bucuresti
- Jobs: 006f3511, 200ed8fa, 306edb6a, 54adcde0

### November archive: old month, slow decay (2 jobs)

- Step: improve
- Pages: 1, such as /arhiva/2026/noiembrie
- Evidence: "cutremur 3 noiembrie 2026" on /arhiva/2026/noiembrie: clicks 5 to 1, impressions 33 to 9, position 4.6 to 2.6 / "cutremur în apropiere" on /arhiva/2026/noiembrie: position 1.1, 618 impressions, 24 clicks, CTR 3.9% against 27% expected
- Thinker: later. Searches are tied to a month that has passed and one quake day. The odd 'in apropiere' search at position 1.1 is a near-me search a month page cannot satisfy. Leave it; the monthly pages are made by one template.
- Verdict: later
- Reason: 
- Key: page:https://cutremurromania.ro/arhiva/2026/noiembrie
- Jobs: 3b038c80, 7f879ce4

### Iași page: low click rate on 20,000 impressions (2 jobs)

- Step: improve
- Pages: 1, such as /judet/iasi
- Evidence: "cutremur iasi" on /judet/iasi: position 8, 20431 impressions, 231 clicks, CTR 1.1% against 1.7% expected / "cutremur iasi azi" on /judet/iasi: position 10.2, 394 impressions, 10 clicks, CTR 2.5%
- Thinker: do. 'cutremur iasi' gets 20,000 impressions at position 8, 1.1% CTR against 1.7%. Same fix as Bucharest: a county title and description that show the latest quake in the county. One change in the county page template covers every county.
- Fix: In titles() and the description in app/(site)/judet/[slug]/page.tsx, add the latest quake in the county and 'acum'; one change covers all 42 counties.
- Route: code
- Verdict: do
- Reason: 
- Key: page:https://cutremurromania.ro/judet/iasi
- Jobs: a8c64d16, f4b2335c

### Vrancea page: close to page one for 'cutremur vrancea' (2 jobs)

- Step: improve
- Pages: 1, such as /judet/vrancea
- Evidence: "cutremur vrancea acum" on /judet/vrancea: position 11, 551 impressions, 5 clicks, CTR 0.9% / "cutremur vrancea" on /judet/vrancea: position 10.1, 298 impressions, 0 clicks, CTR 0%
- Thinker: do. Position 10 to 11 with few clicks. The county template fix (title and description with the latest quake) covers it; Vrancea is the key zone so a short paragraph on the zone and a link to the Vrancea guide helps.
- Fix: Same county template change, plus a sentence linking the Vrancea zone guide on the Vrancea county page.
- Route: code
- Verdict: do
- Reason: 
- Key: page:https://cutremurromania.ro/judet/vrancea
- Jobs: 9f8ce5aa, f7c02ea2

### One quake page ranking for the generic search on a quake day (1 job)

- Step: improve
- Pages: 1, such as /cutremur/18-noiembrie-2026-ora-02-48-vrancea
- Evidence: "cutremur romania" on /cutremur/18-noiembrie-2026-ora-02-48-vrancea: position 11.5, 319 impressions, 5 clicks, CTR 1.6%
- Thinker: later. It ranks 11.5 for 'cutremur romania' because of a one-off felt quake. The home page is the target for that search; a quake page will fade. Do not tune it.
- Verdict: later
- Reason: 
- Key: page:https://cutremurromania.ro/cutremur/18-noiembrie-2026-ora-02-48-vrancea
- Jobs: e64230ff

### Brăila page: low click rate (1 job)

- Step: improve
- Pages: 1, such as /judet/braila
- Evidence: "cutremur braila" on /judet/braila: position 6.6, 10125 impressions, 98 clicks, CTR 1% against 2% expected
- Thinker: do. 10,000 impressions at position 6.6, 1% CTR against 2%. Fixed by the same county title and description change.
- Fix: Covered by the county template change in app/(site)/judet/[slug]/page.tsx; no separate work.
- Route: code
- Verdict: do
- Reason: 
- Key: page:https://cutremurromania.ro/judet/braila
- Jobs: 1919c5c0

### Brașov: one quiet search with no clicks (1 job)

- Step: improve
- Pages: 1, such as /judet/brasov
- Evidence: "cutremur brasov azi" on /judet/brasov: position 10.3, 272 impressions, 0 clicks, CTR 0%
- Thinker: later. Only 272 impressions for 'cutremur brasov azi'. The county template change will touch it anyway.
- Verdict: later
- Reason: 
- Key: page:https://cutremurromania.ro/judet/brasov
- Jobs: c95fb44e

### Constanța page: low click rate (1 job)

- Step: improve
- Pages: 1, such as /judet/constanta
- Evidence: "cutremur constanta" on /judet/constanta: position 6.2, 19241 impressions, 582 clicks, CTR 3% against 4.3% expected
- Thinker: do. 19,000 impressions at position 6.2, 3% CTR against 4.3%. Fixed by the same county title and description change.
- Fix: Covered by the county template change in app/(site)/judet/[slug]/page.tsx; no separate work.
- Route: code
- Verdict: do
- Reason: 
- Key: page:https://cutremurromania.ro/judet/constanta
- Jobs: f0fb0a48

### A page explaining seismology

- Step: new pages
- Idea: new-page
- Suggestion: seismologie
- Path: /seismologie
- Evidence: 9,900 searches a month, difficulty 12, but Google answers it with an AI summary, Wikipedia and dexonline; INFP is at position 16 only.
- Thinker: later. Reference-type search with little tie to the goals (alerts, building risk, kits). Revisit after the seismograph page.
- Verdict: later
- Reason: 
- Key: idea:new-page:seismologie

### Romanian 'Cutremur' article that links two competitors

- Step: links
- Idea: link
- Suggestion: https://www.wikiwand.com/ro/Cutremur
- Evidence: Links to cutremur.net and infp.ro, not to the site; the link is followed, domain rank 72.
- Thinker: later. A wiki page can be edited by anyone, but a link needs a clear reason such as the quake-by-quake data back to 2000. Do it with the person's approval and without promotion.
- Verdict: later
- Reason: 
- Key: idea:link:https://www.wikiwand.com/ro/cutremur

### A forum thread listing quake sites that links all three competitors

- Step: links
- Idea: link
- Suggestion: https://rstforums.com/forum/topic/14356-avertizor-seismic-pt-romania/page/2/
- Evidence: Links to cutremur.live, cutremur.net and infp.ro. A forum thread, domain unrated here.
- Thinker: later. Real people list sites there, so a plain reply could be fair, but forum posts for links are a person's call. Not recommended for the loop.
- Verdict: later
- Reason: 
- Key: idea:link:https://rstforums.com/forum/topic/14356-avertizor-seismic-pt-romania/page/2/

### News stories that quote cutremur.net and INFP as sources on quake days

- Step: links
- Idea: link
- Suggestion: https://hotnews.ro/video-cutremur-de-4-9-grade-in-romania-684704
- Evidence: Seen in the link gap: hotnews.ro, ziare.com, cotidianul.ro, 9am.ro, tpu.ro all quote cutremur.net and infp.ro. 56 pages in all; the rest are mostly old or copied wiki pages.
- Thinker: do. The route is journalists: a press kit and embed already exist. Offer the quake data and embed to newsrooms on quake days. Not a link request.
- Verdict: dismiss
- Reason: Already on the site: the /embed page and the press block on every quake page, since October (denis, 17 Dec)
- Key: idea:link:https://hotnews.ro/video-cutremur-de-4-9-grade-in-romania-684704

### No AI answers cite the site; only INFP shows once

- Step: other
- Idea: ai
- Suggestion: AI answers do not cite the site or its rivals
- Evidence: The count of answers (ChatGPT and AI Overviews, run for the US because the counts tool offers no Romania choice) found cutremurromania.ro 0, cutremur.live 0, cutremur.net 0, infp.ro 1 mention in ChatGPT. This is thin data for a Romanian site, so not a finding about Romanian AI answers. For Google's…
- Thinker: later. Needs the Romanian AI questions in the context, which cost money weekly; the brand file waits for denis's yes.
- Verdict: later
- Reason: 
- Key: idea:ai:ai answers do not cite the site or its rivals
