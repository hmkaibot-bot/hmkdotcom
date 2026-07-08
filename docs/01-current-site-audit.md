# HelmetKing.com — Current Site Audit

*Audit date: 2026-07-08. All findings below were directly measured/observed against the live site and the connected Shopify admin unless marked otherwise.*

## 1. Current Architecture (as-is)

```
┌─────────────────────────────────────────────────────────────┐
│                        Visitors                             │
└────────────────────────────┬────────────────────────────────┘
                             │
                ┌────────────▼────────────┐
                │   www.helmetking.com    │
                │  Custom Remix storefront │  ← server: Vercel
                │  (route pattern ($lang)) │     x-vercel-cache: MISS
                └───┬─────────────────┬───┘     cache-control: max-age=1
                    │                 │
     ┌──────────────▼───┐   ┌─────────▼──────────┐
     │  Shopify Advanced │   │    Sanity CMS      │
     │  (catalog, cart,  │   │ (homepage content, │
     │   checkout at     │   │  banners, curated  │
     │   checkout.       │   │  merch sections)   │
     │   helmetking.com) │   │  project 7m88emnx  │
     └──────────────────┘   └────────────────────┘

Third-party services detected on the frontend:
- Loox        — product reviews (loaded against helmetking-0001.myshopify.com)
- Marsello    — loyalty program (points / tiers, /pages/loyalty-program)
- PreProduct  — pre-order management (preproduct.onrender.com embed)
- Progressier — PWA manifest / installable app
- GA4 (G-EKWP0X2TCX) + TikTok pixel
- jsDelivr CDN for some assets
```

**Store scale (from Shopify Admin, live):**

| Metric | Value |
|---|---|
| Products | 7,150 |
| Collections | 498 |
| Locales published | `en` (primary), `zh-CN`, `zh-TW` |
| Locations | 2 (Helmet King Shop, Warehouse 2) |
| Shopify plan | Advanced |
| Blogs / articles | 9 blogs, ~121 articles (separate "English *" blogs for EN content) |
| Product metafield definitions | only 5 (review rating ×2, overseas-shipping flag, Google Shopping flag, accessory size) |

The storefront is a **custom headless build**: Remix (`window.__remixContext`, `/build/routes/($lang)/...` bundles) deployed on Vercel, consuming the Shopify Storefront API for commerce and Sanity for editorial/merchandising content. Checkout hands off to Shopify checkout on `checkout.helmetking.com`.

Related side businesses are cross-linked from the site footer/pages (26king.hk, rentalbike.hk, rental819.hk, guided tours, learner packages, P-plate offers) — the brand is a *rider services family*, not just a shop.

## 2. Critical Defects (fix regardless of rebuild)

