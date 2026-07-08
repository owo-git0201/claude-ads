---
name: ads-shopify
description: "Shopify store health audit covering Google Merchant Center feed quality, theme/checkout performance, cart and checkout CRO, and store unit economics (AOV, repeat purchase rate, LTV:CAC). Flags feed issues that directly cap Google Shopping/PMax performance and ads still running on out-of-stock or disapproved products. Use when user says Shopify, Shopify store, Shopify audit, Merchant Center, product feed, Google Shopping feed, store conversion rate, cart abandonment, checkout audit, or ecommerce store health."
argument-hint: "audit | google | shopify | ..."
user-invokable: false
tested_date: 2026-07-08
tested_with: claude-code v2.x
---

<!-- Added: 2026-07-08 | Wave 2 addition, standalone (no dedicated agent yet) -->

# Shopify Store Health Audit

> **Note:** This is a leaf sub-skill, run standalone via `/ads shopify` (no
> dedicated `audit-shopify` agent yet — see Wave 3 backlog in
> `ads/SKILL.md`). Checklist and thresholds live inline below, same pattern
> as `ads-amazon`, `ads-attribution`, and `ads-server-side-tracking`. A
> dedicated `shopify-audit.md` reference file lands in Wave 3 once check
> IDs are stable enough to catalog.

## Process

1. Collect Google Merchant Center diagnostics (Products > Diagnostics tab,
   disapproval/warning export), the live product feed (or feed rules
   config), and Shopify Analytics (Sales, Conversion, Behavior reports
   ≥30 days)
2. **Validate**: confirm Merchant Center diagnostics were pulled same-day
   or within 24h; disapproval counts shift daily and stale exports
   understate active issues
3. Read `ads/references/benchmarks.md` for e-commerce conversion benchmarks
4. Read `ads/references/scoring-system.md` for weighted scoring
5. If Google Shopping/PMax campaigns are active, cross-reference the
   product-level ad spend report against the feed diagnostics (see
   Merchant Center section below) — this is the highest-leverage check
6. Evaluate all applicable checks as PASS, WARNING, or FAIL
7. **Validate**: confirm every category below was evaluated (or explicitly
   marked N/A with reason) before calculating the score
8. Calculate Shopify Store Health Score (0-100)
9. Generate findings report with action plan

## What to Analyze

### Merchant Center Feed Health (30% weight)

The single biggest lever for accounts running Google Shopping/PMax: a
"Good" Shopping campaign cannot outperform a broken feed.

- **Disapproval rate**: share of active products disapproved in Merchant
  Center — FAIL if >2% of the catalog is disapproved (each disapproved
  product gets zero Shopping/PMax impressions)
- **Ads-on-out-of-stock**: cross-reference live Shopify inventory against
  Merchant Center `availability` — flag every product where ads spent
  money in the last 7 days while `availability = out_of_stock`; this is
  pure wasted spend and should be caught same-day, not weekly
- **Required attribute completeness**: GTIN (or valid `identifier_exists:
  false` justification), MPN, brand, `google_product_category`,
  condition — FAIL if any required attribute is missing on >5% of active
  products
- **Title optimization for Shopping**: front-loaded with brand + product
  type + key attributes (color, size, material) within the ~70-char
  visible window; generic titles ("Item123") are a WARNING even if
  technically approved
- **Image policy compliance**: no watermarks/promotional text/borders on
  the primary image (common disapproval cause); ≥800x800px recommended
  resolution
- **Price/availability sync freshness**: feed price and availability match
  the live storefront within the platform's sync window (Shopify's native
  Google & YouTube channel app syncs near-real-time; custom feeds on a
  cron schedule should run ≥1x/day, more for high-velocity SKUs)
- **Feed rules vs manual overrides**: prefer feed rules (computed from
  Shopify product data) over one-off manual overrides in Merchant Center,
  which silently drift out of sync when the source product changes
- **Product review / seller rating eligibility**: structured data or
  aggregator feed active if the catalog has enough review volume to
  qualify (review stars measurably lift Shopping CTR)

### Store & Theme Performance (20% weight)

Reuses the CWV thresholds from `ads-landing` (LCP <2.5s / INP <200ms /
CLS <0.1 = pass), scored across the store's highest-traffic templates
(home, collection, product, cart):

