# 數據層建置記錄（Data Layer Implementation Log）

*執行日期：2026-07-08。全部經 Shopify Admin API（MCP）直接寫入正式店舖。本文件係審計記錄＋後續回填指引。*

## 1. 已建立嘅定義（Definitions）

### Metaobject definitions
| Type | GID | 欄位 |
|---|---|---|
| `bike_model` | `gid://shopify/MetaobjectDefinition/18909823229` | make, model, years, slug, image, spec_summary |
| `brand_size_chart` | `gid://shopify/MetaobjectDefinition/18909855997` | brand, measurement_guide (rich text), chart (file) |

### Product metafield definitions（namespace `custom`，共 14 個）
已釘選：`helmet_certs`（限選 10 項認證）、`helmet_type`（5 選項）、`weight_grams`、`fitment`（→bike_model）
其他：`shell_material`、`shell_sizes`、`head_shape`（3 選項）、`visor_included`、`pinlock_ready`、`comms_ready`、`waterproof`、`armor_level`、`video_review`、`size_chart`（→brand_size_chart）

## 2. Metaobject 條目

- **30 個 `bike_model`**：Yamaha ×8（NMAX 155、XMAX 300、Tricity 155、Aerox 155、MT-07、MT-09、YZF-R3、XSR900）、Honda ×11（PCX 160、ADV 160、Rebel 500、Dax 125、Monkey 125、Super Cub C125、CB650R、CBR650R、CRF300L、X-ADV 750、GB350）、Kawasaki ×6（Ninja 500、Ninja 400、Z650、Z900RS、ZX-6R 636、Versys-X 300）、Suzuki ×3（SV650、GSX-8S、V-Strom 650）、Vespa GTS 300、BMW G 310 R
- **10 個 `brand_size_chart`**（雙語量度指引＋頭圍範圍，標明「品牌通用參考」）：SHOEI、Arai、AGV、Scorpion、HJC、Shark、KYT、Kabuto (OGK)、LS2、Bell
  - GID 對照（回填 script 用）：SHOEI `…194772205821`、Arai `…194772238589`、AGV `…194772271357`、Scorpion `…194772304125`、HJC `…194772336893`、Shark `…194772435197`、KYT `…194772467965`、Kabuto `…194772500733`、LS2 `…194772533501`、Bell `…194772566269`（前綴 `gid://shopify/Metaobject/`）

## 3. 頭盔回填結果（2026-07-08 首輪）

**範圍**：5 個頭盔系列全部處理完畢（100% 覆蓋，非抽樣）：
`helmet-full-face`（374 件）、`helmet-open-face-3-4`（119）、`helmet-modular`（43）、`helmet-mx`（28）、`helmet-adventure`（39，內有 18 件與其他系列重複）

**總計：585 件獨立商品，約 1,747 個 metafield 寫入，0 個未解決錯誤**

| 欄位 | 填充數 | 備註 |
|---|---|---|
| `helmet_type` | 559 | 6 件因標題與系列分類矛盾而刻意留空；20 件混入系列嘅非頭盔商品零寫入 |
| `size_chart` | 407 | 只限 10 個已建品牌（按 vendor 對應） |
| `helmet_certs` | 312 | 只收錄描述明確寫出嘅認證；含糊字眼（bare "ECE"、無年份 SNELL、FIM Level 2/FRHPhe-02）一律略過 |
| `pinlock_ready` | 204 | 需明確提及 Pinlock |
| `weight_grams` | 154 | 需單一明確數值（800–2500g）；範圍值／逐殼重量／TBA 略過 |
| `comms_ready` | 113 | 需明確提及藍牙／intercom／喇叭槽／SENA／Cardo 等 |

**質量事件**：1 宗 —— 2 件 ALPINESTARS SUPERTECH R10 被誤寫 `comms_ready`，同一輪即時以 `metafieldsDelete` 還原，最終狀態正確。

**逐件記錄**：`docs/backfill-logs/`（3 個 JSONL，共 603 行，含 fields_set 同略過原因）

## 4. 未完成／下一步

1. **描述中無數據嘅欄位**：`shell_sizes`、`head_shape`、`shell_material` 大部分商品描述無寫 —— 需由品牌官方規格補充（建議按品牌逐個 series 補）
2. **未有尺碼表嘅品牌**（回填時遇到，按出現頻率）：NOLAN、Caberg、BILMOLA、Airoh、X-Lite、NEXX、BOGOTTO、DMD、BILTWELL、JOHN DOE、MONGOLIAN、ALPINESTARS 等 —— 下一批 `brand_size_chart` 候選
3. **`fitment` 回填**：零件／配件（尾箱架、手機架、排氣等）對應 30 款車型 —— 需人手或供應商數據確認適配，唔可以由描述估
4. **非頭盔類**：手套／褸／褲／鞋嘅 `armor_level`、`waterproof` 回填（同樣保守規則）
5. 認證選項清單如需擴充（例如 FIM FRHPhe-02、TIS、CNS），用 `metafieldDefinitionUpdate` 加入 choices，再補寫略過咗嘅商品（log 有記錄邊件因乜略過）

## 5. 慣例（Conventions）

- 回填一律「高信心先寫」：寧缺勿錯；所有略過都有原因記錄
- 只寫 `custom.*` 列明欄位；永不改動商品其他欄位
- list 類型 value 係 JSON array 字串；boolean 係 `"true"`；reference 係 metaobject GID
- 每次 `metafieldsSet` ≤25 個 metafield；失敗批次最多重試一次
