# 04 — Technical foundation

The stack, repository layout, machine-readable surfaces (SEO, feeds, search),
security and performance baseline for every Ribose product site.

## Stack

The network's uniform stack (checked by `scripts/stack-versions-check.mjs` in
`riboseinc/www.ribose.com`):

| Component | Target |
| --- | --- |
| Astro | ^7.4.14 (static output) |
| Vite | ^8.4 |
| Tailwind CSS | ^4.3.5 with `@tailwindcss/vite` |
| Vue | ^3.5.47 — **islands only** |
| Node.js | 22+ (CI: 24 where the workflow uses `withastro/action@v6`) |
| npm | lockfile committed (`package-lock.json`), `npm ci` in CI |

- **Astro** is the site framework: content in pages/collections, static
  output, `@astrojs/sitemap` for the sitemap, `@astrojs/vue` for islands.
- **Tailwind 4** with semantic tokens in one stylesheet (`src/styles/global.css`);
  component-specific CSS is allowed but the token layer is mandatory.
- **Vue** is for interactivity only (header, theme toggle, search dialog,
  playgrounds); never for primary content, which must be static HTML.
- **No client-side router for content**; `ClientRouter` (view transitions) is
  optional and must not break normal links.
- **Dependencies pinned** in `package-lock.json`; Renovate/dependabot may
  propose bumps; keep the stack targets aligned across the network.
- A site MAY use a different content pipeline (AsciiDoc → HTML, Ruby/Rust
  helpers, etc. — as Metanorma does) as long as the outputs below are
  fulfilled and the build is reproducible. Document the pipeline in the
  site's README.

## Repository layout

A new site starts from `riboseinc/site-template`. Conventions:

```
.github/workflows/{deploy.yml,ci.yml,links.yml}   build, conformance, link check, notify-hub
public/                                           static assets, favicon, CNAME, robots.txt, manifest
scripts/emit-newsml.mjs                           NewsML-G2 emission (build step)
scripts/site-conformance-check.mjs                network baseline checker
spoke.yaml                                        NewsML-G2 spoke configuration
src/pages/                                        routes (index, about, privacy, terms, 404, blog/, docs/, ...)
src/layouts/                                      BaseLayout / page layouts
src/components/                                   shared components
src/content/  or  src/pages/blog/                 posts (content collection or page-per-post)
src/styles/global.css                             design tokens + base styles
astro.config.mjs  package.json  tsconfig.json  .gitignore  README.md
```

- `README.md` states what the site is, how to run it (`npm ci`,
  `npm run dev`, `npm run build`, `npm run check:conformance`), and any
  non-obvious choices (trailing slash, content pipeline).
- `public/CNAME` carries the production domain (single line, e.g.
  `www.example.org`).
- `public/robots.txt` (or a `robots.txt.ts` endpoint) points to the sitemap.
- `spoke.yaml` is the single source of truth for the site's wire identity (see
  [05](05-newsml-and-news-network.md)).
- `.gitignore` excludes `dist/`, `node_modules/`, `.astro/`, caches.
- No secrets, tokens, or credentials in the repository, ever.

## Content model

- Posts live in **one** source directory. The news index, the RSS feed, and
  the NewsML-G2 feed MUST all be derived from that single source.
- Markdown with frontmatter is the default (Astro content collections); AsciiDoc
  is allowed when the site has a content pipeline that converts it at build.
- Frontmatter fields: `title`, `date`/`pubDate`, `description`/`excerpt`,
  `author`/`authors`, optional `tags`/`categories`, optional `draft`
  (`draft: true` posts are excluded from index, feeds and pages).
