<p align="center">
  <a href="README.md">English</a> |
  <a href="README.zh-TW.md">繁體中文</a> |
  <a href="README.zh-CN.md">简体中文</a> |
  <strong>日本語</strong>
</p>

# Immersive Web Storytelling Skills

> ノート PC での見切れ・レイアウト崩れ・アクセシビリティの空白画面を徹底排除。**オープニング映像がそのまま本編 Web ページへシームレスに繋がり、スクロールがプレイヘッドになる**没入型ページを作る Agent Skill —— 本番実例 **[aicut.mov](https://aicut.mov)** と **[subtutor.aicut.mov](https://subtutor.aicut.mov)** から体系化しました。

---

## 1. 解決したい課題（なぜ AI が書く GSAP ページは本番で崩れるのか？）

GSAP の基本構文を知っていても、AI に没入型サイトを作らせると本番環境で次の 5 つの失敗が頻発します：

1. **イントロと本編の断絶・毎回再生・画面ロック：** オープニング映像が急に切れて本編へ飛ぶ、リロードのたびに強制再生される、あるいは読み込み失敗時にオーバーレイが消えず閲覧不能になる。
2. **ノート PC 画面でのピン留め見切れ：** `min-width` しか見ないため、`1366×768` や 125% スケーリングのノート PC で `ScrollTrigger` (`pin: true`) の下部が画面外に切れる。
3. **複数 Pin の座標ズレ・中央見出しの位置ズレ：** 1 ページに複数の `pin` を置くと計算位置が衝突し、GSAP が CSS の `translate(-50%, -50%)` を上書きして見出しがズレる。
4. **動画の同時再生負荷・音声の衝突・CDN 停止：** 複数 `<video>` の同時再生でメインスレッドが重くなり、音声と BGM が重なって聞きづらく、エッジ停止時に真っ黒なまま固まる。
5. **レイアウトシフト・モーション軽減時の空白：** タブ切替でグリッド幅がガタつき、`prefers-reduced-motion` 有効時に `opacity: 0` のまま要素が消えてしまう。

---

## 2. このスキルが解決すること（先に実稼働の成果を見る）

このスキルは GSAP の上位レイヤーとして**実戦済みの本番アーキテクチャと安全ゲート**を提供します：

- **シネマイントロ → 本番 Web へのシームレス FLIP トランジション：** 120 BPM・スキップ可能なショートフィルム（Canvas 2D 火花＋Web Audio 合成音）で始まり、最後にタイトルが FLIP 座標計算で直接 Hero `<h1>` へ飛び込みます（`intro-pending` チラつき防止＋`localStorage` 記憶）。
- **ビューポート安全ゲート付きスクロール演出：** `PIN_MIN_H`（`880px`）でノート PC の見切れを防ぎ、複数 Pin を降順 `refreshPriority` ＋ `ScrollTrigger.sort()` で整列。フレームレス 3D 透過レイヤーとフルワイド 16:9 シアターを実現します。
- **ゼロジッター動的データチャート変換：** `tabular-nums` カウントアップ、`Flip` 順位入れ替え、`DrawSVGPlugin` 曲線描画、`MorphSVGPlugin` データモーフィングを統合。
- **4 層オーディオミキサー、R2 CDN 高速化＆トラフィック削減：** 単一スピーカー排他制御、前後 A/B 比較、音声連動 BGM ダッキング（20%）に加え、大容量画像・MP4 を **Cloudflare R2（転送料金ゼロ）＋ Edge CDN `immutable` キャッシュ＆`206` 範囲ストリーミング**へ分離し、`IntersectionObserver` 制御と CDN フォールバックを組み合わせています。
- **0px レイアウトシフト＆プログレッシブ・エンハンスメント：** `minmax(0, 1fr)` でガタつきをゼロにし、JS 無効・モーション軽減設定でも 100% 閲覧可能です。

### オンライン実例サイト（Live Examples）

| サイト名 | URL | 主な没入型 Web テクニック |
| :--- | :--- | :--- |
| **AI Cut Movie** | **[https://aicut.mov](https://aicut.mov)** | 120 BPM Canvas ＋ Web Audio シネマイントロ → FLIP ハンドオフ、スクロール連動 3D 透過レイヤー、16:9 シアター |
| **字導字演 SubTutor** | **[https://subtutor.aicut.mov](https://subtutor.aicut.mov)** | イントロ → `<h1>` シームレス FLIP 移行、`PIN_MIN_H`（880px）ピン保護、4 層 A/B ミキサー、Lenis スクロール |

### 実機モーションデモ（自動再生 GIF）

#### シネマイントロ → 本番 Web Hero へのシームレス FLIP トランジション（`aicut.mov` / `subtutor.aicut.mov`）
> **両サイト共通の看板ギミック**：全画面オープニング映像が衝撃波と火花を伴ってタイトルを打ち出した直後、FLIP によりタイトルがそのまま Hero `<h1>` の位置・サイズへ移動し、下のタイムライン操作画面へシームレスに繋がります。

![シネマイントロから Hero へのシームレス FLIP 移行](assets/demos/aicut-intro-handoff.gif)

#### スクロールピン留め 3D 透過 5 層レイヤー分解（`aicut.mov`）
> 高さを守る `ScrollTrigger` ピン内で、スクロールに合わせて 5 層の `preserve-3d` ガラス軌道（効果音 → BGM → トランジション → ナレーション → メイン映像）が順次展開・フォーカスされます。

![スクロール連動 3D 透過レイヤー分解デモ](assets/demos/aicut-3d-anatomy.gif)

#### フルワイド 16:9 モーションリールシアター（`aicut.mov`）
> スクロールに連動して上部 4 タブとフルワイド 16:9 `object-fit: contain` シアターが切り替わります（上の 3D セクションより低い `refreshPriority` で座標ズレを防止）。

![フルワイド 16:9 シアター連動デモ](assets/demos/aicut-theater.gif)

#### ピン留め「文字選択カット」＆波形リップル収縮（`subtutor.aicut.mov`）
> 画面高さ ≥ `880px` でピン留めされ、`Ctrl+Delete` ショートカット表示に合わせて左側の実機録画と右側の文字起こしタイムラインが同期して `-1.92 秒` 収縮します。

![文字選択カットと波形収縮デモ](assets/demos/subtutor-wordcut.gif)

### 高解像度スクリーンショット（`1440×900`）

| `aicut.mov` Hero＆Dock | `aicut.mov` 3D レイヤー詳細 | `aicut.mov` 16:9 シアター |
| :---: | :---: | :---: |
| ![aicut Hero](assets/screenshots/aicut-hero.png) | ![aicut 3D](assets/screenshots/aicut-anatomy-3d.png) | ![aicut Theater](assets/screenshots/aicut-theater.png) |

| `subtutor.aicut.mov` タイムライン＆音声 A/B Hero | `subtutor.aicut.mov` 文字選択カット 2 カラムステージ |
| :---: | :---: |
| ![subtutor Hero](assets/screenshots/subtutor-hero.png) | ![subtutor Wordcut](assets/screenshots/subtutor-wordcut.png) |

---

## 3. スキル詳細（アーキテクチャ・導入手順・リファレンス一覧）

### 公式 `greensock/gsap-skills` との役割分担

- **GreenSock 公式 [`greensock/gsap-skills`](https://skills.sh/greensock/gsap-skills/gsap-core)（*事前にインストール必須の基盤スキル*）：** GSAP コア API（`gsap-core`、`gsap-scrolltrigger`、`gsap-timeline`、`gsap-plugins`、`gsap-performance`、フレームワーク連携）を担当します。
- **本パッケージ (`immersive-web-storytelling`)（*設計＆演出レイヤー*）：** ページ全体のシネマイントロ接続、スクロール連動ピン制御、オーディオミキサー、動的データチャート、およびレイアウト QA ガードを担当します。

### 前提条件とインストール手順

**ステップ 1（必須）：** まず GreenSock 公式基盤スキルをインストールしてください：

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

### ディレクトリ構成とリファレンス一覧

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
            ├── audio-mixer-and-media.md       # 4 層ミキサー、R2 CDN 206 範囲配信・トラフィック削減・フォールバック
            └── qa-and-layout-guards.md        # 実戦トラブル対策 7 選＆マルチビューポート検証
```

### クイックプロンプト例

> `immersive-web-storytelling`（および `gsap-core`・`gsap-scrolltrigger`）を使ってダークモードの没入型プロダクト紹介ページを作成してください。スキップ可能な Canvas ＋ Web Audio シネマイントロから FLIP で直接 Hero `<h1>` へ遷移し、`PIN_MIN_H` 保護付きの 3D 透過レイヤー分解とスクロール連動タイムコード Dock を実装してください（`prefers-reduced-motion` 有効時でも全コンテンツ閲覧可能にすること）。
