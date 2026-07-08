---
name: ads-seo
description: "Organic SEO audit covering technical crawlability/indexation, on-page and content quality, Core Web Vitals, backlink authority, and organic SERP visibility. Includes paid/organic synergy checks against active Google Ads campaigns (cannibalization, keyword gap funding). Use when user says SEO, SEO audit, organic search, organic traffic, search rankings, Google Search Console, technical SEO, on-page SEO, backlinks, keyword rankings, SERP visibility, or organic vs paid overlap."
argument-hint: "audit | google | seo | ..."
user-invokable: false
tested_date: 2026-07-08
tested_with: claude-code v2.x
---

<!-- Added: 2026-07-08 | Wave 2 addition, standalone (no dedicated agent yet) -->

# Organic SEO Audit

> **Note:** This is a leaf sub-skill, run standalone via `/ads seo` (no
> dedicated `audit-seo` agent yet — see Wave 3 backlog in `ads/SKILL.md`).
> Checklist and thresholds live inline below, same pattern as `ads-amazon`,
> `ads-attribution`, and `ads-server-side-tracking`. A dedicated
> `seo-audit.md` reference file lands in Wave 3 once check IDs are stable
> enough to catalog.

## Process

1. Collect Google Search Console data (Performance report ≥90 days,
   Coverage/Indexing report, Core Web Vitals report), a crawl export
   (Screaming Frog / Sitebulb / equivalent), and the current sitemap.xml
   and robots.txt
2. **Validate**: confirm Search Console data covers ≥90 days before
   evaluating ranking/CTR trends; short windows produce noisy conclusions
3. Read `ads/references/benchmarks.md` for organic CTR-by-position
   benchmarks
4. Read `ads/references/scoring-system.md` for weighted scoring
5. If the account also runs Google Ads, collect the active Search campaign
   keyword list for the Paid/Organic Synergy section
6. Evaluate all applicable checks as PASS, WARNING, or FAIL
7. **Validate**: confirm every category below was evaluated (or explicitly
   marked N/A with reason) before calculating the score
8. Calculate SEO Health Score (0-100)
9. Generate findings report with action plan

## What to Analyze

### Technical SEO & Crawlability (25% weight)

- **Indexation coverage**: Search Console "Indexed" pages vs total
  discoverable URLs; flag if >10% of intended pages are excluded
- **Crawl errors**: 4xx/5xx rate on crawl export; FAIL if >2% of crawled
  URLs error
- **Robots.txt** doesn't block CSS/JS needed for rendering, and doesn't
  accidentally disallow money pages
- **XML sitemap** submitted, valid, contains only canonical/indexable
  URLs (no noindex or redirected URLs listed)
- **Canonical tags** self-referencing on indexable pages; no canonical
  chains or conflicting canonical/robots-meta signals
- **Duplicate content**: parameterized/faceted URLs (filters, sort,
  session IDs) canonicalized or excluded via robots/parameters
- **Site architecture**: money pages reachable within ≤3 clicks from
  homepage; no orphan pages with commercial intent
- **Hreflang** implemented and reciprocal for any multi-region/multi-language
  site (missing reciprocation is the most common hreflang bug)
- **Structured data** valid (Rich Results Test / Search Console Enhancements
  report) for Product, Article, FAQ, Breadcrumb, Organization as applicable
- **Log file / crawl budget check** (if available): crawler hits concentrated
  on indexable, high-value pages, not parameter/faceted junk

### On-Page & Content Quality (20% weight)

- **Title tags**: unique per page, primary keyword near the front,
  ≤60 characters (avoid SERP truncation)
- **Meta descriptions**: unique, include a value prop/CTA, ≤155 characters
  (compression note: not a ranking factor, but drives CTR)
- **Header hierarchy**: single H1 per page, logical H2/H3 nesting matching
  search intent sub-topics
- **Keyword mapping**: one primary target query per page; flag pages
  competing for the same query (cannibalization — see below)
- **Content depth vs SERP**: compare word count / topic coverage against
  top-3 ranking competitors for the same query; flag thin pages
  (content page with <50% of the median competitor depth on a
  commercially important query)
- **E-E-A-T signals**: author bylines + credentials on YMYL-adjacent
  content, publish/updated dates visible, citations/sources linked
- **Internal linking**: money pages receive internal links from relevant
  high-authority pages (blog → category → product); no internal link
  equity trapped on low-value pages

**Keyword cannibalization check:** query Search Console Performance by
page + query. Flag any query where ≥2 owned URLs both receive impressions
and neither is clearly dominant (>80% share) — these split ranking signal
and should be consolidated or differentiated.

### Core Web Vitals & UX (15% weight)

Reuses the CWV thresholds already defined in `ads-landing` for paid
landing pages — apply the same pass/warning/fail bands here, but scored
across the organic-entry page set (highest-organic-traffic URLs), not
just ad landing pages:

