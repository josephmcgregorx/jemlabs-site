# JemLabs Design System
**Visual governance document for jemlabs-site**

This document is the source of truth for all visual decisions on the JemLabs homepage. Read it before editing anything. Every future edit — whether by a human or an AI agent — should reference this file to ensure the premium editorial direction is preserved.

---

## Brand Foundation

**Positioning:** Find the Leak. Build the System. Recover the Revenue.
**Offer:** Revenue Leak Audit — a 30-minute working session for operators doing $1M–$20M.
**Voice:** Calm, direct, intelligent. Not startup-y. Not pitch-heavy. Like a senior systems operator who has seen this problem before.
**Audience:** Service businesses, agencies, and SaaS companies doing $1M–$20M in annual revenue.

---

## Visual Theme

**Direction:** Premium light editorial. Think long-form journalism meets systems architecture. Not SaaS. Not agency portfolio. Not fintech.

**References to hold:**
- Warm off-white paper backgrounds — like a high-quality print document
- Near-black ink typography at large editorial sizes
- One controlled accent color (burnt orange/terracotta) used surgically
- Negative space as a design element — sections breathe, they do not fill
- Diagrams that communicate systems, not features
- Illustrations that read like intelligent technical drawings, not decorations

**What this site is not:**
- Dark mode or glassmorphism
- Bright saturated palettes
- Card-heavy feature grids
- Gradient backgrounds
- Startup hero animations
- Floating UI mockups as hero images

---

## Color System

All colors are defined as CSS custom properties in `:root`. Do not introduce new colors without updating this document.

```css
--bg:            #F8F5F0   /* Primary background. Warm off-white. Like quality paper. */
--bg-warm:       #F3EFE8   /* Secondary background. Slightly deeper warm. Used for panels, alternating sections. */
--surface:       #EDE9E2   /* Surface. Used for hover states, raised elements. */
--surface-hover: #E5E1D9   /* Surface hover. Slightly darker. */
--ink:           #1A1814   /* Primary text. Near-black. Main headlines, important labels. */
--ink-2:         #3D3A34   /* Secondary text. Softer near-black. Sub-labels, body text. */
--ink-3:         #706D64   /* Tertiary text. Warm mid-grey. Body copy, descriptors. */
--ink-4:         #9E9B94   /* Quaternary text. Muted warm-grey. Labels, overlines, timestamps. */
--border:        #DDD9D0   /* Border. Warm light grey. Dividers, card outlines, subtle separators. */
--accent:        #B35428   /* Burnt terracotta. PRIMARY accent. Use sparingly. */
--accent-hover:  #9D4920   /* Accent hover state. Slightly darker. */
--cta-bg:        #1A1814   /* Dark CTA section background. Same as --ink. */
```

**Accent usage rules:**
- CTA buttons (primary only)
- Small dot markers (`.overline::before`, `.hero-badge-dot`, `.system-outcome-dot`)
- Active states and form submit buttons
- Diagram flow lines and connector animations
- Rare illustration accents (one per illustration maximum)
- System core node border and glow

**Never use accent for:**
- Body text
- Long spans of text
- Decorative fills
- Multiple elements in the same visual cluster

---

## Typography

**Typefaces:**
- `DM Serif Display` — serif headlines, section titles, display copy. Google Fonts. Load both roman and italic variants.
- `Inter` — sans-serif body, labels, navigation, form elements. Google Fonts. Load weights 300, 400, 500, 600.

**Type scale:**

| Role | Font | Size | Weight | Letter-spacing | Line-height |
|---|---|---|---|---|---|
| Hero h1 | DM Serif Display | clamp(38px, 3.8vw, 64px) | 400 | -0.03em | 1.0 |
| Section h2 | DM Serif Display | clamp(34px, 4vw, 52px) | 400 | -0.025em | 1.08 |
| Section h2 XL | DM Serif Display | clamp(40px, 5vw, 62px) | 400 | -0.025em | 1.08 |
| CTA h2 | DM Serif Display | clamp(36px, 4vw, 52px) | 400 | -0.025em | 1.06 |
| System name | DM Serif Display | 21px | 400 | -0.015em | 1.2 |
| Process phase name | DM Serif Display | 22px | 400 | -0.015em | 1.2 |
| Nav brand | DM Serif Display | 18px | 400 | -0.02em | — |
| Body / section-sub | Inter | 16px | 400 | 0 | 1.7 |
| Hero sub | Inter | 16px | 400 | 0 | 1.7 |
| Card body | Inter | 14px | 400 | 0 | 1.75 |
| Small body | Inter | 13–13.5px | 400 | 0 | 1.6–1.7 |
| Overline | Inter | 11px | 500 | 0.10em | — |
| Label / badge | Inter | 11px | 500 | 0.08em | — |
| System number | Inter | 11px | 600 | 0.10em | — |
| Micro label | Inter | 9.5–10px | 500–600 | 0.09–0.10em | — |

