<p align="center">
  <a href="README.md">English</a> |
  <a href="README.zh-TW.md">繁體中文</a> |
  <a href="README.zh-CN.md">简体中文</a> |
  <strong>日本語</strong>
</p>

# Immersive Web Storytelling Skills

> 映画のような没入型・スクロール連動ストーリーテリング Web サイトを構築するための Agent Skill パッケージです。実運用中の本番サンプルサイト **[aicut.mov](https://aicut.mov)** と **[subtutor.aicut.mov](https://subtutor.aicut.mov)** から設計パターンを抽出しています。

## オンライン実例サイト（Live Examples）

| サイト名 | URL | 主な没入型 Web テクニック |
| :--- | :--- | :--- |
| **AI Cut Movie** | **[https://aicut.mov](https://aicut.mov)** | 120 BPM Canvas ＋ Web Audio シネマイントロ → FLIP ハンドオフ、スクロール連動 3D 透過レイヤー、16:9 シアター |
| **字導字演 SubTutor** | **[https://subtutor.aicut.mov](https://subtutor.aicut.mov)** | イントロ → `<h1>` シームレス FLIP 移行、`PIN_MIN_H`（880px）ピン保護、4 層 A/B ミキサー、Lenis スクロール |

## このスキルの役割（公式 `greensock/gsap-skills` との違い）

- **GreenSock 公式 [`greensock/gsap-skills`](https://skills.sh/greensock/gsap-skills/gsap-core)（*事前にインストール必須の基盤スキル*）：** GSAP コア API（`gsap-core`、`gsap-scrolltrigger`、`gsap-timeline`、`gsap-plugins`、`gsap-performance`、フレームワーク連携）を担当します。
- **本パッケージ (`immersive-web-storytelling`)（*アーキテクチャ＆演出レイヤー*）：** ページ全体を**「オープニング映像がそのまま本編 Web ページへシームレスに繋がり、スクロールがプレイヘッドになるタイムライン」**として設計する実践パターンを統合しています：
  1. **シネマイントロ → Web ページへのシームレス FLIP トランジション：** `aicut.mov` と `subtutor.aicut.mov` の両サイトとも、120 BPM のスキップ可能なオープニング映像（Canvas 2D 火花＋Web Audio 合成音）の最後にメイン見出しが FLIP 座標計算で直接 Hero `<h1>` へ飛び込み、途切れなく Web ページ本体へ移行します。
  2. **Scroll-as-Playhead（`ScrollTrigger` ＋ `Lenis`）：** ウィンドウ高さをチェックする `PIN_MIN_H` 安全ゲート、複数ピン留め要素に対する降順 `refreshPriority` ＋ `ScrollTrigger.sort()`、フレームレス 3D ガラスレイヤー分解、フルワイド 16:9 シアター切替。
  3. **動的データチャート＆トランジション：** `tabular-nums` によるゼロジッター KPI カウントアップ、`Flip` 棒グラフ順位入れ替え、`DrawSVGPlugin` 折れ線／ドーナツ描画、`MorphSVGPlugin` データセットモーフィング。
  4. **4 層オーディオミキサー＆メディア耐性：** 単一スピーカー排他制御、編集前後の自動 A/B 比較再生、ナレーション連動 BGM ダッキング、`IntersectionObserver` 動画スロットリング、R2 CDN 停止時のローカルフォールバック。
  5. **プログレッシブ・エンハンスメント＆レイアウトシフト 0px：** JS 無効時や `prefers-reduced-motion` 有効時でも 100% 閲覧可能、`minmax(0, 1fr)` でレイアウトズレを防止。

---

## 実機モーションデモ（自動再生 GIF）

> GitHub README 上でも確実に自動ループ再生されるよう、ブラウザ実機録画を FFmpeg の 2 パス最適パレットで軽量 GIF 化しています。

### 1. シネマイントロ → 本番 Web Hero へのシームレス FLIP トランジション（`aicut.mov` / `subtutor.aicut.mov`）
> **両サイト共通の看板ギミック**：全画面オープニング映像が衝撃波と火花を伴ってタイトルを打ち出した直後、FLIP によりタイトルがそのまま Hero `<h1>` の位置・サイズへ移動し、下のタイムライン操作画面へシームレスに繋がります。

![シネマイントロから Hero へのシームレス FLIP 移行](assets/demos/aicut-intro-handoff.gif)

### 2. スクロールピン留め 3D 透過 5 層レイヤー分解（`aicut.mov`）
> 高さを守る `ScrollTrigger` ピン内で、スクロールに合わせて 5 層の `preserve-3d` ガラス軌道（効果音 → BGM → トランジション → ナレーション → メイン映像）が順次展開・フォーカスされます。

![スクロール連動 3D 透過レイヤー分解デモ](assets/demos/aicut-3d-anatomy.gif)

### 3. フルワイド 16:9 モーションリールシアター（`aicut.mov`）
> スクロールに連動して上部 4 タブとフルワイド 16:9 `object-fit: contain` シアターが切り替わります（上の 3D セクションより低い `refreshPriority` で座標ズレを防止）。

![フルワイド 16:9 シアター連動デモ](assets/demos/aicut-theater.gif)

### 4. ピン留め「文字選択カット」＆波形リップル収縮（`subtutor.aicut.mov`）
> 画面高さ ≥ `880px` でピン留めされ、`Ctrl+Delete` ショートカット表示に合わせて左側の実機録画と右側の文字起こしタイムラインが同期して `-1.92 秒` 収縮します。

![文字選択カットと波形収縮デモ](assets/demos/subtutor-wordcut.gif)

---

## 高解像度スクリーンショット（`1440×900`）

### 1. `aicut.mov` — Hero ステージ＆タイムコード Dock
![aicut.mov Hero Stage](assets/screenshots/aicut-hero.png)

### 2. `aicut.mov` — 3D 透過レイヤーフォーカス詳細
![aicut.mov 3D Layer Anatomy](assets/screenshots/aicut-anatomy-3d.png)

### 3. `aicut.mov` — 16:9 シアタータブ連動詳細
![aicut.mov Motion Reel Theater](assets/screenshots/aicut-theater.png)

### 4. `subtutor.aicut.mov` — ダークアンバー編集タイムライン＆音声 A/B Hero
![subtutor.aicut.mov Hero](assets/screenshots/subtutor-hero.png)

### 5. `subtutor.aicut.mov` — 文字選択カット 2 カラムステージ
![subtutor.aicut.mov Word-Cut Pin](assets/screenshots/subtutor-wordcut.png)

---

## 前提条件とインストール手順

**ステップ 1（必須）：** まず GreenSock 公式基盤スキルをインストールし、正確な GSAP / ScrollTrigger 構文をエージェントに読み込ませてください：

```bash
# 公式 GSAP 基盤スキル一式をインストール（推奨）
npx skills add greensock/gsap-skills

# または没入型 Web に必要なコアスキルのみインストール
npx skills add greensock/gsap-skills --skill gsap-core gsap-scrolltrigger gsap-timeline gsap-plugins gsap-performance
```

**ステップ 2：** 本没入型 Web スキルパッケージをインストールします：

```bash
npx skills add kevintsai1202/immersive-web-skills
```

または、`skills/immersive-web-storytelling` フォルダをエージェントのスキルディレクトリへ手動コピーします：

- **Claude Code:** `~/.claude/skills/immersive-web-storytelling`
- **Antigravity / Agents:** `~/.agents/skills/immersive-web-storytelling`

---

## ディレクトリ構成とリファレンス一覧

```text
.
├── README.md                                  # English (デフォルト)
├── README.zh-TW.md                            # 繁體中文
├── README.zh-CN.md                            # 简体中文
├── README.ja.md                               # 日本語
├── assets/
│   ├── demos/                                 # ブラウザ録画による自動再生 GIF デモ
│   └── screenshots/                           # 1440x900 高解像度スクリーンショット
└── skills/
    └── immersive-web-storytelling/
        ├── SKILL.md                           # 5 原則、前提条件＆ルーティング表
        └── references/
            ├── cinema-intro-handoff.md        # 120 BPM 5幕イントロ、Canvas パーティクル＆FLIP ハンドオフ
            ├── scroll-pin-3d-theater.md       # ScrollTrigger ピンゲート、3D 分解、16:9 シアター＆Dock
            ├── scroll-data-charts.md          # tabular-nums KPI、Flip 順位入替、DrawSVG＆MorphSVG
            ├── audio-mixer-and-media.md       # 4 層オーディオミキサー、A/B 比較＆CDN フォールバック
            └── qa-and-layout-guards.md        # 実戦トラブル対策 7 選＆マルチビューポート検証
```

---

## クイックプロンプト例

> `immersive-web-storytelling`（および `gsap-core`・`gsap-scrolltrigger`）を使ってダークモードの没入型プロダクト紹介ページを作成してください。スキップ可能な Canvas ＋ Web Audio シネマイントロから FLIP で直接 Hero `<h1>` へ遷移し、`PIN_MIN_H` 保護付きの 3D 透過レイヤー分解とスクロール連動タイムコード Dock を実装してください（`prefers-reduced-motion` 有効時でも全コンテンツ閲覧可能にすること）。
