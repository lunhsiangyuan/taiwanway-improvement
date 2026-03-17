# TaiwanWay 網站審計報告

**網址**：https://taiwanwayny.com
**審計日期**：2026-03-18
**工具**：Firecrawl (scrape + map + screenshot)

---

## 1. 網站結構總覽

### 發現的所有頁面（共 3 個）

| 路徑 | 頁面名稱 | 說明 |
|------|---------|------|
| `/` | 首頁 | Hero、故事、招牌推薦、來店資訊 |
| `/menu` | 菜單頁 | 完整菜單，分類標籤頁切換 |
| `/about` | 關於我們 | 餐廳故事與創辦理念 |

**備註**：`www.taiwanwayny.com` 與 `taiwanwayny.com` 均可訪問，但 map 顯示為獨立 URL，需確認是否已設定 301 重定向（www → non-www 或反之）。

### 網站導航結構

```
Header Nav:  首頁 | 菜單 | 關於 | 聯絡
Footer:      快速連結（首頁/菜單/關於/聯絡）+ 營業時間 + 聯絡資訊
```

**Footer 注意**：Footer 有「聯絡」連結，但實際並無獨立 `/contact` 頁面，推測是錨點連結到首頁的「來店用餐」區塊。

---

## 2. 技術棧分析

### 核心框架

| 技術 | 詳情 |
|------|------|
| **Next.js** | App Router（React Server Components） |
| **React** | 透過 Next.js 使用 |
| **部署平台** | Vercel（Vercel Blob Storage 用於圖片） |
| **CSS 框架** | Tailwind CSS（branding API 偵測到） |
| **字型** | Playfair Display SC（標題）+ Karla（正文），woff2 預載 |
| **圖片優化** | Next.js `<Image>` 組件（`/_next/image`），16+ 張優化圖片 |
| **地圖** | Google Maps JavaScript API（嵌入式靜態地圖） |
| **圖片儲存** | Vercel Blob Storage（`hebbkx1anhila5yf.public.blob.vercel-storage.com`） |
| **Cookie 同意** | 自訂 `CookieConsentBanner` 組件 |
| **Schema.org** | JSON-LD 結構化資料（Restaurant type） |

### Next.js 技術細節

- **路由模式**：App Router（偵測到 `__next_f` RSC 標記）
- **SSR/RSC**：使用 React Server Components
- **圖片**：使用 `next/image` 搭配 srcset 響應式圖片
- **字型**：使用 Next.js Font Optimization（preload woff2）

### 第三方服務

- Google Maps API（地圖嵌入）
- Vercel Blob Storage（圖片 CDN）
- Facebook & Instagram（社群連結）

---

## 3. 品牌設計分析

### 配色方案

| 用途 | 色碼 | 說明 |
|------|------|------|
| 主色 | `#B88C14` | 金色，用於按鈕與強調 |
| 背景 | `#FAF7F2` | 暖白色 |
| 文字 | `#2D1810` | 深棕色 |
| 配色方案 | Light | 淺色主題 |

### 字型

- **標題**：Playfair Display SC（serif），h1 = 128px, h2 = 48px
- **正文**：Karla（sans-serif），body = 14px
- **風格**：典雅復古，帶有台灣文化韻味

### UI 組件

- **主按鈕**：金色背景 + 白色文字 + 完全圓角（pill 形狀）
- **次按鈕**：透明背景 + 白色邊框 + 完全圓角
- **圓角**：基本元素 0px（方正），按鈕 9999px（全圓）
- **間距基準**：4px

### 品牌個性

- **語調**：活潑 (playful)
- **能量**：中等 (medium)
- **目標受眾**：美食愛好者 (food enthusiasts)

---

## 4. 各頁面詳細內容

### 4.1 首頁 (`/`)

**區塊結構**：

1. **Hero 區塊** — 全幅背景圖，標題「TaiwanWay 臺灣味」，副標題，兩個 CTA 按鈕（瀏覽菜單 / 我們的故事）
2. **我們的故事** — 文字介紹 + 兩張圖片（餐廳內部、手工製麵），含引言區塊
3. **經典推薦** — 5 張招牌菜卡片（珍珠奶茶、牛肉麵、滷肉飯、鳳梨酥、烏龍茶），連結到完整菜單
4. **來店用餐** — Google Maps 嵌入 + 地址/電話/email/營業時間 + Get Directions / Call Us 按鈕
5. **Footer** — 快速連結 + 營業時間 + 聯絡資訊 + 版權聲明
6. **Cookie Banner** — 底部彈出的 Cookie 同意橫幅

