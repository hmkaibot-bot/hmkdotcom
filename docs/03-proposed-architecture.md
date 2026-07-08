# HelmetKing Rebuild — Proposed Architecture

*Companion to `01-current-site-audit.md`. The audit's conclusion: the commerce core (Shopify Advanced) is healthy; the custom Remix/Vercel/Sanity storefront is where nearly every defect lives.*

## 1. Decision Framework

Three realistic options were evaluated:

| | **A. Shopify theme (Online Store 2.0)** | **B. Shopify Hydrogen + Oxygen** | **C. Keep custom Remix/Next on Vercel, re-engineer** |
|---|---|---|---|
| SEO plumbing (sitemap, hreflang, canonicals, 404s) | ✅ Automatic, battle-tested | ⚠️ You build it (but Hydrogen ships good primitives) | ❌ You build & maintain all of it (this is what failed) |
| Performance defaults | ✅ Shopify CDN, ~100 KB pages | ✅ Edge-cached at Oxygen, sub-second TTFB achievable | ⚠️ Possible, but requires cache discipline the current build never achieved |
| App ecosystem (Loox, Marsello, PreProduct, search apps) | ✅ Native app blocks, zero glue code | ⚠️ Headless integrations needed per app | ⚠️ Same as B, plus non-standard stack |
| Multilingual (EN / 繁中 / 简中) | ✅ Translate & Adapt + native hreflang | ⚠️ Manual via Storefront API `@inContext` | ❌ Currently broken (no hreflang, zh-CN 404) |
| Design freedom | ⚠️ High within theme framework (sections, app blocks, custom CSS/JS) | ✅ Total | ✅ Total |
| Dev cost to build | **Low** (theme customization) | High | High |
| Dev cost to operate | **Near zero** — merchandisers self-serve in the theme editor | Ongoing dev dependency | Ongoing dev dependency (status quo) |
| Fit for 7,150-SKU retail catalog | ✅ | ✅ | ✅ |
| Risk | Low | Medium | High (proven failure mode) |

### Recommendation: **Option A — rebuild on a Shopify Online Store 2.0 theme**, heavily customized.

> **✅ DECISION (2026-07-08): Option A approved by the owner.** Execution spec: [`05-theme-rebuild-brief.md`](05-theme-rebuild-brief.md).

Rationale:
1. **Every critical defect in the audit (C1–C10) becomes a non-issue by default.** Shopify generates sitemaps, hreflang, canonicals, 404s, og:images, and edge-cached ~100 KB pages automatically. You cannot ship a broken sitemap from a theme.
2. The differentiators worth investing in — structured product data, fitment, bilingual content, trust UX — are *data and merchandising* work, not framework work. A theme lets 100% of budget go there.
3. The current headless stack demonstrably exceeded the team's maintenance capacity (broken sitemap/locale routes/500s shipped and stayed shipped). Choose the architecture that fails safe.
4. Loox, Marsello, PreProduct, and modern search/filter apps all snap in as app blocks with zero integration code.

Choose **Option B (Hydrogen)** only if there is a committed in-house developer and a hard requirement a theme cannot meet (e.g. a fully custom fitment configurator UI). The migration path A→B stays open; the data-layer work below is identical for both.

## 2. Target Architecture

