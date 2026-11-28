# timeline-jst-progress（行程時間軸依日本現在時間顯示進度條與移動標記）

- 建立日期：2026-11-28
- 目前狀態：完成
- 相關分支 / Issue：main

## 背景與目標
`index.html` 的行程時間軸（`<ol class="tl">`）目前只有在「今天」依日本時間（`getTokyoNow()`，`Asia/Tokyo`）把第一個「時間 ≥ 現在」的項目標成 `.now`（「● 下一站」＋節點呼吸），每 60 秒檢查一次（約第 639 行 `setInterval`）。

使用者要「行程表對應日本現行時間產生動畫」，選定效果：**時間軸進度條**——
1. 左側虛線軸上，從第一站到「現在」的那一段塗成實色（已走過的路）。
2. 一顆小標記（櫻花 ✿ 圓章）依現在 JST 時間，在「上一站」與「下一站」兩個節點之間按比例位置停靠，時間流逝就慢慢往下移動。
3. 另加測試開關：網址帶 `?now=2027-04-10T15:30`（視為日本時間）時，行程相關的「現在」改用此時間（並從該時間起繼續走），方便現在（非旅行期間）驗收；不帶參數時行為不變。

## 範圍
- 要做：
  - `getTokyoNow()` 支援 `?now=` 模擬時間（只影響行程：`getTodayIndex`、`getNextItemIndex`、進度條；頁首時鐘 `ckJpFmt` 與倒數 `tick()` 維持真實時間）。
  - `getTokyoNow()` 回傳值加上含秒的小數分鐘，供進度條平滑內插。
  - 時間軸外包一層容器，加入「實色進度線」與「移動標記」兩個裝飾元素及其 CSS。
  - 依 JST 計算位置並更新：renderDay 後、每 30 秒、時間軸尺寸改變時（`ResizeObserver`）。
  - `prefers-reduced-motion` 下不做過渡與擺動動畫（位置仍正確顯示）。
  - `sw.js` 快取版本 `tokyo-2027-v6` → `tokyo-2027-v7`（remove-item-thumbs 已升到 v6）。
- 不做：
  - 不把已過行程變淡／打勾（使用者未選）。
  - 不改「● 下一站」判定邏輯（仍是第一個時間 ≥ 現在的項目）、不改 `.now`／`.must` 節點樣式。
  - 不改行程資料 `DAYS`、頁首時鐘、倒數、manifest、icon。

## 實作步驟（Cursor 做完一項打勾一項）
- [x] 1. **模擬時間**（`index.html` `<script>`，`getTokyoNow` 附近，約第 547–552 行）：
  - 新增 `const NOW_OFFSET=(()=>{try{const q=new URLSearchParams(location.search).get('now');if(!q)return 0;const t=Date.parse(q.length===16?q+':00+09:00':q);return isNaN(t)?0:t-Date.now();}catch(e){return 0}})();`（`YYYY-MM-DDTHH:MM` 視為 JST；格式錯誤就忽略）。
  - `getTokyoNow(date=new Date(Date.now()+NOW_OFFSET))`；`jstFmt` 加上 `second:'2-digit'`，回傳物件新增 `t:h*60+min+sec/60`（`mins` 保持整數分鐘不變，舊邏輯不受影響）。
- [x] 2. **HTML 結構**（`renderDay`，約第 584–594 行）：把 `<ol class="tl">…</ol>` 包進 `<div class="tl-wrap">…</div>`，並在 `</ol>` 後、`</div>` 前加入
  `<span class="tl-fill" aria-hidden="true"></span><span class="tl-mark" aria-hidden="true">✿</span>`。不要把裝飾元素放進 `<ol>` 內。
