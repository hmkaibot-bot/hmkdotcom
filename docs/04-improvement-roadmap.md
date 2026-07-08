# HelmetKing Rebuild — Improvement Roadmap

*Sequenced so that revenue-protecting fixes land first, the rebuild lands safely, and differentiators compound afterwards. References: audit findings (C1–C10) in `01-current-site-audit.md`, architecture in `03-proposed-architecture.md`.*

## Phase 0 — Stop the bleeding on the CURRENT site (week 1–2, no rebuild dependency)

These are cheap patches to the existing Remix app / Shopify settings worth doing even though the storefront will be replaced — they protect SEO equity you'll need at cutover.

| # | Action | Fixes |
|---|---|---|
| 0.1 | Serve a valid sitemap at `www.helmetking.com/sitemap.xml` (proxy Shopify's, or fix the route) — or at minimum point robots.txt's `Sitemap:` line at a working URL | C1 |
| 0.2 | Return 404 (not 500) for unknown page slugs; fix `/zh-cn` homepage route | C4, C6 |
| 0.3 | Replace the Shopify-default `sameAs` social links and `twitter:site` with HelmetKing's real profiles | C7 |
| 0.4 | Add `og:image` sitewide; add hreflang cluster tags for `/`, `/en`, `/zh-cn` | C5, C8 |
| 0.5 | Raise `cache-control` to `s-maxage=300, stale-while-revalidate` on HTML | C2 (partial) |

## Phase 1 — Data layer on Shopify (weeks 1–6, parallel to Phase 0/2)

1. Define metafield schema + metaobjects (`bike_model`, `brand_size_chart`) per §3 of the architecture doc.
2. Backfill helmets first (highest AOV): certs, weight, type, size chart, video link. Scriptable via Admin API + AI-assisted extraction from existing descriptions; human spot-check per brand.
3. Tag-convention cleanup; collection consolidation 498 → ~150; write per-collection meta descriptions (bilingual).
4. Fitment data for top ~30 HK bike models across parts/accessories catalog.

## Phase 2 — Theme rebuild & cutover (weeks 3–10)

1. Select base theme (fast, feature-dense references: Impulse, Prestige, or Dawn-based custom) and build the spec in architecture §4.
2. Configure Translate & Adapt for EN / 繁中 / 简中; merge 9 blogs → 1 translated blog with 301s.
3. Migrate Sanity content into theme sections/metaobjects; retire Sanity.
4. Integrate app blocks: Loox (+ JSON-LD rating), Marsello, PreProduct, Search & Discovery filters.
5. Payments surface: enable/display FPS, PayMe, AlipayHK, Atome; per-location pickup; SF Express/locker rates.
6. Pre-launch crawl + CWV validation; cutover per architecture §6 (www becomes primary domain).

**Exit criteria:** green CWV on mobile PDP/PLP, working sitemap+hreflang in Search Console for all locales, all 3 checkout locales verified, zero 5xx on crawl.

## Phase 3 — Differentiators (weeks 8–16, post-cutover)

| Initiative | Inspired by | Notes |
|---|---|---|
| **Shop-by-Bike hub** (per-model landing pages: parts, luggage, phone mounts that fit) | Webike's vehicle-model browse | Needs Phase 1 fitment data; start with 30 models, grow via demand |
| **Helmet comparison tool** (side-by-side spec table from metafields) | Champion Helmets comparisons, RevZilla | Cheap once metafields exist |
| **Video reviews on PDP** (start with top-50 sellers; reuse supplier/brand video where licensed; film short-form vertical for TikTok/IG reuse) | RevZilla, Champion Helmets | The single biggest conversion lever in this vertical |
| **Size-guide hub + fit quiz** ("head shape + measurement → recommended models in stock") | RevZilla fit resources | Reduces returns, builds email list |
| **Loyalty revamp**: points visible on PDP/cart, tier perks (early access to pre-orders, track-day partner discounts) | RevZilla ZillaCash | Evaluate Marsello vs native Shopify + Klaviyo before renewing |
| **Beginner funnel productization**: licence-journey content → "Learner Package" bundles, P-plate offers, rental/tour cross-sell | (unique to HelmetKing) | The existing 24-article licence series is the acquisition moat; wire it to commerce |
| **Back-in-stock + drop alerts** (helmet graphics sell out; pre-order pipeline exists) | Webike reservations | PreProduct + Klaviyo |
| **Helmet fit guarantee** (free size exchange, published plainly) | Webike's parts-fitment guarantee (10%-in-points compensation); RevZilla's "no nonsense" returns | Policy page + PDP badge; removes the #1 objection to buying a helmet online |
| **PDP Q&A** at model-family level | RevZilla (131 Q&A on one helmet family) | App block or metaobject-backed; seeds long-tail SEO |
| **Ranking pages**: best-seller / most-viewed / top-rated per category | Webike's three weekly ranking ladders | Automated collections sorted by sales; low effort |
| **Merchandising zones**: women's rider zone, learner bundles, urban/scooter style, racer-signature collections | Motomart (women's, MM93/FQ20), RiderShop (learner package), Champion (Urban/Scooter as first-class style) | Curated collections + landing pages; learner bundle wires into the existing licence-funnel content |
| **Policy consistency audit** (marketing claims vs policy pages) | Champion Helmets' "100-day returns" meta vs 30-day policy contradiction | Checklist item at every campaign launch |

## Phase 4 — Ongoing operations

- Monthly: Search Console coverage & CWV review; broken-link crawl; collection meta audit for new collections.
- Quarterly: metafield completeness report (script: % of active products with certs/weight/fitment filled).
- Content cadence: 2 ZH + 1 EN translated article/week minimum; every product-adjacent article embeds product cards.
- Measurement: GA4 ecommerce funnels per locale; search-term reports feeding merchandising; review-request automation health.

## Explicit non-goals of the rebuild

- **No platform migration** — Shopify stays; customers, orders, URLs preserved.
- **No big-bang redesign of brand identity** — this is an architecture/UX/data rebuild; visual refresh rides along in the theme build.
- **No marketplace/multi-vendor ambitions** in this phase (Webike-scale catalog federation is out of scope for a 7k-SKU retailer).
