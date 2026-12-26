# 03 — Design system and accessibility

Every site keeps its **own visual identity** — a palette, a typographic voice,
a mark — while sharing a **common structural system**:
theme toggle, mobile navigation, footer chrome, content rhythm, accessible
patterns. The network should feel like one family of instruments, not one
template photocopied twelve times.

Behaviour — navigation, reading, search, interaction, states, mobile and
dark-mode UX — is specified in [10-ux-guidelines.md](10-ux-guidelines.md);
this document sets the visual and accessibility system. Brand identity follows
the site's category ([00](00-site-categories.md)): customer and SDO/community
sites wear their owner's brand; a secret site never wears Ribose's.

The exemplars show the range: `rnpgp.org` is deep-navy and Thunderbird-blue,
`metanorma.org` is a light/lighthouse system with its own token set; both
obey the rules below.

## The shared chrome (MUST on every site)

- Skip link, first focusable element, visually hidden until focused:
  `<a href="#main">Skip to content</a>`.
- Landmarks: `<header>` (banner), `<nav>` (navigation), `<main id="main">`,
  `<footer>` (contentinfo).
- Theme toggle control — a real `<button>`; label/id mentions theme or dark
  mode; reflects state (`aria-pressed` or labelled state); persists the
  choice in `localStorage` under a site-specific key (e.g. `eikogram-theme`);
  initial preference honours `prefers-color-scheme`; no flash of the wrong
  theme (inline pre-paint script).
- Mobile navigation control — a real control (`<button aria-expanded
  aria-controls>` or `<details><summary>`) labelled "Menu"/"navigation";
  Escape closes it; focus returns to the trigger; links reachable without
  horizontal scrolling; visible at narrow widths.
- Footer with the mandatory attribution/copyright/licence/legal/GitHub block
  (see [01](01-information-architecture.md)).
- All pages render legibly **without JavaScript** (content is static HTML;
  islands only enhance).
- A visually hidden-but-accessible heading structure and a single `<h1>` per
  page.

## Colour

- Define **semantic tokens** rather than raw colours in markup: `background`,
  `surface`, `text`, `muted text`, `border`, `accent`, `focus`, `success`,
  `warning`, `danger`. Use CSS custom properties, one set per theme.
- Every theme has a complete token set: **light and dark are peers**, not an
  inverted afterthought. Any content legible in light must be legible in
  dark and vice versa (text contrast ≥ 4.5:1 for body, ≥ 3:1 for large text
  and UI boundaries).
- Do not encode meaning in colour alone (add icons, text, or labels).
- Accent colour is used with restraint: links, primary actions, active state.
- Avoid the generic AI-design defaults unless the product's own identity
  calls for them; the palette should come from the product's subject matter
  (e.g. a drawing-super-model uses ink and line; a backup engine uses depth
  and slabs).
- Provide a `theme-color` `<meta>` per theme where practical.

## Typography

- Pair a characterful display face with a readable text face and a mono face
  for code/specimens. Apply a clear type scale (e.g. 1.25–1.333 ratio) with
  intentional line-height (1.5–1.7 for body, tighter for display).
- **Self-host fonts** via `@fontsource` or bundled WOFF2 files for privacy and
  performance; avoid third-party font CDNs that track users. If a CDN is
  used, document it in the privacy policy.
- Limit weights and subsets — one or two weights per face where possible;
  declare `font-display: swap`.
- Code blocks use the mono face, have a labelled language where the renderer
  supports it, and horizontal scroll rather than wrapping or overflowing.
- Headings are sentence case; sizes are responsive (fluid `clamp()` or
  breakpoints), no text below 14px for body copy.
- Measure: body text lines target 55–75 characters (max-width ~65ch) even in a
  wide layout.

## Layout and spacing

- A consistent container: `max-width` ~72–90rem (e.g. 1152–1440px) with
  horizontal padding (≥ 1.5rem) and a clear grid.
- Spacing on a 4/8px scale; section padding is generous and consistent
  (e.g. 3–5rem vertical).
- The hero is above the fold at common viewports and expresses the thesis
  (see [02](02-content-and-editorial.md)).
