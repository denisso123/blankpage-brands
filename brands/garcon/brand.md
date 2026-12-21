---
# Garçon: how the system runs it. Draft for denis, 11 Dec 2026.
# Lines marked as a guess or question fail the brand file check until settled.

key: garcon
name: Garçon
domain: fixmeadrinkapp.com
country: USA
mode: live                    # denis, 18 Dec: the loop's changes ship as one pull request on the site repo; a person merges
paused: false

runs:
  loop: true                  # denis, 21 Dec: on the clock (Mondays, one brand at a time after the report)
  ai-monthly: false           # needs a DataForSEO login (not set up yet)

sources:
  search_console: sc-domain:fixmeadrinkapp.com
  bing: https://fixmeadrinkapp.com/
  google_analytics: none      # Garçon has no Google Analytics
  posthog:
    host: https://eu.posthog.com
    project: 270067
    conversions: [app_store_click]  # the App Store button; counts as a conversion

secrets:
  google: SEO_GOOGLE_SERVICE_ACCOUNT_JSON
  bing: SEO_BING_API_KEY
  posthog: POSTHOG_API_KEY
  ahrefs: AHREFS_API_KEY
  site_code: GARCON_SITE_DEPLOY_KEY   # read-only deploy key on nicolaide-dev/fix-me-a-drink-web
  site_write: GARCON_SITE_WRITE_TOKEN # fine-grained token, nicolaide-dev/fix-me-a-drink-web only: Contents + Pull requests read and write (ours/ship)

routes:
  default: code               # all Garçon pages ship by pull request
  code:
    repo: nicolaide-dev/fix-me-a-drink-web

tracker:
  kind: none                  # code route only, so no tickets

crawl:
  by_design:                  # denis, 17 Dec (triage: three noindex lines dismissed)
    - match: /ingredients/*/cocktails*
      rules: [noindex, x_robots_noindex]
      reason: the ingredient drink lists and their later pages are noindex, follow on purpose (October redesign spec, site PR #52); each recipe has its own indexed page

limits:
  jobs_per_run: 5
  research_usd_per_run: 1     # DataForSEO; the weekly AI check is $0.29 (30 questions)
  ahrefs_units_per_run: 50000 # Ahrefs API units one run may use (subscription: 2M)
  crawl_max_pages: 10000
  index_per_day: 2000
  audit_usd: 10               # onboarding audit, once (denis, 17 Dec)
  audit_ahrefs_units: 200000  # onboarding audit, once
  brief_usd: 1                # follow-ups: the most one brief or AI recheck may cost (denis, 17 Dec)
  followups_usd_per_month: 5  # follow-ups: the most in a month (denis, 17 Dec)
  brief_ahrefs_units: 10000   # follow-ups: Ahrefs units per brief or recheck
  followups_ahrefs_units_per_month: 100000  # follow-ups: Ahrefs units a month (5% of 2M)
---

# Garçon

iPhone cocktail app with an AI bartender, plus fixmeadrinkapp.com:
about 5,500 recipe pages, 237 ingredients, 115 glossary terms, 20 free
tools and a blog. Also a Chrome extension (Garçon My Bar) and an MCP
server (Ask Garçon, mcp.fixmeadrinkapp.com). Made by Blankpage Enterprise SRL.
