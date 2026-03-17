# TaiwanWay 網站資安稽核報告

**目標網站：** https://taiwanwayny.com
**稽核日期：** 2026-03-18
**稽核類型：** 授權外部觀察型安全評估（非侵入式）
**稽核人員：** 自動化安全掃描 + 手動驗證

---

## 執行摘要

taiwanwayny.com 是一個部署於 Vercel 平台的 Next.js 應用程式，整體安全態勢**良好**。主站已配置大部分關鍵安全標頭，SSL/TLS 設定正確，且 Vercel Firewall (WAF) 已啟用。但仍有幾處可改善之處，特別是 CORS 過於寬鬆、HSTS 缺少 preload 指令、以及子網域 `order.taiwanwayny.com` 安全標頭不完整。

### 風險分級統計

| 嚴重度 | 數量 |
|--------|------|
| Critical（危急） | 0 |
| High（高） | 1 |
| Medium（中） | 4 |
| Low（低） | 5 |
| Info（資訊） | 6 |

**整體評級：B+**（良好，有改善空間）

---

## 1. HTTP 安全標頭分析

### 主站 (taiwanwayny.com) 標頭清單

| 標頭 | 狀態 | 值 |
|------|------|-----|
| Content-Security-Policy | ✅ 已設定 | 完整策略（見下方分析） |
| X-Frame-Options | ✅ 已設定 | `DENY` |
| X-Content-Type-Options | ✅ 已設定 | `nosniff` |
| Strict-Transport-Security | ⚠️ 部分 | `max-age=63072000`（缺少 includeSubDomains 和 preload） |
| Referrer-Policy | ✅ 已設定 | `strict-origin-when-cross-origin` |
| Permissions-Policy | ✅ 已設定 | `camera=(), microphone=(), geolocation=(self)` |
| X-Powered-By | ✅ 未暴露 | 未出現 |

### 子網域 (order.taiwanwayny.com) 標頭比較

| 標頭 | 狀態 |
|------|------|
| Content-Security-Policy | ❌ 缺失 |
| X-Frame-Options | ❌ 缺失 |
| X-Content-Type-Options | ❌ 缺失 |
| Strict-Transport-Security | ✅ 已設定（max-age=63072000） |
| Referrer-Policy | ❌ 缺失 |
| Permissions-Policy | ❌ 缺失 |

---

### [HIGH] H-01：CORS 設定過於寬鬆 — `Access-Control-Allow-Origin: *`

**嚴重度：** High
**影響：** 允許任意網域對本站發送跨域請求，可能被用於資料竊取或 CSRF 攻擊

**現狀：**
```
access-control-allow-origin: *
```

主站和子網域都回傳了 `Access-Control-Allow-Origin: *`，表示任何網站都可以透過 JavaScript 讀取本站回應內容。

**修復建議：**
```js
// next.config.js — 設定 CORS 白名單
const allowedOrigins = [
  'https://taiwanwayny.com',
  'https://order.taiwanwayny.com',
];

// 在 middleware.ts 中動態設定
if (allowedOrigins.includes(origin)) {
  response.headers.set('Access-Control-Allow-Origin', origin);
}
```

---

### [MEDIUM] H-02：Content-Security-Policy 使用 `unsafe-inline` 和 `unsafe-eval`

**嚴重度：** Medium
**影響：** 降低 CSP 對 XSS 攻擊的防護效果

**現狀：**
```
script-src 'self' 'unsafe-inline' 'unsafe-eval' https://www.googletagmanager.com ...
```

`'unsafe-inline'` 允許任意行內 script 執行，`'unsafe-eval'` 允許 `eval()` 函數。這兩項大幅削弱了 CSP 的保護力。

