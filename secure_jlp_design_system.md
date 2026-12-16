---
name: "Secure JLP — Warm Khata Ledger"
description: "A private, single-user personal billing, khata, and stock ledger system inspired by MargBooks, pairing warm terracotta and forest teal with crisp 12px ledger surfaces."
---

## Overview

Secure JLP is a personal accounting, billing, and khata application built for an individual owner who wants the power of MargBooks without multi-user enterprise clutter. The interface feels like a modern digital bahi-khata: warm paper surfaces (`#FBF9F6`), terracotta primary actions (`#973311`), and forest teal (`#1D6A51`) for incoming cash and settled balances, anchored by explicit privacy cues (`Vault Locked`, `Personal Mode`) so every figure feels protected and under control.

The design style is **Crisp Modern Ledger** — structured, scannable, and calm, using 1px hairline borders and tonal surface steps rather than heavy drop shadows.

## Colors

The palette adapts the warmth of traditional Indian accounting ledgers into a high-contrast, accessible system.

- **Primary (Terracotta):** Anchors primary creation actions such as `New Sale Bill` and active navigation states.
- **Secondary (Forest Teal):** Signals money to collect (`Lena Hai`), cash in hand, and settled/paid statuses.
- **Error (Crimson):** Signals money to pay (`Dena Hai`), overdue dues, and low-stock alerts.
- **Tertiary (Vault Slate-Blue):** Reserved for personal security badges, PIN/lock status, and GST/sync metadata.
- **Surfaces:** Warm off-white paper (`#FBF9F6`) with pure white (`#FFFFFF`) card containers and warm stone borders (`#DEC0B8`).

```yaml
colors:
  warning: "#B45309"
  on-warning: "#FFFFFF"
  warning-container: "#FEF3C7"
  on-warning-container: "#78350F"
  light:
    primary: "#973311"
    on-primary: "#FFFFFF"
    primary-container: "#B84A27"
    on-primary-container: "#FFECE7"
    secondary: "#1D6A51"
    on-secondary: "#FFFFFF"
    secondary-container: "#A7F2D2"
    on-secondary-container: "#257157"
    tertiary: "#005C7A"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#00769B"
    on-tertiary-container: "#E1F3FF"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#FBF9F6"
    on-background: "#1B1C1A"
    surface: "#FBF9F6"
    surface-dim: "#DBDAD7"
    surface-bright: "#FBF9F6"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F5F3F0"
    surface-container: "#EFEEEB"
    surface-container-high: "#EAE8E5"
    surface-container-highest: "#E4E2DF"
    on-surface: "#1B1C1A"
    surface-variant: "#FCDCD3"
    on-surface-variant: "#57423C"
    outline: "#8B716A"
    outline-variant: "#DEC0B8"
    inverse-surface: "#30312F"
    inverse-on-surface: "#F2F0ED"
    inverse-primary: "#FFB59F"
  dark:
    primary: "#FFB59F"
    on-primary: "#5E1600"
    primary-container: "#B84A27"
    on-primary-container: "#FFECE7"
    secondary: "#8CD5B7"
    on-secondary: "#003828"
    secondary-container: "#005941"
    on-secondary-container: "#85CEAF"
    tertiary: "#7DD1FA"
    on-tertiary: "#003547"
    tertiary-container: "#00769B"
    on-tertiary-container: "#E1F3FF"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#131412"
    on-background: "#E4E2DF"
    surface: "#131412"
    surface-dim: "#131412"
    surface-bright: "#393938"
    surface-container-lowest: "#0E0E0D"
    surface-container-low: "#1B1C1A"
    surface-container: "#1F201E"
    surface-container-high: "#2A2A28"
    surface-container-highest: "#343533"
    on-surface: "#E4E2DF"
    surface-variant: "#57423C"
    on-surface-variant: "#DEC0B8"
    outline: "#A68B83"
    outline-variant: "#57423C"
    inverse-surface: "#E4E2DF"
    inverse-on-surface: "#30312F"
    inverse-primary: "#A53C1A"
```

