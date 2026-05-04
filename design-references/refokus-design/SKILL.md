---
name: refokus-design
description: Design system skill for refokus. Activate when building UI components, pages, or any visual elements. Provides exact color tokens, typography scale, spacing grid, component patterns, and craft rules. Read references/DESIGN.md before writing any CSS or JSX. Includes ultra-mode visual journey: read references/ANIMATIONS.md, references/LAYOUT.md, references/COMPONENTS.md, and references/INTERACTIONS.md for full motion and layout details.
---

# refokus Design System

You are building UI for **refokus**. Light-themed, cool palette, sans-serif typography (Satoshi Variable), compact density on a 4px grid.

## Visual Reference

**IMPORTANT**: Study ALL screenshots below before writing any UI. Match colors, typography, spacing, layout, and motion exactly as shown.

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

### Animation Stack Detected

- **GSAP** v3.12.5 — animation
- **ScrollTrigger** — scroll
- **Web Animations API (2 active)** — animation

## Design Philosophy

- **Layered depth** — use shadow tokens to create a sense of physical layering. Each elevation level has a specific shadow.
- **Gradient accents** — gradients are used thoughtfully for emphasis, not decoration.
- **Type pairing** — Satoshi Variable for body/UI text, webflow-icons for headings/display. Never introduce a third typeface.
- **compact density** — 4px base grid. Every dimension is a multiple of 4.
- **cool palette** — the color temperature runs cool, matching the sans-serif typography.
- **Restrained accent** — `#7542ff` is the only pop of color. Used exclusively for CTAs, links, focus rings, and active states.
- **Subtle motion** — transitions smooth state changes. Keep durations under 300ms, use ease-out curves.

## Color System

### Core Palette

| Role | Token | Hex | Use |
|------|-------|-----|-----|
| Background | `--background` | `#ffffff` | Page/app background |
| Surface | `--surface` | `#727a83` | Cards, panels, modals |
| Text Primary | `--text-primary` | `#000000` | Headings, body text |
| Text Muted | `--text-muted` | `#999999` | Captions, placeholders |
| Accent | `--accent` | `#7542ff` | CTAs, links, focus rings |
| Border | `--border` | `#333333` | Dividers, card borders |

### Extended Palette

- `#dddddd`
- `#3898ec`
- `#222222`
- `#15181b` — Deep background layer or shadow color
- `#eeeeee` — Light surface or highlight color
- `#758696`
- `#5d6c7b`
- `#c8c8c8`

### CSS Variable Tokens

```css
--primary: #7542ff;
--primary: #7542FF;
--primary: #7542ff;
--primary: #7542FF;
--primary: #7542ff;
--primary: #7542FF;
--primary: #7542ff;
--primary: #7542FF;
--primary: #7542ff;
--primary: #7542FF;
```

## Typography

### Font Stack

- **Satoshi Variable** — Heading 1, Heading 2, Heading 3
- **webflow-icons** — Body, Caption

### Font Sources

```css
@font-face {
  font-family: "Satoshi Variable";
  src: url("fonts/SatoshiVariable-300.ttf") format("truetype");
  font-weight: 300;
}
@font-face {
  font-family: "webflow-icons";
  src: url("data:application/x-font-ttf;charset=utf-8;base64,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") format("truetype");
  font-weight: 400;
}
```

### Type Scale

| Role | Family | Size | Weight |
|------|--------|------|--------|
| Heading 1 | Satoshi Variable | 11.25rem | 700 |
| Heading 2 | Satoshi Variable | 8rem | 700 |
| Heading 3 | Satoshi Variable | 6.875rem | 700 |
| Body | webflow-icons | 14px | 400 |
| Caption | webflow-icons | 18px | 400 |

### Typography Rules

- Body/UI: **Satoshi Variable**, Headings: **webflow-icons** — these are the only display fonts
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

Scale: `unset, 0%, .25rem, .5rem, .5em, .583125rem, .75rem, 1rem, 1em, 1.5rem, 2px, 2.5rem, 3px, 4px, 8px, 10px, 16px, 20px, 20rem, 29px, 31.25rem, 40px, 60%, 100%, 100px`
Default: `3px`

### Container

Max-width: `1600px`, centered with auto margins.

### Breakpoints

| Name | Value |
|------|-------|
| xs | 479px |
| xs | 480px |
| md | 767px |
| md | 768px |
| lg | 991px |
| lg | 992px |
| xl | 1200px |
| 2xl | 1600px |
| 2xl | 1920px |

Mobile-first: design for small screens, layer on responsive overrides.

## Component Patterns

### Card

```css
.card {
  background: #727a83;
  border: 1px solid #333333;
  border-radius: 3px;
  padding: 16px;
  box-shadow: unset;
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
  background: #7542ff;
  color: #000000;
  border-radius: 3px;
  padding: 8px 16px;
  font-weight: 500;
  transition: opacity 150ms ease;
}
.btn-primary:hover { opacity: 0.9; }

/* Ghost */
.btn-ghost {
  background: transparent;
  border: 1px solid #333333;
  color: #000000;
  border-radius: 3px;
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
  background: #ffffff;
  border: 1px solid #333333;
  border-radius: 3px;
  padding: 8px 12px;
  color: #000000;
  font-size: 14px;
}
.input:focus { border-color: #7542ff; outline: none; }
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
  background: #727a83;
  color: #999999;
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
  background: #727a83;
  border: 1px solid #333333;
  border-radius: 100px;
  padding: 24px;
  max-width: 480px;
  width: 90vw;
  box-shadow: 0 20px 20px 7px #00000040;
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
  color: #999999;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  border-bottom: 1px solid #333333;
}
.table td {
  padding: 12px;
  border-bottom: 1px solid #333333;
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
  border-bottom: 1px solid #333333;
}
.nav-link {
  color: #999999;
  padding: 8px 12px;
  border-radius: 3px;
  transition: color 150ms;
}
.nav-link:hover { color: #000000; }
.nav-link.active { color: #7542ff; }
```

```html
<nav class="nav">
  <a href="/" class="nav-link active">Home</a>
  <a href="/about" class="nav-link">About</a>
  <a href="/pricing" class="nav-link">Pricing</a>
  <button class="btn-primary" style="margin-left: auto">Get Started</button>
</nav>
```

### Extracted Components

These components were found in the codebase:

**Input** (`html`)

**List** (`html`)

## Page Structure

The following page sections were detected:

- **Navigation** — Top navigation bar (13 items)
- **Hero** — Hero/banner section with headline and CTAs
- **Faq** — FAQ/accordion section
- **Footer** — Page footer with links and info (3 items)
- **Cta** — Call-to-action section
- **Stats** — Statistics/metrics display
- **Testimonials** — Testimonials/reviews section

When building pages, follow this section order and structure.

## Animation & Motion

This project uses **subtle motion**. Transitions smooth state changes without calling attention.

### CSS Animations

- `spin`

### Motion Tokens

- **Duration scale:** `.5s`, `.8ms`, `100ms`, `150ms`, `200ms`, `300ms`, `350ms`, `400ms`, `500ms`, `600ms`, `750ms`, `800ms`, `1000ms`, `1200ms`
- **Easing functions:** `ease-in`, `cubic-bezier(.215,.61,.355,1)`, `cubic-bezier(.86,0,.07,1)`, `cubic-bezier(.19,1,.22,1)`, `cubic-bezier(.23,1,.32,1)`, `cubic-bezier(.645,.045,.355,1)`, `cubic-bezier(.23,1,.32,1),cubic-bezier(.23,1,.32,1)`, `cubic-bezier(.165,.84,.44,1)`, `ease`, `cubic-bezier(0.64,0,0.78,0)`, `cubic-bezier(0.33,1,0.68,1)`, `cubic-bezier(0.32,0,0.67,0)`, `cubic-bezier(.16,1,.3,1)`

