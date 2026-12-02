<p align="center">
  <a href="README.md">English</a> |
  <strong>繁體中文</strong> |
  <a href="README.zh-CN.md">简体中文</a> |
  <a href="README.ja.md">日本語</a>
</p>

# Immersive Web Storytelling Skills（沉浸式電影級網頁技能包）

> 專為打造**「電影級沉浸式敘事網頁」**設計的 Agent Skill 套件，完整提煉自真實上線範例網站：**[aicut.mov](https://aicut.mov)** 與 **[subtutor.aicut.mov](https://subtutor.aicut.mov)**。

## 線上實戰範例網站

| 網站名稱 | 線上網址 | 核心沉浸式網頁技巧 |
| :--- | :--- | :--- |
| **AI Cut Movie** | **[https://aicut.mov](https://aicut.mov)** | 120 BPM Canvas + Web Audio 電影片頭 → FLIP 交棒首屏、捲動釘選 3D 透明分層、全寬 16:9 劇院切換 |
| **字導字演 SubTutor** | **[https://subtutor.aicut.mov](https://subtutor.aicut.mov)** | 開場片頭 → `<h1>` FLIP 無縫轉場、`PIN_MIN_H`（880px）高度保護釘選、四層 A/B 混音台、Lenis 平滑捲動 |

## 為什麼需要這套技能？（與官方 `greensock/gsap-skills` 的分工）

- **GreenSock 官方 [`greensock/gsap-skills`](https://skills.sh/greensock/gsap-skills/gsap-core)（*必須先安裝的基礎技能*）：** 負責底層 GSAP API 語法規範（`gsap-core`、`gsap-scrolltrigger`、`gsap-timeline`、`gsap-plugins`、`gsap-performance` 與框架整合）。
- **本技能包 (`immersive-web-storytelling`)（*系統架構與實戰編排層*）：** 把整頁網頁做成**「開頭電影直接無縫轉場進互動網頁，往下捲動就是播放頭」**的沉浸式體驗，提供可直接落地的商業級規範：
  1. **電影開場動畫 → FLIP 無縫轉場進入網頁：** `aicut.mov` 與 `subtutor.aicut.mov` 雙站開頭皆由 120 BPM 短片開場（Canvas 2D 火花＋Web Audio 合成音效），最後主標透過 FLIP 座標接力直接飛入首屏 `<h1>`，毫無生硬跳切感。
  2. **捲動即播放頭（`ScrollTrigger` ＋ `Lenis`）：** 視窗高度安全閘門（`PIN_MIN_H`）、多 Pin 區塊 `refreshPriority`＋`ScrollTrigger.sort()` 防錯位、無框 3D 玻璃分層拆解、全寬 16:9 劇院切換。
  3. **動態數據圖表與數據轉換：** `tabular-nums` 零抖動 KPI 跳數、`Flip` 長條圖排名換位、`DrawSVGPlugin` 折線／圓環描邊、`MorphSVGPlugin` 兩組數據平滑變形。
  4. **四層聲音混音台與媒體韌性：** 單一講話權、剪前／剪後 A/B 自動對照、人聲觸發 BGM 避讓、`IntersectionObserver` 影片節流與 R2 CDN 卡頓自動退回機制。
  5. **漸進增強與 0px 零抖動：** 無障礙 `prefers-reduced-motion` 或 JS 失效時內容依然 100% 完整可讀；`minmax(0, 1fr)` 鎖定網格避免任何點擊位移。

---

## 實機動態展示（GIF 自動循環）

> 為確保在 GitHub README 與各類裝置皆可流暢自動播放，以下皆為真實瀏覽器錄影後經 FFmpeg 兩段式調色盤最佳化的動態 GIF。

### 1. 電影開場動畫 → FLIP 無縫轉場進入正式網頁（`aicut.mov` ／ `subtutor.aicut.mov` 雙站招牌）
> 全螢幕電影片頭伴隨衝擊波與火花砸入雙行主標後，透過 FLIP 計算精準飛向首屏 `<h1>` 並直接淡出遮罩、無縫接軌下方互動時間軸——完整實現「影片最後直接轉場進網頁」的電影感。

![電影開場無縫 FLIP 轉場進網頁](assets/demos/aicut-intro-handoff.gif)

### 2. 捲動釘選 3D 透明 5 層軌道拆解（`aicut.mov`）
> 在視窗安全高度保護下透過 `ScrollTrigger` 釘選，往下捲動時依序亮起並展開 5 層 `preserve-3d` 半透明玻璃軌（音效 → 背景音樂 → 轉場 → 旁白 → 主畫面）。

![捲動釘選 3D 透明分層動畫](assets/demos/aicut-3d-anatomy.gif)

### 3. 全寬 16:9 Motion Reel 劇院捲動切換（`aicut.mov`）
> 向下捲動同步切換頂部 4 個分頁與全寬 16:9 `object-fit: contain` 劇院播放，並以 `refreshPriority` 確保位於 3D 拆解區塊下方仍精準觸發。

![全寬 16:9 劇院捲動切換動畫](assets/demos/aicut-theater.gif)

### 4. 釘選互動「選字剪輯」與波形漣漪收合（`subtutor.aicut.mov`）
> 僅在高度 ≥ `880px` 釘選：隨捲動觸發 `Ctrl+Delete` 快捷鍵彈出，左側實機錄影與右側逐字稿時間軸同步漣漪收合（`-1.92 秒`）。

![選字剪輯互動與波形收合動畫](assets/demos/subtutor-wordcut.gif)

---

## 高解析關鍵截圖（`1440×900`）

### 1. `aicut.mov` — Hero 互動舞台與時間碼 Dock
![aicut.mov Hero Stage](assets/screenshots/aicut-hero.png)

### 2. `aicut.mov` — 3D 透明分層聚焦細節
![aicut.mov 3D Layer Anatomy](assets/screenshots/aicut-anatomy-3d.png)

### 3. `aicut.mov` — 全寬 16:9 劇院分頁切換細節
![aicut.mov Motion Reel Theater](assets/screenshots/aicut-theater.png)

### 4. `subtutor.aicut.mov` — 深色琥珀時間軸首屏與 A/B 波形對照
![subtutor.aicut.mov Hero](assets/screenshots/subtutor-hero.png)

### 5. `subtutor.aicut.mov` — 釘選選字剪輯雙欄舞台
![subtutor.aicut.mov Word-Cut Pin](assets/screenshots/subtutor-wordcut.png)

---

## 前置條件與安裝方式

**步驟 1（必裝）：** 請先安裝 GreenSock 官方基礎技能包，確保 AI 具備正確的底層 GSAP 與 ScrollTrigger 語法知識：

```bash
# 安裝完整官方 GSAP 基礎技能包（推薦）
npx skills add greensock/gsap-skills

# 或安裝沉浸式網頁必備核心子技能
npx skills add greensock/gsap-skills --skill gsap-core gsap-scrolltrigger gsap-timeline gsap-plugins gsap-performance
```

**步驟 2：** 安裝本沉浸式網頁技能包：

```bash
npx skills add kevintsai1202/immersive-web-skills
```

或手動將本目錄下的 `skills/immersive-web-storytelling` 複製到你的 Agent 技能目錄：

- **Claude Code：** `~/.claude/skills/immersive-web-storytelling`
- **Antigravity / Agents：** `~/.agents/skills/immersive-web-storytelling`

---

## 目錄結構與參考模組

```text
.
├── README.md                                  # English (預設主頁)
├── README.zh-TW.md                            # 繁體中文
├── README.zh-CN.md                            # 简体中文
├── README.ja.md                               # 日本語
├── assets/
│   ├── demos/                                 # 實機錄製高畫質動態 GIF 展示
│   └── screenshots/                           # 1440x900 高解析關鍵網頁截圖
└── skills/
    └── immersive-web-storytelling/
        ├── SKILL.md                           # 核心五原則、前置條件與模組路由表
        └── references/
            ├── cinema-intro-handoff.md        # 120 BPM 五幕片頭、Canvas 粒子與 FLIP 轉場交棒
            ├── scroll-pin-3d-theater.md       # ScrollTrigger 釘選閘門、3D 分層、全寬劇院與 Dock
            ├── scroll-data-charts.md          # tabular-nums 跳數、Flip 排名、DrawSVG 與 MorphSVG
            ├── audio-mixer-and-media.md       # 四層聲音混音台、A/B 對照與 CDN 卡頓退回
            └── qa-and-layout-guards.md        # 實戰 7 大避坑表與多視窗自動化驗收
```

---

## 快速使用示範 Prompt

> 請使用 `immersive-web-storytelling`（搭配 `gsap-core` 與 `gsap-scrolltrigger`）打造一個深色沉浸式產品介紹頁：先用可略過的 Canvas + Web Audio 電影動畫開場並透過 FLIP 無縫轉場飛入首屏 `<h1>`，接著實作受 `PIN_MIN_H` 保護的 3D 透明分層拆解與隨捲動推進的時間碼 Dock，並確保開啟 `prefers-reduced-motion` 時所有內容仍完整可讀。
