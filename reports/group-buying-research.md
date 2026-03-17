# Taiwan Way 團購網功能研究與北美可行性分析

> 研究日期：2026-03-18
> 目標：為紐約台灣餐廳 Taiwan Way 評估團購（Group Buying）功能的可行性與實作方案

---

## 目錄

1. [團購網核心功能分析](#1-團購網核心功能分析)
2. [北美華人社區團購現況](#2-北美華人社區團購現況)
3. [適合小餐廳的團購方案](#3-適合小餐廳的團購方案)
4. [北美可行方案推薦](#4-北美可行方案推薦)
5. [結論與行動計畫](#5-結論與行動計畫)

---

## 1. 團購網核心功能分析

### 1.1 什麼是團購？

團購（Group Buying）是指由主揪發起，湊到一定人數後以團體議價方式壓低商品價格的購物模式。團購主（或稱「團媽」）從中賺取抽成或分潤。台灣團購市場年產值估計達 **1,800 億新台幣**，已成為主流購物方式之一。

### 1.2 團購的三個發展階段

| 階段 | 時期 | 模式 | 代表 |
|------|------|------|------|
| **第一階段** | 2010-2015 | Groupon 模式：餐廳餐飲券、飯店住宿券優惠團購 | Groupon、GOMAJI |
| **第二階段** | 2015-2020 | 私下揪團合購、享量多優惠 | LINE 群組、FB 社團 |
| **第三階段** | 2020-至今 | 團媽/網紅帶貨 + 私域社群 D2C 模式 | 美賣 meimaii、愛合購 ihergo |

### 1.3 台灣主要團購平台

#### 愛合購 ihergo
- **定位**：台灣最大團購平台，主攻社區團購
- **功能**：合購揪團、分享取貨地點、金流整合
- **特色**：以「社區」為單位的面交取貨模式
- **社群**：提供取貨地點給社區團購分享面交

#### 美賣 meimaii
- **定位**：媒合品牌與團購主/網紅的平台
- **功能**：品牌商品上架、團購主選品開團、出貨由品牌方負責
- **特色**：降低團購主的物流負擔，專注在社群推廣

#### 486 團購
- **定位**：大型團購主自建品牌
- **功能**：自建電商平台、獨家選品、開箱推薦
- **特色**：從個人團購主發展為完整企業

#### 團購表單 groupbuyforms
- **定位**：團購收單工具
- **功能**：線上表單收單、統計數量、金流管理

### 1.4 台灣四種常見開團方式

| 方式 | 運作模式 | 成本 | 常用工具 | 優點 | 缺點 |
|------|---------|------|---------|------|------|
| **自行揪團叫貨** | 透過表單收單，統計後叫貨出貨 | 低 | Google 表單、團購表單、1shop | 自主性高 | 事務繁瑣 |
| **品牌合作** | 與品牌合作，導流訂單，品牌出貨 | 低 | 品牌官網團購頁面 | 無需處理物流 | 利潤較低 |
| **團購平台** | 平台負責金流後台，媒合品牌與團購主 | 中 | 愛合購、美賣 | 有平台流量 | 平台抽成 |
| **自建團購商城** | 自行建立電商網站 | 高 | 自建系統 | 完全掌控 | 成本極高 |

### 1.5 餐飲團購的常見模式

#### 節慶團購（最高利潤）
- **年菜團購**：春節前 1-2 個月開團，預購年菜組合
- **端午粽子**：提前 3-4 週收單
- **中秋月餅/烤肉組合**：節慶限定禮盒
- **感恩節 / 聖誕節**：北美特別適用

#### 便當/餐盒團購（穩定收入）
- **辦公室團購**：午餐便當，最低起訂量 10-20 份
- **活動/會議餐盒**：企業活動訂餐
- **週餐計畫**：一週份量的餐食預購

#### 冷凍食品團購（高擴展性）
- **冷凍調理包**：滷肉、紅燒牛肉等可宅配
- **冷凍水餃/包子**：大包裝批量購買
- **醬料/乾貨**：保存期長，運送方便

#### 團購爆款的關鍵要素（來源：《料理．台灣》）
1. **口感品質**：好吃才能產生口碑行銷
2. **方便包裝**：適合運送和保存
3. **量產能力**：能規模化生產
4. **市場時機**：搭配節慶或趨勢（如健康飲食風潮）
5. **價格甜蜜點**：單價可負擔，嘗鮮門檻低

---

## 2. 北美華人社區團購現況

### 2.1 中國社區團購模式（參考案例）

中國社區團購是全球最成熟的團購生態系統，其核心運作模式對 Taiwan Way 具有重要參考價值：

**運作流程：**
```
┌─────────────┐    ┌──────────────┐    ┌─────────────┐
│  團購平台    │───►│  社區團長     │───►│  社區居民    │
│  (供應鏈)   │    │ (WeChat群主) │    │ (群組成員)  │
└─────────────┘    └──────────────┘    └─────────────┘
       │                  │                    │
       │ 每日推送商品      │ 群內分享連結       │ 表單下單+微信支付
       │ 次日批量配送      │ 代收代發          │ 到團長家取貨
       ▼                  ▼                    ▼
┌─────────────────────────────────────────────────────┐
│ 關鍵優勢：省去最後一哩配送成本（降低 20-30%）        │
│ 團長抽成：6-11%（早期可達 10-11%，競爭後降至 6-7%） │
└─────────────────────────────────────────────────────┘
```

**核心特色：**
- 透過 WeChat 群組 + 小程序收單
- 團長每日在群內推送特價商品連結
- 預購模式：今天下單，隔天配送到團長家
- 居民到團長家或指定地點自取
- 價格比超市便宜 20-30%

**規模數據：**
- 2020 年投資總額超過 100 億人民幣（約 13 億美元）
- 2022 年市場規模預估 1,000 億人民幣（約 140 億美元）
- 巨頭參戰：美團、拼多多、阿里巴巴、京東、滴滴

### 2.2 北美華人團購現況

#### 微信群團購（最普遍）

北美華人社區最常見的團購方式是 **微信群接龍**：

**典型場景：**
- 餐廳老闆或家庭廚師在微信群發布菜單
- 群成員回覆「+1」或「接龍」表示訂購
- 手動統計訂單，Zelle/Venmo/微信支付收款
- 客戶到指定地點取貨或送貨上門

**案例（來源：知乎）：**
> 「有的甚至都不做網站，我們這裡有幾個餐館，因為疫情期間沒法營業，就從 Restaurant Depot 裡面訂菜，微信群裡做接龍，老婆管供應鏈和微信客服，老公開車送菜上門。」

**北美微信團購的特點：**
- 以住宅區/學區為社區單位
- 團長通常是全職媽媽或社區活躍人士
- 商品以中式食品、生鮮、家庭用品為主
- 收款方式：Zelle（最常見）、Venmo、微信轉帳
- 取貨方式：團長家自取、指定停車場面交

#### WhatsApp / LINE 接龍群

在加拿大（特別是大多倫多地區），台灣人社區也使用 WhatsApp 和 LINE 進行類似的接龍團購，多為台灣美食（如 Markham 地區的台灣餐廳社群）。

#### Facebook 群組團購

- 許多華人社區有專門的 Facebook 團購群組
- 例：各城市的「華人團購群」、「媽媽團購群」
- 通常以 post + comment 方式收單

### 2.3 北美現有團購解決方案

目前北美 **沒有** 針對華人餐飲的成熟團購平台。現有方案多為通用型電商工具：

| 方案 | 類型 | 適用度 | 缺點 |
|------|------|--------|------|
| 微信群手動接龍 | 社群 | 高（華人熟悉） | 效率低、易出錯 |
| Google Forms | 表單 | 中 | 無金流、無自動統計 |
| Square Online | 電商 | 中 | 無團購特定功能 |
| Shopify | 電商 | 低 | 月費高、過於複雜 |
| Neartail (Google Forms 增強) | 表單+金流 | 中 | 功能有限 |
| Jotform | 表單 | 中 | 免費版限制多 |

---

## 3. 適合小餐廳的團購方案

### 3.1 自建 vs 第三方平台比較

| 面向 | 自建系統 | 第三方平台 | 混合方案（推薦） |
|------|---------|-----------|----------------|
| **前期成本** | 高（$3,000-10,000） | 低（$0-50/月） | 中（$500-2,000） |
| **品牌控制** | 完全掌控 | 受限於平台 | 大部分掌控 |
| **客戶數據** | 完全擁有 | 平台擁有 | 完全擁有 |
| **金流費率** | 2.6-2.9% | 3-5% + 平台抽成 | 2.6-2.9% |
| **開發時間** | 2-4 週 | 即時 | 1-2 週 |
| **維護成本** | 需技術人力 | 平台負責 | 低維護 |
| **團購功能** | 完全客製 | 有限 | 可客製核心功能 |

### 3.2 MVP 功能需求

Taiwan Way 團購系統的最小可行產品（MVP）應包含：

#### 核心功能（Phase 1 - 必要）
1. **團購商品展示頁面**
   - 商品照片、描述、價格
   - 團購截止時間倒數
   - 最低成團人數顯示
   - 即時已訂數量進度條

2. **訂單收集系統**
   - 客戶填寫：姓名、電話、品項、數量
   - 取貨方式選擇（自取 / 配送）
   - 取貨時段選擇

3. **支付整合**
   - Square / Stripe 線上付款
   - 支援 credit card 與 Apple Pay / Google Pay
   - 訂單確認 email / SMS

4. **後台管理**
   - 訂單統計面板
   - 匯出訂單清單（CSV）
   - 開團/關團控制

#### 進階功能（Phase 2 - 加值）
5. **社群分享**
   - 一鍵分享到 WeChat / LINE / Facebook
   - 分享帶有 OG 預覽圖片

6. **會員系統**
   - 回購客戶自動帶入資料
   - 團購歷史紀錄
   - 推薦獎勵機制

7. **通知系統**
   - 成團通知（email + SMS）
   - 取貨提醒
   - 新團購開團通知

8. **多語言支援**
   - 繁體中文 / 英文 雙語

### 3.3 Square 整合方案

Taiwan Way 目前使用 Square POS，團購系統可直接整合 Square API：

**Square 預購功能（內建）：**
- Square Online Plus/Premium 方案支援 Preorder 功能
- 可設定預購日期範圍（24 小時至 365 天）
- 可自訂取貨時段
- 可設定預購截止時間（cutoff date）
- 預購狀態 badge 自動顯示在商品頁面
- 客戶可在結帳時修改取貨日期和時間

**Square API 自建整合：**
```
Square Orders API
├── 建立訂單（CreateOrder）
├── 計算稅額與折扣
├── 處理付款（Payments API）
├── 追蹤訂單進度
└── 更新庫存（Inventory API）

Square Catalog API
├── 動態菜單管理
├── 商品變體（size、flavor）
├── 價格與折扣設定
└── 供應狀態管理
```

**費率：**
- Square Online：2.9% + $0.30 per transaction
- Square API 自建：2.6% + $0.10 per transaction（較優惠）

### 3.4 Stripe 整合方案

**Stripe Payment Links（最簡方案）：**
- 無需寫程式，直接建立收款連結
- 可嵌入 QR Code 分享到社群
- 支援數量限制與截止日期
- 費率：2.9% + $0.30 per transaction

**Stripe API 自建：**
- Checkout Session：建立結帳頁面
- Payment Intents API：處理付款
- Webhooks：訂單狀態回調
- 支援預授權（auth + capture later）

### 3.5 社群媒體團購工作流

Taiwan Way 最可能的團購場景是透過社群媒體觸達華人客戶：

#### WeChat 團購工作流（針對中國大陸背景客戶）
```
┌────────────────────────────────────────────────┐
│ 1. 在 WeChat 群/朋友圈發布團購圖文              │
│    (商品照片 + 價格 + 截止日期 + 訂購連結)       │
│                      ▼                          │
│ 2. 客戶點擊連結 → 進入 Taiwan Way 團購頁面      │
│    (手機友善的 Next.js 頁面)                     │
│                      ▼                          │
│ 3. 選擇品項 → 填寫資料 → Square/Stripe 付款     │
│                      ▼                          │
│ 4. 收到確認 email/SMS                           │
│                      ▼                          │
│ 5. 截止日到 → 餐廳統計訂單 → 備餐              │
│                      ▼                          │
│ 6. 客戶到店取貨 / 安排配送                      │
└────────────────────────────────────────────────┘
```

#### LINE 團購工作流（針對台灣背景客戶）
```
┌────────────────────────────────────────────────┐
│ 1. LINE 官方帳號推播團購訊息                     │
│    (Rich Menu + 圖文訊息)                       │
│                      ▼                          │
│ 2. 客戶點擊 → LIFF (LINE Front-end Framework)   │
│    或外部連結 → Taiwan Way 團購頁面              │
│                      ▼                          │
│ 3. 選擇品項 → 填寫資料 → 付款                  │
│                      ▼                          │
│ 4. LINE 通知訂單確認                            │
│                      ▼                          │
│ 5. LINE 推播取貨提醒                            │
└────────────────────────────────────────────────┘
```

#### Facebook 團購工作流
```
┌────────────────────────────────────────────────┐
│ 1. Facebook 粉專/社團發布團購貼文                │
│    (輪播圖片 + CTA 按鈕)                        │
│                      ▼                          │
│ 2. 客戶點擊連結 → Taiwan Way 團購頁面           │
│                      ▼                          │
│ 3. 標準購買流程                                 │
│                      ▼                          │
│ 4. Facebook Messenger 通知確認                  │
└────────────────────────────────────────────────┘
```

---

## 4. 北美可行方案推薦

### 4.1 方案一：零成本啟動方案（Phase 0 — 驗證需求）

**適用時機**：立即開始，驗證市場需求
**投入成本**：$0
**所需時間**：1 天

**工具組合：**
- **收單**：Google Forms（免費）
- **統計**：Google Sheets（自動連接 Forms）
- **收款**：Square Payment Link 或 Stripe Payment Link
- **通知**：手動 email / 社群群發
- **社群**：WeChat 群 + Facebook 粉專

**工作流：**
1. 建立 Google Form，包含：品項選擇、數量、姓名、電話、取貨時段
2. 建立對應的 Square/Stripe Payment Link
3. 在 WeChat 群、Facebook 發布團購圖文 + Form 連結
4. 客戶填單後，手動傳送 Payment Link 收款
5. Google Sheet 統計訂單，列印備餐

**優點**：
- 零成本驗證需求
- 1 天內即可上線
- 熟悉客戶行為後再決定是否投資開發

**缺點**：
- 手動流程多、效率低
- 填單和付款分離，容易掉單
- 無法自動化通知

**建議驗證指標**：
- 第一次團購能收到 20+ 筆訂單即表示有需求
- 客戶回購率 > 30% 表示值得投資系統

### 4.2 方案二：低成本方案（Phase 1 — 快速上線）

**適用時機**：驗證需求後，需要提升效率
**投入成本**：$0-39/月
**所需時間**：2-3 天

#### 選項 A：Square Online 預購功能

**設定步驟：**
1. 升級 Square Online Plus（$29/月）或 Premium（$79/月）
2. 在 Square Dashboard → Items → Item Library 建立團購商品
3. 啟用「Sell as preorder」功能
4. 設定預購日期範圍與取貨時段
5. 設定預購截止時間（cutoff date）
6. 在 Square Online 網站建立團購專區頁面
7. 分享連結到社群

**優點**：
- 與現有 Square POS 完全整合
- 訂單直接顯示在 POS 和 KDS
- 內建取貨/配送管理
- 自動庫存追蹤

**缺點**：
- 無團購特定功能（進度條、成團機制）
- 月費增加
- 頁面客製化有限

#### 選項 B：Neartail + Google Forms

**設定步驟：**
1. 使用 Neartail 模板建立訂購表單
2. 整合 Stripe/PayPal 收款
3. 自動同步到 Google Sheets
4. 訂單確認 email 自動發送

**費率**：Neartail 免費版（基本功能）+ Stripe 2.9%

### 4.3 方案三：中期方案（Phase 2 — 自建團購模組）

**適用時機**：團購營收穩定，需要專業化
**投入成本**：$2,000-5,000（一次性開發）
**所需時間**：2-4 週

**技術架構：Next.js + Supabase + Square API**

```
┌─────────────────────────────────────────────────────┐
│                    前端 (Next.js)                     │
│  ┌───────────┐  ┌──────────┐  ┌───────────────────┐ │
│  │ 團購商品頁 │  │ 購物車   │  │ 結帳 (Square/     │ │
│  │ (SSR/ISR) │  │ (Client) │  │  Stripe Checkout) │ │
│  └─────┬─────┘  └────┬─────┘  └────────┬──────────┘ │
│        │              │                  │            │
│        ▼              ▼                  ▼            │
│  ┌─────────────────────────────────────────────────┐ │
│  │              API Routes (Next.js)                │ │
│  │  /api/campaigns  /api/orders  /api/payments      │ │
│  └──────────────────────┬──────────────────────────┘ │
└─────────────────────────┼───────────────────────────┘
                          │
          ┌───────────────┼───────────────┐
          ▼               ▼               ▼
   ┌────────────┐  ┌────────────┐  ┌────────────┐
   │  Supabase  │  │ Square API │  │  Resend /  │
   │  Database  │  │ (付款+POS) │  │  Twilio    │
   │  + Auth    │  │            │  │  (通知)    │
   └────────────┘  └────────────┘  └────────────┘
```

**資料庫設計（Supabase）：**

```sql
-- 團購活動 (campaigns)
CREATE TABLE campaigns (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  title TEXT NOT NULL,          -- 團購標題
  description TEXT,              -- 活動描述
  image_url TEXT,                -- 主圖
  start_date TIMESTAMPTZ,        -- 開始日期
  end_date TIMESTAMPTZ,          -- 截止日期
  pickup_date TIMESTAMPTZ,       -- 取貨日期
  pickup_slots JSONB,            -- 取貨時段選項
  min_orders INT DEFAULT 1,      -- 最低成團數量
  max_orders INT,                -- 上限數量
  status TEXT DEFAULT 'draft',   -- draft/active/closed/fulfilled
  created_at TIMESTAMPTZ DEFAULT now()
);

-- 團購商品 (campaign_items)
CREATE TABLE campaign_items (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  campaign_id UUID REFERENCES campaigns(id),
  name TEXT NOT NULL,             -- 品項名稱
  description TEXT,
  price DECIMAL(10,2) NOT NULL,   -- 單價
  image_url TEXT,
  max_quantity INT,               -- 單品上限
  square_item_id TEXT,            -- Square Catalog ID
  sort_order INT DEFAULT 0
);

-- 訂單 (orders)
CREATE TABLE orders (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  campaign_id UUID REFERENCES campaigns(id),
  customer_name TEXT NOT NULL,
  customer_phone TEXT NOT NULL,
  customer_email TEXT,
  pickup_slot TEXT,               -- 選擇的取貨時段
  items JSONB NOT NULL,           -- [{item_id, quantity, price}]
  total DECIMAL(10,2) NOT NULL,
  payment_status TEXT DEFAULT 'pending', -- pending/paid/refunded
  square_order_id TEXT,           -- Square Order ID
  stripe_payment_id TEXT,         -- Stripe Payment ID
  notes TEXT,                     -- 客戶備註
  created_at TIMESTAMPTZ DEFAULT now()
);
```

**核心頁面：**

| 頁面 | 路由 | 功能 |
|------|------|------|
| 團購首頁 | `/group-buy` | 列出所有進行中的團購活動 |
| 團購詳情 | `/group-buy/[id]` | 商品列表、下單、即時進度 |
| 結帳頁面 | `/group-buy/[id]/checkout` | 填寫資料、選擇取貨時段、付款 |
| 訂單確認 | `/group-buy/orders/[id]` | 訂單詳情、取貨資訊 |
| 後台管理 | `/admin/group-buy` | 開團/關團、訂單管理、匯出 |

**即時功能（Supabase Realtime）：**
- 訂單數量即時更新（進度條）
- 成團通知即時推送
- 庫存即時扣減

### 4.4 方案四：長期方案（Phase 3 — 完整團購生態）

**適用時機**：團購成為主要營收來源
**投入成本**：持續迭代
**所需時間**：持續開發

**額外功能：**
- **團長制度**：讓忠實客戶成為「團長」，帶動社區訂單，給予抽成
- **定期團購**：每週固定品項自動開團（如每週四便當團）
- **企業團購**：B2B 批量訂餐服務
- **積分/回饋系統**：消費累積點數，兌換折扣
- **推薦系統**：推薦新客戶獲得獎勵
- **數據分析**：銷售趨勢、熱門品項、客戶行為

### 4.5 法規注意事項（New York）

#### 食品安全法規
- Taiwan Way 作為持有許可的餐廳，進行團購預購銷售 **不需要額外許可**
- 所有食品須在持證廚房（licensed kitchen）製作
- 遵守 NYC Department of Health 的食品安全規範

#### NY Cottage Food Law（不適用，但需了解）
- 紐約州允許家庭廚房生產 **非潛在危害食品**（non-PHF）
- 需向 NY Department of Agriculture 註冊「Home Processor Exemption」
- 限制：只能在紐約州內銷售、須預包裝並標示「Made in a Home Kitchen」
- **Taiwan Way 作為持證餐廳不受此限制**，可銷售所有品項

#### 配送法規
- 餐廳自行配送（self-delivery）：不需額外許可
- 使用第三方配送：須遵守 NYC 第三方配送平台法規
- 冷凍食品配送：須維持適當溫度鏈

#### 稅務
- 紐約州 Sales Tax：8.875%（NYC）
- 食品外帶通常 **免稅**（大多數情況）
- 加熱食品（prepared food）需收稅
- 團購預購的稅務處理與一般銷售相同

#### 預購 / 團購特別注意
- 預收款項：建議使用正式支付處理器（Square/Stripe），保留完整交易紀錄
- 退款政策：須明確列出團購取消/退款條件
- 食品標示：外帶包裝上須標示過敏原資訊

---

## 5. 結論與行動計畫

### 5.1 Taiwan Way 團購可行性評估

| 面向 | 評分 | 說明 |
|------|------|------|
| **市場需求** | ★★★★☆ | 北美華人社區有大量團購需求，特別是節慶食品 |
| **競爭環境** | ★★★★★ | 目前無成熟的華人餐飲團購平台，藍海市場 |
| **技術可行性** | ★★★★★ | 現有技術棧（Next.js + Supabase + Square）完全支援 |
| **運營成本** | ★★★★☆ | 從零成本方案開始，逐步投資 |
| **擴展性** | ★★★★☆ | 可從節慶團購擴展到常態性團購 |

### 5.2 建議行動計畫

#### 第一步：驗證（第 1-2 週）
- [ ] 選擇 1-2 個節慶品項（如端午粽子、特色便當組合）
- [ ] 建立 Google Form + Square Payment Link
- [ ] 在 WeChat 群、Facebook 粉專發布團購資訊
- [ ] 目標：收到 20+ 筆訂單
- [ ] 記錄客戶回饋與痛點

#### 第二步：優化（第 3-4 週）
- [ ] 根據驗證結果決定是否啟用 Square Online 預購功能
- [ ] 建立固定的團購節奏（如每月 1-2 次）
- [ ] 建立 WeChat 群 / LINE 官方帳號作為團購通知渠道
- [ ] 收集客戶 email 建立通知名單

#### 第三步：系統化（第 2-3 個月）
- [ ] 在 Taiwan Way 網站中新增 `/group-buy` 團購模組
- [ ] 整合 Square API 實現自動化訂單管理
- [ ] 實作即時訂單進度（Supabase Realtime）
- [ ] 新增 email/SMS 自動通知

#### 第四步：擴展（第 4-6 個月）
- [ ] 推出常態性週團購（每週固定品項）
- [ ] 建立企業團購 B2B 服務
- [ ] 發展團長制度，讓忠實客戶幫助推廣
- [ ] 數據分析優化品項與定價

### 5.3 預估 ROI

| 場景 | 月訂單數 | 平均客單價 | 月營收增量 | 備註 |
|------|---------|-----------|-----------|------|
| 節慶團購（年菜） | 50-100 | $80-150 | $4,000-15,000 | 春節、感恩節等 |
| 月度團購（便當組合） | 30-60 | $30-50 | $900-3,000 | 每月 1-2 次 |
| 週團購（常態品項） | 20-40/週 | $20-35 | $1,600-5,600 | 穩定收入 |
| 企業團購 | 5-10 | $200-500 | $1,000-5,000 | 高客單價 |

**保守估計**：團購功能可為 Taiwan Way 帶來每月 **$2,000-8,000** 的額外營收。

### 5.4 Taiwan Way 適合的團購品項建議

| 品項類型 | 具體建議 | 團購頻率 | 預估單價 |
|---------|---------|---------|---------|
| **節慶年菜** | 年菜套餐、佛跳牆、滷味拼盤 | 年 2-3 次 | $80-150/組 |
| **節慶粽子** | 肉粽、鹼粽、粽子禮盒 | 端午節 | $30-60/盒 |
| **中秋禮盒** | 月餅、蛋黃酥、鳳梨酥 | 中秋節 | $40-80/盒 |
| **便當組合** | 5 入便當組合、10 入辦公室套餐 | 每月 | $35-70/組 |
| **冷凍食品** | 水餃、包子、蔥油餅、蛋餅皮 | 每月 | $15-30/包 |
| **醬料乾貨** | 辣椒醬、滷包、肉鬆 | 每季 | $10-25/罐 |
| **派對套餐** | 10-20 人份台灣小吃拼盤 | 隨時可訂 | $150-300/組 |

---

## 資料來源

1. Portaly Blog —「2025 年新手團購主、團媽必看：團購方式、團購平台、揪團工具總整理」https://portaly.cc/blog/groupbuying
2. Cherubic Ventures —「What is community group buying and why is it trending in China?」https://cherubic.com/blog/community-group-buying/
3. TechNode —「Friendly neighbors drive China's community group-buying craze」https://technode.com/2021/01/27/friendly-neighbors-are-key-to-chinas-group-buying-craze/
4. Coresight Research —「Community Group Buying: China's New Group Shopping Model Leveraging WeChat Mini Programs」https://coresight.com/research/community-group-buying-chinas-new-group-shopping-model-leveraging-wechat-mini-programs/
5. 料理．台灣 —「要打造一款暢銷團購食品該注意哪些事？」https://ryoritaiwan.fcdc.org.tw/columns/7957
6. Square Help Center —「Set up items for online preordering」https://squareup.com/help/us/en/article/8285-sell-items-as-preorders-with-square-online
7. Square Developer —「Orders API」https://developer.squareup.com/docs/orders-api/what-it-does
8. Square Developer —「Order-Ahead Application Use Case」https://developer.squareup.com/docs/orders-api/order-ahead-usecase
9. Stripe Docs —「Payment Links」https://stripe.com/payments/payment-links
10. Stripe Support —「Accepting payments for pre-orders」https://support.stripe.com/questions/accepting-payments-for-pre-orders
11. NY Department of Agriculture —「Home Processing」https://agriculture.ny.gov/food-safety/home-processing
12. 知乎 —「手把手教你如何在美國創業」https://zhuanlan.zhihu.com/p/266162572