**Italic use:** `em` elements in serif headlines only. Italic carries emotional weight — "Recover the Revenue." Use once per headline maximum.

**Allcaps use:** Overlines, labels, and field labels only. Never on headlines or body text.

---

## Layout System

```css
--max-w:     1200px   /* Maximum content width */
--section-v: 120px    /* Vertical section padding (top and bottom) */
--r:         10px     /* Standard border-radius for cards */
```

**Container:** `.container` — `max-width: 1200px; margin: 0 auto; padding: 0 48px;`

**Section alternation:** Alternate between `--bg` (white sections) and `--bg-warm` (warm sections). The system table (`#system`) always uses `--bg-warm`. The CTA (`#contact`) always uses `--cta-bg`.

**Hero layout:** Two-column grid (`1fr 1fr`) at desktop. Left = copy, right = diagram panel. Gap: 72px. Diagram panel has `background: var(--bg-warm)`, `border: 1px solid var(--border)`, `border-radius: 16px`.

**Section spacing priority:**
- Breathe first. If a section feels tight, add space before reducing it.
- Never reduce `--section-v` below 72px.
- Never reduce horizontal container padding below 24px.

---

## Component Inventory

### Navigation
- Fixed at top. Height: 60px. Transparent on load, scrolled state adds `rgba(248,245,240,0.95)` background.
- Links: Inter 13px, weight 400, color `--ink-3`. Hover to `--ink`.
- CTA pill: Inter 13px, weight 500, `--accent` background, white text, `border-radius: 6px`.
- Mobile: hide `.nav-links` at ≤768px. Keep brand and CTA.

Current labels: Revenue Leaks | Operating Layer | How It Works | Book a Revenue Leak Audit

### Overline
```
● SECTION LABEL
```
Small allcaps label with accent dot. Used to introduce every named section. Never omit the dot.

### Primary Button (`.btn-primary`)
- `--accent` fill, white text, `border-radius: 7px`
- Hover: `--accent-hover`, `translateY(-1px)`
- Contains arrow SVG icon after text

### Ghost Button (`.btn-ghost`)
- Transparent fill, `--ink` text, `1px solid --border`
- Hover: `--surface` background, `--ink-3` border

### System Diagram
The central visual. Non-negotiable.
- Left column: "Business Inputs" — pill chips with accent flow lines pointing right
- Center node (`.sys-core`): 6D logo SVG with glow animation, "AI OPERATING SYSTEM" label
- Right column: "Measurable Outcomes" — pill chips with accent flow lines pointing right
- Connector animation: orange dot traveling left→right on each line, staggered delays
- Core border: `1.5px solid --accent`. Core background: `rgba(179,84,40,0.028)`. Core glow: double ring shadow.
- Mobile: vertical stack (`.sys-mob`) with simplified groups and vertical arrows

### System Table
Editorial table layout for the Operating Layer section. 3-column grid: `56px number | 1fr name+desc | 1fr outcome`.
- Row borders separate items (not cells)
- Numbers in accent color at 0.8 opacity
- Names in DM Serif Display 21px
- Outcome chips: pill with accent dot, `--border` outline

### Scenario Cards (`.outcome-card`)
Structured data cards. No fake quotes. Each card has exactly four fields:
- Industry (accent allcaps, 10px)
- Leak (field-label + field-value)
- System deployed (field-label + field-value)
- Recovered (field-label + stronger field-value — `--ink`, weight 500)

### Process Flow (`.process-flow`)
Three horizontal phases with connecting line at desktop. Vertical left-border timeline at mobile.
- Nodes are circles, not numbered buttons
- Center phase (Build the System) node has accent border and glow
- Phase names: DM Serif Display 22px