- [x] 3. **CSS**（時間軸區塊，約第 116–128 行之後）：
  - `.tl-wrap{position:relative}`
  - `.tl-fill{position:absolute;left:var(--tl-x);top:20px;width:3px;height:var(--prog,0px);transform:translateX(-50%);background:var(--pink-d);border-radius:3px;pointer-events:none;transition:height .8s var(--spring);display:none}`
  - `.tl-mark{position:absolute;left:var(--tl-x);top:var(--mark-y,0px);width:22px;height:22px;transform:translate(-50%,-50%);display:none;place-items:center;border-radius:50%;background:var(--pink);border:var(--line) solid var(--ink);color:#fff;font-size:12px;line-height:1;z-index:2;pointer-events:none;transition:top .8s var(--spring);animation:markBob 1.6s ease-in-out infinite alternate}`
  - `@keyframes markBob{to{transform:translate(-50%,calc(-50% - 2px))}}`
  - `.tl-wrap.live .tl-fill{display:block}`、`.tl-wrap.live .tl-mark{display:grid}`、`.tl-wrap.done .tl-fill{display:block}`
  - `.tl-fill` 的 `z-index` 需低於節點（`.tl li::before` 為 `z-index:1`），讓節點蓋在線上。
  - 在既有 `@media (prefers-reduced-motion: reduce)`（約第 242 行）內加：`.tl-fill,.tl-mark{transition:none;animation:none}`。
- [x] 4. **位置計算**（新增函式 `updateProgress()`，放在 `renderDay` 之後）：
  - 取 `const wrap=dayEl.querySelector('.tl-wrap')`，無則 return；先移除 `live`、`done` class。
  - `const now=getTokyoNow(); const ti=getTodayIndex();`
  - 若 `ti<0` 或 `curDay>ti`（非旅行期間或未來日）→ 什麼都不顯示，return。
  - 取當天所有 `li`，對每個 `li` 計算節點中心 Y（相對 wrap）：`li.offsetTop+24`（節點 top 17px + 高 14px/2）；配合 `DAYS[curDay].items[idx][0]` 用 `parseTimeMins` 取時間，略過時間為 `null` 的項目，得到依序的 `{t,y}` 陣列 `pts`；`pts` 為空就 return。
  - `curDay<ti`（今天之前的旅行日）→ `wrap.classList.add('done')`，`--prog` 設為 `最後一點.y-20`，return（只顯示滿格實線，不顯示標記）。
  - `curDay===ti`：
    - `now.t<=pts[0].t` → `y=pts[0].y`；`now.t>=最後一點.t` → `y=最後一點.y`；
    - 否則找出 `pts[k].t<=now.t<pts[k+1].t`，`y=pts[k].y+(pts[k+1].y-pts[k].y)*(now.t-pts[k].t)/(pts[k+1].t-pts[k].t)`。
    - `wrap.style.setProperty('--prog',Math.max(0,y-20)+'px')`、`wrap.style.setProperty('--mark-y',y+'px')`、`wrap.classList.add('live')`。
- [x] 5. **觸發更新**：
  - `renderDay` 最後（`localStorage` 那行之前或之後）呼叫 `updateProgress()`。
  - 新增 `setInterval(updateProgress,30000)`（保留既有 60 秒 `setInterval` 不動）。
  - 用 `ResizeObserver` 觀察 `dayEl`，回呼呼叫 `updateProgress()`（以 `if('ResizeObserver' in window)` 包起來）。
- [x] 6. `sw.js` 第 1 行改為 `const CACHE = 'tokyo-2027-v7';`。

## 影響檔案
| 檔案 | 改動說明 |
|---|---|
| `index.html` | 模擬時間、`getTokyoNow` 加秒、`.tl-wrap` 結構、進度線與標記 CSS、`updateProgress()` 與觸發 |
| `sw.js` | 快取版本 v6 → v7 |

## 風險與注意事項
- `?now=` 只影響行程，頁首日本時鐘仍顯示真實時間，驗收時兩者不同是預期行為。
- `renderDay` 每次重建 innerHTML，標記會從 0 重新定位；首次顯示時不應出現從頂端滑下的過渡（可接受，若明顯可在 `renderDay` 後先關 transition 再開，非必要）。
- `bounce` 動畫期間 `offsetTop` 不受 transform 影響，計算不會偏。
- 地點卡（`.addr`）、備註會讓 li 變高，所以位置一定要用實際 `offsetTop` 算，不能用固定間距。
- 既有 60 秒 `setInterval` 在「下一站」變化時會 `renderDay`，進度會隨之重算，不衝突。

