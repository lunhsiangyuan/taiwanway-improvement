# TaiwanWay SEO 與網站效能完整稽核報告

**網站**：https://taiwanwayny.com
**稽核日期**：2026-03-18
**涵蓋範圍**：SEO 技術面、在地搜尋、效能分析、內容策略

---

## 總覽評分

| 類別 | 評分 | 備註 |
|------|------|------|
| 技術 SEO | **55/100** | 缺少 robots.txt、sitemap、OG tags、canonical |
| 在地 SEO | **70/100** | JSON-LD 完整，但 NAP 一致性待改善 |
| 效能 | **60/100** | Google Maps API 腳本過重，圖片需優化 |
| 內容策略 | **35/100** | 無部落格、無評論區、社群連結不完整 |

---

## 一、SEO 技術稽核

### 1.1 Meta Tags 檢查

#### Title Tag
| 頁面 | 目前 Title | 問題 |
|------|-----------|------|
| `/` | `Taiwanway \| Authentic Taiwanese Cuisine` | 缺少地理位置關鍵字（Middletown, NY） |
| `/menu` | `Taiwanway \| Authentic Taiwanese Cuisine` | 與首頁完全相同，未區分 |
| `/about` | `Taiwanway \| Authentic Taiwanese Cuisine` | 與首頁完全相同，未區分 |
| `/contact` | `Taiwanway \| Authentic Taiwanese Cuisine` | 與首頁完全相同，未區分 |

**問題**：所有四個頁面使用完全相同的 `<title>` 標籤。Google 無法區分頁面主題，嚴重影響 SEO。

**建議**：
- `/` → `TaiwanWay | Authentic Taiwanese Cuisine in Middletown, NY`
- `/menu` → `Menu | Bubble Tea, Beef Noodle Soup & More | TaiwanWay Middletown`
- `/about` → `About Us | TaiwanWay - Taiwanese Restaurant in Middletown, NY`
- `/contact` → `Hours & Location | TaiwanWay - 26 South St, Middletown NY`

#### Meta Description
| 頁面 | 目前 Description |
|------|-----------------|
| 全部 | `Authentic Taiwanese beef noodles, braised pork rice, pineapple cakes and bubble tea in New York` |

**問題**：所有頁面共用同一個 meta description，且未提及「Middletown」這個關鍵在地搜尋字詞。

**建議**：每頁獨立 description，包含：
- 在地關鍵字（Middletown, NY、Orange County）
- 行動呼籲（Order online, Visit us）
- 差異化內容

### 1.2 Open Graph / Twitter Cards

**現狀**：完全缺失。

```
OG Tags: 0 個
Twitter Cards: 0 個
```

**影響**：在 Facebook、Instagram（連結預覽）、Twitter/X、LINE、WeChat 分享時，無法顯示預覽圖片和自訂描述。對餐廳而言，社群分享的食物照片預覽至關重要。

**建議**：在 Next.js `layout.tsx` 或每個頁面的 `metadata` 中加入：
```tsx
export const metadata = {
  openGraph: {
    title: 'TaiwanWay | Authentic Taiwanese Cuisine in Middletown, NY',
    description: '...',
    url: 'https://taiwanwayny.com',
    siteName: 'TaiwanWay',
    images: [{
      url: 'https://taiwanwayny.com/images/og-image.jpg',
      width: 1200,
      height: 630,
      alt: 'TaiwanWay - Taiwanese Cuisine in Middletown NY',
    }],
    locale: 'zh_TW',
    alternateLocale: 'en_US',
    type: 'restaurant',
  },
  twitter: {
    card: 'summary_large_image',
    title: '...',
    description: '...',
    images: ['https://taiwanwayny.com/images/og-image.jpg'],
  },
};
```

### 1.3 Canonical URLs

**現狀**：完全缺失。無任何 `<link rel="canonical">` 標籤。

**影響**：
- `taiwanwayny.com` 和 `www.taiwanwayny.com` 都能存取（已確認均回傳相同內容）
- Google 可能將其視為重複內容，分散排名權重

**建議**：每頁加入 canonical URL，統一使用 `https://taiwanwayny.com`（不帶 www）

