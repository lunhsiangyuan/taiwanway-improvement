# TaiwanWay WCAG 2.1 AA 無障礙審計報告

**審計日期**：2026-03-18
**審計範圍**：https://taiwanwayny.com 全站（/, /menu, /about, /contact）
**標準**：WCAG 2.1 Level AA
**技術棧**：Next.js (React), Tailwind CSS, Radix UI

---

## 嚴重度定義

| 等級 | 說明 |
|------|------|
| **P0 嚴重** | 完全阻擋特定使用者群體使用核心功能 |
| **P1 重大** | 顯著影響無障礙體驗，需優先修復 |
| **P2 中等** | 部分影響，有替代方式可達成目標 |
| **P3 輕微** | 最佳實踐建議，非阻擋性問題 |

---

## 1. 色彩對比度（WCAG 1.4.3 / 1.4.11）

### 1.1 金棕色系統性不達標

| 色彩組合 | 對比度 | AA 標準文字 | AA 大字 | 嚴重度 |
|----------|--------|-------------|---------|--------|
| 金色 `hsl(44,80%,40%)` 在米白 `#FAF7F2` 上 | **2.90:1** | FAIL (需 4.5:1) | FAIL (需 3.0:1) | **P0** |
| 白色在金色按鈕 `hsl(44,80%,40%)` 上 | **3.10:1** | FAIL | PASS | **P1** |
| `white/50` Cookie 文字在 `#2D1810` 上 | **4.20:1** | FAIL | PASS | **P1** |
| `white/40` 菜單描述在 `#2D1810` 上 | **2.93:1** | FAIL | FAIL | **P0** |
| `white/30` 英文名稱在 `#2D1810` 上 | **1.96:1** | FAIL | FAIL | **P0** |
| `white/25` 菜單英文在 `#2D1810` 上 | **1.60:1** | FAIL | FAIL | **P0** |
| `white/30` 公休日文字在 `#1A0F0A` footer 上 | **2.22:1** | FAIL | FAIL | **P1** |

**違反**：WCAG 1.4.3 (Contrast Minimum)、WCAG 1.4.11 (Non-text Contrast)

**影響的元件**：
- 首頁「正宗臺灣料理」小標題（金色在米白背景）
- 「我們的故事」section 標題上的裝飾線
- 「招牌料理與飲品」小標題
- 所有金色 CTA 按鈕上的白色文字（「瀏覽菜單」「查看完整菜單」「全部接受」「Get Directions」）
- /menu 頁所有英文品名（`white/25`、`white/30`）
- /menu 頁所有商品描述（`white/40`）
- Cookie Consent Banner 說明文字
- Footer 公休日文字

**達標的色彩組合**（供參考）：

| 色彩組合 | 對比度 | 結果 |
|----------|--------|------|
| `#2D1810` 在 `#FAF7F2` 上 | **15.72:1** | PASS AAA |
| `hsl(17,20%,40%)` 在 `#FAF7F2` 上（故事文字） | **5.60:1** | PASS AA |
| `hsl(44,80%,60%)` 在 `#2D1810` 上（hover 金色） | **9.64:1** | PASS AAA |
| `white/70` 在 `#2D1810` 上 | **7.93:1** | PASS AAA |
| 白色在 `black/80` overlay 上（Hero 標題） | **12.63:1** | PASS AAA |

### 1.2 Hero 區域白色文字

- **P2** | WCAG 1.4.3
- Hero 主標題 `TaiwanWay`（白色）覆蓋在深色漸層 `from-black/80 via-black/50 to-black/30` 上
- 漸層底部 `black/80`（約 `#333`）對比度 12.63:1 -- PASS
- 但漸層頂部 `black/30` 區域白色文字對比可能低於 4.5:1
- `white/70` 副文字在漸層較淺區域可能不達標
- **建議**：確保漸層遮罩最低不透明度 >= 60%

### 1.3 修復建議

```
問題色                  建議替代色              新對比度
─────────────────────────────────────────────────────
hsl(44,80%,40%)        hsl(44,80%,28%)        ~4.8:1 在 #FAF7F2 上
  在 #FAF7F2 上         或 #8B6914

白色在金色按鈕上        改用深色文字 #2D1810     ~5.4:1
                       或加深按鈕到 hsl(44,80%,30%)

white/40 描述文字       提升至 white/60          ~4.5:1
white/30 英文名稱       提升至 white/55          ~3.5:1 (大字)
white/25 英文名稱       提升至 white/55          同上
```

---

## 2. 鍵盤導航（WCAG 2.1.1 / 2.4.3 / 2.4.7）

