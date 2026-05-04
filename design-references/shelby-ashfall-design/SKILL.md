---
name: shelby-ashfall-design
description: Design system skill for shelby-ashfall. Activate when building UI components, pages, or any visual elements. Provides exact color tokens, typography scale, spacing grid, component patterns, and craft rules. Read references/DESIGN.md before writing any CSS or JSX. Includes ultra-mode visual journey: read references/ANIMATIONS.md, references/LAYOUT.md, references/COMPONENTS.md, and references/INTERACTIONS.md for full motion and layout details.
---

# shelby-ashfall Design System

You are building UI for **shelby-ashfall**. Dark-themed, cool palette, monospace typography (GT-Planar), compact density on a 4px grid, expressive motion.

## Visual Reference

**IMPORTANT**: Study ALL screenshots below before writing any UI. Match colors, typography, spacing, layout, and motion exactly as shown.

### Homepage

![shelby-ashfall Homepage](screenshots/homepage.png)

### Scroll Journey (Cinematic Visual States)

> These screenshots capture the website at different scroll depths. The design changes dramatically as you scroll — each frame shows a different cinematic state. Replicate these exact visual transitions.

#### 0% — Hero / Above the fold

![Scroll 0%](screens/scroll/scroll-000.png)

#### 17% — Mid-page at 17% scroll

![Scroll 17%](screens/scroll/scroll-017.png)

#### 33% — Mid-page at 33% scroll

![Scroll 33%](screens/scroll/scroll-033.png)

#### 50% — Mid-page at 50% scroll

![Scroll 50%](screens/scroll/scroll-050.png)

#### 67% — Mid-page at 67% scroll

![Scroll 67%](screens/scroll/scroll-067.png)

#### 83% — Mid-page at 83% scroll

![Scroll 83%](screens/scroll/scroll-083.png)

#### 100% — Footer / End of page

![Scroll 100%](screens/scroll/scroll-100.png)

> Read `references/DESIGN.md` for full token details. Read `references/ANIMATIONS.md` for motion specs. Read `references/LAYOUT.md` for layout structure. Read `references/COMPONENTS.md` for component patterns.

## Ultra Reference Files

This package includes extended documentation. **Read these files before implementing:**

| File | Contents |
|------|----------|
| `references/DESIGN.md` | Full design system tokens, colors, typography, spacing |
| `references/VISUAL_GUIDE.md` | **START HERE** — Master visual guide with all screenshots embedded |
| `references/ANIMATIONS.md` | CSS keyframes, scroll triggers, motion library stack, video specs |
| `references/LAYOUT.md` | Flex/grid containers, page structure, spacing relationships |
| `references/COMPONENTS.md` | DOM component patterns, HTML structure, class fingerprints |
| `references/INTERACTIONS.md` | Hover/focus states with before/after style diffs |
| `screens/scroll/` | 7 scroll journey screenshots showing cinematic states |

## Design Philosophy

- **Layered depth** — use shadow tokens to create a sense of physical layering. Each elevation level has a specific shadow.
- **Solid colors only** — no gradients anywhere. Every surface is a single flat color.
- **Single typeface** — GT-Planar carries all text. Hierarchy comes from size, weight, and color — never font mixing.
- **compact density** — 4px base grid. Every dimension is a multiple of 4.
- **cool palette** — the color temperature runs cool, matching the monospace typography.
- **Restrained accent** — `#00aa77` is the only pop of color. Used exclusively for CTAs, links, focus rings, and active states.
- **Expressive motion** — animations are an integral part of the experience. Use spring physics and layout animations.

## Color System

### Core Palette

| Role | Token | Hex | Use |
|------|-------|-----|-----|
| Background | `--background` | `#322312` | Page/app background |
| Surface | `--surface` | `#4a2323` | Cards, panels, modals |
| Text Primary | `--text-primary` | `#ff77c9` | Headings, body text |
| Accent | `--accent` | `#00aa77` | CTAs, links, focus rings |
| Border | `--border` | `#222222` | Dividers, card borders |

### Status Colors

| Status | Hex | Use |
|--------|-----|-----|
| Success | `#b6f7a5` | Confirmations, positive trends |
| Warning | `#e5a100` | Caution states, pending items |
| Danger | `#ffb3a3` | Errors, destructive actions |

### Extended Palette

- `#ffdfef` — Light surface or highlight color
- `#470b64`
- `#ffffff` — Light surface or highlight color
- `#ffc2e1` — Light surface or highlight color
- `#cccccc`
- `#000000` — Deep background layer or shadow color
- `#eee2ff` — Light surface or highlight color
- `#00bbff`

## Typography

### Font Stack

- **GT-Planar** — Heading 1, Heading 2, Heading 3
- **ABCReproMono** — Body, Caption, Code

### Font Sources

```css
@font-face {
  font-family: "GT-Planar";
  src: url("fonts/GT-Planar-700.woff2") format("woff2");
  font-weight: 700;
}
@font-face {
  font-family: "ABCReproMono";
  src: url("fonts/ABCReproMono-500.woff2") format("woff2");
  font-weight: 500;
}
```

### Type Scale

| Role | Family | Size | Weight |
|------|--------|------|--------|
| Heading 1 | GT-Planar | 18.8rem | 700 |
| Heading 2 | GT-Planar | 16.2rem | 700 |
| Heading 3 | GT-Planar | 10rem | 700 |
| Body | ABCReproMono | 1.1rem | 400 |
| Caption | ABCReproMono | 1.2rem | 400 |
| Code | ABCReproMono | 14px | 400 |

### Typography Rules

- All text uses **GT-Planar** — never add another font family
- Max 3-4 font sizes per screen
- Headings: weight 600-700, body: weight 400
- Use color and opacity for text hierarchy, not additional font sizes
- Line height: 1.5 for body, 1.2 for headings

## Spacing & Layout

### Base Grid: 4px

Every dimension (margin, padding, gap, width, height) must be a multiple of **4px**.

### Spacing Scale

`2, 4, 6, 8, 10, 12, 14, 16, 18, 20, 22, 24` px

### Spacing as Meaning

| Spacing | Use |
|---------|-----|
| 4-8px | Tight: related items (icon + label, avatar + name) |
| 12-16px | Medium: between groups within a section |
| 24-32px | Wide: between distinct sections |
| 48px+ | Vast: major page section breaks |

### Border Radius

Scale: `0px 10px 10px, .4rem, .5rem, .6rem, .8rem, 1rem, 3px, 4px, 4px 0px 0px 4px, 6px, 8px, 10px, 12px, 16px, 100%, 999px`
Default: `4px 0px 0px 4px`

### Container

Max-width: `1024px`, centered with auto margins.

### Breakpoints

| Name | Value |
|------|-------|
| xs | 480px |
| md | 768px |
| lg | 769px |
| lg | 950px |
| lg | 1024px |
| xl | 1025px |

Mobile-first: design for small screens, layer on responsive overrides.

## Component Patterns

### Card

```css
.card {
  background: #4a2323;
  border: 1px solid #222222;
  border-radius: 4px 0px 0px 4px;
  padding: 16px;
  box-shadow: 0 2px 4px #0003;
}
```

```html
<div class="card">
  <h3>Card Title</h3>
  <p>Card content goes here.</p>
</div>
```

### Button

```css
/* Primary */
.btn-primary {
  background: #00aa77;
  color: #ff77c9;
  border-radius: 4px 0px 0px 4px;
  padding: 8px 16px;
  font-weight: 500;
  transition: opacity 150ms ease;
}
.btn-primary:hover { opacity: 0.9; }

/* Ghost */
.btn-ghost {
  background: transparent;
  border: 1px solid #222222;
  color: #ff77c9;
  border-radius: 4px 0px 0px 4px;
  padding: 8px 16px;
}
```

```html
<button class="btn-primary">Get Started</button>
<button class="btn-ghost">Learn More</button>
```

### Input