### 4.2 菜單頁 (`/menu`)

**菜單分類標籤**（頁面頂部橫向切換）：

1. 招牌推薦
2. 台灣紅茶
3. 無咖啡因
4. 茉莉綠茶
5. 台灣烏龍茶
6. 京都抹茶
7. 現沖高山茶
8. 主餐
9. 甜點

**已發現的菜品**（共 14 項，部分分類可能有更多）：

| 分類 | 菜品 | 英文名 | 標籤 |
|------|------|--------|------|
| 招牌推薦 | 招牌珍珠奶茶 | Signature Bubble Tea | - |
| 招牌推薦 | 紅燒牛肉麵 | Braised Beef Noodle Soup | - |
| 招牌推薦 | 古早味滷肉飯 | Braised Pork Rice | - |
| 珍珠奶茶系列 | 黑糖珍珠鮮奶 | Brown Sugar Bubble Milk | 冷飲、無咖啡因 |
| 珍珠奶茶系列 | 招牌珍珠奶茶（熱） | Signature Bubble Tea (Hot) | 熱飲 |
| 珍珠奶茶系列 | 茉香綠茶珍珠 | Jasmine Green Bubble Tea | 冷飲、熱飲 |
| 珍珠奶茶系列 | 蜜香烏龍珍珠 | Honey Oolong Bubble Tea | 冷飲、熱飲 |
| 奶茶系列 | 台式奶茶 | Taiwanese Milk Tea | 冷飲、熱飲 |
| 奶茶系列 | 茉香綠奶茶 | Jasmine Green Milk Tea | 冷飲、熱飲 |
| 綠茶系列 | 蜂蜜茉香綠茶 | Honey Jasmine Green Tea | 冷飲、熱飲 |
| 檸檬飲品 | 冬瓜檸檬 | Winter Melon Lemonade | 冷飲、無咖啡因 |
| 甜點 | 芒果椰香奶酪 | Mango Coconut Pannacotta | 甜點 |
| 甜點 | 芋頭奶酪 | Taro Pannacotta | 甜點 |
| 甜點 | 茶點糕 | Tea Cake | 甜點、手工烘焙 |

**菜品卡片資訊**：每張卡片包含圖片、中/英文名稱、詳細描述、過敏原標示、冷/熱飲標籤

**注意**：菜單使用標籤頁切換，Firecrawl 抓到的是預設載入的「台灣紅茶」分類下的內容。「主餐」分類的品項（如牛肉麵、滷肉飯的完整列表）需要點擊標籤才會載入，可能是 client-side rendering。

### 4.3 關於我們 (`/about`)

**內容結構**：

1. **Hero 圖片** — 店面照片（櫻花季）
2. **標題** — 「關於我們」
3. **品牌故事** — 創辦人是一位母親，陪小孩來 Middletown 念書，因愛上這裡而開店，解鄉愁
4. **經營理念** — 使用 Adams 新鮮食材 + 台灣獨特香料與茶葉，純天然不過度加工
5. **文化使命** — 不僅是餐廳，更是文化交流平台

---

## 5. Schema.org 結構化資料

網站已嵌入 JSON-LD 結構化資料（Restaurant type），包含：

```json
{
  "@type": "Restaurant",
  "name": "Taiwanway",
  "address": "26 South St, Middletown, NY 10940",
  "geo": { "latitude": 41.4459, "longitude": -74.4229 },
  "telephone": "+18453811002",
  "priceRange": "$$",
  "servesCuisine": "Taiwanese",
  "openingHours": "Mon, Tue, Fri, Sat: 11:00-19:00",
  "acceptsReservations": false,
  "menu": "https://taiwanwayny.com/menu"
}
```

---

## 6. SEO 與可訪問性

### SEO

| 項目 | 狀態 | 說明 |
|------|------|------|
| Title Tag | ✅ | "Taiwanway \| Authentic Taiwanese Cuisine" |
| Meta Description | ✅ | "Authentic Taiwanese beef noodles, braised pork rice, pineapple cakes and bubble tea in New York" |
| Open Graph Tags | ❌ 缺少 | 未偵測到 og:title, og:image 等 |
| JSON-LD Schema | ✅ | Restaurant 結構化資料完整 |
| Favicon | ✅ | 已設定 |
| Language Tag | ✅ | `lang="zh"` |
| Responsive | ✅ | viewport meta tag 已設定 |
| Canonical URL | ⚠️ 待確認 | www vs non-www 可能有重複內容問題 |

### 可訪問性 (Accessibility)