---

## Illustration System

### Philosophy
Illustrations are intelligent technical drawings. They communicate concepts, not decorate pages. They should look like something a thoughtful human drew in a notebook — spare, confident, slightly imperfect.

They are not:
- Flat design icons
- Isometric 3D
- Cartoon characters with expressions
- Mascots
- Clip art
- Randomly placed decoration

They are:
- Editorial line art
- Ink-weight SVG paths, 1.5–2px strokes
- Sparse — only as many lines as needed to communicate the idea
- Slightly hand-drawn in feel — gentle curve variation is acceptable and preferred
- Integrated into the layout, not floating above it

### Technical Specification

**Format:** Inline SVG. No external image files for illustrations.

**Stroke style:**
```
Primary paths:    stroke="#1A1814"  stroke-width="1.5"  stroke-linecap="round"  stroke-linejoin="round"
Secondary detail: stroke="#1A1814"  stroke-width="1"    opacity="0.4"
Accent marks:     stroke="#B35428"  stroke-width="1.5"  (one per illustration maximum)
Fill:             none (all illustrations are pure linework — no fills)
```

**Size conventions:**
- Problem section icons: 48×48px viewBox
- Operating layer micro-icons: 24×24px viewBox
- Process phase illustrations: 80×80px viewBox
- Hero character: 120×160px viewBox (portrait orientation)
- CTA path illustration: 200×80px viewBox (landscape)

**Animation:** Scroll-reveal via `stroke-dasharray` / `stroke-dashoffset` on `.illus-reveal` class. Path draws in over 0.8s `ease-out` when element enters viewport. Triggered by IntersectionObserver (same pattern as `.reveal` class). Do not animate on mobile.

### Illustration Placement and Direction

#### 1. Hero — Operator Character

**Placement:** Above or beside the system diagram panel, inside `.hero-right`, above the diagram SVG. Small, secondary — the headline and diagram are primary.

**Visual:** A figure (head + hands only, minimal body) leaning over a rough hand-drawn floor plan or pipeline diagram. One hand traces a marked route. Posture suggests diagnosis, not confusion.

**Intent:** Communicates "finding the leak" — active, focused, intelligent. Not a cartoon mascot.

**Rules:**
- Must not overlap or compete with the 6D logo or the system chips
- Maximum 100px height within the diagram panel
- No face details — suggest posture and intent through stance and hands only
- One small accent mark: a red X or circle at the "leak" point in the figure's map

#### 2. Problem Section — Three Concept Illustrations

Replace the current SVG icons (clock, X-circle, bar chart) with more expressive but still minimal line drawings. Each illustration sits above the card title.

**Time Leaking:**
Hourglass with a crack or hole in the side, small droplets falling out. Implies loss, not just time. 48×48px.

**Leads Going Dark:**
A connected path (dots with lines) where the last few dots are fading/dashed and one path ends with an X. Suggests a pipeline going cold. 48×48px.

**Revenue Unmeasured:**
A chart or graph with accurate bars on the left and question marks or empty outlines on the right. Implies invisible data. 48×48px.

#### 3. Operating Layer — Micro-Icons

Small 24×24px line icons, one per system row. Keep this section mostly typographic — icons should aid scanning, not dominate.

| System | Icon concept |
|---|---|
| Lead Recovery | A curved return arrow — path going cold, then turning back |
| Automated Follow-Up | A clock with a forward arrow — timed sequence |
| Lead Qualification | A funnel with a small checkmark at the output |
| Appointment Scheduling | A calendar with a small diagonal arrow |
| Report Generation | A document with a small upward spark or data line |
| Workflow Routing | A branching path that converges to a single arrow |

Use in the `system-num` column position or left-aligned within the name column. Do not replace the system numbers — place icons near them.

#### 4. How It Works — Phase Illustrations

One illustration per phase, sitting above the phase name inside `.process-phase`. 80×80px.

**Find the Leak:**
A magnifying glass over a simple floor plan or pipeline diagram. A small accent mark (×) at the focus point. Slightly tilted, hand-held feeling.