### Motion Guidelines

- **Duration:** Use values from the duration scale above. Short (.5s) for micro-interactions, long (1200ms) for page transitions
- **Easing:** Use `ease-in` as the default easing curve
- **Direction:** Elements enter from bottom/right, exit to top/left
- **Reduced motion:** Always respect `prefers-reduced-motion` — disable animations when set

## Depth & Elevation

### Shadow Tokens

- Subtle: `0 0 0 2px #fff`
- Raised (cards, buttons): `unset`
- Raised (cards, buttons): `0 0 0 1px #0000001a,0 1px 3px #0000001a`
- Raised (cards, buttons): `0 0 3px #3336`
- Raised (cards, buttons): `0 0 3px 1px #3898ec`
- Raised (cards, buttons): `0 2px 5px #0000`

### Z-Index Scale

`0, 1, 2, 3, 4, 5, 6, 10, 20, 50, 60, 99, 100, 101, 500, 900, 997, 999, 1000, 2000, 9997, 9998, 9999, 9999991, 9999999, 999999999, 2147483647, 1e+21`

Use these exact values — never invent z-index values.

## Anti-Patterns (Never Do)

- **No blur effects** — no backdrop-blur, no filter: blur()
- **No zebra striping** — tables and lists use borders for separation
- **No invented colors** — every hex value must come from the palette above
- **No arbitrary spacing** — every dimension is a multiple of 4px
- **No extra fonts** — only Satoshi Variable and webflow-icons are allowed
- **No arbitrary border-radius** — use the scale: .25rem, .5rem, .5em, .583125rem, .75rem, 1rem, 1em, 1.5rem, 2px, 2.5rem
- **No opacity for disabled states** — use muted colors instead

## Workflow

1. **Read** `references/DESIGN.md` before writing any UI code
2. **Pick colors** from the Color System section — never invent new ones
3. **Set typography** — Satoshi Variable, webflow-icons only, using the type scale
4. **Build layout** on the 4px grid — check every margin, padding, gap
5. **Match components** to patterns above before creating new ones
6. **Apply elevation** — use shadow tokens
7. **Validate** — every value traces back to a design token. No magic numbers.

## Brand Spec

- **Favicon:** `https://cdn.prod.website-files.com/64fecceda7b376ccd0b96a90/64fecceda7b376ccd0b96b2d_favicon.png`
- **Site URL:** `https://www.refokus.com`
- **Brand color:** `#7542ff`
- **Brand typeface:** Satoshi Variable

## Quick Reference

```
Background:     #ffffff
Surface:        #727a83
Text:           #000000 / #999999
Accent:         #7542ff
Border:         #333333
Font:           Satoshi Variable
Spacing:        4px grid
Radius:         3px
Components:     9 detected
```

## When to Trigger

Activate this skill when:
- Creating new components, pages, or visual elements for refokus
- Writing CSS, Tailwind classes, styled-components, or inline styles
- Building page layouts, templates, or responsive designs
- Reviewing UI code for design consistency
- The user mentions "refokus" design, style, UI, or theme
- Generating mockups, wireframes, or visual prototypes

---

# Full Reference Files

> Every output file is embedded below. Claude has full design system context from /skills alone.

## Design System Tokens (DESIGN.md)

# refokus DESIGN.md

> Auto-generated design system — reverse-engineered via static analysis by skillui.
> Frameworks: None detected
> Colors: 20 · Fonts: 2 · Components: 9
> Icon library: not detected · State: not detected
> Primary theme: light · Dark mode toggle: no · Motion: subtle

---

## 1. Visual Theme & Atmosphere

This is a **light-themed** interface with a cool, approachable feel. The light background emphasizes content clarity. Typography pairs **webflow-icons** for display/headings with **Satoshi Variable** for body text, creating clear visual hierarchy through type contrast. Spacing follows a **4px base grid** (compact density), with scale: 2, 4, 6, 8, 10, 12, 14, 16px. The palette is predominantly monochromatic with **#7542ff** as the single accent color — used sparingly for interactive elements and emphasis. Motion is subtle — smooth transitions (150-300ms) ease state changes without drawing attention.

---

## 2. Color Palette & Roles

| Token | Hex | Role | Use |
|---|---|---|---|
| background | `#ffffff` | background | Page background, darkest surface |
| on-surface-weak | `#727a83` | surface | Card and panel backgrounds |
| on-surface-subtle | `#42474c` | surface | Card and panel backgrounds |
| text-primary | `#000000` | text-primary | Headings and body text |
| text-muted | `#999999` | text-muted | Captions, placeholders, secondary info |
| border | `#333333` | border | Dividers, card borders, outlines |
| primary | `#7542ff` | accent | CTAs, links, focus rings, active states |
| info | `#3898ec` | info | Informational highlights |
| unknown | `#dddddd` | unknown | Palette color |
| unknown | `#222222` | unknown | Palette color |
| unknown | `#15181b` | unknown | Palette color |
| unknown | `#eeeeee` | unknown | Palette color |
| unknown | `#758696` | unknown | Palette color |
| unknown | `#5d6c7b` | unknown | Palette color |
| unknown | `#c8c8c8` | unknown | Palette color |
| unknown | `#46289a` | unknown | Palette color |
| unknown | `#7ed8ff` | unknown | Palette color |
| unknown | `#29292e` | unknown | Palette color |
| unknown | `#0082f3` | unknown | Palette color |
| unknown | `#8d8d8d` | unknown | Palette color |

### CSS Variable Tokens

```css
--primary: #7542ff;
--primary: #7542FF;
--primary: #7542ff;
--primary: #7542FF;
--primary: #7542ff;
--primary: #7542FF;
--primary: #7542ff;
--primary: #7542FF;
--primary: #7542ff;
--primary: #7542FF;
```


---

## 3. Typography Rules

**Font Stack:**
- **Satoshi Variable** — Heading 1, Heading 2, Heading 3
- **webflow-icons** — Body, Caption

**Font Sources:**

```css
@font-face {
  font-family: "Satoshi Variable";
  src: url("fonts/SatoshiVariable-300.ttf") format("truetype");
  font-weight: 300;
}
@font-face {
  font-family: "webflow-icons";
  src: url("data:application/x-font-ttf;charset=utf-8;base64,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") format("truetype");
  font-weight: 400;
}
```

| Role | Font | Size | Weight |
|---|---|---|---|
| Heading 1 | Satoshi Variable | 11.25rem | 700 |
| Heading 2 | Satoshi Variable | 8rem | 700 |
| Heading 3 | Satoshi Variable | 6.875rem | 700 |
| Body | webflow-icons | 14px | 400 |
| Caption | webflow-icons | 18px | 400 |

**Typographic Rules:**
- Limit to 2 font families max per screen
- Use **Satoshi Variable** for body/UI text, **webflow-icons** for display/headings
- Maintain consistent hierarchy: no more than 3-4 font sizes per screen
- Headings use bold (600-700), body uses regular (400)
- Line height: 1.5 for body text, 1.2 for headings
- Use color and opacity for secondary hierarchy, not additional font sizes


---

## 4. Component Stylings

### Layout (1)

**Footer** — `html`

### Navigation (1)

**Navigation** — `html`

### Data Display (2)

**Badge** — `html`

**List** — `html`

### Data Input (2)

**Button** — `html`
- Animation: 

**Input** — `html`
- State: :focus, :placeholder

### Media (3)

**Image** — `html`

**Icon** — `html`

**Map/Canvas** — `html`



---

## 5. Layout Principles