| 項目 | 狀態 | 說明 |
|------|------|------|
| ARIA 屬性 | ⚠️ 基本 | 11 個 ARIA 屬性（aria-label, aria-expanded 等） |
| Alt Text | ✅ | 圖片有中文 alt text |
| 語義化 HTML | ✅ | 使用 header, footer, section 等 |
| 鍵盤導航 | ⚠️ 待測試 | 需手動測試 |

---

## 7. 發現的問題與改善建議

### 嚴重度：高

1. **缺少 Open Graph 標籤**
   - 問題：分享到 Facebook/LINE/iMessage 時無法正確顯示預覽圖片和摘要
   - 建議：在 layout.tsx 加入 og:title, og:description, og:image, og:url

2. **菜單頁無價格資訊**
   - 問題：所有菜品都沒有標示價格，顧客無法在線上了解消費預算
   - 建議：在每個菜品卡片加上價格顯示

3. **www vs non-www 重複內容**
   - 問題：`www.taiwanwayny.com` 和 `taiwanwayny.com` 都可訪問，map 顯示為不同 URL
   - 建議：在 Vercel 或 DNS 設定 301 重定向，統一到同一個網域

### 嚴重度：中

4. **菜單頁標籤切換是 client-side**
   - 問題：搜尋引擎可能無法索引所有分類的菜品（如「主餐」、「台灣烏龍茶」等分類下的品項）
   - 建議：考慮使用 SSR 或靜態生成每個分類的頁面，或確保所有內容在初始 HTML 中

5. **Google Maps 嵌入連結損壞**
   - 問題：「Open in Maps」連結指向 `https://www.google.com/maps/undefined`（undefined!）
   - 建議：修正為正確的 Google Maps Place URL

6. **缺少線上點餐功能**
   - 問題：網站僅展示菜單，無法直接線上點餐或加入購物車
   - 建議：整合 Square Online / 自建點餐系統

7. **Meta Description 中英混用不一致**
   - 問題：頁面語言為 `zh`，但 meta description 是純英文；所有子頁面共用同一個 description
   - 建議：每個頁面設定獨立的中英文 meta description

### 嚴重度：低

8. **缺少社群媒體連結**
   - 問題：HTML 中偵測到 Facebook 和 Instagram 引用，但頁面上未顯示社群媒體圖標/連結
   - 建議：在 Footer 加入社群媒體連結圖標

9. **Cookie Banner 語言**
   - 問題：Cookie 同意橫幅使用中文，對非中文使用者可能造成困惑
   - 建議：根據使用者語言偏好顯示對應語言，或提供中英雙語

10. **缺少 404 頁面**
    - 問題：未知路由的處理方式未確認
    - 建議：建立自訂 404 頁面，引導使用者回到主要頁面

11. **營業時間資訊**
    - 問題：一週只營業 4 天（一、二、五、六），這對潛在顧客可能是重要資訊，但未特別強調
    - 建議：在首頁 Hero 區塊或固定位置醒目標示營業日

12. **圖片檔案格式**
    - 問題：產品圖使用 `.webp`（好），但首頁圖片使用 `.png`（較大）
    - 建議：統一轉換為 WebP 或 AVIF 格式以加速載入

---

## 8. 營業資訊摘要

| 項目 | 內容 |
|------|------|
| 店名 | TaiwanWay 臺灣味 |
| 地址 | 26 South St, Middletown, NY 10940 |
| 電話 | 845-381-1002 |
| Email | usamyheish@gmail.com |
| 價位 | $$ |
| 料理類型 | Taiwanese |
| 營業時間 | 週一、二、五、六 11AM-7PM（週三、四、日公休） |
| 接受訂位 | 否 |

---

## 9. 截圖存檔

- 首頁全頁截圖：`./screenshot-home.png`
- 菜單頁全頁截圖：`./screenshot-menu.png`

---

## 10. 總結

TaiwanWay 網站是一個使用現代技術棧（Next.js App Router + Tailwind + Vercel）打造的小型餐廳展示網站。設計風格溫暖典雅，品牌識別清晰。網站結構簡潔（僅 3 個頁面），內容以中文為主，目標受眾是在 Middletown 地區的台灣美食愛好者。

**主要優點**：
- 現代技術棧，載入速度應該不錯
- 品牌設計一致，視覺效果佳
- JSON-LD 結構化資料完整
- 菜品描述詳細，含過敏原標示
- 圖片質量高，使用 Next.js Image 優化

**最需優先解決**：
1. 修正 Google Maps 的 `undefined` 連結
2. 補上 Open Graph 標籤（影響社群分享效果）
3. 菜單加上價格
4. 統一 www/non-www 網域
