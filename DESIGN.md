---
version: alpha
name: Run Journal — Morning Ledger
description: >-
  A calm training logbook. Warm paper surfaces, ink-dark numbers, one ember
  accent for the things that matter (distance, pace, records). Light by default,
  with an automatic dark mode.
---

# Run Journal design system

## Overview

Run Journal is a personal training logbook that is also shown publicly. It should feel like a
well-kept paper ledger rather than a sports-tech app: quiet, legible and dense with numbers, with no
gradients, glows or neon.

- **Audience:** the owner reviewing years of running, and friends or visitors browsing the public
  dashboard on a phone.
- **Personality:** calm, precise, a little warm. Numbers are the hero; chrome stays out of the way.
- **Density:** information-dense but airy. Data sits in cards and tables with generous line height,
  not in full-bleed bands.
- **Theme:** light "paper" theme by default; a dark "night run" theme follows
  `prefers-color-scheme: dark`. Both use the same tokens and differ only in the `light` / `dark`
  groups below.

## Colors

One accent, warm neutrals, and a few semantic colours that each mean exactly one thing.

- **Ember (#C2410C):** the single accent. Headline numbers (distance, pace), the active filter,
  primary buttons, the route line on maps and the best split. In dark mode it lifts to a brighter
  ember (#F97316) to keep contrast.
- **Ink (#1C1917):** primary text and secondary numbers.
- **Stone (#57534E):** labels, captions, metadata. A lighter stone (#736C66) is used only for
  tertiary text such as units and table headers.
- **Paper (#FAF8F5):** the page. Cards are pure white (#FFFFFF) on paper; inset areas (inputs,
  table hover) use a slightly darker sand (#F3F0EB).
- **Hairline (#E7E2DA):** every border and divider. There are no heavier lines.
- **Teal (#0F766E):** "better than your average" (fast splits, positive change).
- **Heart (#BE123C):** heart-rate values only.
- **Error (#B91C1C) / Success (#15803D):** form feedback only.
- **Activity colours:** Run uses Ember, Swim blue (#0369A1), Cycle green (#15803D), Walk ochre
  (#A16207). They appear only as small pills, always on a tinted background of the same hue.

```yaml
colors:
  primary: "#C2410C"
  on-primary: "#FFFFFF"
  primary-soft: "#FDEEE6"
  secondary: "#57534E"
  tertiary: "#0F766E"
  neutral: "#FAF8F5"
  error: "#B91C1C"
  success: "#15803D"
  heart: "#BE123C"
  activity:
    run: "#C2410C"
    swim: "#0369A1"
    cycle: "#15803D"
    walk: "#A16207"
  light:
    surface: "#FAF8F5"
    surface-raised: "#FFFFFF"
    surface-sunken: "#F3F0EB"
    on-surface: "#1C1917"
    on-surface-muted: "#57534E"
    on-surface-subtle: "#736C66"
    hairline: "#E7E2DA"
    accent: "#C2410C"
  dark:
    surface: "#141210"
    surface-raised: "#1E1B18"
    surface-sunken: "#0E0C0B"
    on-surface: "#F5F2EE"
    on-surface-muted: "#B5AEA7"
    on-surface-subtle: "#8F8881"
    hairline: "#2E2A26"
    accent: "#F97316"
```

## Typography

One family: the platform UI font (San Francisco, Segoe UI, Roboto), so the page loads with no web
fonts on slow mobile connections. Hierarchy comes from size and weight, never from colour alone.

- **All numbers use tabular figures** (`font-variant-numeric: tabular-nums`) so columns of paces and
  distances line up.
- **Stat values** are large and semibold; their **labels** are small, uppercase, letter-spaced and
  stone-coloured, and always sit *below* the value.
- **Section titles** are sentence case, 17px semibold, with no underline bar.
- Never more than three sizes in one card (value, label, caption).
- **Minimum sizes:** body text 16px, secondary text 14px, nothing below 13px (uppercase labels).

```yaml
typography:
  display:
    fontFamily: -apple-system, BlinkMacSystemFont, Segoe UI, Roboto, sans-serif
    fontSize: 32px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: -0.02em
  headline-md:
    fontFamily: -apple-system, BlinkMacSystemFont, Segoe UI, Roboto, sans-serif
    fontSize: 22px
    fontWeight: 650
    lineHeight: 1.25
    letterSpacing: -0.01em
  title:
    fontFamily: -apple-system, BlinkMacSystemFont, Segoe UI, Roboto, sans-serif
    fontSize: 17px
    fontWeight: 600
    lineHeight: 1.3
  stat-lg:
    fontFamily: -apple-system, BlinkMacSystemFont, Segoe UI, Roboto, sans-serif
    fontSize: 28px
    fontWeight: 650
    lineHeight: 1.1
    letterSpacing: -0.02em
    fontFeature: '"tnum" 1'
  stat-md:
    fontFamily: -apple-system, BlinkMacSystemFont, Segoe UI, Roboto, sans-serif
    fontSize: 22px
    fontWeight: 650
    lineHeight: 1.15
    letterSpacing: -0.01em
    fontFeature: '"tnum" 1'
  body-md:
    fontFamily: -apple-system, BlinkMacSystemFont, Segoe UI, Roboto, sans-serif
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
  body-sm:
    fontFamily: -apple-system, BlinkMacSystemFont, Segoe UI, Roboto, sans-serif
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.45
    fontFeature: '"tnum" 1'
  caption:
    fontFamily: -apple-system, BlinkMacSystemFont, Segoe UI, Roboto, sans-serif
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.4
  label-caps:
    fontFamily: -apple-system, BlinkMacSystemFont, Segoe UI, Roboto, sans-serif
    fontSize: 13px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0.08em
```

## Layout

- **Centred column:** content lives in a container of max **1120px** (dashboard) or **880px** (run
  detail, settings: 560px), centred, with 24px side margins (16px on phones).
- **Spacing scale:** 4px base; use 4, 8, 12, 16, 24, 32, 48. Sections are separated by 32px; items
  inside a card by 8–12px.
- **Grids:** stat cards use an auto-fill grid (min 180px per card) with 12px gaps; on phones that
  becomes two columns.
- **Sticky header:** the top bar stays pinned and slightly translucent so the page scrolls under it.
- **Tables** span the container, right-align numeric columns and hide secondary columns on phones.

```yaml
spacing:
  base: 4px
  xs: 4px
  sm: 8px
  md: 12px
  lg: 16px
  xl: 24px
  2xl: 32px
  3xl: 48px
  container: 1120px
  container-narrow: 880px
  card-min: 180px
  gutter: 12px
  margin: 24px
  margin-mobile: 16px
```

## Elevation & Depth

Depth comes from **tonal layering and hairlines**, not shadows: white cards on paper, sand insets
inside cards. Only overlays (modals, the sticky header) get a shadow, and it is soft and wide
(`0 12px 40px rgb(28 25 23 / 0.12)`). Hovered cards gain an ember hairline instead of lifting.

## Shapes

Soft but not bubbly. Cards and modals use a **12px** radius, inputs and buttons **8px**, pills and
filter chips are fully rounded. Never mix sharp and rounded corners in one view. The map on the
detail page sits inside a 12px-rounded card.

```yaml
rounded:
  none: 0px
  sm: 4px
  md: 8px
  lg: 12px
  xl: 16px
  full: 9999px
```

## Motion & Micro-interaction

Motion is quick and understated: hover and selection feedback within 120ms, modals fade and rise in
over 200ms. Nothing loops and nothing moves for decoration (the old auto-scrolling ticker is a
paged list). Only `opacity`, `transform`, `background-color` and `border-color` animate. All motion
is disabled under `prefers-reduced-motion`.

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

- **Tone:** plain, factual, encouraging without cheerleading. No exclamation marks.
- **Capitalisation:** sentence case everywhere ("Recent runs", "Last 8 weeks", "Sync Garmin").
  Stat labels are rendered uppercase by CSS, but written in sentence case in the markup.
- **Terminology:** "run" for a running activity, "activity" for any type; "Sync Garmin" (never
  "Import" for live sync); "Settings", "Log in", "Log out".
- **Numbers and units:** distance `12.4 km`, pace `5:12 /km`, duration `1:04:22`, heart rate
  `148 bpm`, a space before every unit. Dates `18 Dec 2026`; short dates `18 Dec`.
- **Empty and loading states:** "Loading…" while fetching; "No runs here yet." for empty lists;
  errors say what failed and what to try ("Login failed — please try again").

## Components

```yaml
components:
  page:
    backgroundColor: "{colors.light.surface}"
    textColor: "{colors.light.on-surface}"
    typography: "{typography.body-md}"
  app-header:
    backgroundColor: "{colors.light.surface-raised}"
    textColor: "{colors.light.on-surface}"
    typography: "{typography.title}"
    height: 60px
  stat-card:
    backgroundColor: "{colors.light.surface-raised}"
    textColor: "{colors.primary}"
    typography: "{typography.stat-md}"
    rounded: "{rounded.lg}"
    padding: 16px
  stat-card-hover:
    backgroundColor: "{colors.primary-soft}"
  stat-label:
    textColor: "{colors.light.on-surface-muted}"
    typography: "{typography.label-caps}"
  section-title:
    textColor: "{colors.light.on-surface}"
    typography: "{typography.title}"
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.md}"
    padding: 8px 14px
    height: 38px
  button-secondary:
    backgroundColor: "{colors.light.surface-raised}"
    textColor: "{colors.light.on-surface}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.md}"
    padding: 8px 14px
    height: 38px
  chip:
    backgroundColor: "{colors.light.surface-raised}"
    textColor: "{colors.light.on-surface-muted}"
    typography: "{typography.caption}"
    rounded: "{rounded.full}"
    padding: 6px 12px
  chip-active:
    backgroundColor: "{colors.light.on-surface}"
    textColor: "{colors.light.surface-raised}"
  input:
    backgroundColor: "{colors.light.surface-raised}"
    textColor: "{colors.light.on-surface}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 8px 12px
    height: 42px
  activity-pill:
    backgroundColor: "{colors.primary-soft}"
    textColor: "{colors.activity.run}"
    typography: "{typography.caption}"
    rounded: "{rounded.full}"
    padding: 2px 8px
  data-table:
    textColor: "{colors.light.on-surface}"
    typography: "{typography.body-sm}"
  modal:
    backgroundColor: "{colors.light.surface-raised}"
    rounded: "{rounded.xl}"
    padding: 20px
  split-tile:
    backgroundColor: "{colors.light.surface-sunken}"
    textColor: "{colors.light.on-surface}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.md}"
    padding: 8px 10px
  split-tile-fast:
    textColor: "{colors.tertiary}"
  hr-value:
    textColor: "{colors.heart}"
    typography: "{typography.body-sm}"
  table-header:
    textColor: "{colors.light.on-surface-subtle}"
    typography: "{typography.label-caps}"
  divider:
    backgroundColor: "{colors.light.hairline}"
    height: 1px
  link:
    textColor: "{colors.light.accent}"
  form-message-success:
    textColor: "{colors.success}"
  form-message-error:
    textColor: "{colors.error}"
  activity-pill-swim:
    textColor: "{colors.activity.swim}"
  activity-pill-cycle:
    textColor: "{colors.activity.cycle}"
  activity-pill-walk:
    textColor: "{colors.activity.walk}"
  page-dark:
    backgroundColor: "{colors.dark.surface}"
    textColor: "{colors.dark.on-surface}"
  stat-card-dark:
    backgroundColor: "{colors.dark.surface-raised}"
    textColor: "{colors.dark.accent}"
  stat-label-dark:
    textColor: "{colors.dark.on-surface-muted}"
  table-header-dark:
    textColor: "{colors.dark.on-surface-subtle}"
  input-dark:
    backgroundColor: "{colors.dark.surface-sunken}"
    textColor: "{colors.dark.on-surface}"
  divider-dark:
    backgroundColor: "{colors.dark.hairline}"
  page-paper:
    backgroundColor: "{colors.neutral}"
```

- **Header:** logo mark (ember rounded square), title, run count; actions on the right as
  secondary buttons, with **Sync Garmin** as the only primary button.
- **Stat cards:** value (ember for the headline figure, ink otherwise), uppercase label below,
  caption below that. Clickable cards show an ember hairline on hover; non-clickable cards don't react.
- **Filter chips:** activity focus (Runs, Swims, Cycling, Walks, All) are pill chips; the active one
  is solid ink with paper text.
- **Data tables:** hairline row dividers, uppercase stone headers, numbers right-aligned, ember
  distance bars at 60% opacity, the best row marked with a ★ in ember.
- **Run detail:** title block, map card, a stat strip (pace in ember), elevation profile in ember,
  km splits as sand tiles (best split ember, faster-than-average teal, HR in heart red).
- Implementation lives in `@runningapp/public/css/run-journal-www.css`, which defines every token
  above as a CSS custom property (`--rj-*`) and swaps the `light` / `dark` groups with
  `prefers-color-scheme`.

## Do's and Don'ts

- **Do** use ember for at most one number per card, and only for the figure the card is about.
- **Do** keep numbers in tabular figures and units in stone, with a space before the unit.
- **Do** use CSS custom properties (`var(--rj-…)`) in pages and scripts; never hard-code hex colours
  in HTML `style=""` attributes or JavaScript strings.
- **Don't** add gradients, glows, drop shadows on cards, or a second accent colour.
- **Don't** use full-bleed coloured bands; content sits in cards inside the centred container.
- **Don't** convey meaning by colour alone: best values also get a ★ or a label.
- **Do** keep WCAG AA contrast (4.5:1) for text in both themes, and visible `:focus-visible` rings
  (2px ember outline).
