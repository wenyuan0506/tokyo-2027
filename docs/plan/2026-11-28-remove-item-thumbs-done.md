# remove-item-thumbs（移除行程項目右側小圖）

- 建立日期：2026-11-28
- 目前狀態：完成
- 相關分支 / Issue：main

## 背景與目標
`index.html` 行程時間軸中，有 `places` 的項目右側會顯示一個 56×56 圓角方形小圖（`.thumb`，例如晚餐的碗公圖示），由 `thumbHtml(ps[0])` 產生（約第 593 行）。使用者要求「取消行程右側小圖」：所有項目都不再顯示這個小圖，文字欄位改為佔滿整列寬度。

## 範圍
- 要做：
  - 移除 `renderDay` 中 `${ps.length?thumbHtml(ps[0]):''}` 輸出。
  - 刪除只供小圖使用、移除後變成無用的程式碼：`thumbHtml` 函式（約第 540 行）、`ICON` 物件（約第 517–539 行，**先確認全檔無其他引用**）、`.thumb` 與 `.thumb svg` CSS（約第 147–148 行）、手機 media query 內的 `.thumb` 規則（約第 260 行）。
  - `sw.js` 快取版本升一版（若 timeline-jst-progress 計畫先完成則 `v6`→`v7`，否則 `v5`→`v6`；以實作時檔案現值 +1）。
- 不做：
  - 不改地點卡 `.addr`（含地圖連結）、標籤、備註、頁首每日插圖（`ART`）。
  - `.row`／`.main` 版面結構保留（只剩一個子元素仍正常）。

## 實作步驟（Cursor 做完一項打勾一項）
- [x] 1. `renderDay` 中刪除 `${ps.length?thumbHtml(ps[0]):''}`（保留其前後的 `</div>` 結構不變）。
- [x] 2. 全檔搜尋 `ICON`、`thumbHtml`，確認無其他引用後刪除 `const ICON = {…};` 與 `function thumbHtml(…){…}`；若有其他引用則保留 `ICON`，並在實作回報註明。
- [x] 3. 刪除 CSS `.thumb{…}`、`.thumb svg{…}` 與 media query 內 `.thumb{…}`。
- [x] 4. `sw.js` 第 1 行快取版本號 +1。

## 影響檔案
| 檔案 | 改動說明 |
|---|---|
| `index.html` | 移除小圖輸出、`ICON`、`thumbHtml`、`.thumb` CSS |
| `sw.js` | 快取版本 +1 |

## 風險與注意事項
- 與 `2026-11-28-timeline-jst-progress` 計畫同樣修改 `renderDay`，兩者**依序**派工，不可同時改。
- 刪除 `ICON` 前務必確認無其他使用處，否則會 ReferenceError。

## 驗收條件（Claude 驗完一項打勾一項）
- [x] 所有日期分頁的時間軸都沒有 `.thumb` 元素（瀏覽器 `document.querySelectorAll('.thumb').length===0` 逐日檢查）。
- [x] 文字欄位佔滿寬度、地點卡與標籤顯示正常，console 無錯誤。
- [x] `ICON`、`thumbHtml`、`.thumb` 不再出現在 `index.html`（或有註明保留理由）。
- [x] `sw.js` 快取版本已 +1；diff 不含範圍外改動。

## 給 Cursor 的指示
模型：composer-2.5（Claude 以 Cursor CLI 派工）

只改 `index.html` 上述位置與 `sw.js` 第 1 行。不要動 `.addr`、`ART`、`DAYS` 資料、其他 CSS，不要 git commit。每完成一項打勾，完成後填寫「實作回報」。

## 實作回報（Cursor 填寫）
- 改動檔案：`index.html`、`sw.js`
- 說明：
  - `renderDay` 時間軸項目之 `.row` 內僅保留 `.main`，不再輸出小圖 HTML。
  - 全檔搜尋確認 `ICON`、`thumbHtml` 僅用於縮圖；已刪除註解、`const ICON = {…}` 與 `function thumbHtml`。
  - 已刪除一般樣式 `.thumb`、`.thumb svg`，以及 `@media (max-width: 420px)` 內的 `.thumb` 規則。
  - `sw.js` 快取由 `tokyo-2027-v5` 升至 `tokyo-2027-v6`（實作時原值為 v5，timeline-jst-progress 尚未升版）。
- 待注意：
  - 若使用者已註冊舊版 SW，需重新整理或等更新後才會拿到新版 `index.html`。
  - 下一計畫 `timeline-jst-progress` 若再改 `sw.js`，請在 v6 基礎上 +1（v7）。
  - `DAYS` 資料內 `places[].i` 欄位仍保留，僅 UI 不再使用，無執行期影響。

## 檢核結果（Claude 填寫，每輪一節）
### 第 1 輪（Cursor）
**自動檢查**
| 項目 | 結果 | 備註 |
|---|---|---|
| lint / type check / 單元測試 / build | 略過 | 純靜態專案，無 package.json；改以瀏覽器實測：7 天分頁 `.thumb` 皆 0、`typeof ICON==='undefined'`、`.main` 寬度＝`.row` 寬度、console 無錯誤 |

**獨立審核**（審核子代理回報摘要）
- 驗收條件 4 條全 ✅，無必修；`S` 常數仍供 `ART` 使用未誤刪。
- 可忽略：`places[].i` 變成無人讀取的資料；`.row` 的 gap 無作用。
- 計畫問題（建議）：sw 版本寫法「現值 +1」與另一計畫寫死版本號並存；diff 基準未排除先前未 commit 改動。

**主線裁決**（第 1 輪；本輪未通過驗收條件：無）
| 驗收條件 / 問題 | 結果 | 採納 / 駁回理由 |
|---|---|---|
| 驗收條件 1–4 | ✅ | diff 與瀏覽器實測確認 |
| `places[].i` 死資料 | 駁回 | 計畫明定不動 DAYS，資料無害 |
| 計畫版本號寫法 | 採納（記錄） | 本次結果正確，後續計畫統一寫法 |


## 變更紀錄
| 日期 | 狀態 | 說明 |
|---|---|---|
| 2026-11-28 | 待確認 | 建立計畫 |
| 2026-11-28 | 已核准 | 使用者同意兩份計畫派工，順序：先移除小圖再做進度條 |
| 2026-11-28 | 實作中 | 以 Cursor CLI（composer-2.5）派工第 1 輪 |
| 2026-11-28 | 待檢核 | Cursor 第 1 輪完成，瀏覽器實測通過，送獨立審核 |
| 2026-11-28 | 完成 | 獨立審核無必修，主線裁決通過 |
