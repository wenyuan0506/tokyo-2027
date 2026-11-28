# must-dot-yellow（時間軸「必去」節點改回黃色圓點）

- 建立日期：2026-11-28
- 目前狀態：完成
- 相關分支 / Issue：main

## 背景與目標
`index.html` 時間軸中，`must:1` 的項目節點（`.tl li.must::before`，第 122 行）目前用 `clip-path` 畫成黃色五角星，並帶 `box-shadow` 淡黃光暈。使用者希望「必去的星號固定成黃點就好」：節點改為與一般節點相同大小、形狀的**圓點**，只是填色為黃色，不再是星形。

做完後：必去節點 = 14px 圓形、墨色邊框、黃色底；一般節點維持白底圓點；「下一站」（`.now`）維持原本珊瑚色呼吸效果。

## 範圍
- 要做：
  - 改 `.tl li.must::before` 樣式為黃色圓點。
  - `sw.js` 快取版本 `tokyo-2027-v4` → `tokyo-2027-v5`，讓已安裝的 PWA 拿到新 CSS。
- 不做：
  - 不改標籤 `.tag.must`（「★ 必去」文字標籤與圖例維持原樣）。
  - 不改 `.now` 樣式、不改 `<script>` 與行程資料。
  - 不改 manifest、icon。

## 實作步驟（Cursor 做完一項打勾一項）
- [x] 1. `index.html` 第 122 行 `.tl li.must::before` 改為只覆寫底色：`.tl li.must::before{background:var(--yellow)}`（刪除 `width`、`height`、`border-radius:0`、`box-shadow`、`clip-path`，沿用 `.tl li::before` 的 14px 圓形與墨色邊框）。
- [x] 2. `sw.js` 第 1 行 `const CACHE = 'tokyo-2027-v4';` 改為 `'tokyo-2027-v5'`。

## 影響檔案
| 檔案 | 改動說明 |
|---|---|
| `index.html` | `.tl li.must::before` 改為黃色圓點 |
| `sw.js` | 快取版本 v4 → v5 |

## 風險與注意事項
- `.tl li.now::before` 寫在 `.must` 之後，同時是 must + now 的項目仍會顯示珊瑚色（下一站優先）。註：改動前此類節點是被 clip-path 裁掉呼吸光暈的珊瑚色星形，改後為正常顯示光暈的圓點，屬改善（獨立審核指出，主線更正）。
- 不可動到 `.tl li::before` 本身，否則一般節點也會變。

## 驗收條件（Claude 驗完一項打勾一項）
- [x] `.tl li.must::before` 不再含 `clip-path`、`border-radius:0`、`box-shadow`，只設定黃色底色。
- [x] 必去節點在頁面上為與一般節點同尺寸的黃色圓點（瀏覽器實測 computed style：`border-radius: 50%`、`clip-path: none`、背景為 `--yellow`）。
- [x] `.tl li.now::before` 與 `.tag.must` 未被改動。
- [x] `sw.js` 快取版本為 `tokyo-2027-v5`。
- [x] diff 只涉及上述兩個檔案的上述兩行。

## 給 Cursor 的指示
模型：composer-2.5（Claude 以 Cursor CLI 派工）

只改 `index.html` 第 122 行與 `sw.js` 第 1 行，依「實作步驟」執行。不要改其他 CSS、`<script>`、資料、manifest、icon，不要 git commit。完成後打勾並填寫「實作回報」。

## 實作回報（Cursor 填寫）
- 改動檔案：`index.html`（第 122 行）、`sw.js`（第 1 行）
- 說明：`.tl li.must::before` 僅保留 `background:var(--yellow)`，星形相關的 `width`／`height`／`border-radius:0`／`box-shadow`／`clip-path` 已移除，必去節點沿用 `.tl li::before` 的 14px 圓點與墨色邊框。Service Worker 快取名 `tokyo-2027-v4` 已改為 `tokyo-2027-v5`。
- 待注意：已安裝 PWA 需重新載入或觸發 SW 更新後才會拿到新 CSS；同時為 must + now 的項目仍由後方 `.tl li.now::before` 覆寫為珊瑚色，行為與改動前一致。

## 檢核結果（Claude 填寫，每輪一節）
### 第 1 輪（Cursor）
**自動檢查**
| 項目 | 結果 | 備註 |
|---|---|---|
| lint | 略過 | 純靜態專案，無 package.json |
| type check | 略過 | 同上 |
| 單元測試 | 略過 | 同上 |
| build | 略過 | 同上；改以瀏覽器實測：must 節點 computed `14px×14px`、`border-radius:50%`、`clip-path:none`、`box-shadow:none`、背景 `rgb(246,210,122)`（= `--yellow` #F6D27A），與一般節點同尺寸 |

**獨立審核**（審核子代理回報摘要）
- 驗收條件 5 條全 ✅；無 bug、無超出範圍改動，風格一致。
- 建議：圖例／標籤仍為「★ 必去」，與圓點節點語意略有落差（計畫列為不做）。
- 建議：黃點與白點靠底色區分，旁有標籤輔助，可接受。
- 計畫問題：風險段「must + now 與現況一致」敘述不準（改動前星形會裁掉呼吸光暈）。

**主線裁決**（第 1 輪；本輪未通過驗收條件：無）
| 驗收條件 / 問題 | 結果 | 採納 / 駁回理由 |
|---|---|---|
| 驗收條件 1–5 | ✅ | diff 與瀏覽器 computed style 皆確認 |
| 圖例仍為 ★ | 駁回 | 使用者只要求節點改黃點，標籤保留星號屬計畫範圍外 |
| 黃白點對比 | 駁回 | 有「★ 必去」標籤輔助，實測截圖可辨識 |
| 風險段敘述 | 採納 | 已更正風險段文字 |

## 變更紀錄
| 日期 | 狀態 | 說明 |
|---|---|---|
| 2026-11-28 | 待確認 | 建立計畫 |
| 2026-11-28 | 已核准 | 使用者同意派工，無調整 |
| 2026-11-28 | 實作中 | 以 Cursor CLI（composer-2.5）派工第 1 輪 |
| 2026-11-28 | 待檢核 | Cursor 第 1 輪完成（exit 0，已勾步驟並回報）；自動檢查全部略過，瀏覽器實測通過，送獨立審核 |
| 2026-11-28 | 完成 | 第 1 輪獨立審核無必修；主線裁決通過，驗收條件全數打勾 |