```css
.input {
  background: #322312;
  border: 1px solid #222222;
  border-radius: 4px 0px 0px 4px;
  padding: 8px 12px;
  color: #ff77c9;
  font-size: 14px;
}
.input:focus { border-color: #00aa77; outline: none; }
```

```html
<input class="input" type="text" placeholder="Search..." />
```

### Badge / Chip

```css
.badge {
  display: inline-flex;
  align-items: center;
  padding: 4px 8px;
  border-radius: 9999px;
  font-size: 12px;
  font-weight: 500;
  background: #4a2323;
  color: #8c416f;
}
```

```html
<span class="badge">New</span>
<span class="badge">Beta</span>
```

### Modal / Dialog

```css
.modal-backdrop { background: rgba(0, 0, 0, 0.6); }
.modal {
  background: #4a2323;
  border: 1px solid #222222;
  border-radius: 999px;
  padding: 24px;
  max-width: 480px;
  width: 90vw;
  box-shadow: 0 4px 20px #0000004d;
}
```

```html
<div class="modal-backdrop">
  <div class="modal">
    <h2>Dialog Title</h2>
    <p>Dialog content.</p>
    <button class="btn-primary">Confirm</button>
    <button class="btn-ghost">Cancel</button>
  </div>
</div>
```

### Table

```css
.table { width: 100%; border-collapse: collapse; }
.table th {
  text-align: left;
  padding: 8px 12px;
  font-weight: 500;
  font-size: 12px;
  color: #8c416f;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  border-bottom: 1px solid #222222;
}
.table td {
  padding: 12px;
  border-bottom: 1px solid #222222;
}
```

```html
<table class="table">
  <thead><tr><th>Name</th><th>Status</th><th>Date</th></tr></thead>
  <tbody>
    <tr><td>Item One</td><td>Active</td><td>Jan 1</td></tr>
    <tr><td>Item Two</td><td>Pending</td><td>Jan 2</td></tr>
  </tbody>
</table>
```

### Navigation

```css
.nav {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 12px 16px;
  border-bottom: 1px solid #222222;
}
.nav-link {
  color: #8c416f;
  padding: 8px 12px;
  border-radius: 4px 0px 0px 4px;
  transition: color 150ms;
}
.nav-link:hover { color: #ff77c9; }
.nav-link.active { color: #00aa77; }
```

```html
<nav class="nav">
  <a href="/" class="nav-link active">Home</a>
  <a href="/about" class="nav-link">About</a>
  <a href="/pricing" class="nav-link">Pricing</a>
  <button class="btn-primary" style="margin-left: auto">Get Started</button>
</nav>
```

## Page Structure

The following page sections were detected:

- **Cta** — Call-to-action section

When building pages, follow this section order and structure.

## Animation & Motion

This project uses **expressive motion**. Animations are part of the design language.

### CSS Animations

- `splide-loading`
- `scroll`
- `moveAlongPath`
- `quiet`
- `normal`

### Motion Tokens

- **Duration scale:** `0ms`, `200ms`, `250ms`, `300ms`, `600ms`, `9999000ms`
- **Easing functions:** `linear`, `ease`, `ease-in-out`, `cubic-bezier(.25,.46,.45,.94)`
- **Animated properties:** `transform`

### Motion Guidelines

- **Duration:** Use values from the duration scale above. Short (0ms) for micro-interactions, long (9999000ms) for page transitions
- **Easing:** Use `linear` as the default easing curve
- **Direction:** Elements enter from bottom/right, exit to top/left
- **Reduced motion:** Always respect `prefers-reduced-motion` — disable animations when set

## Depth & Elevation

### Shadow Tokens

- Raised (cards, buttons): `0 2px 4px #0003`
- Floating (dropdowns, popovers): `0 4px 20px #0000004d`
- Overlay (modals, dialogs): `0 0 0 1000px var(--current-color-40) inset`

### Z-Index Scale

`0, 1, 2, 3, 5, 9, 10, 1001, 9998, 9999, 10000, 9999999999`

Use these exact values — never invent z-index values.

## Anti-Patterns (Never Do)

- **No gradients** — solid colors only, everywhere
- **No blur effects** — no backdrop-blur, no filter: blur()
- **No zebra striping** — tables and lists use borders for separation
- **No invented colors** — every hex value must come from the palette above
- **No arbitrary spacing** — every dimension is a multiple of 4px
- **No extra fonts** — only GT-Planar and ABCReproMono are allowed
- **No arbitrary border-radius** — use the scale: .4rem, .5rem, .6rem, .8rem, 1rem, 3px, 4px, 6px, 8px, 10px
- **No opacity for disabled states** — use muted colors instead

## Workflow

1. **Read** `references/DESIGN.md` before writing any UI code
2. **Pick colors** from the Color System section — never invent new ones
3. **Set typography** — GT-Planar, ABCReproMono only, using the type scale
4. **Build layout** on the 4px grid — check every margin, padding, gap
5. **Match components** to patterns above before creating new ones
6. **Apply elevation** — use shadow tokens
7. **Validate** — every value traces back to a design token. No magic numbers.

## Brand Spec

- **Favicon:** `/favicon.ico`
- **Site URL:** `https://shelby.ashfall.studio/#home__intro`
- **Brand color:** `#00aa77`
- **Brand typeface:** GT-Planar

## Quick Reference

```
Background:     #322312
Surface:        #4a2323
Text:           #ff77c9 / (not extracted)
Accent:         #00aa77
Border:         #222222
Font:           GT-Planar
Spacing:        4px grid
Radius:         4px 0px 0px 4px
Components:     3 detected
```

## When to Trigger

Activate this skill when:
- Creating new components, pages, or visual elements for shelby-ashfall
- Writing CSS, Tailwind classes, styled-components, or inline styles
- Building page layouts, templates, or responsive designs
- Reviewing UI code for design consistency
- The user mentions "shelby-ashfall" design, style, UI, or theme
- Generating mockups, wireframes, or visual prototypes

---

# Full Reference Files

> Every output file is embedded below. Claude has full design system context from /skills alone.

## Design System Tokens (DESIGN.md)

# shelby-ashfall DESIGN.md

> Auto-generated design system — reverse-engineered via static analysis by skillui.
> Frameworks: None detected
> Colors: 19 · Fonts: 2 · Components: 3
> Icon library: not detected · State: not detected
> Primary theme: dark · Dark mode toggle: no · Motion: expressive

## Visual Reference

**Match this design exactly** — study colors, fonts, spacing, and component shapes before writing any UI code.

![shelby-ashfall Homepage](../screenshots/homepage.png)

---

## 1. Visual Theme & Atmosphere

This is a **dark-themed** interface with a cool tone. Depth is expressed through layered shadows and subtle surface color variation. Typography uses **GT-Planar** throughout — a technical, developer-focused choice that maintains consistency. Spacing follows a **4px base grid** (compact density), with scale: 2, 4, 6, 8, 10, 12, 14, 16px. The accent color **#00aa77** anchors interactive elements (buttons, links, focus rings). Motion is expressive — spring physics, layout animations, and staggered reveals are part of the visual language.

---

## 2. Color Palette & Roles

| Token | Hex | Role | Use |
|---|---|---|---|
| background | `#322312` | background | Page background, darkest surface |
| surface | `#4a2323` | surface | Card and panel backgrounds |
| text-primary | `#ff77c9` | text-primary | Headings and body text |
| border | `#222222` | border | Dividers, card borders, outlines |
| accent | `#00aa77` | accent | CTAs, links, focus rings, active states |
| danger | `#ffb3a3` | danger | Error states, destructive actions |
| success | `#b6f7a5` | success | Success states, positive indicators |
| warning | `#e5a100` | warning | Warning states, caution indicators |
| info | `#00bbff` | info | Informational highlights |
| unknown | `#ffdfef` | unknown | Palette color |
| unknown | `#470b64` | unknown | Palette color |
| unknown | `#ffffff` | unknown | Palette color |
| unknown | `#ffc2e1` | unknown | Palette color |
| unknown | `#cccccc` | unknown | Palette color |
| unknown | `#000000` | unknown | Palette color |
| unknown | `#eee2ff` | unknown | Palette color |
| unknown | `#f0f0f0` | unknown | Palette color |
| unknown | `#9fe878` | unknown | Palette color |
| unknown | `#de8aff` | unknown | Palette color |


