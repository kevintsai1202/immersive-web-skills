---
name: immersive-web-storytelling
description: >
  Build cinema-grade immersive storytelling and scroll-driven product websites using GSAP,
  ScrollTrigger, Lenis, Canvas 2D FX, CSS 3D layered anatomy, and Web Audio sound engines —
  distilled from production sites aicut.mov and subtutor.aicut.mov. Use when designing or
  refining an immersive landing page, cinema intro with FLIP handoff, pinned 3D scroll anatomy,
  full-width scroll-scrubbed theater, or multi-layer interactive web audio mixer.
---

# Immersive Web Storytelling（沉浸式電影級網頁技能）

本技能提煉自 **`aicut.mov`** 與 **`subtutor.aicut.mov`** 兩個實戰產品網站，專注於把產品宣傳頁打造成**「整頁像一條剪輯時間軸、捲動位置就是播放頭」**的沉浸式體驗，同時兼顧低階筆電、行動裝置與無障礙閱讀。

## 前置條件（必須先安裝基礎技能）

本技能建立在 GreenSock 官方 **`greensock/gsap-skills`** 之上：
- **官方 `greensock/gsap-skills`（基礎技能，必須先安裝）**：負責底層 GSAP API、ScrollTrigger、Timeline、SplitText、效能與框架整合規範。
- **本技能 `immersive-web-storytelling`（進階場景編排層）**：負責系統級沉浸式網頁架構、電影片頭交棒、3D 分層劇院、四層聲音混音台與實戰防踩坑閘門。

若尚未安裝官方基礎技能，請先執行：

```bash
# 安裝完整官方 GSAP 基礎技能包（推薦）
npx skills add greensock/gsap-skills

# 或至少安裝沉浸式網頁必備核心子技能
npx skills add greensock/gsap-skills --skill gsap-core gsap-scrolltrigger gsap-timeline gsap-plugins gsap-performance
```

> **Agent 執行前檢查**：若當前環境尚未安裝 `gsap-core` / `gsap-scrolltrigger`，請先提醒使用者執行上述指令安裝官方基礎技能，以確保底層 GSAP 語法與效能規範準確無誤。

---

## 核心五原則（實作前必讀）

1. **動畫只強調、絕不藏內容**：若 GSAP、Lenis、CDN 媒體任一載入失敗，或使用者開啟 `prefers-reduced-motion: reduce`，整頁文字與圖片必須依然 100% 完整可讀。
2. **一鏡到底的空間連續性**：從片頭大標 FLIP 飛入首屏 H1，到捲動觸發 3D 分層與劇院切換，每個轉換都應有物理動量與因果承接，避免突兀跳切。
3. **視窗高度安全閘門（`PIN_MIN_H`）**：釘選（`pin: true`）場景只在寬度與高度皆足夠時啟用（例如寬 ≥ `960–1024px` 且高 ≥ `880px`）；較矮的筆電視窗（1366×768 或 1080p 125%/150% 縮放）自動退回一般流式排版，避免舞台被切到視窗外或時間軸底下。
4. **聲音先靜音、單一講話權**：遵守瀏覽器政策預設靜音；開聲後整頁同一時間只有「畫面中央那一幕」擁有講話權，人聲出現時 BGM 自動壓低至 20%。
5. **零抖動（0px Layout Shift）**：互動切換元件一律鎖死固定寬高與 `minmax(0, 1fr)`，絕不因按鈕切換或狀態展開把整頁往下推擠。

---

## 模組路由表（按需求讀取對應 Reference）

| 你正在實作的沉浸式區塊 | 必讀參考文件 | 來源實戰參考 |
| :--- | :--- | :--- |
| **電影級開場片頭 ＋ FLIP 交棒首屏 H1**（Canvas 火花、Web Audio 120 BPM 合成音效、首次記憶、Esc 略過） | `references/cinema-intro-handoff.md` | `aicut.mov` (`intro.js`) ＋ `subtutor.aicut.mov` (`js/intro.js`) |
| **ScrollTrigger 釘選捲動敘事**（3D 透明多層拆解、全寬劇院切換、多 Pin `refreshPriority` 排序、底部時間碼 Dock） | `references/scroll-pin-3d-theater.md` | `aicut.mov` (`#anatomy-3d`, `#fx-showcase`) ＋ `subtutor.aicut.mov` (`js/core.js`) |
| **動態數據圖表與數據轉換效果**（`tabular-nums` KPI 跳數、長條生長與 Flip 排名換位、`DrawSVG` 描邊、`MorphSVG` 曲線變形） | `references/scroll-data-charts.md` | GSAP + SVG 數據視覺化規範 |
| **四層聲音混音台、R2 CDN 加速降流量與媒體韌性**（A/B 剪前剪後輪播、BGM 避讓、R2 零流量費抽離、206 分段串流、Edge 長效快取與退回看守） | `references/audio-mixer-and-media.md` | `subtutor.aicut.mov` (`js/sound.js`, `js/core.js`) ＋ `aicut.mov` (R2 `206` ＋ Audio Ducking) |
| **實戰避坑與多視窗自動化驗收**（GSAP `xPercent` 防偏移、Hero 0px 鎖定、pinFit 高度驗收清單） | `references/qa-and-layout-guards.md` | 兩站實測踩坑總結 |

---

## 標準開發與驗收流程

1. **先建無動畫骨架**：寫出語意 HTML 與深色主題 Design Tokens，確保關閉 JS 時版面已美觀完整。
2. **加裝片頭與交棒**：依 `cinema-intro-handoff.md` 加入首次防閃現 `intro-pending`、FLIP 座標計算與略過機制。
3. **掛載捲動場景**：所有 `pin: true` 區塊必須包在 `gsap.matchMedia()` 內並由上往下標示遞減 `refreshPriority`，最後統一呼叫 `ScrollTrigger.sort(); ScrollTrigger.refresh();`。
4. **接入媒體與聲音**：影片加 `IntersectionObserver` 自動播／停；若啟用聲音，透過單一混音台管理講話權。
5. **多尺寸實測驗收**：至少驗證 `1440×900`（桌機釘選）、`1366×768`（矮筆電不裁切）、`390×844`（手機流式）與 `prefers-reduced-motion` 四種狀態。