## Typography

**Outfit** gives headlines and financial totals a confident, modern geometric presence. **Commissioner** handles all UI labels, party names, and transaction descriptions with clean humanist legibility. **Geist Mono** renders invoice numbers, GSTIN/HSN codes, and tabular `₹` amounts so columns align cleanly.

```yaml
typography:
  display-lg:
    fontFamily: "Outfit"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 44px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Outfit"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Outfit"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 32px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Outfit"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: 0px
  title-md:
    fontFamily: "Outfit"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Commissioner"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "Commissioner"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Commissioner"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 16px
    letterSpacing: 0.1px
  label-lg:
    fontFamily: "Commissioner"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.1px
  label-md:
    fontFamily: "Commissioner"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.2px
  label-sm:
    fontFamily: "Commissioner"
    fontSize: 11px
    fontWeight: 600
    lineHeight: 14px
    letterSpacing: 0.3px
  mono-lg:
    fontFamily: "Geist Mono"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: -0.2px
  mono-md:
    fontFamily: "Geist Mono"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0px
  mono-sm:
    fontFamily: "Geist Mono"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0px
```

## Layout & Spacing

Mobile uses a fluid single-column layout (`16px` page margin, `12px` card gaps) with a persistent bottom navigation bar (`Dashboard`, `Billing`, `Khata`, `Stock`) and a top security bar. Desktop uses a 240px left sidebar rail paired with a max-1200px main content area, a 12-column fluid grid (`20px`–`24px` gutters), and `24px` page margins. Every spacing step is a multiple of `4px`.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 12px
  gutter-lg: 16px
  gutter-xl: 24px
  section: 32px
  page-margin: 16px
  page-margin-desktop: 24px
```

## Elevation & Depth

Surfaces rely on **tonal layering** and **1px hairline borders** (`outline-variant`) rather than heavy drop shadows. The app background sits on `surface` (`#FBF9F6`), cards sit on `surface-container-lowest` (`#FFFFFF`) with a 1px `outline-variant` border, and grouped summary strips use `surface-container-low` (`#F5F3F0`). Only floating bottom bars or primary action docks use a subtle micro-shadow (`0 2px 8px rgba(27, 28, 26, 0.06)`).

## Shapes

Cards, quick-action tiles, and ledger containers use a crisp `12px` (`md`) radius. Inputs, buttons, and table chips use `8px` (`DEFAULT`) for a structured, ledger-like feel. Status pills and security lock badges use `full` (`9999px`).

```yaml
rounded:
  sm: 4px
  DEFAULT: 8px
  md: 12px
  lg: 16px
  xl: 20px
  full: 9999px
```

## Motion & Micro-interaction

Interactions are crisp and immediate. Button presses, filter chips, and row highlights respond in `100ms` (`ease-out`), while drawers, modals, and bill previews enter in `220ms` with a decelerating curve. Nothing loops or pulses unless actively syncing a backup.

```yaml
motion:
  state-change:
    duration: 100ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 220ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Tone:** Direct, calm, and trustworthy — like a reliable personal munim (accountant). No marketing buzzwords or enterprise jargon.
- **Capitalisation:** Title Case for navigation and button labels (`New Sale Bill`, `Party Khata`); Sentence case for helper copy and empty states.
- **Terminology:** Use `Sale Bill`, `Purchase`, `Party Khata`, `To Collect` (receivable), `To Pay` (payable), and `Stock` consistently. Pair security indicators with `Vault Locked` or `Personal Mode`.
- **Numbers & Currency:** Always use Indian Rupee (`₹`) with Indian comma grouping (`₹ 1,24,500`) and `tabular-nums` in `Geist Mono` or `Outfit`.
- **Action Labels:** Verb-led (`Create Sale Bill`, `Record Payment`, `Lock Vault`, `Check Stock`).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **List** → `@components/list.html` — `list-single`, `list-two-line`, `list-leading-icon`, `list-trailing-action`, `list-interactive`, `list-interactive-2`
