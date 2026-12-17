# Triage: garcon

Last written by a loop run (run 50107855084) on 2026-12-17. Give each line under "To decide" a verdict and merge this pull request; the next night's run applies it.

- **do**: the loop works it, in its own order, up to 5 lines a run.
- **dismiss**: never suggested again. Reason needed.
- **later**: set aside, back on its own after 90 days. Reason optional.

Leave a line blank to decide it later. Lines under "Decided" are the record: change one there only to correct it.

## To decide

### 1. Dismiss: page 2 and later of the recipes, spirit and collections lists are noindex on purpose (12 jobs) (12 jobs)

- Step: unblock
- Pages: 5, such as /recipes?page=2, /recipes?page=276, /recipes?page=3
- Evidence: /recipes?page=5: medium, Meta robots noindex; crawl of 2026-12-17 / /recipes?page=4: medium, Meta robots noindex; crawl of 2026-12-17 / /recipes?page=276: medium, Meta robots noindex; crawl of 2026-12-17
- Thinker: dismiss. Reason: the site's code marks pages 2 and up of these lists "noindex, follow" and canonical to themselves. The comments in the code say so for the recipes hub (site/app/recipes/page.tsx), the spirit lists such as /recipes/tequila-and-mezcal-cocktails (recipes/_base-spirit/base-spirit-page.tsx) and the collections list (site/app/collections/page.tsx). Live check on 17 Dec 2026: ?page=2 of /recipes,
- Verdict: 
- Reason: 
- Key: jobs:8b9b60ee,8c9b6281,8d4305f2,8d9b6414,8e9b65a7,abc7003e,acc701d1,adc70364,aec704f7,e14a3883,f38dd91a,f48ddaad
- Jobs: 8b9b60ee, 8c9b6281, 8d4305f2, 8d9b6414, 8e9b65a7, abc7003e, acc701d1, adc70364, aec704f7, e14a3883, f38dd91a, f48ddaad

## Decided

### Page 2 and later of the ingredient drink lists are kept out of Google on purpose (13 jobs)