### 1.4 robots.txt

**現狀**：`/robots.txt` 回傳 **404**。

**影響**：搜尋引擎無法得知哪些頁面應該/不應該被爬取。

**建議**（建立 `public/robots.txt`）：
```
User-agent: *
Allow: /

Sitemap: https://taiwanwayny.com/sitemap.xml
```

### 1.5 sitemap.xml

**現狀**：`/sitemap.xml` 回傳 **404**。

**影響**：搜尋引擎無法全面發現網站頁面，特別是菜單的分頁內容（共 9 頁）無法被索引。

**建議**：使用 Next.js 內建的 `app/sitemap.ts` 動態生成，包含：
- `https://taiwanwayny.com/`
- `https://taiwanwayny.com/menu`
- `https://taiwanwayny.com/about`
- `https://taiwanwayny.com/contact`
- `https://order.taiwanwayny.com/`

### 1.6 www vs non-www 重導向

**現狀**：`www.taiwanwayny.com` 成功存取並顯示內容，最終 URL 指向 `taiwanwayny.com`。Vercel 預設處理了此重導向。

**評估**：基本正確，但缺少 canonical 標籤確認主要 URL。

### 1.7 hreflang 多語言標籤

**現狀**：完全缺失。

**發現**：
- HTML `lang` 屬性設為 `zh`
- 網站有語言切換器（中文/English），表示支援雙語
- 但沒有 `hreflang` 標籤告知搜尋引擎

**建議**：如果確實有英文版頁面，加入：
```html
<link rel="alternate" hreflang="zh-TW" href="https://taiwanwayny.com/" />
<link rel="alternate" hreflang="en" href="https://taiwanwayny.com/en/" />
<link rel="alternate" hreflang="x-default" href="https://taiwanwayny.com/" />
```

### 1.8 標題階層結構（Heading Hierarchy）

#### 首頁 `/`
```
H1: TaiwanWay              ← 正確，但缺乏描述性
H2: 我們的故事              ← 正確
H2: 經典推薦               ← 正確
  H3: 珍珠奶茶 / 牛肉麵 / 滷肉飯 / 鳳梨酥 / 烏龍茶
H2: 來店用餐               ← 正確
```
**問題**：H1 只有品牌名「TaiwanWay」，缺乏語義描述。建議改為「TaiwanWay - 正宗臺灣料理 | Middletown, NY」

#### 菜單 `/menu`
```
H2: 招牌推薦 / 珍珠奶茶系列 / 奶茶系列 / 綠茶系列 / 檸檬飲品 / 甜點
  H3: 各品項名稱
```
**問題**：缺少 H1。整個菜單頁沒有主標題。

#### 關於 `/about`
```
H1: 關於我們               ← 正確
```
**問題**：沒有 H2 子標題來分段內容。

#### 聯絡 `/contact`
```
H2: 與我們聯繫
  H3: 營業時間 / 地址 / 電話 / 來找我們
```
**問題**：缺少 H1。

### 1.9 圖片 Alt Text

| 頁面 | 圖片數 | 有 Alt Text | 缺失 |
|------|--------|------------|------|
| `/` | ~8 | 7 | 1（Google Maps 靜態地圖無 alt） |
| `/menu` | ~12 | 12 | 0 |
| `/about` | 1 | 1 | 0 |
| `/contact` | ~6 | 0（地圖圖磚全無 alt） | 6 |

**評估**：產品圖片的 alt text 做得很好，使用中文描述（如「珍珠奶茶」「牛肉麵」）。Google Maps 嵌入圖無 alt 影響不大。

### 1.10 內部連結結構

```
Header Nav: 首頁 → 菜單 → 關於 → 聯絡
Footer Nav: 首頁 → 菜單 → 關於 → 聯絡
CTA:        瀏覽菜單 → /menu
            我們的故事 → /about
            Order Online → order.taiwanwayny.com（外部子網域）
```

**問題**：
1. 「Order Online」連結指向 `order.taiwanwayny.com`，這是子網域，SEO 權重不會直接傳遞
2. 首頁 Google Maps「Open in Maps」連結壞掉：`https://www.google.com/maps/undefined`
3. Footer 無連結到 order 子網域
4. 無麵包屑導航（Breadcrumb）

