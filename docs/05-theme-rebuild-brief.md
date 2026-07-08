# HelmetKing 主題重建 Build Brief（執行版）

*決策記錄：2026-07-08 拍板採用方案 A —— 深度客製化 Shopify Online Store 2.0 主題重建（見 `03-proposed-architecture.md` 決策矩陣）。本文件係可直接交俾開發／agency 執行嘅工作規格。*

---

## 0. 決策摘要

- **保留**：Shopify Advanced、全部商品／訂單／客戶數據、`/collections/…` `/products/…` URL 結構、Loox、Marsello、PreProduct、Progressier PWA
- **淘汰**：Remix 前端、Vercel 部署、Sanity CMS（內容遷入 theme sections + metaobjects）
- **網域**：`www.helmetking.com` 改為 Shopify 主網域（現時主網域係 `checkout.helmetking.com`——sitemap、SEO 訊號全部散晒嘅根源）
- **語言**：Translate & Adapt 處理 EN／繁中／简中（hreflang 自動生成）

## 1. Base Theme 選型

7,150 SKU 屬大型目錄，選型準則：大目錄效能、篩選深度、mega menu、快速購買、OS 2.0 section 架構完整度。

| 候選 | 定位 | 建議 |
|---|---|---|
| **Enterprise**（Clean Canvas） | 專為大目錄＋速度而設，內建進階篩選/swatch/快速買 | ✅ **首選** |
| Expanse（Archetype） | 大目錄向，功能全面 | 次選 |
| Impulse（Archetype） | 促銷/編輯風格強 | 如想行內容導向可考慮 |
| Dawn 自建 | 免費但乜都要自己砌 | 僅限預算極緊 |

> 最終選擇前用 theme demo 灌入真實商品試 PLP 效能同篩選。任何一款都必須以 **unpublished theme** 喺現有 store 上開發，唔影響現網。

## 2. 數據層（先行，同主題開發並行）

### 2.1 Product metafields（namespace 一律 `custom`）

| key | type | 用途 |
|---|---|---|
| `helmet_certs` | `list.single_line_text_field` | ECE 22.06 / DOT / SNELL M2025 / FIM ⇒ 篩選＋PDP 徽章 |
| `helmet_type` | `single_line_text_field` | full-face / open-face / modular / off-road |
| `weight_grams` | `number_integer` | 篩選（<1400g）、規格表、比較 |
| `shell_material` | `single_line_text_field` | carbon / composite / polycarbonate |
| `shell_sizes` | `number_integer` | 殼size 數（1–5） |
| `head_shape` | `single_line_text_field` | intermediate / round / long oval |
| `visor_included` / `pinlock_ready` / `comms_ready` | `boolean` | 篩選 chips＋PDP icons |
| `armor_level` | `single_line_text_field` | 衣物：CE Level 1/2、AAA/AA/A |
| `waterproof` | `boolean` | 衣物/手套/鞋 |
| `size_chart` | `metaobject_reference → brand_size_chart` | PDP 尺碼表 modal |
| `video_review` | `url` | PDP 影片區塊＋商品卡「有影片」徽章 |
| `fitment` | `list.metaobject_reference → bike_model` | 零件/配件適配車型 |

### 2.2 Metaobject definitions

```
bike_model:        make, model, years, slug, image, spec_summary
brand_size_chart:  brand, measurement_guide (rich_text, 雙語), chart (file/JSON)
```

### 2.3 可直接執行嘅 GraphQL（示例，其餘同款式樣照抄）

```graphql
mutation {
  metafieldDefinitionCreate(definition: {
    name: "Safety Certifications", namespace: "custom", key: "helmet_certs",
    type: "list.single_line_text_field", ownerType: PRODUCT,
    pin: true,
    validations: [{name: "choices", value: "[\"ECE 22.06\",\"ECE 22.05\",\"DOT\",\"SNELL M2025\",\"SNELL M2020\",\"FIM FRHPhe-01\",\"MIPS\",\"PSC\",\"SG\",\"JIS\"]"}]
  }) { createdDefinition { id } userErrors { field message } }
}
```

```graphql
mutation {
  metaobjectDefinitionCreate(definition: {
    type: "bike_model", name: "Bike Model",
    fieldDefinitions: [
      {key: "make",  name: "Make",  type: "single_line_text_field", required: true},
      {key: "model", name: "Model", type: "single_line_text_field", required: true},
      {key: "years", name: "Years", type: "single_line_text_field"},
      {key: "slug",  name: "Slug",  type: "single_line_text_field", required: true},
      {key: "image", name: "Image", type: "file_reference"},
      {key: "spec_summary", name: "Spec Summary", type: "multi_line_text_field"}
    ]
  }) { metaobjectDefinition { id } userErrors { field message } }
}
```