| # | Severity | Finding | Evidence |
|---|---|---|---|
| C1 | 🔴 Critical | **`/sitemap.xml` returns HTTP 500** ("Unexpected Server Error"), yet `robots.txt` declares `Sitemap: https://www.helmetking.com/sitemap.xml`. Search engines have no working catalog index for the www domain. The auto-generated Shopify sitemap only exists on `checkout.helmetking.com/sitemap.xml`, the checkout domain. | Measured: 500 on www, 200 on checkout domain |
| C2 | 🔴 Critical | **No edge/CDN caching at all.** Every HTML response is `cache-control: public, max-age=1` with `x-vercel-cache: MISS` on repeat hits. Cold homepage TTFB measured at **7.1s**, warm samples ranged 0.4–4.3s. Collection page TTFB ~2.1s. | Measured via curl timings + headers |
| C3 | 🔴 Critical | **Enormous HTML payloads** — Remix loader state is serialized in full into every page: homepage 859 KB, product page 930 KB, search page 1.26 MB, collection page **1.7 MB** of HTML before a single image loads. Mobile users on cellular pay this on every navigation. | Measured download sizes |
| C4 | 🔴 High | **Unknown `/pages/*` slugs return HTTP 500** instead of 404 (e.g. `/pages/delivery`, `/pages/shipping-policy`). Products correctly 404. Crawlers treat 500s as site health failures. | Measured |
| C5 | 🔴 High | **No `hreflang` anywhere** despite three published locales (`/`, `/en`, `/zh-cn`). Google cannot associate the ZH-TW / EN / ZH-CN variants → duplicate-content dilution and wrong-language results for the ~50/50 bilingual HK audience. Canonicals are per-locale self-references, which makes the variants compete. | 0 hreflang tags on home/PDP/PLP |
| C6 | 🟠 High | **Simplified-Chinese homepage is broken**: `/zh-cn` → 404 while `/zh-cn/products` → 200. The locale is published in Shopify but its landing route errors. | Measured |
| C7 | 🟠 High | **JSON-LD Organization `sameAs` points to Shopify's own social accounts** (`twitter.com/shopify`, `facebook.com/shopify`, `instagram.com/shopify`…), and `twitter:site` meta is `@shopify`. A template default was never replaced — Google is being told HelmetKing's official social profiles are Shopify's. | Homepage JSON-LD + meta |
| C8 | 🟠 Medium | **No `og:image` on the homepage** — link shares on WhatsApp/Facebook/Signal render without a preview image. (WhatsApp is a primary HK sharing channel; the site itself promotes wa.me links.) | 0 og:image tags on home |
| C9 | 🟠 Medium | **Collection pages reuse the generic site meta description** (the same 頭盔王 boilerplate) instead of per-collection copy — across ~498 collections. Titles are localized but thin (e.g. 全罩式頭盔). | PLP meta inspection |
| C10 | 🟡 Medium | Malformed head: two `<head>` fragments are emitted (a Progressier `<head>` block precedes the real one). Parsers tolerate it, but it signals fragile SSR templating. | Homepage HTML |

## 3. SEO & Discoverability

**What works:** per-locale canonicals; `Product`, `Offer`, `Brand`, `BreadcrumbList` JSON-LD on PDPs; sane robots.txt disallows; clean URL structure (`/collections/…`, `/products/…`, `/blogs/…`); localized `<title>`s.

**Gaps beyond the critical defects above:**
- Structured data present but starved: no `aggregateRating` wired from Loox into `Product` schema on the pages sampled, no `Organization` logo, no `LocalBusiness` schema for the physical shop (opening hours, address) — relevant since store pickup exists.
- The bilingual blog is modeled as *parallel blogs* ("BIKER GEARS" vs "English Feature Products") rather than translated content — split URL equity, unsynchronized content, and the EN library is much thinner (17 EN articles vs ~104 ZH).
- No FAQ/HowTo schema on guide content; helmet-buying guides are a natural rich-result target.
- Search page (`/search?q=`) is indexable-ish and weighs 1.26 MB; should be noindexed and lightweight.

## 4. Performance

| Page | HTML size | TTFB (measured) |
|---|---|---|
| Home (zh-TW) | 859 KB | 0.4s – **7.1s** (high variance, no cache) |
| Home (/en) | 861 KB | ~1.1s |
| PDP (Scorpion EXO-R1) | 930 KB | ~0.8s |
| Collection (full-face) | **1,708 KB** | ~2.1s |
| Search results | 1,259 KB | — |

- HTML alone exceeds most sites' *entire page weight budget*; on 4G this is seconds of pure document download before hydration, then the full Remix bundle re-parses the same data.
- `max-age=1` + persistent `MISS` means Vercel serves every request from a serverless render that fans out to Shopify Storefront API + Sanity — explaining the TTFB variance (7s worst-case observed = origin fan-out on cold paths).
- Images: mixed Shopify CDN (properly resized, `width=400`) and Sanity CDN (some raw 2553×847 headers); no obvious AVIF strategy.
- Google PageSpeed lab data could not be captured during this audit (shared API quota); the payload/TTFB numbers above are direct measurements and sufficient to conclude Core Web Vitals (LCP, INP) are at risk.

## 5. Product Data & Merchandising

