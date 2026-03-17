# TaiwanWay 網站 Bug 報告 — 第二輪驗證

**網址**：https://taiwanwayny.com
**驗證日期**：2026-03-18
**驗證工具**：Firecrawl scrape + curl HTTP headers
**驗證人**：自動化測試 + 人工分析

---

## Bug #1：Google Maps「Open in Maps」連結指向 `maps/undefined`

**嚴重度**：🔴 高（使用者無法透過地圖導航到餐廳）

### 現象

首頁「來店用餐」區塊嵌入的 Google Maps iframe 內部，預設的 Place Card 上有一個「Open in Maps」按鈕，其 href 值為：

```
https://www.google.com/maps/undefined
```

點擊後會打開 Google Maps 首頁，而非餐廳位置。

### 重現步驟

1. 開啟 https://taiwanwayny.com
2. 捲動到底部「來店用餐」區塊
3. 在 Google Maps 嵌入地圖上，觀察左下角的「Open in Maps」連結
4. 點擊該連結 → 導向 `https://www.google.com/maps/undefined`（404-like 體驗）

### 根本原因

Google Maps Embed iframe 使用的 embed URL 中，Place ID 設定為空值（`!1s0x0%3A0x0`），導致 Google Maps Embed API 無法解析正確的地點，Place Card 產生的連結包含 `undefined`：

```html
<!-- 目前的 iframe src（問題所在） -->
src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d2989.0!2d-74.4222!3d41.4459!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x0%3A0x0!2zNDHCsDI2JzQ1LjIiTiA3NMKwMjUnMTkuOSJX!5e0!3m2!1sen!2sus!4v1234567890"
```

`!1s0x0%3A0x0` 表示 Place ID 為空（0x0:0x0），Google 無法將其映射到任何商家。

### 建議修復

**方法 A（推薦）：使用 Google Maps Place Embed**

先取得 TaiwanWay 的 Google Place ID。根據地址「26 South St, Middletown, NY 10940」，正確的 Place embed URL 應為：

```html
<iframe
  src="https://www.google.com/maps/embed/v1/place?key=YOUR_API_KEY&q=Taiwanway+26+South+St+Middletown+NY+10940"
  width="100%"
  height="100%"
  style="border:0"
  allowfullscreen=""
  loading="lazy"
  referrerpolicy="no-referrer-when-downgrade"
></iframe>
```

**方法 B（快速修復）：使用 Search embed（不需要 Place ID）**

```html
<iframe
  src="https://www.google.com/maps/embed/v1/search?key=YOUR_API_KEY&q=Taiwanway+26+South+St+Middletown+NY+10940"
  ...
></iframe>
```

**方法 C（最簡單）：直接用 Google Maps 分享連結**

到 Google Maps 搜尋「Taiwanway 26 South St Middletown NY」→ 點「分享」→「嵌入地圖」→ 複製 iframe 代碼。

**備註**：頁面上另一個「Get Directions」按鈕的連結是正確的：
```
https://www.google.com/maps/dir/?api=1&destination=26+South+St+Middletown+NY+10940
```

---

## Bug #2：www vs non-www 使用 307 臨時重定向（應為 301）

**嚴重度**：🟡 中（影響 SEO、不影響使用者功能）

### 現象

```
$ curl -sI https://www.taiwanwayny.com

HTTP/2 307
location: https://taiwanwayny.com/
server: Vercel
```

`www.taiwanwayny.com` 會重定向到 `taiwanwayny.com`，但使用的是 **307 Temporary Redirect** 而非 **301 Permanent Redirect**。

### 重現步驟

1. 在瀏覽器輸入 `www.taiwanwayny.com`
2. 觀察 Network 面板，確認返回 307 而非 301
3. 最終頁面 URL 為 `taiwanwayny.com`（正確）

### 問題

- **307 臨時重定向**：搜尋引擎不會將兩個 URL 合併為同一頁面的權重，導致 SEO 分數分散
- **301 永久重定向**：搜尋引擎會合併權重到目標 URL

### 建議修復

在 Vercel Dashboard 或 `vercel.json` 中設定 301 永久重定向：

```json
{
  "redirects": [
    {
      "source": "/(.*)",
      "has": [{ "type": "host", "value": "www.taiwanwayny.com" }],
      "destination": "https://taiwanwayny.com/$1",
      "permanent": true
    }
  ]
}
```

或在 Vercel Dashboard → Settings → Domains 中，確認 `www.taiwanwayny.com` 設為 redirect（非 alias），並選擇 301。

