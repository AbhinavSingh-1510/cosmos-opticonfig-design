---
name: "OptiConfig Deep Field"
description: "A precise, quiet, scientific design system for Cosmos OptiConfig — 90% Deep Field digital observatory, 10% Celestial Editorial."
---

## Overview

OptiConfig by Cosmos is a scientific astrophotography configuration and observation planning platform. The visual language balances the quiet precision of a modern digital observatory (Deep Field) with the typographic clarity of a printed celestial atlas (Celestial Editorial).

- **Target audience:** Beginner astrophotographers seeking guided optical matching and experienced observatory members performing detailed optical simulations and session planning.
- **Aesthetic posture:** Precise, quiet, spacious, sophisticated, and scientific. Space is treated as structural identity rather than decorative wallpaper.
- **Do's and Don'ts:**
  - **Do** use open information layouts, thin 1px separators, generous purposeful negative space, monochrome line illustrations, compact scientific tables, and `tabular-nums` for all measurements.
  - **Do** reserve semantic colors strictly for scientific or functional states (e.g., optimal sampling, marginal seeing, optical incompatibility).
  - **Don't** use generic SaaS dashboard cards, nested containers more than two levels deep, oversized persistent sidebars, neon colors, purple or blue space gradients, glassmorphism (`backdrop-blur`), heavy shadows, decorative photographs, or excessive star fields.

## Colors

The system is anchored in a high-contrast monochrome palette with deliberate dark and light polarities: Deep Field (`#030304` obsidian ground) for observatory dark mode and Celestial Atlas (`#F7F5F0` warm ivory paper) for daylight reading.

- **Surface & Text:** Grounded in `#030304` / `#09090B` / `#141416` in dark mode and `#F7F5F0` / `#EFECE4` / `#E6E2D8` in light mode, paired with `#F5F5F5` and `#111113` primary ink.
- **Primary Action:** High-contrast monochrome inversion (`#F5F5F5` on `#030304` in dark mode; `#111113` on `#F7F5F0` in light mode).
- **Semantic Status:** Used exclusively for optical sampling, compatibility, and observing condition thresholds.

```yaml
colors:
  light:
    surface: "#F7F5F0"
    on-surface: "#111113"
    on-surface-muted: "#5C5C63"
    surface-secondary: "#EFECE4"
    on-surface-secondary: "#111113"
    surface-interactive: "#E6E2D8"
    on-surface-interactive: "#111113"
    border: "#DCD8CE"
    primary: "#111113"
    on-primary: "#F7F5F0"
    success: "#047857"
    on-success: "#FFFFFF"
    warning: "#B45309"
    on-warning: "#FFFFFF"
    error: "#B91C1C"
    on-error: "#FFFFFF"
  dark:
    surface: "#030304"
    on-surface: "#F5F5F5"
    on-surface-muted: "#96969C"
    surface-secondary: "#09090B"
    on-surface-secondary: "#F5F5F5"
    surface-interactive: "#141416"
    on-surface-interactive: "#F5F5F5"
    border: "#242428"
    primary: "#F5F5F5"
    on-primary: "#030304"
    success: "#34D399"
    on-success: "#030304"
    warning: "#FBBF24"
    on-warning: "#030304"
    error: "#F87171"
    on-error: "#030304"
```

## Typography

A three-family scientific editorial hierarchy: **Space Grotesk** for lightweight, architectural headings; **Inter** for compact operational controls and interface copy; and **IBM Plex Mono** for coordinates, optical ratios, focal lengths, pixel scales, and uppercase section indices. All numerical measurements use `tabular-nums`.

```yaml
typography:
  display-lg:
    fontFamily: "Space Grotesk"
    fontSize: 48px
    fontWeight: 400
    lineHeight: 52px
    letterSpacing: -0.025em
  display-lg-mobile:
    fontFamily: "Space Grotesk"
    fontSize: 32px
    fontWeight: 400
    lineHeight: 36px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: "Space Grotesk"
    fontSize: 32px
    fontWeight: 400
    lineHeight: 38px
    letterSpacing: -0.02em
  headline-md:
    fontFamily: "Space Grotesk"
    fontSize: 22px
    fontWeight: 400
    lineHeight: 28px
    letterSpacing: -0.015em
  headline-sm:
    fontFamily: "Space Grotesk"
    fontSize: 17px
    fontWeight: 500
    lineHeight: 24px
    letterSpacing: -0.01em
  title-md:
    fontFamily: "Inter"
    fontSize: 15px
    fontWeight: 500
    lineHeight: 22px
    letterSpacing: -0.005em
  body-md:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 22px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Inter"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  label-md:
    fontFamily: "Inter"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0px
  label-sm:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.01em
  mono-md:
    fontFamily: "IBM Plex Mono"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 18px
    letterSpacing: 0px
  mono-sm:
    fontFamily: "IBM Plex Mono"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 16px
    letterSpacing: 0.08em
```

## Layout & Spacing

The application uses a **slim horizontal global navigation bar** (`56px` height) with centered primary links (`Explore`, `Equipment`, `Simulator`, `Plan`) and right-aligned utility controls (theme switch and `Workspace` menu). No permanent oversized sidebars are used, preserving maximum canvas width for scientific tables, optical diagrams, and field-of-view visualizations.

- **Desktop:** 12-column fluid grid inside a `max-w-[1440px]` centered container with `24px`–`32px` page margins.
- **Mobile (`390px`):** Single-column stacked layout with `16px` page margins and collapsible navigation drawer.
- **Spacing scale:** Built on a strict `4px` / `8px` base unit.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 48px
  page-margin: 24px
```

## Elevation & Depth

Hierarchy is conveyed through **tonal stepping and crisp 1px structural hairlines** (`#242428` dark / `#DCD8CE` light), never through drop shadows or backdrop blur. Interactive surfaces step subtly from `#030304` → `#09090B` → `#141416` in dark mode and `#F7F5F0` → `#EFECE4` → `#E6E2D8` in light mode.

## Shapes

Restrained, technical geometry with small, deliberate corner radii (`4px` for compact controls and inputs, `6px` default for panels and buttons, `8px` for primary search and visualization frames).

```yaml
rounded:
  sm: 4px
  DEFAULT: 6px
  md: 8px
  lg: 12px
  full: 9999px
```

## Motion & Micro-interaction

Motion is crisp, quiet, and mechanical. State transitions land in `120ms` with `ease-out`; panel disclosures settle in `200ms`. Nothing loops, pulses, or moves decoratively.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 200ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Tone:** Calm, exact, scientific, and unadorned. Avoid marketing superlatives or generic SaaS buzzwords.
- **Capitalisation:** Sentence case for headings, body text, and button labels; uppercase `IBM Plex Mono` for figure captions (`FIG 01 / OPTICAL TRAIN`) and category eyebrows.
- **Numbers & Units:** Always pair values with explicit scientific units (`mm`, `f/`, `″/px`, `°`, `arcmin`, `e⁻`, `ADU`) using `tabular-nums`.
- **Action Labels:** Use direct, outcome-oriented verbs (`Add to rig`, `Simulate FOV`, `Save configuration`, `Export CSV`).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Table** → `@components/table.html` — `table-standard`, `table-interactive`, `table-selectable`
- **Tabs** → `@components/tabs.html` — `tabs-horizontal`, `tabs-with-icon`
