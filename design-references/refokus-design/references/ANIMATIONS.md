# Animation Reference

> Cinematic motion design extracted from live DOM. Follow these specs exactly to recreate the experience.

## Motion Technology Stack

| Library | Type | Notes |
|---------|------|-------|
| **GSAP v3.12.5** | animation |  |
| **ScrollTrigger** | scroll |  |
| **Web Animations API (2 active)** | animation |  |
| Canvas (1 elements) | WebGL/3D | WebGL context detected — likely Three.js or custom shader |
| Lottie (1 players) | vector | JSON-based vector animations |

## Scroll Journey

The page is **8,791px** tall. Each frame below shows what the user sees at that scroll depth.

> **Use these screenshots to understand WHAT animates, WHEN it animates, and HOW it moves.**

### 0% — Top / Hero
Scroll position: 0px

![Scroll 0%](../screens/scroll/scroll-000.png)

### 17% — Opening Section
Scroll position: 1,341px

![Scroll 17%](../screens/scroll/scroll-017.png)

### 33% — First Feature Section
Scroll position: 2,604px

![Scroll 33%](../screens/scroll/scroll-033.png)

### 50% — Mid-Page
Scroll position: 3,946px

![Scroll 50%](../screens/scroll/scroll-050.png)

### 67% — Lower Content
Scroll position: 5,287px

![Scroll 67%](../screens/scroll/scroll-067.png)

### 83% — Near Footer
Scroll position: 6,550px

![Scroll 83%](../screens/scroll/scroll-083.png)

### 100% — Bottom / Footer
Scroll position: 7,891px

![Scroll 100%](../screens/scroll/scroll-100.png)

## Video Elements

| # | Role | Autoplay | Loop | Muted | Size | First Frame |
|---|------|----------|------|-------|------|-------------|
| 1 | content | ✓ | ✓ | ✓ | 392×660 | — |
| 2 | content | ✓ | ✓ | ✓ | — | — |
| 3 | content | ✓ | ✓ | ✓ | — | — |
| 4 | content | ✓ | ✓ | ✓ | 640×360 | — |
| 5 | content | ✓ | ✓ | ✓ | 640×360 | — |
| 6 | content | ✓ | ✓ | ✓ | 640×360 | — |

- **Source:** `https://files.refokus.com/storage/v1/object/public/Website%20Assets/people-short.webm`
- **Source:** `https://www.refokus.com/`
- **Poster:** `https://cdn.prod.website-files.com/664dc8b6bc52b504509197f0/6907b86ee1d9f9874214c5d4_Case-Study-caseStudy-thumbnail_A-16`
- **Source:** `https://www.refokus.com/`
- **Poster:** `https://cdn.prod.website-files.com/664dc8b6bc52b504509197f0/68f12b4434c0e12cf686545c_Case-Study-thumbnail_A-16%3A9.png`
- **Source:** `https://files.refokus.com/storage/v1/object/public/Portfolio%20Videos/cula-169.webm`
- **Poster:** `https://cdn.prod.website-files.com/664dc8b6bc52b504509197f0/6697d8816e60550876d3d56e_Cula-%2016%209%20(A).webp`
- **Source:** `https://files.refokus.com/storage/v1/object/public/Portfolio%20Videos/arqitel-169.webm`
- **Poster:** `https://cdn.prod.website-files.com/664dc8b6bc52b504509197f0/6697d8682a7bae884b4a8177_Arqitel%20-%2016%209%20(A).webp`
- **Source:** `https://files.refokus.com/storage/v1/object/public/Portfolio%20Videos/layoutland-169.webm`
- **Poster:** `https://cdn.prod.website-files.com/664dc8b6bc52b504509197f0/6697d8c8de92be5a9bdae6f1_Layout%20Land%20-%2016%209%20(A).we`

## Scroll Animation Patterns

| Pattern | Library | Element Count | Duration | Delay | Easing |
|---------|---------|---------------|----------|-------|--------|
| vector animation | Lottie | 1 | — | — | — |

### Lottie Implementation

## CSS Keyframes (5 extracted)

### `@keyframes spin`

Duration: `0.8s` · Easing: `linear` · Delay: `0s` · Iteration: `infinite` · Fill: `none`

Used by: `.w-lightbox-spinner`

