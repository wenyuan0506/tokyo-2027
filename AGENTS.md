# AGENTS.md

本檔提供 AI 開發代理在此專案工作時的架構說明、必守規則與工作慣例。

## 專案概要

- **定位**：2027/4/10–4/16 東京櫻花旅行（7 天 6 夜）的單頁 PWA。
- **技術棧**：純靜態 HTML / CSS / Vanilla JS（**無建置步驟、無 `package.json`、無測試或 lint 工具**）。
- **背景文件**：完整的業務規則與不變式維護在 [.context.md](.context.md)。動手修改前先閱讀，完成非瑣碎變更後同步更新 `.context.md`。

## 本機預覽與時間模擬

啟動靜態伺服器（預設 `127.0.0.1:8765`）：

```powershell
py -3 -m http.server 8765 --bind 127.0.0.1
```

驗證旅行期間的行程功能時，可在網址加上 `?now=YYYY-MM-DDTHH:MM`（視為日本時間 JST `+09:00`），例如 `http://127.0.0.1:8765/?now=2027-04-12T10:30`：
- 只影響行程相關邏輯（預設開啟日期、「● 下一站」、時間軸進度條），並從該時刻起持續前進。
- 頁首即時時鐘與出發倒數仍維持真實時間；格式錯誤的參數會被忽略。

## 架構與關鍵不變式

### `index.html`（單檔完整應用）
包含單行壓縮風格的 `<style>`、語意化區塊（`nav`、`section[id]`、固定於底部的 `.days` 日期列）及單一 `<script>`。**修改時請局部編輯，不要整檔重新排版或格式化 CSS/JS。**

- **行程資料與時間軸**：
  - `DAYS` 的 `items` 格式為 `[時間, 內容, 交通標籤陣列, 選項物件]`。時間須為 `H:MM`／`HH:MM` 且當日由早到晚排列；無法解析的時間（如 `閉園後`）不參與「下一站」與進度條計算。
  - 選項支援 `must`（黃色圓點節點＋「★ 必去」標籤）、`book`、`nobook`、`tb`（`[分數, Tabelog 連結]`）、`note`、`places`（地點卡；`places[].i` 為保留欄位，目前無程式讀取）。
  - 所有行程「現在」一律來自 `getTokyoNow()`（含 `NOW_OFFSET`）；由 `renderDay()` 渲染，並由 `updateProgress()` 計算 JST 進度條（於 `renderDay` 後、每 30 秒及 `ResizeObserver` 更新）。
  - `.tl-fill` 與 `.tl-mark` 位於 `.tl-wrap` 內、`<ol class="tl">` 之外，Y 座標以 `li.offsetTop + 24` 計算，依賴 `.tl` 的 `margin-top` 摺疊；若調整 `.tl-wrap` 的 padding／border 須重新校準。
- **待辦清單與雲端同步**：
  - `TODO` 定義分組（`g`、`cls`、`badge`、`legacy`、`items: [名稱, 說明, 預設勾選, 連結陣列]`）。
  - 勾選鍵為 `群組|名稱`，**變更群組或項目名稱會使既有勾選紀錄失效**（重命名分組時需靠 `legacy` 承接舊鍵）。
  - 頁首以 `defer` 載入 Firebase compat SDK（`gstatic`），`initSync()` 將勾選狀態 merge 寫入 Firestore `trips/tokyo-2027` 的 `todo` 欄位並以 `onSnapshot` 同步；同時寫入 `localStorage['tokyo-todo']`，離線或 Firebase 不可用時自動退回本機儲存。
- **其他狀態與動態效果**：
  - `localStorage['tokyo-day']` 記住上次檢視的日期（僅在非旅行期間作為預設日期）。
  - 已有全域 `@media (prefers-reduced-motion: reduce)` 關閉所有 animation／transition，新增效果時只需確保靜態位置與顯示正確。
  - `IntersectionObserver` 會為視窗外的 SVG 加上 `.paused` 暫停動畫以省電。

### `sw.js`（Service Worker 與快取版本）
- 導覽與 `index.html` 走 **network-first**（離線退快取）；同源資源、Google Fonts 與 `www.gstatic.com` 走 **stale-while-revalidate**；其餘 `*.googleapis.com`（Firestore API）直接略過不攔截。
- **必守規則**：只要修改 `index.html`、`manifest.webmanifest` 或任何快取資源，**必須將 `sw.js` 第 1 行的 `CACHE` 版本號（`tokyo-2027-vN`）遞增 +1**，並在 commit 訊息註明，已安裝的 PWA 才會更新。

### 其他檔案
- `manifest.webmanifest`、`icon.svg`、`icon-192.png`、`icon-512.png`：PWA 安裝資訊與圖示。
- `docs/plan/`：每次改動的交接計畫檔（命名為 `YYYY-MM-DD-主題-狀態.md`，記錄背景、範圍、步驟、驗收與變更紀錄）。

## 開發與版控慣例

- 介面文字、文件與討論使用**繁體中文**；git commit 訊息使用**英文祈使句**（參考既有 `git log` 風格）。
- 勿將本機工具暫存／設定目錄（如 `.claude/`、`.agy-report/`）誤加入版控。