### 2.1 缺少 Skip Navigation 連結

- **P1** | WCAG 2.4.1 (Bypass Blocks)
- 整站無 `skip-to-content` 或 `skip-to-main` 連結
- 鍵盤使用者每次換頁都需 Tab 過整個導航列
- **修復**：在 `<body>` 第一個子元素加入：
  ```html
  <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:top-4 focus:left-4 focus:z-[9999] focus:bg-white focus:px-4 focus:py-2 focus:rounded">
    跳至主要內容
  </a>
  ```

### 2.2 漢堡選單缺少 aria-label

- **P1** | WCAG 4.1.2 (Name, Role, Value)
- 行動版漢堡按鈕 HTML：
  ```html
  <button type="button" aria-haspopup="dialog" aria-expanded="false"
          aria-controls="radix-_R_kb5b_" data-state="closed">
    <svg class="lucide lucide-menu">...</svg>
  </button>
  ```
- 有 `aria-haspopup` 和 `aria-expanded`（良好），但**缺少 `aria-label`**
- 螢幕閱讀器只會讀到「button」，不知道功能
- **修復**：加入 `aria-label="開啟導航選單"`

### 2.3 語言切換按鈕缺少 aria-label

- **P2** | WCAG 4.1.2
- 桌面版和行動版語言切換按鈕都只有 `aria-haspopup="menu"`，無 `aria-label`
- 桌面版按鈕內有「中文」文字（尚可），但行動版只有地球 icon
- **修復**：行動版加入 `aria-label="切換語言"`

### 2.4 焦點指示器可見性

- **P2** | WCAG 2.4.7 (Focus Visible)
- 使用 Tailwind 的 `focus-visible:outline-none focus-visible:ring-1 focus-visible:ring-ring`
- `ring-ring` 為 CSS variable，需確認在深色背景上是否清晰可見
- Hero 區域白色按鈕的焦點 ring 在深色背景上可能不明顯
- **建議**：改用 `focus-visible:ring-2 focus-visible:ring-[hsl(44,80%,60%)]` 確保高對比焦點

### 2.5 Cookie Consent Banner 鍵盤操作

- **P1** | WCAG 2.1.1 (Keyboard)
- Banner 使用 `<button>` 元素（良好，可鍵盤觸發）
- 但 Banner 固定在頁面底部（`fixed bottom-0`），**沒有焦點陷阱（focus trap）**
- 首次訪問時，Banner 不會自動獲得焦點，使用者可能 Tab 到頁面底部才發現
- 「管理 Cookies」展開後的內容不明（需確認展開內容是否也可鍵盤操作）
- **建議**：
  - Cookie Banner 出現時，自動 focus 到 Banner
  - 加入 `role="dialog"` 和 `aria-label="Cookie 偏好設定"`

### 2.6 菜單頁面分頁器

- **P2** | WCAG 2.1.1
- /menu 頁底部分頁指示器有 `aria-label="Go to page N"`（良好）
- 但前一頁/下一頁按鈕 `disabled` 狀態使用 `disabled:opacity-20`，對比度極低
- **建議**：disabled 按鈕至少 `opacity-40`

---

## 3. 螢幕閱讀器相容性（WCAG 1.1.1 / 1.3.1 / 3.1.1）

### 3.1 語言屬性設定

- **P1** | WCAG 3.1.1 (Language of Page)
- `<html lang="zh">` -- 設為中文（部分達標）
- **問題**：應使用更精確的 `lang="zh-TW"`（繁體中文）而非泛用 `zh`
- 網站包含大量英文內容（品名、按鈕文字「Order Online」「Get Directions」「Call Us」），缺少 `lang="en"` 標註
- **違反**：WCAG 3.1.2 (Language of Parts) -- 英文區段未標註語言
- **修復**：
  ```html
  <html lang="zh-TW">
  <!-- 英文內容加入 -->
  <span lang="en">Signature Bubble Tea</span>
  ```

### 3.2 圖片替代文字

**達標的圖片**：
- Hero 背景：`alt="TaiwanWay authentic Taiwanese cuisine"` -- PASS
- 故事 section：`alt="溫馨的餐廳內部"`、`alt="手工製麵"` -- PASS
- 菜單商品：`alt="珍珠奶茶"`、`alt="牛肉麵"` 等 -- PASS
- /menu 頁所有產品圖片：`alt="黑糖珍珠鮮奶"`、`alt="招牌珍珠奶茶（熱）"` 等 -- PASS
- /about 頁頭圖：`alt="Taiwanway Store Front with Cherry Blossoms"` -- PASS