---

## 3. Typography Rules

**Font Stack:**
- **GT-Planar** — Heading 1, Heading 2, Heading 3
- **ABCReproMono** — Body, Caption, Code

**Font Sources:**

```css
@font-face {
  font-family: "GT-Planar";
  src: url("fonts/GT-Planar-700.woff2") format("woff2");
  font-weight: 700;
}
@font-face {
  font-family: "ABCReproMono";
  src: url("fonts/ABCReproMono-500.woff2") format("woff2");
  font-weight: 500;
}
```

| Role | Font | Size | Weight |
|---|---|---|---|
| Heading 1 | GT-Planar | 18.8rem | 700 |
| Heading 2 | GT-Planar | 16.2rem | 700 |
| Heading 3 | GT-Planar | 10rem | 700 |
| Body | ABCReproMono | 1.1rem | 400 |
| Caption | ABCReproMono | 1.2rem | 400 |
| Code | ABCReproMono | 14px | 400 |

**Typographic Rules:**
- Use **GT-Planar** for all text — do not mix font families
- Maintain consistent hierarchy: no more than 3-4 font sizes per screen
- Headings use bold (600-700), body uses regular (400)
- Line height: 1.5 for body text, 1.2 for headings
- Use color and opacity for secondary hierarchy, not additional font sizes


---

## 4. Component Stylings

### Navigation (1)

**Navigation** — `html`

### Data Input (1)

**Button** — `html`
- Animation: 

### Media (1)

**Icon** — `html`



---

## 5. Layout Principles

- **Base spacing unit:** 4px
- **Spacing scale:** 2, 4, 6, 8, 10, 12, 14, 16, 18, 20, 22, 24
- **Border radius:** 0px 10px 10px, .4rem, .5rem, .6rem, .8rem, 1rem, 3px, 4px, 4px 0px 0px 4px, 6px, 8px, 10px, 12px, 16px, 100%, 999px
- **Max content width:** 1024px

**Spacing as Meaning:**
| Spacing | Use |
|---|---|
| 4-8px | Tight: related items within a group |
| 12-16px | Medium: between groups |
| 24-32px | Wide: between sections |
| 48px+ | Vast: major section breaks |


---

## 6. Depth & Elevation

### Raised — cards, buttons, interactive elements

- `0 2px 4px #0003`

### Floating — dropdowns, popovers, modals

- `0 4px 20px #0000004d`

### Overlay — full-screen overlays, top-level dialogs

- `0 0 0 1000px var(--current-color-40) inset`

### Z-Index Scale

`0, 1, 2, 3, 5, 9, 10, 1001, 9998, 9999, 10000, 9999999999`



---

## 7. Animation & Motion

This project uses **expressive motion**. Animations are an integral part of the experience.

### CSS Animations

- `@keyframes splide-loading`
- `@keyframes scroll`
- `@keyframes moveAlongPath`
- `@keyframes quiet`
- `@keyframes normal`
- `@keyframes blink`
- `@keyframes loud`
- `@keyframes sound-bars-animation`

### Animated Components

- **Button**: 

### Motion Guidelines

- Duration: 150-300ms for micro-interactions, 300-500ms for page transitions
- Easing: `ease-out` for enters, `ease-in` for exits
- Always respect `prefers-reduced-motion`


---

## 8. Do's and Don'ts

### Do's

- Use `#00aa77` for interactive elements (buttons, links, focus rings)
- Use `#322312` as the primary page background
- Use **GT-Planar** for all UI text
- Follow the **4px** spacing grid for all margins, padding, and gaps
- Use the defined shadow tokens for elevation — see Section 6
- Use border-radius from the scale: 0px 10px 10px, .4rem, .5rem, .6rem, .8rem
- Reuse existing components from Section 4 before creating new ones

### Don'ts

- Don't introduce colors outside this palette — extend the design tokens first
- Don't mix font families — use GT-Planar consistently
- Don't use arbitrary spacing values — stick to multiples of 4px
- Don't create custom box-shadow values outside the system tokens
- Don't use gradients — the design uses solid colors only
- Don't use arbitrary border-radius values — pick from the defined scale
- Don't duplicate component patterns — check Section 4 first
- Don't use backdrop-blur or blur effects

### Anti-Patterns (detected from codebase)

- No gradient backgrounds
- No blur or backdrop-blur effects
- No zebra striping on tables/lists


---

## 9. Responsive Behavior

| Name | Value | Source |
|---|---|---|
| xs | 480px | css |
| md | 768px | css |
| lg | 769px | css |
| lg | 950px | css |
| lg | 1024px | css |
| xl | 1025px | css |

**Approach:** Use `@media (min-width: ...)` queries matching the breakpoints above.


---

## 10. Agent Prompt Guide

Use these as starting points when building new UI:

### Build a Card

```
Background: #4a2323
Border: 1px solid #222222
Radius: 4px 0px 0px 4px
Padding: 16px
Font: GT-Planar
Use shadow tokens from Section 6.
```

### Build a Button

```
Primary: bg #00aa77, text white
Ghost: bg transparent, border #222222
Padding: 8px 16px
Radius: 4px 0px 0px 4px
Hover: opacity 0.9 or lighter shade
Focus: ring with #00aa77
```

### Build a Page Layout

```
Background: #322312
Max-width: 1024px, centered
Grid: 4px base
Responsive: mobile-first, breakpoints from Section 9
```

### Build a Stats Card

```
Surface: #4a2323
Label: var(--text-muted) (muted, 12px, uppercase)
Value: #ff77c9 (primary, 24-32px, bold)
Status: use success/warning/danger from Section 2
```

### Build a Form

```
Input bg: #322312
Input border: 1px solid #222222
Focus: border-color #00aa77
Label: var(--text-muted) 12px
Spacing: 16px between fields
Radius: 4px 0px 0px 4px
```

### General Component

```
1. Read DESIGN.md Sections 2-6 for tokens
2. Colors: only from palette
3. Font: GT-Planar, type scale from Section 3
4. Spacing: 4px grid
5. Components: match patterns from Section 4
6. Elevation: shadow tokens
```

## Visual Guide — Screenshots (VISUAL_GUIDE.md)

# shelby-ashfall — Visual Guide

> Master visual reference. Study every screenshot carefully before implementing any UI.
> Match colors, layout, typography, spacing, and motion states exactly.

## Scroll Journey

The page has cinematic scroll animations. Each screenshot below shows the exact visual state at that scroll depth.
**Replicate these transitions precisely** — the design changes dramatically as you scroll.

### Hero — Above the fold

*Scroll position: 0px of 15733px total*

![Hero — Above the fold](../screens/scroll/scroll-000.png)

### 17% scroll depth

*Scroll position: 2522px of 15733px total*

![17% scroll depth](../screens/scroll/scroll-017.png)

### 33% scroll depth

*Scroll position: 4895px of 15733px total*

![33% scroll depth](../screens/scroll/scroll-033.png)

### 50% scroll depth

*Scroll position: 7417px of 15733px total*

![50% scroll depth](../screens/scroll/scroll-050.png)

### 67% scroll depth

*Scroll position: 9938px of 15733px total*

![67% scroll depth](../screens/scroll/scroll-067.png)

### 83% scroll depth

*Scroll position: 12311px of 15733px total*

![83% scroll depth](../screens/scroll/scroll-083.png)

### Footer — End of page

*Scroll position: 14833px of 15733px total*

![Footer — End of page](../screens/scroll/scroll-100.png)

## Full Page Screenshots

### Shelby | Global Object Storage for AI

*URL: `https://shelby.ashfall.studio/#home__intro`*

![Shelby | Global Object Storage for AI](../screens/pages/home.png)

### Cost Calculator | Shelby