## 驗收條件（Claude 驗完一項打勾一項）
- [x] 不帶 `?now=`（目前 2026 年）：時間軸無進度線與標記，`● 下一站` 行為與改動前相同，console 無錯誤。
- [x] `?now=2027-04-10T15:30`：自動開到 4/10，進度線從第一個節點延伸到 15:00 與 17:30 兩節點之間（約 20% 處；原寫 12% 為計畫計算錯誤，已更正），✿ 標記位於該處；15:00 之前的節點在線上方被實線覆蓋、節點仍蓋在線上。
- [x] `?now=2027-04-10T06:00`：標記停在第一個節點，進度線被第一節點蓋住（約 4px，原寫「長度 0」與公式矛盾，已更正）。`?now=2027-04-10T23:59`：標記停在最後一個有時間的節點。
- [x] `?now=2027-04-12T12:00` 時切到 4/10、4/11 分頁顯示滿格實線、無標記；切到 4/13 之後無進度線。
- [x] 視窗改窄（手機 375px）後標記仍對齊軸線與正確位置（`--tl-x` 變更、li 高度變化都正確）。
- [x] `prefers-reduced-motion: reduce` 下 `.tl-mark`／`.tl-fill` 無 transition 與 animation。
- [x] `?now=abc` 等錯誤格式被忽略，行為等同不帶參數。
- [x] 頁首日本時鐘、倒數不受 `?now=` 影響。
- [x] `sw.js` 快取版本為 `tokyo-2027-v7`；diff 不含範圍外改動。

## 給 Cursor 的指示
模型：composer-2.5（Claude 以 Cursor CLI 派工）

只改 `index.html`（`<style>` 時間軸區塊與 reduced-motion 區塊、`<script>` 中 `getTokyoNow`／`renderDay`／新增 `updateProgress` 與觸發）及 `sw.js` 第 1 行。不要改 `DAYS` 資料、頁首時鐘 `ckJpFmt`／`tickClock`、倒數 `tick`、既有 60 秒 `setInterval` 內容、manifest、icon，不要 git commit。保持檔案既有的單行 minified CSS 風格。每完成一項打勾，完成後填寫「實作回報」。

## 實作回報（Cursor 填寫）
- 改動檔案：`index.html`、`sw.js`
- 說明：
  - 新增 `NOW_OFFSET`（`?now=`，16 字元 `YYYY-MM-DDTHH:MM` 補 `:00+09:00`），`getTokyoNow` 預設 `Date.now()+NOW_OFFSET`；`jstFmt` 加 `second`，回傳新增小數分鐘 `t`，`mins` 仍為整數。
  - `renderDay` 將 `<ol class="tl">` 包入 `.tl-wrap`，並在 `</ol>` 後加入 `.tl-fill`、`.tl-mark（✿）`。
  - CSS：`.tl-wrap`／進度實線／櫻花標記／`markBob`／`live`／`done` 顯示規則；`.tl-fill` `z-index:0`；`prefers-reduced-motion` 內補 `.tl-fill,.tl-mark`。
  - `updateProgress()`：依 `getTodayIndex`、`curDay` 與各 `li` 的 `offsetTop`＋項目時間內插；過去日 `done` 滿線、當日 `live`、非旅行期或未來日不顯示。
  - `renderDay` 尾端、`setInterval(updateProgress,30000)`、`ResizeObserver(dayEl)` 觸發更新；既有 60 秒 interval 未改。
  - `sw.js` 快取 `tokyo-2027-v7`。