### 1.11 行動裝置友善度

- `<meta name="viewport" content="width=device-width, initial-scale=1">` ✅
- 使用 Tailwind CSS 響應式設計 ✅
- 有手機版漢堡選單 ✅
- 觸控目標大小適當（圓形按鈕 `rounded-full`、`px-8 py-3.5`）✅

---

## 二、在地 SEO（Local SEO）

### 2.1 Schema.org JSON-LD 結構化資料

**現狀**：已實作 `Restaurant` 類型，品質良好。

```json
{
  "@type": "Restaurant",
  "name": "Taiwanway",
  "address": { "streetAddress": "26 South St", "addressLocality": "Middletown", ... },
  "geo": { "latitude": 41.4459, "longitude": -74.4229 },
  "telephone": "+18453811002",
  "priceRange": "$$",
  "servesCuisine": "Taiwanese",
  "openingHoursSpecification": [{ "dayOfWeek": ["Monday","Tuesday","Friday","Saturday"], ... }],
  "menu": "https://taiwanwayny.com/menu",
  "acceptsReservations": "false"
}
```

**缺失項目**（建議補充）：
- `hasMenu` 包含各分類（MenuSection / MenuItem）
- `review` / `aggregateRating`（如有 Google 評分）
- `paymentAccepted`（如 "Cash, Credit Card"）
- `areaServed`（如 "Middletown, NY"）
- `sameAs`：社群媒體連結陣列
- `image`：建議使用實際餐點照片，目前第二張是 `IMG_9053.JPG`（描述不明）

### 2.2 NAP 一致性（Name, Address, Phone）

| 來源 | 名稱 | 地址 | 電話 |
|------|------|------|------|
| 網站首頁 | TaiwanWay 臺灣味 | 26 South St, Middletown, NY 10940 | 845-381-1002 |
| 網站聯絡頁 | TaiwanWay | 26 South St, Middletown, NY | 845-381-1002 |
| JSON-LD | Taiwanway | 26 South St, Middletown, NY 10940 | +18453811002 |
| Yelp | TAIWAN WAY | 26 South St, Middletown, NY 10940 | - |
| Instagram | Taiwanway | 26 South St, Middletown NY | - |
| MapQuest | Taiwan Way | 26 South St, Middletown, NY 10940 | - |
| Postmates | Taiwanway | 26 South Street, Middletown, NY 10940 | - |
| UberEats | Taiwanway | 26 South Street, Middletown, NY 10940 | - |
| Facebook | Taiwan Way Kitchen | - | - |

**問題**：
1. **名稱不一致**：「TaiwanWay」vs「Taiwan Way」vs「TAIWAN WAY」vs「Taiwan Way Kitchen」（Facebook）
2. **地址格式不一致**：「South St」vs「South Street」
3. Facebook 頁面名為「Taiwan Way Kitchen」，與其他平台不同

**建議**：統一使用「TaiwanWay」，地址統一為「26 South St, Middletown, NY 10940」。聯繫 Facebook 更名。

### 2.3 線上平台曝光度

| 平台 | 是否存在 | 評分 | 備註 |
|------|---------|------|------|
| Yelp | ✅ | 5/5（8 則評論） | 19 張照片 |
| Google Maps | ✅ | 有實體標記 | JSON-LD 有 Place ID |
| Instagram | ✅ | @taiwanway10940 | 活躍 |
| Facebook | ✅ | @TaiwanWayKitchen | 名稱不一致 |
| Postmates/Uber Eats | ✅ | 4.1-4.2 | 15-17 則評分 |
| MapQuest | ✅ | 有列入 | - |
| TripAdvisor | ❌ 未找到 | - | 重大缺失 |
| Google Business Profile | ✅ | 有，但需確認是否已 claim | - |
| Roadtrippers | ✅ | 有正面評論 | - |

**優先行動**：
1. **建立 TripAdvisor 頁面**（Middletown 觀光客會查）
2. **確認 Google Business Profile 已驗證並完善**（營業時間、照片、菜單連結）
3. 統一所有平台的品牌名稱

