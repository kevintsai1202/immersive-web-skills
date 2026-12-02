# 電影級片頭與 FLIP 無縫交棒（Cinema Intro & FLIP Handoff）

提煉自 `aicut.mov/assets/intro.js` 與 `subtutor.aicut.mov/js/intro.js`。

## 1. 首次造訪防首屏閃現（Anti-FOUC Gate）

在 `<head>` 放一段同步極短腳本，只在「未開啟減少動態 + 無深連結錨點 + 尚未看過片頭」時先掛上 `intro-pending` 遮罩：

```html
<script>
try {
  if (!matchMedia('(prefers-reduced-motion: reduce)').matches
      && (!location.hash || location.hash === '#hero')
      && localStorage.getItem('site_intro_seen_v1') !== '1') {
    document.documentElement.classList.add('intro-pending');
  }
} catch (e) {}
</script>
```

- 回訪使用者、從錨點進來（如 `#curriculum`）、或 `prefers-reduced-motion: reduce` 一律直接顯示主網頁。
- 首屏保留「▶ 有聲重播片頭」按鈕，讓使用者隨時可手動重看。

## 2. 120 BPM 電影五幕結構（12–16 秒）

- **Act 1｜空間進場**：3D 透視網格＋時間軸／核心舞台以 `rotateX` 仰角俯衝進場，HUD 時間碼（`00:00:00:00`）啟動。
- **Act 2｜痛點掃描 × 剃刀快切**：播放頭掃描標紅問題區塊 → 閃白＋雷射切下＋Canvas 火花噴射＋收合動畫。
- **Act 3｜核心亮點爆發**：真實產品影片卡從 3D 空間飛入，中央搭配 2–3 拍大字 Kinetic Slam（使用 `xPercent: -50, yPercent: -50` 精準置中，避免 GSAP 覆蓋 CSS `translate(-50%,-50%)`）。
- **Act 4｜品牌主標震撼砸入**：震動容器（`#introShake`）＋衝擊波光環＋200+ 顆 Canvas 重力火花。
- **Act 5｜FLIP 無縫交棒至首屏 `#heroTitle`**：
  - 動態量測 `#heroTitle.getBoundingClientRect()` 與 `#introTitle` 的中心點與寬度比。
  - **關鍵防重疊技巧**：交棒前將 `#introTitle` 寬度對齊 `#heroTitle` 寬度（避免兩行主標超出左欄、蓋到右側 Hero 互動卡片），平滑移動縮放至完全重合後淡出片頭遮罩、顯示 `#heroTitle`。

## 3. Canvas 2D 粒子與 Web Audio 即時合成（零外部音檔）

- **Canvas 2D**：以 `Math.min(2, devicePixelRatio)` 鎖定倍率，整合背景浮塵（Motes）與關鍵節拍爆發火花（Sparks，含重力與阻尼）。
- **Web Audio API**：完全不依賴外部 MP3 即可合成 120 BPM 底鼓、轉場 Whoosh、剃刀金屬切音、主標重擊 Sub-bass；片頭結束後立即釋放音訊節點。
- **略過機制**：同時綁定「略過按鈕」、`Esc` 鍵、滾輪（`wheel`）與觸控捲動（`touchmove`），任一觸發立刻收合片頭並寫入 `localStorage`。
