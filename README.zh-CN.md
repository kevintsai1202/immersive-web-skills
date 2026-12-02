<p align="center">
  <a href="README.md">English</a> |
  <a href="README.zh-TW.md">繁體中文</a> |
  <strong>简体中文</strong> |
  <a href="README.ja.md">日本語</a>
</p>

# Immersive Web Storytelling Skills（沉浸式电影级网页技能包）

> 拒绝笔记本裁切、版面跳动或无障碍黑屏！把产品页打造成**“开头电影直接无缝转场进互动网页，向下滚动就是播放头”**的沉浸式体验——完整提炼自真实上线示例 **[aicut.mov](https://aicut.mov)** 与 **[subtutor.aicut.mov](https://subtutor.aicut.mov)**。

---

## 1. 真实痛点（为什么 AI 写出来的 GSAP 网页总是翻车？）

就算 AI 会写基本的 GSAP 语法，做出来的沉浸式网页上线后仍常遇到这 5 大灾难：

1. **片头动画与网页断裂、刷新重播或卡死首屏：** 电影动画播完突然闪跳到首页、每次刷新都强迫重看，或加载失败时遮罩盖死整页无法阅读。
2. **笔记本矮视窗下钉选舞台直接被切断：** 只检查 `min-width` 却没防视窗高度，导致 `ScrollTrigger` 在 `1366×768` 或 125% 缩放笔记本上把舞台底部切到屏幕或时间轴外。
3. **多个 Pin 区块互相打架、居中标题跑偏：** 同页两个 `pin: true` 坐标算错互盖，或 GSAP 动画覆盖了 CSS `translate(-50%, -50%)`，让居中大字偏到右下角。
4. **视频多轨互拖性能、声音打架与 CDN 卡死：** 多支 `<video>` 同时开播拖垮浏览器、旁白与配乐混成一团，或边缘节点卡顿导致视频永久黑屏。
5. **互动切换造成版面跳动与无障碍空白：** 点击切换分页就撑宽撑高推挤整页，或用户开启 `prefers-reduced-motion` 后元素卡在 `opacity: 0` 一片空白。

---

## 2. 这套技能解决了什么（先看实际解决成果）

这套技能在 GSAP 之上补齐整套**实战工程架构与防御闸门**：

- **电影开场动画 → FLIP 无缝转场进入网页：** 开头由 120 BPM 短片（Canvas 2D 火花＋Web Audio 合成音效）开场，主标通过 FLIP 坐标接力直接飞入首屏 `<h1>`，搭配 `intro-pending` 防闪现与 `localStorage` 记忆。
- **视窗安全的滚动编排：** 以 `PIN_MIN_H`（`880px`）保护笔记本视窗，多 Pin 区块严格用递减 `refreshPriority`＋`ScrollTrigger.sort()` 排序，结合无框 3D 透明分层拆解与零裁切 16:9 剧院切换。
- **零抖动动态数据图表转换：** 结合 `tabular-nums` 等宽跳数、`Flip` 条形图排名换位、`DrawSVGPlugin` 折线／圆环描边与 `MorphSVGPlugin` 数据平滑变形。
- **四层声音混音台、R2 CDN 加速与降流量架构：** 遵守默认静音与单一讲话权、剪前／剪后 A/B 自动对照、人声压低 BGM（20%），将大量图影抽离至 **Cloudflare R2（0 出口流量费）＋ Edge CDN `immutable` 长效缓存与 `206` 分段串流**，搭配 `IntersectionObserver` 进视窗才播与卡顿自动退回机制。
- **0px 零位移与渐进增强：** 用 `minmax(0, 1fr)` 锁死互动网格；关闭 JS 或减少动态时 100% 内容完整可读。

### 在线实战示例网站

| 网站名称 | 在线网址 | 核心沉浸式网页技巧 |
| :--- | :--- | :--- |
| **AI Cut Movie** | **[https://aicut.mov](https://aicut.mov)** | 120 BPM Canvas + Web Audio 电影片头 → FLIP 交棒首屏、滚动钉选 3D 透明分层、全宽 16:9 剧院切换 |
| **字导字演 SubTutor** | **[https://subtutor.aicut.mov](https://subtutor.aicut.mov)** | 开场片头 → `<h1>` FLIP 无缝转场、`PIN_MIN_H`（880px）高度保护钉选、四层 A/B 混音台、Lenis 平滑滚动 |

### 实机动态展示（GIF 自动循环）

#### 电影开场动画 → FLIP 无缝转场进入正式网页（`aicut.mov` ／ `subtutor.aicut.mov` 双站招牌）
> 全屏电影片头伴随冲击波与火花砸入双行主标后，通过 FLIP 计算精准飞向首屏 `<h1>` 并直接淡出遮罩、无缝接轨下方互动时间轴——完整实现“影片最后直接转场进网页”的电影感。

![电影开场无缝 FLIP 转场进网页](assets/demos/aicut-intro-handoff.gif)

#### 滚动钉选 3D 透明 5 层轨道拆解（`aicut.mov`）
> 在视窗安全高度保护下通过 `ScrollTrigger` 钉选，向下滚动时依次亮起并展开 5 层 `preserve-3d` 半透明玻璃轨（音效 → 背景音乐 → 转场 → 旁白 → 主画面）。

![滚动钉选 3D 透明分层动画](assets/demos/aicut-3d-anatomy.gif)

#### 全宽 16:9 Motion Reel 剧院滚动切换（`aicut.mov`）
> 向下滚动同步切换顶部 4 个分页与全宽 16:9 `object-fit: contain` 剧院播放，并以 `refreshPriority` 确保位于 3D 拆解区块下方仍精准触发。

![全宽 16:9 剧院滚动切换动画](assets/demos/aicut-theater.gif)

#### 钉选互动“选字剪辑”与波形涟漪收合（`subtutor.aicut.mov`）
> 仅在高度 ≥ `880px` 钉选：随滚动触发 `Ctrl+Delete` 快捷键弹出，左侧实机录影与右侧逐字稿时间轴同步涟漪收合（`-1.92 秒`）。

![选字剪辑互动与波形收合动画](assets/demos/subtutor-wordcut.gif)

### 高清关键截图（`1440×900`）

| `aicut.mov` Hero 舞台与 Dock | `aicut.mov` 3D 透明分层细节 | `aicut.mov` 16:9 剧院细节 |
| :---: | :---: | :---: |
| ![aicut Hero](assets/screenshots/aicut-hero.png) | ![aicut 3D](assets/screenshots/aicut-anatomy-3d.png) | ![aicut Theater](assets/screenshots/aicut-theater.png) |

| `subtutor.aicut.mov` 时间轴与 A/B 波形首屏 | `subtutor.aicut.mov` 选字剪辑双栏舞台 |
| :---: | :---: |
| ![subtutor Hero](assets/screenshots/subtutor-hero.png) | ![subtutor Wordcut](assets/screenshots/subtutor-wordcut.png) |

---

## 3. 技能细节说明（架构分工、安装与参考模块）

### 与官方 `greensock/gsap-skills` 的分工

- **GreenSock 官方 [`greensock/gsap-skills`](https://skills.sh/greensock/gsap-skills/gsap-core)（*必须先安装的基础技能*）：** 负责底层 GSAP API 语法规范（`gsap-core`、`gsap-scrolltrigger`、`gsap-timeline`、`gsap-plugins`、`gsap-performance` 与框架集成）。
- **本技能包 (`immersive-web-storytelling`)（*系统架构与实战编排层*）：** 负责全页电影片头交棒、滚动播放头钉选、四层声音混音、动态数据图表转换与多视窗 QA 验收规范。

### 前置条件与安装方式

**步骤 1（必装）：** 请先安装 GreenSock 官方基础技能包：

```bash
# 安装完整官方 GSAP 基础技能包（推荐）
npx skills add greensock/gsap-skills

# 或安装沉浸式网页必备核心子技能
npx skills add greensock/gsap-skills --skill gsap-core gsap-scrolltrigger gsap-timeline gsap-plugins gsap-performance
```

**步骤 2：** 安装本沉浸式网页技能包：

```bash
npx skills add kevintsai1202/immersive-web-skills
```

或手动将本目录下的 `skills/immersive-web-storytelling` 复制到你的 Agent 技能目录：
- **Claude Code：** `~/.claude/skills/immersive-web-storytelling`
- **Antigravity / Agents：** `~/.agents/skills/immersive-web-storytelling`

### 目录结构与参考模块

```text
.
├── README.md                                  # English (默认主页)
├── README.zh-TW.md                            # 繁體中文
├── README.zh-CN.md                            # 简体中文
├── README.ja.md                               # 日本語
├── assets/
│   ├── demos/                                 # 实机录制高清动态 GIF 展示
│   └── screenshots/                           # 1440x900 高清关键网页截图
└── skills/
    └── immersive-web-storytelling/
        ├── SKILL.md                           # 核心五原则、前置条件与模块路由表
        └── references/
            ├── cinema-intro-handoff.md        # 120 BPM 五幕片头、Canvas 粒子与 FLIP 转场交棒
            ├── scroll-pin-3d-theater.md       # ScrollTrigger 钉选闸门、3D 分层、全宽剧院与 Dock
            ├── scroll-data-charts.md          # tabular-nums 跳数、Flip 排名、DrawSVG 与 MorphSVG
            ├── audio-mixer-and-media.md       # 四层混音台、R2 CDN 206 分段串流、降流量与卡顿退回
            └── qa-and-layout-guards.md        # 实战 7 大避坑表与多视窗自动化验收
```

### 快速使用示例 Prompt

> 请使用 `immersive-web-storytelling`（搭配 `gsap-core` 与 `gsap-scrolltrigger`）打造一个深色沉浸式产品介绍页：先用可跳过的 Canvas + Web Audio 电影动画开场并通过 FLIP 无缝转场飞入首屏 `<h1>`，接着实现受 `PIN_MIN_H` 保护的 3D 透明分层拆解与随滚动推进的时间码 Dock，并确保开启 `prefers-reduced-motion` 时所有内容仍完整可读。
