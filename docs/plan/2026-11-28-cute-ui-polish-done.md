# cute-ui-polish（畫面美化：更可愛）

- 建立日期：2026-11-28
- 目前狀態：完成
- 相關分支 / Issue：main（未開分支）

## 背景與目標
「東京櫻花小旅行 2027」目前是粗黑框、實心陰影、粉彩色的貼紙風（純靜態，CSS 都寫在 `index.html` 第 19–242 行的 `<style>`）。使用者想讓畫面**更可愛、更精緻**。
目標：保留現有貼紙風與版面結構，**只用 CSS（必要時加極少量裝飾用 HTML/偽元素）** 加入櫻花粉主色、柔和背景紋理、手帳感裝飾、Q 彈互動，讓整體更有「櫻花旅行手帳」的感覺；可讀性、觸控尺寸、無障礙不得退步。

## 範圍
- 要做：`index.html` 的 `<style>` 視覺調整；必要時在既有元素上加 class 或裝飾用 `aria-hidden="true"` 元素；`sw.js` 快取版本升版。
- 不做：不改行程資料（DAYS / TODO / ART / ICON）、不改 JS 邏輯（倒數、時鐘、下一站、待辦同步、Firebase）、不改版面結構與區塊順序、不加外部圖片 / 字型 / 函式庫、不做深色模式、不改 manifest 與 icon 檔。

## 實作步驟（Cursor 做完一項打勾一項）
- [x] 1. **色彩變數**：在 `:root`（約第 20–26 行）新增 `--pink:#F5B5C6; --pink-l:#FDE8EE; --pink-d:#E98AA4;` 與 `--spring:cubic-bezier(.34,1.56,.64,1);`（Q 彈曲線）。既有變數名稱與值不得刪改。
- [x] 2. **背景紋理**：`body` 背景改為 `var(--paper)` 上疊一層極淡的圓點／小櫻花點紋（用 `radial-gradient` 重複背景，點的不透明度 ≤ .10），不可影響文字對比。`nav` 與 `.days` 仍維持實色 `var(--paper)` 背景。
- [x] 3. **區塊標題 h2**：`h2::before` 由圓點改為五瓣小花造型（可用 `content:"✿"` 搭配各區顏色，或用多重 radial-gradient 畫花；保留 `#flight/#plan/#todo/#hotel` 各自顏色），並在 `h2` 加一條手繪感波浪或虛線底線裝飾（`::after` 或 `text-decoration: underline wavy` 皆可，顏色用該區淺色系）。
- [x] 4. **卡片手帳感**：`.card` 圓角維持 `var(--r)`；為 `.hero`、`.hotel` 卡片頂端加一條斜放的紙膠帶裝飾（`::before`，半透明粉色或黃色條紋，`pointer-events:none`，不遮住文字與可點元素）。如需 `position:relative` 請只加在這兩個卡片上，`.hero` 的 `overflow:hidden` 若會裁掉膠帶，改用內縮位置即可。
- [x] 5. **頂部導覽**：`nav a.on` 背景由 `--yellow` 改為 `--pink`；hover 改為 `--pink-l`。`.ck-tag.jp`／`.ck-tag.tw` 保留，但加一個小圖示前綴（例：JST 前加 🗼、TPE 前加 🧋 皆可，用 CSS `::before`，不改 JS 輸出的文字）。
- [x] 6. **倒數區**：`.count div` 改為更圓（`border-radius:20px`），三格輕微不同角度傾斜（例 `rotate(-2deg)/1.5deg/-1deg`），`prefers-reduced-motion` 下取消傾斜以外的動畫即可；數字 `b` 字級不變。
- [x] 7. **底部日期分頁**：`.days button[aria-selected="true"]` 背景改 `--pink`，並在右上角加一朵小花徽章（`::after`，`content:"✿"`，`aria` 無影響）；按下／hover 的 transition 改用 `var(--spring)`。
- [x] 8. **時間軸**：`.tl li.now::before` 加柔和呼吸動畫（box-shadow 脈動，2s 循環）；`.tl li.must::before` 改為星星或花形（可用 `clip-path` 星形）；`.tl::before` 虛線顏色改為淡粉 `rgba(233,138,164,.45)`。`.tl li.now>div:last-child` 背景改 `--pink-l`。
- [x] 9. **標籤 / 地址鈕 / 按鈕**：`.tag`、`.addr`、`.btn`、`.today-btn` 的 transition 改用 `var(--spring)`，hover 上浮多 1px；`.addr-go` 圓鈕 hover 時微旋轉（`rotate(-12deg)`）。顏色不變（交通別色彩是圖例語意，不可改）。
- [x] 10. **待辦清單**：勾選框勾起時加一次 pop 動畫（scale 0.8 → 1.15 → 1，`var(--spring)`）；`.prog i` 進度條改為綠色斜條紋糖果樣式（`repeating-linear-gradient`），保留寬度 transition。
- [x] 11. **頁尾**：`footer` 上方加一排小花裝飾分隔（`::before`，例 `content:"✿ ❀ ✿"`，顏色 `--pink-d`）。
- [x] 12. **無障礙與動效**：所有新動畫都要被既有的 `@media (prefers-reduced-motion: reduce)`（約第 207 行）關掉；新增的 transform（傾斜、上浮）在 reduced-motion 下也要歸零。純裝飾內容不得被讀屏讀出（偽元素 `content` 用 `"✿" / ""` 形式，或改用背景圖）。
- [x] 13. **SW 升版**：`sw.js` 第 1 行 `tokyo-2027-v1` 改成 `tokyo-2027-v2`，其他不動。