### 現狀評估

- 重定向本身是正確方向（www → non-www）
- 重定向目標正確（`taiwanwayny.com`）
- 問題僅在於 HTTP 狀態碼（307 vs 301）

---

## Bug #3：社群媒體連結 — 缺少 Yelp

**嚴重度**：🟡 中（影響餐廳在本地搜尋的曝光度）

### 現狀

Footer 區塊有兩個社群連結：

| 平台 | URL | HTTP 狀態 | 正確性 |
|------|-----|-----------|--------|
| Instagram | https://www.instagram.com/taiwanway10940/ | ✅ 200 OK | ✅ 正確 |
| Facebook | https://www.facebook.com/taiwanway10940/ | ✅ 200 OK | ✅ 正確 |
| Yelp | — | ❌ 未設定 | 缺少 |

### 問題

1. **缺少 Yelp 連結**：對美國餐廳來說，Yelp 是最重要的評論平台之一。未設定 Yelp 連結會讓潛在顧客更難找到餐廳評價。
2. **缺少 Google Business Profile 連結**：也建議加入。

### 建議修復

在 Footer 的社群連結區塊（Instagram 和 Facebook 圖標旁邊）加入 Yelp 圖標和連結：

```tsx
{/* 在 Footer 社群連結區塊加入 */}
<a href="https://www.yelp.com/biz/taiwanway-middletown" target="_blank" rel="noopener noreferrer" aria-label="Yelp">
  {/* Yelp SVG icon */}
</a>
```

需先確認 TaiwanWay 在 Yelp 上的商家頁面 URL，如尚未建立則需先 claim business。

---

## Bug #4：導航「聯絡」連結指向 `/contact` 頁面 — 功能正常但有改善空間

**嚴重度**：🟢 低（頁面存在且功能正常）

### 現狀驗證

第一輪測試認為「聯絡」連結無對應頁面。**經第二輪驗證，此判斷不正確。**

```
Header Nav: 首頁 | 菜單 | 關於 | 聯絡
              /      /menu   /about   /contact
```

- `https://taiwanwayny.com/contact` → **HTTP 200**，頁面存在
- 頁面內容包含：營業時間、地址、電話、email、嵌入式 Google Maps（帶正確定位）

### 頁面結構

```
/contact 頁面內容：
├── Hero 圖片（店面照片）
├── 「與我們聯繫」標題
├── 營業時間（週一、二、五、六 11:00 AM - 7:00 PM）
├── 地址（26 South St, Middletown, NY）
├── 電話（845-381-1002）
├── Email（usamyheish@gmail.com）
├── 嵌入式 Google Maps（正確定位）
└── 「前往地圖」按鈕
```

### 輕微問題

1. `/contact` 頁面的 Google Maps 嵌入與首頁使用不同的實現方式。/contact 頁面的地圖**正確定位**，可看到 map tiles 和正確的 Google Maps 搜尋連結：
   ```
   https://www.google.com/maps/search/?api=1&query=Taiwanway+26+South+St+Middletown+NY
   ```
   而首頁的嵌入地圖則有 `undefined` 問題（見 Bug #1）。

2. `/contact` 頁面缺少 Header 和 Footer（與其他頁面不一致的版面配置）。

### 建議

- 可考慮將首頁的 Maps embed 替換為 `/contact` 頁面使用的實現方式（已正確運作）。

---

## Bug #5：菜單頁分類標籤 — 部分分類內容未被初始載入

**嚴重度**：🟡 中（影響 SEO、不影響互動使用者）

### 現狀

菜單頁有 **9 個分類標籤**，但只有部分分類的內容在初始 HTML 中載入。其餘分類需要使用者點擊才會透過 client-side 渲染載入。

**9 個分類標籤**：
1. 招牌推薦
2. 台灣紅茶
3. 無咖啡因
4. 茉莉綠茶
5. 台灣烏龍茶
6. 京都抹茶
7. 現沖高山茶
8. 主餐
9. 甜點

**Firecrawl 可抓到的菜品（初始載入）**：

