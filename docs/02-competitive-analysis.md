# HelmetKing Rebuild — Competitive Analysis

*Researched 2026-07-08 against live sites (plus Wayback snapshots where sites block automated access — marked). Five references: two HK locals (Motomart, RiderShop HK), the cross-border player active in HK (Webike), and two overseas leaders (RevZilla, Champion Helmets).*

## Summary Scorecard

| Capability | HelmetKing (today) | Motomart 車迷城 | RiderShop HK 鐵騎部品 | Webike (HK/global) | RevZilla | Champion Helmets |
|---|---|---|---|---|---|---|
| Platform | Headless Remix + Shopify | Magento 2 (2021 build) | Shopline | Custom (JP legacy) | Custom Elixir | Magento 2 |
| Helmet-spec filters (cert/size/shape) | ❌ | Size only | ❌ | ✅ cert (PSC/SG/JIS/MFJ), size | ✅✅ cert, shape, shell sizes, Pinlock | ⚠️ shell sizes, visor; no cert/weight |
| Fitment by bike model | ❌ | ❌ | ❌ | ✅✅ (their moat) | ✅ Shop Your Ride + Garage | n/a (helmets) |
| Reviews working | ⚠️ Loox installed, weakly surfaced | ❌ dead module | ❌ 0 reviews | ✅ 336k impressions, point-paid | ✅✅ 769/PDP + Q&A + AI summary | ⚠️ thin |
| Video strategy | ❌ | ❌ | ❌ | ⚠️ | ✅✅ 1.4M YT subs, video facet | ✅✅ YT-driven business |
| Loyalty | ⚠️ Marsello, weakly surfaced | ❌ | ✅ VIP tiers (3%/5% permanent) | ✅ ~1% points, deep earn actions | ✅ ZillaCash 5% + paid RPM | ✅ 5% + paid YT-sub points |
| HK payment rails | ⚠️ (checkout only, not surfaced) | ❓ opaque, WhatsApp-led | ✅✅ FPS/PayMe/Octopus/AlipayHK/Apple Pay | ❌ none local | n/a | n/a |
| Local delivery UX | ⚠️ | ⚠️ SF + locker but freight-collect | ✅ flat rates + free pickup | ❌ ships from Japan | n/a | ❌ punitive intl |
| Content/SEO | ✅ ~121 articles (best local) | ❌ none | ❌ empty blog | ✅ huge (JP) | ✅✅ Common Tread | ✅ weekly magazine |
| Bilingual EN/中文 | ✅ (broken plumbing) | ⚠️ ENG switcher | ✅ | ⚠️ machine-translated, mixed SC/TC | ❌ | ✅ 11 store views |

**Strategic read:** HelmetKing already owns the two assets hardest to build — a real content library and a full local retail operation (2 locations, 7k SKUs, loyalty, pre-orders). Every local competitor has crippling gaps (Motomart: aging bot-walled Magento, freight-collect shipping, no content; RiderShop: tiny catalog, no filters/reviews; Webike HK: fitment but cross-border friction everywhere). The overseas leaders show the playbook is **structured product data + video + simple cashback + unambiguous policies**. Nobody in HK executes it. The rebuild's job is to make HelmetKing the first.

---

## 1. Motomart 車迷城 — motomartco.com

*Method note: live site returns Cloudflare 403 to all non-browser traffic; findings from Wayback snapshots (2024-04 → 2025-10) and Google-indexed pages.*