**Build the System:**
Three simple rectangular nodes connected by lines, arranged in a small network. Lines are clean but not perfectly straight. One node outlined in accent.

**Recover the Revenue:**
An upward-trending line chart — simple, two or three data points rising left to right. Clean trajectory. Optional: a small cleared-path element (road emerging from fog). Positive, not exuberant.

#### 5. CTA Section — Route Map

**Placement:** Far right of the `.cta-section`, behind or adjacent to the form. Low opacity (0.06–0.10). Does not interfere with form usability.

**Visual:** A rough hand-drawn map or terrain sketch — a winding path that starts at a cluttered, unclear starting point and emerges to a clear open route. No text labels. Abstract but legible.

**Colors:** White strokes (`#F8F5F0`) at low opacity on the dark CTA background. No accent in this illustration.

**Size:** 200×240px, positioned absolutely in the right half of the CTA section.

---

## Motion Rules

### Principles
- Motion should feel like a system activating, not a product delighting you
- Every animation should serve comprehension, not attention
- When in doubt, do less

### Permitted Animations

**Scroll reveal (`.reveal`):**
```css
.reveal { opacity: 0; transform: translateY(16px); transition: opacity 0.55s ease, transform 0.55s ease; }
.reveal.in { opacity: 1; transform: none; }
```
Triggered by IntersectionObserver with `threshold: 0.12`. Stagger delays: d1=0.08s, d2=0.16s, d3=0.24s, d4=0.32s, d5=0.40s, d6=0.48s.

**Diagram connector flow:**
Orange accent dot traveling along each connector line. Duration: 2.8s, staggered per row by 0.7s. Left side delays: 0s, 0.7s, 1.4s, 2.1s. Right side offset by 0.35s.

**6D logo glow:**
Slow pulse: `drop-shadow(0 0 5px rgba(179,84,40,0.22))` → `drop-shadow(0 0 16px rgba(179,84,40,0.55))`. Duration: 4s ease-in-out infinite.

**6D logo stroke flow:**
`stroke-dasharray: 22 778; stroke-dashoffset` animates continuously. Duration: 3.5s linear infinite.

**Navigation scroll state:**
Background fades in at scroll. Duration: 0.35s. Transition properties: background, border-color.

**Button hover:**
Primary: `translateY(-1px)`, duration 0.2s. Ghost: border/background color change, duration 0.2s.

**Illustration reveal (to implement):**
SVG path `stroke-dashoffset` draws from 0 to full path length over 0.8s ease-out. Trigger: IntersectionObserver, same as `.reveal`. Class: `.illus-reveal`. Apply to individual `<path>` elements. Each path in a multi-path illustration staggers by 0.12s.

**Card hover (`.problem-card`, `.system-row`):**
Subtle background shift to `--surface`. Duration: 0.25s. No transform.

### Forbidden Animations
- Bounce or spring physics
- Parallax scrolling on section backgrounds
- Floating or looping idle animations (except the 6D logo)
- Entrance animations that play on load (above the fold must be instant)
- Sequential letter-by-letter text animations
- Color animations on large areas
- Cartoon-style motion (squash, stretch, anticipation)

---

## Section Structure and Page Flow

The page flow communicates the JemLabs narrative in sequence:

```
NAV           — Fixed. Brand + navigation + CTA pill
HERO          — Headline + ICP qualifier + CTA | System diagram
TRUST BAR     — "Built for" industries
PROBLEM       — Revenue leaks section. Three problem cards.
PROCESS       — "From leak to system." How it works narrative.
OPERATING LAYER — Six systems. Editorial table.
SCENARIOS     — "Real Scenarios." Three structured case cards.
CTA           — "Book a Revenue Leak Audit." Dark section with form.
FOOTER        — Minimal. Brand + nav links.
```