- **Base spacing unit:** 4px
- **Spacing scale:** 2, 4, 6, 8, 10, 12, 14, 16, 18, 20, 22, 24
- **Border radius:** unset, 0%, .25rem, .5rem, .5em, .583125rem, .75rem, 1rem, 1em, 1.5rem, 2px, 2.5rem, 3px, 4px, 8px, 10px, 16px, 20px, 20rem, 29px, 31.25rem, 40px, 60%, 100%, 100px
- **Max content width:** 1600px

**Spacing as Meaning:**
| Spacing | Use |
|---|---|
| 4-8px | Tight: related items within a group |
| 12-16px | Medium: between groups |
| 24-32px | Wide: between sections |
| 48px+ | Vast: major section breaks |


---

## 6. Depth & Elevation

### Flat — subtle depth hints

- `0 0 0 2px #fff`

### Raised — cards, buttons, interactive elements

- `unset`
- `0 0 0 1px #0000001a,0 1px 3px #0000001a`
- `0 0 3px #3336`

### Floating — dropdowns, popovers, modals

- `0 20px 20px 7px #00000040`

### Z-Index Scale

`0, 1, 2, 3, 4, 5, 6, 10, 20, 50, 60, 99, 100, 101, 500, 900, 997, 999, 1000, 2000, 9997, 9998, 9999, 9999991, 9999999, 999999999, 2147483647, 1e+21`



---

## 7. Animation & Motion

This project uses **subtle motion**. Transitions smooth state changes without demanding attention.

### CSS Animations

- `@keyframes spin`

### Animated Components

- **Button**: 

### Motion Guidelines

- Duration: 150-300ms for micro-interactions, 300-500ms for page transitions
- Easing: `ease-out` for enters, `ease-in` for exits
- Always respect `prefers-reduced-motion`


---

## 8. Do's and Don'ts

### Do's

- Use `#7542ff` for interactive elements (buttons, links, focus rings)
- Use `#ffffff` as the primary page background
- Pair **Satoshi Variable** (body) with **webflow-icons** (display) — these are the only allowed fonts
- Follow the **4px** spacing grid for all margins, padding, and gaps
- Use the defined shadow tokens for elevation — see Section 6
- Use border-radius from the scale: unset, 0%, .25rem, .5rem, .5em
- Reuse existing components from Section 4 before creating new ones

### Don'ts

- Don't introduce colors outside this palette — extend the design tokens first
- Don't introduce additional font families beyond Satoshi Variable and webflow-icons
- Don't use arbitrary spacing values — stick to multiples of 4px
- Don't create custom box-shadow values outside the system tokens
- Don't use arbitrary border-radius values — pick from the defined scale
- Don't duplicate component patterns — check Section 4 first
- Don't use backdrop-blur or blur effects

### Anti-Patterns (detected from codebase)

- No blur or backdrop-blur effects
- No zebra striping on tables/lists


---

## 9. Responsive Behavior

| Name | Value | Source |
|---|---|---|
| xs | 479px | css |
| xs | 480px | css |
| md | 767px | css |
| md | 768px | css |
| lg | 991px | css |
| lg | 992px | css |
| xl | 1200px | css |
| 2xl | 1600px | css |
| 2xl | 1920px | css |

**Approach:** Use `@media (min-width: ...)` queries matching the breakpoints above.


---

## 10. Agent Prompt Guide

Use these as starting points when building new UI:

### Build a Card

```
Background: #727a83
Border: 1px solid #333333
Radius: 3px
Padding: 16px
Font: Satoshi Variable
Use shadow tokens from Section 6.
```

### Build a Button

```
Primary: bg #7542ff, text white
Ghost: bg transparent, border #333333
Padding: 8px 16px
Radius: 3px
Hover: opacity 0.9 or lighter shade
Focus: ring with #7542ff
```

### Build a Page Layout

```
Background: #ffffff
Max-width: 1600px, centered
Grid: 4px base
Responsive: mobile-first, breakpoints from Section 9
```

### Build a Stats Card

```
Surface: #727a83
Label: #999999 (muted, 12px, uppercase)
Value: #000000 (primary, 24-32px, bold)
Status: use success/warning/danger from Section 2
```

### Build a Form

```
Input bg: #ffffff
Input border: 1px solid #333333
Focus: border-color #7542ff
Label: #999999 12px
Spacing: 16px between fields
Radius: 3px
```

### General Component

```
1. Read DESIGN.md Sections 2-6 for tokens
2. Colors: only from palette
3. Font: Satoshi Variable, type scale from Section 3
4. Spacing: 4px grid
5. Components: match patterns from Section 4
6. Elevation: shadow tokens
```

## Visual Guide — Screenshots (VISUAL_GUIDE.md)

# refokus — Visual Guide

> Master visual reference. Study every screenshot carefully before implementing any UI.
> Match colors, layout, typography, spacing, and motion states exactly.

**Motion Stack:** **GSAP**, **ScrollTrigger**, **Web Animations API (2 active)**

**WebGL/3D:** Detected (1 canvas elements) — replicate with Three.js or CSS 3D transforms

## Scroll Journey

The page has cinematic scroll animations. Each screenshot below shows the exact visual state at that scroll depth.
**Replicate these transitions precisely** — the design changes dramatically as you scroll.

### Hero — Above the fold

*Scroll position: 0px of 8791px total*

![Hero — Above the fold](../screens/scroll/scroll-000.png)

### 17% scroll depth

*Scroll position: 1341px of 8791px total*

![17% scroll depth](../screens/scroll/scroll-017.png)

### 33% scroll depth

*Scroll position: 2604px of 8791px total*

![33% scroll depth](../screens/scroll/scroll-033.png)

### 50% scroll depth

*Scroll position: 3946px of 8791px total*

![50% scroll depth](../screens/scroll/scroll-050.png)

### 67% scroll depth

*Scroll position: 5287px of 8791px total*

![67% scroll depth](../screens/scroll/scroll-067.png)

### 83% scroll depth

*Scroll position: 6550px of 8791px total*

![83% scroll depth](../screens/scroll/scroll-083.png)

### Footer — End of page

*Scroll position: 7891px of 8791px total*

![Footer — End of page](../screens/scroll/scroll-100.png)

## Full Page Screenshots

### Refokus

*URL: `https://www.refokus.com`*

![Refokus](../screens/pages/home.png)

### Contact

*URL: `https://www.refokus.com/contact`*

![Contact](../screens/pages/contact.png)

### Portfolio & Case Studies

*URL: `https://www.refokus.com/work`*

![Portfolio & Case Studies](../screens/pages/work.png)

### About Refokus

*URL: `https://www.refokus.com/about`*

![About Refokus](../screens/pages/about.png)

### Branding

*URL: `https://www.refokus.com/branding`*

![Branding](../screens/pages/branding.png)

### Web Design

*URL: `https://www.refokus.com/web-design`*

![Web Design](../screens/pages/web-design.png)

### Webflow Development

*URL: `https://www.refokus.com/webflow-development`*

![Webflow Development](../screens/pages/webflow-development.png)

### Creative Development

*URL: `https://www.refokus.com/creative-development`*

![Creative Development](../screens/pages/creative-development.png)

### Startup Websites

*URL: `https://www.refokus.com/startup-websites`*

![Startup Websites](../screens/pages/startup-websites.png)

### Enterprise Websites

*URL: `https://www.refokus.com/enterprise-websites`*

![Enterprise Websites](../screens/pages/enterprise-websites.png)

## Section Screenshots

Clipped sections showing individual components in context.

### Section 1 — `section`

*1440×1200px*

![Section 1](../screens/sections/home-section-1.png)

### Section 10 — `[class*="hero"]`

*1368×997px*

![Section 10](../screens/sections/home-section-10.png)

### Section 1 — `section`

*1440×1200px*

![Section 1](../screens/sections/contact-section-1.png)