```
                        ┌──────────────────────────────┐
                        │   www.helmetking.com          │
                        │   Shopify Online Store 2.0    │
                        │   (custom theme, 3 locales    │
                        │    via Translate & Adapt,     │
                        │    native sitemap/hreflang,   │
                        │    Shopify global CDN)        │
                        └──────────────┬───────────────┘
                                       │
      ┌─────────────┬──────────────────┼──────────────────┬─────────────┐
      │             │                  │                  │             │
┌─────▼─────┐ ┌─────▼──────┐   ┌───────▼───────┐  ┌───────▼──────┐ ┌────▼─────┐
│ Catalog / │ │ Search &   │   │ Content        │  │ Retention    │ │ Local    │
│ Data layer│ │ Discovery  │   │                │  │              │ │ trust    │
│           │ │            │   │ Shopify blogs  │  │ Loox reviews │ │ FPS/     │
│ Metafields│ │ Shopify    │   │ (1 blog,       │  │ Marsello or  │ │ PayMe/   │
│ &         │ │ Search &   │   │  translated,   │  │ Shopify+     │ │ AlipayHK │
│ Metaobjects│ │ Discovery │   │  not parallel) │  │ Klaviyo      │ │ /Atome   │
│ (specs,   │ │ app (free) │   │ + metaobject   │  │ flows        │ │ pickup + │
│ certs,    │ │ or Algolia │   │ landing pages  │  │ PreProduct   │ │ SF Locker│
│ fitment,  │ │ if needed  │   │ (guides, size  │  │ pre-orders   │ │ delivery │
│ size      │ │            │   │  hub, brand    │  │              │ │ rates    │
│ charts)   │ │            │   │  stories)      │  │              │ │          │
└───────────┘ └────────────┘   └───────────────┘  └──────────────┘ └──────────┘
```

**What gets retired:** the Remix app, the Vercel deployment, and (recommended) Sanity — its homepage/banner content moves to theme sections + Shopify metaobjects so merchandisers manage everything in one admin. Keep Sanity only if the editorial team is deeply attached to it; two CMSs is how the bilingual blog drift happened.

**What stays:** Shopify Advanced, all product/customer/order data (no migration!), Loox, PreProduct, Marsello (evaluate vs. native Shopify combined with Klaviyo during Phase 2), Progressier PWA (re-point at the theme), GA4/TikTok pixels (move to Shopify Web Pixels / server-side where possible).

**Domain fix:** make `www.helmetking.com` the Shopify primary domain (today the primary is `checkout.helmetking.com`, which is why the only working sitemap lives there). Checkout then runs on the www domain like every standard Shopify store, and all SEO signals consolidate.

## 3. The Data Layer — where the rebuild value actually is

This is the largest single improvement identified in the audit and the enabler for filters, comparison, Google Shopping performance, and fitment. Define once, then backfill the catalog (scriptable via Admin API; ~7,150 products, prioritize helmets → gloves → jackets → parts).

### 3.1 Product metafield schema (per category)

**Helmets** (`custom.helmet_*`):
| Field | Type | Powers |
|---|---|---|
| `safety_certs` | list.single_line_text (ECE 22.06, DOT, SNELL M2025, FIM FRHPhe-01…) | Filter + PDP badge + Google attrs |
| `helmet_type` | single_line_text (full-face / open-face / modular / off-road) | Filter, breadcrumbs |
| `weight_grams` | number_integer | Filter ("< 1400 g"), spec table, compare |
| `shell_material` | single_line_text | Spec table, compare |
| `shell_sizes` | number_integer | Spec table (racers care) |
| `visor_included` / `pinlock_ready` / `comms_ready` | boolean | Filter chips, PDP icons |
| `size_chart` | metaobject_reference → brand size chart | PDP size-guide modal |
| `video_review` | url (YouTube) | PDP video block |

**Gloves/jackets/pants/boots:** CE armor level, waterproof membrane, season, material.
**Parts/accessories:** `fitment` → list.metaobject_reference (see 3.2).

### 3.2 Fitment via metaobjects (the Webike pattern, right-sized)