- Responsive breakpoints: the site MUST work at 320px wide and zoomed to
  200%; content reflows without horizontal scroll; tap targets ≥ 44×44 CSS px
  where practical (minimum 24×24 per WCAG 2.2 AA).
- Cards, grids and tables collapse gracefully on small screens (tables need a
  scroll container or a stacked representation).
- Avoid fixed-height text containers that clip translated or zoomed text.
- Print styles optional, but a page MUST print legibly (no content hidden only
  behind dark backgrounds).

## Components

Minimum shared patterns; each site styles them in its own tokens:

- **Link** — underlined or otherwise distinguishable without colour alone;
  consistent `:hover` and `:focus-visible` states.
- **Button** — primary/secondary/ghost; real `<button>` or `<a>` with a clear
  label; disabled state.
- **Card** — title, description, link; used for posts, projects, flavours.
- **Badge/tag** — small text label; colour + text, never colour-only.
- **Code block** — mono, background surface, scrollable, copy button
  optional.
- **Callout/note** — info/warn with an icon and text.
- **Table** — header row, zebra optional, scrollable container on mobile.
- **Breadcrumbs** — on deep docs pages (optional but recommended).
- **Page hero/header** — eyebrow (small label) + title + lede; consistent
  across interior pages.

## Motion

- Motion must serve the content (reveal, focus, demonstrate the model).
- Respect `prefers-reduced-motion: reduce`: disable or replace non-essential
  animation; never gate understanding on animation.
- No auto-playing video or audio; no aggressive parallax; no content that
  moves on its own faster than 5s loops without a pause control (WCAG 2.2.2).
- Page transitions (Astro `ClientRouter`) are allowed if focus and scroll
  restoration are handled and fall back cleanly.

## Accessibility — target WCAG 2.2 AA

- **Keyboard**: every interactive element reachable and operable by keyboard;
  visible `:focus-visible` indicator (never `outline: none` without a
  replacement); logical tab order; no keyboard traps.
- **Semantics**: landmarks (`header`, `nav`, `main`, `footer`), heading
  hierarchy, lists for lists, `<button>` for actions and `<a>` for navigation,
  labelled controls.
- **Contrast**: 4.5:1 text, 3:1 large text and non-text UI (WCAG 1.4.3 /
  1.4.11).
- **Zoom / reflow**: usable at 200% zoom and 320px width without loss.
- **Forms** (if any): programmatic labels, error identification, instructions
  not tied to errors alone.
- **Motion**: reduced-motion respected, no flashing (>3 per second).
- **Media**: captions for video, transcripts where speech is meaningful, alt
  text for images.
- **Language**: `<html lang="en">` and `lang` on foreign-language passages.
- **Target size**: interactive targets ≥ 24×24 CSS px (WCAG 2.2 AA 2.5.8).
- **Status messages** announced (aria-live) where dynamic.
- **Test**: automated axe/Lighthouse check in CI is SHOULD; manual keyboard +
  screen-reader spot check per release is MUST for new pages.

`site-conformance-check.mjs` mechanically verifies the presence of the skip
link, theme toggle, mobile nav control and footer blocks. That is the floor,
not the ceiling: the manual checks above are still required.

## Images and brand assets

- Keep light and dark variants of the logo/symbol where the mark is
  contrast-sensitive (`symbol.svg` / `symbol-dark.svg`).
- Provide a favicon (`/favicon.svg` plus PNG 192/512 or `manifest.webmanifest`
  where the site has an app-like icon), an apple-touch-icon and a default
  Open Graph image (1200×630).
- Every content image has meaningful alt text; decorative images `alt=""`.
- Prefer SVG for line art/diagrams; raster images are optimised (e.g.
  `sharp`/Astro image optimisation).
- Don't reuse another product's mark or palette as your own.

## Implementation notes for Tailwind 4 sites

- Declare tokens under `@theme` (e.g. `--color-*`, `--font-*`) and override
  them for the dark/light selector (`html.light` or `.dark`), rather than
  scattering raw hex values across components.
- Both themes should be selectable via a root class/attribute
  (`data-theme="light"`, `html.dark`, `html.light` — the site chooses one).
- Build the primitive components against the tokens so a future rebrand is a
  token change, not a code change.
