# 捲動即播放頭：ScrollTrigger 釘選、3D 分層與劇院切換

提煉自 `aicut.mov`（`#anatomy-3d`、`#fx-showcase`）與 `subtutor.aicut.mov`（`js/core.js`）。

## 1. 視窗尺寸與高度安全閘門（`PIN_MIN_H`）

釘選（`pin: true`）最常見的災難是在 1366×768 或 1080p 開 125%/150% 縮放的筆電上，把舞台底部切到視窗或底部 Dock 之下。

```js
const PIN_MIN_H = 880; // 依實際釘選舞台最高需求量測而定
const mm = gsap.matchMedia();
mm.add(`(min-width: 1024px) and (min-height: ${PIN_MIN_H}px)`, () => {
  const st = ScrollTrigger.create({
    trigger: sectionEl,
    start: "top 64px", // 讓出頂部固定導覽列高度
    end: "+=2100",
    pin: true,
    anticipatePin: 1,
    refreshPriority: 2,
    onUpdate: (self) => updateByProgress(self.progress),
  });
  return () => st.kill();
});
```

- 矮視窗與手機自動走不釘選的流式／按鈕點擊切換模式，確保內容 100% 可看可操作。

## 2. 多個 Pin 區塊並存必做：`refreshPriority` ＋ `ScrollTrigger.sort()`

當同一頁有 2 個以上釘選區塊（例如上方的「3D 圖層拆解」＋下方的「全寬電影劇院」）：
1. **由上往下遞減設定 `refreshPriority`**（上方設 `2`，下方設 `1`），避免上方區塊還沒加上 `pin-spacer` 高度時，下方就先算錯觸發座標。
2. **全部註冊完後執行**：
   ```js
   ScrollTrigger.sort();
   ScrollTrigger.refresh();
   ```
3. **點擊分頁卡平滑同步捲動位置**：在釘選狀態下，點擊任一圖層或影片分頁卡時，直接計算對應 `progress` 並 `window.scrollTo({ top: st.start + (st.end - st.start) * targetProgress, behavior: 'smooth' })`，讓點擊與捲動永遠保持單一真相來源（Single Source of Truth）。

## 3. 無框 3D 透明圖層拆解（3D Layer Anatomy）

- 外層容器設 `perspective: 1100px`，內層 Rig 設 `transform-style: preserve-3d; transform: rotateY(-22deg) rotateX(11deg);`。
- 每層玻璃板使用半透明背景 `rgba(8,13,28,0.16)`、鮮明彩色邊框與獨立 CSS 變數 `--tz / --tx / --ty` 展開間距。
- 捲動區段建議切分：`0–10%` 合併成片 → `10–90%` 依序聚焦第 1～N 層（聚焦層前移放大＋亮光，其餘微暗）→ `90–100%` 全層展開。

## 4. 全寬 16:9 劇院切換（取代傾斜網格卡片）

- 避免在多欄卡片上做不對稱視差（容易讓畫面看起來歪斜凌亂）。
- 改用**「單行精簡標題 ＋ 頂部橫排分頁切換列 ＋ 下方全寬 `object-fit: contain` 16:9 影片舞台」**，確保所有 16:9 影片文字與邊緣零裁切，並同步切換上方分頁高亮與右下編號進度。

## 5. 底部懸浮電影時間碼 Dock

- 隨 `window.scrollY / maxScroll` 即時更新 `00:00:SS:FF` 時間碼與進度條（可選搭配 Lenis 平滑捲動並與 `gsap.ticker` 同步）。
- 預留 `padding-bottom` 確保頁尾與釘選舞台底部不被 Dock 遮擋。