*URL: `https://shelby.ashfall.studio/calculator`*

![Cost Calculator | Shelby](../screens/pages/calculator.png)

### article-storage-layer-for-ai

*URL: `https://shelby.ashfall.studio/article/storage-layer-for-ai`*

![article-storage-layer-for-ai](../screens/pages/article-storage-layer-for-ai.png)

### Shelby Early Access Is Live. AI Demands a Different Data Layer. We Built It.

*URL: `https://shelby.ashfall.studio/article/shelby-early-access`*

![Shelby Early Access Is Live. AI Demands a Different Data Layer. We Built It.](../screens/pages/article-shelby-early-access.png)

### Shelby Terms and Conditions | User Agreement

*URL: `https://shelby.ashfall.studio/terms-of-service`*

![Shelby Terms and Conditions | User Agreement](../screens/pages/terms-of-service.png)

### privacy-policy

*URL: `https://shelby.ashfall.studio/privacy-policy`*

![privacy-policy](../screens/pages/privacy-policy.png)

## Section Screenshots

Clipped sections showing individual components in context.

### Section 1 — `section`

*1438×900px*

![Section 1](../screens/sections/home-section-1.png)

### Section 1 — `section`

*1440×570px*

![Section 1](../screens/sections/calculator-section-1.png)

### Section 3 — `main > div`

*1440×670px*

![Section 3](../screens/sections/calculator-section-3.png)

### Section 1 — `section`

*1206×576px*

![Section 1](../screens/sections/article-storage-layer-for-ai-section-1.png)

### Section 1 — `section`

*1206×436px*

![Section 1](../screens/sections/article-shelby-early-access-section-1.png)

### Section 1 — `section`

*1440×900px*

![Section 1](../screens/sections/terms-of-service-section-1.png)

### Section 3 — `[class*="hero"]`

*1440×259px*

![Section 3](../screens/sections/terms-of-service-section-3.png)

### Section 1 — `section`

*1440×900px*

![Section 1](../screens/sections/privacy-policy-section-1.png)

### Section 3 — `[class*="hero"]`

*1440×259px*

![Section 3](../screens/sections/privacy-policy-section-3.png)

## Animations & Motion (ANIMATIONS.md)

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

## Layout & Grid (LAYOUT.md)

# Layout Reference

> Auto-extracted from live DOM. Use this to understand how the site is structured spatially.

## Spacing System

**Base grid:** 4px

**Scale:** `2, 4, 6, 8, 10, 12, 14, 16, 18, 20, 22, 24, 30, 32, 34` px

| Spacing | Semantic Use |
|---------|-------------|
| 4px | Tight — within a component |
| 8px | Medium — between sibling items |
| 16px | Wide — between sections |
| 32px | Vast — major section breaks |

## Flex Layouts

| Element | Direction | Justify | Align | Gap | Children |
|---------|-----------|---------|-------|-----|----------|
| `footer.footer` | row | space-between | — | — | 1 |
| `section.home__solutions` | row | center | center | — | 2 |
| `div.footer__content__wrapper` | row | space-between | — | — | 2 |
| `div.home__hero__wrapper` | column | center | center | 50px | 4 |
| `div.key-features__wrapper` | row | center | center | — | 2 |
| `div.home__solutions__wrapper` | column | center | — | — | 2 |
| `div.footer__content__wrapper__right.column-lg-6` | row | space-between | — | — | 3 |

## Structural Containers

### `<header>` (`header.header.column-lg-12`)

```
display:          block
max-width:        calc(85.7143% - 27.8571px)
children:         1
```

### `<footer>` (`footer.footer`)

```
display:          flex
flex-direction:   row
justify-content:  space-between
align-items:      —
padding:          55px 0px 50px
children:         1
```

### `<section>` (`section#home__key-features.home__key-features`)

```
display:          block
children:         1
```

### `<section>` (`section.home__hero`)

```
display:          block
children:         1
```

### `<section>` (`section.home__intro.container`)

```
display:          block
padding:          200px 0px 175px
max-width:        1440px
children:         1
```

### `<section>` (`section.home__partners`)

```
display:          block
padding:          0px 0px 200px
children:         1
```

### `<section>` (`section#home__calculator.home__calculator`)

```
display:          block
padding:          200px 0px 0px
children:         1
```

### `<section>` (`section#home__micro-features.home__micro-features`)

```
display:          block
padding:          200px 0px 0px
children:         2
```

### `<section>` (`section#home__early-access.home__early-access`)

```
display:          block
padding:          200px 0px 0px
children:         1
```

### `<section>` (`section#home__use-cases.home__use-cases`)

```
display:          block
padding:          200px 0px 0px
children:         1
```

### `<section>` (`section.home__teams`)

```
display:          block
padding:          0px 0px 200px
children:         2
```

### `<section>` (`section.home__news`)

```
display:          block
children:         1
```

## Layout Rules

- **Container max-width:** `calc(85.7143% - 27.8571px)` — always center with `margin: auto`
- Primary layout system: **Flexbox**
- Every spacing value must be a multiple of **4px**
- Never use arbitrary margin/padding values outside the spacing scale

## Component Patterns (COMPONENTS.md)

# Component Reference

> Repeated DOM patterns detected by structural analysis. Each component appeared 3+ times.

## Detected Components

| Component | Category | Instances | Key Classes |
|-----------|----------|-----------|-------------|
| **Split Mask** | unknown | 25× | `.split-mask` |
| **Split** | unknown | 20× | `.split` |
| **Partners Slider  Item** | card | 18× | `.partners-slider__item` |
| **Split Word** | unknown | 12× | `.split-word` |
| **Path** | unknown | 9× |  |
| **Section Intro** | unknown | 8× | `.section-intro` |
| **Column Lg 8** | unknown | 7× | `.column-lg-8`, `.column-md-8`, `.column-sm-6` |
| **Cta Button** | button | 6× | `.cta-button`, `.variant-outline` |
| **Cta Button  Background** | button | 6× | `.cta-button__background` |
| **Split Word** | unknown | 5× | `.split-word` |
| **Column Lg 6** | card | 5× | `.column-lg-6`, `.column-md-6`, `.column-sm-6` |
| **Key Features  Item  Content** | card | 5× | `.key-features__item__content` |
| **Column Lg 9** | card | 5× | `.column-lg-9`, `.column-md-10`, `.column-sm-6` |
| **Key Features  Item  Content  Logo** | card | 5× | `.key-features__item__content__logo` |
| **Key Features  Item  Content  Logo  Wrapper** | card | 5× | `.key-features__item__content__logo__wrapper` |
| **Hex Button** | button | 3× | `.hex-button` |
| **Hex Button  Background** | button | 3× | `.hex-button__background` |
| **Section Intro  Text** | unknown | 3× | `.section-intro__text` |
| **Partners Slider  Item  Wrapper** | card | 3× | `.partners-slider__item__wrapper` |
| **Key Features  Item  Content  Title** | card | 3× | `.key-features__item__content__title` |

## Cards

### Partners Slider  Item

**Instances found:** 18

**CSS classes:** `.partners-slider__item`

**HTML structure:**

```html
<div class="partners-slider__item"><div><svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 175 180"><g fill="#000" clip-path="url(#a)"><path d="M18.692 90.685a9.76 9.76 0 0 0-2.4-9.781 9.66 9.66 0 0 0-13.629-.076l-.077.076a9.7 9.7 0 0 0-2.83 6.489v11.226a14.5 14.5 0 0 0 2.907 2.039v-12.71a6 6 0 0 1 0-.327v-.013a6.8 6.8 0 0 1 2.279-4.916 6.76 6.76 0 0 1 9.432.426 6.82 6.82 0 0 1-.141 9.478 6.76 6.76 0 0 1-6.522 1.77v-2.41a4.49 4.49 0 0 0 4.91-.977 4.53 4.53 0 0 0 0-6.389 4.482 4.482 0 0 0-4.844-1.004 4.5 4.5 0 0 0-2.024 1.609 4.53 4.53 0 0 0-.81 2.461v8.751a9.657 9.657 0 0 0 11.35
```

