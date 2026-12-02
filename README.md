<p align="center">
  <strong>English</strong> |
  <a href="README.zh-TW.md">繁體中文</a> |
  <a href="README.zh-CN.md">简体中文</a> |
  <a href="README.ja.md">日本語</a>
</p>

# Immersive Web Storytelling Skills

> Stop shipping broken GSAP landing pages that cut off on laptops, shift layouts, or block content. Turn any product page into a **cinema-grade, scroll-driven timeline** — proven in production on **[aicut.mov](https://aicut.mov)** and **[subtutor.aicut.mov](https://subtutor.aicut.mov)**.

---

## 1. The Pain Points (Why Most AI-Generated GSAP Pages Break)

Even when an AI knows basic GSAP syntax, immersive storytelling pages routinely fail in production:

1. **Disjointed Intros & Blank-Screen Risk:** Opening animations hard-cut to the hero page, replay endlessly on every refresh, or permanently lock visitors behind an overlay if JS/CDN fails.
2. **Clipped Pinned Sections on Laptops:** Checking only `min-width` causes `ScrollTrigger` `pin: true` stages to overflow off the bottom of `1366×768` or 125%-scaled laptop screens.
3. **Colliding Pins & Off-Center Text:** Multiple `ScrollTrigger` pins on one page miscalculate trigger offsets, and GSAP animations overwrite CSS `translate(-50%, -50%)`, pushing centered headlines off-screen.
4. **Video Jitter, Overlapping Audio & CDN Stalls:** Auto-playing multiple `<video>` elements chokes the main thread, multiple voices talk over BGM simultaneously, and edge HTTP/3 stalls freeze the stage.
5. **Layout Shifts & Zero Accessibility Fallback:** Tab switches expand grids and push content down, while enabling `prefers-reduced-motion` hides elements stuck at `opacity: 0`.

---

## 2. What This Skill Solves (Real-World Results First)

This skill installs **battle-tested production architecture** on top of GSAP:

- **Seamless Cinema Intro → FLIP Hero Handoff:** Opens with a 120 BPM skippable short film (Canvas 2D sparks + Web Audio SFX) whose headline physically morphs via FLIP coordinates straight into the Hero `<h1>` (`intro-pending` anti-FOUC gate + `localStorage` memory).
- **Viewport-Safe Scroll Choreography:** Guards pinning behind `PIN_MIN_H` (`min-height: 880px`), orders multi-pin sections with descending `refreshPriority` + `ScrollTrigger.sort()`, and pairs 3D glass-layer anatomy with zero-crop 16:9 theater tabs.
- **Zero-Jitter Dynamic Data Conversions:** Combines `tabular-nums` KPI counters, `Flip` ranking swaps, `DrawSVGPlugin` curves, and `MorphSVGPlugin` dataset morphing.
- **Four-Layer Audio Mixer, R2 CDN Acceleration & Bandwidth Savings:** Single-speaker exclusivity, Before/After A/B voice comparisons, speech-triggered BGM ducking (20%), offloading heavy images/MP4s to **Cloudflare R2 (zero egress fees)** + **Edge CDN `immutable` caching & `206 Partial Content` streaming**, `IntersectionObserver` video throttling, and automatic stall fallback.
- **0px Layout Shift & Progressive Enhancement:** `minmax(0, 1fr)` grid locking prevents jitter, and 100% of text/media stays readable even without JS or motion.

### Live Production Examples

| Website | Live URL | Key Immersive Techniques |
| :--- | :--- | :--- |
| **AI Cut Movie** | **[https://aicut.mov](https://aicut.mov)** | 120 BPM Canvas + Web Audio cinema intro → FLIP Hero handoff, scroll-pinned 3D glass layers, full-width 16:9 theater |
| **SubTutor 字導字演** | **[https://subtutor.aicut.mov](https://subtutor.aicut.mov)** | Cinema intro → `<h1>` FLIP handoff, `PIN_MIN_H` (880px) scroll pins, 4-layer A/B audio mixer, Lenis smooth scroll |

### Live Motion Demos (Auto-Playing GIFs)

#### Cinema Intro → Seamless FLIP Transition into Live Hero (`aicut.mov` / `subtutor.aicut.mov`)
> Signature technique used on **both sites**: the 120 BPM cinema intro drops the headline with shockwaves & sparks, then FLIP-morphs its exact bounding box straight into the live Hero `<h1>` while the NLE timeline kicks off underneath.

![Cinema Intro to Live Page FLIP Transition](assets/demos/aicut-intro-handoff.gif)

#### Scroll-Pinned 3D Transparent 5-Layer Breakdown (`aicut.mov`)
> Scrolling peels 5 translucent `preserve-3d` glass layers (`SFX` → `BGM` → `Transitions` → `Voiceover` → `Main Video`) inside a height-safe `ScrollTrigger` pin.

![Scroll-Pinned 3D Transparent Layers](assets/demos/aicut-3d-anatomy.gif)

#### Full-Width 16:9 Motion Reel Theater Scrub (`aicut.mov`)
> Scrolling scrubs across 4 full-width 16:9 showcases synced with top tab navigation (`refreshPriority` ordered cleanly after the 3D section above it).

![Full-Width 16:9 Motion Reel Theater](assets/demos/aicut-theater.gif)

#### Pinned Interactive Transcript Cut & Waveform Ripple (`subtutor.aicut.mov`)
> Guarded behind `PIN_MIN_H` (880px): triggering `Ctrl+Delete` collapses the desktop recording and transcript waveform timeline seamlessly (`-1.92s`).

![Pinned Transcript Cut & Waveform Ripple](assets/demos/subtutor-wordcut.gif)

### High-Resolution Key Screenshots (`1440×900`)

| `aicut.mov` Hero & Timecode Dock | `aicut.mov` 3D Layer Focus | `aicut.mov` 16:9 Theater |
| :---: | :---: | :---: |
| ![aicut Hero](assets/screenshots/aicut-hero.png) | ![aicut 3D](assets/screenshots/aicut-anatomy-3d.png) | ![aicut Theater](assets/screenshots/aicut-theater.png) |

| `subtutor.aicut.mov` Timeline & A/B Audio Hero | `subtutor.aicut.mov` Word-Cut Pinned Stage |
| :---: | :---: |
| ![subtutor Hero](assets/screenshots/subtutor-hero.png) | ![subtutor Wordcut](assets/screenshots/subtutor-wordcut.png) |

---

## 3. Skill Details (Architecture, Installation & Reference Modules)

### How It Pairs with `greensock/gsap-skills`

- **GreenSock Official [`greensock/gsap-skills`](https://skills.sh/greensock/gsap-skills/gsap-core) *(Required Foundation)*:** Provides core GSAP API syntax (`gsap-core`, `gsap-scrolltrigger`, `gsap-timeline`, `gsap-plugins`, `gsap-performance`, React/framework adapters).
- **This Package (`immersive-web-storytelling`) *(System Architecture & Guardrails)*:** Orchestrates full-page cinema intros, scroll-as-playhead pinning, audio mixers, data transitions, and automated layout QA.

### Prerequisites & Installation

**Step 1 (Required):** Install GreenSock's official base skills first:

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

### Repository Layout & Modules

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
            ├── audio-mixer-and-media.md       # 4-layer audio mixer, R2 CDN 206 streaming & bandwidth savings
            └── qa-and-layout-guards.md        # Production pitfalls & multi-viewport verification
```

### Quick Prompt Example

> Use `immersive-web-storytelling` (with `gsap-core` and `gsap-scrolltrigger`) to build an immersive dark-mode product launch page: start with a skippable Canvas + Web Audio cinema intro that smoothly transitions via FLIP straight into the Hero `<h1>`, followed by a pinned 3D layered architecture breakdown with `PIN_MIN_H` protection and a scroll-synced timecode dock. Keep the layout 100% readable when `prefers-reduced-motion` is enabled.
