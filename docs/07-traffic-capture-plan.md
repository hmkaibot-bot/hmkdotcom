# HelmetKing — 流量截擊計劃(Motomart / RiderShop HK)

*2026-07-16。基於 07-08 競爭分析(docs/02)+ 當日即時驗證。目標:將兩間本地對手嘅搜尋/發現流量導向 helmetking.com。*

## 對手弱點 = 我哋嘅入口

| | Motomart 車迷城 | RiderShop HK 鐵騎部品 |
|---|---|---|
| 致命傷 | Cloudflare bot-wall 阻礙 Google 抓取;零內容/blog;運費到付(冇全包價);WhatsApp 落單 | 目錄細(數百 SKU);blog 空;無 filters;零 reviews |
| 佢守得住嘅 | 線下規模、女騎士專區/車手聯名專區嘅 merchandising 概念 | KYT/M2R/SOL/RST/PUTOLINE 總代理身份;CARDO 官方維修中心;本地支付/VIP 梯級 |
| 截擊方向 | 佢技術上隱形 → 我哋喺內容+SEO 直接接收佢嘅品類流量 | 唔硬碰代理品牌詞,用比較/評測內容 flank;支付/VIP 我哋照抄再講大聲啲 |

## 當日驗證(2026-07-16)

- ✅ 品牌 collection 頁存在:/collections/shoei、arai、agv、kyt、cardo 全部 200
- ⚠️ 但 title 淨係「SHOEI | Helmetking 頭盔王」 — 冇「香港/頭盔/行貨」關鍵詞,估計無 meta description/H1 文案
- ❌ PDP Product JSON-LD **冇 aggregateRating/review** — Loox 有 reviews 但 Google 見唔到 → SERP 冇星星
- ✅ Blog /blogs 健在(~121 篇,全港對手中最強內容庫)
- ✅ 網站速度經過本輪優化(TTFB 0.3s,payload 減半)已係本地最快

## A. 網站側(developer-agent 可直接執行)

| # | 項目 | 點解截到流量 | 工作量 | 影響 |
|---|---|---|---|---|
| A1 | **Loox 評分入 Product schema**(aggregateRating + review)| 全部產品 SERP 出星星 → 喺兩對手都有排名嘅品牌/型號查詢度搶 CTR;對手一個有 reviews 嘅都冇 | S | 高 |
| A2 | **品牌頁 SEO 升級**:title「SHOEI 頭盔 香港行貨|Helmetking」+ meta description + H1 導言 + FAQ(尺寸/驗證/保養)| 「品牌+香港」查詢係購買意圖最強嘅詞;Motomart 想接都接唔到(bot-wall)| S–M | 高 |
| A3 | **征服型內容**(用現有 blog 引擎):女騎士裝備指南、學神/P牌裝備清單(已有 pages 做 landing!)、KYT/SOL 頭盔評測+比較(flank 代理)、車手聯名頭盔專題(MM93/FQ20)| 兩對手內容都係零;呢啲係佢哋專區/代理嘅品類詞,冇內容守 | M | 高 |
| A4 | **LocalBusiness/Store schema + 門市 landing 頁**(旺角地址/時間/geo)| 「電單車用品店 旺角/香港」local pack;鞏固 GMB | S | 中高 |
| A5 | **複製佢哋最好嘅 merchandising 做 collections**:女騎士專區、新手套裝、車手聯名 | 承接 A3 內容嘅著陸點,對手概念+我哋嘅可抓取架構 | S | 中 |

## B. 老闆側(需要帳戶/預算/營運)

| # | 項目 | 點解 | 成本 |
|---|---|---|---|
| B1 | **Google Merchant Center + 免費 Shopping listings**(可加 Shopping Ads)| 產品直接出現喺 Google Shopping 分頁;兩對手嘅 feed 質素成疑;Shopify 有現成 channel | 免費起步 |
| B2 | **Google Business Profile 經營**:相片、每週貼文、主動索取 Google 評論(買單後 QR)| 本地搜尋+地圖係實體店流量主場;對手 GMB 冇經營 | 時間 |
| B3 | **廣告文案打對手痛點**:「全單包郵・網上即付・唔使運費到付」直擊 Motomart 嘅 freight-collect;品牌詞 Shopping ads(SHOEI/Arai/AGV 香港)| 搜尋者一睇就明點解揀我哋 | 廣告預算 |
| B4 | **Reviews 飛輪**:Loox 購後 email 加積分獎勵(Marsello 有 earn action)| A1 嘅星星要有數量先亮;RevZilla 模式 | 積分成本 |
| B5 | **HK 騎士社群**:FB group 活躍 + 短片(頭盔開箱/消毒服務/學神教學)| 全港冇對手做緊 video;RevZilla/Champion 證明呢條路 | 時間 |

## 執行次序建議

1. **即刻**:A1(schema 星星)→ A2(品牌頁)— 兩星期內見 SERP 變化
2. **並行**:B1(GMC)+ B2(GMB)— 你開帳戶,我提供 feed/技術支援
3. **第 2–4 週**:A3 內容 ×4 篇 + A5 collections + A4 local schema
4. **持續**:B3 廣告(有預算先)、B4 reviews、B5 社群

*註:SERP 排名驗證受工具限制(US 資料中心結果僅供方向參考);建議接入 Google Search Console 數據做基準,配合已上線嘅 Clarity 熱圖做行為驗證。*