| 分類 | 品項數 | 圖片 | 描述 | 狀態 |
|------|--------|------|------|------|
| 招牌推薦 | 3 | 3/3 ✅ | 3/3 ✅ | 正常（hero 頁面） |
| 珍珠奶茶系列* | 4 | 4/4 ✅ | 4/4 ✅ | 正常 |
| 奶茶系列* | 2 | 2/2 ✅ | 2/2 ✅ | 正常 |
| 綠茶系列* | 1 | 1/1 ✅ | 1/1 ✅ | 正常 |
| 檸檬飲品* | 1 | 1/1 ✅ | 1/1 ✅ | 正常 |
| 甜點* | 3 | 3/3 ✅ | 3/3 ✅ | 正常 |

*（屬於「台灣紅茶」標籤頁的子分類）

**無法確認的分類**（需點擊標籤才會載入）：
- 無咖啡因
- 茉莉綠茶
- 台灣烏龍茶
- 京都抹茶
- 現沖高山茶
- 主餐

### 問題

1. **SEO 影響**：搜尋引擎爬蟲（Googlebot）可能無法索引所有分類下的菜品。
2. **菜品資料完整性**：已載入的 14 個品項全部有圖片和描述，資料完整。
3. **無價格資訊**：所有菜品都未標示價格。

### 建議修復

1. **SSR/SSG**：考慮用 Server-Side Rendering 預載所有分類的內容。
2. **或者**：確保所有菜品的 HTML 在初始頁面載入時就已存在（即使視覺上隱藏），以便搜尋引擎索引。
3. **加入價格**：每個菜品卡片應加入價格欄位。

---

## Bug #6：行動裝置相容性

**嚴重度**：🟢 低（基本設定正確，無重大問題）

### 驗證結果

| 檢查項目 | 結果 |
|----------|------|
| `viewport` meta tag | ✅ `width=device-width, initial-scale=1` |
| 響應式 CSS 框架 | ✅ Tailwind CSS（內建響應式工具） |
| 導航列 | ✅ 桌面版：水平導航 / 行動版：漢堡選單（`md:hidden`） |
| 圖片 | ✅ 使用 `next/image`，自動產生 srcset 響應式圖片 |
| 字型 | ✅ 使用相對單位 |
| 水平捲動風險 | ⚠️ 低風險 |

### 行動版 Header 結構

```html
<!-- 桌面版導航（md 以上顯示） -->
<nav class="hidden md:flex items-center gap-8">...</nav>

<!-- 行動版漢堡選單（md 以下顯示） -->
<div class="md:hidden flex items-center gap-2">
  <button>☰</button>
</div>
```

### 潛在問題

1. **菜單頁分類標籤的水平捲動**：9 個分類標籤在行動裝置上需要水平捲動，已有 `overflow-x-auto scrollbar-hide` 處理，但捲動條被隱藏，使用者可能不知道可以左右滑動。
2. **首頁 Google Maps 嵌入**：固定寬度 `width: 552px; height: 311px`（靜態地圖圖片），在窄螢幕上可能導致水平溢出。但外層容器有 `overflow-hidden`，應不會影響頁面整體。

### 建議

1. 在菜單頁分類標籤區塊，加入「可滑動」的視覺提示（如左右箭頭或漸層遮罩效果）。
2. 確保地圖嵌入使用百分比寬度而非固定像素。

---

## 額外發現

### A. Header 有「Order Online」按鈕

```html
<a href="https://order.taiwanwayny.com/" target="_blank">Order Online</a>
```

此按鈕連結到獨立的線上點餐系統 `order.taiwanwayny.com`，說明線上點餐功能已獨立部署。

### B. 語言切換功能

Header 有語言切換按鈕（目前顯示「中文」），有 dropdown menu 但未確認是否有英文版本。

### C. Cookie Consent Banner

底部有 Cookie 同意橫幅，使用中文。功能正常，但在英文版（如有）也應顯示英文。

---

## 優先修復排序

| 優先級 | Bug | 預估工時 | 影響 |
|--------|-----|----------|------|
| 1 | #1 Google Maps undefined | 30 分鐘 | 使用者無法導航到店 |
| 2 | #5 菜單無價格 | 2 小時 | 顧客無法判斷消費預算 |
| 3 | #2 www 307 → 301 | 10 分鐘 | SEO 權重分散 |
| 4 | #3 缺少 Yelp 連結 | 20 分鐘 | 本地搜尋曝光 |
| 5 | #5 菜單 SSR | 4 小時 | SEO 索引不完整 |
| 6 | #6 行動版優化 | 1 小時 | 使用者體驗 |
| 7 | #4 /contact 頁面一致性 | 1 小時 | 品牌一致性 |

---

*報告產出時間：2026-03-18*
*下次驗證：修復上述問題後進行第三輪測試*
