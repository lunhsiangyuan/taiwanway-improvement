# Round 4：Taiwan Way 四週實作路線圖

> **taiwanwayny.com + order.taiwanwayny.com**
> 制定日期：2026-03-18
> 依據：三輪分析（11 份報告、33 項改善項目、28 項無障礙問題）
> 目標：4 週內完成基礎修復 → 轉換優化 → 功能擴充 → 策略啟動

---

## 目錄

1. [Quick Win 清單（30 分鐘內可完成）](#quick-win-清單)
2. [Week 1：基礎修復 Foundation Fixes](#week-1基礎修復-foundation-fixes)
3. [Week 2：轉換優化 Conversion Boost](#week-2轉換優化-conversion-boost)
4. [Week 3：功能擴充 Feature Expansion](#week-3功能擴充-feature-expansion)
5. [Week 4：策略啟動 Strategic Launch](#week-4策略啟動-strategic-launch)
6. [成本預算表（4 週總計）](#成本預算表)
7. [KPI 追蹤表](#kpi-追蹤表)
8. [風險與應對方案](#風險與應對方案)
9. [依賴關係圖](#依賴關係圖)

---

## Quick Win 清單

**30 分鐘內可完成、零成本、立即見效的改善項目：**

| # | 項目 | 預估時間 | 預期效果 | 所需技能 |
|---|------|---------|---------|---------|
| QW-1 | 建立 `public/robots.txt`（`User-agent: * Allow: / Sitemap: ...`） | 5 分鐘 | Google 索引基礎 | 前端 |
| QW-2 | Vercel Dashboard 確認 www → non-www 為 301（非 307） | 5 分鐘 | SEO 權重合併 | 非技術 |
| QW-3 | Google Maps API Key 加入 referrer 限制（Google Cloud Console） | 10 分鐘 | 防止 API 被濫用 | 非技術 |
| QW-4 | Yelp Business 修正分類（Bakeries → Taiwanese Restaurant） | 10 分鐘 | +5-10% 搜尋曝光 | 非技術 |
| QW-5 | Google Business Profile 加入「Order Online」連結指向 order 子網域 | 5 分鐘 | 導流至自有系統 | 非技術 |
| QW-6 | GBP 加入「Menu」連結指向 taiwanwayny.com/menu | 5 分鐘 | 提升 GBP 完整度 | 非技術 |
| QW-7 | GBP 上傳 10 張高品質美食照片 | 15 分鐘 | 提升 Google Maps 曝光 | 非技術 |
| QW-8 | GBP 選擇正確商家類別（Primary: Taiwanese Restaurant） | 5 分鐘 | 搜尋精準度 | 非技術 |
| QW-9 | 回覆所有現有 Google/Yelp Reviews | 15 分鐘 | 提升評價互動信號 | 非技術 |
| QW-10 | Vercel DNS 加入 SPF/DMARC TXT 記錄（防 domain spoofing） | 10 分鐘 | 安全性基礎 | 後端 |

> **預估總時間**：~1.5 小時（可在 Day 1 上午全部完成）
> **預估影響**：Google 索引頁數從 ~1 頁 → 可索引全站 4 頁 + order 子網域

---

## Week 1：基礎修復 Foundation Fixes

**目標**：修復所有 P0 阻斷性問題，建立數據追蹤基礎，讓 Google 能正確索引網站。

### Day 1（週一）— SEO 基礎 + 分析工具

| 任務 | 預估時間 | 技能 | 依賴 | 驗證方式 |
|------|---------|------|------|---------|
| **完成所有 Quick Wins（QW-1 ~ QW-10）** | 1.5h | 前端 + 非技術 | 無 | robots.txt 回傳 200、GBP 資訊更新 |
| **安裝 Google Analytics 4** | 1h | 前端 | 無 | GA4 即時報告顯示訪客 |
| **安裝 Google Search Console** | 30min | 非技術 | GA4 完成 | 驗證網域所有權 |
| **安裝 Microsoft Clarity** | 30min | 前端 | 無 | Clarity Dashboard 可見 session |
| **建立 `app/sitemap.ts`**（Next.js 動態 sitemap） | 30min | 前端 | robots.txt | `sitemap.xml` 列出所有頁面 |

**Day 1 小計**：~4 小時

**預估影響**：
- 營收影響：無直接影響，但為所有後續優化提供數據基礎
- 流量影響：2-4 週後 Google 索引頁數提升 300-400%

**是否需要外部服務/費用**：全部免費（GA4、GSC、Clarity 皆免費）

---

### Day 2（週二）— 關鍵 Bug 修復

| 任務 | 預估時間 | 技能 | 依賴 | 驗證方式 |
|------|---------|------|------|---------|
| **修復 Google Maps「undefined」壞連結** | 30min | 前端 | 無 | 點擊「Open in Maps」正確導向餐廳 |
| — 方法：改用 `embed/v1/place?q=Taiwanway+26+South+St+Middletown+NY+10940` | | | | |
| **每頁獨立 `<title>` + `<meta description>`** | 1h | 前端 | 無 | 檢視各頁 `<head>` 標籤 |
| — `/` → `TaiwanWay \| Authentic Taiwanese Cuisine in Middletown, NY` | | | | |
| — `/menu` → `Menu \| Bubble Tea, Beef Noodle Soup & More \| TaiwanWay` | | | | |
| — `/about` → `About Us \| TaiwanWay - Taiwanese Restaurant in Middletown` | | | | |
| — `/contact` → `Hours & Location \| TaiwanWay - Middletown NY` | | | | |
| **加入 `<link rel="canonical">` 到每頁** | 30min | 前端 | title 修改完成 | HTML 原始碼包含 canonical |
| **修改 `<html lang="zh">` → `<html lang="zh-TW">`** | 5min | 前端 | 無 | HTML 標籤更新 |

**Day 2 小計**：~2 小時

**預估影響**：
- 流量影響：Google 搜尋結果顯示差異化標題，CTR +15-25%
- 使用者體驗：Maps 連結修復，到店導航正常

---

### Day 3（週三）— 安全性修復

| 任務 | 預估時間 | 技能 | 依賴 | 驗證方式 |
|------|---------|------|------|---------|
| **CORS 修復**：`Access-Control-Allow-Origin: *` → 白名單 | 1h | 後端 | 無 | `curl -I` 確認不再回傳 `*` |
| — 在 `middleware.ts` 中設定白名單（taiwanwayny.com + order 子域） | | | | |
| **HSTS 加入 `includeSubDomains; preload`** | 15min | 後端 | 無 | `curl -I` 確認標頭更新 |
| **子網域 order.taiwanwayny.com 加入安全標頭** | 1h | 後端 | 無 | `curl -I order.taiwanwayny.com` 確認 CSP、X-Frame-Options 等 |
| — CSP、X-Frame-Options、X-Content-Type-Options、Referrer-Policy | | | | |
| **Permissions-Policy 擴充**（加入 payment, usb, magnetometer 等） | 15min | 後端 | 無 | `curl -I` 確認 |

**Day 3 小計**：~2.5 小時

**預估影響**：
- 安全評級：B+ → A-
- 營收影響：無直接影響，但降低安全風險

---

### Day 4（週四）— OG Tags + 社群預覽

| 任務 | 預估時間 | 技能 | 依賴 | 驗證方式 |
|------|---------|------|------|---------|
| **製作 OG Image**（1200x630px 招牌菜照片） | 1h | 設計 | 有招牌菜照片 | 圖片檔案就緒 |
| **全站加入 Open Graph + Twitter Card 標籤** | 1h | 前端 | OG Image 完成 | Facebook Sharing Debugger 驗證 |
| — 使用 Next.js `metadata` export，每頁獨立 og:title / og:description / og:image | | | | |
| **Footer 加入 Yelp 連結**（含 SVG 圖示） | 30min | 前端 | 確認 Yelp URL | 網站 Footer 顯示 Yelp icon |
| **Footer 社群連結確認 Facebook URL 一致性** | 15min | 前端 | 無 | FB 連結指向正確頁面 |

**Day 4 小計**：~2.75 小時

**預估影響**：
- 社群分享：LINE/Facebook/iMessage 分享時顯示美食預覽圖
- 轉換率：社群分享帶來的新客 +10-15%

---

### Day 5（週五）— 無障礙 P0 修復

| 任務 | 預估時間 | 技能 | 依賴 | 驗證方式 |
|------|---------|------|------|---------|
| **色彩對比修復** | 1.5h | 前端 | 無 | WCAG Contrast Checker 驗證 |
| — 金色 `hsl(44,80%,40%)` → `hsl(44,80%,28%)` 或 `#8B6914` | | | | |
| — 菜單描述 `white/40` → `white/60` | | | | |
| — 英文品名 `white/25` 和 `white/30` → `white/55` | | | | |
| — Cookie 文字 `white/50` → `white/60` | | | | |
| **加入 Skip Navigation 連結** | 30min | 前端 | 無 | Tab 鍵首先聚焦到「跳至主要內容」 |
| **漢堡選單加入 `aria-label="開啟導航選單"`** | 15min | 前端 | 無 | VoiceOver 讀出功能描述 |
| **補齊 H1 標題**（/menu 和 /contact 頁面） | 30min | 前端 | 無 | 每頁都有且僅有 1 個 H1 |

**Day 5 小計**：~2.75 小時

**預估影響**：
- 無障礙：P0 問題從 4 個降至 0 個
- 法規合規：WCAG 2.1 AA 色彩對比達標

---

### Week 1 驗證清單

```
□ robots.txt 回傳 200（curl https://taiwanwayny.com/robots.txt）
□ sitemap.xml 列出所有頁面（curl https://taiwanwayny.com/sitemap.xml）
□ GA4 即時報告可見訪客數據
□ Search Console 已驗證、已提交 sitemap
□ Clarity 可見 session replay
□ Google Maps「Open in Maps」指向正確地址
□ 每頁 <title> 不同、包含 Middletown 關鍵字
□ 每頁 <link rel="canonical"> 指向正確 URL
□ CORS 不再回傳 *（curl -I 驗證）
□ OG tags 通過 Facebook Sharing Debugger
□ Footer 有 Yelp 連結
□ 金色文字對比度 >= 4.5:1
□ /menu 和 /contact 有 H1 標題
□ Skip Navigation 連結可用
□ GBP 資訊完整（類別、照片、Order Online 連結）
□ Yelp 分類已修正為 Taiwanese Restaurant
```

### Week 1 總計

| 指標 | 值 |
|------|---|
| **總工時** | ~14 小時 |
| **前端** | ~10 小時 |
| **後端** | ~3 小時 |
| **非技術** | ~2 小時（QW 中重複計算） |
| **外部費用** | $0 |
| **影響** | 修復所有 P0 問題、建立數據追蹤、SEO 基礎完善 |

---

## Week 2：轉換優化 Conversion Boost

**目標**：提升首頁 → 訂餐的轉換路徑、菜單頁加入價格、啟動評論策略。

### Day 8（週一）— 菜單價格 + CTA 按鈕

| 任務 | 預估時間 | 技能 | 依賴 | 驗證方式 |
|------|---------|------|------|---------|
| **主站菜單頁加入價格**（對照 order 子網域價格） | 3h | 前端 | 取得完整價格清單 | 每品項卡片下方顯示 $X.XX |
| — 招牌推薦：珍珠奶茶 $6.45、牛肉麵 $13.50、滷肉飯 $10.99 | | | | |
| — 所有飲料和甜點對照 order 站定價 | | | | |
| **首頁 Hero 區加入「立即點餐」CTA 按鈕** | 1.5h | 前端 | 無 | Hero 區有兩個 CTA：瀏覽菜單 + 立即點餐 |
| — 按鈕色彩使用磚紅 `#C23B22` 或主金色，連結至 `order.taiwanwayny.com/order` | | | | |
| — 手機版底部浮動 sticky bar：「🛒 立即點餐 — Order Now」 | | | | |

**Day 8 小計**：~4.5 小時

**預估影響**：
- 菜單頁跳出率：預估 -20%（有價格後顧客停留更久）
- 首頁 → 訂餐轉換：預估 +25-35%（浮動 CTA 業界效果）
- 營收影響：間接提升線上訂單量

---

### Day 9（週二）— 訂餐流程優化

| 任務 | 預估時間 | 技能 | 依賴 | 驗證方式 |
|------|---------|------|------|---------|
| **訂餐首頁移除選擇頁，預設直接進入菜單** | 2h | 前端 | 無 | `order.taiwanwayny.com` 直接顯示菜單 |
| — 團購入口移至導覽列或 Footer | | | | |
| **主站 Header「Order Online」按鈕放大 + 加入購物車圖示** | 1h | 前端 | 無 | 按鈕視覺更顯眼、有 🛒 圖示 |
| **菜單頁每品項加入「Order This →」連結** | 2h | 前端 | 無 | 點擊後跳至 order 子網域對應品項 |
| — 每張菜品卡片底部：`$6.45 [加入購物車 →]` | | | | |

**Day 9 小計**：~5 小時

**預估影響**：
- 訂餐完成率：預估 +20-30%（減少 1-2 次點擊）
- 菜單頁 → 訂餐：預估 +40-60%（直接從菜單卡片轉換）

---

### Day 10（週三）— Yelp/Google 評論策略

| 任務 | 預估時間 | 技能 | 依賴 | 驗證方式 |
|------|---------|------|------|---------|
| **製作 QR Code 導向 Yelp 評論頁**（列印桌卡） | 1h | 設計 + 非技術 | Yelp URL 確認 | QR Code 掃描導向正確頁面 |
| — 設計雙面桌卡：正面「Thank you! 💛」、背面 QR Code + 評論引導 | | | | |
| **製作 QR Code 導向 Google Reviews** | 30min | 非技術 | GBP 已驗證 | QR Code 導向 Google 評論 |
| **紙本收據加入評論引導文案** | 30min | 非技術 | Square POS 設定 | 收據底部印有引導文字 |
| — Square POS 收據自訂訊息：「Love Taiwan Way? Leave us a review! ⬇️」 | | | | |
| **首頁新增「顧客好評」區塊**（手動精選 3-5 則 Yelp 評論） | 2h | 前端 | 有 Yelp 評論可引用 | 首頁顯示評論卡片 |

**Day 10 小計**：~4 小時

**預估影響**：
- 目標：4 週內從 8 則 Yelp 評論 → 20+ 則
- 社會認證：首頁評論區塊預估提升新客轉換 +15-25%
- 營收影響：年增 $3,000-$8,000（評論帶來的新客）

**是否需要外部服務/費用**：
- QR Code 桌卡列印：~$30-50（20 張）
- 可使用免費 QR Code 生成工具（qr-code-generator.com）

---

### Day 11（週四）— 社群媒體整合 + 信任信號

| 任務 | 預估時間 | 技能 | 依賴 | 驗證方式 |
|------|---------|------|------|---------|
| **訂餐子站加入信任信號** | 2h | 前端 | 無 | 結帳頁顯示安全標章 |
| — 加入 SSL 鎖頭 + 付款方式圖示（如有 Square） | | | | |
| — 加入「所有訂單到店自取」明確說明 + 預估取餐時間（15-20 min） | | | | |
| **主站首頁嵌入 Instagram Feed**（最新 3-6 張貼文） | 2h | 前端 | IG API 或靜態嵌入 | 首頁可見 IG 照片牆 |
| — 選項 A：使用 Instagram Basic Display API | | | | |
| — 選項 B：靜態截圖 + 連結到 IG 頁面（更快、免維護） | | | | |
| **/contact 頁面加入 Header/Footer**（與其他頁面一致） | 1h | 前端 | 無 | /contact 有完整導航列 |

**Day 11 小計**：~5 小時

**預估影響**：
- 信任感：訂餐轉換率 +15-25%
- 社群整合：IG 嵌入增加視覺社群證明

---

### Day 12（週五）— 效能優化 + 菜單 SSR

| 任務 | 預估時間 | 技能 | 依賴 | 驗證方式 |
|------|---------|------|------|---------|
| **首頁 Google Maps 嵌入改為靜態圖片 + 連結** | 1.5h | 前端 | 無 | 首頁不再載入 Maps JS API（省 300-500KB） |
| — 使用 Google Static Maps API 生成靜態圖片 | | | | |
| — 點擊圖片開啟 Google Maps 連結 | | | | |
| **菜單頁 SSR/SSG**：確保所有分類在初始 HTML 中 | 3h | 前端 | 無 | `curl taiwanwayny.com/menu` 包含所有品項 |
| — 所有 9 個分類的品項在 SSR 時渲染（可視覺上隱藏非當前 tab） | | | | |
| **PNG 圖片轉 WebP** | 1h | 前端 | 無 | 所有圖片為 .webp 格式 |
| — hero-bg.png、story-restaurant.png、story-cooking.png 等 | | | | |
| — `next.config.js` 設定 `images.formats: ['image/avif', 'image/webp']` | | | | |

**Day 12 小計**：~5.5 小時

**預估影響**：
- 首頁載入速度：預估提升 30-40%（移除 Maps API JS）
- SEO：Google 可索引所有菜單品項（從 ~14 項 → 25+ 項）
- 圖片大小：減少 50-70%

---

### Week 2 驗證清單

```
□ 菜單頁每品項顯示價格（$X.XX）
□ 首頁 Hero 有「立即點餐」按鈕
□ 手機版底部有浮動 sticky 訂餐按鈕
□ order 子網域直接進入菜單（無中間選擇頁）
□ 菜單品項卡片有「加入購物車 →」連結
□ 首頁有「顧客好評」區塊（3-5 則評論）
□ 桌上 QR Code 導向 Yelp/Google 評論
□ 首頁有 Instagram Feed 或照片牆
□ /contact 頁面有完整 Header/Footer
□ 首頁不再載入 Google Maps JavaScript API
□ curl /menu 回傳所有分類品項的 HTML
□ 所有 PNG 已轉為 WebP
□ GA4 可見一週數據基準
```

### Week 2 總計

| 指標 | 值 |
|------|---|
| **總工時** | ~24 小時 |
| **前端** | ~21 小時 |
| **設計** | ~1.5 小時 |
| **非技術** | ~1.5 小時 |
| **外部費用** | ~$30-50（QR Code 桌卡列印） |
| **預估轉換提升** | 首頁→訂餐 +25-35%、菜單跳出率 -20% |

---

## Week 3：功能擴充 Feature Expansion

**目標**：啟用 Square Loyalty、建立 Catering 頁面、完善訂餐系統付款流程、同步菜單。

### Day 15（週一）— Square Loyalty 設定

| 任務 | 預估時間 | 技能 | 依賴 | 驗證方式 |
|------|---------|------|------|---------|
| **Square Dashboard 啟用 Loyalty 計畫** | 1h | 非技術 | Square POS 帳號 | Loyalty 計畫上線 |
| — 規則：每消費 $1 = 1 點 | | | | |
| — 獎勵：50 點 = 免費珍珠奶茶（~$6 成本） | | | | |
| — 獎勵：100 點 = 免費牛肉麵（~$10 成本） | | | | |
| — 生日月雙倍積點 | | | | |
| **設計 Loyalty 宣傳物料** | 1.5h | 設計 | 規則確認 | 店內海報 + 桌卡設計稿 |
| — 店內海報 + 收銀台桌卡：「每消費 $1 集 1 點，集滿 50 點免費珍奶！」 | | | | |
| — 收據自訂訊息更新：含 Loyalty 說明 | | | | |
| **POS 端員工訓練文件** | 30min | 非技術 | Loyalty 啟用 | 員工理解操作流程 |

**Day 15 小計**：~3 小時

**預估影響**：
- 回客率：預估 +20%（業界數據）
- 營收影響：年增 $10,000-$20,000
- 成本：$45/月（Square Loyalty）

**是否需要外部服務/費用**：
- Square Loyalty：$45/月（$540/年）
- 宣傳物料列印：~$50-80

---

### Day 16（週二）— Catering 企業團餐頁面

| 任務 | 預估時間 | 技能 | 依賴 | 驗證方式 |
|------|---------|------|------|---------|
| **建立 `/catering` 頁面** | 4h | 前端 | 確認 Catering 菜單內容 | 頁面上線、表單可提交 |
| — 內容區塊 1：Catering 說明（10 人份起、提前 48h 預訂） | | | | |
| — 內容區塊 2：套餐菜單（人均 $12 / $15 / $18 三檔） | | | | |
| — 內容區塊 3：詢價表單（名稱、email、人數、日期、備註） | | | | |
| — 表單提交：使用 Google Form 嵌入或自建 API → 寄信通知 | | | | |
| **主站 Header 加入 Catering 導覽連結** | 30min | 前端 | /catering 完成 | 導覽列有「Catering」項目 |
| **Catering 頁面 SEO 設定** | 30min | 前端 | /catering 完成 | 獨立 title/description/OG |
| — title: `Catering & Group Orders \| TaiwanWay Middletown` | | | | |
| — 目標關鍵字: `catering middletown ny`, `taiwanese catering orange county` | | | | |

**Day 16 小計**：~5 小時

**預估影響**：
- 開啟全新營收管道：每月預估 2-4 筆團餐訂單
- 營收影響：年增 $7,200-$14,400
- 目標客群：SUNY Orange、Orange Regional Medical Center、在地企業

**是否需要外部服務/費用**：
- Google Forms：免費
- 或 Formspree/Tally 免費方案

---

### Day 17（週三）— 訂餐系統付款完善

| 任務 | 預估時間 | 技能 | 依賴 | 驗證方式 |
|------|---------|------|------|---------|
| **調查訂餐系統目前的付款狀態** | 1h | 後端 | 取得 order 子網域 codebase 存取 | 確認是否已有 Square SDK 整合 |
| — 確認購物車 → 結帳 → 付款的完整流程是否存在 | | | | |
| — 確認是否為「到店付款」模式或需要線上付款 | | | | |
| **整合 Square Web Payments SDK**（如尚未完成） | 6h | 後端 | Square 帳號、API Key | 可完成線上信用卡付款 |
| — 實作 checkout 頁面：訂單摘要 + 付款表單 + 確認頁 | | | | |
| — 支援：信用卡 + Apple Pay + Google Pay | | | | |
| — 訂單確認後寄送 email 通知 | | | | |
| **或**：確認「到店付款」為設計意圖，加入明確說明 | 1h | 前端 | 確認業務需求 | 結帳頁顯示「到店取餐時付款」 |

**Day 17 小計**：~7-8 小時（視付款現況而定）

**預估影響**：
- 訂單完成率：預估 +30-40%（結帳流程透明化）
- 營收影響：自有訂餐系統每筆省 30% 佣金（vs Uber Eats）

**是否需要外部服務/費用**：
- Square Web Payments SDK：交易費 2.9% + $0.30
- 無月費

---

### Day 18（週四）— 菜單同步

| 任務 | 預估時間 | 技能 | 依賴 | 驗證方式 |
|------|---------|------|------|---------|
| **訂餐系統補齊缺失品項**（~10 品項） | 3h | 後端 | 完整菜單清單 + 照片 | order 站品項數 = 主站品項數 |
| — 芋頭奶酪、茶點糕、熱飲版珍珠奶茶 | | | | |
| — 台灣烏龍茶系列、京都抹茶系列、現沖高山茶系列 | | | | |
| **補齊缺圖品項的照片**（emoji → 實拍照） | 2h | 設計 | 有實拍照片 | 所有品項有實際照片 |
| — 鳳梨酥、珍珠抹茶拿鐵等目前用 emoji 的品項 | | | | |
| **飲品加入客製化選項基礎** | 3h | 後端 | 菜單更新完成 | 飲品可選冰量/甜度 |
| — 冰量：正常冰 / 少冰 / 去冰 / 溫 / 熱 | | | | |
| — 甜度：全糖 / 七分 / 半糖 / 三分 / 無糖 | | | | |

**Day 18 小計**：~8 小時

**預估影響**：
- 品項完整度：從 60% → 100%
- 飲品訂單量：預估 +15-20%（客製化是手搖飲核心功能）

---

### Day 19（週五）— 無障礙 P1 + 中文 ARIA

| 任務 | 預估時間 | 技能 | 依賴 | 驗證方式 |
|------|---------|------|------|---------|
| **菜單分類加入 ARIA Tab 語意** | 2h | 前端 | 無 | `role="tablist"` / `role="tab"` / `aria-selected` |
| **Cookie Banner 加入 `role="dialog"` + 焦點管理** | 1h | 前端 | 無 | Banner 出現時自動 focus |
| **觸控目標尺寸調整** | 1.5h | 前端 | 無 | 所有互動元素 >= 44x44px |
| — 漢堡按鈕 `h-9` → `h-11`（44px） | | | | |
| — 分頁圓點 `w-2 h-2` → `w-6 h-6`（24px） | | | | |
| — 菜單分類按鈕 `py-2` → `py-3` | | | | |
| **地圖 iframe 加入 `title` 屬性** | 15min | 前端 | 無 | iframe 有描述性 title |
| **`prefers-reduced-motion` 支援** | 30min | 前端 | 無 | 動畫在 reduce motion 設定下停止 |

**Day 19 小計**：~5.25 小時

**預估影響**：
- 無障礙合規：P0=0、P1 大幅降低
- ADA 合規風險：顯著降低

---

### Week 3 驗證清單

```
□ Square Loyalty 已上線，POS 結帳可累點
□ /catering 頁面上線，表單可提交
□ 訂餐系統付款流程完整（或「到店付款」說明明確）
□ order 子網域品項數 >= 25（與主站同步）
□ 所有品項有實拍照片（無 emoji 替代）
□ 飲品可選冰量/甜度
□ 菜單分類有 ARIA tab 語意
□ 觸控目標 >= 44x44px
□ Cookie Banner 可鍵盤操作
□ Lighthouse Accessibility 分數 >= 85
```

### Week 3 總計

| 指標 | 值 |
|------|---|
| **總工時** | ~28-29 小時 |
| **前端** | ~10 小時 |
| **後端** | ~12-13 小時 |
| **設計** | ~3.5 小時 |
| **非技術** | ~1.5 小時 |
| **外部費用** | ~$45/月 Square Loyalty + ~$50-80 物料列印 |
| **預估營收影響** | 年增 $17,200-$34,400（Loyalty + Catering） |

---

## Week 4：策略啟動 Strategic Launch

**目標**：團購功能內容填充、Email 行銷基礎、效能最終優化、分析數據回顧。

### Day 22（週一）— 團購頁面改造

| 任務 | 預估時間 | 技能 | 依賴 | 驗證方式 |
|------|---------|------|------|---------|
| **團購頁面內容填充** | 4h | 前端 | 確認團購策略 | /group-buy 不再空白 |
| — 區塊 1：「如何運作」說明（選品 → 揪團 → 達標 → 取貨） | | | | |
| — 區塊 2：目前進行中的團購（或「即將推出」預告） | | | | |
| — 區塊 3：過去成功的團購案例（建立信任） | | | | |
| — 區塊 4：「開團通知」email 訂閱表單 | | | | |
| — 區塊 5：FAQ（最低人數？提前多久？提供餐具嗎？） | | | | |
| **設計第一檔團購活動內容** | 2h | 非技術 + 前端 | 確認品項和價格 | 有具體團購活動可展示 |
| — 建議：「端午肉粽禮盒團購」或「珍珠奶茶 10 杯團」 | | | | |
| — 設定截止日期、最低成團人數、團購價格 | | | | |

**Day 22 小計**：~6 小時

**預估影響**：
- 開啟團購營收管道
- 單次團購預估：$500-$2,000
- 年度節慶團購（年菜、粽子、月餅）：預估 $4,000-$15,000

---

### Day 23（週二）— Email 行銷設定

| 任務 | 預估時間 | 技能 | 依賴 | 驗證方式 |
|------|---------|------|------|---------|
| **註冊 Mailchimp Free Plan**（或 Square Email Marketing） | 30min | 非技術 | 無 | 帳號建立完成 |
| **設計歡迎信模板** | 1.5h | 設計 | 帳號就緒 | 歡迎信可預覽 |
| — 品牌故事 + 首次訂餐 10% 折扣碼 | | | | |
| — 中英雙語 | | | | |
| **首頁加入 Email 訂閱彈窗/橫幅** | 2h | 前端 | Mailchimp 帳號 | 首次訪問 10 秒後彈出訂閱邀請 |
| — 文案：「訂閱獲得首次訂單 10% off！」 | | | | |
| — 行動版：底部滑入式橫幅（不阻擋內容） | | | | |
| **設計每週特餐 Email 模板** | 1h | 設計 | 帳號就緒 | 模板可重複使用 |
| — 格式：1 張美食照 + 品名 + 價格 + 「立即訂餐」CTA | | | | |

**Day 23 小計**：~5 小時

**預估影響**：
- Email 名單建立：預估 4 週後收集 50-100 封 email
- 長期客戶終身價值：+30%（業界 email 行銷數據）
- 營收影響：年增 $3,000-$8,000

**是否需要外部服務/費用**：
- Mailchimp Free：$0（500 聯絡人以下免費）
- 或 Square Email Marketing：$15/月（$180/年）

---

### Day 24（週三）— 效能最終優化 + CSP 強化

| 任務 | 預估時間 | 技能 | 依賴 | 驗證方式 |
|------|---------|------|------|---------|
| **CSP 升級：unsafe-inline → nonce-based** | 3h | 後端 | 無 | CSP header 使用 nonce |
| — `middleware.ts` 產生隨機 nonce | | | | |
| — 所有 inline script 加入 nonce 屬性 | | | | |
| — 移除 `unsafe-eval`（確認第三方依賴相容性） | | | | |
| **建立自訂 404 頁面** | 1h | 前端 | 無 | 存取不存在頁面顯示品牌化 404 |
| **建立 `.well-known/security.txt`** | 15min | 後端 | 無 | URL 回傳有效 security.txt |
| **Lighthouse 效能檢測 + 修復** | 2h | 前端 | Week 1-3 改動完成 | Performance score >= 90 |
| — 修復任何殘餘的 LCP / CLS / FID 問題 | | | | |

**Day 24 小計**：~6.25 小時

**預估影響**：
- 安全評級：A- → A
- Lighthouse Performance：目標 >= 90
- SEO Score：目標 >= 90

---

### Day 25（週四）— Analytics 數據回顧 + 迭代計畫

| 任務 | 預估時間 | 技能 | 依賴 | 驗證方式 |
|------|---------|------|------|---------|
| **GA4 兩週數據回顧** | 2h | 分析 | 2+ 週 GA4 數據 | 數據報告文件 |
| — 每日/每週訪客數基準 | | | | |
| — 流量來源分析（搜尋 vs 直接 vs 社群 vs referral） | | | | |
| — 裝置分布（手機 vs 桌面） | | | | |
| — 頁面瀏覽量排名 | | | | |
| **Clarity 熱力圖 + Session 回放分析** | 1.5h | 分析 | Clarity 數據 | 找出使用者行為模式 |
| — 首頁點擊熱力圖（CTA 有沒有人點？） | | | | |
| — 菜單頁捲動深度（有人看到最後一個分類嗎？） | | | | |
| — 訂餐流程放棄點（在哪一步離開？） | | | | |
| **Search Console 索引狀態確認** | 30min | 分析 | GSC 已提交 sitemap | 索引頁數 >= 4 |
| **撰寫「Month 2 迭代計畫」** | 1.5h | 分析 | 上述分析完成 | 書面計畫文件 |
| — 根據數據調整優先級 | | | | |
| — 識別新的瓶頸和機會 | | | | |

**Day 25 小計**：~5.5 小時

**預估影響**：
- 建立數據驅動決策基礎
- 為 Month 2 提供明確方向

---

### Day 26（週五）— 最終檢查 + 策略文件

| 任務 | 預估時間 | 技能 | 依賴 | 驗證方式 |
|------|---------|------|------|---------|
| **全站最終 QA 測試** | 2h | 前端 | 所有開發完成 | 所有頁面功能正常 |
| — 桌面 + 手機版測試（Chrome、Safari、Firefox） | | | | |
| — 鍵盤導航測試 | | | | |
| — 訂餐流程端對端測試 | | | | |
| **NAP 一致性檢查**（所有平台品牌名/地址統一） | 1h | 非技術 | 無 | 所有平台資訊一致 |
| — 聯繫 Facebook 更名（Taiwan Way Kitchen → TaiwanWay） | | | | |
| — 確認 Yelp、Google、Instagram、Postmates、Uber Eats 資訊一致 | | | | |
| **制定「持續維護工作日曆」** | 1h | 非技術 | 無 | 週/月維護清單文件 |
| — 每週：GBP Post、IG 貼文 3-5 篇、回覆新評論 | | | | |
| — 每月：Email 行銷 4 封、Loyalty 數據檢視 | | | | |
| — 每季：節慶團購活動、Catering 推廣、SEO 排名檢視 | | | | |
| **建立 TripAdvisor 頁面** | 1h | 非技術 | 無 | TA 頁面上線 |

**Day 26 小計**：~5 小時

---

### Week 4 驗證清單

```
□ /group-buy 頁面有完整內容（非空白）
□ 至少 1 檔團購活動上線（或「即將推出」預告）
□ Email 訂閱彈窗/橫幅運作正常
□ 歡迎信自動發送正確
□ CSP 使用 nonce（無 unsafe-inline）
□ 自訂 404 頁面上線
□ Lighthouse Performance >= 90
□ Lighthouse Accessibility >= 85
□ GA4 數據報告完成
□ Clarity 熱力圖分析完成
□ Search Console 索引 >= 4 頁
□ TripAdvisor 頁面上線
□ 所有平台 NAP 一致
□ 持續維護日曆制定完成
```

### Week 4 總計

| 指標 | 值 |
|------|---|
| **總工時** | ~27.75 小時 |
| **前端** | ~12 小時 |
| **後端** | ~3.25 小時 |
| **設計** | ~2.5 小時 |
| **非技術** | ~3.5 小時 |
| **分析** | ~5.5 小時 |
| **外部費用** | ~$0-15/月（Mailchimp 免費或 Square Email $15/月） |
| **預估營收影響** | 年增 $7,000-$23,000（團購 + Email 行銷） |

---

## 成本預算表

### 一次性開發成本

| 項目 | 工時 | 說明 |
|------|------|------|
| Week 1 基礎修復 | 14h | SEO、Bug 修復、安全性、OG tags、無障礙 P0 |
| Week 2 轉換優化 | 24h | 菜單價格、CTA、評論策略、社群整合、效能 |
| Week 3 功能擴充 | 28h | Loyalty、Catering、付款、菜單同步、無障礙 P1 |
| Week 4 策略啟動 | 28h | 團購、Email、CSP、分析回顧、最終 QA |
| **總計** | **94h** | **約 12 個工作天（每天 ~8h）** |

> 如以時薪 $50-75 外包計算：$4,700 - $7,050

### 年度持續成本

| 項目 | 月費 | 年費 | 說明 |
|------|------|------|------|
| Square Loyalty | $45 | $540 | 數位集點系統 |
| Square Email Marketing 或 Mailchimp | $0-15 | $0-180 | Email 行銷（免費方案可能足夠） |
| Google Analytics 4 | $0 | $0 | 免費 |
| Google Search Console | $0 | $0 | 免費 |
| Microsoft Clarity | $0 | $0 | 免費 |
| QR Code 桌卡 / 宣傳物料 | — | ~$80-130 | 一次性列印 |
| **年度總計** | **$45-60** | **$620-850** | |

### 投入 vs 回報

```
一次性成本（開發 + 物料）：
  自行開發   = $80-130（物料費）
  外包開發   = $4,700-7,050 + $80-130（物料費）

年度持續成本          = $620-850

保守預估年增營收      = $38,200（依 Round 2 小餐廳功能 ROI 報告）
樂觀預估年增營收      = $92,400

自行開發 ROI（第一年）：
  保守：($38,200 - $850) / $850 = 43.9x
  樂觀：($92,400 - $850) / $850 = 107.7x

外包開發 ROI（第一年）：
  保守：($38,200 - $7,900) / $7,900 = 3.8x
  樂觀：($92,400 - $7,900) / $7,900 = 10.7x
```

### 年增營收拆解

| 來源 | 保守 | 樂觀 | 啟動週 |
|------|------|------|--------|
| Google Business Profile 優化 | $5,000 | $15,000 | Week 1 |
| 菜單價格透明化 + CTA 轉換提升 | $3,000 | $8,000 | Week 2 |
| Yelp/Google 評論策略 | $3,000 | $8,000 | Week 2 |
| Square Loyalty 數位集點 | $10,000 | $20,000 | Week 3 |
| Catering 企業團餐 | $7,200 | $14,400 | Week 3 |
| 訂餐系統付款完善 | $5,000 | $12,000 | Week 3 |
| 團購功能 | $2,000 | $8,000 | Week 4 |
| Email 行銷 | $3,000 | $8,000 | Week 4 |
| **合計** | **$38,200** | **$93,400** | |

---

## KPI 追蹤表

### Week 1 結束時應達到的指標

| KPI | 基準值 | Week 1 目標 | 衡量工具 |
|-----|--------|------------|---------|
| Google 索引頁數 | ~1 頁 | 提交 sitemap（2-4 週後生效） | Search Console |
| GA4 安裝 | 無 | 已安裝、可見即時數據 | GA4 Dashboard |
| Clarity 安裝 | 無 | 已安裝、可見 session | Clarity Dashboard |
| P0 Bug 數量 | 4 個 | 0 個 | 手動檢查 |
| 安全評級 | B+ | A-（CORS + HSTS 修復） | curl 驗證 |
| WCAG 色彩對比 P0 | 4 個 | 0 個 | Contrast Checker |
| OG Tags | 0 個 | 全站 4 頁 | Facebook Sharing Debugger |

### Week 2 結束時應達到的指標

| KPI | Week 1 結束值 | Week 2 目標 | 衡量工具 |
|-----|-------------|------------|---------|
| 菜單頁有價格 | 否 | 是（全品項） | 手動檢查 |
| 首頁 CTA 數量 | 2（瀏覽菜單 + 故事） | 3（+立即點餐） | 手動檢查 |
| 浮動訂餐按鈕 | 無 | 手機版底部 sticky | 手機瀏覽確認 |
| Yelp 評論數 | 8 則 | 12-15 則 | Yelp 頁面 |
| 首頁社群證明 | 無 | 有評論區塊 + IG 嵌入 | 手動檢查 |
| Lighthouse Performance | 未知 | >= 80 | Chrome DevTools |
| 菜單 SSR 品項數 | ~14 項 | 25+ 項 | curl + grep |
| 每日網站訪客 | 建立基準 | 記錄基準值 | GA4 |

### Week 3 結束時應達到的指標

| KPI | Week 2 結束值 | Week 3 目標 | 衡量工具 |
|-----|-------------|------------|---------|
| Square Loyalty 會員 | 0 | 20-30 人 | Square Dashboard |
| Catering 頁面 | 不存在 | 上線 + 可提交表單 | 手動測試 |
| Catering 詢價數 | 0 | 1-3 筆 | Email/表單通知 |
| 訂餐系統品項數 | ~15 | 25+ | order 站確認 |
| 飲品客製化 | 無 | 可選冰量/甜度 | 訂餐流程測試 |
| 付款流程 | 不透明 | 完整或明確說明 | 端對端測試 |
| Accessibility P1 | 9 個 | <= 3 個 | axe-core 掃描 |

### Week 4 結束時應達到的指標

| KPI | Week 3 結束值 | Week 4 目標 | 衡量工具 |
|-----|-------------|------------|---------|
| 團購頁面 | 空白 | 完整內容 + 1 檔活動 | 手動確認 |
| Email 訂閱者 | 0 | 20-50 人 | Mailchimp/Square |
| Lighthouse Performance | >= 80 | >= 90 | Chrome DevTools |
| Lighthouse Accessibility | 未知 | >= 85 | Chrome DevTools |
| Lighthouse SEO | 未知 | >= 90 | Chrome DevTools |
| Google 索引頁數 | 1 | 4+（含 sitemap 提交後生效） | Search Console |
| 安全評級 | A- | A | curl 驗證 |
| Yelp 評論數 | 12-15 | 20+ | Yelp 頁面 |
| 所有平台 NAP 一致 | 否 | 是 | 逐一確認 |
| TripAdvisor 頁面 | 不存在 | 上線 | TA 搜尋確認 |

### 月度追蹤（Week 4 之後持續）

| KPI | 衡量頻率 | 工具 |
|-----|---------|------|
| 月網站訪客數 | 每週 | GA4 |
| 線上訂單數/週 | 每週 | Square Dashboard |
| 平均訂單金額（AOV） | 每週 | Square Dashboard |
| Loyalty 活躍會員數 | 每月 | Square Loyalty |
| Yelp 評論數 | 每月 | Yelp |
| Google 搜尋排名（"taiwanese food middletown ny"） | 每月 | Search Console |
| Email 訂閱者增長 | 每月 | Mailchimp/Square |
| Catering 訂單數/月 | 每月 | 表單提交 |
| Clarity 首頁跳出率 | 每月 | Clarity |
| 菜單頁 → 訂餐轉換率 | 每月 | GA4 事件追蹤 |

---

## 風險與應對方案

| 風險 | 可能性 | 影響 | 應對方案 |
|------|--------|------|---------|
| 訂餐系統 codebase 無法存取 | 中 | Week 3 付款/菜單同步受阻 | 方案 B：僅優化主站，訂餐系統標註「到店付款」 |
| Google 索引速度慢 | 高 | SEO 效果延遲 | 手動提交 URL 到 Search Console，確保 sitemap 正確 |
| Square Loyalty 與現有 POS 整合問題 | 低 | 集點系統延遲上線 | 先用紙本集點卡過渡 |
| Yelp 評論增長慢 | 中 | 社會認證不足 | 加強 Google Reviews 收集（更容易）作為替代 |
| 團購活動無人參與 | 中 | Week 4 團購功能閒置 | 先用 Google Form + Square Payment Link 做 Phase 0 |
| 前端開發人力不足 | 中 | 時程延遲 | 依優先級排序，Week 3-4 可延至 Month 2 |
| 菜品照片不足 | 低 | 缺圖品項無法上架 | 使用 iPhone 拍攝 + 簡單修圖即可 |

---

## 依賴關係圖

```
Week 1                    Week 2                    Week 3                    Week 4
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Day 1: GA4 + GSC ─────────────────────────────────────────────── Day 25: 數據回顧
       │                                                              ▲
       │                                                              │
Day 1: robots.txt ──► Day 1: sitemap.ts ─────────────────────── GSC 索引追蹤
                                                                      │
Day 2: Title/Meta ──► Day 4: OG Tags                                  │
       │                                                              │
Day 2: Maps 修復      Day 8: 菜單價格 ──► Day 9: 「Order This」連結    │
                      Day 8: Hero CTA ──► Day 9: Header CTA 強化       │
                                                                      │
Day 3: CORS/安全 ─────────────────────── Day 24: CSP nonce            │
                                                                      │
                      Day 10: QR Code ──────────────────────── Yelp 評論追蹤
                      Day 10: 評論區塊                                 │
                                                                      │
                      Day 12: 菜單 SSR ──► Day 18: 菜單同步 ─── 品項完整度追蹤
                      Day 12: 圖片 WebP                               │
                                                                      │
                                          Day 15: Loyalty ──── Loyalty 會員追蹤
                                          Day 16: Catering ─── Catering 訂單追蹤
                                          Day 17: 付款完善 ─── 訂單完成率追蹤
                                                                      │
                                                              Day 22: 團購
                                                              Day 23: Email ── Email 清單追蹤
                                                              Day 26: QA + 策略
```

---

## 持續維護工作日曆（Week 4 之後）

### 每週維護（~2 小時/週）

| 日期 | 任務 | 負責 | 時間 |
|------|------|------|------|
| 週一 | 發布 GBP Post（本週特餐） | 店主 | 15 min |
| 週一 | 發布 IG 貼文（本週特餐照片） | 店主 | 15 min |
| 週二 | 回覆新的 Google/Yelp 評論 | 店主 | 10 min |
| 週二 | 發送「每週特餐」Email | 自動/店主 | 15 min |
| 週五 | IG 貼文（週末限定 / 客人打卡 repost） | 店主 | 15 min |
| 週六 | 檢視 Square Loyalty 數據 | 店主 | 10 min |
| 週六 | GA4 快速檢視（本週訪客、流量來源） | 開發 | 15 min |

### 每月維護

| 任務 | 負責 | 時間 |
|------|------|------|
| GA4 + Clarity 月度報告 | 開發/分析 | 1h |
| SEO 排名檢視（Search Console） | 開發 | 30 min |
| Yelp/Google 評論數量追蹤 | 店主 | 15 min |
| GBP 上傳新照片（2-3 張） | 店主 | 15 min |
| Email 清單清理（退訂、無效信箱） | 自動 | — |
| Loyalty 兌換率分析 | 店主 | 15 min |

### 每季維護

| 任務 | 負責 | 時間 |
|------|------|------|
| 節慶團購活動策劃 + 上架 | 店主 + 開發 | 4h |
| 菜單更新（新品、季節品項） | 店主 + 開發 | 2h |
| 網站效能健康檢查（Lighthouse） | 開發 | 1h |
| 安全性掃描 | 開發 | 1h |
| Catering 主動推廣（email 企業客戶） | 店主 | 2h |

---

## 四週總覽

```
           Week 1              Week 2              Week 3              Week 4
         基礎修復            轉換優化            功能擴充            策略啟動
     ┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐
     │ • robots.txt│    │ • 菜單價格   │    │ • Sq Loyalty│    │ • 團購內容   │
     │ • sitemap   │    │ • Hero CTA  │    │ • Catering  │    │ • Email 行銷 │
     │ • GA4/GSC   │    │ • 浮動按鈕   │    │ • 付款完善   │    │ • CSP 強化   │
     │ • Maps 修復 │    │ • Yelp 策略  │    │ • 菜單同步   │    │ • 效能優化   │
     │ • SEO meta  │    │ • IG 嵌入    │    │ • 客製化     │    │ • 數據回顧   │
     │ • CORS 修復 │    │ • 菜單 SSR   │    │ • 無障礙 P1  │    │ • QA 測試    │
     │ • OG tags   │    │ • 圖片 WebP  │    │ • 缺圖補齊   │    │ • 維護日曆   │
     │ • A11y P0   │    │ • /contact   │    │              │    │ • TripAdvisor│
     └─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘
       ~14 小時            ~24 小時            ~28 小時            ~28 小時
       費用 $0             費用 ~$50           費用 ~$90-125/月    費用 ~$0-15/月

                              總工時：~94 小時
                         第一年總費用：$620-850
                      保守年增營收：$38,200（ROI 43x）
```

---

> **報告產出**：Claude Opus 4.6
> **資料依據**：三輪分析共 11 份報告（site-audit、security-audit、ui-ux-analysis、group-buying-research、round2-seo-performance、round2-bug-report、round2-ordering-flow、round2-small-store-features、round3-accessibility、round3-competitor-benchmark、round3-conversion-optimization）
> **下一步**：從 Week 1 Day 1 的 Quick Wins 開始執行