**Base styles (from design tokens):**

```css
.partners-slider__item {
  background: #4a2323;
  border: 1px solid #222222;
  border-radius: 4px 0px 0px 4px;
  padding: 8px;
}```

### Column Lg 6

**Instances found:** 5

**CSS classes:** `.column-lg-6` `.column-md-6` `.column-sm-6` `.column-xs-6` `.key-features__item`

**HTML structure:**

```html
<li class="key-features__item column-lg-6 column-md-6 column-sm-6 column-xs-6"><div class="key-features__item__content" style="will-change: auto; transition: none; translate: none; rotate: none; scale: none; transform-origin: 50% 50%; transform: translate3d(0px, 0px, 0px) rotate(-1deg) rotateY(-14deg) rotateX(12deg);"><div class="key-features__item__content__number"><span>01</span></div><div class="key-features__item__content__title"><h2><!---->One namespace. </h2><h2><!---->Any region</h2></div><div class="key-features__item__content__text column-lg-9 column-md-10 column-sm-6 column-xs-6"><p>
```

**Base styles (from design tokens):**

```css
.column-lg-6 {
  background: #4a2323;
  border: 1px solid #222222;
  border-radius: 4px 0px 0px 4px;
  padding: 8px;
}```

### Key Features  Item  Content

**Instances found:** 5

**CSS classes:** `.key-features__item__content`

**HTML structure:**

```html
<div class="key-features__item__content" style="will-change: auto; transition: none; translate: none; rotate: none; scale: none; transform-origin: 50% 50%; transform: translate3d(0px, 0px, 0px) rotate(-1deg) rotateY(-14deg) rotateX(12deg);"><div class="key-features__item__content__number"><span>01</span></div><div class="key-features__item__content__title"><h2><!---->One namespace. </h2><h2><!---->Any region</h2></div><div class="key-features__item__content__text column-lg-9 column-md-10 column-sm-6 column-xs-6"><p>No regional buckets. No duplicated copie…</p></div><div class="key-features__it
```

**Base styles (from design tokens):**

```css
.key-features__item__content {
  background: #4a2323;
  border: 1px solid #222222;
  border-radius: 4px 0px 0px 4px;
  padding: 8px;
}```

### Column Lg 9

**Instances found:** 5

**CSS classes:** `.column-lg-9` `.column-md-10` `.column-sm-6` `.column-xs-6` `.key-features__item__content__text`

**HTML structure:**

```html
<div class="key-features__item__content__text column-lg-9 column-md-10 column-sm-6 column-xs-6"><p>No regional buckets. No duplicated copie…</p></div>
```

**Base styles (from design tokens):**

```css
.column-lg-9 {
  background: #4a2323;
  border: 1px solid #222222;
  border-radius: 4px 0px 0px 4px;
  padding: 8px;
}```

### Key Features  Item  Content  Logo

**Instances found:** 5

**CSS classes:** `.key-features__item__content__logo`

**HTML structure:**

```html
<div class="key-features__item__content__logo"><div class="key-features__item__content__logo__wrapper"></div></div>
```

**Base styles (from design tokens):**

```css
.key-features__item__content__logo {
  background: #4a2323;
  border: 1px solid #222222;
  border-radius: 4px 0px 0px 4px;
  padding: 8px;
}```

### Key Features  Item  Content  Logo  Wrapper

**Instances found:** 5

**CSS classes:** `.key-features__item__content__logo__wrapper`

**HTML structure:**

```html
<div class="key-features__item__content__logo__wrapper"></div>
```

**Base styles (from design tokens):**

```css
.key-features__item__content__logo__wrapper {
  background: #4a2323;
  border: 1px solid #222222;
  border-radius: 4px 0px 0px 4px;
  padding: 8px;
}```

### Partners Slider  Item  Wrapper

**Instances found:** 3

**CSS classes:** `.partners-slider__item__wrapper`

**HTML structure:**

```html
<div class="partners-slider__item__wrapper"><div class="partners-slider__item"><div><svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 175 180"><g fill="#000" clip-path="url(#a)"><path d="M18.692 90.685a9.76 9.76 0 0 0-2.4-9.781 9.66 9.66 0 0 0-13.629-.076l-.077.076a9.7 9.7 0 0 0-2.83 6.489v11.226a14.5 14.5 0 0 0 2.907 2.039v-12.71a6 6 0 0 1 0-.327v-.013a6.8 6.8 0 0 1 2.279-4.916 6.76 6.76 0 0 1 9.432.426 6.82 6.82 0 0 1-.141 9.478 6.76 6.76 0 0 1-6.522 1.77v-2.41a4.49 4.49 0 0 0 4.91-.977 4.53 4.53 0 0 0 0-6.389 4.482 4.482 0 0 0-4.844-1.004 4.5 4.5 0 0 0-2.024 1.609 4.53 4.53 0
```

**Base styles (from design tokens):**

```css
.partners-slider__item__wrapper {
  background: #4a2323;
  border: 1px solid #222222;
  border-radius: 4px 0px 0px 4px;
  padding: 8px;
}```

### Key Features  Item  Content  Title

**Instances found:** 3

**CSS classes:** `.key-features__item__content__title`

**HTML structure:**

```html
<div class="key-features__item__content__title"><h2><!---->One namespace. </h2><h2><!---->Any region</h2></div>
```

**Base styles (from design tokens):**

```css
.key-features__item__content__title {
  background: #4a2323;
  border: 1px solid #222222;
  border-radius: 4px 0px 0px 4px;
  padding: 8px;
}```

## Buttons

### Cta Button

**Instances found:** 6

**CSS classes:** `.cta-button` `.variant-outline`

**HTML structure:**

```html
<a class="cta-button is-orange variant-outline" style="--btn-fill:var(--current-color-10);--btn-fill-hover:var(--current-color-40);--btn-stroke:var(--current-color-100);--btn-stroke-hover:var(--current-color-100);--btn-text-hover:var(--current-color-100);" href="https://docs.shelby.xyz/protocol" target="_blank" rel="noopener noreferrer" data-v-bed8293c="" data-v-565525a4=""><div class="cta-button__background" data-v-565525a4=""><div class="right-part" data-v-565525a4=""><svg width="12" height="40" viewBox="0 0 12 40" fill="none" xmlns="http://www.w3.org/2000/svg" data-v-565525a4=""><path d="M8
```

**Base styles (from design tokens):**

```css
.cta-button {
  background: #00aa77;
  color: #ff77c9;
  border-radius: 4px 0px 0px 4px;
  padding: 4px 8px;
  cursor: pointer;
}```

### Cta Button  Background

**Instances found:** 6

**CSS classes:** `.cta-button__background`

**HTML structure:**

```html
<div class="cta-button__background" data-v-565525a4=""><div class="right-part" data-v-565525a4=""><svg width="12" height="40" viewBox="0 0 12 40" fill="none" xmlns="http://www.w3.org/2000/svg" data-v-565525a4=""><path d="M8 0H0v40h.492a6 6 0 0 0 5.204-3.014l4.712-8.212A12 12 0 0 0 12 22.802V4a4 4 0 0 0-4-4Z" data-v-565525a4=""></path></svg></div></div>
```

**Base styles (from design tokens):**

```css
.cta-button__background {
  background: #00aa77;
  color: #ff77c9;
  border-radius: 4px 0px 0px 4px;
  padding: 4px 8px;
  cursor: pointer;
}```

### Hex Button

**Instances found:** 3

**CSS classes:** `.hex-button`

**HTML structure:**

```html
<button data-v-12ad6899="" class="hex-button" style="translate: none; rotate: none; scale: none; visibility: visible; transform: translate(0px, 0px);"><div data-v-12ad6899="" class="hex-button__background"><svg data-v-12ad6899="" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 46 40" width="100%" height="100%"><path data-v-12ad6899="" class="bg" fill="var(--current-color-10)" d="M13.875 0H32.125C33.8195 0 35.3858 0.882217 36.2354 2.30947L45.3628 17.6905C46.2124 19.1178 46.2124 20.8822 45.3628 22.3095L36.2354 37.6905C35.3858 39.1178 33.8195 40 32.125 40H13.875C12.1805 40 10.6142 39.
```