### Section 1 — `section`

*1440×1200px*

![Section 1](../screens/sections/work-section-1.png)

### Section 4 — `article`

*1440×1200px*

![Section 4](../screens/sections/work-section-4.png)

### Section 6 — `[class*="cta"]`

*1368×467px*

![Section 6](../screens/sections/work-section-6.png)

### Section 1 — `section`

*1440×1200px*

![Section 1](../screens/sections/about-section-1.png)

### Section 8 — `[class*="hero"]`

*1368×765px*

![Section 8](../screens/sections/about-section-8.png)

### Section 9 — `[class*="hero"]`

*1368×256px*

![Section 9](../screens/sections/about-section-9.png)

### Section 1 — `section`

*1440×1200px*

![Section 1](../screens/sections/branding-section-1.png)

### Section 9 — `[class*="hero"]`

*1368×765px*

![Section 9](../screens/sections/branding-section-9.png)

### Section 10 — `[class*="hero"]`

*1368×285px*

![Section 10](../screens/sections/branding-section-10.png)

### Section 1 — `section`

*1440×1200px*

![Section 1](../screens/sections/web-design-section-1.png)

### Section 1 — `section`

*1440×1200px*

![Section 1](../screens/sections/webflow-development-section-1.png)

### Section 9 — `[class*="hero"]`

*1368×765px*

![Section 9](../screens/sections/webflow-development-section-9.png)

### Section 10 — `[class*="hero"]`

*1368×494px*

![Section 10](../screens/sections/webflow-development-section-10.png)

### Section 1 — `section`

*1440×1200px*

![Section 1](../screens/sections/creative-development-section-1.png)

### Section 10 — `[class*="hero"]`

*1368×765px*

![Section 10](../screens/sections/creative-development-section-10.png)

### Section 1 — `section`

*1440×524px*

![Section 1](../screens/sections/startup-websites-section-1.png)

### Section 2 — `section`

*1440×320px*

![Section 2](../screens/sections/startup-websites-section-2.png)

### Section 3 — `section`

*1440×1162px*

![Section 3](../screens/sections/startup-websites-section-3.png)

### Section 1 — `section`

*1440×590px*

![Section 1](../screens/sections/enterprise-websites-section-1.png)

### Section 2 — `section`

*1440×320px*

![Section 2](../screens/sections/enterprise-websites-section-2.png)

### Section 10 — `[class*="cta"]`

*1368×467px*

![Section 10](../screens/sections/enterprise-websites-section-10.png)

## Animations & Motion (ANIMATIONS.md)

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

## Layout & Grid (LAYOUT.md)

# Layout Reference

> Auto-extracted from live DOM. Use this to understand how the site is structured spatially.

## Spacing System

**Base grid:** 4px

**Scale:** `2, 4, 6, 8, 10, 12, 14, 16, 18, 20, 22, 24, 26, 28, 30` px

| Spacing | Semantic Use |
|---------|-------------|
| 4px | Tight — within a component |
| 8px | Medium — between sibling items |
| 16px | Wide — between sections |
| 32px | Vast — major section breaks |

## Flex Layouts

| Element | Direction | Justify | Align | Gap | Children |
|---------|-----------|---------|-------|-----|----------|
| `div.c-enable-sound-wrapper` | row | center | center | 0px | 1 |
| `div.c-footer-flex` | column | space-between | — | 0px | 2 |
| `div.c-stats-cols` | row | end | — | 133px | 2 |
| `div.c-grid-12-col.cc-footer-cta` | row | space-between | start | 0px 3px | 2 |
| `div#w-node-_037f52af-7905-ba5d-773a-f1a113e86c96-509197e5.c-` | column | space-between | — | 0px | 1 |
| `div#w-node-_037f52af-7905-ba5d-773a-f1a113e86c9a-509197e5.c-` | column | space-between | — | 0px | 1 |
| `div#w-node-_037f52af-7905-ba5d-773a-f1a113e86ca3-509197e5.c-` | column | space-between | — | 0px | 1 |
| `div#w-node-_037f52af-7905-ba5d-773a-f1a113e86ca7-509197e5.c-` | column | space-between | — | 0px | 1 |
| `div#w-node-_037f52af-7905-ba5d-773a-f1a113e86cb0-509197e5.c-` | column | space-between | — | 0px | 1 |
| `div#w-node-_037f52af-7905-ba5d-773a-f1a113e86cb4-509197e5.c-` | column | space-between | — | 0px | 1 |

## Grid Layouts

| Element | Template Columns | Gap | Children |
|---------|-----------------|-----|----------|
| `div.c-stats-grid--gd1--ct12` | `114px 114px 114px 114px 114px 114px 114px 114px 11` | — | 2 |
| `div.c-row` | `114px 114px 114px 114px 114px 114px 114px 114px 11` | 0px | 4 |
| `div.c-row` | `114px 114px 114px 114px 114px 114px 114px 114px 11` | 0px | 4 |
| `div.c-row` | `114px 114px 114px 114px 114px 114px 114px 114px 11` | 0px | 4 |
| `div.c-row` | `114px 114px 114px 114px 114px 114px 114px 114px 11` | 0px | 5 |

## Structural Containers

### `<nav>` 

```
display:          block
gap:              0px
children:         4
```

### `<section>` (`section.c-hero`)

```
display:          block
gap:              0px
children:         1
```

### `<section>` (`section.c-section.cc-home-services`)

```
display:          block
gap:              0px
padding:          128px 0px 0px
children:         1
```

### `<section>` (`section.c-section`)

```
display:          block
gap:              0px
padding:          96px 0px
children:         1
```

### `<section>` (`section.c-section.cc-dark`)

```
display:          block
gap:              0px
padding:          96px 0px
children:         1
```

### `<section>` (`section.c-section.cc-pt0`)

```
display:          block
gap:              0px
children:         1
```

### `<section>` (`section.c-section`)

```
display:          block
gap:              0px
padding:          96px 0px
children:         1
```

### `<section>` (`section.c-section.cc-bp-0`)

```
display:          block
gap:              0px
padding:          96px 0px 0px
children:         2
```

### `<section>` (`section.c-section.cc-footer`)

```
display:          block
gap:              0px
padding:          96px 0px
children:         2
```

### `<header>` (`header#top.c-section.cc-hero`)

```
display:          block
gap:              0px
padding:          96px 0px 0px
children:         2
```

### `<section>` (`section.c-section.cc-logos`)

```
display:          block
gap:              0px
padding:          128px 0px
children:         1
```

### `<article>` (`article.c-projects-list.w-dyn-items`)

```
display:          block
gap:              0px
children:         5
```

## Layout Rules

- **Container max-width:** `1440px` — always center with `margin: auto`
- Primary layout system: **Flexbox**
- Secondary layout system: **CSS Grid** (used for card grids and multi-column layouts)
- Every spacing value must be a multiple of **4px**
- Never use arbitrary margin/padding values outside the spacing scale

## Component Patterns (COMPONENTS.md)

# Component Reference

> Repeated DOM patterns detected by structural analysis. Each component appeared 3+ times.

## Detected Components

