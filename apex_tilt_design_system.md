---
name: "Inward"
description: "Dark, ominous precision-instrument sage and vermilion design system for the Inward tilt-sensor labyrinth game."
---

## Overview

Inward is a dark, ominous, precision-instrument mobile game built around physical phone orientation. Deep obsidian-sage surfaces (`#111412`), luminous sage goal markers (`#95D4B3`), and signal vermilion hazard boundaries (`#D9480F`) keep the player's eye locked on the ball, the maze walls, and the shrinking circle of death.

## Colors

The default dark palette pairs a deep obsidian-sage surface (`#111412`) with a luminous **Sage Green** (`#95D4B3`) primary for the central sanctuary goal and active controls, and a sharp **Signal Vermilion** (`#D9480F`) hazard accent for the shrinking boundary ring and collision alerts.

- **Primary:** Represents calibration, safe zones, and the central goal.
- **Tertiary / Hazard:** Represents the shrinking circle of death, boundary warnings, and game-over states.
- **Surface Tiers:** Crisp tonal steps (`surface-container-low` to `surface-container-highest`) separate the maze arena, telemetry cards, and spirit-level gauges without heavy shadows.

```yaml
colors:
  hazard: "#D9480F"
  light:
    primary: "#0F5238"
    on-primary: "#FFFFFF"
    primary-container: "#2D6A4F"
    on-primary-container: "#A8E7C5"
    secondary: "#4C6357"
    on-secondary: "#FFFFFF"
    secondary-container: "#CFE9D8"
    on-secondary-container: "#526A5C"
    tertiary: "#852600"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#AE3400"
    on-tertiary-container: "#FFCFC1"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#F8FAF6"
    on-background: "#191C1A"
    surface: "#F8FAF6"
    surface-dim: "#D8DBD7"
    surface-bright: "#F8FAF6"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F2F4F0"
    surface-container: "#ECEEEA"
    surface-container-high: "#E7E9E5"
    surface-container-highest: "#E1E3DF"
    on-surface: "#191C1A"
    surface-variant: "#DBE5DD"
    on-surface-variant: "#404943"
    outline: "#707973"
    outline-variant: "#BFC9C1"
    inverse-surface: "#2E312F"
    inverse-on-surface: "#EFF1ED"
    inverse-primary: "#95D4B3"
    shadow: "#000000"
    scrim: "#000000"
  dark:
    primary: "#95D4B3"
    on-primary: "#003824"
    primary-container: "#2D6A4F"
    on-primary-container: "#A8E7C5"
    secondary: "#B3CCBD"
    on-secondary: "#1F352A"
    secondary-container: "#354C3F"
    on-secondary-container: "#A2BBAC"
    tertiary: "#FFB59E"
    on-tertiary: "#5D1800"
    tertiary-container: "#AE3400"
    on-tertiary-container: "#FFCFC1"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#111412"
    on-background: "#E1E3DF"
    surface: "#111412"
    surface-dim: "#111412"
    surface-bright: "#373A37"
    surface-container-lowest: "#0C0F0D"
    surface-container-low: "#191C1A"
    surface-container: "#1D201E"
    surface-container-high: "#272B28"
    surface-container-highest: "#323633"
    on-surface: "#E1E3DF"
    surface-variant: "#404943"
    on-surface-variant: "#BFC9C1"
    outline: "#8A938C"
    outline-variant: "#404943"
    inverse-surface: "#E1E3DF"
    inverse-on-surface: "#2E312F"
    inverse-primary: "#2C694E"
    shadow: "#000000"
    scrim: "#000000"
```

## Typography

**Space Grotesk** handles geometric display and round headers; **Instrument Sans** delivers crisp UI labels and instructions; **Space Mono** renders tabular telemetry values (round counters, circle radius percentage, tilt angles) so digits never jitter during live gameplay.

```yaml
typography:
  display-lg:
    fontFamily: "Space Grotesk"
    fontSize: 40px
    fontWeight: 700
    lineHeight: 44px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Space Grotesk"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 32px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Space Grotesk"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: -0.2px
  title-md:
    fontFamily: "Space Grotesk"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: 0px
  body-md:
    fontFamily: "Instrument Sans"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Instrument Sans"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 18px
    letterSpacing: 0.1px
  label-sm:
    fontFamily: "Instrument Sans"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 14px
    letterSpacing: 0.4px
  mono-lg:
    fontFamily: "Space Mono"
    fontSize: 20px
    fontWeight: 700
    lineHeight: 24px
    letterSpacing: -0.2px
  mono-sm:
    fontFamily: "Space Mono"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 16px
    letterSpacing: 0px
```

## Layout & Spacing

Mobile-first single-column layout (`390px` viewport) built on a strict `4px` base grid. The top telemetry bar, central square/circular maze arena, and bottom two-column spirit-level + radius strip fit cleanly within a single mobile screen without scrolling during active tilt play.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 12px
  gutter-lg: 16px
  gutter-xl: 24px
  page-margin: 16px
```

## Elevation & Depth

Flat tonal layering with `1px` hairline `outline-variant` borders (`#BFC9C1`) replaces drop shadows. The circular maze arena sits recessed inside `surface-container-low`, while HUD cards and overlays sit crisp on `surface-container-lowest` with clean borders.

## Shapes

Crisp precision geometry: `12px` corners for HUD telemetry cards and action modals, `8px` for compact buttons, and `9999px` full circles for the maze arena, shrinking hazard ring, spirit-level bubble, and status pills.

```yaml
rounded:
  sm: 4px
  DEFAULT: 8px
  md: 12px
  lg: 16px
  full: 9999px
```

## Motion & Micro-interaction

Physics-driven ball movement and smooth `requestAnimationFrame` canvas rendering for the maze and shrinking circle. UI state transitions (round clear pulse, game-over modal entrance, button press) are crisp and fast (`120ms`–`220ms`) with `ease-out` deceleration.

```yaml
motion:
  state-change:
    duration: 120ms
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

Terse, instrument-grade telemetry. Use uppercase labels for short HUD tags (`ROUND 01`, `RADIUS`, `TILT X/Y`) and clear, action-oriented verbs for controls (`Enable Tilt Sensors`, `Zero Tilt`, `Restart Run`). Never use filler words or playful fluff when warning the player about the shrinking circle.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