**Base styles (from design tokens):**

```css
.hex-button {
  background: #00aa77;
  color: #ff77c9;
  border-radius: 4px 0px 0px 4px;
  padding: 4px 8px;
  cursor: pointer;
}```

### Hex Button  Background

**Instances found:** 3

**CSS classes:** `.hex-button__background`

**HTML structure:**

```html
<div data-v-12ad6899="" class="hex-button__background"><svg data-v-12ad6899="" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 46 40" width="100%" height="100%"><path data-v-12ad6899="" class="bg" fill="var(--current-color-10)" d="M13.875 0H32.125C33.8195 0 35.3858 0.882217 36.2354 2.30947L45.3628 17.6905C46.2124 19.1178 46.2124 20.8822 45.3628 22.3095L36.2354 37.6905C35.3858 39.1178 33.8195 40 32.125 40H13.875C12.1805 40 10.6142 39.1178 9.76459 37.6905L0.637207 22.3095C-0.212402 20.8822 -0.212402 19.1178 0.637207 17.6905L9.76459 2.30947C10.6142 0.882217 12.1805 0 13.875 0Z"></path
```

**Base styles (from design tokens):**

```css
.hex-button__background {
  background: #00aa77;
  color: #ff77c9;
  border-radius: 4px 0px 0px 4px;
  padding: 4px 8px;
  cursor: pointer;
}```

## Other Components

### Split Mask

**Instances found:** 25

**CSS classes:** `.split-mask`

**HTML structure:**

```html
<div class="split-mask" aria-hidden="true" style="position: relative; display: block; text-align: left; overflow: clip;"><div class="split" aria-hidden="true" style="position: relative; display: block; text-align: left; translate: none; rotate: none; scale: none; transform-origin: 0% 50%; transform: translate3d(0px, 0px, 0px); visibility: visible; background-position: -200% 0px;"> <p> <!---->Shelby stores your data </p></div></div>
```

**Base styles (from design tokens):**

```css
.split-mask {
  background: #4a2323;
  padding: 4px;
}```

### Split

**Instances found:** 20

**CSS classes:** `.split`

**HTML structure:**

```html
<div class="split" aria-hidden="true" style="position: relative; display: block; text-align: left; translate: none; rotate: none; scale: none; transform-origin: 0% 50%; transform: translate3d(0px, 0px, 0px); visibility: visible; background-position: -200% 0px;"> <p> <!---->Shelby stores your data </p></div>
```

**Base styles (from design tokens):**

```css
.split {
  background: #4a2323;
  padding: 4px;
}```

### Split Word

**Instances found:** 12

**CSS classes:** `.split-word`

**HTML structure:**

```html
<div class="split-word" aria-hidden="true" style="position: relative; display: inline-block; translate: none; rotate: none; scale: none; transform: translate(0px, 0px); visibility: visible;">Where</div>
```

**Base styles (from design tokens):**

```css
.split-word {
  background: #4a2323;
  padding: 4px;
}```

### Path

**Instances found:** 9

**HTML structure:**

```html
<path data-v-12ad6899="" class="bg" fill="var(--current-color-10)" d="M13.875 0H32.125C33.8195 0 35.3858 0.882217 36.2354 2.30947L45.3628 17.6905C46.2124 19.1178 46.2124 20.8822 45.3628 22.3095L36.2354 37.6905C35.3858 39.1178 33.8195 40 32.125 40H13.875C12.1805 40 10.6142 39.1178 9.76459 37.6905L0.637207 22.3095C-0.212402 20.8822 -0.212402 19.1178 0.637207 17.6905L9.76459 2.30947C10.6142 0.882217 12.1805 0 13.875 0Z"></path>
```

**Base styles (from design tokens):**

```css
.path {
  background: #4a2323;
  padding: 4px;
}```

### Section Intro

**Instances found:** 8

**CSS classes:** `.section-intro`

**HTML structure:**

```html
<div class="section-intro" style="--gradient-color: var(--current-color-100); --gradient-color-secondary: var(--current-color-40);"><div class="section-intro__wrapper column-lg-8 column-md-8 column-xs-6 column-sm-6"><div class="section-intro__tag" style="color: var(--current-color-100); text-align: left; translate: none; rotate: none; scale: none; transform-origin: 0% 50%; transform: translate(0px, 0px); visibility: visible;"><div class="section-intro__tag__wrapper"><span aria-label="meet shelby"><div class="tag-char" aria-hidden="true" style="position: relative; display: inline-block; opacity
```

**Base styles (from design tokens):**

```css
.section-intro {
  background: #4a2323;
  padding: 4px;
}```

### Column Lg 8

**Instances found:** 7

**CSS classes:** `.column-lg-8` `.column-md-8` `.column-sm-6` `.column-xs-6` `.section-intro__wrapper`

**HTML structure:**

```html
<div class="section-intro__wrapper column-lg-8 column-md-8 column-xs-6 column-sm-6"><div class="section-intro__tag" style="color: var(--current-color-100); text-align: left; translate: none; rotate: none; scale: none; transform-origin: 0% 50%; transform: translate(0px, 0px); visibility: visible;"><div class="section-intro__tag__wrapper"><span aria-label="meet shelby"><div class="tag-char" aria-hidden="true" style="position: relative; display: inline-block; opacity: 1;">m</div><div class="tag-char" aria-hidden="true" style="position: relative; display: inline-block; opacity: 1;">e</div><div cla
```

**Base styles (from design tokens):**

```css
.column-lg-8 {
  background: #4a2323;
  padding: 4px;
}```

### Split Word

**Instances found:** 5

**CSS classes:** `.split-word`

**HTML structure:**

```html
<div class="split-word" aria-hidden="true" style="position: relative; display: inline-block;"><div class="split-word" aria-hidden="true" style="position: relative; display: inline-block; translate: none; rotate: none; scale: none; transform: translate(0px, 0px); visibility: visible;">Where</div></div>
```

**Base styles (from design tokens):**

```css
.split-word {
  background: #4a2323;
  padding: 4px;
}```

### Section Intro  Text

**Instances found:** 3

**CSS classes:** `.section-intro__text`

**HTML structure:**

```html
<div class="section-intro__text" aria-label="Shelby stores your data once. AI reads it over and over. Every access is verifiable, fast, and priced for how you actually use it." style="color: var(--current-color-100); text-align: left;"><div class="split-mask" aria-hidden="true" style="position: relative; display: block; text-align: left; overflow: clip;"><div class="split" aria-hidden="true" style="position: relative; display: block; text-align: left; translate: none; rotate: none; scale: none; transform-origin: 0% 50%; transform: translate3d(0px, 0px, 0px); visibility: visible; background-pos
```

**Base styles (from design tokens):**

```css
.section-intro__text {
  background: #4a2323;
  padding: 4px;
}```

## Component Rules

- Match class names exactly from the patterns above
- Each component instance must be visually identical to others of its type
- Do not add extra wrappers or change the DOM structure
- Use `#222222` for all dividers within components
- Use `#00aa77` for all interactive/active states

## Interactions & States (INTERACTIONS.md)

# Interaction Reference

> Micro-interactions extracted from live DOM. Recreate these exactly for authentic feel.

## Coverage

| Component Type | Count | States Captured |
|----------------|-------|----------------|
| Button | 3 | default, hover, focus |
| Link | 3 | default, hover, focus |

## Transition System

These transition declarations were extracted from interactive elements:

```css
transition: all;
transition: background-color 0.3s cubic-bezier(0.59, 0.06, 0.1, 1), color 0.3s cubic-bezier(0.59, 0.06, 0.1, 1);
```

Apply these to all interactive elements. Never invent new durations or easings.