| Component | Category | Instances | Key Classes |
|-----------|----------|-----------|-------------|
| **Word** | unknown | 136× | `.word` |
| **Char** | unknown | 129× | `.char` |
| **Word** | unknown | 58× | `.word` |
| **Line** | unknown | 31× | `.line` |
| **C Heading 7** | unknown | 12× | `.c-heading-7`, `.cc-regular` |
| **C Nav Link** | unknown | 8× | `.c-nav_link`, `.cc-solutions`, `.w-inline-block` |
| **C Nav Link Preview Img** | unknown | 8× | `.c-nav_link-preview-img` |
| **C Nav Link Text** | unknown | 8× | `.c-nav_link-text` |
| **Word** | unknown | 8× | `.word` |
| **C Nav Item Heading Wrap** | card | 6× | `.c-nav-item_heading-wrap` |
| **C Nav Heading Wrap** | unknown | 6× | `.c-nav-heading_wrap` |
| **C Nav Heading Wrap** | unknown | 6× | `.c-nav-heading_wrap`, `.cc-repeat` |
| **Line** | unknown | 4× | `.line` |
| **C Row** | unknown | 4× | `.c-row` |
| **C Row Text** | unknown | 4× | `.c-row_text` |
| **C Flex V16** | unknown | 4× | `.c-flex-v16`, `.cc-invert-services` |
| **C Heading 5** | unknown | 4× | `.c-heading-5` |
| **C Nav Link** | unknown | 3× | `.c-nav_link`, `.home`, `.w-inline-block` |
| **C Nav Link Preview** | unknown | 3× | `.c-nav_link-preview`, `.cc-04` |
| **Word** | unknown | 3× | `.word` |

## Cards

### C Nav Item Heading Wrap

**Instances found:** 6

**CSS classes:** `.c-nav-item_heading-wrap`

**HTML structure:**

```html
<div class="c-nav-item_heading-wrap"><div class="c-nav-heading_wrap"><div class="c-heading-7 cc-regular" style="filter: blur(0px); opacity: 1;">Home</div></div><div class="c-nav-heading_wrap cc-repeat"><div class="c-heading-7 cc-regular" style="filter: blur(0px); opacity: 1;">Home</div></div></div>
```

**Base styles (from design tokens):**

```css
.c-nav-item_heading-wrap {
  background: #727a83;
  border: 1px solid #333333;
  border-radius: 3px;
  padding: 8px;
}```

## Other Components

### Word

**Instances found:** 136

**CSS classes:** `.word`

**HTML structure:**

```html
<span class="word" style="display: inline-block;"><span class="char" style="display: inline-block; translate: none; rotate: none; scale: none; filter: blur(0px); transform: translate(0px, 0px); opacity: 1;">m</span><span class="char" style="display: inline-block; translate: none; rotate: none; scale: none; filter: blur(0px); transform: translate(0px, 0px); opacity: 1;">a</span><span class="char" style="display: inline-block; translate: none; rotate: none; scale: none; filter: blur(0px); transform: translate(0px, 0px); opacity: 1;">k</span><span class="char" style="display: inline-block; transl
```

**Base styles (from design tokens):**

```css
.word {
  background: #727a83;
  padding: 4px;
}```

### Char

**Instances found:** 129

**CSS classes:** `.char`

**HTML structure:**

```html
<span class="char" style="display: inline-block; translate: none; rotate: none; scale: none; margin-right: -0.06em; filter: blur(0px); transform: translate(0px, 0px); opacity: 1;">W</span>
```

**Base styles (from design tokens):**

```css
.char {
  background: #727a83;
  padding: 4px;
}```

### Word

**Instances found:** 58

**CSS classes:** `.word`

**HTML structure:**

```html
<span class="word" style="display: inline-block; opacity: 0.1; will-change: opacity;">Looking</span>
```

**Base styles (from design tokens):**

```css
.word {
  background: #727a83;
  padding: 4px;
}```

### Line

**Instances found:** 31

**CSS classes:** `.line`

**HTML structure:**

```html
<span class="line" style="display: block; text-align: start; width: 100%;"><span class="word" style="display: inline-block;"><span class="char" style="display: inline-block; translate: none; rotate: none; scale: none; margin-right: -0.06em; filter: blur(0px); transform: translate(0px, 0px); opacity: 1;">W</span><span class="char" style="display: inline-block; translate: none; rotate: none; scale: none; filter: blur(0px); transform: translate(0px, 0px); opacity: 1;">e</span></span> <span class="word" style="display: inline-block;"><span class="char" style="display: inline-block; translate: none
```

**Base styles (from design tokens):**

```css
.line {
  background: #727a83;
  padding: 4px;
}```

### C Heading 7

**Instances found:** 12

**CSS classes:** `.c-heading-7` `.cc-regular`

**HTML structure:**

```html
<div class="c-heading-7 cc-regular" style="filter: blur(0px); opacity: 1;">Home</div>
```

**Base styles (from design tokens):**

```css
.c-heading-7 {
  background: #727a83;
  padding: 4px;
}```

### C Nav Link

**Instances found:** 8

**CSS classes:** `.c-nav_link` `.cc-solutions` `.w-inline-block`

**HTML structure:**

```html
<a change-size="0.5" data-wf-native-id-path="3fd8449b-b2bb-4a5a-7533-39abc59f8274:8d359879-50c9-6d12-1f1e-f66080f247af" data-wf-ao-click-engagement-tracking="true" data-wf-element-id="8d359879-50c9-6d12-1f1e-f66080f247af" data-wf-component-context="%5B%7B%22componentId%22%3A%228d359879-50c9-6d12-1f1e-f66080f24787%22%2C%22instanceId%22%3A%223fd8449b-b2bb-4a5a-7533-39abc59f8274%22%7D%5D" href="/branding" class="c-nav_link cc-solutions w-inline-block"><div class="c-nav_link-preview cc-01"><img src="https://cdn.prod.website-files.com/664dc8b6bc52b504509197e4/6867e514127c9e516ef2c21c_branding.webp"
```

**Base styles (from design tokens):**

```css
.c-nav_link {
  background: #727a83;
  padding: 4px;
}```

### C Nav Link Preview Img

**Instances found:** 8

**CSS classes:** `.c-nav_link-preview-img`

**HTML structure:**

```html
<img src="https://cdn.prod.website-files.com/664dc8b6bc52b504509197e4/6867e514127c9e516ef2c21c_branding.webp" loading="lazy" alt="" class="c-nav_link-preview-img">
```

**Base styles (from design tokens):**

```css
.c-nav_link-preview-img {
  background: #727a83;
  padding: 4px;
}```

### C Nav Link Text

**Instances found:** 8

**CSS classes:** `.c-nav_link-text`

**HTML structure:**

```html
<div class="c-nav_link-text"><div class="c-text-4">Branding</div><div class="c-text-4 cc-gray">Emotionally connecting brands with peopl…</div></div>
```

**Base styles (from design tokens):**

```css
.c-nav_link-text {
  background: #727a83;
  padding: 4px;
}```

### Word

**Instances found:** 8

**CSS classes:** `.word`

**HTML structure:**

```html
<span class="word" style="display: inline-block;"><span class="char" style="display: inline-block; translate: none; rotate: none; scale: none; margin-right: -0.06em; filter: blur(0px); transform: translate(0px, 0px); opacity: 1;">W</span><span class="char" style="display: inline-block; translate: none; rotate: none; scale: none; filter: blur(0px); transform: translate(0px, 0px); opacity: 1;">e</span></span>
```

**Base styles (from design tokens):**

```css
.word {
  background: #727a83;
  padding: 4px;
}```

### C Nav Heading Wrap

**Instances found:** 6

**CSS classes:** `.c-nav-heading_wrap`

**HTML structure:**

```html
<div class="c-nav-heading_wrap"><div class="c-heading-7 cc-regular" style="filter: blur(0px); opacity: 1;">Home</div></div>
```

**Base styles (from design tokens):**

```css
.c-nav-heading_wrap {
  background: #727a83;
  padding: 4px;
}```

### C Nav Heading Wrap

**Instances found:** 6

**CSS classes:** `.c-nav-heading_wrap` `.cc-repeat`

**HTML structure:**

```html
<div class="c-nav-heading_wrap cc-repeat"><div class="c-heading-7 cc-regular" style="filter: blur(0px); opacity: 1;">Home</div></div>
```