### 2.4 Google 搜尋可見度

搜尋「Taiwan Way Middletown NY」結果：
1. Yelp（排名第一）
2. Instagram
3. MapQuest
4. Postmates
5. Wheree.com
6. Uber Eats
7. **taiwanway.res-menu.net**（第三方菜單網站）

**問題**：官網 `taiwanwayny.com` 在搜尋 `site:taiwanwayny.com` 時只出現 1 筆結果。這表示 Google 索引頁面極少，可能因為缺少 sitemap 和 robots.txt。

---

## 三、效能分析

### 3.1 JavaScript 負載

**Next.js 自身 chunks（13 個腳本檔案）**：
```
82abf2d65f5428ae.js
a8caf86c79dc84cd.js
aee6c7720838f8a2.js
turbopack-88d6c08b7a6d4aa9.js
88444b9140ddb4c4.js
de2e9e8b3080b4c2.js
ff1a16fafef87110.js
d2be314c3ece3fbe.js
dadb014fa7b869d0.js
a6dad97d9634a72d.js
29e44d5d2f5d0ec0.js
e01a3dbfc52cce1c.js
ebb882d39d01d685.js
d4b70c406a16b759.js
```

**Google Maps API（首頁載入 10+ 個腳本）**：
```
maps.googleapis.com/maps-api-v3/api/js/64/4d/geometry.js
maps.googleapis.com/maps-api-v3/api/js/64/4d/search.js
maps.googleapis.com/maps-api-v3/api/js/64/4d/main.js
maps.googleapis.com/maps-api-v3/api/js/64/4d/common.js
maps.googleapis.com/maps-api-v3/api/js/64/4d/util.js
maps.googleapis.com/maps-api-v3/api/js/64/4d/map.js
maps.googleapis.com/maps-api-v3/api/js/64/4d/places.js
maps.googleapis.com/maps-api-v3/api/js/64/4d/onion.js
maps.googleapis.com/maps-api-v3/api/js/64/4d/search_impl.js
maps.googleapis.com/maps/api/js?key=...&libraries=geometry,search
maps.gstatic.com/maps-api-v3/embed/js/64/4d/init_embed.js
```

**問題**：Google Maps API 載入 `geometry` + `search` + `places` 等多個 library，估計增加 **300-500KB** JavaScript。首頁只需顯示一個靜態地圖嵌入，不需要完整的互動式地圖 API。

**建議**：
1. 首頁地圖改用 **Google Static Maps API**（純圖片，0KB JS）或 `<iframe>` 嵌入
2. 只在 `/contact` 頁面載入互動式地圖
3. 使用 `loading="lazy"` 延遲載入地圖 iframe

### 3.2 圖片最佳化

**正面發現**：
- 使用 Next.js `<Image>` 組件（`data-nimg="fill"`）✅
- 自動生成響應式 srcset（640w 至 3840w）✅
- Hero 圖片有 `preload` ✅
- 菜單產品圖片使用 `.webp` 格式 ✅

**問題**：
- Hero 背景圖 `/images/hero-bg.png` 是 **PNG 格式**（未壓縮為 WebP/AVIF），且最大尺寸為 `w=3840`
- 故事區域圖片（`story-restaurant.png`、`story-cooking.png`）也是 PNG
- 首頁招牌料理圖片（`bubble-tea.png`、`beef-noodle.png` 等）是 PNG
- 只有 `/menu` 頁面的產品圖使用了 `.webp`

**建議**：
1. 將所有 `.png` 轉換為 `.webp`（可減少 50-70% 檔案大小）
2. 在 `next.config.js` 中設定 `images.formats: ['image/avif', 'image/webp']`
3. Hero 圖片限制最大寬度為 1920px（3840px 對大多數螢幕過大）

### 3.3 字型載入策略

**現狀**：3 個 woff2 字型檔案使用 `<link rel="preload">` ✅

```
Playfair Display SC (heading) - preload ✅
Karla (body) - preload ✅
第三字型 - preload ✅
```

**評估**：字型策略良好，使用 woff2 壓縮格式並預載入。