**有問題的圖片**：
- **P1** | WCAG 1.1.1
- 首頁地圖嵌入的靜態圖片：`alt=""` -- 空替代文字
- /contact 頁地圖 tile 圖片：`alt="" role="presentation"` -- 裝飾性圖片處理正確，但地圖本身缺少文字替代
- **建議**：地圖 iframe 加入 `title="TaiwanWay 餐廳位置地圖 - 26 South St, Middletown, NY 10940"`

### 3.3 標題層級結構

**首頁 (/)**：
```
H1: TaiwanWay                    -- OK
H2: 我們的故事                    -- OK
H2: 經典推薦                      -- OK
  H3: 珍珠奶茶                    -- OK
  H3: 牛肉麵                      -- OK
  H3: 滷肉飯                      -- OK
  H3: 鳳梨酥                      -- OK
  H3: 烏龍茶                      -- OK
H2: 來店用餐                      -- OK
```
結論：首頁標題層級正確，無跳級。

**/menu 頁**：
```
H2: 招牌推薦                      -- 缺少 H1！
  H3: 招牌珍珠奶茶                -- OK
  H3: 紅燒牛肉麵                  -- OK
  H3: 古早味滷肉飯                -- OK
H2: 珍珠奶茶系列（卡片視圖區）     -- OK
  H3: 黑糖珍珠鮮奶                -- OK
  ...
H2: 奶茶系列                      -- OK
H2: 綠茶系列                      -- OK
H2: 檸檬飲品                      -- OK
H2: 甜點                          -- OK
```
- **P1** | WCAG 1.3.1 (Info and Relationships)
- /menu 頁**缺少 H1 標題**
- **修復**：在頁面頂部加入視覺隱藏的 H1 或改現有結構

**/about 頁**：
```
H1: 關於我們                      -- OK
```
結論：只有一個 H1，結構正確但單薄。

**/contact 頁**：
```
H2: 與我們聯繫                    -- 缺少 H1！
  H3: 營業時間                    -- OK
  H3: 地址                        -- OK
  H3: 電話                        -- OK
  H3: 來找我們                    -- OK
```
- **P1** | WCAG 1.3.1
- /contact 頁**缺少 H1 標題**

### 3.4 ARIA 標籤

**已有的 ARIA**：
- 社群連結有 `aria-label`：`aria-label="Instagram"`、`aria-label="Facebook"` -- PASS
- 漢堡選單有 `aria-haspopup="dialog"`、`aria-expanded="false"`、`aria-controls` -- 部分 PASS
- 語言選擇器有 `aria-haspopup="menu"` -- 部分 PASS
- 分頁按鈕有 `aria-label="Go to page N"` -- PASS
- Next.js Route Announcer 有 `aria-live="assertive"` -- PASS

**缺失的 ARIA**：
- **P1** | 漢堡選單按鈕缺少 `aria-label`（見 2.2）
- **P2** | 行動版語言切換缺少 `aria-label`（見 2.3）
- **P2** | 菜單分類按鈕缺少 `role="tablist"` / `role="tab"`（見 4.1）
- **P2** | Cookie Banner 缺少 `role="dialog"` 和 `aria-label`

### 3.5 頁面標題

- **P2** | WCAG 2.4.2 (Page Titled)
- 所有四個頁面使用相同的 `<title>Taiwanway | Authentic Taiwanese Cuisine</title>`
- 無法區分不同頁面
- **修復**：每頁設定獨特標題，例如：
  - `/menu`: `菜單 | TaiwanWay 臺灣味`
  - `/about`: `關於我們 | TaiwanWay 臺灣味`
  - `/contact`: `聯絡我們 | TaiwanWay 臺灣味`

### 3.6 表單 label 關聯

- 網站目前無表單元素（無搜尋框、無聯絡表單），此項不適用。

---

## 4. 互動元素（WCAG 4.1.2 / 1.3.1）

### 4.1 菜單分類標籤缺少 Tab 語意

- **P1** | WCAG 4.1.2 (Name, Role, Value)
- /menu 頁頂部分類按鈕（招牌推薦、台灣紅茶、無咖啡因...）：
  ```html
  <button class="... bg-[hsl(44,80%,40%)] text-white">招牌推薦</button>
  <button class="... text-white/50">台灣紅茶</button>
  ```