- **Platform:** Magento 2 + Smartwave Porto theme, locale zh_Hant_HK; static-asset version stamp indicates a ~Sep 2021 build. Migrated from OpenCart (legacy URLs still indexed). Entirely behind aggressive Cloudflare bot protection — bad for SEO and invisible to AI shopping agents.
- **IA:** deepest local taxonomy — 7 top categories: helmets (9 subtypes incl. snow), rider gear (incl. airbags), 17 bike-accessory subcats, 11 oil/consumable subcats, casuals, **women's rider zone**, and "editor's picks" zones (beginner packs, Honda zone, **MM93/FQ20 racer-signature collections**, seasonal).
- **Brands:** 21+ observed (Shoei, Arai, AGV, Dainese, Alpinestars…) — the premium-brand overlap with HelmetKing is direct.
- **Discovery:** Magento layered nav (subcategory/brand/size/color/price). No cert filter, no fitment, no working reviews. Full-face helmets: 182 SKUs (2024 snapshot).
- **Commerce UX:** size charts on PDP; **shipping is 運費到付 (freight-collect — paid to SF courier on receipt)**, i.e. no all-in total at checkout; payments not published online (WhatsApp-led ordering); SF locker/station pickup and Lalamove same-day are offered. No loyalty. No blog.
- **Lesson:** the biggest physical player is digitally stagnant. Beat them with all-in checkout totals, published payments, working reviews, and content — but note their merchandising ideas worth borrowing (women's zone, racer-signature collections, beginner packs).

## 2. RiderShop HK 鐵騎部品 — ridershophk.com

- **Platform:** Shopline. Online-first since 2020; Prince Edward street shop + Tsing Yi warehouse; ~150 helmets on display in-store.
- **IA:** brand/agency-led (they distribute KYT, M2R, SOL, RST, PUTOLINE; official CARDO service centre) — strong brand storytelling, weak cross-brand shopping. Merchandised zones: learner package 學車必備套裝, female rider zone, winter zone, track-day experience.
- **Discovery:** search + brand filter only — no size/price/cert facets, no size guides, review module present but zero reviews in practice, blog exists but empty. Catalog in the low hundreds of SKUs.
- **Payments — the local benchmark:** Visa/MC, Apple Pay, **FPS, AlipayHK, PayMe, Octopus, WeChat Pay**, Shopline Pay, bank transfer, cash on pickup.
- **Delivery:** free store pickup; SF station flat HK$30 (<1kg) published clearly; oil delivered by van. HK-only.
- **Loyalty — the local benchmark:** $20 signup credit; 1 pt/HK$1; **VIP at HK$5,000 cumulative spend → permanent 3% off; VVIP at HK$10,000 → permanent 5%**; stacks with promos; works online + in-store; $20/$20 referral.
- **Lesson:** a much smaller retailer wins trust through payment-rail completeness, flat transparent shipping, and an instantly-understandable VIP ladder. All three are cheap to replicate and HelmetKing's checkout already supports most rails — they're just not *surfaced*.

## 3. Webike — webike.hk / japan.webike.net / webike.net

- **Platform:** proprietary legacy stack (Java + Zen-Cart-derived hybrid, jQuery front end, WordPress help/content, ~50 country storefronts incl. webike.hk). Dated UI but functionally the deepest moto commerce system anywhere.
- **The fitment system (their moat, and the pattern to copy):**
  - Cascading **Maker → Displacement → Model** selector as homepage hero, repeated as a "Narrow by ride" widget inside every category page; model is a first-class search parameter combinable with keyword/brand/price/etc.
  - **Model hub pages** — a mini-storefront per bike (Rebel 500: 2,937 compatible items, model-scoped new arrivals, OEM, used, 1,808 reviews, owner gallery, spec sheet, per-model bestseller + satisfaction rankings). Massive SEO surface.
  - Fitment data is year/frame-code aware (Rebel 500 splits 2019–22 vs 2023– type codes); products carry explicit compatible-model lists (~100 model IDs observed on one PDP) or a "universal" flag.
  - **Static crawlable URLs for every facet intersection** (model × category × brand: "Rebel 500 exhausts", "SHOEI full-face") rather than filter-only states — deliberate SEO architecture on top of an otherwise hash-bang AJAX search.
  - **My Bike registration** → one-click fitment filtering, bike-tagged reviews, bike-targeted deal emails.
  - **Fitment guarantee**: if an eligible part can't be installed, Webike compensates 10% of price in points and assists return/exchange — converts fitment anxiety into confidence.
- **Reviews:** 336k+ "impressions", point-incentivized and moderated, tagged with the reviewer's registered bike and structured attributes (usage situation, effectiveness) that roll up into satisfaction rankings; top-reviewer leaderboards.
- **Commerce UX:** per-size live stock ("2 left"), points earned shown per item, "effective price after points", concrete promises ("order now → ships Mon 12/11", destination-aware), stock-inquiry and quote-request flows, used marketplace and trade-in loop.
- **Webike HK weaknesses (HelmetKing's local advantage):** ships from Japan (EMS/FedEx/DHL), no local payment rails, no pickup, machine-translated descriptions with mixed Simplified/Traditional Chinese, JPY-denominated coupons, non-round prices (HK$3,909.23), customs risk.
- **Lesson:** copy the *data model* (bike entities, compatible-model lists, model hubs, fit guarantee) at HK scale (~30 popular models, not 3M products) and pair it with everything Webike HK can't do: local stock, local rails, local language, same-day availability.

## 4. RevZilla — revzilla.com

- **Platform:** custom in-house Elixir/Phoenix app ("Redline") on GCP + Cloudflare; Constructor.io search; big martech stack (Kameleoon, Sailthru, Attentive, Extole, BlueConic). Not an architecture to imitate — borrow features, not stack.
- **IA:** catalog sliced four ways simultaneously, all as crawlable landing pages — product type, attribute/feature (Bluetooth, carbon, CE AAA jeans), consistent riding-style set reused across every department, and brand + "helmet family" model pages. Editorial links (ECE vs Snell vs DOT, buying guides) embedded inside the commerce mega-menu.
- **Facets — the helmet benchmark:** safety cert (ECE 22.06/22.05, FIM, Snell M2025/20/15, MIPS), **head shape** (intermediate/long/round oval), **shell-size count (1–5)**, strap type, shell material, faceshield/Pinlock, "Has Video", open-box. Product tiles show earn-amount ("earn $93 in Rewards"), rating + count, and a video badge.
- **PDP (Shoei RF-1400):** 769 reviews + **131 Q&A at model-family level** + AI-generated review summary; embedded video review; cm size chart with measuring instructions; declared head shape and weight; per-variant "Ships within 24 hours"; open-box "Blemished" variant sold on the same PDP.
- **Loyalty & policy:** ZillaCash — $5 per $100 (5%), posts at shipment, 1-year rolling expiry; paid RPM tier ($39.99/yr: 5% back + free 2-day shipping/returns). **Returns: 90 days, "No Restock Fees / NO NONSENSE"** — policy clarity as a conversion weapon. Price match (scoped to US authorized dealers).
- **i18n: none** — USD-only. Their weakness abroad, irrelevant locally.
- **Lesson:** the full facet set + video-wired-into-commerce + Q&A + plain-language policies. Also a caution: their mega-menu/homepage is ~850 links and 513KB — depth without weight discipline.

## 5. Champion Helmets — championhelmets.com

- **Platform:** Magento 2 + Varnish (multi-day full-page cache), Amasty search, Zendesk chat. Proof that a modest stack does multi-currency helmet retail fine.
- **IA:** helmets-first specialist. Every slice combination is a static SEO URL: type × brand (~30) × material/tech (carbon, Gore-Tex, season, year) × riding style — including **"Urban/Scooter" as a first-class riding style** (directly relevant to HK's commuter market). Permanent Outlet + Black Friday trees.
- **Discovery:** model-level filters (Pista GP RR, Neotec 2…), shell sizes, visor/Pinlock facets — but **no cert/weight/price facets** despite weight/noise data being their video differentiator (a gap HelmetKing can exploit).
- **PDP (AGV K6 S):** brand size chart + how-to-measure diagram, per-size stock, bundles (helmet+visor, helmet+comms), "Seen cheaper elsewhere?" price-match link on the PDP, YouTube-subscribe CTA **paid in loyalty points (1,000 Champion Cash)**. Specs buried in prose, not a table.
- **Content model — the realistic template:** one presenter, weekly cadence, studio ("lab") + road-test formats, provocative comparison titles, every article/video funneling to a product URL; "100s of product videos". Much more achievable than RevZilla's newsroom for a HelmetKing-sized team — and doable in Cantonese.
- **Loyalty:** Champion Cash ≈5% back, credited at shipment, 1-year expiry, plus 1,000-point bounties for account/newsletter/YouTube-sub.
- **Caution — policy contradictions observed:** homepage meta advertises "100-Day Returns" vs a 30-day policy page (minus shipping costs, return-to-NL at customer expense); "Worldwide Pricematching" claim vs foreign-retailer exclusion. Never let marketing copy contradict policy pages.

---

## What This Means for HelmetKing — Feature Adoption Map

| Adopt | From | HelmetKing implementation (see docs 03/04) |
|---|---|---|
| Full helmet facet set: ECE 22.06/FIM/Snell + head shape + shell sizes + weight + Pinlock | RevZilla (partial), Champion (partial) — **no one does all** | Metafield schema §3.1 of architecture doc; Search & Discovery filters |
| Bike-model fitment + model hub pages + My Bike | Webike | `bike_model` metaobjects, Shop-by-Bike hub, start with ~30 HK-popular models |
| Fit guarantee (free size exchange on helmets; fitment promise on parts) | Webike's 10%-compensation guarantee | Policy + PDP badge; cheap insurance, removes the #1 online objection |
| Video reviews wired into commerce (PDP embed, tile badge, "Has Video" filter) | RevZilla, Champion | Champion's one-presenter weekly model, in Cantonese; YouTube-sub bounty paid in points |
| Cashback loyalty, earn shown on every tile/PDP | RevZilla ZillaCash, Champion Cash, RiderShop VIP | ~5% in points, 1-yr expiry, credited at shipment; consider RiderShop-style permanent VIP % at spend thresholds (best local fit) |
| HK payment rails surfaced pre-checkout | RiderShop | FPS/PayMe/AlipayHK/Octopus/Apple Pay icons on PDP + footer + cart |
| Flat, published, all-in delivery + SF locker/station + free pickup | RiderShop (vs Motomart's freight-collect anti-pattern) | Delivery matrix page + per-PDP estimate + pickup availability per location |
| Plain-language generous returns | RevZilla "no nonsense" | Publish one unambiguous local policy; audit marketing claims against it |
| Q&A on PDPs (model-family level) + AI review summary | RevZilla | Loox/app equivalent or metaobject-backed Q&A |
| Merchandising zones: women's rider, learner bundles, racer-signature, urban/scooter style | Motomart, RiderShop, Champion | Collections + landing pages; learner bundle ties into existing licence-funnel content |
| Static crawlable URLs for high-value facet intersections | Webike, Champion, RevZilla | Curated collections for brand×type, model×category — capped to avoid Champion's thin-page explosion |
| Rankings: best-seller / most-viewed / top-rated, per category | Webike | Automated collections sorted by sales; simple sections |

**Avoid:** bot-walls that block crawlers (Motomart, Webike JP); freight-collect shipping; marketing/policy contradictions (Champion); thin-page SEO explosions (Champion); mixed SC/TC machine translation (Webike HK); mega-menu bloat at RevZilla scale; split loyalty schemes with long exclusion lists.