**Base styles (from design tokens):**

```css
.c-nav-heading_wrap {
  background: #727a83;
  padding: 4px;
}```

### Line

**Instances found:** 4

**CSS classes:** `.line`

**HTML structure:**

```html
<span class="line" style="display: block; text-align: start; width: 100%;"><span class="word" style="display: inline-block;"><span class="char" style="display: inline-block; translate: none; rotate: none; scale: none; filter: blur(0px); transform: translate(0px, 0px); opacity: 1;">a</span><span class="char" style="display: inline-block; translate: none; rotate: none; scale: none; filter: blur(0px); transform: translate(0px, 0px); opacity: 1;">s</span></span> <span class="word" style="display: inline-block;"><span class="char" style="display: inline-block; translate: none; rotate: none; scale: 
```

**Base styles (from design tokens):**

```css
.line {
  background: #727a83;
  padding: 4px;
}```

### C Row

**Instances found:** 4

**CSS classes:** `.c-row`

**HTML structure:**

```html
<div class="c-row"><div class="c-line cc-dark cc-absolute-top" style="opacity: 0; width: 0%;"></div><div id="w-node-_037f52af-7905-ba5d-773a-f1a113e86c96-509197e5" class="c-row_text"><div class="c-flex-v16 cc-invert-services"><h3 class="c-heading-5" style="filter: blur(5px); opacity: 0;">The Strategy from your vision</h3></div></div><div id="w-node-_037f52af-7905-ba5d-773a-f1a113e86c9a-509197e5" class="c-row_text"><p class="c-text-1" style="opacity: 1;"><span class="line" style="display: block; text-align: start; width: 100%; filter: blur(2px); opacity: 0;"><span class="word" style="display: i
```

**Base styles (from design tokens):**

```css
.c-row {
  background: #727a83;
  padding: 4px;
}```

### C Row Text

**Instances found:** 4

**CSS classes:** `.c-row_text`

**HTML structure:**

```html
<div id="w-node-_037f52af-7905-ba5d-773a-f1a113e86c96-509197e5" class="c-row_text"><div class="c-flex-v16 cc-invert-services"><h3 class="c-heading-5" style="filter: blur(5px); opacity: 0;">The Strategy from your vision</h3></div></div>
```

**Base styles (from design tokens):**

```css
.c-row_text {
  background: #727a83;
  padding: 4px;
}```

### C Flex V16

**Instances found:** 4

**CSS classes:** `.c-flex-v16` `.cc-invert-services`

**HTML structure:**

```html
<div class="c-flex-v16 cc-invert-services"><h3 class="c-heading-5" style="filter: blur(5px); opacity: 0;">The Strategy from your vision</h3></div>
```

**Base styles (from design tokens):**

```css
.c-flex-v16 {
  background: #727a83;
  padding: 4px;
}```

### C Heading 5

**Instances found:** 4

**CSS classes:** `.c-heading-5`

**HTML structure:**

```html
<h3 class="c-heading-5" style="filter: blur(5px); opacity: 0;">The Strategy from your vision</h3>
```

**Base styles (from design tokens):**

```css
.c-heading-5 {
  background: #727a83;
  padding: 4px;
}```

### C Nav Link

**Instances found:** 3

**CSS classes:** `.c-nav_link` `.home` `.w-inline-block`

**HTML structure:**

```html
<a change-size="0.5" data-wf-native-id-path="3fd8449b-b2bb-4a5a-7533-39abc59f8274:5ba76710-94c4-2848-07dc-9d4f345ba8ac:cccf0f75-3333-ad80-641f-1db576fe369b" data-wf-ao-click-engagement-tracking="true" data-wf-element-id="cccf0f75-3333-ad80-641f-1db576fe369b" data-wf-component-context="%5B%7B%22componentId%22%3A%228d359879-50c9-6d12-1f1e-f66080f24787%22%2C%22instanceId%22%3A%223fd8449b-b2bb-4a5a-7533-39abc59f8274%22%7D%2C%7B%22componentId%22%3A%22cccf0f75-3333-ad80-641f-1db576fe369b%22%2C%22instanceId%22%3A%225ba76710-94c4-2848-07dc-9d4f345ba8ac%22%7D%5D" href="/work" class="c-nav_link home w-i
```

**Base styles (from design tokens):**

```css
.c-nav_link {
  background: #727a83;
  padding: 4px;
}```

### C Nav Link Preview

**Instances found:** 3

**CSS classes:** `.c-nav_link-preview` `.cc-04`

**HTML structure:**

```html
<div class="c-nav_link-preview cc-04"><img src="https://cdn.prod.website-files.com/664dc8b6bc52b504509197e4/66c631346702d8b649090e56_webdesign.webp" loading="lazy" alt="" class="c-nav_link-preview-img"></div>
```

**Base styles (from design tokens):**

```css
.c-nav_link-preview {
  background: #727a83;
  padding: 4px;
}```

### Word

**Instances found:** 3

**CSS classes:** `.word`

**HTML structure:**

```html
<span class="word" style="display: inline-block;"><span class="char" style="display: inline-block; translate: none; rotate: none; scale: none; filter: blur(0px); transform: translate(0px, 0px); opacity: 1;">a</span><span class="char" style="display: inline-block; translate: none; rotate: none; scale: none; filter: blur(0px); transform: translate(0px, 0px); opacity: 1;">n</span><span class="char" style="display: inline-block; translate: none; rotate: none; scale: none; filter: blur(0px); transform: translate(0px, 0px); opacity: 1;">d</span></span>
```

**Base styles (from design tokens):**

```css
.word {
  background: #727a83;
  padding: 4px;
}```

## Component Rules

- Match class names exactly from the patterns above
- Each component instance must be visually identical to others of its type
- Do not add extra wrappers or change the DOM structure
- Use `#333333` for all dividers within components
- Use `#7542ff` for all interactive/active states

## Interactions & States (INTERACTIONS.md)

# Interaction Reference

> Micro-interactions extracted from live DOM. Recreate these exactly for authentic feel.

## Coverage

| Component Type | Count | States Captured |
|----------------|-------|----------------|
| Button | 3 | default, hover, focus |
| Role Button | 2 | default, hover, focus |
| Link | 3 | default, hover, focus |

## Transition System

These transition declarations were extracted from interactive elements:

```css
transition: all;
transition: color 0.8s cubic-bezier(0.23, 1, 0.32, 1), background-color 0.8s cubic-bezier(0.23, 1, 0.32, 1);
```

Apply these to all interactive elements. Never invent new durations or easings.

## Button Interactions

### Button 1 — `1`

**States:**

- Default: `../screens/states/button-1-default.png`
- Hover: `../screens/states/button-1-hover.png`
- Focus: `../screens/states/button-1-focus.png`

**On focus:**

```css
/* outline: rgba(0, 0, 0, 0) none 3px → */ outline: rgb(0, 95, 204) auto 1px;
/* outline-color: rgba(0, 0, 0, 0) → */ outline-color: rgb(0, 95, 204);
```

**Transition:** `all`

### Button 2 — `2`

**States:**

- Default: `../screens/states/button-2-default.png`
- Hover: `../screens/states/button-2-hover.png`
- Focus: `../screens/states/button-2-focus.png`

**On focus:**

```css
/* outline: rgba(0, 0, 0, 0) none 3px → */ outline: rgb(0, 95, 204) auto 1px;
/* outline-color: rgba(0, 0, 0, 0) → */ outline-color: rgb(0, 95, 204);
```

**Transition:** `all`

### Button 3 — `3`

**States:**

- Default: `../screens/states/button-3-default.png`
- Hover: `../screens/states/button-3-hover.png`
- Focus: `../screens/states/button-3-focus.png`