```
Metaobject: bike_model            Metaobject: brand_size_chart
├─ make   (Honda)                 ├─ brand (Shoei)
├─ model  (Dax 125)               ├─ measurement_guide (rich text, bilingual)
├─ years  (2023–2026)             └─ chart (table JSON / image)
└─ slug   (honda-dax-125)

Product.fitment = [bike_model refs] → powers:
- "Fits your bike" PDP badge
- /pages/shop-by-bike landing (popular HK models: NMAX, XMAX, PCX,
  Rebel 500, Dax, Monkey, MT-07, Z900RS…) — one merchandised page per model
- Filter on parts collections
```
Start with the ~30 most-ridden models in HK (the blog's bike-review articles are the demand signal — NMAX 155, XMAX, Rebel 500, ZX-6R, Dax 125 are already covered editorially). This is a metaobject + tagging effort, not an engineering project.

### 3.3 Taxonomy cleanup

Keep the dual product-type × riding-style collection scheme (it's good). Add governance: documented tag conventions (`brand:`, `style:`, `cert:`, `bike:` prefixes), smart collections driven by metafields where possible, and retire dead collections (498 → target ~150 with per-collection meta descriptions — fixes audit C9).

## 4. Storefront Requirements (theme build spec)

**Navigation & discovery**
- Mega-menu: Helmets (by type) / Riding Gear (by garment) / Parts & Accessories / **Shop by Style** (existing 5 styles) / **Shop by Bike** (new) / Brands / Sale / Blog.
- Faceted filters via Shopify Search & Discovery: size-in-stock, brand, price, cert, weight class, color. Filter by *variant availability* so "L in stock" actually works.
- Predictive search with product images, brands, and articles; searchable by SKU/part number.

**PDP (the money page)** — spec table from metafields; cert badges; size-guide modal per brand; Loox reviews *and* their aggregateRating in JSON-LD; delivery estimate + pickup availability per location ("In stock at To Kwa Wan shop"); payment icons (FPS, PayMe, AlipayHK, Visa/MC, Atome installments); best-price-guarantee link; embedded video review when available; sticky add-to-cart on mobile; back-in-stock alerts; pre-order state via PreProduct.

**Trust & local UX** — store page with map/hours + `LocalBusiness` schema; visible WhatsApp support entry; returns/warranty policy summarized on every PDP; HK delivery matrix (SF Express, lockers, pickup) on PDP and a dedicated page (fixes the 500-ing `/pages/delivery`).

**Content** — ONE blog, translated via Translate & Adapt (merge the 9 parallel blogs; 301 the old URLs); guide articles get product-card embeds; a "Size Guide Hub" and "Helmet Safety Certifications Explained" evergreen pages (rich-result bait + genuine utility); keep and expand the beginner/licence funnel — it is the best local moat.

**Retention** — loyalty points surfaced on PDP ("earn 42 points"); Klaviyo (or Marsello's built-in) flows: abandoned cart, back-in-stock, post-purchase review request feeding Loox, replenishment reminders (visor cleaners, chain lube).

## 5. Non-functional Targets

| Metric | Today (measured) | Target |
|---|---|---|
| HTML document size | 860 KB – 1.7 MB | < 120 KB |
| TTFB (HK users) | 0.4 – 7.1 s, uncached | < 300 ms (CDN HIT) |
| LCP mobile | unmeasured, at risk | < 2.5 s (green CWV) |
| Sitemap | HTTP 500 | ✅ auto, on www |
| hreflang | none | ✅ auto, 3 locales |
| Unknown-page handling | HTTP 500 | 404 with helpful template |
| Structured data | partial | Product+aggregateRating, LocalBusiness, FAQ, Article |

## 6. Migration Plan (zero-downtime)

1. **Build** the theme on the existing store as an unpublished theme (data layer work in parallel — metafields/metaobjects are invisible to the live Remix site).
2. **Content merge**: blogs consolidation + Sanity → sections/metaobjects; prepare 301 map (few needed — URL structure is already Shopify-native; the map is mostly `/blogs/*` consolidations and any Sanity-only landing pages).
3. **Dry run** on preview domain: full crawl (Screaming Frog), CWV check, checkout test in all 3 locales, app-block verification (Loox/Marsello/PreProduct).
4. **Cutover**: point `www` DNS at Shopify, set www as primary domain, publish theme, submit sitemap in Search Console for all locales, keep Vercel app dark for 30 days as fallback.
5. **Post-launch**: monitor Search Console coverage + CWV field data; backfill remaining metafields; launch Shop-by-Bike once ≥ 500 parts have fitment data.

Suggested sequencing lives in `04-improvement-roadmap.md`.
