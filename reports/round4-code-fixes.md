# TaiwanWay 網站 P0 問題修復指南 — 第四輪

**網站**：https://taiwanwayny.com
**框架**：Next.js App Router + Vercel
**日期**：2026-03-18
**驗證方式**：Firecrawl HTML 抓取 + curl HTTP headers

---

## 目錄

1. [robots.txt](#fix-1-robotstxt)
2. [sitemap.xml](#fix-2-sitemapxml)
3. [Per-page Metadata + OG Tags + Canonical](#fix-3-per-page-metadata)
4. [Google Maps 壞連結修復](#fix-4-google-maps)
5. [www → non-www 301 永久重導向](#fix-5-www-redirect)
6. [CORS 設定](#fix-6-cors)
7. [GA4 + Microsoft Clarity 安裝](#fix-7-analytics)

---

<a id="fix-1-robotstxt"></a>
## Fix 1: robots.txt

### 問題描述

`https://taiwanwayny.com/robots.txt` 回傳 **HTTP 404**。搜尋引擎無法得知哪些頁面應該被爬取。

```
$ curl -sI https://taiwanwayny.com/robots.txt
HTTP/2 404
```

### 修改檔案

`app/robots.ts`

### 完整程式碼

```typescript
// app/robots.ts
// 產生 robots.txt，告知搜尋引擎爬取規則
import type { MetadataRoute } from 'next';

export default function robots(): MetadataRoute.Robots {
  return {
    rules: [
      {
        userAgent: '*',
        allow: '/',
        disallow: [
          '/api/',        // API 路由不需要被索引
          '/_next/',      // Next.js 內部資源
        ],
      },
    ],
    sitemap: 'https://taiwanwayny.com/sitemap.xml',
  };
}
```

> **備註**：Next.js App Router 會自動將 `app/robots.ts` 的回傳值轉換為 `/robots.txt` 路由。不需要放在 `public/` 目錄。

### 驗證方法

```bash
# 部署後確認
curl -s https://taiwanwayny.com/robots.txt

# 預期輸出：
# User-Agent: *
# Allow: /
# Disallow: /api/
# Disallow: /_next/
#
# Sitemap: https://taiwanwayny.com/sitemap.xml
```

---

<a id="fix-2-sitemapxml"></a>
## Fix 2: sitemap.xml

### 問題描述

`https://taiwanwayny.com/sitemap.xml` 回傳 **HTTP 404**。Google 只索引了 1 個頁面（`site:taiwanwayny.com` 搜尋結果）。

```
$ curl -sI https://taiwanwayny.com/sitemap.xml
HTTP/2 404
```

### 修改檔案

`app/sitemap.ts`

### 完整程式碼

```typescript
// app/sitemap.ts
// 動態產生 sitemap.xml，包含所有公開頁面
import type { MetadataRoute } from 'next';

export default function sitemap(): MetadataRoute.Sitemap {
  const baseUrl = 'https://taiwanwayny.com';

  // 主站頁面
  const routes: MetadataRoute.Sitemap = [
    {
      url: baseUrl,
      lastModified: new Date(),
      changeFrequency: 'weekly',
      priority: 1.0,
    },
    {
      url: `${baseUrl}/menu`,
      lastModified: new Date(),
      changeFrequency: 'weekly',
      priority: 0.9,
    },
    {
      url: `${baseUrl}/about`,
      lastModified: new Date(),
      changeFrequency: 'monthly',
      priority: 0.7,
    },
    {
      url: `${baseUrl}/contact`,
      lastModified: new Date(),
      changeFrequency: 'monthly',
      priority: 0.8,
    },
  ];

  return routes;
}
```

> **備註**：`order.taiwanwayny.com` 是子網域，不應放在主站的 sitemap 中。子網域需要有自己的 sitemap。

### 驗證方法

```bash
# 部署後確認
curl -s https://taiwanwayny.com/sitemap.xml

# 預期輸出：XML 格式，包含 4 個 <url> 條目

# 提交至 Google Search Console
# 1. 開啟 https://search.google.com/search-console
# 2. 選擇 taiwanwayny.com 屬性
# 3. 左側選單 → Sitemaps → 輸入 sitemap.xml → 提交
```

---

<a id="fix-3-per-page-metadata"></a>
## Fix 3: Per-page Metadata + OG Tags + Canonical URLs

### 問題描述

**目前所有 4 個頁面共用完全相同的 title 和 description**：

| 頁面 | 目前 Title |
|------|-----------|
| `/` | `Taiwanway \| Authentic Taiwanese Cuisine` |
| `/menu` | `Taiwanway \| Authentic Taiwanese Cuisine` |
| `/about` | `Taiwanway \| Authentic Taiwanese Cuisine` |
| `/contact` | `Taiwanway \| Authentic Taiwanese Cuisine` |

目前 description（全部相同）：`"Authentic Taiwanese beef noodles, braised pork rice, pineapple cakes and bubble tea in New York"`

**OG Tags**：完全缺失（0 個）。
**Canonical URLs**：完全缺失。
**影響**：Google 無法區分頁面主題；社群分享無預覽圖。

### 修改檔案

需要修改 4 個檔案（每頁一個 metadata export）+ 1 個 layout 共用設定。

---

### 3A. 全站共用 Layout Metadata

**檔案**：`app/layout.tsx`

在現有的 `layout.tsx` 中，找到 metadata 相關的 export 並**替換**為以下內容。如果目前 metadata 是寫在 layout 中，改為只保留 `metadataBase` 和預設 OG 設定：

```typescript
// app/layout.tsx
// 全站共用 metadata 基底設定
import type { Metadata } from 'next';

export const metadata: Metadata = {
  // 全站基底 URL（用於計算 canonical 和 OG url）
  metadataBase: new URL('https://taiwanwayny.com'),

  // 預設 OG 設定（各頁面可覆蓋）
  openGraph: {
    siteName: 'TaiwanWay',
    locale: 'zh_TW',
    type: 'website',
    images: [
      {
        url: '/images/og-default.jpg', // 建議製作 1200x630 的 OG 圖片
        width: 1200,
        height: 630,
        alt: 'TaiwanWay - Authentic Taiwanese Cuisine in Middletown, NY',
      },
    ],
  },

  // 預設 Twitter Card
  twitter: {
    card: 'summary_large_image',
  },

  // 其他全站 SEO 設定
  robots: {
    index: true,
    follow: true,
    googleBot: {
      index: true,
      follow: true,
      'max-video-preview': -1,
      'max-image-preview': 'large',
      'max-snippet': -1,
    },
  },
};
```

> **重要**：需要準備一張 **1200 x 630 px** 的 OG 預設圖片，放在 `public/images/og-default.jpg`。建議使用餐廳招牌料理的合成照片。

---

### 3B. 首頁 Metadata

**檔案**：`app/page.tsx`（或 `app/(home)/page.tsx`，取決於路由結構）

在檔案最上方加入 metadata export：

```typescript
// app/page.tsx
import type { Metadata } from 'next';

export const metadata: Metadata = {
  title: 'TaiwanWay | Authentic Taiwanese Cuisine in Middletown, NY',
  description:
    'TaiwanWay 臺灣味 — 紐約 Middletown 正宗臺灣料理。招牌牛肉麵、滷肉飯、珍珠奶茶、鳳梨酥。' +
    'Authentic Taiwanese beef noodles, braised pork rice, bubble tea in Middletown, NY.',
  alternates: {
    canonical: '/',
  },
  openGraph: {
    title: 'TaiwanWay | Authentic Taiwanese Cuisine in Middletown, NY',
    description:
      'Authentic Taiwanese beef noodles, braised pork rice, bubble tea & pineapple cakes. ' +
      'Visit us at 26 South St, Middletown, NY 10940.',
    url: '/',
    type: 'website',
  },
  twitter: {
    title: 'TaiwanWay | Authentic Taiwanese Cuisine in Middletown, NY',
    description:
      'Authentic Taiwanese beef noodles, braised pork rice, bubble tea in Middletown, NY.',
  },
};

// ... 其餘首頁組件 export default function HomePage() { ... }
```

---

### 3C. 菜單頁 Metadata

**檔案**：`app/menu/page.tsx`

```typescript
// app/menu/page.tsx
import type { Metadata } from 'next';

export const metadata: Metadata = {
  title: 'Menu | Bubble Tea, Beef Noodle Soup & More | TaiwanWay Middletown',
  description:
    'TaiwanWay 完整菜單 — 珍珠奶茶、牛肉麵、滷肉飯、鳳梨酥、烏龍茶及各式臺灣甜點。' +
    'Full menu: bubble tea, beef noodle soup, braised pork rice, pineapple cake & Taiwanese desserts.',
  alternates: {
    canonical: '/menu',
  },
  openGraph: {
    title: 'Menu | TaiwanWay - Taiwanese Restaurant Middletown NY',
    description:
      'Browse our full menu — bubble tea series, oolong tea, beef noodle soup, braised pork rice, ' +
      'and handmade Taiwanese desserts.',
    url: '/menu',
  },
  twitter: {
    title: 'Menu | TaiwanWay Middletown',
    description:
      'Bubble tea, beef noodle soup, braised pork rice & Taiwanese desserts. View our full menu.',
  },
};

// ... 其餘菜單組件
```

---

### 3D. 關於頁 Metadata

**檔案**：`app/about/page.tsx`

```typescript
// app/about/page.tsx
import type { Metadata } from 'next';

export const metadata: Metadata = {
  title: 'About Us | TaiwanWay - Our Story | Taiwanese Restaurant in Middletown, NY',
  description:
    '關於 TaiwanWay 臺灣味 — 一位母親帶著對臺灣美食的熱情，在紐約 Middletown 開創道地臺灣料理餐廳。' +
    'Learn about TaiwanWay — bringing authentic Taiwanese flavors from Taiwan to Middletown, NY.',
  alternates: {
    canonical: '/about',
  },
  openGraph: {
    title: 'About Us | TaiwanWay - Taiwanese Restaurant Middletown NY',
    description:
      'Our story — a mother\'s passion for Taiwanese cuisine, from Taiwan to Middletown, NY. ' +
      'Fresh ingredients, traditional recipes, authentic flavors.',
    url: '/about',
  },
  twitter: {
    title: 'About Us | TaiwanWay Middletown',
    description:
      'A mother\'s passion for Taiwanese cuisine, from Taiwan to Middletown, NY.',
  },
};

// ... 其餘關於頁組件
```

---

### 3E. 聯絡頁 Metadata

**檔案**：`app/contact/page.tsx`

```typescript
// app/contact/page.tsx
import type { Metadata } from 'next';

export const metadata: Metadata = {
  title: 'Hours & Location | TaiwanWay - 26 South St, Middletown, NY 10940',
  description:
    'TaiwanWay 臺灣味營業時間與地址。26 South St, Middletown, NY 10940。' +
    '電話 845-381-1002。週一、二、五、六 11AM-7PM。' +
    'Visit TaiwanWay at 26 South St, Middletown NY. Open Mon, Tue, Fri, Sat 11AM-7PM. Call 845-381-1002.',
  alternates: {
    canonical: '/contact',
  },
  openGraph: {
    title: 'Hours & Location | TaiwanWay Middletown NY',
    description:
      '26 South St, Middletown, NY 10940. Open Mon, Tue, Fri, Sat 11AM-7PM. Call 845-381-1002.',
    url: '/contact',
  },
  twitter: {
    title: 'Hours & Location | TaiwanWay',
    description:
      '26 South St, Middletown, NY 10940. Open Mon, Tue, Fri, Sat 11AM-7PM.',
  },
};

// ... 其餘聯絡頁組件
```

### 驗證方法

```bash
# 驗證 title 和 description 已更新（每頁不同）
curl -s https://taiwanwayny.com/ | grep '<title>'
curl -s https://taiwanwayny.com/menu | grep '<title>'
curl -s https://taiwanwayny.com/about | grep '<title>'
curl -s https://taiwanwayny.com/contact | grep '<title>'

# 驗證 OG Tags
curl -s https://taiwanwayny.com/ | grep 'og:'

# 驗證 Canonical
curl -s https://taiwanwayny.com/ | grep 'canonical'
curl -s https://taiwanwayny.com/menu | grep 'canonical'

# 社群預覽測試工具
# Facebook: https://developers.facebook.com/tools/debug/
# Twitter: https://cards-dev.twitter.com/validator
# LinkedIn: https://www.linkedin.com/post-inspector/
```

---

<a id="fix-4-google-maps"></a>
## Fix 4: Google Maps 壞連結修復

### 問題描述

首頁「來店用餐」區塊的 Google Maps 嵌入 iframe 產生壞連結：

```html
<!-- 目前首頁的 iframe src（問題所在） -->
<iframe src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d2989.0!2d-74.4222!3d41.4459!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x0%3A0x0!2zNDHCsDI2JzQ1LjIiTiA3NMKwMjUnMTkuOSJX!5e0!3m2!1sen!2sus!4v1234567890" ...></iframe>
```

**問題根因**：`!1s0x0%3A0x0` 表示 Place ID 為空（`0x0:0x0`），導致 Place Card 的「Open in Maps」按鈕連結變成 `https://www.google.com/maps/undefined`。

**比對**：`/contact` 頁面的地圖使用了正確的 Place ID `!1s0x89c33c1e0cef2c35%3A0x3f4a36d8e3c3c3c3`，連結正常運作。

### 修改檔案

首頁的 `ContactSection` 組件（可能位於 `components/ContactSection.tsx` 或 `app/components/contact-section.tsx`）

### 完整程式碼

找到首頁的 Google Maps iframe，將 `src` 替換為以下任一方式：

#### 方式 A（推薦）：使用 Google Maps Embed API（place mode）

```tsx
{/* 修復前（壞的）：*/}
{/* <iframe src="https://www.google.com/maps/embed?pb=!1m18!...!1s0x0%3A0x0!..." ... /> */}

{/* 修復後（正確）：*/}
<iframe
  src="https://www.google.com/maps/embed/v1/place?key=AIzaSyCmL18misQw9KdwqGaw3zHkitj8vG6QF2Y&q=TaiwanWay+26+South+St+Middletown+NY+10940&zoom=16"
  width="100%"
  height="100%"
  style={{ border: 0 }}
  allowFullScreen
  loading="lazy"
  referrerPolicy="no-referrer-when-downgrade"
  title="TaiwanWay Restaurant Location"
/>
```

#### 方式 B（最簡單）：使用 /contact 頁面已驗證可用的 embed URL

```tsx
{/* 直接複製 /contact 頁面的 iframe src（已驗證連結正確） */}
<iframe
  src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d2986.7851508083437!2d-74.42330812346005!3d41.44533459467247!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x89c33c1e0cef2c35%3A0x3f4a36d8e3c3c3c3!2s26%20South%20St%2C%20Middletown%2C%20NY%2010940!5e0!3m2!1sen!2sus!4v1708561234567!5m2!1sen!2sus"
  width="100%"
  height="100%"
  style={{ border: 0 }}
  allowFullScreen
  loading="lazy"
  referrerPolicy="no-referrer-when-downgrade"
  title="TaiwanWay Restaurant Location"
/>
```

#### 方式 C（免 API Key）：使用 Google Maps 分享嵌入

```tsx
{/* 完全免 API key 的嵌入方式 */}
<iframe
  src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d2986.7851508083437!2d-74.42330812346005!3d41.44533459467247!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x89c33c1e0cef2c35%3A0x3f4a36d8e3c3c3c3!2s26%20South%20St%2C%20Middletown%2C%20NY%2010940!5e0!3m2!1sen!2sus!4v1708561234567"
  width="100%"
  height="100%"
  style={{ border: 0 }}
  allowFullScreen
  loading="lazy"
  referrerPolicy="no-referrer-when-downgrade"
  title="TaiwanWay Restaurant Location"
/>
```

### Google Maps URL 整理

| 用途 | URL |
|------|-----|
| **Embed（嵌入 iframe）** | `https://www.google.com/maps/embed/v1/place?key=YOUR_KEY&q=TaiwanWay+26+South+St+Middletown+NY+10940` |
| **導航連結（Get Directions）** | `https://www.google.com/maps/dir/?api=1&destination=26+South+St+Middletown+NY+10940` (目前已正確) |
| **搜尋連結（Open in Maps）** | `https://www.google.com/maps/search/?api=1&query=TaiwanWay+26+South+St+Middletown+NY+10940` |
| **Place 連結（帶 Place ID）** | `https://www.google.com/maps/place/?q=place_id:ChIJNSwPDh4zwYkRw8PD48M2Sj8` |

### 驗證方法

```bash
# 部署後用 Firecrawl 或 curl 抓取首頁 HTML
curl -s https://taiwanwayny.com/ | grep 'maps/undefined'
# 預期：無輸出（壞連結已消除）

curl -s https://taiwanwayny.com/ | grep 'maps/embed'
# 預期：顯示正確的 embed URL
```

同時手動測試：
1. 開啟首頁 → 捲動到「來店用餐」
2. 點擊地圖上的「Open in Maps」
3. 應導向正確的 Google Maps 位置頁面

---

<a id="fix-5-www-redirect"></a>
## Fix 5: www → non-www 301 永久重導向

### 問題描述

`www.taiwanwayny.com` 使用 **307 Temporary Redirect**（應為 **301 Permanent Redirect**）：

```
$ curl -sI https://www.taiwanwayny.com
HTTP/2 307
location: https://taiwanwayny.com/
server: Vercel
```

307 臨時重導向不會讓搜尋引擎合併 URL 的排名權重，SEO 分數被分散。

### 修改檔案

`vercel.json`（專案根目錄）

### 完整程式碼

**方式 A（推薦）：vercel.json redirects 設定**

```json
{
  "redirects": [
    {
      "source": "/(.*)",
      "has": [
        {
          "type": "host",
          "value": "www.taiwanwayny.com"
        }
      ],
      "destination": "https://taiwanwayny.com/$1",
      "permanent": true
    }
  ]
}
```

> `"permanent": true` = HTTP 301。Vercel 預設的 `www → non-www` 使用 307，必須用 `vercel.json` 覆蓋。

**方式 B：next.config.ts redirects（替代方案）**

```typescript
// next.config.ts
import type { NextConfig } from 'next';

const nextConfig: NextConfig = {
  async redirects() {
    return [
      {
        source: '/:path*',
        has: [
          {
            type: 'host',
            value: 'www.taiwanwayny.com',
          },
        ],
        destination: 'https://taiwanwayny.com/:path*',
        permanent: true, // 301
      },
    ];
  },
};

export default nextConfig;
```

**方式 C（最快、不需改 code）：Vercel Dashboard**

1. 開啟 Vercel Dashboard → 選擇 TaiwanWay 專案
2. Settings → Domains
3. 找到 `www.taiwanwayny.com`
4. 確認設定為 **Redirect to taiwanwayny.com**（不是 Alias）
5. 重定向類型選擇 **301 (Permanent)**

### 驗證方法

```bash
# 部署後確認
curl -sI https://www.taiwanwayny.com/ | head -5

# 預期輸出：
# HTTP/2 301
# location: https://taiwanwayny.com/

# 測試路徑保留
curl -sI https://www.taiwanwayny.com/menu | head -5
# 預期：301 → https://taiwanwayny.com/menu
```

---

<a id="fix-6-cors"></a>
## Fix 6: CORS 設定

### 問題描述

目前 CORS header 為 `access-control-allow-origin: *`（完全開放）。建議收緊為只允許主站和訂餐子網域。

```
$ curl -sI -H "Origin: https://order.taiwanwayny.com" https://taiwanwayny.com/
access-control-allow-origin: *
```

### 修改檔案

`next.config.ts`

### 完整程式碼

**方式 A（推薦）：next.config.ts headers**

```typescript
// next.config.ts
import type { NextConfig } from 'next';

const nextConfig: NextConfig = {
  async headers() {
    return [
      {
        // 對所有 API 路由套用 CORS
        source: '/api/:path*',
        headers: [
          {
            key: 'Access-Control-Allow-Origin',
            // 允許主站和訂餐子網域
            value: 'https://taiwanwayny.com, https://order.taiwanwayny.com',
          },
          {
            key: 'Access-Control-Allow-Methods',
            value: 'GET, POST, OPTIONS',
          },
          {
            key: 'Access-Control-Allow-Headers',
            value: 'Content-Type, Authorization',
          },
        ],
      },
      {
        // 所有頁面的安全性 headers
        source: '/(.*)',
        headers: [
          {
            key: 'X-Frame-Options',
            value: 'SAMEORIGIN',
          },
          {
            key: 'X-Content-Type-Options',
            value: 'nosniff',
          },
          {
            key: 'Referrer-Policy',
            value: 'strict-origin-when-cross-origin',
          },
        ],
      },
    ];
  },
};

export default nextConfig;
```

**方式 B（動態 CORS）：middleware.ts**

如果需要更精細的控制（例如根據 Origin header 動態回傳）：

```typescript
// middleware.ts
// 放在專案根目錄
import { NextResponse } from 'next/server';
import type { NextRequest } from 'next/server';

// 允許的 Origins 白名單
const ALLOWED_ORIGINS = [
  'https://taiwanwayny.com',
  'https://order.taiwanwayny.com',
];

export function middleware(request: NextRequest) {
  const origin = request.headers.get('origin');
  const response = NextResponse.next();

  // 只對 API 路由套用 CORS
  if (request.nextUrl.pathname.startsWith('/api/')) {
    if (origin && ALLOWED_ORIGINS.includes(origin)) {
      response.headers.set('Access-Control-Allow-Origin', origin);
      response.headers.set('Access-Control-Allow-Methods', 'GET, POST, OPTIONS');
      response.headers.set('Access-Control-Allow-Headers', 'Content-Type, Authorization');
    }
  }

  return response;
}

export const config = {
  matcher: '/api/:path*',
};
```

### 驗證方法

```bash
# 測試允許的 origin
curl -sI -H "Origin: https://order.taiwanwayny.com" https://taiwanwayny.com/api/some-endpoint

# 測試不允許的 origin
curl -sI -H "Origin: https://evil.com" https://taiwanwayny.com/api/some-endpoint
# 預期：不回傳 Access-Control-Allow-Origin header
```

> **注意**：目前 `access-control-allow-origin: *` 可能是 Vercel 預設行為，而非程式碼設定。如果網站沒有 API 路由需要跨域存取，可暫時不修改此項，改為優先處理其他 P0 項目。

---

<a id="fix-7-analytics"></a>
## Fix 7: GA4 + Microsoft Clarity 安裝

### 問題描述

從 HTML source 中可以看到已有 `GoogleAnalyticsScript`、`FacebookPixelNoScript`、`GTMNoScript` 等組件，但需確認 GA4 是否正確設定，以及建議新增 Microsoft Clarity（免費熱力圖工具）。

現有分析組件（從 RSC payload 中發現）：
```
GoogleAnalyticsScript
FacebookPixelNoScript
GTMNoScript
AnalyticsProvider
```

### 修改檔案

`app/layout.tsx`（或專用的 `components/Analytics.tsx`）

### 完整程式碼

#### 7A. GA4（Google Analytics 4）

如果已有 `GoogleAnalyticsScript` 組件但需要確認正確性，或需要重新建立：

```typescript
// components/GoogleAnalytics.tsx
// GA4 追蹤碼組件
'use client';

import Script from 'next/script';

const GA_MEASUREMENT_ID = process.env.NEXT_PUBLIC_GA_ID; // 例如 'G-XXXXXXXXXX'

export default function GoogleAnalytics() {
  if (!GA_MEASUREMENT_ID) return null;

  return (
    <>
      {/* Google tag (gtag.js) */}
      <Script
        strategy="afterInteractive"
        src={`https://www.googletagmanager.com/gtag/js?id=${GA_MEASUREMENT_ID}`}
      />
      <Script
        id="google-analytics"
        strategy="afterInteractive"
        dangerouslySetInnerHTML={{
          __html: `
            window.dataLayer = window.dataLayer || [];
            function gtag(){dataLayer.push(arguments);}
            gtag('js', new Date());
            gtag('config', '${GA_MEASUREMENT_ID}', {
              page_title: document.title,
              page_location: window.location.href,
            });
          `,
        }}
      />
    </>
  );
}
```

#### 7B. Microsoft Clarity（免費熱力圖 + 工作階段錄影）

```typescript
// components/MicrosoftClarity.tsx
// Microsoft Clarity 熱力圖追蹤
'use client';

import Script from 'next/script';

const CLARITY_PROJECT_ID = process.env.NEXT_PUBLIC_CLARITY_ID; // 例如 'abcdefghij'

export default function MicrosoftClarity() {
  if (!CLARITY_PROJECT_ID) return null;

  return (
    <Script
      id="microsoft-clarity"
      strategy="afterInteractive"
      dangerouslySetInnerHTML={{
        __html: `
          (function(c,l,a,r,i,t,y){
            c[a]=c[a]||function(){(c[a].q=c[a].q||[]).push(arguments)};
            t=l.createElement(r);t.async=1;t.src="https://www.clarity.ms/tag/"+i;
            y=l.getElementsByTagName(r)[0];y.parentNode.insertBefore(t,y);
          })(window, document, "clarity", "script", "${CLARITY_PROJECT_ID}");
        `,
      }}
    />
  );
}
```

#### 7C. 在 layout.tsx 中整合

```typescript
// app/layout.tsx
// 在 <body> 標籤內、其他內容之前加入
import GoogleAnalytics from '@/components/GoogleAnalytics';
import MicrosoftClarity from '@/components/MicrosoftClarity';

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="zh">
      <body className="...">
        {/* 分析追蹤（放在 body 最上方） */}
        <GoogleAnalytics />
        <MicrosoftClarity />

        {/* JSON-LD 結構化資料（保留現有的） */}
        <script
          type="application/ld+json"
          dangerouslySetInnerHTML={{ __html: JSON.stringify(jsonLd) }}
        />

        {/* 其餘組件 */}
        <Header />
        {children}
        <Footer />
        <CookieConsentBanner />
      </body>
    </html>
  );
}
```

#### 7D. 環境變數設定

```bash
# .env.local（本地開發）
NEXT_PUBLIC_GA_ID=G-XXXXXXXXXX
NEXT_PUBLIC_CLARITY_ID=abcdefghij

# Vercel 環境變數（用 CLI 設定）
printf '%s' 'G-XXXXXXXXXX' | vercel env add NEXT_PUBLIC_GA_ID production
printf '%s' 'abcdefghij' | vercel env add NEXT_PUBLIC_CLARITY_ID production
```

> **注意**：使用 `printf` 而非 `echo` 來避免尾部換行符破壞值。

### Microsoft Clarity 註冊步驟

1. 開啟 https://clarity.microsoft.com/
2. 以 Microsoft 帳號登入
3. 建立新專案 → 輸入 `taiwanwayny.com`
4. 取得 Project ID（10 碼英數混合）
5. 設定為 `NEXT_PUBLIC_CLARITY_ID` 環境變數

### 驗證方法

```bash
# 確認 GA4 script 已載入
curl -s https://taiwanwayny.com/ | grep 'googletagmanager.com/gtag'

# 確認 Clarity script 已載入
curl -s https://taiwanwayny.com/ | grep 'clarity.ms/tag'

# 用瀏覽器 DevTools 驗證
# 1. 開啟 https://taiwanwayny.com
# 2. F12 → Console → 輸入 `window.dataLayer`（GA4）
# 3. 輸入 `window.clarity`（Clarity）
# 兩者都應該有定義

# GA4 即時報告
# Google Analytics → 即時 → 確認有活躍使用者

# Clarity Dashboard
# https://clarity.microsoft.com/projects/ → 確認有工作階段資料（通常需 2 小時）
```

---

## 整合 next.config.ts 完整範例

以下是將 Fix 5（301 redirect）、Fix 6（CORS + security headers）整合到單一 `next.config.ts` 的完整範例：

```typescript
// next.config.ts
import type { NextConfig } from 'next';

const nextConfig: NextConfig = {
  // 圖片優化：支援 AVIF 和 WebP
  images: {
    formats: ['image/avif', 'image/webp'],
    remotePatterns: [
      {
        protocol: 'https',
        hostname: 'hebbkx1anhila5yf.public.blob.vercel-storage.com',
      },
    ],
  },

  // www → non-www 301 永久重導向
  async redirects() {
    return [
      {
        source: '/:path*',
        has: [
          {
            type: 'host',
            value: 'www.taiwanwayny.com',
          },
        ],
        destination: 'https://taiwanwayny.com/:path*',
        permanent: true, // HTTP 301
      },
    ];
  },

  // 安全性 + CORS headers
  async headers() {
    return [
      {
        // API 路由的 CORS 設定
        source: '/api/:path*',
        headers: [
          {
            key: 'Access-Control-Allow-Origin',
            value: 'https://taiwanwayny.com, https://order.taiwanwayny.com',
          },
          {
            key: 'Access-Control-Allow-Methods',
            value: 'GET, POST, OPTIONS',
          },
          {
            key: 'Access-Control-Allow-Headers',
            value: 'Content-Type, Authorization',
          },
        ],
      },
      {
        // 所有頁面的安全性 headers
        source: '/(.*)',
        headers: [
          {
            key: 'X-Frame-Options',
            value: 'SAMEORIGIN',
          },
          {
            key: 'X-Content-Type-Options',
            value: 'nosniff',
          },
          {
            key: 'Referrer-Policy',
            value: 'strict-origin-when-cross-origin',
          },
          {
            key: 'X-DNS-Prefetch-Control',
            value: 'on',
          },
        ],
      },
    ];
  },
};

export default nextConfig;
```

---

## 修復優先順序總覽

| 順位 | Fix | 預估工時 | 難度 | 影響 |
|------|-----|---------|------|------|
| 1 | **Fix 1: robots.txt** | 5 min | 低 | Google 索引基礎 |
| 2 | **Fix 2: sitemap.xml** | 10 min | 低 | Google 全面索引 |
| 3 | **Fix 4: Google Maps** | 10 min | 低 | 使用者無法導航 |
| 4 | **Fix 3: Metadata** | 30 min | 中 | 搜尋結果顯示 + 社群分享 |
| 5 | **Fix 5: 301 Redirect** | 5 min | 低 | SEO 權重合併 |
| 6 | **Fix 7: Analytics** | 20 min | 低 | 數據驅動決策 |
| 7 | **Fix 6: CORS** | 15 min | 中 | 安全性 |

### 最小可行修復（30 分鐘內完成）

如果只能做一次部署，以下 4 個修改的投入產出比最高：

1. 新增 `app/robots.ts` → 5 分鐘
2. 新增 `app/sitemap.ts` → 10 分鐘
3. 修復首頁 Google Maps iframe src → 10 分鐘
4. 新增 `vercel.json` 的 301 redirect → 5 分鐘

這 4 項修改只需新增/修改 3-4 個檔案，不影響現有邏輯，風險極低。

---

## 附錄 A：OG 圖片製作規格

| 用途 | 尺寸 | 檔名 |
|------|------|------|
| 預設 OG 圖片 | 1200 x 630 px | `public/images/og-default.jpg` |
| 菜單頁 OG | 1200 x 630 px | `public/images/og-menu.jpg` |
| Twitter Card | 1200 x 600 px | 可共用 og-default.jpg |
| LINE 預覽 | 最小 200 x 200 px | 自動裁切自 OG 圖片 |

**建議內容**：
- `og-default.jpg`：餐廳外觀或招牌料理合照 + TaiwanWay logo + 地址文字
- `og-menu.jpg`：珍珠奶茶、牛肉麵、滷肉飯的拼貼圖 + "View Our Menu" 文字

## 附錄 B：Google Search Console 提交清單

部署修復後，在 Google Search Console 中執行以下操作：

1. **提交 sitemap**：`https://taiwanwayny.com/sitemap.xml`
2. **要求重新索引**：URL Inspection → 輸入每個頁面 URL → 「Request Indexing」
3. **檢查覆蓋範圍**：確認 4 個頁面都被成功索引
4. **確認 robots.txt**：Settings → robots.txt → 確認已被抓取

## 附錄 C：目前 HTML 中已確認的元素

以下為 Firecrawl 於 2026-03-17/18 抓取確認的當前狀態：

| 元素 | 首頁 | /menu | /about | /contact |
|------|------|-------|--------|----------|
| `<html lang>` | `"zh"` (Firecrawl) / `"en"` (curl) | `"zh"` | `"zh"` | `"zh"` |
| `<title>` | 全部相同 | 全部相同 | 全部相同 | 全部相同 |
| `<meta description>` | 全部相同 | 全部相同 | 全部相同 | 全部相同 |
| OG Tags | 缺失 | 缺失 | 缺失 | 缺失 |
| Canonical | 缺失 | 缺失 | 缺失 | 缺失 |
| JSON-LD | Restaurant ✅ | 無 | 無 | 無 |
| H1 | "TaiwanWay" | 缺失 | "關於我們" | 缺失 |
| Maps embed | 壞（0x0 Place ID） | 無 | 無 | 正確 |
| Footer | 有（IG + FB） | 缺失 | 缺失 | 缺失 |

---

*報告產出時間：2026-03-18*
*下次行動：實施修復 → 部署 → 提交 Google Search Console → 2 週後驗證索引狀況*
