# 10 — UX guidelines

UX is how the structure behaves for a person. The design system ([03](03-design-and-accessibility.md)) sets the tokens; this document sets the behaviour: how a reader moves, reads, finds, and recovers on every Ribose site, whatever its category.

Reference points: www.rnpgp.org (header with search and theme, software/docs/specs hubs, in-page TOC) and www.metanorma.org (mega-menu navigation, docs sidebars driven by the directory tree, pagination, mobile menu, search dialog). Both are calm, fast, text-first sites where nothing moves unless it helps.

## Principles

1. **Content first.** A reader came for the words, the model, the code. Chrome is quiet; the page's thesis is loud.
2. **Calm and fast.** No motion without purpose, no blocking scripts, no cookie banners (there are no trackers to consent to), no pop-overs.
3. **Predictable.** The same action looks the same on every page and every site in its category; the nav, the footer, the search and the theme toggle are where a reader left them.
4. **Honest states.** Empty, loading, error and not-found states say what happened and what to do next; nothing spins forever or fails silently.
5. **Keyboard and screen-reader first.** If it works without a mouse it works for everyone.

## Navigation and wayfinding

- **Header**: logo → home; 4–6 top-level items; active item marked (`aria-current`); theme toggle; search control; GitHub link; mobile menu toggle under the breakpoint.
- **Mega-menus** (flagship sites): open on hover *and* focus-within; Escape closes; the trigger is a real link to the hub page so keyboard users are never trapped in a panel.
- **Breadcrumbs** on docs and deep pages (`Home › Docs › Topic › Page`), rendered as text, with the current page as the last, non-linked crumb.
- **Section identity**: every interior page has an eyebrow (small label naming the section) and a title, so a reader always knows which hub they are in.
- **Prev/next** at the end of docs pages and posts; "Back to all news" on a post; "Edit this page" on docs where the source is on GitHub.
- **Footer** as a second navigation: grouped columns (Product / Docs / Community / Resources), the mandatory legal row, and the category's attribution line (see [00](00-site-categories.md)).
- **No dead ends**: every page links back to its parent hub and to home; a page reached from search alone must still make sense.

## Home page UX

- The first viewport states what the product is, for whom, and the primary action; a concrete artifact (code, sample, diagram, live demo) sits in or right below the hero.
- Primary actions are verbs: "Get started", "Install", "Read the docs"; secondary actions are quiet.
- Sections are scannable: eyebrow + heading + one paragraph + evidence; cards link whole-surface with a single focusable anchor.
- The latest news (3–4) and the status/maturity statement are visible without scrolling past the fold on desktop; on mobile they follow the hero.

## Reading experience

- Body measure 55–75 characters; line-height 1.6–1.75; font sizes fluid; no text under 14px for body copy.
- A right-hand **table of contents** on pages longer than ~3 screens (docs, long posts), with the current section highlighted (`aria-current` or visual state), collapsible on mobile.
- Headings are anchorable (`#slug`), and a heading's anchor is copyable on hover/focus.
- Code blocks: language label, horizontal scroll, copy button with a visible "Copied" state; tabbed examples only when the tabs are true equivalents (Ruby/Rust/TypeScript), with the tab state remembered per page.
- Links are distinguishable without colour; external links do not surprise (new tabs only when necessary, with `rel="noopener"`).
- Images have dimensions (no layout shift); figures carry captions; diagrams have a text description.
- Long pages respect `prefers-reduced-motion`; no infinite scroll for content a reader may want to finish.

## Search UX

- Search is available from the header on every page (button with a shortcut hint such as `⌘K` / `Ctrl K`), works without a server (pagefind), and opens a dialog or page with a visible input and results grouped by section where useful.
- Results show the title, a snippet with the match highlighted, and the section; keyboard navigation moves through results; Escape closes and returns focus to the trigger.
- Empty query shows nothing until typing; no results says so and suggests the docs hub or the GitHub repository; nothing is case-sensitive by default.
- Search excludes redirect pages, 404 and legal pages from the index.

## Interactive patterns