## 影響檔案
| 檔案 | 改動說明 |
|---|---|
| `index.html` | 僅 `<style>`（第 19–242 行）的 CSS 調整；如必要可在既有元素加 class，不動 `<script>` |
| `sw.js` | 第 1 行快取版本 v1 → v2 |

## 風險與注意事項
- 粉色背景上的黑字對比：`--pink #F5B5C6` 配 `--ink #3E3A39` 需 ≥ 4.5:1（預估約 7:1，OK）；若 Cursor 改用更深的粉，需重新確認。
- 背景紋理太明顯會干擾閱讀，點紋不透明度要低。
- 紙膠帶 / 花朵徽章不可遮住可點區域或造成水平捲動（手機寬 360px 要檢查）。
- emoji 在不同平台長相不同；只用在裝飾，不要承載資訊。
- 交通別標籤顏色（JR / 地鐵 / 巴士 / 飛機 / 步行）是圖例語意，不可改色。
- 已存在的 `.paused` 動畫暫停機制與 reduced-motion 規則不能被覆蓋（新規則注意優先順序）。

## 驗收條件（Claude 驗完一項打勾一項）
- [x] `git diff` 只動到 `index.html` 的 `<style>` 區（含必要 class）與 `sw.js` 第 1 行；`<script>` 內 JS 與資料零變動。
- [x] `:root` 新增 `--pink`、`--pink-l`、`--pink-d`、`--spring`，既有變數未被刪改。
- [x] 實作步驟 2–11 的視覺改動在 http://127.0.0.1:8765 預覽中都看得到，且無 console 錯誤。
- [x] 手機寬 375px 與 360px 下無水平捲動，裝飾不遮擋任何按鈕／連結文字。（第 2 輪：徽章移到按鈕外角，與文字距離約 3px，未被 `.days` 裁切）
- [x] 導覽選中、日期分頁選中、下一站區塊的文字對比 ≥ 4.5:1。
- [x] 開啟 reduced-motion 模擬時，新增的動畫與傾斜全部停止／歸零。
- [x] 待辦勾選、日期切換、地圖連結、回到今天等既有功能操作正常。
- [x] `sw.js` 快取名稱為 `tokyo-2027-v2`。

## 給 Cursor 的指示
模型：composer-2.5（Claude 以 Cursor CLI 派工）

- 先完整讀本檔，只做「實作步驟」1–13。
- 只能改 `index.html` 的 `<style>` 區塊（必要時可在既有 HTML 元素加 class）與 `sw.js` 第 1 行。
- **禁止**：改 `<script>` 內任何程式與資料（DAYS、TODO、ART、ICON、Firebase 設定）、改 `manifest.webmanifest`、icon 檔、`.claude/`、`doc/` 內任何檔案；不要新增外部資源；不要 `git commit`。
- 保持既有命名風格（短 class 名、CSS 單行規則寫法）。
- 每完成一步把對應 `- [ ]` 改成 `- [x]`；做不到的不勾並註明原因。
- 完成後填寫下方「實作回報」。

### 第 2 輪修正指示（退回1）
只修下列兩點，其他不要動：
1. `.days button[aria-selected="true"]::after` 小花徽章不可壓到日期文字：改成貼在按鈕外框右上角（例：`top:-8px;right:-6px`、`font-size:11px`、`color:var(--pink-d)`、白底小圓 `background:#fff;border:2px solid var(--ink);border-radius:50%;width:18px;height:18px;display:grid;place-items:center`）。`.days` 是 `overflow-x:auto`，若徽章會被裁切，請改把徽章放在按鈕內左上角，但都不能碰到文字。375px 與 360px 都要檢查。
2. 純裝飾偽元素加空替代文字：`h2::before`、`.ck-tag.jp::before`、`.ck-tag.tw::before`、`.days button[aria-selected="true"]::after`、`footer::before` 的 `content` 改為 `content:"✿" / ""` 形式（同一規則內先寫一個不含替代文字的 `content` 當舊瀏覽器 fallback）。

完成後把實作步驟 12 改回 `- [x]`，並在「實作回報」追加「第 2 輪」說明。

