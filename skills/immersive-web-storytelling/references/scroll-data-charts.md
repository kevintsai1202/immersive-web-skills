# 動態數據圖表與數據轉換效果（Scroll Data Charts & Transitions）

結合 **GSAP**、**ScrollTrigger**、**DrawSVGPlugin**、**MorphSVGPlugin** 與 **Flip**，打造電影級且零抖動的動態數據視覺化與狀態轉換。

---

## 1. KPI 大字零抖動跳數與數據切換（Before → After）

在 CSS 加上 `font-variant-numeric: tabular-nums;`，鎖定等寬數字寬度，確保跳數時不會左右晃動或推擠版面。

```css
.kpi-num {
  font-variant-numeric: tabular-nums;
  font-feature-settings: "tnum" 1;
}
```

```js
/**
 * 讓 KPI 數字從目前值平滑跳轉到目標值（支援 Before -> After 數據切換）
 * @param {HTMLElement} el - 顯示數字的 DOM 元素
 * @param {number} targetVal - 目標數值
 * @param {{ suffix?: string, decimals?: number, duration?: number }} opts
 */
function animateKpiValue(el, targetVal, { suffix = "", decimals = 0, duration = 1.1 } = {}) {
  const current = Number(el.dataset.val ?? 0);
  const proxy = { val: current };
  const snapStep = decimals > 0 ? Math.pow(10, -decimals) : 1;

  gsap.to(proxy, {
    val: targetVal,
    duration,
    ease: "power2.out",
    snap: { val: snapStep },
    onUpdate: () => {
      el.textContent = proxy.val.toLocaleString("en-US", {
        minimumFractionDigits: decimals,
        maximumFractionDigits: decimals,
      }) + suffix;
    },
    onComplete: () => {
      el.dataset.val = String(targetVal);
    },
  });
}
```

- 進場時可用 `ScrollTrigger.create({ trigger: kpiWrap, start: "top 80%", once: true, onEnter: () => animateKpiValue(...) })`。
- 切換不同年份或方案時，直接再次呼叫 `animateKpiValue(el, nextVal)`，數字會從當前值平順過渡過去。

---

## 2. 長條圖生長與排名換位轉換（Bar Growth & Flip Rank Swap）

### 進場生長
對 `<rect>` 或長條 `<div>` 設定基準點（水平條 `transformOrigin: "left center"` 用 `scaleX`，垂直柱 `transformOrigin: "center bottom"` 用 `scaleY`），配合 `stagger` 做出依序彈出效果：

```js
gsap.from(".bar-fill", {
  scaleX: 0,
  transformOrigin: "left center",
  duration: 0.75,
  stagger: 0.08,
  ease: "power3.out",
  scrollTrigger: { trigger: ".bar-chart", start: "top 78%", once: true },
});
```

### 排名換位賽跑（Flip）
切換資料維度（例如「依時間」切換成「依效率」）時，用 `Flip` 讓長條平滑滑動到新名次，同時連動寬度與數字變化：

```js
gsap.registerPlugin(Flip);

/**
 * 切換長條圖資料並執行排名平滑換位動畫
 * @param {HTMLElement} listEl - 長條圖容器
 * @param {Array<{ id: string, pct: number, value: number }>} nextData - 新資料（已排序）
 */
function switchBarRanking(listEl, nextData) {
  const state = Flip.getState(listEl.querySelectorAll(".bar-row"));

  // 依新順序重排 DOM 節點並更新長度與數字
  nextData.forEach((item) => {
    const row = listEl.querySelector(`[data-id="${item.id}"]`);
    if (!row) return;
    listEl.appendChild(row);
    gsap.to(row.querySelector(".bar-fill"), { width: `${item.pct}%`, duration: 0.55, ease: "power2.out" });
    animateKpiValue(row.querySelector(".bar-val"), item.value);
  });

  Flip.from(state, {
    duration: 0.65,
    ease: "power3.inOut",
    stagger: 0.04,
  });
}
```