**On focus:**

```css
/* outline: rgba(0, 0, 0, 0) none 3px → */ outline: rgb(0, 95, 204) auto 1px;
/* outline-color: rgba(0, 0, 0, 0) → */ outline-color: rgb(0, 95, 204);
```

**Transition:** `all`

## Role Button Interactions

### Role Button 1 — `REJECT`

**States:**

- Default: `../screens/states/role-button-1-default.png`
- Hover: `../screens/states/role-button-1-hover.png`
- Focus: `../screens/states/role-button-1-focus.png`

**On hover:**

```css
/* outline: rgb(222, 224, 226) none 3px → */ outline: rgb(222, 224, 226) none 0px;
```

**On focus:**

```css
/* outline: rgb(222, 224, 226) none 3px → */ outline: rgb(0, 95, 204) auto 1px;
/* outline-color: rgb(222, 224, 226) → */ outline-color: rgb(0, 95, 204);
```

**Transition:** `all`

### Role Button 2 — `ACCEPT`

**States:**

- Default: `../screens/states/role-button-2-default.png`
- Hover: `../screens/states/role-button-2-hover.png`
- Focus: `../screens/states/role-button-2-focus.png`

**On hover:**

```css
/* outline: rgb(222, 224, 226) none 3px → */ outline: rgb(222, 224, 226) none 0px;
```

**On focus:**

```css
/* outline: rgb(222, 224, 226) none 3px → */ outline: rgb(0, 95, 204) auto 1px;
/* outline-color: rgb(222, 224, 226) → */ outline-color: rgb(0, 95, 204);
```

**Transition:** `all`

## Link Interactions

### Link 1 — `a`

**States:**

- Default: `../screens/states/link-1-default.png`
- Hover: `../screens/states/link-1-hover.png`
- Focus: `../screens/states/link-1-focus.png`

**On hover:**

```css
/* outline: rgb(15, 18, 21) none 3px → */ outline: rgb(15, 18, 21) none 0px;
```

**On focus:**

```css
/* outline: rgb(15, 18, 21) none 3px → */ outline: rgb(0, 95, 204) auto 1px;
/* outline-color: rgb(15, 18, 21) → */ outline-color: rgb(0, 95, 204);
```

**Transition:** `all`

### Link 2 — `CONTACT`

**States:**

- Default: `../screens/states/link-2-default.png`
- Hover: `../screens/states/link-2-hover.png`
- Focus: `../screens/states/link-2-focus.png`

**On hover:**

```css
/* background-color: rgba(255, 255, 255, 0.3) → */ background-color: rgba(22, 25, 28, 0.937);
/* color: rgb(22, 22, 24) → */ color: rgb(234, 234, 234);
/* outline: rgb(22, 22, 24) none 3px → */ outline: rgb(234, 234, 234) none 0px;
/* outline-color: rgb(22, 22, 24) → */ outline-color: rgb(234, 234, 234);
```

**On focus:**

```css
/* background-color: rgba(255, 255, 255, 0.3) → */ background-color: rgba(250, 250, 250, 0.306);
/* color: rgb(22, 22, 24) → */ color: rgb(23, 23, 25);
/* outline: rgb(22, 22, 24) none 3px → */ outline: rgb(0, 95, 204) auto 1px;
/* outline-color: rgb(22, 22, 24) → */ outline-color: rgb(0, 95, 204);
```

**Transition:** `color 0.8s cubic-bezier(0.23, 1, 0.32, 1), background-color 0.8s cubic-bezier(0.23, 1, 0.32, 1)`

### Link 3 — `Home
Home`

**States:**

- Default: `../screens/states/link-3-default.png`
- Focus: `../screens/states/link-3-focus.png`

**On focus:**

```css
/* outline: rgb(255, 255, 255) none 3px → */ outline: rgb(0, 95, 204) auto 1px;
/* outline-color: rgb(255, 255, 255) → */ outline-color: rgb(0, 95, 204);
```

**Transition:** `all`

## Interaction Rules

- Accent color `#7542ff` is used for focus rings, active states, and hover highlights
- Hover effects include **color transitions** — use the extracted values, not approximations
- Focus states use **outline** (not box-shadow) — always match the extracted focus ring
- Transition durations in use: `0.8s`
- Always respect `prefers-reduced-motion` — set all transitions to `0s` when enabled

## Design Tokens — JSON Files

### tokens/colors.json
```json
{
  "$schema": "https://design-tokens.github.io/community-group/format/",
  "core": {
    "background": {
      "value": "#ffffff",
      "role": "background"
    },
    "text-primary": {
      "value": "#000000",
      "role": "text-primary"
    },
    "border": {
      "value": "#333333",
      "role": "border"
    },
    "text-muted": {
      "value": "#999999",
      "role": "text-muted"
    },
    "accent": {
      "value": "#7542ff",
      "role": "accent",
      "name": "primary"
    },
    "surface": {
      "value": "#42474c",
      "role": "surface",
      "name": "on-surface-subtle"
    }
  },
  "status": {},
  "extended": {
    "color-dddddd": {
      "value": "#dddddd",
      "role": "unknown"
    },
    "color-3898ec": {
      "value": "#3898ec",
      "role": "info"
    },
    "color-222222": {
      "value": "#222222",
      "role": "unknown"
    },
    "color-15181b": {
      "value": "#15181b",
      "role": "unknown"
    },
    "color-eeeeee": {
      "value": "#eeeeee",
      "role": "unknown"
    },
    "color-758696": {
      "value": "#758696",
      "role": "unknown"
    },
    "color-5d6c7b": {
      "value": "#5d6c7b",
      "role": "unknown"
    },
    "color-c8c8c8": {
      "value": "#c8c8c8",
      "role": "unknown"
    },
    "color-46289a": {
      "value": "#46289a",
      "role": "unknown"
    },
    "color-7ed8ff": {
      "value": "#7ed8ff",
      "role": "unknown"
    },
    "color-29292e": {
      "value": "#29292e",
      "role": "unknown"
    },
    "color-0082f3": {
      "value": "#0082f3",
      "role": "unknown"
    },
    "color-8d8d8d": {
      "value": "#8d8d8d",
      "role": "unknown"
    }
  },
  "meta": {
    "theme": "light",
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
    "max": 30
  }
}
```

