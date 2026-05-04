# Animation Reference

> Cinematic motion design extracted from live DOM. Follow these specs exactly to recreate the experience.

## Motion Technology Stack

| Library | Type | Notes |
|---------|------|-------|
| Canvas (9 elements) | 2D Canvas | 2D canvas rendering |

## Scroll Journey

The page is **15,733px** tall. Each frame below shows what the user sees at that scroll depth.

> **Use these screenshots to understand WHAT animates, WHEN it animates, and HOW it moves.**

### 0% — Top / Hero
Scroll position: 0px

![Scroll 0%](../screens/scroll/scroll-000.png)

### 17% — Opening Section
Scroll position: 2,522px

![Scroll 17%](../screens/scroll/scroll-017.png)

### 33% — First Feature Section
Scroll position: 4,895px

![Scroll 33%](../screens/scroll/scroll-033.png)

### 50% — Mid-Page
Scroll position: 7,417px

![Scroll 50%](../screens/scroll/scroll-050.png)

### 67% — Lower Content
Scroll position: 9,938px

![Scroll 67%](../screens/scroll/scroll-067.png)

### 83% — Near Footer
Scroll position: 12,311px

![Scroll 83%](../screens/scroll/scroll-083.png)

### 100% — Bottom / Footer
Scroll position: 14,833px

![Scroll 100%](../screens/scroll/scroll-100.png)

## CSS Keyframes (9 extracted)

### `@keyframes scroll`

Duration: `5s` · Easing: `linear` · Delay: `0s` · Iteration: `infinite` · Fill: `none`

Used by: `.scroll-animation`

```css
@keyframes scroll {
  0% {
    transform: translate(100%);
  }
  100% {
    transform: translate(-100%);
  }
}
```

> Transform/motion animation

### `@keyframes moveAlongPath`

Duration: `5s` · Easing: `linear` · Delay: `0s` · Iteration: `infinite` · Fill: `none`

Used by: `.move-along-path-animation`

```css
@keyframes moveAlongPath {
  0% {
    offset-distance: 0px;
  }
  100% {
    offset-distance: 100%;
  }
}
```

### `@keyframes quiet`

Duration: `3s` · Easing: `ease-in-out` · Delay: `0s` · Iteration: `infinite` · Fill: `none`

Used by: `.quiet-animation`

```css
@keyframes quiet {
  25% {
    transform: scaleY(0.2);
  }
  50% {
    transform: scaleY(0.4);
  }
  75% {
    transform: scaleY(0.5);
  }
}
```

> Transform/motion animation

### `@keyframes blink`

Duration: `1s` · Easing: `ease` · Delay: `0s` · Iteration: `infinite` · Fill: `none`

Used by: `.blink-animation`

```css
@keyframes blink {
  0%, 100% {
    opacity: 1;
  }
  50% {
    opacity: 0;
  }
}
```

> Opacity fade

### `@keyframes loud`

Duration: `3s` · Easing: `ease-in-out` · Delay: `0s` · Iteration: `infinite` · Fill: `none`

Used by: `.loud-animation`

```css
@keyframes loud {
  25% {
    transform: scaleY(1);
  }
  50% {
    transform: scaleY(0.4);
  }
  75% {
    transform: scaleY(1);
  }
}
```

> Transform/motion animation

### `@keyframes splide-loading`

Duration: `1s` · Easing: `linear` · Delay: `0s` · Iteration: `infinite` · Fill: `none`

Used by: `.splide__spinner`

```css
@keyframes splide-loading {
  0% {
    transform: rotate(0deg);
  }
  100% {
    transform: rotate(1turn);
  }
}
```

> Transform/motion animation

### `@keyframes splide-loading`

Duration: `1s` · Easing: `linear` · Delay: `0s` · Iteration: `infinite` · Fill: `none`

Used by: `.splide__spinner`

```css
@keyframes splide-loading {
  0% {
    transform: rotate(0deg);
  }
  100% {
    transform: rotate(1turn);
  }
}
```

> Transform/motion animation

### `@keyframes normal`

