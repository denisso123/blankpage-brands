---
# Settle: how the system runs it. Draft for denis, 14 Dec 2026.
# Lines marked as a guess or question fail the brand file check until settled.

key: settle
name: Settle
domain: settleyourgut.com
country: USA
mode: live                    # denis, 18 Dec: the loop's changes ship as a PR (code) and Payload drafts (content)
paused: false

runs:
  loop: true                  # denis, 21 Dec: on the clock (Mondays, one brand at a time after the report)
  ai-weekly: false            # paid check (DataForSEO); off until denis turns it on
  ai-monthly: false           # paid check (DataForSEO); off until denis turns it on

sources:
  search_console: sc-domain:settleyourgut.com
  bing: https://settleyourgut.com/
  google_analytics: none      # the website runs PostHog only; the app sends no analytics
  posthog:
    host: https://eu.posthog.com
    project: 283510           # "Settle web", cookieless mode
    conversions: [app_handoff_clicked]  # a tap on an App Store button

secrets:
  google: SEO_GOOGLE_SERVICE_ACCOUNT_JSON
  bing: SEO_BING_API_KEY
  posthog: POSTHOG_API_KEY     # the same personal key reads Settle's project (denis, 14 Dec)
  ahrefs: AHREFS_API_KEY
  site_code: SETTLE_SITE_DEPLOY_KEY   # read-only deploy key on denisso123/settle-web
  site_write: SETTLE_SITE_WRITE_TOKEN # fine-grained token, settle-web only: Contents + Pull requests read and write (ours/ship)
  cms: SETTLE_CMS_ACCOUNT             # Payload robot editor (maintainer: saves drafts, can't publish)

routes:
  default: content            # page copy (titles, descriptions, intros, guides, home) lives in Payload
  content:
    cms: payload              # Payload CMS inside settle-web; denis approves each release
    gate_check: [pages]       # each draft is checked against settle-web's publish gates (POST /api/pages/:id/gates/)
    locked:                   # denis, 18 Dec: the presentation gate pins these
      - match: /foods/*/
        fields: [copy.title, copy.h1]
        reason: food page titles and H1s follow the reviewed query phrase (presentation gate, 09-page-specs); also covers category pages, to be safe
  code:
    repo: denisso123/settle-web   # templates and layout; the loop also reads the code from here

tracker:
  kind: none                  # code route only, so no tickets

crawl:
  ignore_links: [fdc.nal.usda.gov]  # USDA FoodData Central answers robots 404 but opens fine in a browser (checked 14 Dec)
  by_design:                  # denis, 17 Dec
    - match: "?sort="
      rules: [noindex, x_robots_noindex]
      reason: sort views of the fiber lists are tool states, noindex on purpose (settle-web rules)
    - match: /fiber/compare/
      rules: [noindex, x_robots_noindex]
      reason: the compare tool is kept out of Google on purpose

limits:
  jobs_per_run: 5
  research_usd_per_run: 0     # no paid research until denis turns it on
  ahrefs_units_per_run: 50000 # same cap as Garçon (subscription: 2M)
  crawl_max_pages: 10000
  index_per_day: 2000
  audit_usd: 10               # onboarding audit, once (denis, 17 Dec)
  audit_ahrefs_units: 200000  # onboarding audit, once
  brief_usd: 1                # follow-ups: the most one brief or AI recheck may cost (denis, 17 Dec)
  followups_usd_per_month: 5  # follow-ups: the most in a month (denis, 17 Dec)
  brief_ahrefs_units: 10000   # follow-ups: Ahrefs units per brief or recheck
  followups_ahrefs_units_per_month: 100000  # follow-ups: Ahrefs units a month (5% of 2M)
---

# Settle

Gut-health brand of Blankpage: an iPhone and iPad food and symptom
diary, plus settleyourgut.com, a fiber reference (about 70 pages on 14
Dec 2026: 49 food pages, fiber lists, categories and guides).

Page copy for every page type (foods, fiber lists, categories, guides,
home, Get Settle, legal) is edited in Payload; templates are code.
The live site runs the settle-web code (Next.js and Payload on a
Cloudflare Worker). Every page release needs denis's yes.
