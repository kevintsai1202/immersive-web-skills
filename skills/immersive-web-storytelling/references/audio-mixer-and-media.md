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

## 3. 大量圖片與影片：Cloudflare R2 ＋ Edge CDN 加速與降流量架構

沉浸式網頁動輒包含數十支 MP4 與高解析圖，若直接塞進 Git 或應用主機靜態目錄，容易爆出頻寬流量費、單檔部署上限（如 25 MB）與多線程阻塞。`aicut.mov` 與 `subtutor.aicut.mov` 採用以下四層 CDN 降流量架構：

1. **媒體抽離至 Cloudflare R2（0 Egress 出口流量費 ＋ 部署瘦身）**：
   - 把所有 `.mp4`、`.png`、`.jpg`、`.webp` 移出網站主程式與 Git repo，統一託管至 **Cloudflare R2**（免費出口流量），網站主機只保留輕量 HTML / CSS / JS，秒速完成部署。
2. **支援 HTTP `206 Partial Content` 分段串流（省頻寬＋相容 Safari）**：
   - 透過 R2 自訂網域或 Cloudflare Pages Functions（如 `functions/assets/media/[[path]].js`）處理 `Range` 請求並回傳 `206 Partial Content` ＋ `Accept-Ranges: bytes`。
   - 訪客開啟頁面時瀏覽器**只抓取前幾 KB Metadata 與當前播放片段**，不會一進來就強迫下載整支影片，同時解決 iOS Safari 拒絕播放無 Range 影片的問題。
3. **Edge 長效快取（`immutable`）與自訂網域**：
   - 靜態媒體回應標頭固定設定：`Cache-Control: public, max-age=31536000, immutable` ＋ `ETag` / `304`，由全球 CDN 邊緣節點吃掉絕大多數重複流量。
   - 正式站務必綁定自訂網域（例如 `https://aicut.mov/assets/media/...`）取代會被限流的 `r2.dev` 測試網址；更新媒體時搭配內容雜湊或版本路徑讓快取自動失效。
4. **前端首屏降流量守則**：
   - 影片加 `preload="metadata"`、輕量 `poster` 封面圖與 `-movflags +faststart`（讓 moov atom 置前秒開），搭配第 2 節 `IntersectionObserver` 捲入才播放。
   - 大量圖片轉為 WebP/AVIF 並加 `loading="lazy"`，避免首屏搶頻寬。

## 4. 邊緣卡頓自動退回機制（Stall Watchdog）

實戰中邊緣網路或 HTTP/3 偶爾會出現「收到標頭卻卡住不傳資料」的停滯現象：
- **音檔停滯重試**：若目標音檔 `4 秒` 內未進入播放，附加 `?retry=N` 重試（最多 2 次），仍失敗則略過走下一段不卡死流程。
- **CDN 卡頓退回備份**：於 `<meta name="promo-media-base">` 指定 CDN 根網址，同時在 `WeakMap` 記下原始相對路徑 `media/...`；若觸發 `error` 或開播 `8 秒` 內 `readyState < 2`，自動切換回同站備份繼續播放。