- 待注意：
  - 未做瀏覽器手動驗收；`?now=2027-04-10T15:30` 在 15:00–17:30 區間內插比例為 20%（非計畫驗收條目寫的約 12%，若驗收以目視為準請 Claude 確認）。
  - `now.t<=pts[0].t` 時 `--prog` 仍為 `y-20`（首節點可能數 px），與驗收「06:00 進度線長度 0」若嚴格要求 0px 需另調邏輯（計畫步驟 4 未另列）。
  - 頁首 `ckJpFmt`／`tickClock`、倒數 `tick` 仍用真實 `Date`，不受 `?now=` 影響（符合範圍）。

## 檢核結果（Claude 填寫，每輪一節）
### 第 1 輪（Cursor）
**自動檢查**
| 項目 | 結果 | 備註 |
|---|---|---|
| lint / type check / 單元測試 / build | 略過 | 純靜態專案，無 package.json；改以瀏覽器實測（見下） |

瀏覽器實測（localhost:8765）：
- `?now=2027-04-10T15:30`：自動開 4/10，`live`；15:00 節點 y=399、17:30 節點 y=650，標記 y=449.2（20% 內插正確），截圖確認實線到 15:00 下方、✿ 在軸上。
- `?now=…T06:00`：標記在第一節點（y=24），`--prog` 4px（被第一節點蓋住，視覺等同 0）。`?now=…T23:59`：標記在最後節點。
- `?now=2027-04-12T12:00`：4/10、4/11 為 `done` 滿格無標記；4/13、4/14 無進度線。
- 375px 寬：標記 x 與節點 x 一致（89px）。
- `?now=abc` 與不帶參數：無 `live`/`done`，`● 下一站` 不出現（非旅行期間），console 無錯誤；頁首日本時鐘顯示真實時間。
- reduced-motion：全域 `*{animation:none!important;transition:none!important}` 已涵蓋，另加 `.tl-fill,.tl-mark` 規則。

**獨立審核**（審核子代理回報摘要）
- 驗收條件全數達成，無必修。計畫數字錯誤：15:30 內插應為 20%（非 12%）；06:00 進度線依公式為 4px（被節點蓋住）。
- 建議：時間不遞增時 `y` 可能為 undefined → NaN；`.tl li` 選擇器太寬應改 `.tl>li`；y 基準依賴 `.tl` margin 摺疊；`?now=` 僅 16 字元格式視為 JST。
- 可忽略：ResizeObserver 不會迴圈；spring 回彈與既有風格一致；測試網址會多一份快取。

**主線裁決**（第 1 輪；本輪未通過驗收條件：無）
| 驗收條件 / 問題 | 結果 | 採納 / 駁回理由 |
|---|---|---|
| 驗收條件 1–9 | ✅ | 瀏覽器實測與 diff 確認；條件 2、3 的數字為計畫錯誤，已更正文字 |
| `y` 可能 NaN | 採納 | 主線一行小修：`let y=pts[pts.length-1].y` 作預設 |
| `.tl li` → `.tl>li` | 採納 | 主線一行小修 |
| margin 摺疊基準 | 駁回 | 目前結構正確，實測對齊；非本次範圍 |
| `?now=` 其他格式 | 駁回 | 測試用參數，文件註明只支援 `YYYY-MM-DDTHH:MM`（JST） |
| reduced-motion 規則重複 | 駁回 | 保險用途，無害 |

## 變更紀錄
| 日期 | 狀態 | 說明 |
|---|---|---|
| 2026-11-28 | 待確認 | 建立計畫（使用者選定：時間軸進度條＋`?now=` 測試參數） |
| 2026-11-28 | 已核准 | 使用者同意兩份計畫派工，順序：先移除小圖再做進度條 |
| 2026-11-28 | 實作中 | 以 Cursor CLI（composer-2.5）派工第 1 輪 |
| 2026-11-28 | 待檢核 | Cursor 第 1 輪完成，瀏覽器實測通過，送獨立審核 |
| 2026-11-28 | 完成 | 獨立審核無必修；主線小修 2 行（NaN 預設值、`.tl>li`）並重測通過；更正驗收條件中計畫算錯的數字。用法：網址加 `?now=YYYY-MM-DDTHH:MM`（日本時間）模擬行程時間 |
