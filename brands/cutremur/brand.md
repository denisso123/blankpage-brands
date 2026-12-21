---
# Cutremur România: how the system runs it. Draft for denis, 14 Dec 2026.

key: cutremur
name: Cutremur România
domain: cutremurromania.ro
country: ROU                  # Romania; AI checks ask from Romania, in Romanian
mode: live                    # denis, 18 Dec: the loop's changes ship as one pull request on the site repo; a person merges
paused: false

runs:
  loop: true                  # denis, 21 Dec: on the clock (Mondays, one brand at a time after the report)
  ai-weekly: false            # paid; Romanian AI questions need denis's yes first
  ai-monthly: false           # paid

sources:
  search_console: sc-domain:cutremurromania.ro
  bing: https://cutremurromania.ro/
  google_analytics: none      # the site uses PostHog only
  posthog:
    host: https://eu.posthog.com
    project: 286971
    conversions: [alert_subscribed, affiliate_click]

secrets:
  google: SEO_GOOGLE_SERVICE_ACCOUNT_JSON
  bing: SEO_BING_API_KEY
  posthog: POSTHOG_API_KEY            # one key for all our PostHog projects
  ahrefs: AHREFS_API_KEY
  site_code: CUTREMUR_SITE_DEPLOY_KEY # read-only deploy key on denisso123/cutremur-romania
  site_write: CUTREMUR_SITE_WRITE_TOKEN # fine-grained token, denisso123/cutremur-romania only: Contents + Pull requests read and write (ours/ship)

routes:
  default: code               # every page ships by pull request
  code:
    repo: denisso123/cutremur-romania

tracker:
  kind: none                  # code route only, so no tickets

language: ro                  # the copy lint runs its Romanian rules

traffic:
  pattern: spiky              # felt quakes bring most of the traffic; drop checks leave those days out

crawl:
  skip: [/wide-image, /square-image]  # press image downloads on every quake page; not pages
  by_design:                  # denis, 17 Dec (triage: small quakes dismissed)
    - match: /cutremur/*
      rules: [noindex, x_robots_noindex]
      reason: quakes under magnitude 2.5 with no felt reports are noindex, follow on purpose (docs/seo-plan.md, thin pages)

limits:
  jobs_per_run: 5
  research_usd_per_run: 1     # DataForSEO
  ahrefs_units_per_run: 50000 # same cap as Garçon
  crawl_max_pages: 10000      # the sitemaps list about 5,400 pages
  index_per_day: 2000         # about 3 days to check every page
  audit_usd: 10               # onboarding audit, once (denis, 17 Dec)
  audit_ahrefs_units: 200000  # onboarding audit, once
  brief_usd: 1                # follow-ups: the most one brief or AI recheck may cost (same as Settle and Garçon)
  followups_usd_per_month: 5  # follow-ups: the most in a month
  brief_ahrefs_units: 10000   # follow-ups: Ahrefs units per brief or recheck
  followups_ahrefs_units_per_month: 100000  # follow-ups: Ahrefs units a month (5% of 2M)
---

# Cutremur România

Romanian-only site that shows earthquakes in Romania in real time, from
EMSC and INFP data: live map, about 5,000 quake pages since 2000, 42
county pages, a yearly and monthly archive, the great historic quakes,
guides, the Bucharest seismic-risk building map and free browser alerts.
Next.js on Cloudflare Workers. A BlankPage project, run by denis and Rares.

Earthquake days bring most of the traffic: one felt quake can outweigh a
normal month. Read every rise or fall against the quake calendar first.