- **App script bloat**: count of third-party app scripts injected in
  `theme.liquid`/checkout; FAIL if >10 apps inject blocking scripts on
  the product or checkout page — each added app is a measurable LCP/INP
  tax on a storefront
- **Image optimization**: product images served via Shopify CDN with
  responsive `srcset`/WebP, not oversized originals
  (this is close to automatic on Shopify 2.0 themes; flag legacy themes
  or apps that bypass the CDN)
- **Theme conversion-friendliness**: sticky add-to-cart on mobile PDP,
  visible trust badges near price/CTA, clear shipping/returns info above
  the fold on product pages
- **Search & filtering**: on-site search returns relevant results for
  top 20 search terms (Shopify Analytics > Search behavior report);
  collection filtering doesn't produce empty-result dead ends

### Checkout & Cart CRO (20% weight)

- **Cart abandonment rate**: compare against the ~70% e-commerce median;
  FAIL if materially above category benchmark without a documented reason
  (e.g., B2B wholesale minimums)
- **Checkout steps**: Shopify's native checkout is already low-friction;
  flag any customization/app that added steps back in (extra upsell
  interstitials before payment, forced account creation)
- **Guest checkout available** and not buried behind a login wall
- **Payment method coverage**: Shop Pay / accelerated checkout enabled,
  relevant regional payment methods present (e.g., Klarna/Afterpay for
  higher-AOV catalogs, regional wallets for international traffic)
- **Shipping cost transparency**: shipping cost/threshold shown before
  the final checkout step, not first revealed at payment (a leading
  cause of last-step abandonment)
- **Post-purchase upsell load**: upsell apps on the thank-you page don't
  delay order confirmation rendering (measure as part of INP on that
  template)
- **Abandoned checkout recovery**: automated recovery email/SMS flow
  active and firing within the platform-recommended window (typically
  first touch within 1 hour, follow-up within 24h)

### Store Analytics & Unit Economics (15% weight)

Feed into `ads-math` for CPA/ROAS/LTV:CAC modeling rather than duplicating
the calculator here — this section audits data quality, not the formulas:

- **AOV trend**: tracked and segmented by acquisition channel (paid vs
  organic vs email) — blended AOV alone hides which channel needs a
  different bid/creative strategy
- **Repeat purchase rate / subscriber share**: tracked at the store level;
  low repeat rate on a consumable/replenishment catalog is a signal that
  paid CAC targets are underpriced relative to true LTV
- **Sell-through by collection**: identify collections/SKUs driving ad
  spend with low sell-through (informs which products `ads-google`
  should prioritize in PMax asset groups vs deprioritize)
- **Discount code leakage**: sitewide/influencer discount codes not
  properly attributed in Shopify Analytics, inflating apparent paid ROAS
  when the discount — not the ad — drove the conversion

### Catalog & Collection Structure (15% weight)

- **Collection-to-campaign alignment**: Shopping/PMax asset groups mapped
  to real merchandising collections (best-sellers, new arrivals, clearance),
  not left as one flat catalog-wide group
- **Variant handling**: color/size variants correctly grouped as a single
  product with variant-level Shopping data (not duplicated as separate
  disconnected listings, which splits review/CTR signal)
- **Out-of-stock handling policy**: a defined policy (auto-hide from
  collections, "notify me" capture, or keep visible) rather than ad hoc —
  ties directly into the ads-on-out-of-stock check above
- **Internal linking to underperforming high-margin collections**: from
  nav/homepage, so organic and returning-visitor traffic reaches them
  without relying solely on paid

## Output

### Shopify Store Health Score

```
Shopify Store Health Score: XX/100 (Grade: X)

Merchant Center Feed:    XX/100  ██████████  (30%)
Store & Theme Perf:       XX/100  ████████░░  (20%)
Checkout & Cart CRO:      XX/100  ████████░░  (20%)
Store Unit Economics:     XX/100  ██████░░░░  (15%)
Catalog & Collections:    XX/100  ██████░░░░  (15%)
```

### Deliverables

- `SHOPIFY-STORE-REPORT.md`: full findings with pass/warning/fail per category
- Feed fix list sorted by estimated impression/revenue recovery, starting
  with ads-on-out-of-stock and disapprovals (same-day fixable)
- Checkout/cart CRO quick wins sorted by estimated CVR impact
- Sell-through-by-collection matrix to hand to `ads-google` for PMax asset
  group prioritization
- Unit economics data-quality flags feeding into `ads-math`