## Button Interactions

### Button 1 — `button`

**States:**

- Default: `../screens/states/button-1-default.png`
- Hover: `../screens/states/button-1-hover.png`
- Focus: `../screens/states/button-1-focus.png`

**On focus:**

```css
/* outline: rgb(255, 119, 201) none 3px → */ outline: rgb(0, 95, 204) auto 1px;
/* outline-color: rgb(255, 119, 201) → */ outline-color: rgb(0, 95, 204);
```

**Transition:** `all`

### Button 2 — `button`

**States:**

- Default: `../screens/states/button-2-default.png`
- Hover: `../screens/states/button-2-hover.png`
- Focus: `../screens/states/button-2-focus.png`

**Transition:** `all`

_No visible style changes detected for this element._

### Button 3 — `button`

**States:**

- Default: `../screens/states/button-3-default.png`
- Hover: `../screens/states/button-3-hover.png`
- Focus: `../screens/states/button-3-focus.png`

**On hover:**

```css
/* color: rgb(255, 119, 201) → */ color: rgb(253, 133, 101);
/* border-color: rgb(255, 119, 201) → */ border-color: rgb(253, 133, 101);
/* outline: rgb(255, 119, 201) none 3px → */ outline: rgb(253, 133, 101) none 3px;
/* outline-color: rgb(255, 119, 201) → */ outline-color: rgb(253, 133, 101);
```

**On focus:**

```css
/* color: rgb(255, 119, 201) → */ color: rgb(253, 133, 101);
/* border-color: rgb(255, 119, 201) → */ border-color: rgb(253, 133, 101);
/* outline: rgb(255, 119, 201) none 3px → */ outline: rgb(253, 133, 101) none 3px;
/* outline-color: rgb(255, 119, 201) → */ outline-color: rgb(253, 133, 101);
```

**Transition:** `all`

## Link Interactions

### Link 1 — `READ DOCS`

**States:**

- Default: `../screens/states/link-1-default.png`
- Hover: `../screens/states/link-1-hover.png`
- Focus: `../screens/states/link-1-focus.png`

**Transition:** `all`

_No visible style changes detected for this element._

### Link 2 — `READ DOCS`

**States:**

- Default: `../screens/states/link-2-default.png`
- Hover: `../screens/states/link-2-hover.png`
- Focus: `../screens/states/link-2-focus.png`

**Transition:** `all`

_No visible style changes detected for this element._

### Link 3 — `a`

**States:**

- Default: `../screens/states/link-3-default.png`
- Hover: `../screens/states/link-3-hover.png`
- Focus: `../screens/states/link-3-focus.png`

**On hover:**

```css
/* background-color: rgb(71, 11, 100) → */ background-color: rgb(226, 201, 248);
/* color: rgb(238, 226, 255) → */ color: rgb(71, 11, 100);
/* border-color: rgb(238, 226, 255) → */ border-color: rgb(71, 11, 100);
/* outline: rgb(238, 226, 255) none 3px → */ outline: rgb(71, 11, 100) none 3px;
/* outline-color: rgb(238, 226, 255) → */ outline-color: rgb(71, 11, 100);
```

**Transition:** `background-color 0.3s cubic-bezier(0.59, 0.06, 0.1, 1), color 0.3s cubic-bezier(0.59, 0.06, 0.1, 1)`

## Interaction Rules

- Accent color `#00aa77` is used for focus rings, active states, and hover highlights
- Hover effects include **color transitions** — use the extracted values, not approximations
- Focus states use **outline** (not box-shadow) — always match the extracted focus ring
- Transition durations in use: `0.3s`
- Always respect `prefers-reduced-motion` — set all transitions to `0s` when enabled

## Design Tokens — JSON Files

### tokens/colors.json
```json
{
  "$schema": "https://design-tokens.github.io/community-group/format/",
  "core": {
    "text-primary": {
      "value": "#ff77c9",
      "role": "text-primary"
    },
    "background": {
      "value": "#322312",
      "role": "background"
    },
    "surface": {
      "value": "#4a2323",
      "role": "surface"
    },
    "border": {
      "value": "#222222",
      "role": "border"
    },
    "accent": {
      "value": "#00aa77",
      "role": "accent"
    }
  },
  "status": {
    "success": {
      "value": "#b6f7a5",
      "role": "success"
    },
    "danger": {
      "value": "#ffb3a3",
      "role": "danger"
    },
    "warning": {
      "value": "#e5a100",
      "role": "warning"
    }
  },
  "extended": {
    "color-ffdfef": {
      "value": "#ffdfef",
      "role": "unknown"
    },
    "color-470b64": {
      "value": "#470b64",
      "role": "unknown"
    },
    "color-ffffff": {
      "value": "#ffffff",
      "role": "unknown"
    },
    "color-ffc2e1": {
      "value": "#ffc2e1",
      "role": "unknown"
    },
    "color-cccccc": {
      "value": "#cccccc",
      "role": "unknown"
    },
    "color-000000": {
      "value": "#000000",
      "role": "unknown"
    },
    "color-eee2ff": {
      "value": "#eee2ff",
      "role": "unknown"
    },
    "color-00bbff": {
      "value": "#00bbff",
      "role": "info"
    },
    "color-f0f0f0": {
      "value": "#f0f0f0",
      "role": "unknown"
    },
    "color-9fe878": {
      "value": "#9fe878",
      "role": "unknown"
    },
    "color-de8aff": {
      "value": "#de8aff",
      "role": "unknown"
    }
  },
  "meta": {
    "theme": "dark",
    "extracted": "2026-04-30"
  }
}
```

### tokens/spacing.json
```json
{
  "base": {
    "value": "4px",
    "description": "Grid unit — all spacing must be multiples of this"
  },
  "unit": "px",
  "scale": {
    "xs": {
      "value": "2px",
      "px": 2
    },
    "sm": {
      "value": "4px",
      "px": 4
    },
    "md": {
      "value": "6px",
      "px": 6
    },
    "lg": {
      "value": "8px",
      "px": 8
    },
    "xl": {
      "value": "10px",
      "px": 10
    },
    "2xl": {
      "value": "12px",
      "px": 12
    },
    "3xl": {
      "value": "14px",
      "px": 14
    },
    "4xl": {
      "value": "16px",
      "px": 16
    },
    "5xl": {
      "value": "18px",
      "px": 18
    },
    "6xl": {
      "value": "20px",
      "px": 20
    }
  },
  "multipliers": {
    "1x": {
      "value": "4px",
      "raw": 4
    },
    "2x": {
      "value": "8px",
      "raw": 8
    },
    "3x": {
      "value": "12px",
      "raw": 12
    },
    "4x": {
      "value": "16px",
      "raw": 16
    },
    "5x": {
      "value": "20px",
      "raw": 20
    },
    "6x": {
      "value": "24px",
      "raw": 24
    },
    "7x": {
      "value": "28px",
      "raw": 28
    },
    "8x": {
      "value": "32px",
      "raw": 32
    },
    "9x": {
      "value": "36px",
      "raw": 36
    },
    "10x": {
      "value": "40px",
      "raw": 40
    },
    "11x": {
      "value": "44px",
      "raw": 44
    },
    "12x": {
      "value": "48px",
      "raw": 48
    },
    "13x": {
      "value": "52px",
      "raw": 52
    },
    "14x": {
      "value": "56px",
      "raw": 56
    },
    "15x": {
      "value": "60px",
      "raw": 60
    },
    "16x": {
      "value": "64px",
      "raw": 64
    }
  },
  "meta": {
    "totalValues": 15,
    "min": 2,
    "max": 34
  }
}
```

