# 四層聲音混音台與媒體韌性（Audio Mixer & Media Resilience）

提煉自 `subtutor.aicut.mov`（`js/sound.js`、`js/core.js`）與 `aicut.mov`。

## 1. 四層聲音架構與單一講話權

沉浸式產品頁若有多支影片、A/B 語音示範與背景音樂，必須由單一混音台統一調度：

1. **剪前／剪後對照音軌（A/B Demo）**：捲到該幕且已開聲時，自動輪播「剪前 → 剪後」（例如放完兩輪即停，30 秒內回訪不重播），讓使用者直接聽見產品效果差異；一段開始播即預載下一段。
2. **實機錄影原音**：僅在沒有 A/B 對照的幕次播放，避免雙重人聲打架。
3. **Web Audio 合成 UI 音效**：按鈕點擊、剃刀切音、卡片切換，延遲極低且不佔頻寬。
4. **背景音樂（BGM）**：有人聲講話時自動壓低至 **20%**（Audio Ducking），安靜處平滑回升。

- **講話權規則**：同一時間永遠只有「畫面中央那一幕」可以發聲；片頭播放期間壓住其他全部音軌。
- **預設靜音與記憶**：遵循瀏覽器 Autoplay 限制預設靜音；頂列喇叭鈕與首屏「開聲音看」雙向同步並記憶於瀏覽器。

## 2. 影片進出視窗自動節流（IntersectionObserver）

整頁有多支 `<video>` 時，絕不可全部同時 `autoplay`，否則會拖垮主執行緒與網路連線：

```js
const io = new IntersectionObserver((entries) => {
  entries.forEach((entry) => {
    const v = entry.target;
    if (entry.isIntersecting) v.play().catch(() => {});
    else v.pause();
  });
}, { threshold: 0.3 });
document.querySelectorAll('.auto-vid').forEach((v) => io.observe(v));
```

- 單支背景展示短片建議壓在 `≤ 3 MB`、使用 `-movflags +faststart`，並提供 `poster` 封面圖避免載入瞬間黑畫面。

## 3. CDN 媒體加速與卡頓自動退回（Stall Watchdog）

實戰中邊緣網路或 HTTP/3 偶爾會出現「收到標頭卻卡住不傳資料」的停滯現象：
- **音檔停滯重試**：若目標音檔 `4 秒` 內未進入播放，附加 `?retry=N` 重試（最多 2 次），仍失敗則略過走下一段不卡死流程。
- **R2 CDN 退回本地備份**：於 `<meta name="promo-media-base">` 指定 CDN 根網址，同時在 `WeakMap` 記下原始相對路徑 `media/...`；若觸發 `error` 或開播 `8 秒` 內 `readyState < 2`，自動切換回同站備份繼續播放。
