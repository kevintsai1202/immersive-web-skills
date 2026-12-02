<p align="center">
  <a href="README.md">English</a> |
  <strong>繁體中文</strong> |
  <a href="README.zh-CN.md">简体中文</a> |
  <a href="README.ja.md">日本語</a>
</p>

# Immersive Web Storytelling Skills（沉浸式電影級網頁技能包）

> 拒絕筆電裁切、版面跳動或無障礙黑屏！把產品頁打造成**「開頭電影直接無縫轉場進互動網頁，往下捲動就是播放頭」**的沉浸式體驗——完整提煉自真實上線範例 **[aicut.mov](https://aicut.mov)** 與 **[subtutor.aicut.mov](https://subtutor.aicut.mov)**。

---

## 1. 真實痛點（為什麼 AI 寫出來的 GSAP 網頁總是翻車？）

就算 AI 會寫基本的 GSAP 語法，做出來的沉浸式網頁上線後仍常遇到這 5 大災難：

1. **片頭動畫與網頁斷裂、重整重播或卡死首屏：** 電影動畫播完突然閃跳到首頁、每次重整都強迫重看，或載入失敗時遮罩蓋死整頁無法閱讀。
2. **筆電矮視窗下釘選舞台直接被切斷：** 只檢查 `min-width` 卻沒防視窗高度，導致 `ScrollTrigger` 在 `1366×768` 或 125% 縮放筆電上把舞台底部切到螢幕或時間軸外。
3. **多個 Pin 區塊互相打架、置中標題跑偏：** 同頁兩個 `pin: true` 座標算錯互蓋，或 GSAP 動畫覆蓋了 CSS `translate(-50%, -50%)`，讓置中大字偏到右下角。
4. **影片多軌互拖效能、聲音打架與 CDN 卡死：** 多支 `<video>` 同時開播拖垮瀏覽器、旁白與配樂混成一團，或邊緣節點卡頓導致影片永久黑屏。
5. **互動切換造成版面跳動與無障礙空白：** 點擊切換分頁就撐寬撐高推擠整頁，或使用者開啟 `prefers-reduced-motion` 後元素卡在 `opacity: 0` 一片空白。

---

## 2. 這套技能解決了什麼（先看實際解決成果）

這套技能在 GSAP 之上補齊整套**實戰工程架構與防禦閘門**：

- **電影開場動畫 → FLIP 無縫轉場進入網頁：** 開頭由 120 BPM 短片（Canvas 2D 火花＋Web Audio 合成音效）開場，主標透過 FLIP 座標接力直接飛入首屏 `<h1>`，搭配 `intro-pending` 防閃現與 `localStorage` 記憶。
- **視窗安全的捲動編排：** 以 `PIN_MIN_H`（`880px`）保護筆電視窗，多 Pin 區塊嚴格用遞減 `refreshPriority`＋`ScrollTrigger.sort()` 排序，結合無框 3D 透明分層拆解與零裁切 16:9 劇院切換。
- **零抖動動態數據圖表轉換：** 結合 `tabular-nums` 等寬跳數、`Flip` 長條圖排名換位、`DrawSVGPlugin` 折線／圓環描邊與 `MorphSVGPlugin` 數據平滑變形。
- **四層聲音混音台、R2 CDN 加速與降流量架構：** 遵守預設靜音與單一講話權、剪前／剪後 A/B 自動對照、人聲壓低 BGM（20%），將大量圖影抽離至 **Cloudflare R2（0 出口流量費）＋ Edge CDN `immutable` 長效快取與 `206` 分段串流**，搭配 `IntersectionObserver` 進視窗才播與卡頓自動退回機制。
- **0px 零位移與漸進增強：** 用 `minmax(0, 1fr)` 鎖死互動網格；關閉 JS 或減少動態時 100% 內容完整可讀。

### 線上實戰範例網站

| 網站名稱 | 線上網址 | 核心沉浸式網頁技巧 |
| :--- | :--- | :--- |
| **AI Cut Movie** | **[https://aicut.mov](https://aicut.mov)** | 120 BPM Canvas + Web Audio 電影片頭 → FLIP 交棒首屏、捲動釘選 3D 透明分層、全寬 16:9 劇院切換 |
| **字導字演 SubTutor** | **[https://subtutor.aicut.mov](https://subtutor.aicut.mov)** | 開場片頭 → `<h1>` FLIP 無縫轉場、`PIN_MIN_H`（880px）高度保護釘選、四層 A/B 混音台、Lenis 平滑捲動 |

### 實機動態展示（GIF 自動循環）

#### 電影開場動畫 → FLIP 無縫轉場進入正式網頁（`aicut.mov` ／ `subtutor.aicut.mov` 雙站招牌）
> 全螢幕電影片頭伴隨衝擊波與火花砸入雙行主標後，透過 FLIP 計算精準飛向首屏 `<h1>` 並直接淡出遮罩、無縫接軌下方互動時間軸——完整實現「影片最後直接轉場進網頁」的電影感。

![電影開場無縫 FLIP 轉場進網頁](assets/demos/aicut-intro-handoff.gif)

#### 捲動釘選 3D 透明 5 層軌道拆解（`aicut.mov`）
> 在視窗安全高度保護下透過 `ScrollTrigger` 釘選，往下捲動時依序亮起並展開 5 層 `preserve-3d` 半透明玻璃軌（音效 → 背景音樂 → 轉場 → 旁白 → 主畫面）。

![捲動釘選 3D 透明分層動畫](assets/demos/aicut-3d-anatomy.gif)

#### 全寬 16:9 Motion Reel 劇院捲動切換（`aicut.mov`）
> 向下捲動同步切換頂部 4 個分頁與全寬 16:9 `object-fit: contain` 劇院播放，並以 `refreshPriority` 確保位於 3D 拆解區塊下方仍精準觸發。

![全寬 16:9 劇院捲動切換動畫](assets/demos/aicut-theater.gif)

#### 釘選互動「選字剪輯」與波形漣漪收合（`subtutor.aicut.mov`）
> 僅在高度 ≥ `880px` 釘選：隨捲動觸發 `Ctrl+Delete` 快捷鍵彈出，左側實機錄影與右側逐字稿時間軸同步漣漪收合（`-1.92 秒`）。

![選字剪輯互動與波形收合動畫](assets/demos/subtutor-wordcut.gif)

### 高解析關鍵截圖（`1440×900`）

| `aicut.mov` Hero 舞台與 Dock | `aicut.mov` 3D 透明分層細節 | `aicut.mov` 16:9 劇院細節 |
| :---: | :---: | :---: |
| ![aicut Hero](assets/screenshots/aicut-hero.png) | ![aicut 3D](assets/screenshots/aicut-anatomy-3d.png) | ![aicut Theater](assets/screenshots/aicut-theater.png) |

| `subtutor.aicut.mov` 時間軸與 A/B 波形首屏 | `subtutor.aicut.mov` 選字剪輯雙欄舞台 |
| :---: | :---: |
| ![subtutor Hero](assets/screenshots/subtutor-hero.png) | ![subtutor Wordcut](assets/screenshots/subtutor-wordcut.png) |

---

## 3. 技能細節說明（架構分工、安裝與參考模組）

### 與官方 `greensock/gsap-skills` 的分工

- **GreenSock 官方 [`greensock/gsap-skills`](https://skills.sh/greensock/gsap-skills/gsap-core)（*必須先安裝的基礎技能*）：** 負責底層 GSAP API 語法規範（`gsap-core`、`gsap-scrolltrigger`、`gsap-timeline`、`gsap-plugins`、`gsap-performance` 與框架整合）。
- **本技能包 (`immersive-web-storytelling`)（*系統架構與實戰編排層*）：** 負責全頁電影片頭交棒、捲動播放頭釘選、四層聲音混音、動態數據圖表轉換與多視窗 QA 驗收規範。

### 前置條件與安裝方式

**步驟 1（必裝）：** 請先安裝 GreenSock 官方基礎技能包：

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

### 目錄結構與參考模組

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
            ├── audio-mixer-and-media.md       # 四層混音台、R2 CDN 206 分段串流、降流量與卡頓退回
            └── qa-and-layout-guards.md        # 實戰 7 大避坑表與多視窗自動化驗收
```

### 快速使用示範 Prompt

> 請使用 `immersive-web-storytelling`（搭配 `gsap-core` 與 `gsap-scrolltrigger`）打造一個深色沉浸式產品介紹頁：先用可略過的 Canvas + Web Audio 電影動畫開場並透過 FLIP 無縫轉場飛入首屏 `<h1>`，接著實作受 `PIN_MIN_H` 保護的 3D 透明分層拆解與隨捲動推進的時間碼 Dock，並確保開啟 `prefers-reduced-motion` 時所有內容仍完整可讀。
