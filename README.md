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

## 報告目錄

| 檔案 | 說明 |
|------|------|
| [reports/site-audit.md](reports/site-audit.md) | 網站結構審計 |
| [reports/security-audit.md](reports/security-audit.md) | 安全性稽核（0 Critical / 1 High） |
| [reports/ui-ux-analysis.md](reports/ui-ux-analysis.md) | UI/UX 設計分析 + 改善建議 |
| [reports/group-buying-research.md](reports/group-buying-research.md) | 團購網功能研究 + 北美可行方案 |

## 優先修復清單

### 🔴 立即（今天）
1. 修復 Google Maps 連結（`maps/undefined`）
2. 修復 CORS 設定（`*` → 白名單）
3. 新增 OG / Twitter Card 標籤

### 🟡 短期（本週）
4. 菜單頁加入價格
5. 加強 order 子網域安全標頭
6. HSTS 加入 `includeSubDomains; preload`
7. 字型大小調整（H1 縮小、body 放大）

### 🟢 中期（本月）
8. 啟用 Square Online 預購功能
9. 新增線上點餐流程
10. SEO 優化（www 重定向、sitemap、structured data 完善）
11. 新增中文 web font（Noto Serif TC / Noto Sans TC）

### 🔵 策略（季度）
12. 自建團購模組（Next.js + Supabase + Square API）
13. 社群整合（Line / WeChat 團購工作流）
14. 多語言完整支援