---

## 3. 折線／面積圖與圓環描邊（`DrawSVGPlugin`）

自 GSAP 3.13+ 起，所有進階插件（包含 `DrawSVGPlugin`、`MorphSVGPlugin`、`Flip`、`SplitText`）已全面免費，直接從 CDN 載入並 `gsap.registerPlugin(DrawSVGPlugin)` 即可。

```js
gsap.registerPlugin(ScrollTrigger, DrawSVGPlugin);

const tl = gsap.timeline({
  scrollTrigger: {
    trigger: "#trendChart",
    start: "top 75%",
    end: "+=900",
    scrub: 0.6, // 跟隨捲動進度繪製；若要播一次改用 once: true
  },
});

tl.from(".chart-line", { drawSVG: "0%", duration: 1.2, ease: "none" })
  .from(".chart-area", { opacity: 0, duration: 0.6 }, "<+0.25")
  .from(".donut-arc", { drawSVG: "0%", stagger: 0.12, duration: 0.8, ease: "power2.out" }, "<");
```

- 圓環進度圖記得讓起始圓弧旋轉 `-90deg`（從 12 點鐘方向順時針描邊）。

---

## 4. 兩組數據曲線平滑變形（`MorphSVGPlugin` ＋ JSON 驅動）

當使用者點擊切換分頁，或捲動經過不同章節時，用 `MorphSVGPlugin` 將「同一條曲線路徑與底下漸層面積」直接變形為另一組數據：

```js
gsap.registerPlugin(MorphSVGPlugin);

const DATASETS = {
  manual: {
    linePath: "M0,220 C120,210 240,195 360,180 C480,165 600,150 720,140",
    areaPath: "M0,220 C120,210 240,195 360,180 C480,165 600,150 720,140 L720,260 L0,260 Z",
    kpi: 18,
  },
  aiAuto: {
    linePath: "M0,220 C120,180 240,115 360,78 C480,45 600,26 720,14",
    areaPath: "M0,220 C120,180 240,115 360,78 C480,45 600,26 720,14 L720,260 L0,260 Z",
    kpi: 340,
  },
};

/** 切換圖表情境：曲線與面積同步 Morph 變形，並連動更新 KPI */
function morphChartDataset(key) {
  const d = DATASETS[key];
  if (!d) return;
  gsap.to("#mainLine", { morphSVG: d.linePath, duration: 0.85, ease: "power3.inOut" });
  gsap.to("#mainArea", { morphSVG: d.areaPath, duration: 0.85, ease: "power3.inOut" });
  animateKpiValue(document.getElementById("chartKpi"), d.kpi, { suffix: "%" });
}
```

> 若要極輕量化、不想額外載入 `MorphSVGPlugin`，也可以預先固定 `<path>` 的節點數量與指令結構（如同樣 6 段 `C` 貝茲曲線），GSAP 核心就能直接對路徑 `attr: { d: nextPath }` 做平滑補間！

---

## 5. 複雜統計圖整合與避坑守則

- **D3.js ＋ GSAP 分工**：需要自動算複雜座標軸、堆疊區間、桑基圖（Sankey）或力導向圖時，用 **D3.js** 產出乾淨 SVG DOM，再交給 **GSAP** 做進場、捲動與狀態轉換動畫。
- **四項必守規則**：
  1. **等寬數字防抖動**：所有跳數 KPI、百分比、時間軸數值一律套用 `font-variant-numeric: tabular-nums`。
  2. **SVG `viewBox` 安全留白**：預留上方與右側空間給尖峰圓點與浮動標籤，避免動畫撐到極值時被裁切。
  3. **無障礙降級（`prefers-reduced-motion`）**：偵測開啟減少動態時跳過補間過程，直接填入最終目標數值、寬度與路徑 `d`。
  4. **效能節流**：大量圓點或粒子統計圖（> 300 顆）改用 `<canvas>` 搭配 GSAP 驅動資料物件重繪，避免高頻重排 SVG DOM。
