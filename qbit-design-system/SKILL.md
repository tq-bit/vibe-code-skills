---
name: qbit-design-system
description: Load when styling, theming, or building a UI, site, or theme in Tobias Quante's personal design language (tobi.q-bit.me / blog.q-bit.me / the candidus Ghost theme). Provides the complete extracted design system as portable SCSS files - RGB-triplet color tokens with a dark default and light/midnight variants, glass surfaces, blue-to-purple gradient CTAs, tag pills with shine sweep, toolbars, navbars, footers, cards, inputs, alerts, dropdowns, animated gradient text, and the moving-lines canvas background as SCSS + TypeScript.
---

# qbit Design System

The shared design language of the portfolio (tobi.q-bit.me) and the blog
(blog.q-bit.me, candidus Ghost theme). This skill ships the system as
drop-in SCSS files plus the animated background plugin.

## Files

| File | Contents |
|---|---|
| `scss/01-variables.scss` | Screen/container sizes, text scale, line heights, radii, spacing scale (4px grid), layout tokens, motion tokens |
| `scss/02-themes.scss` | RGB-triplet color tokens (dark default, light, midnight), theme mixins |
| `scss/03-fonts.scss` | Font family tokens |
| `scss/04-mixins.scss` | Surfaces, buttons, tag pills, gradient text/underline, cards, bars, inputs |
| `scss/05-base.scss` | Glow body background, scrollbar, selection, heading scale, blockquote, links |
| `scss/06-components.scss` | Navbar, sidebar, footer, toolbars, cards, tags, inputs, alerts, dropdowns, progress bar, social icons |
| `scss/07-flow-background.scss` | The moving-lines background container |
| `ts/FlowBackground.ts` | Canvas plugin: drifting nodes, integration edges, comet pulses, click-to-connect |

## Integration

1. Copy `scss/` into the project and import in order
   (`01` through `07`). `01-04` are dependencies of the rest.
2. Fonts: load `@fontsource/inter` (300-700) and
   `@fontsource/space-grotesk` (400/500/700); body is Inter, headings are
   Space Grotesk with `-0.02em` tracking.
3. Theme classes: the root element carries `light-theme` or `dark-theme`.
   Dark is the DEFAULT - `:root` without a class is dark. Store the user's
   choice (e.g. localStorage) and fall back to dark.
4. Flow background: copy `ts/FlowBackground.ts`, instantiate it once per
   page (`new FlowBackground().init()`), and add its container CSS
   (`07-flow-background.scss`). Clicking empty background space connects
   two new nodes; it pauses on hidden tabs and renders a single static
   frame under `prefers-reduced-motion`.
5. Use the components in `06` as-is, or adapt their declarations to your
   own BEM class names while keeping the values.

## Rules of the system

- Colors are RGB TRIPLETS (`--color-primary: 64, 156, 255`). Always use
  them through `rgb(var(--token))` or `rgba(var(--token), a)`.
- Surfaces are glass: `--card-background` + `backdrop-filter: blur()`,
  a 1px `rgba(var(--color-primary), 0.16)` border, and a large soft shadow.
- CTAs are 135deg `primary -> secondary` gradient pills with an accent
  glow shadow; muted buttons are bordered, transparent, primary-tinted
  on hover.
- Emphasis text uses the animated gradient (see `@mixin featured-text`);
  links get the gradient underline that expands on hover.
- Dark-first: the dark palette is the canonical look.

## Layout rules

- An app shell fills the viewport: sidebar 240-280px (`$app-sidebar-width` =
  256px), fluid content with 24-32px page padding (`$app-page-padding`),
  capped at 1600px (`$app-content-max`) on very wide screens. Top bar 56-64px
  (`$app-topbar-height`).
- Navigation is the densest part of an app: rows 32-36px (`$app-row-compact` /
  `$app-row`), gap 2-4px (`$app-nav-gap`), icons in one column, labels on one
  line. A section label sits 24px above and 8px below its own items
  (`$app-section-above` / `$app-section-below`) — closer to its items than to
  the section above.
- One primary action and at most one secondary per view; navigation stays
  quiet. Compose the first screen as a whole — no dead empty band. On small
  screens everything stacks in reading order; no text below 11px.

## Spacing (gap) rules

- Everything sits on the 4px grid — `$spacing-scale`: 4, 8, 12, 16, 20, 24, 32,
  40, 48, 64, 80, 96, 128px (`$spacing-base` = 4px).
- Same thing, same size: one height and one gap per list, one padding per
  card row. Space shows grouping — smaller inside a group than between
  groups. 2px nudges only inside small controls; replace one-off arbitrary
  values (`mt-[13px]`, `py-[11px]`) with steps from the scale.

## Motion rules

- One easing curve for everything (`$ease-standard`) and three duration
  roles: `$duration-feedback` for hover/press/toggles, `$duration-menu` for
  menus/popovers/tooltips, `$duration-enter` for entrances and sheets.
- Entering elements fade and rise 6-12px (`$rise-distance`); at most one
  entrance on load, with a small stagger (`$stagger-step`, 40-60ms, max 6
  items). Pressing scales down tiny (`$press-scale`).
- Transition only `color`, `background-color`, `border-color`, `opacity` and
  `transform` — never width, height, top, left or margins.
- No looping animation on non-live elements; the moving-lines flow
  background and live status dots are the sanctioned exceptions.
  `prefers-reduced-motion` renders the flow background as a static frame.

## Gotchas

- Do NOT set the `color-scheme` CSS property on the page root. Chrome
  paints same-origin `srcdoc` iframes (Ghost's portal/search/comments,
  and similar embeds) with an opaque white canvas when the parent
  declares a color scheme. Style such embeds by injecting into their
  same-origin document instead.
- Collapsible drawers collapse via `max-height: 0` - an element at zero
  height still paints borders and shadows. Hide them with
  `visibility: hidden` and restore visibility only in the open state
  (see the `.dropdown` component).
- Focus outlines use `:focus-visible`, never `:focus` - programmatic
  focus (e.g. focusing the first menu item) would otherwise look like a
  permanent selection.
