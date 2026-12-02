# 實戰避坑清單與自動化驗收（QA & Layout Guards）

總結 `aicut.mov` 與 `subtutor.aicut.mov` 開發過程中最常踩到的真實坑與防禦寫法。

## 1. 高頻踩坑對照表

| 常見問題 | 根因 | 正確解法 |
| :--- | :--- | :--- |
| **GSAP 置中文字偏到右下角** | CSS 寫了 `transform: translate(-50%, -50%)`，GSAP 動 `scale/y` 時覆蓋了整串 `transform` | 一律在 GSAP 內使用 `xPercent: -50, yPercent: -50` 管理置中 |
| **Hero 互動卡片點擊後整頁跳動** | Grid 欄寬寫 `1fr` 且卡片未鎖高度，內容切換時撐寬撐高 | Grid 改 `minmax(0, 1fr)`，卡片加 `min-width: 0; overflow: hidden` 並鎖定固定高度（0px Layout Shift） |
| **下方釘選區塊觸發點太高或太低** | 上方有另一個 `pin: true` 區塊，下方先初始化導致座標少算 `pin-spacer` | 由上往下設遞減 `refreshPriority`，最後統一 `ScrollTrigger.sort(); ScrollTrigger.refresh();` |
| **釘選舞台在筆電上底部被切掉** | 僅判斷 `min-width` 未檢查視窗高度（1366×768 或 125% 縮放高不到 750px） | `gsap.matchMedia()` 同時檢查 `min-width` 與 `min-height: 880px`（`PIN_MIN_H`） |
| **子資料夾預覽或 Live Server 破圖** | 寫死根路徑 `/assets/...` | 一律使用乾淨相對路徑（`assets/...`、`../assets/...`），同時相容根網域與本機子目錄 |
| **片頭元素在無 JS 時蓋住頁面** | `.intro-flash` / `.intro-title` 預設 `opacity: 1` | 遮罩與特效層 CSS 預設 `opacity: 0`，僅在 JS 啟動片頭時才由 GSAP 顯示 |
| **視差多欄卡片看起來歪斜** | 對稱網格加了不同速度的垂直位移 | 展示型影片區改用全寬劇院＋頂部切換列，將視差留給背景光暈與純裝飾層 |

## 2. 上線前必跑 5 項驗收（建議用 Playwright 自動化）

1. **`pinFit` 高度量測**：分別在 `1440×900`、`1280×800`、`1366×768`、`390×844` 捲過全頁，確認無任何釘選舞台被頂列或底部 Dock 裁切。
2. **互動零位移（0px Shift）**：點擊 Hero 與分頁互動按鈕前後量測 `getBoundingClientRect()`，確認寬高變化為 `0`。
3. **無障礙與離線降級**：開啟 `prefers-reduced-motion: reduce` 或攔截 GSAP CDN 請求，確認所有章節文字、圖片與按鈕 100% 可見可點。
4. **首屏與片頭接力**：測試首次進入（片頭播完無縫接力至 `#heroTitle`）、按 `Esc` 略過、以及重整頁面不再重複播放。
5. **控制台零報錯**：檢查 Console errors 與未捕捉 Promise rejection 數量皆為 `0`。
