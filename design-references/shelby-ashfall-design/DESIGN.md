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
  src: url("https://shelby.ashfall.studio/_nuxt/GT-Planar-Bold.Bw1Biy0W.woff2") format("woff2");
  font-weight: 700;
}
@font-face {
  font-family: "ABCReproMono";
  src: url("https://shelby.ashfall.studio/_nuxt/ABCReproMono-Medium.CWbNLjpk.woff2") format("woff2");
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