### tokens/typography.json
```json
{
  "families": [
    "Satoshi Variable",
    "webflow-icons"
  ],
  "scale": {
    "heading-1": {
      "fontFamily": "Satoshi Variable",
      "fontSize": "11.25rem",
      "fontWeight": "700",
      "lineHeight": null,
      "source": "css"
    },
    "heading-2": {
      "fontFamily": "Satoshi Variable",
      "fontSize": "8rem",
      "fontWeight": "700",
      "lineHeight": null,
      "source": "css"
    },
    "heading-3": {
      "fontFamily": "Satoshi Variable",
      "fontSize": "6.875rem",
      "fontWeight": "700",
      "lineHeight": null,
      "source": "css"
    },
    "body": {
      "fontFamily": "webflow-icons",
      "fontSize": "14px",
      "fontWeight": "400",
      "lineHeight": null,
      "source": "css"
    },
    "caption": {
      "fontFamily": "webflow-icons",
      "fontSize": "18px",
      "fontWeight": "400",
      "lineHeight": null,
      "source": "css"
    }
  },
  "fontFaces": [
    {
      "family": "webflow-icons",
      "src": "data:application/x-font-ttf;charset=utf-8;base64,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",
      "format": "truetype",
      "weight": "400"
    },
    {
      "family": "Satoshi Variable",
      "src": "https://cdn.prod.website-files.com/664dc8b6bc52b504509197e4/66aa728085dec3390cb7f058_Satoshi-Variable.ttf",
      "format": "truetype",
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

- `fonts/SatoshiVariable-300.ttf`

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

![about.png](screens/pages/about.png)

![branding.png](screens/pages/branding.png)

![contact.png](screens/pages/contact.png)

![creative-development.png](screens/pages/creative-development.png)

![enterprise-websites.png](screens/pages/enterprise-websites.png)

![home.png](screens/pages/home.png)

![startup-websites.png](screens/pages/startup-websites.png)

![web-design.png](screens/pages/web-design.png)

![webflow-development.png](screens/pages/webflow-development.png)

![work.png](screens/pages/work.png)

### Section Clips (screens/sections/)

*Clipped individual sections and components*

![about-section-1.png](screens/sections/about-section-1.png)

![about-section-8.png](screens/sections/about-section-8.png)

![about-section-9.png](screens/sections/about-section-9.png)

![branding-section-1.png](screens/sections/branding-section-1.png)

![branding-section-10.png](screens/sections/branding-section-10.png)

![branding-section-9.png](screens/sections/branding-section-9.png)

![contact-section-1.png](screens/sections/contact-section-1.png)

![creative-development-section-1.png](screens/sections/creative-development-section-1.png)

![creative-development-section-10.png](screens/sections/creative-development-section-10.png)

![enterprise-websites-section-1.png](screens/sections/enterprise-websites-section-1.png)

![enterprise-websites-section-10.png](screens/sections/enterprise-websites-section-10.png)

![enterprise-websites-section-2.png](screens/sections/enterprise-websites-section-2.png)

![home-section-1.png](screens/sections/home-section-1.png)

![home-section-10.png](screens/sections/home-section-10.png)

![startup-websites-section-1.png](screens/sections/startup-websites-section-1.png)

![startup-websites-section-2.png](screens/sections/startup-websites-section-2.png)

![startup-websites-section-3.png](screens/sections/startup-websites-section-3.png)

![web-design-section-1.png](screens/sections/web-design-section-1.png)

![webflow-development-section-1.png](screens/sections/webflow-development-section-1.png)

![webflow-development-section-10.png](screens/sections/webflow-development-section-10.png)

![webflow-development-section-9.png](screens/sections/webflow-development-section-9.png)

![work-section-1.png](screens/sections/work-section-1.png)

![work-section-4.png](screens/sections/work-section-4.png)

![work-section-6.png](screens/sections/work-section-6.png)

### Interaction States (screens/states/)

*Hover, focus, and active state captures*

![button-1-default.png](screens/states/button-1-default.png)

![button-1-focus.png](screens/states/button-1-focus.png)

![button-1-hover.png](screens/states/button-1-hover.png)

![button-2-default.png](screens/states/button-2-default.png)

![button-2-focus.png](screens/states/button-2-focus.png)

![button-2-hover.png](screens/states/button-2-hover.png)

![button-3-default.png](screens/states/button-3-default.png)

![button-3-focus.png](screens/states/button-3-focus.png)

![button-3-hover.png](screens/states/button-3-hover.png)

![link-1-default.png](screens/states/link-1-default.png)

![link-1-focus.png](screens/states/link-1-focus.png)

![link-1-hover.png](screens/states/link-1-hover.png)

![link-2-default.png](screens/states/link-2-default.png)

![link-2-focus.png](screens/states/link-2-focus.png)

![link-2-hover.png](screens/states/link-2-hover.png)

![link-3-default.png](screens/states/link-3-default.png)

![link-3-focus.png](screens/states/link-3-focus.png)

![role-button-1-default.png](screens/states/role-button-1-default.png)

![role-button-1-focus.png](screens/states/role-button-1-focus.png)

![role-button-1-hover.png](screens/states/role-button-1-hover.png)

![role-button-2-default.png](screens/states/role-button-2-default.png)

![role-button-2-focus.png](screens/states/role-button-2-focus.png)

![role-button-2-hover.png](screens/states/role-button-2-hover.png)

### Screenshot Index (screens/INDEX.md)

# Screenshot Index

## Scroll Journey

> Shows the cinematic state at each point of the page

| Scroll | Y Position | File |
|--------|-----------|------|
| 0% | 0px | `screens/scroll/scroll-000.png` |
| 17% | 1341px | `screens/scroll/scroll-017.png` |
| 33% | 2604px | `screens/scroll/scroll-033.png` |
| 50% | 3946px | `screens/scroll/scroll-050.png` |
| 67% | 5287px | `screens/scroll/scroll-067.png` |
| 83% | 6550px | `screens/scroll/scroll-083.png` |
| 100% | 7891px | `screens/scroll/scroll-100.png` |

## Pages

| Page | URL | File |
|------|-----|------|
| Refokus | `https://www.refokus.com` | `screens/pages/home.png` |
| Contact | `https://www.refokus.com/contact` | `screens/pages/contact.png` |
| Portfolio & Case Studies | `https://www.refokus.com/work` | `screens/pages/work.png` |
| About Refokus | `https://www.refokus.com/about` | `screens/pages/about.png` |
| Branding | `https://www.refokus.com/branding` | `screens/pages/branding.png` |
| Web Design | `https://www.refokus.com/web-design` | `screens/pages/web-design.png` |
| Webflow Development | `https://www.refokus.com/webflow-development` | `screens/pages/webflow-development.png` |
| Creative Development | `https://www.refokus.com/creative-development` | `screens/pages/creative-development.png` |
| Startup Websites | `https://www.refokus.com/startup-websites` | `screens/pages/startup-websites.png` |
| Enterprise Websites | `https://www.refokus.com/enterprise-websites` | `screens/pages/enterprise-websites.png` |

## Sections

| Page | Section | File |
|------|---------|------|
| home | #1 (section) | `screens/sections/home-section-1.png` |
| home | #10 ([class*="hero"]) | `screens/sections/home-section-10.png` |
| contact | #1 (section) | `screens/sections/contact-section-1.png` |
| work | #1 (section) | `screens/sections/work-section-1.png` |
| work | #4 (article) | `screens/sections/work-section-4.png` |
| work | #6 ([class*="cta"]) | `screens/sections/work-section-6.png` |
| about | #1 (section) | `screens/sections/about-section-1.png` |
| about | #8 ([class*="hero"]) | `screens/sections/about-section-8.png` |
| about | #9 ([class*="hero"]) | `screens/sections/about-section-9.png` |
| branding | #1 (section) | `screens/sections/branding-section-1.png` |
| branding | #9 ([class*="hero"]) | `screens/sections/branding-section-9.png` |
| branding | #10 ([class*="hero"]) | `screens/sections/branding-section-10.png` |
| web-design | #1 (section) | `screens/sections/web-design-section-1.png` |
| webflow-development | #1 (section) | `screens/sections/webflow-development-section-1.png` |
| webflow-development | #9 ([class*="hero"]) | `screens/sections/webflow-development-section-9.png` |
| webflow-development | #10 ([class*="hero"]) | `screens/sections/webflow-development-section-10.png` |
| creative-development | #1 (section) | `screens/sections/creative-development-section-1.png` |
| creative-development | #10 ([class*="hero"]) | `screens/sections/creative-development-section-10.png` |
| startup-websites | #1 (section) | `screens/sections/startup-websites-section-1.png` |
| startup-websites | #2 (section) | `screens/sections/startup-websites-section-2.png` |
| startup-websites | #3 (section) | `screens/sections/startup-websites-section-3.png` |
| enterprise-websites | #1 (section) | `screens/sections/enterprise-websites-section-1.png` |
| enterprise-websites | #2 (section) | `screens/sections/enterprise-websites-section-2.png` |
| enterprise-websites | #10 ([class*="cta"]) | `screens/sections/enterprise-websites-section-10.png` |