## 實作回報（Cursor 填寫）
- 改動檔案：`index.html`（僅 `<style>` 區塊）、`sw.js`（第 1 行快取名稱）、本計畫檔（步驟勾選與回報）。
- 說明：依步驟 1–13 完成櫻花粉主色與 `--spring` 互動曲線；`body` 加淡粉點紋（`nav`／`.days` 維持實色紙色底）；區塊 `h2` 改 ✿ 前綴與波浪底線；`.hero`／`.hotel` 紙膠帶偽元素；導覽選中／時鐘標籤圖示；倒數三格圓角與微傾斜；日期分頁選中粉底與 ✿ 角標；時間軸淡粉虛線、必去星形、`now` 呼吸陰影與 `--pink-l` 高亮；按鈕類 spring transition 與 hover 上浮／地圖圓鈕旋轉；待辦勾選 pop 與進度條斜條紋；頁尾小花分隔；`prefers-reduced-motion` 補上 `.count div` 與 `.addr-go` 歸零；SW 快取 `tokyo-2027-v2`。未改 `<script>`、manifest、icon。
- 待注意：裝飾用 emoji（🗼／🧋／✿）各平台外觀不同；`h2` 波浪底線套在所有區塊標題（含 `#plan` 預設 `--coral-l`）；使用者端若仍載入舊 SW，需重新整理或關閉再開分頁才會拿到 v2；375／360px 水平捲動與對比、127.0.0.1:8765 預覽與 reduced-motion 行為請由驗收步驟人工確認（本輪未在本機啟動預覽伺服器）。

**第 2 輪（退回1 修正）**
- 日期分頁選中態 `::after` 小花改為白底圓形角標，定位在按鈕外框右上（`top:-8px;right:-6px`），避免壓到 `<b>` 的日期字（如「4/10」）；`max-height:480px` 時 `.days` 上內距較小，改為按鈕內左上角（`top:3px;left:3px`）以免被 `overflow-x:auto` 裁切。
- 裝飾偽元素 `h2::before`、`.ck-tag.jp/.tw::before`、選中日期 `::after`、`footer::before` 皆加上 `content:… / ""`（並保留前一行的無替代文字 `content` 作舊版瀏覽器 fallback）。
- 未改 `<script>`、未動其他樣式與 SW。

## 檢核結果（Claude 填寫）
**第 1 輪（2026-11-28）**：8 條驗收條件通過 7 條。本輪未通過：「裝飾不遮擋文字」。另反查實作步驟 12：替代文字未做，已改回未勾。

| 驗收條件 | 結果 | 備註 |
|---|---|---|
| diff 範圍 | ✅ | 只動 `<style>` 與 sw.js 第 1 行 |
| 新變數 | ✅ | |
| 視覺改動可見、無 console 錯誤 | ✅ | 375px 預覽確認 |
| 375/360 無橫捲、裝飾不遮字 | ❌ | 無橫捲；選中日期 ✿ 壓到「4/10」 |
| 對比 ≥ 4.5:1 | ✅ | ink 對 #F5B5C6 約 7:1 |
| reduced-motion | ✅ | 全域 `animation:none` 涵蓋新 keyframes；傾斜與 addr-go 已歸零 |
| 既有功能 | ✅ | 切換日期、待辦勾選正常 |
| SW v2 | ✅ | |

**第 2 輪（2026-11-28）**：8 條驗收條件全數通過。本輪未通過：無。

| 驗收條件 | 結果 | 備註 |
|---|---|---|
| diff 範圍 | ✅ | 仍只動 `<style>` 與 sw.js 第 1 行 |
| 375/360 無橫捲、裝飾不遮字 | ✅ | 徽章在按鈕外右上角，左緣 224px vs 文字右緣 221px |
| 裝飾替代文字（步驟 12） | ✅ | h2、時鐘標籤、日期徽章、頁尾皆為 `content:"…" / ""`，並保留 fallback |
| reduced-motion | ✅ | Cursor 在 reduced-motion 下把徽章移進按鈕左上角，反而壓到文字；由 Claude 刪除該 1 行，改為沿用外角位置，已驗證不遮字 |
| 其餘條件 | ✅ | 無 console 錯誤；功能未受影響 |

## 變更紀錄
| 日期 | 狀態 | 說明 |
|---|---|---|
| 2026-11-28 | 待確認 | 建立計畫 |
| 2026-11-28 | 已核准 | 使用者同意轉派，無調整 |
| 2026-11-28 | 實作中 | 派工 Cursor（composer-2.5）第 1 輪 |
| 2026-11-28 | 待檢核 | Cursor 第 1 輪完成（exit 0），實作回報已填 |
| 2026-11-28 | 退回1 | 第 1 輪檢核：日期分頁 ✿ 遮字、裝飾偽元素無空替代文字 |
| 2026-11-28 | 實作中 | 使用者同意，派工 Cursor（composer-2.5）第 2 輪 |
| 2026-11-28 | 待檢核 | Cursor 第 2 輪完成（exit 0），實作回報已追加 |
| 2026-11-28 | 待檢核 | Claude 直接修正 1 行：刪除 reduced-motion 下把日期徽章移進按鈕左上角的規則（會遮字） |
| 2026-11-28 | 完成 | 第 2 輪檢核全數通過 |
| 2026-11-28 | 完成 | 使用者要求移除紙膠帶裝飾，Claude 刪除 `.hero::before`、`.hotel::before` 2 行 |
| 2026-11-28 | 完成 | 使用者要求倒數格整齊排列，Claude 刪除三格傾斜與對應 reduced-motion 規則（4 行） |