- **7,150 products but essentially no structured attributes.** No metafields for: safety certification (ECE 22.06 / SNELL / FIM / SHARP rating), helmet weight, shell material, shell sizes, visor included, Bluetooth-ready, waterproof rating, CE armor level, fitment (bike make/model/year for parts). Everything lives in free-text descriptions → can't filter, can't compare, can't feed Google Shopping attributes properly.
- Collections are the only taxonomy: 498 of them, mixing product type (`helmet-full-face`), riding style (`style-retro`, `style-race-sport`, `style-mx`, `style-adventure`, `style-urban-street`), glove sub-styles, brand families (e.g. an "ASTRO FAMILY" smart collection keyed on `TAG EQUALS astro`), sale, and pre-order. Tag-driven smart collections are the de-facto data model — workable, but tags are a flat namespace with no validation.
- PDP experience (sampled EN Scorpion EXO-R1 EVO): variant/size selectors and related products render, but **no spec table, no size guide, no safety-cert callout, no delivery estimate, no visible reviews, and no payment-method reassurance** on the page. For a >HK$4,000 racing helmet, buyers get a title, price, photos, and an Add-to-Cart.
- Stock display is inconsistent (some cards show Out of Stock, the rest imply availability).
- Pre-orders (PreProduct) and a loyalty program (Marsello points/tiers) exist — good levers, weakly surfaced.

## 6. Discovery & Navigation

- Primary nav slices by product type + riding style + brand page (`/pages/brands`) — a solid skeleton that matches how riders shop.
- No faceted filtering visible by the attributes that matter for helmets (size in stock, certification, weight class, price band) — filter scaffolding exists in the collection payload (`FilterPC`/`FilterMobile`, `filterType`) but the filters observed are generic (consumable material etc.).
- No browse-by-bike fitment for parts/accessories (tires, phone mounts, luggage racks are sold — these are fitment-sensitive).
- No comparison tooling, no "shop by head shape," no size-guide hub.

## 7. Trust, Payments, Local UX

- Payment reassurance on the storefront is nearly absent — only PayMe iconography detected on the homepage; everything else is deferred to Shopify checkout. HK shoppers scan for FPS / PayMe / AlipayHK / Octopus / Atome before committing.
- Best-price-guarantee page exists (`/pages/best-price-guarantee`) — good differentiator, not surfaced on PDPs where the decision happens.
- Physical store + 2 locations exist; pickup options and store info are not prominent in the buying flow (no LocalBusiness schema, no in-stock-at-store indicator).
- WhatsApp/LINE contact links exist — good; no visible live-chat widget.
- PWA (Progressier) is installed — unusual and potentially valuable, but with 1.7 MB HTML pages the PWA can't be fast.

## 8. Content

- ~121 articles across 9 blogs: beginner lessons, licence journey ("START YOUR RIDE IN HONG KONG", 24 articles), maintenance, modifications, lifestyle/bike reviews — a genuinely strong, differentiated library for the HK market.
- Weaknesses: EN/ZH split into parallel blogs (see §3); articles don't visibly cross-sell products; no video strategy despite the reference competitors (RevZilla, Champion Helmets) building their moats on video reviews.

## 9. What's Genuinely Good (keep these)

1. **Shopify Advanced as the commerce core** — catalog, multi-location inventory, multi-locale, checkout all work; no reason to leave the platform.
2. **URL structure** is conventional and migration-friendly.
3. **Riding-style + product-type dual taxonomy** matches rider mental models.
4. **Content library** (esp. the beginner/licence funnel — a customer-acquisition asset none of the local competitors have).
5. **Loyalty (Marsello), pre-orders (PreProduct), reviews (Loox)** — the retention toolkit exists.
6. **Rider-services ecosystem** (rentals, tours, learner packages) — unique cross-sell surface.
7. PDP JSON-LD basics present.

## 10. Root-Cause Summary

The 2020s-era decision to go headless (Remix + Vercel + Sanity over Shopify) bought design freedom but the implementation never got the hard parts of headless right: caching, payload discipline, error handling, sitemap/hreflang generation, and structured-data hygiene — things a stock Shopify theme provides for free. The site is now paying a **complexity tax with none of the headless dividend**: slower than a theme store, weaker SEO than a theme store, and every fix requires developer time.

The rebuild decision is therefore not "make it prettier" — it is **choosing an architecture whose defaults do this work automatically**, then spending the saved effort on the things that differentiate: structured product data, fitment, bilingual content, and local-trust UX. See `03-proposed-architecture.md`.