### tokens/typography.json
```json
{
  "families": [
    "GT-Planar",
    "ABCReproMono"
  ],
  "scale": {
    "heading-1": {
      "fontFamily": "GT-Planar",
      "fontSize": "18.8rem",
      "fontWeight": "700",
      "lineHeight": null,
      "source": "css"
    },
    "heading-2": {
      "fontFamily": "GT-Planar",
      "fontSize": "16.2rem",
      "fontWeight": "700",
      "lineHeight": null,
      "source": "css"
    },
    "heading-3": {
      "fontFamily": "GT-Planar",
      "fontSize": "10rem",
      "fontWeight": "700",
      "lineHeight": null,
      "source": "css"
    },
    "body": {
      "fontFamily": "ABCReproMono",
      "fontSize": "1.1rem",
      "fontWeight": "400",
      "lineHeight": null,
      "source": "css"
    },
    "caption": {
      "fontFamily": "ABCReproMono",
      "fontSize": "1.2rem",
      "fontWeight": "400",
      "lineHeight": null,
      "source": "css"
    },
    "code": {
      "fontFamily": "ABCReproMono",
      "fontSize": "14px",
      "fontWeight": "400",
      "lineHeight": null,
      "source": "css"
    }
  },
  "fontFaces": [
    {
      "family": "GT-Planar",
      "src": "https://shelby.ashfall.studio/_nuxt/GT-Planar-Bold.Bw1Biy0W.woff2",
      "format": "woff2",
      "weight": "700"
    },
    {
      "family": "ABCReproMono",
      "src": "https://shelby.ashfall.studio/_nuxt/ABCReproMono-Medium.CWbNLjpk.woff2",
      "format": "woff2",
      "weight": "500"
    },
    {
      "family": "GT-Planar",
      "src": "https://shelby.ashfall.studio/_nuxt/GT-Planar-Medium.Bt9UBZ2W.woff2",
      "format": "woff2",
      "weight": "500"
    },
    {
      "family": "GT-Planar",
      "src": "https://shelby.ashfall.studio/_nuxt/GT-Planar-Light.8dsaK9tl.woff2",
      "format": "woff2",
      "weight": "300"
    }
  ],
  "rules": {
    "maxSizesPerScreen": 4,
    "headingWeightRange": "600-700",
    "bodyWeight": 400,
    "lineHeightBody": 1.5,
    "lineHeightHeading": 1.2
  }
}
```

## Bundled Fonts (fonts/)

The following font files are bundled in the `fonts/` directory:

- `fonts/ABCReproMono-500.woff2`
- `fonts/GT-Planar-300.woff2`
- `fonts/GT-Planar-500.woff2`
- `fonts/GT-Planar-700.woff2`

Use these local font files in `@font-face` declarations instead of fetching from Google Fonts.

## Screenshots Inventory (screens/)

> Study all screenshots carefully before implementing any UI. Match every visual detail exactly.

### Scroll Journey (screens/scroll/)

*Cinematic scroll states — page visual at each scroll depth*

![scroll-000.png](screens/scroll/scroll-000.png)

![scroll-017.png](screens/scroll/scroll-017.png)

![scroll-033.png](screens/scroll/scroll-033.png)

![scroll-050.png](screens/scroll/scroll-050.png)

![scroll-067.png](screens/scroll/scroll-067.png)

![scroll-083.png](screens/scroll/scroll-083.png)

![scroll-100.png](screens/scroll/scroll-100.png)

### Full Page Screenshots (screens/pages/)

*Full-page screenshots of each crawled URL*

![article-shelby-early-access.png](screens/pages/article-shelby-early-access.png)

![article-storage-layer-for-ai.png](screens/pages/article-storage-layer-for-ai.png)

![calculator.png](screens/pages/calculator.png)

![home.png](screens/pages/home.png)

![privacy-policy.png](screens/pages/privacy-policy.png)

![terms-of-service.png](screens/pages/terms-of-service.png)

### Section Clips (screens/sections/)

*Clipped individual sections and components*

![article-shelby-early-access-section-1.png](screens/sections/article-shelby-early-access-section-1.png)

![article-storage-layer-for-ai-section-1.png](screens/sections/article-storage-layer-for-ai-section-1.png)

![calculator-section-1.png](screens/sections/calculator-section-1.png)

![calculator-section-3.png](screens/sections/calculator-section-3.png)

![home-section-1.png](screens/sections/home-section-1.png)

![privacy-policy-section-1.png](screens/sections/privacy-policy-section-1.png)

![privacy-policy-section-3.png](screens/sections/privacy-policy-section-3.png)

![terms-of-service-section-1.png](screens/sections/terms-of-service-section-1.png)

![terms-of-service-section-3.png](screens/sections/terms-of-service-section-3.png)

### Interaction States (screens/states/)

*Hover, focus, and active state captures*

![button-1-default.png](screens/states/button-1-default.png)

![button-1-focus.png](screens/states/button-1-focus.png)

![button-1-hover.png](screens/states/button-1-hover.png)

![button-2-default.png](screens/states/button-2-default.png)

![button-2-focus.png](screens/states/button-2-focus.png)

![button-2-hover.png](screens/states/button-2-hover.png)

![link-1-default.png](screens/states/link-1-default.png)

![link-1-focus.png](screens/states/link-1-focus.png)

![link-1-hover.png](screens/states/link-1-hover.png)

![link-2-default.png](screens/states/link-2-default.png)

![link-2-focus.png](screens/states/link-2-focus.png)

![link-2-hover.png](screens/states/link-2-hover.png)

![link-3-default.png](screens/states/link-3-default.png)

![link-3-focus.png](screens/states/link-3-focus.png)

![link-3-hover.png](screens/states/link-3-hover.png)

### Screenshot Index (screens/INDEX.md)

# Screenshot Index

## Scroll Journey

> Shows the cinematic state at each point of the page

| Scroll | Y Position | File |
|--------|-----------|------|
| 0% | 0px | `screens/scroll/scroll-000.png` |
| 17% | 2522px | `screens/scroll/scroll-017.png` |
| 33% | 4895px | `screens/scroll/scroll-033.png` |
| 50% | 7417px | `screens/scroll/scroll-050.png` |
| 67% | 9938px | `screens/scroll/scroll-067.png` |
| 83% | 12311px | `screens/scroll/scroll-083.png` |
| 100% | 14833px | `screens/scroll/scroll-100.png` |

## Pages

| Page | URL | File |
|------|-----|------|
| Shelby | Global Object Storage for AI | `https://shelby.ashfall.studio/#home__intro` | `screens/pages/home.png` |
| Cost Calculator | Shelby | `https://shelby.ashfall.studio/calculator` | `screens/pages/calculator.png` |
| article-storage-layer-for-ai | `https://shelby.ashfall.studio/article/storage-layer-for-ai` | `screens/pages/article-storage-layer-for-ai.png` |
| Shelby Early Access Is Live. AI Demands a Different Data Layer. We Built It. | `https://shelby.ashfall.studio/article/shelby-early-access` | `screens/pages/article-shelby-early-access.png` |
| Shelby Terms and Conditions | User Agreement | `https://shelby.ashfall.studio/terms-of-service` | `screens/pages/terms-of-service.png` |
| privacy-policy | `https://shelby.ashfall.studio/privacy-policy` | `screens/pages/privacy-policy.png` |

## Sections

| Page | Section | File |
|------|---------|------|
| home | #1 (section) | `screens/sections/home-section-1.png` |
| calculator | #1 (section) | `screens/sections/calculator-section-1.png` |
| calculator | #3 (main > div) | `screens/sections/calculator-section-3.png` |
| article-storage-layer-for-ai | #1 (section) | `screens/sections/article-storage-layer-for-ai-section-1.png` |
| article-shelby-early-access | #1 (section) | `screens/sections/article-shelby-early-access-section-1.png` |
| terms-of-service | #1 (section) | `screens/sections/terms-of-service-section-1.png` |
| terms-of-service | #3 ([class*="hero"]) | `screens/sections/terms-of-service-section-3.png` |
| privacy-policy | #1 (section) | `screens/sections/privacy-policy-section-1.png` |
| privacy-policy | #3 ([class*="hero"]) | `screens/sections/privacy-policy-section-3.png` |

## Homepage Screenshots (screenshots/)

![homepage.png](screenshots/homepage.png)

