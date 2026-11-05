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
| `scss/01-variables.scss` | Screen/container sizes, text scale, line heights, radii, gap steps, spacing |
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