- 使用純 `<button>` 但功能為 Tab 切換
- **缺少**：`role="tablist"` 容器、`role="tab"` 按鈕、`aria-selected`、`role="tabpanel"` 對應內容
- 螢幕閱讀器無法理解這是標籤切換介面
- **修復**：
  ```html
  <div role="tablist" aria-label="菜單分類">
    <button role="tab" aria-selected="true" aria-controls="panel-featured">招牌推薦</button>
    <button role="tab" aria-selected="false" aria-controls="panel-black-tea">台灣紅茶</button>
  </div>
  <div role="tabpanel" id="panel-featured" aria-labelledby="tab-featured">...</div>
  ```

### 4.2 卡片視圖也有類似問題

- /menu 頁下方卡片視圖區域也有分類按鈕（珍珠奶茶系列、奶茶系列...），同樣缺少 tab 語意
- 視圖切換按鈕（格子/列表圖示）缺少 `aria-label`
  ```html
  <button class="..."><svg>格子圖示</svg></button>   <!-- 缺少 aria-label -->
  <button class="..."><svg>列表圖示</svg></button>   <!-- 缺少 aria-label -->
  ```
- **修復**：加入 `aria-label="格狀顯示"` / `aria-label="列表顯示"` 及 `aria-pressed`

### 4.3 地圖嵌入替代文字

- **P1** | WCAG 1.1.1 / 4.1.2
- 首頁和 /contact 頁的 Google Maps iframe 被 Firecrawl 渲染為 `data-original-tag="iframe"`
- 首頁 iframe 有 `title="TaiwanWay Restaurant Location"` -- 部分 PASS
- /contact 頁 iframe 無明確 title
- 兩個地圖都沒有提供非視覺替代（如純文字地址描述）
- **建議**：在 iframe 之前加入 `sr-only` 文字描述位置

### 4.4 社群連結

- **PASS** | WCAG 4.1.2
- Footer 社群連結已有 `aria-label`：
  - `aria-label="Instagram"`
  - `aria-label="Facebook"`
- 且有 `target="_blank" rel="noopener noreferrer"`

### 4.5 電話號碼

- **PASS** |
- 使用正確的 `tel:` 連結：`<a href="tel:845-381-1002">`
- 出現在首頁聯絡區、/contact 頁、Footer（共 3 處）

### 4.6 Email 連結

- **P2** |
- 首頁使用 `<a href="mailto:usamyheish@gmail.com">` -- PASS
- 但 /contact 頁 email **不是連結**，只是純文字 `<p class="text-muted-foreground">usamyheish@gmail.com</p>`
- **修復**：改為 `<a href="mailto:usamyheish@gmail.com">`

### 4.7 「Order Online」外部連結

- **P3** | WCAG 4.1.2
- 使用 `target="_blank" rel="noopener noreferrer"` -- 安全性 PASS
- 但缺少視覺或 ARIA 指示這是外部連結
- **建議**：加入 `aria-label="Order Online (在新視窗開啟)"` 或外部連結圖示

---

## 5. 行動裝置無障礙（WCAG 2.5.5 / 1.4.4）

### 5.1 觸控目標尺寸

- **P2** | WCAG 2.5.5 (Target Size - Enhanced: 44x44px) / 2.5.8 (Target Size Minimum: 24x24px)

| 元件 | 估計尺寸 | 結果 |
|------|----------|------|
| 導航列漢堡按鈕 | `h-9 w-9` = 36x36px | **FAIL** (< 44px) |
| 語言切換按鈕（行動版） | `h-9 w-9` = 36x36px | **FAIL** (< 44px) |
| CTA 按鈕（瀏覽菜單等） | `px-8 py-3.5` ~160x44px | PASS |
| 菜單分類按鈕 | `px-4 py-2` ~80x36px | **FAIL** 高度不足 |
| 分頁圓點（Page dots） | `w-2 h-2` = 8x8px | **FAIL** 嚴重不足 |
| Footer 社群圖示 | `w-5 h-5` = 20x20px（含間距約 40px） | **FAIL** |
| 電話/Email 連結 | 文字連結，高度約 24px | 邊界 |
| Cookie 「全部接受」按鈕 | `px-5 py-2` ~100x36px | **FAIL** 高度不足 |

- 分頁圓點 `w-2 h-2`（8x8px）尤其嚴重，幾乎無法觸控
- **修復**：
  - 所有互動元素最小 `min-h-[44px] min-w-[44px]`
  - 分頁圓點加大到至少 `w-6 h-6` 或使用更大的觸控區域（padding）
  - 導航按鈕改為 `h-11 w-11`（44x44px）

### 5.2 文字放大相容性