| Metric | Pass | Warning | Fail |
|--------|------|---------|------|
| LCP | <2.5s | 2.5-4.0s | >4.0s |
| INP | <200ms | 200-500ms | >500ms |
| CLS | <0.1 | 0.1-0.25 | >0.25 |
| Mobile usability errors (Search Console) | 0 | 1-5 pages | >5 pages |

- **Field data (CrUX) vs lab data**: prefer Search Console's Core Web
  Vitals report (field data) over a single Lighthouse run; flag if lab
  and field disagree by >1 full grade band
- **Mobile-first indexing readiness**: mobile and desktop content parity
  (no content hidden/removed on mobile version)

### Authority / Backlink Profile (15% weight)

- **Referring domain growth trend**: flat or declining referring-domain
  count over 6 months is a leading indicator of ranking stagnation
- **Toxic link ratio**: spammy/low-quality referring domains (via
  Search Console "Links" report combined with a third-party backlink
  tool if available) — FAIL if toxic ratio exceeds what a disavow file
  already covers
- **Anchor text distribution**: not over-optimized (branded/naked-URL
  anchors should dominate; exact-match commercial anchors >30% is a
  manipulation signal risk)
- **Broken backlinks**: high-value referring pages linking to 404s on
  the site (link equity being wasted) — redirect to the closest live
  equivalent
- **Competitor link gap**: domains linking to ≥2 competitors but not the
  client, sorted by domain authority, as outreach targets

### Organic Performance & SERP Visibility (15% weight)

- **Ranking distribution**: share of tracked keywords in positions 1-3,
  4-10, 11-20, 20+; healthy accounts show growth in the 1-3 and 4-10 bands
  quarter over quarter
- **CTR vs position benchmark**: actual CTR per average position compared
  to the organic CTR curve in `ads/references/benchmarks.md`; flag pages
  ranking well but underperforming CTR (title/meta rewrite opportunity)
- **SERP feature ownership**: featured snippets, People Also Ask, sitelinks,
  and (for local-relevant queries) Local Pack presence — flag high-value
  queries where a competitor owns the feature and the client's on-page
  structure could realistically capture it
- **Branded vs non-branded query share**: healthy accounts grow
  non-branded share over time; branded-dominant traffic signals over-reliance
  on existing brand equity rather than topical authority growth
- **Query/impression decay**: queries that lost >30% impressions over the
  last 90 days vs the prior 90 — flag for content refresh triage

## Paid/Organic Synergy (cross-check with `ads-google`)

Run this section whenever the account also runs Google Ads. This is the
single highest-leverage check for accounts spending on both channels:

- **Cannibalization**: keywords where the client ranks organic position
  1-3 AND runs paid ads on an exact/close-variant match with low
  incrementality evidence (no lift test on file) — flag as a budget
  reallocation candidate, not an automatic pause (branded defense against
  competitor bidding is a valid reason to keep paid on a #1 organic term)
- **Funding gap**: high commercial-intent, high-volume keywords where
  organic ranks >20 (unlikely to rank soon) and no paid campaign targets
  them — flag as a paid budget opportunity
- **Message consistency**: for terms running both, confirm the organic
  landing page and the paid landing page tell a consistent story (see
  `ads-landing` message-match scoring) — inconsistent messaging between
  the two entry points confuses returning searchers and hurts both
  channels' Quality/Relevance signals

## SEO Health Score Algorithm

```
SEO Health Score = (Technical x 0.25) + (On-Page/Content x 0.20)
                  + (Core Web Vitals x 0.15) + (Authority x 0.15)
                  + (Organic Performance x 0.15) + (Paid/Organic Synergy x 0.10)
```

Each component scored 0-100 using the same PASS=full/WARNING=50%/FAIL=0%
convention as `ads/references/scoring-system.md`. If the account runs no
paid campaigns, exclude Paid/Organic Synergy and re-normalize the
remaining five weights proportionally. Grade thresholds match the
account-wide convention: A (90-100), B (75-89), C (60-74), D (40-59),
F (<40).

## Output

### SEO Health Score

```
SEO Health Score: XX/100 (Grade: X)

Technical SEO:         XX/100  ████████░░  (25%)
On-Page & Content:      XX/100  ███████░░░  (20%)
Core Web Vitals:        XX/100  ██████████  (15%)
Authority/Backlinks:    XX/100  █████░░░░░  (15%)
Organic Performance:     XX/100  ████████░░  (15%)
Paid/Organic Synergy:    XX/100  ██████░░░░  (10%)
```

### Deliverables

- `SEO-AUDIT-REPORT.md`: full findings with pass/warning/fail per category
- Cannibalization list: pages/queries competing with themselves
- Content refresh priority list (query/impression decay + thin-content pages)
- Cross-channel action list: cannibalization flags + funding gaps to hand
  to whoever owns the `ads-google` / `ads-budget` reallocation decision
- Quick Wins sorted by estimated traffic impact