- **Theme toggle**: a real button; label and pressed state; persists per site; no flash of the wrong theme; respects the system preference until the reader chooses.
- **Copy button**: copies the exact text; announces "Copied" via text change and `aria-live`; reverts after ~2 s.
- **Tabs**: a real tablist (`role="tablist"`, `aria-selected`, arrow-key navigation), never colour-only; content panels are real elements, not hidden by CSS alone.
- **Filters / grids** (project registers, syntax matrices): controls are labelled; the result count is announced; an empty filter state says how to reset.
- **Forms** (feedback, security reports): labels for every field, instructions before the field, errors identified in text and linked to the field, the submit button names the action ("Send report"), success and failure states are explicit.
- **Playgrounds / live demos**: render a default example without interaction, degrade to a static sample without JavaScript or WebAssembly, and never block the rest of the page.

## States

- **Empty**: say what is absent and what to do ("No results for 'xyz'. Try the docs or search the repository.").
- **Loading**: skeletons or a static default; never a blank area; never indefinite.
- **Error**: what failed, why if known, what to do next; no stack traces.
- **Not found (404)**: noindex, no canonical; says the address does not exist; links to home and the main hubs; decorated in the site's voice.
- **Offline / no-JS**: content remains readable; interactive islands show their server-rendered default.

## Performance as UX

- Static HTML for all content; islands only where interaction needs them (`client:visible` over `client:load` where possible).
- Fonts self-hosted and preloaded for the critical face only; `font-display: swap`.
- No layout shift (CLS ≤ 0.1), fast largest content (LCP ≤ 2.5 s on mobile), responsive input (INP ≤ 200 ms).
- Images optimised and lazy below the fold; the hero eager.
- Page transitions (if enabled) preserve focus and scroll, and fall back to normal navigation.

## Mobile and touch

- Navigation collapses under the breakpoint into a menu controlled by a real button (`aria-expanded`, `aria-controls`); Escape closes; focus returns to the toggle; links are at least 24×24 px targets (44 px preferred).
- No horizontal scroll at 320 px; tables get a scroll container or a stacked layout; code scrolls inside its block.
- Tap targets do not sit within 8 px of a competing target; sticky headers never cover anchor targets (use `scroll-margin-top`).

## Dark mode as UX

- Both themes are complete: every token has a light and a dark value; contrast holds in both (see [03](03-design-and-accessibility.md)).
- Logos and diagrams switch variant with the theme; no inverted images or illegible marks.
- The reader's choice is respected across pages and visits, and across tabs where the platform allows it.

## Microcopy and content design

- Controls name their action ("Copy", "Toggle color theme", "Open menu"); the label before and the result after use the same verb ("Copy" → "Copied").
- Messages are in the site's voice, specific and calm; errors do not apologise or blame.
- Link text describes the destination; no "click here" or bare URLs.
- Dates in the UI use one format consistently (ISO in metadata and URLs; long form in prose if the site chooses).
- Empty and error copy offers the next step, not just the problem.

## Privacy UX

- No cookie banners, consent walls or trackers: the sites collect nothing. The privacy page states this and names the one `localStorage` key the theme uses.
- No third-party embeds that load remote scripts (social buttons, chat widgets, analytics); links out to social instead.
- External links and package-registry links are plain links; the reader leaves knowingly.

## Print and export

- Articles and docs print legibly: nav, toggles and footers collapse; links keep their text; code wraps rather than clips.
- Where a PDF matters (specs), the PDF is a real artifact linked from the page, not a print-stylesheet afterthought.

## Internationalisation UX

- `lang` is set on every page and on foreign-language passages; localized editions have their own `lang`, `hreflang` links, and navigation entry.
- Layouts tolerate longer strings (German, French) and non-Latin scripts (CJK line breaking, `word-break` settings, vertical writing where the product needs it).
- Search works per language edition; the reader can switch editions without losing their place.

## What not to do

- No carousels, autoplaying media, parallax hero sections, scroll-jacking, or entry animations that delay content.
- No modal newsletters, "accept cookies" dialogs, or interstitials.
- No hover-only affordances on touch devices; no colour-only state.
- No icons without labels where the meaning is not universal; no unlabeled icon buttons.
- No JS-dependent primary navigation or content.
- No feed plumbing or hub mechanics in user-facing copy — feed links are icon + name.

## Review

A UX review per new page or feature checks: first-viewport thesis, keyboard pass (Tab/Escape/Enter), both themes, 320 px width, 200 % zoom, reduced motion, empty/error states, search behaviour, and the reading measure. Record evidence (screenshots or steps) in the PR, not assertions.
