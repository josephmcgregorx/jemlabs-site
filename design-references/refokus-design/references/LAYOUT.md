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

