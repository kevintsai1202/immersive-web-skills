<p align="center">
  <a href="README.md">English</a> |
  <a href="README.zh-TW.md">繁體中文</a> |
  <strong>简体中文</strong> |
  <a href="README.ja.md">日本語</a>
</p>

# Immersive Web Storytelling Skills（沉浸式电影级网页技能包）

> 专为打造**“电影级沉浸式叙事网页”**设计的 Agent Skill 套件，完整提炼自真实上线示例网站：**[aicut.mov](https://aicut.mov)** 与 **[subtutor.aicut.mov](https://subtutor.aicut.mov)**。

## 在线实战示例网站

| 网站名称 | 在线网址 | 核心沉浸式网页技巧 |
| :--- | :--- | :--- |
| **AI Cut Movie** | **[https://aicut.mov](https://aicut.mov)** | 120 BPM Canvas + Web Audio 电影片头 → FLIP 交棒首屏、滚动钉选 3D 透明分层、全宽 16:9 剧院切换 |
| **字导字演 SubTutor** | **[https://subtutor.aicut.mov](https://subtutor.aicut.mov)** | 开场片头 → `<h1>` FLIP 无缝转场、`PIN_MIN_H`（880px）高度保护钉选、四层 A/B 混音台、Lenis 平滑滚动 |

## 为什么需要这套技能？（与官方 `greensock/gsap-skills` 的分工）

- **GreenSock 官方 [`greensock/gsap-skills`](https://skills.sh/greensock/gsap-skills/gsap-core)（*必须先安装的基础技能*）：** 负责底层 GSAP API 语法规范（`gsap-core`、`gsap-scrolltrigger`、`gsap-timeline`、`gsap-plugins`、`gsap-performance` 与框架集成）。
- **本技能包 (`immersive-web-storytelling`)（*系统架构与实战编排层*）：** 把整页网页做成**“开头电影直接无缝转场进互动网页，向下滚动就是播放头”**的沉浸式体验，提供可直接落地的商业级规范：
  1. **电影开场动画 → FLIP 无缝转场进入网页：** `aicut.mov` 与 `subtutor.aicut.mov` 双站开头皆由 120 BPM 短片开场（Canvas 2D 火花＋Web Audio 合成音效），最后主标通过 FLIP 坐标接力直接飞入首屏 `<h1>`，毫无生硬跳切感。
  2. **滚动即播放头（`ScrollTrigger` ＋ `Lenis`）：** 视窗高度安全闸门（`PIN_MIN_H`）、多 Pin 区块 `refreshPriority`＋`ScrollTrigger.sort()` 防错位、无框 3D 玻璃分层拆解、全宽 16:9 剧院切换。
  3. **动态数据图表与数据转换：** `tabular-nums` 零抖动 KPI 跳数、`Flip` 条形图排名换位、`DrawSVGPlugin` 折线／圆环描边、`MorphSVGPlugin` 两组数据平滑变形。
  4. **四层声音混音台与媒体韧性：** 单一讲话权、剪前／剪后 A/B 自动对照、人声触发 BGM 避让、`IntersectionObserver` 视频节流与 R2 CDN 卡顿自动退回机制。
  5. **渐进增强与 0px 零抖动：** 无障碍 `prefers-reduced-motion` 或 JS 失效时内容依然 100% 完整可读；`minmax(0, 1fr)` 锁定网格避免任何点击位移。

---

## 实机动态展示（GIF 自动循环）

> 为确保在 GitHub README 与各类设备皆可流畅自动播放，以下皆为真实浏览器录影后经 FFmpeg 两段式调色盘优化的动态 GIF。

### 1. 电影开场动画 → FLIP 无缝转场进入正式网页（`aicut.mov` ／ `subtutor.aicut.mov` 双站招牌）
> 全屏电影片头伴随冲击波与火花砸入双行主标后，通过 FLIP 计算精准飞向首屏 `<h1>` 并直接淡出遮罩、无缝接轨下方互动时间轴——完整实现“影片最后直接转场进网页”的电影感。

![电影开场无缝 FLIP 转场进网页](assets/demos/aicut-intro-handoff.gif)

### 2. 滚动钉选 3D 透明 5 层轨道拆解（`aicut.mov`）
> 在视窗安全高度保护下通过 `ScrollTrigger` 钉选，向下滚动时依次亮起并展开 5 层 `preserve-3d` 半透明玻璃轨（音效 → 背景音乐 → 转场 → 旁白 → 主画面）。

![滚动钉选 3D 透明分层动画](assets/demos/aicut-3d-anatomy.gif)

### 3. 全宽 16:9 Motion Reel 剧院滚动切换（`aicut.mov`）
> 向下滚动同步切换顶部 4 个分页与全宽 16:9 `object-fit: contain` 剧院播放，并以 `refreshPriority` 确保位于 3D 拆解区块下方仍精准触发。

![全宽 16:9 剧院滚动切换动画](assets/demos/aicut-theater.gif)

### 4. 钉选互动“选字剪辑”与波形涟漪收合（`subtutor.aicut.mov`）
> 仅在高度 ≥ `880px` 钉选：随滚动触发 `Ctrl+Delete` 快捷键弹出，左侧实机录影与右侧逐字稿时间轴同步涟漪收合（`-1.92 秒`）。

![选字剪辑互动与波形收合动画](assets/demos/subtutor-wordcut.gif)

---

## 高清关键截图（`1440×900`）

### 1. `aicut.mov` — Hero 互动舞台与时间码 Dock
![aicut.mov Hero Stage](assets/screenshots/aicut-hero.png)

### 2. `aicut.mov` — 3D 透明分层聚焦细节
![aicut.mov 3D Layer Anatomy](assets/screenshots/aicut-anatomy-3d.png)

### 3. `aicut.mov` — 全宽 16:9 剧院分页切换细节
![aicut.mov Motion Reel Theater](assets/screenshots/aicut-theater.png)

### 4. `subtutor.aicut.mov` — 深色琥珀时间轴首屏与 A/B 波形对照
![subtutor.aicut.mov Hero](assets/screenshots/subtutor-hero.png)

### 5. `subtutor.aicut.mov` — 钉选选字剪辑双栏舞台
![subtutor.aicut.mov Word-Cut Pin](assets/screenshots/subtutor-wordcut.png)

---

## 前置条件与安装方式

**步骤 1（必装）：** 请先安装 GreenSock 官方基础技能包，确保 AI 具备正确的底层 GSAP 与 ScrollTrigger 语法知识：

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

---

## 目录结构与参考模块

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
            ├── audio-mixer-and-media.md       # 四层声音混音台、A/B 对照与 CDN 卡顿退回
            └── qa-and-layout-guards.md        # 实战 7 大避坑表与多视窗自动化验收
```

---

## 快速使用示例 Prompt

> 请使用 `immersive-web-storytelling`（搭配 `gsap-core` 与 `gsap-scrolltrigger`）打造一个深色沉浸式产品介绍页：先用可跳过的 Canvas + Web Audio 电影动画开场并通过 FLIP 无缝转场飞入首屏 `<h1>`，接着实现受 `PIN_MIN_H` 保护的 3D 透明分层拆解与随滚动推进的时间码 Dock，并确保开启 `prefers-reduced-motion` 时所有内容仍完整可读。
