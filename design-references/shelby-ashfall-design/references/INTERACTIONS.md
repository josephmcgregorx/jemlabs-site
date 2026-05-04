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

