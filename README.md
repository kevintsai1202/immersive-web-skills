<p align="center">
  <strong>English</strong> |
  <a href="README.zh-TW.md">繁體中文</a> |
  <a href="README.zh-CN.md">简体中文</a> |
  <a href="README.ja.md">日本語</a>
</p>

# Immersive Web Storytelling Skills

> A production-tested Agent Skill suite for building **cinema-grade, scroll-driven storytelling websites** — distilled from real shipping examples: **[aicut.mov](https://aicut.mov)** and **[subtutor.aicut.mov](https://subtutor.aicut.mov)**.

## Live Production Examples

| Website | Live URL | Key Immersive Techniques |
| :--- | :--- | :--- |
| **AI Cut Movie** | **[https://aicut.mov](https://aicut.mov)** | 120 BPM Canvas + Web Audio cinema intro → FLIP Hero handoff, scroll-pinned 3D glass layers, full-width 16:9 theater |
| **SubTutor 字導字演** | **[https://subtutor.aicut.mov](https://subtutor.aicut.mov)** | Cinema intro → `<h1>` FLIP handoff, `PIN_MIN_H` (880px) scroll pins, 4-layer A/B audio mixer, Lenis smooth scroll |

## Why This Skill? (Built on `greensock/gsap-skills`)

- **GreenSock Official [`greensock/gsap-skills`](https://skills.sh/greensock/gsap-skills/gsap-core) *(Required Foundation)*:** Covers low-level GSAP API syntax (`gsap-core`, `gsap-scrolltrigger`, `gsap-timeline`, `gsap-plugins`, `gsap-performance`, React/framework adapters).
- **This Package (`immersive-web-storytelling`) *(Architecture & Production Layer)*:** Turns an entire landing page into a **playable film timeline** where an opening cinema film transitions seamlessly straight into the live interactive page, and scroll acts as the playhead:
  1. **Cinema Intro → Seamless FLIP Transition into Live Page:** Both `aicut.mov` and `subtutor.aicut.mov` open with a 120 BPM skippable short film (Canvas 2D sparks + Web Audio synthesized SFX) whose headline physically morphs via FLIP coordinates straight into the live Hero `<h1>` — zero hard cuts.
  2. **Scroll-as-Playhead (`ScrollTrigger` + `Lenis`):** Viewport height safety gates (`PIN_MIN_H`), descending `refreshPriority` + `ScrollTrigger.sort()` for multi-pin pages, frameless 3D glass-layer anatomy, and full-width 16:9 theater switching.
  3. **Dynamic Data Charts & Transitions:** `tabular-nums` zero-jitter KPI counters, `Flip` bar-chart rank swaps, `DrawSVGPlugin` scroll-drawn lines/donuts, and `MorphSVGPlugin` dataset morphing.
  4. **Four-Layer Audio Mixer & Media Resilience:** Single speaker exclusivity, automated Before/After A/B voice comparisons, speech-triggered BGM ducking, `IntersectionObserver` video throttling, and Cloudflare R2 CDN stall fallback.
  5. **Progressive Enhancement & 0px Shift:** Content remains 100% readable when JS fails or `prefers-reduced-motion` is enabled; `minmax(0, 1fr)` grid locking prevents layout shifts.

---

## Live Motion Demos (Auto-Playing GIFs)

> GitHub README does not natively autoplay `<video>` embeds reliably across clients, so these real browser recordings are exported with two-pass FFmpeg palette optimization as lightweight GIFs.

### 1. Cinema Intro → Seamless FLIP Transition into Live Hero (`aicut.mov` / `subtutor.aicut.mov`)
> Signature technique used on **both sites**: the 120 BPM full-screen cinema intro drops the headline with shockwaves & sparks, then FLIP-morphs its exact bounding box straight into the live Hero `<h1>` while the NLE timeline kicks off underneath.

![Cinema Intro to Live Page FLIP Transition](assets/demos/aicut-intro-handoff.gif)

### 2. Scroll-Pinned 3D Transparent 5-Layer Breakdown (`aicut.mov`)
> Scrolling peels 5 translucent `preserve-3d` glass layers (`SFX` → `BGM` → `Transitions` → `Voiceover` → `Main Video`) one by one inside a height-safe `ScrollTrigger` pin.

![Scroll-Pinned 3D Transparent Layers](assets/demos/aicut-3d-anatomy.gif)

### 3. Full-Width 16:9 Motion Reel Theater Scrub (`aicut.mov`)
> Scrolling scrubs across 4 full-width 16:9 showcases synced with top tab navigation (`refreshPriority` ordered after the 3D section above it).

![Full-Width 16:9 Motion Reel Theater](assets/demos/aicut-theater.gif)

### 4. Pinned Interactive Transcript Cut & Waveform Ripple (`subtutor.aicut.mov`)
> Locked behind `PIN_MIN_H` (880px safety gate): pressing `Ctrl+Delete` triggers the desktop recording and interactive transcript timeline to collapse seamlessly (`-1.92s`).

![Pinned Transcript Cut & Waveform Ripple](assets/demos/subtutor-wordcut.gif)

---

## High-Resolution Key Screenshots (`1440×900`)

### 1. `aicut.mov` — Hero Stage & Bottom Timecode Dock
![aicut.mov Hero Stage](assets/screenshots/aicut-hero.png)

### 2. `aicut.mov` — Frameless 3D Layer Focus Detail
![aicut.mov 3D Layer Anatomy](assets/screenshots/aicut-anatomy-3d.png)

### 3. `aicut.mov` — 16:9 Theater Tab Switch Detail
![aicut.mov Motion Reel Theater](assets/screenshots/aicut-theater.png)

### 4. `subtutor.aicut.mov` — Dark Amber Timeline & A/B Audio Hero
![subtutor.aicut.mov Hero](assets/screenshots/subtutor-hero.png)

### 5. `subtutor.aicut.mov` — Word-Cut Pinned Stage Detail
![subtutor.aicut.mov Word-Cut Pin](assets/screenshots/subtutor-wordcut.png)

---

## Prerequisites & Installation

**Step 1 (Required):** Install GreenSock's official base skills first so your agent has accurate core GSAP & ScrollTrigger syntax:

```bash
# Install the full official GSAP skill suite (Recommended)
npx skills add greensock/gsap-skills

# Or install the core web-storytelling subset
npx skills add greensock/gsap-skills --skill gsap-core gsap-scrolltrigger gsap-timeline gsap-plugins gsap-performance
```

**Step 2:** Install this skill package:

```bash
npx skills add kevintsai1202/immersive-web-skills
```

Or manually copy `skills/immersive-web-storytelling` into your agent's global or project skills directory:

- **Claude Code:** `~/.claude/skills/immersive-web-storytelling`
- **Antigravity / Agents:** `~/.agents/skills/immersive-web-storytelling`

---

## Repository Layout & Reference Modules

```text
.
├── README.md                                  # English (Default)
├── README.zh-TW.md                            # 繁體中文
├── README.zh-CN.md                            # 简体中文
├── README.ja.md                               # 日本語
├── assets/
│   ├── demos/                                 # Live browser-recorded GIF demos
│   └── screenshots/                           # 1440x900 high-resolution screenshots
└── skills/
    └── immersive-web-storytelling/
        ├── SKILL.md                           # Core 5 principles, prerequisites & routing table
        └── references/
            ├── cinema-intro-handoff.md        # 120 BPM 5-act intro, Canvas particles & FLIP Hero handoff
            ├── scroll-pin-3d-theater.md       # ScrollTrigger pin gates, 3D layers, 16:9 theater & dock
            ├── scroll-data-charts.md          # tabular-nums KPIs, Flip rank swaps, DrawSVG & MorphSVG
            ├── audio-mixer-and-media.md       # 4-layer audio mixer, A/B demos & CDN stall fallback
            └── qa-and-layout-guards.md        # Production pitfalls & multi-viewport verification
```

---

## Quick Prompt Example

> Use `immersive-web-storytelling` (with `gsap-core` and `gsap-scrolltrigger`) to build an immersive dark-mode product launch page: start with a skippable Canvas + Web Audio cinema intro that smoothly transitions via FLIP straight into the Hero `<h1>`, followed by a pinned 3D layered architecture breakdown with `PIN_MIN_H` protection and a scroll-synced timecode dock. Keep the layout 100% readable when `prefers-reduced-motion` is enabled.