```css
@keyframes normal {
  25% {
    transform: scaleY(1);
  }
  50% {
    transform: scaleY(0.2);
  }
  75% {
    transform: scaleY(0.6);
  }
}
```

> Transform/motion animation

### `@keyframes sound-bars-animation`

```css
@keyframes sound-bars-animation {
  50% {
    opacity: 0.2;
    transform: scaleY(0.2);
  }
  100% {
    opacity: 1;
    transform: scaleY(1);
  }
}
```

> Fade + motion enter animation

## Motion Tokens (CSS Variables)

### Duration Tokens

```css
--transition-color-duration: .3s;
--transition-color-duration: .3s;
--transition-color-duration: .3s;
--transition-color-duration: .3s;
--transition-color-duration: .3s;
--transition-color-duration: .3s;
--transition-color-duration: .3s;
--transition-color-duration: .3s;
--transition-color-duration: .3s;
--transition-color-duration: .3s;
```

### Easing Tokens

```css
--ease-custom: cubic-bezier(.79,0,.06,1);
```

### Other Tokens

```css
--transition-color-easing: cubic-bezier(.59,.06,.1,1);
--transition-color-easing: cubic-bezier(.59,.06,.1,1);
--transition-color-easing: cubic-bezier(.59,.06,.1,1);
--transition-color-easing: cubic-bezier(.59,.06,.1,1);
--transition-color-easing: cubic-bezier(.59,.06,.1,1);
--transition-color-easing: cubic-bezier(.59,.06,.1,1);
--transition-color-easing: cubic-bezier(.59,.06,.1,1);
--transition-color-easing: cubic-bezier(.59,.06,.1,1);
--transition-color-easing: cubic-bezier(.59,.06,.1,1);
--transition-color-easing: cubic-bezier(.59,.06,.1,1);
```

## Global Transition Declarations

These `transition` values were extracted from CSS rules across the site:

```css
transition: fill var(--transition-color-duration) var(--transition-color-easing),stroke var(--transition-color-duration) var(--transition-color-easing);
transition: opacity var(--transition-color-duration) var(--transition-color-easing),stroke var(--transition-color-duration) var(--transition-color-easing);
transition: color var(--transition-color-duration) var(--transition-color-easing);
transition: all;
transition: transform, opacity;
transition: 0.25s;
transition: opacity 0.6s;
transition: height;
transition: color var(--transition-color-duration) var(--transition-color-easing),background-color var(--transition-color-duration) var(--transition-color-easing);
transition: opacity 0.2s;
transition: background-color var(--transition-color-duration) var(--transition-color-easing);
transition: opacity 0.3s ease-in-out;
```

## How to Recreate This Motion Design

### Step 2 — Scroll-Reveal Pattern

Elements that animate into view follow this pattern:

```css
/* Initial hidden state */
.reveal {
  opacity: 0;
  transform: translateY(40px);
  transition: opacity .3s cubic-bezier(.79,0,.06,1),
              transform .3s cubic-bezier(.79,0,.06,1);
}
.reveal.visible {
  opacity: 1;
  transform: translateY(0);
}
```

### Step 3 — Key Motion Principles

- **Canvas elements (9)** — animated via requestAnimationFrame loop. Use canvas for particle effects, gradient animations, and WebGL scenes
- **Duration scale:** `.3s` · `0.25s` · `0.6s` · `0.2s` · `0.3s` — use these values, never invent new durations
- **Always add** `@media (prefers-reduced-motion: reduce) { * { animation-duration: 0.01ms !important; transition-duration: 0.01ms !important; } }`

### Step 4 — Scroll Journey Reference

Match what happens at each scroll position:

- **0%** (`0px`) → `screens/scroll/scroll-000.png`
- **17%** (`2522px`) → `screens/scroll/scroll-017.png`
- **33%** (`4895px`) → `screens/scroll/scroll-033.png`
- **50%** (`7417px`) → `screens/scroll/scroll-050.png`
- **67%** (`9938px`) → `screens/scroll/scroll-067.png`
- **83%** (`12311px`) → `screens/scroll/scroll-083.png`
- **100%** (`14833px`) → `screens/scroll/scroll-100.png`