**修復建議：**
1. 使用 `nonce` 或 `hash` 取代 `'unsafe-inline'`
2. Next.js 支援 [CSP nonce](https://nextjs.org/docs/app/building-your-application/configuring/content-security-policy) — 在 `middleware.ts` 中產生隨機 nonce
3. 移除 `'unsafe-eval'`（如有第三方依賴需要，逐一列出 hash）

```js
// middleware.ts 範例
const nonce = crypto.randomUUID();
const csp = `script-src 'self' 'nonce-${nonce}' https://www.googletagmanager.com;`;
```

---

### [MEDIUM] H-03：HSTS 缺少 `includeSubDomains` 和 `preload` 指令

**嚴重度：** Medium
**影響：** 子網域（如 order.taiwanwayny.com）不受 HSTS 保護，可能被 SSL stripping 攻擊

**現狀：**
```
strict-transport-security: max-age=63072000
```

**修復建議：**
```
strict-transport-security: max-age=63072000; includeSubDomains; preload
```

加入後可至 https://hstspreload.org/ 提交預載申請，使瀏覽器在首次連線前即強制 HTTPS。

---

### [MEDIUM] H-04：子網域 order.taiwanwayny.com 缺少安全標頭

**嚴重度：** Medium
**影響：** 訂餐系統可能面臨 clickjacking、MIME 混淆等攻擊

**詳情：** `order.taiwanwayny.com` 僅有 `Strict-Transport-Security` 和 `Server` 標頭，缺少：
- Content-Security-Policy
- X-Frame-Options
- X-Content-Type-Options
- Referrer-Policy
- Permissions-Policy

**修復建議：** 在訂餐系統的部署配置中加入與主站相同的安全標頭。如果是第三方服務（如 Square Online），需在其設定面板中配置或透過 Vercel Edge Middleware 注入。

---

### [MEDIUM] H-05：Permissions-Policy 覆蓋範圍不足

**嚴重度：** Medium
**影響：** 未明確禁用的瀏覽器 API 可能被第三方腳本利用

**現狀：**
```
permissions-policy: camera=(), microphone=(), geolocation=(self)
```

**修復建議：** 增加更多限制：
```
permissions-policy: camera=(), microphone=(), geolocation=(self), payment=(), usb=(), magnetometer=(), gyroscope=(), accelerometer=(), interest-cohort=()
```

---

## 2. SSL/TLS 分析

### [INFO] T-01：SSL 憑證狀態

| 項目 | 值 |
|------|-----|
| 簽發者 | Let's Encrypt (R13) |
| 簽發日期 | 2026-03-01 |
| 到期日期 | 2026-05-30 |
| 金鑰長度 | RSA 2048 bit |
| 主體 | CN=taiwanwayny.com |
| 驗證結果 | ✅ 通過（ssl_verify_result=0） |

**評估：** 憑證有效，由 Vercel 自動管理（Let's Encrypt），90 天自動續期。

### [INFO] T-02：TLS 協議版本支援

| 協議版本 | 狀態 |
|----------|------|
| TLS 1.0 | ✅ 已停用 |
| TLS 1.1 | ✅ 已停用 |
| TLS 1.2 | ✅ 支援（ECDHE-RSA-AES128-GCM-SHA256） |
| TLS 1.3 | ✅ 支援（TLS_AES_128_GCM_SHA256） |

**評估：** 優秀。僅支援 TLS 1.2 和 1.3，使用強加密套件。TLS 1.3 還支援 X25519MLKEM768（後量子密碼學）。

---

## 3. 資訊暴露分析

### [LOW] I-01：伺服器版本揭露

**嚴重度：** Low
**現狀：**
```
server: Vercel
```

僅揭露平台名稱，未暴露具體版本號。由 Vercel 平台控制，無法客製化。

---

### [LOW] I-02：Next.js 技術棧暴露

**嚴重度：** Low
**影響：** 攻擊者可識別使用的框架，縮小攻擊面

**暴露的標頭：**
```
x-nextjs-prerender: 1
x-nextjs-stale-time: 300
x-matched-path: /
vary: rsc, next-router-state-tree, next-router-prefetch, next-router-segment-prefetch
```

此外，HTML 原始碼中的 `/_next/static/chunks/` 路徑和 `turbopack` chunk 名稱也透露了 Next.js + Turbopack 的使用。

**修復建議：**
```js
// next.config.js
module.exports = {
  poweredByHeader: false, // 已停用，很好
  // 透過 Vercel headers 設定移除 x-nextjs-* 標頭
};
```

在 `vercel.json` 中移除 Next.js 相關標頭：
```json
{
  "headers": [
    {
      "source": "/(.*)",
      "headers": [
        { "key": "x-nextjs-prerender", "value": "" },
        { "key": "x-nextjs-stale-time", "value": "" }
      ]
    }
  ]
}
```

---

### [INFO] I-03：robots.txt 和 sitemap.xml

**robots.txt：** 回傳 404 頁面（未設定專屬 robots.txt 檔案）
**sitemap.xml：** 回傳 404 頁面

**評估：** 無安全風險，但建議建立 robots.txt 和 sitemap.xml 以利 SEO。

---

### [INFO] I-04：敏感檔案存取測試

| 路徑 | HTTP 狀態 | 評估 |
|------|-----------|------|
| `/.env` | 404 | ✅ 安全 |
| `/.env.local` | 404 | ✅ 安全 |
| `/.git/config` | 404 | ✅ 安全 |
| `/.git/HEAD` | 404 | ✅ 安全 |
| `/wp-config.php` | 403 | ✅ 安全 |
| `/api` | 404 | ✅ 安全 |
| `/admin` | 403 | ✅ 安全 |
| `/graphql` | 403 | ✅ 安全 |
| `/_next/data/` | 403 | ✅ 安全 |
| Source maps (`.js.map`) | 403 | ✅ 安全（被阻擋） |
| `/.well-known/security.txt` | 403 | ⚠️ 建議建立 |

**評估：** 所有敏感路徑都被正確阻擋，source maps 也不可公開存取。

---

### [LOW] I-05：Google Maps API Key 暴露於前端 HTML

**嚴重度：** Low
**影響：** API 金鑰 `AIzaSyCmL18misQw9KdwqGaw3zHkitj8vG6QF2Y` 嵌入在 `/contact` 頁面的 Google Maps iframe 中，可被任何人讀取

**備註：** Google Maps JavaScript API 金鑰本質上需要在前端暴露，但應在 Google Cloud Console 中設定：
1. **HTTP Referrer 限制** — 僅允許 `taiwanwayny.com/*` 和 `order.taiwanwayny.com/*`
2. **API 限制** — 僅啟用 Maps Embed API 和 Maps JavaScript API
3. **每日配額限制** — 防止濫用產生高額費用

**修復建議：** 前往 [Google Cloud Console > Credentials](https://console.cloud.google.com/apis/credentials) 確認上述限制已設定。

---

### [LOW] I-06：電子郵件地址明文暴露

**嚴重度：** Low
**影響：** `usamyheish@gmail.com` 在首頁和聯絡頁面以明文 `mailto:` 連結呈現，容易被爬蟲收集用於垃圾郵件

**修復建議：** 使用 JavaScript 混淆或 CSS 方向反轉技術隱藏電子郵件。或使用聯絡表單取代直接暴露信箱。

---

### [INFO] I-07：結構化資料 (JSON-LD) 暴露業務資訊

**嚴重度：** Info
**詳情：** JSON-LD Schema.org 標記包含完整業務資訊：地址、電話、營業時間、座標。這是 SEO 最佳實踐，非安全問題。

---

## 4. 常見 Web 弱點觀察

### [INFO] V-01：表單與 CSRF 保護

**觀察：** 網站目前為靜態展示型網站，未發現可提交的表單（聯絡頁面僅顯示資訊卡片，無表單）。Cookie 同意橫幅的按鈕為純前端互動。

**評估：** ✅ 目前無 CSRF 風險（無表單提交）

---

### [LOW] V-02：CSP 中 `unsafe-inline` 和 `unsafe-eval` 對 XSS 防護的削弱

**嚴重度：** Low（因網站為靜態 SSG，無使用者輸入）
**詳情：** 雖然 CSP 使用了 `'unsafe-inline'` 和 `'unsafe-eval'`，但網站主要是靜態預渲染頁面，無使用者輸入欄位，實際被利用的風險較低。但若未來加入表單或搜尋功能，應立即強化 CSP。

---

### V-03：混合內容（Mixed Content）

**評估：** ✅ 未發現混合內容。所有資源均透過 HTTPS 載入。

---

### V-04：Clickjacking 防護

**評估：** ✅ 已設定 `X-Frame-Options: DENY`，完全阻止被嵌入 iframe。

---

### V-05：開放重定向

**評估：** ✅ 未發現開放重定向。帶有可疑 query 參數的請求被 Vercel Firewall 攔截（回傳 403）。

---

## 5. Cookie 安全分析

### [INFO] C-01：Cookie 設定

**觀察：** 主站首次回應中**未設定任何 Cookie**（`Set-Cookie` 標頭不存在）。

Cookie 同意橫幅顯示於頁面底部，使用者點擊「全部接受」後才會透過 JavaScript 設定 Cookie（Google Analytics、Facebook Pixel、Hotjar）。

**評估：** ✅ 符合 GDPR 最佳實踐——Cookie 在使用者同意前不會被設定。

**建議：** 確保 Cookie 設定時包含以下旗標：
- `Secure` — 僅透過 HTTPS 傳送
- `HttpOnly` — 防止 JavaScript 存取（適用於 session cookie）
- `SameSite=Lax` 或 `Strict` — 防止 CSRF

---

## 6. DNS 與基礎設施分析

### [INFO] D-01：基礎設施概覽

| 項目 | 值 |
|------|-----|
| 主機平台 | **Vercel** |
| CDN | Vercel Edge Network |
| DNS | Vercel DNS (ns1.vercel-dns.com, ns2.vercel-dns.com) |
| IP 位址 | 64.29.17.65, 64.29.17.1（Vercel Anycast） |
| IPv6 (AAAA) | ❌ 未設定 |
| MX 記錄 | ❌ 未設定 |
| TXT 記錄 | ❌ 未設定（無 SPF/DKIM/DMARC） |
| WAF | ✅ Vercel Firewall 已啟用（bot challenge） |
| HTTP → HTTPS | ✅ 308 永久重定向 |
| 框架 | Next.js（Turbopack） |
| 快取伺服器 | Vercel Edge (HIT from hkg1) |

---

### [LOW] D-02：缺少 SPF/DKIM/DMARC 記錄

**嚴重度：** Low
**影響：** 任何人可偽造 `@taiwanwayny.com` 寄送電子郵件（domain spoofing）

**備註：** 目前使用 Gmail（usamyheish@gmail.com）作為聯絡信箱，未使用 domain email。但仍應設定基本防偽記錄。

**修復建議：** 在 Vercel DNS 中加入以下 TXT 記錄：
```
# SPF — 宣告此網域不寄送郵件
taiwanwayny.com.  TXT  "v=spf1 -all"

# DMARC — 拒絕所有偽造郵件
_dmarc.taiwanwayny.com.  TXT  "v=DMARC1; p=reject; rua=mailto:usamyheish@gmail.com"
```

---

### D-03：IPv6 支援

**現狀：** 未設定 AAAA 記錄
**影響：** 無安全影響，但 Vercel 支援 IPv6，建議啟用以提升可及性

---

## 7. Vercel Firewall (WAF) 分析

### [INFO] W-01：WAF 行為觀察

Vercel Firewall 已啟用，觀察到以下行為：

| 測試 | 結果 |
|------|------|
| 正常瀏覽器請求 | ✅ 通過 (200) |
| curl 一般請求 | ✅ 通過 (200)（但高頻率後被 challenge） |
| sqlmap User-Agent | ✅ 攔截 (403 + challenge) |
| 帶可疑 query 的請求 | ✅ 攔截 (403 + challenge) |

**評估：** 良好。Vercel Firewall 能有效偵測並攔截可疑請求。

---

## 8. 修復優先級與行動計畫

### 立即修復（1-2 天）

| 編號 | 問題 | 嚴重度 | 修復方式 |
|------|------|--------|----------|
| H-01 | CORS `*` | High | 在 `middleware.ts` 中設定 CORS 白名單 |
| H-03 | HSTS 不完整 | Medium | 加入 `includeSubDomains; preload` |
| D-02 | 無 SPF/DMARC | Low | 在 Vercel DNS 加入 TXT 記錄 |

### 短期改善（1-2 週）

| 編號 | 問題 | 嚴重度 | 修復方式 |
|------|------|--------|----------|
| H-04 | 子網域缺標頭 | Medium | 在 order 子網域部署中加入安全標頭 |
| H-05 | Permissions-Policy 不足 | Medium | 擴充禁用的瀏覽器 API 清單 |
| I-05 | Maps API Key 限制 | Low | Google Cloud Console 設定 referrer 限制 |

### 長期規劃（1 個月內）

| 編號 | 問題 | 嚴重度 | 修復方式 |
|------|------|--------|----------|
| H-02 | CSP unsafe-inline/eval | Medium | 改用 nonce-based CSP |
| I-02 | Next.js 標頭暴露 | Low | 透過 headers 設定移除 x-nextjs-* |
| I-06 | Email 明文暴露 | Low | 改用聯絡表單或混淆 |
| I-03 | 無 robots.txt | Info | 建立 robots.txt 和 sitemap.xml |
| I-04 | 無 security.txt | Info | 建立 .well-known/security.txt |

---

## 9. 正面發現（做得好的地方）

1. **Vercel Firewall 已啟用** — 有效的 bot 偵測和 challenge 機制
2. **X-Frame-Options: DENY** — 完全防止 clickjacking
3. **X-Content-Type-Options: nosniff** — 防止 MIME 混淆攻擊
4. **TLS 1.0/1.1 已停用** — 僅支援 TLS 1.2/1.3
5. **TLS 1.3 + 後量子加密** — 使用 X25519MLKEM768
6. **HTTP 自動重定向 HTTPS** — 308 永久重定向
7. **所有敏感檔案已阻擋** — .env、.git、source maps 等都不可存取
8. **X-Powered-By 未暴露** — 未揭露後端技術
9. **Cookie 合規** — 使用者同意前不設定 Cookie
10. **SSL 憑證自動管理** — Let's Encrypt 自動續期
11. **CSP 已設定** — 雖有改善空間但已有基本保護
12. **Referrer-Policy 正確** — strict-origin-when-cross-origin

---

## 附錄：完整安全標頭（主站）

```http
HTTP/2 200
accept-ranges: bytes
access-control-allow-origin: *
age: 536284
cache-control: public, max-age=0, must-revalidate
content-disposition: inline
content-security-policy: default-src 'self'; script-src 'self' 'unsafe-inline' 'unsafe-eval' https://www.googletagmanager.com https://www.google-analytics.com https://connect.facebook.net https://static.hotjar.com https://*.hotjar.com; style-src 'self' 'unsafe-inline' https://fonts.googleapis.com; img-src 'self' data: blob: https://*.public.blob.vercel-storage.com https://www.ganjingworld.com https://www.facebook.com https://www.google-analytics.com; font-src 'self' https://fonts.gstatic.com; frame-src https://www.google.com https://www.googletagmanager.com; connect-src 'self' https://www.google-analytics.com https://*.analytics.google.com https://*.hotjar.com https://www.facebook.com https://*.hotjar.io wss://*.hotjar.com
content-type: text/html; charset=utf-8
permissions-policy: camera=(), microphone=(), geolocation=(self)
referrer-policy: strict-origin-when-cross-origin
server: Vercel
strict-transport-security: max-age=63072000
x-content-type-options: nosniff
x-frame-options: DENY
x-matched-path: /
x-nextjs-prerender: 1
x-nextjs-stale-time: 300
x-vercel-cache: HIT
x-vercel-id: hkg1::kn68j-1773766435905-e494e7721ff9
```

---

*報告結束。此報告僅基於外部觀察，未進行任何侵入式測試。*
