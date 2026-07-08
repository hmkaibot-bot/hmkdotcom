# HelmetKing.com Rebuild — Audit & Proposal (hmkdotcom)

*Prepared 2026-07-08. Evidence-based: every claim about the current site was directly measured (curl timings, headers, payload/HTML inspection) or read live from the Shopify admin; competitor findings observed from their live sites (or archives where bot-walled).*

## The one-paragraph version

HelmetKing's commerce core is healthy — Shopify Advanced, 7,150 products, 498 collections, 3 locales, 2 locations, working loyalty/reviews/pre-order apps — but the custom headless storefront (Remix on Vercel + Sanity CMS) in front of it is quietly bleeding SEO and speed: the sitemap returns HTTP 500, there is no edge caching (cold TTFB measured at 7.1s), pages ship 0.9–1.7 MB of HTML, the three language variants have no hreflang, the Simplified-Chinese homepage 404s, and structured data tells Google that HelmetKing's social profiles are Shopify's. **Recommendation: retire the headless stack and rebuild on a customized Shopify Online Store 2.0 theme, then invest the freed-up effort where competitors are weakest — structured helmet data (certs/weight/head-shape/shell-size filters), bike-model fitment, Cantonese video reviews, surfaced HK payment rails, and a simple VIP cashback ladder.** No competitor in Hong Kong executes even half of this playbook today.

## Documents

| Doc | Contents |
|---|---|
| [`01-current-site-audit.md`](docs/01-current-site-audit.md) | As-is architecture, 10 evidenced defects (C1–C10), SEO/performance/data/UX findings, what to keep |
| [`02-competitive-analysis.md`](docs/02-competitive-analysis.md) | Motomart, RiderShop HK, Webike (HK/JP), RevZilla, Champion Helmets — scorecard, per-site deep dives, feature adoption map |
| [`03-proposed-architecture.md`](docs/03-proposed-architecture.md) | Decision matrix (theme vs Hydrogen vs re-engineered headless), target architecture, metafield/fitment data model, storefront spec, migration plan |
| [`04-improvement-roadmap.md`](docs/04-improvement-roadmap.md) | Phase 0 emergency fixes → data layer → rebuild & cutover → differentiators → operations |
| [`05-theme-rebuild-brief.md`](docs/05-theme-rebuild-brief.md) | **執行版 Build Brief**（決定採用方案 A 後的實施規格，繁中）：base theme 選型、metafield/metaobject 定義（連 GraphQL）、主題客製範圍、cutover checklist、驗收標準 |

## Headline findings

**Current site (details in doc 01):**
1. 🔴 `sitemap.xml` → HTTP 500 while robots.txt points crawlers at it (the working Shopify sitemap sits on the checkout domain)
2. 🔴 Zero CDN caching (`max-age=1`, permanent `x-vercel-cache: MISS`); TTFB 0.4–7.1s measured
3. 🔴 859 KB–1.7 MB HTML documents (Remix loader state serialized into every page)
4. 🔴 No hreflang across `/`, `/en`, `/zh-cn`; `/zh-cn` homepage is a 404; unknown `/pages/*` return 500
5. 🟠 JSON-LD `sameAs` → Shopify's own social accounts; no `og:image`; boilerplate meta descriptions across ~498 collections
6. 🟠 7,150 products with essentially **no structured attributes** (5 metafield definitions; no cert/weight/fitment/size-chart data) — nothing to filter, compare, or feed Google Shopping with

**Competition (details in doc 02):** Motomart is digitally stagnant (2021 Magento build behind a bot-wall, freight-collect shipping, no reviews/content); RiderShop is small but sets the local benchmark for payment rails (FPS/PayMe/Octopus) and loyalty (permanent 3%/5% VIP tiers); Webike HK owns fitment but ships from Japan with machine-translated content and no local rails; RevZilla and Champion Helmets show the winning playbook — structured helmet facets, video-wired commerce, ~5% cashback, plain policies — that nobody applies in HK.

## Recommended architecture (details in doc 03)

Shopify Online Store 2.0 theme (custom-built) + Translate & Adapt for EN/繁中/简中 + metafields/metaobjects data layer (safety certs, weight, head shape, shell sizes, brand size charts, `bike_model` fitment entities) + Shopify Search & Discovery faceting + existing app stack (Loox, Marsello, PreProduct) as native app blocks. Retire: Remix app, Vercel, Sanity. Fix: make `www` the primary Shopify domain. Zero data migration — it's a storefront swap on top of the store you already run.

## Sequencing (details in doc 04)

- **Phase 0 (wks 1–2):** emergency patches on the current site — sitemap, 404s, hreflang, og:image, social JSON-LD — to protect SEO equity before cutover
- **Phase 1 (wks 1–6):** metafield schema + backfill (helmets first), fitment metaobjects for ~30 popular HK bikes, collection cleanup 498→~150
- **Phase 2 (wks 3–10):** theme build, blog consolidation (9 parallel blogs → 1 translated), app blocks, payments/delivery surfacing, dry-run crawl, cutover
- **Phase 3 (wks 8–16):** shop-by-bike hub, helmet comparison, Cantonese video program, fit guarantee, loyalty revamp, Q&A, rankings, merchandising zones
