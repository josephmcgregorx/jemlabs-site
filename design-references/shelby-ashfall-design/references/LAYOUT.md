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

