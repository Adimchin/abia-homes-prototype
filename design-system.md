---
name: "Abia Homes — Aba Editorial"
description: "Warm, grounded editorial design system for Abia Homes, pairing deep forest green, warm cream, terracotta, and artisanal dashed stitch lines inspired by Aba craftsmanship."
---

## Overview

Abia Homes is a community-impact housing platform starting in Aba, Abia State, Nigeria. The visual language draws from Aba's proud culture of enterprise, Ariaria Market commerce, leatherwork, and shoemaking—feeling local, tactile, and trustworthy rather than like a generic foreign SaaS or vacation-rental template.

The aesthetic pairs warm cream paper-like surfaces with deep forest green anchors, sun-baked terracotta highlights, and sparing ochre accents. Expressive serif headlines (`Fraunces`) establish editorial authority and warmth, while clean geometric-humanist sans-serif body text (`Plus Jakarta Sans`) keeps prices, fees, and verification details effortlessly scannable. A fine dashed "stitch" line recurs as a signature structural detail, nodding to Aba's leather artisans.

## Colors

The palette is anchored in warm cream (`#F6EFE3`) and deep forest green (`#12352A`), accented by terracotta (`#C75B39`) and ochre (`#E3A82B`), with deep charcoal (`#1C1B18`) for primary ink.

- **Primary (`#12352A`):** Deep forest green used for primary buttons, trust anchors, and the dark verification section.
- **Warm Cream (`#F6EFE3`):** Default page canvas (`surface`), evoking tactile paper and sun-warmed walls.
- **Terracotta (`#C75B39` / `#A13F1F`):** Used for editorial italic emphasis, active hearts, and high-visibility highlights (`#A13F1F` ensures AA contrast for small text on cream).
- **Ochre (`#E3A82B`):** Used sparingly for verification stars, pilot badges, and key callout highlights.

```yaml
colors:
  deep-green: "#12352A"
  warm-cream: "#F6EFE3"
  terracotta: "#C75B39"
  ochre: "#E3A82B"
  charcoal: "#1C1B18"
  primary: "#12352A"
  on-primary: "#FFFFFF"
  primary-container: "#D3F9E8"
  on-primary-container: "#12352A"
  secondary: "#A13F1F"
  on-secondary: "#FFFFFF"
  secondary-container: "#FFEDE8"
  on-secondary-container: "#711D00"
  tertiary: "#E3A82B"
  on-tertiary: "#1C1B18"
  tertiary-container: "#FFEED8"
  on-tertiary-container: "#422D00"
  surface: "#F6EFE3"
  surface-dim: "#E8E0D2"
  surface-bright: "#FFF9F0"
  surface-container-lowest: "#FFFFFF"
  surface-container-low: "#FAF4EA"
  surface-container: "#EFE7D8"
  surface-container-high: "#E6DDD0"
  surface-container-highest: "#DDD3C4"
  on-surface: "#1C1B18"
  on-surface-variant: "#4A463E"
  outline: "#7B776D"
  outline-variant: "#CFC7B8"
  error: "#BA1A1A"
  on-error: "#FFFFFF"
  error-container: "#FFDAD6"
  on-error-container: "#93000A"
```

## Typography

Expressive serif headlines (`Fraunces`) bring editorial character and local warmth, with italic terracotta styling for key emotional phrases. `Plus Jakarta Sans` handles all UI controls, navigation, property metadata, and Naira cost breakdowns with `tabular-nums` alignment.

```yaml
typography:
  display-lg:
    fontFamily: "Fraunces"
    fontSize: 56px
    fontWeight: 600
    lineHeight: 62px
    letterSpacing: -0.75px
  display-lg-mobile:
    fontFamily: "Fraunces"
    fontSize: 32px
    fontWeight: 600
    lineHeight: 38px
    letterSpacing: -0.5px
  headline-lg:
    fontFamily: "Fraunces"
    fontSize: 40px
    fontWeight: 600
    lineHeight: 46px
    letterSpacing: -0.5px
  headline-lg-mobile:
    fontFamily: "Fraunces"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 34px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Fraunces"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 34px
    letterSpacing: -0.25px
  headline-sm:
    fontFamily: "Fraunces"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: 0px
  title-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 20px
    fontWeight: 700
    lineHeight: 26px
    letterSpacing: -0.1px
  title-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 16px
    fontWeight: 700
    lineHeight: 22px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 17px
    fontWeight: 400
    lineHeight: 27px
    letterSpacing: 0px
  body-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 23px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 19px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.1px
  label-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.4px
  label-sm:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 14px
    letterSpacing: 0.5px
```

## Layout & Spacing

Desktop uses a centered 12-column max-width container (`1280px`) with generous section breathing room (`64px`–`96px` vertical rhythm) and `24px` grid gutters. On mobile (`< 768px`), multi-column grids collapse to single-column stacks with `16px` horizontal page margins and a sticky bottom bar or bottom navigation.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 64px
  page-margin: 24px
```

## Elevation & Depth

Abia Homes relies on **tonal surface layering** and **fine dashed stitch borders** (`border-dashed`) rather than heavy drop shadows. Primary cards sit on crisp white (`surface-container-lowest`) over warm cream (`surface`) with subtle `outline-variant` borders. Floating hero cards and the overlapping search panel use soft, warm-tinted ambient shadows to lift cleanly above photography.

## Shapes

Corners are warm and approachable: `16px` (`lg`) and `24px` (`xl`) for listing cards, cost breakdown panels, and hero image frames; `12px` (`md`) for inputs and inner tiles; `9999px` (`full`) for quick filter chips, status badges, and primary pill-or-rounded CTAs.

```yaml
rounded:
  sm: 6px
  DEFAULT: 10px
  md: 12px
  lg: 16px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Interactions feel grounded and tactile. Button hovers, heart toggles, and filter chip selections respond within `150ms` using `ease-out` on `transform`, `opacity`, and color. Dropdown menus and FAQ accordions enter smoothly at `220ms`. Nothing loops or bounces.

```yaml
motion:
  state-change:
    duration: 150ms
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

- **Tone of voice:** Direct, local, reassuring, and plain-spoken. Speaks naturally to Aba house seekers—renters, traders, families, and young professionals—without corporate buzzwords or foreign real-estate jargon.
- **Currency & Units:** Always use Nigerian Naira (`₦`) with comma-separated thousands and yearly rent (`/year`), e.g. `₦1,200,000/year`. Never use monthly rent or foreign currency.
- **Terminology:** Use local Aba terms naturally where appropriate ("self-contain", "borehole", "prepaid meter", "POP ceiling", "wahala", "waka") while keeping every label clear and trustworthy.
- **Action labels:** Verb-led and specific: "Search verified homes", "Watch video tour", "View full cost", "Report a fake listing", "Book inspection".

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Chip** → `@components/chip.html` — `chip-action`, `chip-input`, `chip-with-icon`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