**建議**：確認 CSS 中使用 `font-display: swap` 避免 FOIT（Flash of Invisible Text）。

### 3.4 CSS

**現狀**：只有 1 個 CSS 檔案（`c69d8b8f8f0688b1.css`），由 Tailwind CSS 產生。

**評估**：良好。單一 CSS 檔案減少請求數。Tailwind 的 purge 機制應已移除未使用的 CSS。

### 3.5 第三方腳本影響

| 腳本 | 類型 | 估計大小 | 影響 |
|------|------|---------|------|
| Google Maps JS API | 地圖 | ~400KB | 高 - 阻塞首頁渲染 |
| Google Analytics | 分析 | ~50KB | 中 - async 載入 |
| Facebook Pixel | 追蹤 | ~50KB | 中 |
| GTM (NoScript) | 追蹤 | ~30KB | 低 |

**發現**：從 HTML 中偵測到 `GoogleAnalyticsScript`、`FacebookPixelNoScript`、`GTMNoScript` 組件。追蹤腳本配置合理。

**最大瓶頸**：Google Maps API 在首頁載入過重。

### 3.6 Google Maps API Key 暴露

**發現**：Google Maps API key 直接嵌入在前端 HTML 中：
```
AIzaSyCmL18misQw9KdwqGaw3zHkitj8vG6QF2Y
```

**建議**：在 Google Cloud Console 中限制此 key 的 referrer（僅允許 `taiwanwayny.com` 和 `*.taiwanwayny.com`），避免被濫用。

---

## 四、內容策略分析

### 4.1 部落格/新聞區塊

**現狀**：完全沒有。

**影響**：錯失大量長尾關鍵字排名機會，例如：
- "best Taiwanese food in Hudson Valley"
- "authentic bubble tea near me"
- "what is braised pork rice"
- "Middletown NY restaurants"

**建議**：建立 `/blog` 頁面，定期發布：
- 臺灣美食文化介紹（中英雙語）
- 新菜品上市公告
- 季節限定優惠
- 在地社區活動參與

### 4.2 社群媒體連結

**Footer 連結**：
- Instagram（`@taiwanway10940`）✅
- Facebook（`@taiwanway10940`）✅ — 但 Facebook 實際帳號為 `@TaiwanWayKitchen`

**缺失**：
- 無 Google Business Profile 連結
- 無 Yelp 連結
- 無 TikTok（餐飲業流量來源）
- Instagram 嵌入或社群牆（Social Feed）

### 4.3 評論/推薦區塊

**現狀**：網站上完全沒有顯示客戶評論或推薦。

**建議**：
1. 在首頁加入「顧客好評」區塊，嵌入 Yelp / Google 精選評論
2. 加入 Google Reviews Widget
3. 鼓勵客人留評（QR code 導向 Google Reviews）

### 4.4 活動/優惠推廣

**現狀**：無。

**建議**：
- 加入「最新消息」或「本週特餐」區塊
- 利用 `order.taiwanwayny.com` 的「預購團購」功能做推廣
- 節日特別菜單（農曆新年、中秋節等）

### 4.5 線上訂餐整合

**發現**：`order.taiwanwayny.com` 是獨立子網域，提供「現點現拿」和「預購團購」。

**問題**：
- 子網域的 SEO 權重與主站分離
- 主站菜單頁沒有顯示價格
- 從菜單頁到訂餐需要跳轉子網域

**建議**：考慮將訂餐功能整合到主站路徑 `/order`，或至少在菜單頁加入明顯的「立即訂購」按鈕。

---

## 五、Google Maps 嵌入問題

**發現**：首頁的 Google Maps「Open in Maps」連結指向：
```
https://www.google.com/maps/undefined
```

這是一個壞連結。原因是 `<iframe>` 嵌入的 `src` 設定可能有誤，導致 place card 的連結無法正確解析。

**建議**：修復 Google Maps 嵌入的 Place ID 或座標設定，確保「Open in Maps」指向正確的 Google Maps 位置。

---

## 六、優先行動清單

### P0（立即修復 — 影響重大，工程量低）

