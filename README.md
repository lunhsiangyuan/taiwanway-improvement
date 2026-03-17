# Taiwan Way (taiwanwayny.com) 改善計畫

> 自動化分析 — 每 30 分鐘循環執行
> 首次分析：2026-03-18

## 網站概況

| 項目 | 現況 |
|------|------|
| **網址** | https://taiwanwayny.com |
| **技術棧** | Next.js App Router + Tailwind CSS + Vercel |
| **頁面數** | 3（首頁、菜單、關於） |
| **地址** | 26 South St, Middletown, NY 10940 |
| **營業時間** | 週一二五六 11AM-7PM |

---

## 第一輪分析摘要（2026-03-18 01:00）

### 🔒 安全性評級：B+

| 嚴重度 | 數量 | 關鍵項目 |
|--------|------|----------|
| Critical | 0 | — |
| High | 1 | CORS `Access-Control-Allow-Origin: *` 應改白名單 |
| Medium | 4 | CSP unsafe-inline、HSTS 缺 preload、order 子網域缺標頭 |
| Low | 5 | 無 SPF/DMARC、Cookie 屬性可加強 |

**做得好**：Vercel WAF 已啟用、TLS 1.2/1.3 only、敏感檔案皆阻擋。

### 🎨 UI/UX 關鍵發現

- **Google Maps 連結損壞** — 「Open in Maps」指向 `maps/undefined`（需立即修復）
- **菜單無價格** — 顧客無法預估消費
- **金棕色對比度不足** — `#B88C14` WCAG AA 不達標，建議加深至 `#8B6914`
- **H1 過大**（128px）、內文過小（14px）— 字型層級需重建
- **缺少 OG 標籤** — 社群分享無預覽圖
- **www vs non-www 重複** — SEO 分散

### 🛒 團購功能研究

- **北美華人團購是藍海**：目前多靠微信群手動接龍，無成熟平台
- **Square 已有內建預購功能**（$29-79/月）可直接啟用
- **節慶團購潛力大**：年菜/粽子單次可達 $4,000-15,000

**推薦四階段路線圖**：
1. Phase 0：Google Form + Square Payment Link（$0，1 天）
2. Phase 1：Square Online 預購（$29-79/月，2-3 天）
3. Phase 2：自建團購模組（$2,000-5,000，2-4 週）
4. Phase 3：完整團購生態（持續迭代）

---

## 第二輪分析摘要（2026-03-18 01:30）

### 🔍 SEO / 效能

- **robots.txt 和 sitemap.xml 都不存在（404）** — Google 索引極度受限
- **所有頁面共用相同 title / description** — 搜尋引擎無法區分頁面
- **完全沒有 OG / Twitter Card / canonical URL**
- **Google Maps 嵌入載入 10+ 腳本（300-500KB）** — 只為顯示靜態地圖
- 已出現在 Yelp（5/5 星）、Uber Eats（4.2）、Postmates（4.1）

### 🐛 Bug 驗證

- **Maps bug 確認**：Place ID 為空（`0x0:0x0`），需改用正確地址 embed
- **www → non-www 用 307 非 301** — 影響 SEO 權重合併
- **/contact 頁面存在但缺少 Header/Footer**（第一輪誤判為不存在）
- **菜單 client-side rendering** — 非預設分類無法被搜尋引擎索引
- **缺少 Yelp 連結**（對美國本地餐廳很重要）

### 🛒 order.taiwanwayny.com 點餐系統

- **自建 Next.js 系統**（非第三方平台），有團購功能框架
- **線上付款機制不可見** — 阻斷性問題，有購物車但看不到結帳流程
- **品項只有主站的 60%**（~15 vs ~25+），菜單不同步
- **比 Uber Eats 便宜 28-30%** — 潛力大但付款沒搞定
- **團購頁面完全空白** — 框架在但無內容
- **缺少飲品客製化**（冰量/甜度）
- **主站與訂餐系統完全斷開**（無互相連結）

### 💰 小餐廳功能 ROI 分析

| 行動 | 年成本 | 預估年增營收 | ROI |
|------|--------|-------------|-----|
| Google Business Profile 優化 | $0 | $5k-15k | ∞ |
| Square Loyalty 數位集點 | $540 | $10k-20k | 25x |
| Catering 企業團餐頁面 | $0-300 | $7.2k-14.4k | 35x |
| **合計** | **$2,720/年** | **$38,200/年** | **13x** |

---

## 報告目錄

### 第一輪（廣度掃描）
| 檔案 | 說明 |
|------|------|
| [reports/site-audit.md](reports/site-audit.md) | 網站結構審計 |
| [reports/security-audit.md](reports/security-audit.md) | 安全性稽核（B+，0 Critical / 1 High） |
| [reports/ui-ux-analysis.md](reports/ui-ux-analysis.md) | UI/UX 設計分析 + 改善建議 |
| [reports/group-buying-research.md](reports/group-buying-research.md) | 團購網功能研究 + 北美可行方案 |

### 第二輪（深度調查）
| 檔案 | 說明 |
|------|------|
| [reports/round2-seo-performance.md](reports/round2-seo-performance.md) | SEO + 效能 + Local SEO 審計 |
| [reports/round2-bug-report.md](reports/round2-bug-report.md) | 已知 Bug 驗證 + 修復建議 |
| [reports/round2-ordering-flow.md](reports/round2-ordering-flow.md) | order 子網域點餐流程深測 |
| [reports/round2-small-store-features.md](reports/round2-small-store-features.md) | 小餐廳必備功能 + ROI 分析 |

---

## 優先修復清單（綜合兩輪分析）

### 🔴 P0 — 立即（今天，1-2 小時）
1. 修復 Google Maps 連結（Place ID `0x0:0x0` → 正確地址 embed）
2. 建立 `robots.txt` + `sitemap.xml`
3. 每頁獨立 `<title>` + `<meta description>`
4. 新增 `<link rel="canonical">`
5. 修復 CORS（`*` → 白名單）
6. www 重定向改 301 Permanent（Vercel `permanent: true`）

### 🟡 P1 — 短期（本週）
7. 新增 OG / Twitter Card 標籤（含食物照片）
8. 菜單頁加入價格
9. 主站加入「線上點餐」CTA 連結到 order 子網域
10. order 子網域完善付款流程（Square 整合）
11. 加強 order 子網域安全標頭
12. Footer 加入 Yelp 連結
13. /contact 頁面加入 Header/Footer

### 🟢 P2 — 中期（本月）
14. Google Maps 嵌入改為靜態圖片 + 連結（省 300-500KB）
15. 菜單 SSR/SSG（讓搜尋引擎索引所有分類）
16. 訂餐系統菜單與主站同步
17. 飲品客製化（冰量/甜度）
18. Square Loyalty 數位集點啟用
19. Google Business Profile 優化
20. 新增 Catering / 企業團餐頁面

### 🔵 P3 — 策略（季度）
21. 團購功能上線（填充內容 + Square 付款）
22. Email 行銷系統（每週特餐公告）
23. 多語言完整支援（英文優先）
24. 自建團購模組（Next.js + Supabase + Square API）
