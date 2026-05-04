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