- Post slugs are `YYYY-MM-DD-slug`; a post's date is the URL date.
- Content is validated at build (schema/zod or the build's own validation);
  invalid or missing required fields fail the build, never render empty.

## SEO and metadata (MUST per page)

- `<title>` — unique, page-specific; optionally suffixed with the product
  name.
- `<meta name="description">` — unique, 1–2 sentences.
- `<link rel="canonical">` — absolute, self-referencing for indexable pages;
  **absent** on the 404 page, which also carries `<meta name="robots"
  content="noindex">`.
- `<html lang="en">` (or the edition's language).
- Open Graph: `og:site_name`, `og:title`, `og:description`, `og:url`,
  `og:type` (`website` or `article`), `og:image` with a default 1200×630 image.
- Twitter card (`summary_large_image` or `summary`) mirroring OG.
- `rel="alternate" type="application/rss+xml"` pointing at `/rss.xml`.
- Favicon set: `/favicon.svg` at minimum; PNG 192 and 512 or
  `manifest.webmanifest` recommended.
- `<link rel="sitemap" href="/sitemap-index.xml">`.
- **Structured data (JSON-LD)**:
  - Home: `Organization` (name, url, logo, sameAs with GitHub/social) or
    `WebSite`.
  - Posts: `BlogPosting` (headline, description, datePublished, author,
    publisher, mainEntityOfPage, image where available) and `BreadcrumbList`
    for deep pages.
  - Products/docs where meaningful: `SoftwareApplication` /
    `SoftwareSourceCode` is encouraged.
- **Sitemap**: generated (`@astrojs/sitemap`), excludes 404 and redirect stubs;
  includes every public page.
- **Robots**: `User-agent: *` / `Allow: /` + `Sitemap: https://…/sitemap-index.xml`.
- **OG image**: sites SHOULD provide a static default `/og.png` (1200×630);
  generating per-post/blog cards (as Metanorma does) is Tier 3.
- **Canonical host**: pick `https://www.…` and redirect the apex/host variants.

## Feeds

| Feed | Path | Level | Notes |
| --- | --- | --- | --- |
| RSS 2.0 / Atom | `/rss.xml` | SHOULD | Generated with `@astrojs/rss` from the same post source; full descriptions. |
| ninjs JSON | `/news-data/feed.json` (optional) | MAY | Generated if the site wants a JSON feed; the network hub's own feed is at `/news-data/feed.json`. |
| NewsML-G2 | `/news-data/newsml.xml` (+ article packages) | MUST | See [05](05-newsml-and-news-network.md). |

- Feeds are public indexes, linked from the news index as **icon + name**
  (see [01](01-information-architecture.md)). Never write prose explaining
  what a feed is for.
- Feed output is deterministic: same input commit → same bytes.
- Feed entries carry the post's canonical URL, title, description, date, and
  author; relative/absolute URL correctness is checked.

## Search

- SHOULD: client-side full-text search over the site's pages via
  [pagefind](https://pagefind.app/) (`pagefind --site dist` after build), with
  a search control in the header and a `/search/` or dialog UI.
- Search indexing should exclude duplicate/redirect pages.
- No server-side search, no external search SaaS.

## Security

- **No secrets in the repository**: no tokens, keys, or credentials; workflow
  secrets are referenced via `${{ secrets.NAME }}` only.
- **Least-privilege workflows**: `permissions: contents: read` default; Pages
  jobs get `pages: write` + `id-token: write`; notify jobs get `permissions: {}`.
- **Pin actions to a major version** (`actions/checkout@v6`,
  `actions/setup-node@v6`, `actions/deploy-pages@v5`,
  `withastro/action@v6`); no unpinned `@main`.
- External links with `target="_blank"` carry `rel="noopener noreferrer"`
  (Astro adds it automatically; verify in HTML).
- No `eval`, no `dangerouslySetInnerHTML`/`innerHTML` with untrusted input;
  Markdown HTML is sanitised or produced from the site's own content.
- Dependency hygiene: lockfile committed; Dependabot/Renovate enabled;
  CodeQL scanning is encouraged on public repos.
- No third-party analytics, tracking pixels, ad networks or social share
  embeds that load remote scripts of unknown provenance. A privacy-respecting
  analytics choice requires a privacy-policy update and the owner's decision.
- CSP/security headers are managed at the host (GitHub Pages is limited);
  where a CDN/proxy exists, set `X-Content-Type-Options`, `Referrer-Policy`,
  and a sane CSP.

## Performance and quality budgets

- Static HTML first; JS islands loaded only where needed (`client:visible`
  preferred over `client:load`).
- Target Core Web Vitals (mobile): LCP ≤ 2.5 s, CLS ≤ 0.1, INP ≤ 200 ms on
  a typical page under a throttled profile.
- Images have dimensions (avoid layout shift), lazy-load below the fold (the
  hero stays eager), and are optimised (WebP/AVIF or SVG).
- Fonts preloaded only for the critical face(s); no font chain blocking render.
- No render-blocking third-party scripts.
- The build completes in CI in a few minutes; if content fetching at build
  (vendoring upstream docs etc.) can fail, it must fail gracefully or use a
  cache — never silently publish an empty page.
- The site works with JavaScript disabled for reading content.

## Tests and checks in the repository

- `npm run build` — produces `dist/` and the feeds; fails on content errors.
- `npm run check:conformance` — the network baseline checker (16 checks, see
  [07](07-conformance-checklist.md)).
- `news-quality-check` — the newsworthiness gate from
  [09-news-editorial-policy.md](09-news-editorial-policy.md): title rules,
  length floors, release rate, canonical resolution and duplicates, run on the
  built site and the emitted feed.
- Unit tests (vitest or the site's runner) for non-trivial build logic:
  emission scripts (NewsML), content loaders, date/slug formatting — see
  `test/emit-newsml.spec.ts` in the eikogram/eikopixel repositories.
- Link checking on PR/push (lychee workflow + `.lycheeignore`; or
  `scripts/check-links.mjs`).
- `astro check` / `eslint` if configured (SHOULD).

## Repo hygiene

- Conventional commit prefixes (`feat:`, `fix:`, `docs:`, `chore:`) where the
  project uses them.
- Branch protection style flow: changes through PRs; PRs must pass build +
  conformance + tests before merge; the owner merges.
- No generated output (`dist/`, `node_modules/`) committed.
- No stray worktrees or temp files in the repo.
- README is current: quick start, scripts, deployment, project links.
- LICENSE (or per-repo licences noted in README) is present and matches the
  licence stated on the site.