**回填次序**：頭盔（最高客單價）→ 手套/褸 → 零件 fitment（首批 ~30 款香港熱門車型：NMAX155、XMAX、PCX、Rebel 500、Dax 125、Monkey、MT-07、Z900RS、ZX-6R、Tricity…——以現有 blog 車評做需求訊號）。可用 Admin API script＋AI 由現有描述抽取，每個品牌人手抽查。

## 3. 主題客製範圍（sections/templates）

**全站**
- Mega menu：頭盔（按類型）／人身裝備／零件配件／**按風格**（現有 5 style）／**按車型**（新）／品牌／Sale／Blog
- Header 加 predictive search（商品圖＋品牌＋文章＋SKU 可搜）
- Footer：付款 icon 全套（FPS、PayMe、AlipayHK、Octopus、Apple Pay、Visa/MC、Atome）、真實社交連結（修正 C7）、門市資料＋`LocalBusiness` schema

**PLP（collection template）**
- Search & Discovery app 篩選：現貨尺碼、品牌、價格、認證、重量級距、顏色（**按 variant availability 篩選**，「L 有現貨」要真）
- 商品卡：價錢、評分＋數量（Loox）、「賺 X 積分」、「有影片」徽章、現貨狀態

**PDP（product template）— 重點頁**
- 規格表（metafields 驅動）＋認證徽章＋重量
- 尺碼表 modal（`size_chart` metaobject，按品牌）＋「點樣度頭圍」指引（雙語）
- Loox 評論 block＋`aggregateRating` 寫入 Product JSON-LD
- 送貨估算＋門市自取現貨（「土瓜灣店有現貨」— 按 location）
- 付款方式 icon row＋最低價保證連結＋**Fit Guarantee（免費換 size）徽章**
- `video_review` 有值就嵌 YouTube
- Mobile sticky add-to-cart；缺貨→back-in-stock 提醒；PreProduct 預購狀態

**內容**
- 9 個 blog 合併做 1 個，用 Translate & Adapt 做翻譯版本；舊 EN blog URL 全部行 Shopify 原生 URL Redirects（301）
- 常青頁：尺碼指南 Hub、「頭盔安全認證解讀」（FAQ schema）
- 文章內嵌商品卡（section/block）

**按車型專區（Phase 3，但 template 預留）**
- `/pages/shop-by-bike` 索引＋每車型 landing page（metaobject 驅動：合用零件/尾箱/手機架 collections）

## 4. 遷移與 Cutover Checklist

1. ☐ Unpublished theme 開發＋metafield 回填並行（對現網零影響）
2. ☐ Sanity 內容盤點 → sections/metaobjects；301 對照表（主要係 blog 合併）
3. ☐ Translate & Adapt 三語內容覆核（重點：collection 標題/描述、政策頁）
4. ☐ Preview 全站爬蟲（Screaming Frog）：無 5xx、無斷鏈、hreflang/canonical 正確
5. ☐ 三語 checkout 實測；Loox/Marsello/PreProduct app block 驗證
6. ☐ Cutover：`www` DNS 指向 Shopify → 設 `www` 為主網域 → publish theme → Search Console 提交三語 sitemap
7. ☐ Vercel 應用保留 30 日做 fallback（唔即刻剷）
8. ☐ 上線後：Search Console 覆蓋率＋CWV field data 每週睇一個月

## 5. 驗收標準（Definition of Done）

| 指標 | 目標 |
|---|---|
| HTML 文件大細 | < 120 KB（現時 860KB–1.7MB） |
| TTFB（香港） | < 300ms CDN HIT（現時 0.4–7.1s） |
| Mobile LCP | < 2.5s（綠色 CWV） |
| sitemap.xml | 200，喺 www 網域（現時 500） |
| hreflang | 三語自動齊全（現時 0） |
| 未知網址 | 404 專頁（現時 500） |
| PDP 規格表 | 頭盔類 100% 有認證＋重量 |
| 篩選 | PLP 可按現貨尺碼＋認證篩選 |

## 6. Phase 0 緊急修補（現網，唔等重建）

重建期間現網仍然日日流失 SEO，以下修補照做（詳見 `04-improvement-roadmap.md`）：
1. `robots.txt` 嘅 Sitemap 行指向有效 sitemap（或修好 www route）
2. `/pages/*` 未知 slug 改回 404；修 `/zh-cn` 首頁
3. 換走 Shopify 預設 `sameAs`／`twitter:site`
4. 加 `og:image` 同 hreflang
5. HTML `cache-control` 提升至 `s-maxage=300, stale-while-revalidate`