- Step: unblock
- Pages: 13, such as /ingredients/orgeat/cocktails?page=2, /ingredients/orgeat/cocktails?page=3, /ingredients/orgeat/cocktails?page=6
- Evidence: /ingredients/orgeat/cocktails?page=2: medium, Meta robots noindex; crawl of 2026-12-17 / /ingredients/orgeat/cocktails?page=3: medium, Meta robots noindex; crawl of 2026-12-17 / /ingredients/orgeat/cocktails?page=6: medium, Meta robots noindex; crawl of 2026-12-17
- Thinker: dismiss. The site's code marks every /ingredients/{slug}/cocktails view noindex, follow (site/app/ingredients/[slug]/cocktails/page.tsx, "Page specs, Ingredient recipes list"; docs/ui/README.md line 273). 486 earlier jobs on the same lists were dismissed for the same reason (October redesign spec, site PR #52). Each recipe keeps its own indexed page. Suits a crawl: by_design pattern in brand.md: /ingredients/*/cocktails (with or without ?page=). Live pages were not re-read; the crawl of 17 Dec shows the meta robots noindex.
- Verdict: dismiss
- Reason: Noindex on purpose: October redesign spec (site PR #52), as recommended (denis, 17 Dec)
- Key: crawl:noindex:/ingredients/*/*?page
- Jobs: 01280cb6, 02280e49, 03280fdc, 0428116f, 043b0c2a, 04555afa, 05281c50, 053b0dbd, 05555c8d, 06281de3, 099d581e, 0a28242f, 0a9d59b1

### A shelf-life guide: does Baileys (and other bottles) go bad?

- Step: new pages
- Idea: new-page
- Suggestion: does baileys go bad
- Path: /blog/does-baileys-go-bad/
- Evidence: traffic potential 3,500, volume 3,500, CPC $1 (Ahrefs, 17 Dec 2026). Same pattern for kahlua (TP 2,900), vermouth (300), rum (600), amaretto (150). Competitor Cocktail Builder gets most of its blog traffic from these pages (Ahrefs, 17 Dec 2026). Serp overlap: 0 shared top pages between these search…
- Thinker: later. Real demand with low competition, but the ingredient pages already answer it in a short FAQ. First check how those pages rank in Search Console; if they do not, expand the FAQ or build one Baileys page. Not tied to app installs directly.
- Verdict: later
- Reason: 
- Key: idea:new-page:does baileys go bad

### Wedding alcohol calculator (page exists)

- Step: new pages
- Idea: new-page
- Suggestion: wedding alcohol calculator
- Path: /free-tools/wedding-alcohol-calculator/
- Evidence: volume 1,700, traffic potential 3,200, CPC $45 (Ahrefs, 17 Dec 2026). The site already has this tool.
- Thinker: later. Not a new page: the tool exists. Worth checking its Search Console clicks and title instead; this is the biggest tool search the context names, and wedding hosts are a named buyer group.
- Verdict: later
- Reason: 
- Key: idea:new-page:wedding alcohol calculator

### Cocktail finder (page exists)

- Step: new pages
- Idea: new-page
- Suggestion: cocktail finder / cocktails by ingredients
- Path: /free-tools/cocktail-by-ingredients/
- Evidence: 'cocktails by ingredients' traffic potential 2,600, volume 50; 'cocktail finder' TP 2,600, volume 100; 'what cocktails can i make with what i have' TP 1,200, volume 70 (Ahrefs, 17 Dec 2026). The tool exists.
- Thinker: later. Not a new page. These are the app's core promise, so the existing tool page's rankings deserve a check next.
- Verdict: later
- Reason: 
- Key: idea:new-page:cocktail finder / cocktails by ingredients

### AI answers cite the site rarely; Google AI Overviews not at all

- Step: other
- Idea: ai
- Suggestion: ChatGPT cites fixmeadrinkapp.com 113 times against Cocktail Builder 1,519
- Evidence: ChatGPT mentions: Garçon 113 (7% share), Cocktail Builder 1,519 (92%), Cocktail Flow 4, Mixel 8; AI Overviews: Garçon 0, Cocktail Flow 577, Cocktail Builder 2,914 (DataForSEO LLM mentions, 17 Dec 2026). Sources cited beside the site: liquor.com 24, diffordsguide.com 12 on ChatGPT.
- Thinker: do. ChatGPT already knows the site. AI Overviews cite none of it; they favour YouTube and Reddit. Look at what liquor.com and diffordsguide.com pages are cited and build a few answers in that shape.
- Verdict: do
- Reason: 
- Key: idea:ai:chatgpt cites fixmeadrinkapp.com 113 times against cocktail builder 1,519

### A site list that links to Cocktail Flow, Cocktail Builder and Make Me a Cocktail

- Step: links
- Idea: link
- Suggestion: https://www.siteprice.org/competitors/cocktailpartyapp.com
- Evidence: links to all 3 rivals, domain rank 55, nofollow (DataForSEO, 17 Dec 2026)
- Thinker: later. Automatic list, nofollow, no way to ask for a link. Low value.
- Verdict: later
- Reason: 
- Key: idea:link:https://www.siteprice.org/competitors/cocktailpartyapp.com

### A cocktail directory that lists Cocktail Builder and Make Me a Cocktail

- Step: links
- Idea: link
- Suggestion: https://www.selectinet.com/categories/Top/Home/Cooking/Beverages/Cocktails/Collections_and_Indexes/
- Evidence: links to 2 rivals, domain rank 16, nofollow (DataForSEO, 17 Dec 2026)
- Thinker: later. Small directory, nofollow. Submit only if it takes a minute.
- Verdict: later
- Reason: 
- Key: idea:link:https://www.selectinet.com/categories/top/home/cooking/beverages/cocktails/collections_and_indexes/

### Chinese blog posts about what-you-have cocktail apps that link all three rivals

- Step: links
- Idea: link
- Suggestion: https://lewuxian.com/18507/make-me-a-cocktail
- Evidence: links to 3 rivals, domain rank 39, dofollow; same post at yeeach.com, rank 38 (DataForSEO, 17 Dec 2026). The 'put in your bottles' idea is the app's core.
- Thinker: later. Real articles on the same theme but in Chinese and aimed at the US-English audience. Low fit now.
- Verdict: later
- Reason: 
- Key: idea:link:https://lewuxian.com/18507/make-me-a-cocktail

### Page 2, 3, 4... of those ingredient lists kept out of Google on purpose (335 jobs)

- Step: unblock
- Pages: 335, such as /ingredients/absinthe/cocktails?page=12, /ingredients/absinthe/cocktails?page=2, /ingredients/absinthe/cocktails?page=3
- Evidence: /ingredients/absinthe/cocktails?page=12: medium, Meta robots noindex; crawl of 2026-12-17 / /ingredients/absinthe/cocktails?page=2: medium, Meta robots noindex; crawl of 2026-12-17 / /ingredients/absinthe/cocktails?page=3: medium, Meta robots noindex; crawl of 2026-12-17
- Thinker: dismiss. Same page template, noindex set in code (app/ingredients/[slug]/cocktails/page.tsx, 'paginated, noindex follow'); live ?page=2 shows 'noindex, follow'. Each view has its own canonical. Suits a crawl: by_design pattern: /ingredients/*/cocktails?page=.
- Verdict: dismiss
- Reason: Noindex on purpose: the October redesign spec (site PR #52) makes these card-grid lists noindex, follow; each recipe has its own indexed page (denis, 17 Dec)
- Key: crawl:noindex:/ingredients/*/*?page
- Jobs: 019c5210, 029c53a3, 02dba740, 03dba8d3, 05ac20d1, 05e01926, 06cbb384, 06eba486, 079c5b82, 07e01c4c, 07f61ed6, 089c5d15, 08dbb0b2, 08e01ddf, 09dbb245, 09f621fc, 0af6238f, 0b4810d2, 0c481265, 0e2333b0, 0eb73cc9, 0ed8a730, 0f233543, 0f27d044, 0fb35a50, 0fd8a8c3, 0fdbbbb7, 1027d1d7, 10b35be3, 119a0ae2, 12459c5a, 12d8ad7c, 13459ded, 1371a9df, 14233d22, 14413eae, 14417822, 14d8b0a2, 15233eb5, 15414041, 15b363c2, 15d8b235, 16b36555, 17595145, 1a831728, 1d074e18, 1db0bd61, 1e074fab, 1eebba98, 1f451a28, 2052dcc0, 207975bc, 2152de53, 2179774f, 2307578a, 230d6e76, 23917474, 2407591d, 24917607, 24f3d736, 25f3d8c9, 26f3da5c, 2752e7c5, 27f3dbef, 2bf3e23b, 2bf770a0, 2cf77233, 2dfb4640, 2e779108, 307cd7cd, 31f77a12, 32f77ba5, 3554dd16, 3654dea9, 3754e03c, 379329a6, 37c2fd9e, 37cdb9a2, 380fc4b8, 388a287e, 38932b39, 38cdbb35, 390fc64b, 398a2a11, 39932ccc, 39ed29db, 3a8a2ba4, 3a932e5f, 3b391234, 3b8a2d37, 3c0fcb04, 3df15ec6, 3e0fce2a, 3e150479, 3ef16059, 3f0fcfbd, 3ff161ec, 409b02b6, 40f1637f, 4294d3a0, 4394d533, 44d70cea, 44e597a0, 4578e5de, 45d70e7d, 45e59933, 45e5a826, 46610ca1, 46e5a9b9, 475c07b2, 47c41eb0, 47d7e9ad, 47e5ab4c, 485c0945, 4894dd12, 48c42043, 48e5acdf, 4994dea5, 49f171aa, 4ac0c29e, 4ae5a112, 4bc0c431, 4be5a2a5, 4d94e4f1, 4dc42822, 4de7bf7b, 4ec429b5, 5163bbb3, 55196bf6, 56196d89, 5663c392, 57196f1c, 5763c525, 581970af, 5a1c878b, 5b10a4a0, 5c10a633, 5c1976fb, 5cb2caa8, 5db2cc3b, 6010ac7f, 6110ae12, 6210afa5, 62b2d41a, 63b2d5ad, 64722040, 65227aa3, 679c18d6, 689c1a69, 699c1bfc, 69dc0430, 6a228282, 6a7229b2, 6a7a986e, 6a9c1d8f, 6adc05c3, 6b228415, 6b722b45, 6b7a9a01, 6c7a9b94, 6d7a9d27, 6ea644c1, 6fdc0da2, 7099d5fe, 70dc0f35, 70ee0240, 70f7e717, 7199d791, 7251b0f4, 7299d924, 7351b287, 7399dab7, 749c2d4d, 765e0d96, 77c24e0b, 7945dcee, 7984991c, 79bc0380, 7a45de81, 7a849aaf, 7b124d30, 7b45e014, 7c124ec3, 7c45e1a7, 8086fa00, 811256a2, 8186fb93, 82330285, 82fafd18, 8381b615, 83fafeab, 84ce4860, 85ce49f3, 86870372, 86e32990, 87870505, 87e32b23, 88242d06, 88e7ab88, 88fb068a, 89613ad6, 89fb081d, 8a613c69, 8ace51d2, 8b613dfc, 8b7be495, 8bce5365, 8c613f8f, 8ce33302, 8d26214e, 8d32805f, 8de33495, 8e04e3a6, 8e1490b6, 8e23fb6d, 8e2622e1, 8f149249, 8f407f90, 8fce59b1, 901493dc, 90408123, 9114956f, 91e33ae1, 93149895, 9404ed18, 9431ff38, 9504eeab, 953200cb, 95408902, 96408a95, 99408f4e, 9a04f68a, 9a3208aa, 9b04f81d, 9b320a3d, 9c130d28, 9d130ebb, 9e5766e7, 9f77847a, a0131374, a0d50e56, a1d50fe9, a213169a, a22cfe42, a2d5117c, a313182d, a32cffd5, a3d5130f, a4d45a56, a85ee528, ade43f03, b1245f82, b2e446e2, b3e44875, b58f22b4, b68f2447, b884dc2e, b984ddc1, ba84df54, bb673a95, bb84e0e7, be7021d6, bf702369, c0077268, c07024fc, c170268f, c2702822, c722c95c, c78ed550, c822caef, c88ed6e3, c90836a6, ca083839, ca90f296, cb0839cc, cb337e20, cb90f429, cbc30477, cc083b5f, cc337fb3, cc90f5bc, cd8edec2, cd90f74f, ce8ee055, ced7fc10, cfd7fda3, d0735446, d07caf71, d0ab8d62, d1255e04, d1338792, d1ab8ef5, d2255f97, d2338925, d3d803ef, d48ee9c7, d4d80582, d5d80715, d6b787fb, de13d228, df13d3bb, e1219cde, e144bcc8, e21ac0c0, e2219e71, e244be5b, e321a004, e4092efe, e413db9a, e421a197, e4c8e136, e5093091, e513dd2d, e5c8e2c9, e6197226, e6c8e45c, e70933b7, e744c63a, e844c7cd, e9169c98, ea169e2b, eacaeb30, ebcaecc3, eca5d000, ed74ba90, eda5d193, ee74bc23, ef67f818, f01424be, f016a79d, f0caf4a2, f1142651, f1caf635, f21427e4, f2a5d972

### Full 'all drinks with this ingredient' lists kept out of Google on purpose (151 jobs)

- Step: unblock
- Pages: 151, such as /ingredients/absinthe/cocktails, /ingredients/advocaat/cocktails, /ingredients/agave-syrup/cocktails
- Evidence: /ingredients/absinthe/cocktails: medium, Meta robots noindex; crawl of 2026-12-17 / /ingredients/advocaat/cocktails: medium, Meta robots noindex; crawl of 2026-12-17 / /ingredients/agave-syrup/cocktails: medium, Meta robots noindex; crawl of 2026-12-17
- Thinker: dismiss. Site code says so: app/ingredients/[slug]/cocktails/page.tsx comments 'Ingredient recipes list: the see all behind the ingredient page's drinks, paginated, noindex follow' and sets noindex: true. Live page shows 'noindex, follow'. Links still pass. Suits a crawl: by_design pattern: /ingredients/*/cocktails.
- Verdict: dismiss
- Reason: Noindex on purpose: the October redesign spec (site PR #52) makes these card-grid lists noindex, follow; each recipe has its own indexed page (denis, 17 Dec)
- Key: crawl:noindex:/ingredients/*/*
- Jobs: 0310d20f, 0410d14f, 045da3ec, 06585013, 0879c20c, 08b17b72, 0b7ada85, 0bbbef42, 0bdcb11b, 0d537c98, 0d6c5a32, 0e26896e, 1264739d, 13b2c0b5, 1408afde, 151d16d0, 15476ea2, 15ae2ac9, 1830b96b, 18f0b6ea, 1a90a8c5, 1b32b911, 1c5e7f22, 1ec28362, 1f982fef, 1f99abe3, 201fac29, 218ae904, 22377090, 25f13932, 29fc69c5, 2be4f6ec, 2bf84bec, 2c97f700, 2d37c859, 2f51e9ac, 32c4e757, 33e2b475, 340f85b5, 35267908, 35f44e1d, 3717cfbf, 376f5177, 37a9398f, 3b2c2f26, 3e0ca2d8, 4361aeef, 43ec8aee, 4646fc47, 5015071f, 50ba5cb1, 517ffc4e, 55bd4a8e, 5610b2f7, 56b4460f, 575e31ae, 579ee222, 58dfc24c, 59488456, 5c3253b5, 5e2f0fdb, 605a2d0a, 6075ffbd, 61da1852, 6425191f, 66237a3d, 663d837a, 68f70692, 6ed0bcb1, 7277a7d7, 7429082c, 74bf471c, 758383e5, 75e06a83, 781fd6cc, 7be4377a, 7c306d88, 8160ad6d, 841e8404, 8593ba6e, 85f53d7c, 89b77452, 89f6b55c, 8aff467f, 8f47edb3, 94c408a1, 953ddacf, 9599fec6, 96d97d44, 971bb21e, 97be94be, 987ee42d, 9bc3b64c, 9be25536, 9c2077e9, 9c38adce, 9d586547, 9f188691, a3418c4d, a604de76, a756d5af, a7a68752, a9705787, aaf4e857, ab74d960, abe5db8e, aca342be, ada00cde, b29aed63, b2d86e8f, b36472b9, b58e586f, b8b92651, bbee910d, bc673a9c, bedfb757, c2961762, c52fdfcd, c5cdfeab, c66d4f50, c70fdcc4, c8f5de75, c9f925d1, ce8b30e5, d0c1123c, d1315bba, d18ed41b, d77a1a8b, da4b2d35, da73db71, dae66263, dde8f3ed, e00bc28a, e1e70a57, e2a16820, e3eab3a0, e5612c27, e73a2adf, e7e142da, e91a8dad, ea10931f, ea926a30, eae301bf, eb87c9de, ed1384b0, ed51af8d, ef0ec324, efbab26d, f0e36101, f10da250, f2b563b1

### Blog posts link to blog pages that do not exist (404) (11 jobs)

- Step: unblock
- Pages: 6, such as /blog/best-bitters-for-an-old-fashioned, /blog/easy-vodka-cocktails, /blog/home-bar-essentials
- Evidence: /blog/easy-vodka-cocktails: high, 404; linked from /blog/easy-cocktails-to-make-at-home-15-recipes-with-2-or-3-ingredients; crawl of 2026-12-17 / /blog/home-bar-essentials: high, 404; linked from /blog/easy-cocktails-to-make-at-home-15-recipes-with-2-or-3-ingredients; crawl of 2026-12-17 / /blog/ho…
- Thinker: do. Live check: all five target addresses (easy-vodka-cocktails, home-bar-essentials, how-to-make-bitters, how-to-make-cocktails, how-to-make-simple-syrup) and best-bitters-for-an-old-fashioned answer 404. The blog has only 6 posts in the sitemap, so the links point at posts that were never published or were renamed. One real target exists: how-to-make-simple-syrup-11-and-rich-21 (200). Not read: the post bodies' source, which lives in the CMS, not the site code. Small, cheap fix on the flagship blog posts.
- Fix: In the two linking posts (easy-cocktails-to-make-at-home and what-are-bitters / what-is-vermouth), repoint the simple-syrup links to /blog/how-to-make-simple-syrup-11-and-rich-21 and remove or repoint the other links (for example to /ingredients/vodka or /ingredients/bitters) until those guides are written.
- Route: code
- Verdict: do
- Reason: 
- Key: crawl:broken:/blog/*
- Jobs: 16753e43, 1b6174c0, 560fedda, 7760186a, 9c8d5bd0, b1fbe85d, c8ec1ffa, c9e61428, ca2c9345, e5dba8d3, ee64e625

### The cherry syrup page links to a cherry page that does not exist (2 jobs)

- Step: unblock
- Pages: 1, such as /ingredients/cherry
- Evidence: /ingredients/cherry: high, 404; linked from /ingredients/cherry-syrup; crawl of 2026-12-17
- Thinker: do. /ingredients/cherry answers 404 live. The sitemap has cherry-liqueur and cherry-syrup but no plain cherry. One link on one page.
- Fix: Change the link on /ingredients/cherry-syrup to /ingredients/cherry-liqueur (or drop it), or add a cherry ingredient page if one is wanted.
- Route: code
- Verdict: do
- Reason: 
- Key: crawl:broken:/ingredients/*
- Jobs: 16f77494, 2740fb9e

### Shandygaff recipe: 10 views a month at position 11, no clicks (1 job)

- Step: improve
- Pages: 1, such as /recipes/shandygaff
- Evidence: "shandygaff drink" on /recipes/shandygaff: position 11.1, 10 impressions, 0 clicks, CTR 0%
- Thinker: later. Real but tiny: 10 impressions a month, zero clicks. Moving it to page one would add a click or two at most. The page is indexed and has a sound title. Not worth work in the next three months.
- Route: code
- Verdict: later
- Reason: 
- Key: page:https://fixmeadrinkapp.com/recipes/shandygaff
- Jobs: 56489433

### A mocktail collection (zero-proof drinks)

- Step: new pages
- Idea: new-page
- Suggestion: mocktail recipes
- Path: /collections/mocktails/
- Evidence: 33,100 searches a month, difficulty 18/100, CPC $0.28. Site has no mocktail collection (checked 6 likely addresses, all 404), and only one recipe address in the sitemap mentions mocktail, virgin or zero. Top results are recipe lists (Bon Appetit, BBC Good Food, NYT), which a collection page matches…
- Thinker: do. Biggest demand found, easy difficulty, and the context names low and zero-proof drinks as part of the app. Build it as a collection, like the 26 existing ones. First check the recipe data has enough zero-proof drinks to fill it (not read).
- Verdict: later
- Reason: Not enough zero-proof recipes yet (denis, 17 Dec)
- Key: idea:new-page:mocktail recipes

### An iPhone cocktail app page

- Step: new pages
- Idea: new-page
- Suggestion: cocktail app
- Path: /app/
- Evidence: 'cocktail app' 480 searches a month, difficulty 26, CPC $0.80; 'cocktail recipe app' 140; 'ai bartender' 170, difficulty 0, CPC $3.36; 'bar inventory app' 170 (CPC $38 looks like noise from business software). Only the home page could answer these today.
- Thinker: later. This is the closest search to installs, but the home page is the conversion page and may already serve it. A person should decide first whether to split an app page from the home page (see question). I did not read the home page text.
- Verdict: later
- Reason: 
- Key: idea:new-page:cocktail app

### AI answers rarely name the site

- Step: other
- Idea: ai
- Suggestion: Garçon is cited by ChatGPT far less than rivals
- Evidence: DataForSEO's database of AI answers: ChatGPT mentions fixmeadrinkapp.com 113 times (6% share of the four sites), Cocktail Builder 1,519 (75%), Make Me a Cocktail 396 (19%), Cocktail Flow 4. In Google AI Overviews the site has 0 mentions; Cocktail Builder 2,914, Make Me a Cocktail 1,725, Cocktail Fl…
- Thinker: do. AI Overviews at 0 is the clearest gap. Fix the basics first: more indexed pages (see the unblock line), and clear recipe and ingredient pages that AI can quote. Run the monthly AI check once a DataForSEO login is on the brand (brand.md says it is not set up).
- Verdict: do
- Reason: 
- Key: idea:ai:garçon is cited by chatgpt far less than rivals

### AI answers lean on liquor.com and Difford's Guide

- Step: other
- Idea: ai
- Suggestion: liquor.com and diffordsguide.com are the sources AI cites
- Evidence: ChatGPT cites liquor.com 244 times and diffordsguide.com 94 times beside Cocktail Builder; 24 and 12 beside this site.
- Thinker: later. Getting listed on those two sites is an outreach job with unclear payoff; treat it as background to the link work.
- Verdict: later
- Reason: 
- Key: idea:ai:liquor.com and diffordsguide.com are the sources ai cites

### A list of drinking apps that links two competitors

- Step: links
- Idea: link
- Suggestion: https://www.saashub.com/best-drinking-software
- Evidence: SaaSHub 'Best Drinking Products in 2026', domain rank 79, links Cocktail Flow and Make Me a Cocktail, not the site. Link text names the products. Not spam.
- Thinker: do. A software directory where a free listing for the app is normal. Needs a person to submit the app.
- Verdict: dismiss
- Reason: Garçon is already on SaaSHub (denis, 17 Dec)
- Key: idea:link:https://www.saashub.com/best-drinking-software

### An alternatives list that links two competitors

- Step: links
- Idea: link
- Suggestion: https://ailternative.com/alternative/bartenders-choice-vol
- Evidence: Domain rank 40, a '6 best alternatives in 2026' page that lists Cocktail Flow and Make Me a Cocktail, not the site.
- Thinker: do. Same kind of listing as above; suggest the app for the list. Low effort.
- Verdict: do
- Reason: 
- Key: idea:link:https://ailternative.com/alternative/bartenders-choice-vol

### A home-bar essentials post that links two competitors

- Step: links
- Idea: link
- Suggestion: https://www.ceriselle.org/our-cocktail-cabinet-essentials/
- Evidence: Domain rank 44, 'Our Cocktail Cabinet Essentials', links Cocktail Flow and Cocktail Builder, not the site.
- Thinker: later. A personal blog; a pitch makes sense only after the home bar essentials page exists to link to.
- Verdict: later
- Reason: 
- Key: idea:link:https://www.ceriselle.org/our-cocktail-cabinet-essentials/

### A cocktail calculator page that links two competitors

- Step: links
- Idea: link
- Suggestion: https://mirmgate.com.au/c-calculator/cocktail-calculator.html
- Evidence: Domain rank 20, a calculator page linking Cocktail Builder and Make Me a Cocktail, not the site. Low authority and not dofollow.
- Thinker: later. Weak link. The site's own batch and party calculators might suit them, but the gain is small.
- Verdict: later
- Reason: 
- Key: idea:link:https://mirmgate.com.au/c-calculator/cocktail-calculator.html

### A press list of strong cocktails that links two competitors

- Step: links
- Idea: link
- Suggestion: https://www.thedailymeal.com/1127020/intense-cocktails-over-40-abv/
- Evidence: Domain rank 67, editorial, dofollow, links Cocktail Builder and Make Me a Cocktail, not the site.
- Thinker: later. Good site, but it links recipe sources for a single article; a recipe pitch would need a strong angle. Not worth chasing now.
- Verdict: later
- Reason: 
- Key: idea:link:https://www.thedailymeal.com/1127020/intense-cocktails-over-40-abv/
