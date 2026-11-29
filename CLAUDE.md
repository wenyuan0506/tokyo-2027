# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 專案概要

2027/4/10–4/16 東京櫻花旅行的單頁 PWA。純靜態網站：**沒有建置、沒有 package.json、沒有測試或 lint 工具**。業務規則與不變式的完整說明在 [.context.md](.context.md)，動手前先讀，改完非瑣碎內容後同步更新它。

## 本機預覽

```powershell
py -3 -m http.server 8765 --bind 127.0.0.1
```

`.claude/launch.json` 已定義名為 `static` 的設定（用 preview_start `{name:"static"}` 開啟 http://127.0.0.1:8765）。驗證行程相關功能時，加上 `?now=YYYY-MM-DDTHH:MM`（視為日本時間）模擬旅行期間，例如 `/?now=2027-04-12T10:30`。

## 架構重點

- **`index.html` 是整個應用**：`<style>`（單行壓縮風格 CSS）、HTML 區塊（`section[id]` ＋底部 nav）、一個 `<script>` 內含資料與所有邏輯。改動時用 Grep 找函式名定位，不要整檔重排格式。
  - 行程資料 `DAYS` → `renderDay()` 產生時間軸 → `updateProgress()` 畫 JST 進度條；「現在」一律來自 `getTokyoNow()`（含 `?now=` 偏移）。
  - 待辦資料 `TODO`（分組 `g`、`items: [名稱, 說明, 預設勾選, 連結]`，`legacy` 用來沿用舊分組的勾選鍵）→ 勾選鍵為 `群組|名稱`，改名會讓既有勾選狀態失效。
  - **待辦雲端同步**：頁首以 `defer` 載入 Firebase compat SDK（gstatic），`initSync()` 把勾選狀態 merge 到 Firestore `trips/tokyo-2027` 的 `todo` 欄位並 `onSnapshot` 回寫；同時存 localStorage `tokyo-todo`，Firebase 不可用時退回只存本機。
- **`sw.js`**：導覽／`index.html` 走網路優先、離線退快取；同源資源與 Google Fonts／gstatic 走 stale-while-revalidate；`googleapis.com`（Firestore API）直接略過。**改到任何快取資源時，`CACHE` 版本號（`tokyo-2027-vN`）必須 +1**，已安裝的 PWA 才會更新，並在 commit 訊息註明。

## 工作流程

- 每項改動在 `docs/plan/` 有一份 plan-handoff 計畫檔（檔名 `日期-做啥-狀態.md`，含範圍、實作步驟、驗收條件、檢核紀錄、變更紀錄）。延續這個慣例時使用 `plan-handoff` 技能。
- 介面文字、文件、commit 討論以繁體中文為主；commit 訊息沿用英文祈使句（見 git log）。