```css
@keyframes spin {
  0% {
    transform: rotate(0deg);
  }
  100% {
    transform: rotate(360deg);
  }
}
```

> Transform/motion animation

### `@keyframes marquise-right`

Duration: `60s` · Easing: `linear` · Delay: `0s` · Iteration: `infinite` · Fill: `none`

Used by: `.r-marquee-wrapper-right`

```css
@keyframes marquise-right {
  0% {
    transform: translateX(-100%);
  }
  100% {
    transform: translateX(0%);
  }
}
```

> Transform/motion animation

### `@keyframes marquise-left`

Duration: `60s` · Easing: `linear` · Delay: `0s` · Iteration: `infinite` · Fill: `none`

Used by: `.r-marquee-wrapper-left`

```css
@keyframes marquise-left {
  0% {
    transform: translateX(0%);
  }
  100% {
    transform: translateX(-100%);
  }
}
```

> Transform/motion animation

### `@keyframes marquise-top`

Duration: `60s` · Easing: `linear` · Delay: `0s` · Iteration: `infinite` · Fill: `none`

Used by: `.r-marquee-wrapper-top`

```css
@keyframes marquise-top {
  0% {
    transform: translateY(-100%);
  }
  100% {
    transform: translateY(100%);
  }
}
```

> Transform/motion animation

### `@keyframes marquise-bottom`

Duration: `60s` · Easing: `linear` · Delay: `0s` · Iteration: `infinite` · Fill: `none`

Used by: `.r-marquee-wrapper-bottom`

```css
@keyframes marquise-bottom {
  0% {
    transform: translateY(100%);
  }
  100% {
    transform: translateY(-100%);
  }
}
```

> Transform/motion animation

## Global Transition Declarations

These `transition` values were extracted from CSS rules across the site:

```css
transition: unset;
transition: background-color 0.1s, color 0.1s;
transition: 0.3s;
transition: background-color 0.3s ease-in;
transition: 0.35s;
transition: 0.5s;
transition: opacity 0.5s;
transition: color 0.5s;
transition: 0.5s cubic-bezier(0.215, 0.61, 0.355, 1);
transition: transform 0.3s;
transition: 1s cubic-bezier(0.86, 0, 0.07, 1);
transition: transform 0.15s, top 0.3s, opacity 0.3s;
```

## How to Recreate This Motion Design

### Step 1 — Install Dependencies

```bash
npm install gsap
npm install gsap
```

### Step 2 — Scroll-Reveal Pattern

Elements that animate into view follow this pattern:

```css
/* Initial hidden state */
.reveal {
  opacity: 0;
  transform: translateY(40px);
  transition: opacity 0.6s cubic-bezier(0.4, 0, 0.2, 1),
              transform 0.6s cubic-bezier(0.4, 0, 0.2, 1);
}
.reveal.visible {
  opacity: 1;
  transform: translateY(0);
}
```

### Step 3 — Key Motion Principles

- **WebGL/3D layer detected** — product visualizations use Three.js or custom WebGL. Use `<canvas>` with Three.js for 3D product renders
- **GSAP ScrollTrigger** — scroll-linked animations (product rotation, parallax) use `ScrollTrigger.scrub` for frame-perfect scroll sync
- **Canvas elements (1)** — animated via requestAnimationFrame loop. Use canvas for particle effects, gradient animations, and WebGL scenes
- **Duration scale:** `0.1s` · `0.3s` · `0.35s` — use these values, never invent new durations
- **Always add** `@media (prefers-reduced-motion: reduce) { * { animation-duration: 0.01ms !important; transition-duration: 0.01ms !important; } }`

### Step 4 — Scroll Journey Reference

Match what happens at each scroll position:

- **0%** (`0px`) → `screens/scroll/scroll-000.png`
- **17%** (`1341px`) → `screens/scroll/scroll-017.png`
- **33%** (`2604px`) → `screens/scroll/scroll-033.png`
- **50%** (`3946px`) → `screens/scroll/scroll-050.png`
- **67%** (`5287px`) → `screens/scroll/scroll-067.png`
- **83%** (`6550px`) → `screens/scroll/scroll-083.png`
- **100%** (`7891px`) → `screens/scroll/scroll-100.png`