**Flow logic:** Problem (WHY it matters) → Process (HOW it works) → System (WHAT we build) → Proof (WHO it's for) → Action (DO this now).

Do not reorder sections. Do not add sections without updating this document.

---

## Responsive Behavior

| Breakpoint | Behavior |
|---|---|
| ≥1025px | Full desktop layout. Two-column hero. Three-column grids. |
| 861px–1024px | Hero column gap tightens. Outcomes grid drops to 2 columns (third card hidden). CTA stacks to 1 column. |
| ≤860px | Hero stacks to 1 column (copy above diagram). |
| ≤768px | Mobile. Nav links hidden. Desktop diagram hidden, `.sys-mob` visible. Problem grid 1 column. System table 2-column (outcome hidden). Reliability grid 1 column. Process flow vertical timeline. |
| ≤480px | Hero actions stack to full-width column. |

**Mobile illustration rules:** All illustration reveal animations are disabled at ≤768px (`prefers-reduced-motion` and mobile breakpoints both disable). Static illustrations remain visible but do not animate.

---

## Do / Don't

### Do
- Use DM Serif Display for all major headings. Never swap the typeface.
- Use Inter for all body copy and UI labels.
- Preserve the `--accent` color exactly. Never use a brighter or more saturated orange.
- Use negative space. Resist the urge to fill empty areas.
- Write headlines that state outcomes, not features.
- Keep the "Find the Leak. Build the System. Recover the Revenue." tagline intact.
- Keep "Book a Revenue Leak Audit" as the primary CTA label on all buttons.
- Add an overline with an accent dot before every named section.
- Use italic serif for the emotional close of a headline — never for emphasis in body text.
- Keep the 6D logo at the center of the system diagram. It is the engine.
- Describe scenarios with structured fields (Leak / System deployed / Recovered) — never fake testimonial quotes.

### Don't
- Don't add new colors. Not even "just for one section."
- Don't use gradient fills on backgrounds or text.
- Don't add hero animations that play on load — the diagram connector animation is exempt because it runs continuously, not once.
- Don't add new sections without updating this document and verifying page flow logic.
- Don't replace the system diagram with a screenshot, mockup, or generic graphic.
- Don't use numbered steps (Step 01, Step 02) anywhere on the page.
- Don't use fake testimonial quotes or quotation marks around fabricated copy.
- Don't add mascot-style cartoon characters. Illustrations are editorial, not whimsical.
- Don't add bouncing, scaling, or spring-physics animations.
- Don't reduce section vertical padding below 72px.
- Don't change the ICP qualifier line ("For service businesses, agencies & SaaS companies doing $1M–$20M") without explicit instruction.
- Don't make the accent color perform double duty as a background or text color on large areas.
- Don't add external JavaScript libraries for animation. CSS and vanilla JS only.

---

## Agent Instructions

When editing this site, an AI agent should:

1. **Read this file first.** Every edit should be checked against the rules here. If a proposed change conflicts with a rule in this document, flag it and ask rather than proceed.

2. **Preserve the five invariants:**
   - Tagline: "Find the Leak. Build the System. Recover the Revenue."
   - CTA label: "Book a Revenue Leak Audit" (everywhere — nav, hero, form, button)
   - Color token: `--accent: #B35428`
   - Typefaces: DM Serif Display (serif) + Inter (sans)
   - Diagram: 6D logo as engine center with input→core→output flow

3. **When adding illustrations:** Follow the illustration specification exactly. Use inline SVG. Do not use `<img>` tags for illustrations. Apply the stroke style (`stroke="#1A1814" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" fill="none"`). Accent strokes: `stroke="#B35428"`. Maximum one accent mark per illustration.

4. **When adding animation:** Match existing keyframe patterns. New animations should use the same `ease` or `ease-in-out` timing. Duration range: 0.2s (hover) to 4s (logo glow). Nothing should loop faster than 2.5s unless it's a continuous process animation.

5. **When editing copy:** The voice is direct and calm. No exclamation marks. No buzzwords. No "game-changing" or "revolutionary." Every headline should state a specific outcome or problem. Every body paragraph should be answerable with "so what?" — if it can't be answered, rewrite it.

6. **When editing layout:** Work within the existing section structure. Adjust spacing before adding new elements. If a section needs more content, tighten the content before widening the section.

7. **When in doubt:** Do less. Preserve direction over adding novelty.

---

## File Reference

| File | Purpose |
|---|---|
| `index.html` | Single-file homepage. All CSS and JS inline. |
| `public/6d-logo.svg` | Source SVG for the 6D brand mark. Three connected teardrop loops. Stroke: `#B35428`, width 6. |
| `DESIGN.md` | This document. Visual governance. |

---

*Last updated: 2026-05-01. Based on current state of index.html at time of writing.*
