---
name: "PerishableAI Enterprise Design System"
description: "Deep navy and charcoal enterprise AI analytics design system with teal and emerald intelligence accents for PerishableAI."
---

## Overview

PerishableAI is an enterprise AI grocery inventory and dynamic markdown optimization platform powered by Causal Uplift Modeling and Contextual Bandit algorithms. The visual language is engineered for retail executives, pricing analysts, and ML engineers who require high-clarity data density without visual clutter.

The aesthetic combines a deep navy and charcoal foundation with subtle tonal layering, crisp hairline borders, and restrained teal and emerald accents reserved for AI intelligence signals, positive uplift metrics, and primary actions. Typography pairs **Archivo** for authoritative headings with **Commissioner** for high-legibility tabular data and **Spline Sans Mono** for SKUs, batch IDs, and algorithmic parameters.

## Colors

The palette defaults to a dark-first enterprise theme anchored in deep navy (`#0D1322`) and charcoal-navy surface tiers (`#151B2B`, `#191F2F`, `#242A3A`), avoiding pure `#000000` to prevent text halation. A crisp Light Mode (`#F4F7FB` canvas, `#FFFFFF` elevated cards, `#0F172A` slate-navy text, `#D5DFEB` hairline borders, and `#0F766E` deep teal accent) is also available via the top header theme toggle and persisted in `localStorage`. Teal (`#4FDBC8` / `#14B8A6` in dark, `#0F766E` in light) represents AI decision intelligence and primary interactive controls, while emerald (`#4EDEA3` / `#059669`) signals positive revenue uplift and healthy inventory. Warm amber (`#F59E0B` / `#D97706`) and coral-red (`#FFB4AB` / `#DC2626`) are strictly reserved for expiry urgency and critical waste risk states.

```yaml
colors:
  primary: "#4FDBC8"
  on-primary: "#003731"
  primary-container: "#14B8A6"
  on-primary-container: "#00201C"
  secondary: "#4EDEA3"
  on-secondary: "#003824"
  secondary-container: "#00A572"
  on-secondary-container: "#002114"
  tertiary: "#FFB59E"
  on-tertiary: "#5E1800"
  tertiary-container: "#7C2D11"
  on-tertiary-container: "#FFDBD0"
  error: "#FFB4AB"
  on-error: "#690005"
  error-container: "#93000A"
  on-error-container: "#FFDAD6"
  warning: "#FBBF24"
  on-warning: "#151B2B"
  warning-container: "#451A03"
  on-warning-container: "#FDE68A"
  success: "#34D399"
  on-success: "#002114"
  success-container: "#064E3B"
  on-success-container: "#A7F3D0"
  background: "#0D1322"
  on-background: "#DDE2F8"
  surface: "#0D1322"
  surface-dim: "#080E1D"
  surface-bright: "#33394A"
  surface-container-lowest: "#080E1D"
  surface-container-low: "#151B2B"
  surface-container: "#191F2F"
  surface-container-high: "#242A3A"
  surface-container-highest: "#2F3445"
  on-surface: "#DDE2F8"
  surface-variant: "#3C4947"
  on-surface-variant: "#AEB4C5"
  outline: "#859490"
  outline-variant: "#2A3040"
  inverse-surface: "#DDE2F8"
  inverse-on-surface: "#151B2B"
  inverse-primary: "#006B5F"
  shadow: "#000000"
  scrim: "#000000"
```

## Typography

**Archivo** provides a structured, technical grotesque voice for page titles, KPI figures, and section headers. **Commissioner** delivers exceptional legibility at small sizes for dense tables, explanations, and navigation. **Spline Sans Mono** is used for SKUs, batch codes, model parameters, and timestamps. All numeric readouts, percentages, and currency figures use `tabular-nums`.

Icons: Lucide Icons

```yaml
typography:
  display-lg:
    fontFamily: "Archivo"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 42px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Archivo"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Archivo"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 30px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Archivo"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 26px
    letterSpacing: -0.15px
  title-lg:
    fontFamily: "Archivo"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: 0px
  title-md:
    fontFamily: "Commissioner"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
  body-md:
    fontFamily: "Commissioner"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Commissioner"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 18px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Commissioner"
    fontSize: 13px
    fontWeight: 600
    lineHeight: 18px
    letterSpacing: 0.1px
  label-md:
    fontFamily: "Commissioner"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.2px
  label-sm:
    fontFamily: "Commissioner"
    fontSize: 11px
    fontWeight: 600
    lineHeight: 14px
    letterSpacing: 0.4px
  mono-sm:
    fontFamily: "Spline Sans Mono"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0px
```

## Layout & Spacing

The application uses a persistent left navigation sidebar (`256px` expanded, `72px` collapsed) paired with a fixed-height `64px` top header bar and a fluid 12-column main content grid. A strict `4px` / `8px` spacing scale governs all padding and gaps. On tablet and mobile viewports, the sidebar collapses into a slide-over drawer, and multi-column KPI and chart grids stack cleanly to single-column or 2-column tracks.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 24px
  page-margin: 24px
```

## Elevation & Depth

Hierarchy is established through deliberate tonal surface stepping (`surface-container-lowest` for the sidebar shell, `surface` for the main canvas, `surface-container-low` for primary cards, and `surface-container` for nested panels or table headers) paired with subtle `1px` hairline borders (`border-outline-variant`). Drop shadows are restrained and used only for floating dropdowns, modals, and notification popovers. Subtle teal radial ambient tinting is permitted sparingly on primary AI engine status cards, avoiding heavy neon glows or excessive gradients.

## Shapes

PerishableAI uses crisp, restrained corner radii appropriate for enterprise analytics software: `8px` (`DEFAULT`) for cards and panels, `6px` (`sm`) for buttons, inputs, and table badges, and `12px` (`md`) for modals and drawers. Full pill radii (`9999px`) are reserved for status dots and compact indicator chips.

```yaml
rounded:
  sm: 6px
  DEFAULT: 8px
  md: 12px
  lg: 16px
  full: 9999px
```

## Motion & Micro-interaction

Interactions are crisp, immediate, and functional. Hover and active state transitions complete in `120ms`, while drawers, modals, and sidebar collapse transitions use `200ms` ease-out curves. Decorative looping animations are prohibited; only live AI engine status indicators may use a subtle opacity pulse when active.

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

Copy is concise, analytical, and action-oriented. Use sentence case for headings, navigation items, and button labels, and uppercase tracking only for compact `label-sm` sidebar group headers (`OVERVIEW`, `INVENTORY`, `AI INTELLIGENCE`, `ANALYTICS`, `SYSTEM`). Action buttons use clear verb-noun phrasing (`Apply Markdown`, `Export CSV Report`, `Run Simulation`). Financial values use `$1,240.50` or `$42.8K` formatting, percentages use one decimal place (`+18.4%`), and timestamps use consistent `MMM DD, HH:mm` or relative `12m ago` formatting.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Table** → `@components/table.html` — `table-standard`, `table-interactive`, `table-selectable`