| # | 項目 | 預估工時 | 影響 |
|---|------|---------|------|
| 1 | 建立 `robots.txt` | 5 分鐘 | Google 索引基礎 |
| 2 | 建立 `sitemap.xml`（Next.js sitemap.ts） | 15 分鐘 | Google 索引完整性 |
| 3 | 修復 Google Maps「undefined」壞連結 | 10 分鐘 | 使用者體驗 |
| 4 | 每頁獨立 `<title>` 和 `<meta description>` | 30 分鐘 | 搜尋結果顯示 |
| 5 | 加入 `<link rel="canonical">` | 15 分鐘 | 避免重複內容 |

### P1（一週內完成 — 影響顯著）

| # | 項目 | 預估工時 | 影響 |
|---|------|---------|------|
| 6 | 加入 Open Graph + Twitter Card 標籤 | 1 小時 | 社群分享預覽 |
| 7 | 首頁地圖改用 Static Maps 或 lazy iframe | 2 小時 | 首頁載入速度提升 30%+ |
| 8 | 將 `.png` 圖片轉為 `.webp` | 1 小時 | 頁面大小減少 40%+ |
| 9 | 菜單頁和關於頁加入 H1 標題 | 15 分鐘 | 語義結構 |
| 10 | 限制 Google Maps API key referrer | 10 分鐘 | 安全性 |

### P2（一個月內完成 — 策略性提升）

| # | 項目 | 預估工時 | 影響 |
|---|------|---------|------|
| 11 | 建立 TripAdvisor 頁面 | 1 小時 | 觀光客可見度 |
| 12 | 統一所有平台 NAP（特別是 Facebook 更名） | 2 小時 | 在地 SEO 信號 |
| 13 | 加入顧客評論區塊（嵌入 Google Reviews） | 3 小時 | 社會認同 |
| 14 | 加入 hreflang 標籤（如有英文版） | 30 分鐘 | 多語言 SEO |
| 15 | 擴充 JSON-LD（sameAs、hasMenu、paymentAccepted） | 1 小時 | 搜尋豐富結果 |

### P3（長期規劃 — 持續內容策略）

| # | 項目 | 預估工時 | 影響 |
|---|------|---------|------|
| 16 | 建立 `/blog` 部落格頁面 | 4 小時 | 長尾關鍵字流量 |
| 17 | 發布臺灣美食文化文章（中英雙語） | 持續 | 有機搜尋流量 |
| 18 | 加入 TikTok 連結和短影片嵌入 | 1 小時 | Z 世代觸及 |
| 19 | 主站整合線上訂餐（或至少價格顯示） | 8 小時 | 轉換率 |
| 20 | 建立 Google Merchant Center 餐廳資料 | 2 小時 | Google 搜尋食物訂購 |

---

## 七、競爭對手參考

搜尋「Taiwanese food Middletown NY」時，以下平台排在 `taiwanwayny.com` 之前：
- Yelp
- Postmates / Uber Eats
- MapQuest
- **taiwanway.res-menu.net**（第三方菜單網站，可能搶走流量）

**建議**：聯繫 `taiwanway.res-menu.net` 確認是否為授權使用，如果不是，要求移除或加入指向官網的 canonical 連結。

---

## 附錄：發現的所有 URL

| URL | 狀態 | 備註 |
|-----|------|------|
| `https://taiwanwayny.com/` | 200 | 主頁 |
| `https://taiwanwayny.com/menu` | 200 | 菜單（9 頁分頁） |
| `https://taiwanwayny.com/about` | 200 | 關於我們 |
| `https://taiwanwayny.com/contact` | 200 | 聯絡頁面（地圖完整版有 sitemap 中發現） |
| `https://order.taiwanwayny.com/` | 200 | 線上訂餐子網域 |
| `https://order.taiwanwayny.com/order` | - | 現點現拿 |
| `https://order.taiwanwayny.com/group-buy` | - | 預購團購 |
| `https://taiwanwayny.com/robots.txt` | 404 | 缺失 |
| `https://taiwanwayny.com/sitemap.xml` | 404 | 缺失 |
| `https://www.taiwanwayny.com/` | 301→200 | 正確重導向至非 www |