- **P2** | WCAG 1.4.4 (Resize Text)
- 使用 Tailwind 的 `text-sm`、`text-xs`、`text-lg` 等相對單位
- 大部分文字使用 rem 單位（Tailwind 預設），理論上可隨瀏覽器設定放大
- **潛在問題**：
  - 菜單分類列 `overflow-x-auto` 可能在放大後截斷
  - Hero 區域 `text-7xl md:text-8xl lg:text-9xl` 在 200% 放大後可能溢出
  - Cookie Banner 固定在底部，放大後可能佔據過多螢幕空間
- **需要實際測試確認**

### 5.3 viewport meta

- `<meta name="viewport" content="width=device-width, initial-scale=1">`
- 未設定 `maximum-scale=1` 或 `user-scalable=no` -- **PASS**
- 使用者可自由縮放

---

## 6. 其他無障礙問題

### 6.1 `<meta>` description 語言不一致

- **P3** | WCAG 3.1.1
- HTML lang 為 `zh`，但 `<meta name="description">` 為全英文：
  `"Authentic Taiwanese beef noodles, braised pork rice, pineapple cakes and bubble tea in New York"`
- **建議**：提供中英雙語 description 或改為繁體中文

### 6.2 頁面標題語言不一致

- **P3** | WCAG 3.1.1
- `<title>Taiwanway | Authentic Taiwanese Cuisine</title>` 為英文
- 但頁面內容為中文
- **建議**：`<title>TaiwanWay 臺灣味 | 道地臺灣料理</title>`

### 6.3 動畫與動態效果

- **P3** | WCAG 2.3.3 (Animation from Interactions)
- 首頁有多處 CSS 動畫：`animate-fade-in-up`、`animate-bounce`（scroll 指示）
- 未提供 `prefers-reduced-motion` media query 適配
- **建議**：加入：
  ```css
  @media (prefers-reduced-motion: reduce) {
    .animate-fade-in-up, .animate-bounce { animation: none !important; }
  }
  ```

### 6.4 Scroll 動畫互動提示

- **P3** | 首頁底部的 `Scroll` 文字 + 箭頭指示使用 `animate-bounce`
- 純裝飾性，對螢幕閱讀器無意義但也不會造成干擾

### 6.5 body overflow:hidden

- **P3** | 首頁和 /contact 頁 `<body style="overflow: hidden;">`
- 這可能阻止鍵盤使用者滾動頁面（如果 JS 未正確處理）
- 需確認這是 SSR 初始狀態，JS hydration 後是否移除

---

## 統計摘要

| 嚴重度 | 數量 | 主要類別 |
|--------|------|----------|
| **P0 嚴重** | 4 | 色彩對比（金色系、低透明度文字） |
| **P1 重大** | 9 | Skip link、aria-label、標題層級、Tab 語意、地圖替代、Cookie banner |
| **P2 中等** | 9 | 焦點指示器、語言切換、觸控目標、email 連結、頁面標題 |
| **P3 輕微** | 6 | 動畫、meta 語言、外部連結提示 |
| **總計** | **28** | |

---

## 優先修復路線圖

### Phase 1（立即修復，1-2 天）-- 解決 P0 + 核心 P1

1. **色彩對比修復**
   - 金色文字在米白背景：改為 `hsl(44,80%,28%)` 或 `#8B6914`
   - 金色按鈕上的白色文字：改用深色文字 `#2D1810`
   - 菜單描述 `white/40` → `white/60`
   - 英文名稱 `white/30` 和 `white/25` → `white/55`
   - Cookie 文字 `white/50` → `white/60`

2. **加入 Skip Navigation 連結**

3. **漢堡選單加入 aria-label**

4. **補齊 H1 標題**（/menu、/contact）

### Phase 2（一週內）-- 解決剩餘 P1 + P2

5. **菜單分類加入 Tab 語意**（`role="tablist"` / `role="tab"`）
6. **Cookie Banner 加入 `role="dialog"` + 焦點管理**
7. **頁面標題差異化**
8. **觸控目標尺寸調整**（漢堡按鈕、分頁圓點、分類按鈕）
9. **`lang="zh-TW"` + 英文區段 `lang="en"`**
10. **地圖嵌入加入 title 和替代文字**

### Phase 3（兩週內）-- P3 最佳實踐

11. **`prefers-reduced-motion` 支援**
12. **meta description 中文化**
13. **外部連結提示**
14. **視圖切換按鈕 aria-label**

---

*審計工具：HTML 原始碼靜態分析 + 色彩對比度數學計算*
*建議後續搭配自動化工具（axe-core、Lighthouse）及人工螢幕閱讀器測試（VoiceOver + Safari）進行動態驗證*
