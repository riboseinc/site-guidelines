# 01 — Information architecture

This document defines the **map of a Ribose product site**: the pages every
site must have, what each page contains, how they are reached, and how the
navigation and footer are arranged.

A reader should be able to move from any entry point (search result, hub card,
GitHub README, direct link) to: what the product is → how to use it → where it
came from → what is new → the legal text. Every product site is a small
library; the rules below keep its catalogue consistent across the network.

## Site identity and URLs

- **Canonical domain** — one production origin per site, HTTPS, `www.`-prefixed
  when the apex redirects to it (for example `https://www.rnpgp.org`). The apex
  and `www.` must both resolve; one is canonical and the other redirects.
- **Repository** — `<org>/<org>.github.io` for GitHub Pages sites, with
  `public/CNAME` holding the custom domain. The repo name and the org are the
  site's identity across the network (`riboseinc/wire` registry, hub chips,
  notify-hub payloads).
- **URL conventions** — lowercase, hyphen-separated (kebab-case). The site
  chooses one trailing-slash policy and applies it everywhere (Astro's
  `trailingSlash: 'never' | 'always'`); internal links must match it so the
  host never 308s an internal link.
- **No URL carries dates except blog posts** (`/blog/YYYY-MM-DD-slug/`).
- **No numeric ids or query parameters in page URLs.**
- **Legacy URLs never 404.** When a URL changes, add a redirect (Astro
  `redirects` map in `astro.config.mjs`) and keep it.

## The page set

### Required — every tier

Every Ribose product site MUST have the following routes serving real content.

| Route | Page | Minimum contents |
| --- | --- | --- |
| `/` | Home | Hero naming the product and one-sentence description; primary calls to action (get started, docs, install); evidence of what the product does (features, examples, model diagram); latest news; link to About and GitHub. See "Home page" below. |
| `/about/` | About | What the product is, the problem it addresses, its model/architecture, the name and logo meaning, who develops it (Ribose Inc.), its licence, and how to reach the community. See "About page" below. |
| `/blog/` or `/news/` | News index | Reverse-chronological list of posts: date, title, description/excerpt, author; link to each post and to the RSS/feed icon links. |
| `/blog/<YYYY-MM-DD-slug>/` or `/news/<YYYY-MM-DD-slug>/` | Post page | Article body, date, author(s), description, back link, canonical URL, article JSON-LD. |
| `/privacy/` | Privacy policy | Real policy for this site. See [02-content-and-editorial.md](02-content-and-editorial.md). |
| `/terms/` | Terms of use | Real terms for this site. See [02-content-and-editorial.md](02-content-and-editorial.md). |
| `/404.html` | Not found | Friendly message, link home and to the main hubs, **noindex**, no canonical. A static host serves it for unknown paths with status 404. |
| `/sitemap-index.xml` or `/sitemap.xml` | Sitemap | Generated from the site's pages (e.g. `@astrojs/sitemap`). |
| `/robots.txt` | Robots | Allows crawling and points at the sitemap. |
| `/news-data/newsml.xml` | NewsML-G2 feed | Build-emitted, validated. The machine-readable feed of the site's articles — see [05-newsml-and-news-network.md](05-newsml-and-news-network.md). |

The public-facing news index MUST show the links to the site's feeds (RSS,
nijs/JSON, NewsML-G2) **as icon + name only** (`RSS`, `JSON`, `NewsML-G2`).
Never explain the feed plumbing in prose — no sentence about ingestion, hub
import, or "newsml feed" anywhere in user-facing copy.

### Recommended — Tier 2 and above

| Route | Page | Minimum contents |
| --- | --- | --- |
| `/rss.xml` | RSS feed | Site blog RSS (e.g. `@astrojs/rss`) with full article descriptions/content. Linked as an icon on the news index and in the `<link rel="alternate">` head tag. |
| `/docs/` | Documentation | Getting started, install, quick reference, and (where useful) API/CLI reference. Sub-pages under `/docs/<topic>/` with a sidebar/TOC. Every documentation page has prev/next or section navigation. |
| `/software/` or `/projects/` | Projects register | Every repository, gem, crate, npm package, wheel and binary the project ships: name, role, language/runtime, link to repo and package registry, current version. |
| `/contribute/` | Contribute | How to contribute: where to file issues, the contribution workflow, CLA or licensing expectations, code of conduct link, developer setup. |
| `/changelog/` | Changelog | Or release-notes posts on the blog; every released version is discoverable. |
| `/search/` | Search | Client-side site search (pagefind). A search control in the header is preferred over a separate page. |

### Optional — Tier 3 and product-dependent

| Route | Page | When |
| --- | --- | --- |
| `/specs/` | Specifications | When the project has published specifications, data models, or drafts (RNP, Metanorma). |
| `/advisories/` | Security advisories | When the product has a security surface (libraries, parsers, crypto tools): advisory per incident with id/CVE/affected versions/fix. |
| `/learn/`, `/get-started/`, `/install/` | Tutorials / onboarding | Large products with more than one onboarding path (Metanorma). |
| `/develop/` | Developer docs | Contributor or integrator documentation distinct from user docs. |
| `/feedback/` | Feedback and security report | Products with an interested public and a report channel (RNP). |
| `/openpgp-keys/` or equivalent trust page | Signing keys | Products that publish release signatures. |
| `/flavors/`, `/software/`, `/author/` etc. | Domain catalogues | Flagship ecosystems whose content has natural sub-catalogues. |

A Tier 2/3 page is present **or** the site README states why not. A product
that ships an installable artifact at Tier 1 is expected to reach Tier 2 when
it ships, since the docs and register are what makes it usable.

## Page templates

### Home page (`/`)

A home page is a **thesis**: the first viewport must say what the product is,
for whom, and why it exists — in words and in something characteristic of the
product's world (an example, a live snippet, a diagram, the model).

MUST contain:

1. `<h1>` with the product name or a one-sentence claim.
2. A one-to-three sentence description of the product (plain language).
3. Primary calls to action: at least one of Get started / Install / Docs, and
   one of the repository / news links.
4. A real example or demonstration of the product (code, sample output, a
   rendered artifact, an architecture diagram) — not only marketing prose.
5. Links to the main hubs: About, News, Docs/Projects where present.
6. The latest 3–4 news posts (title, date, link) where the site has posts.
7. The shared chrome (header, footer, theme toggle, mobile nav, skip link).

SHOULD contain: a product-register summary (sibling packages), a statement of
status/maturity, and an invitation to the community (GitHub, contribute).

### About page (`/about/`)

The About page is where a reader decides whether the project is real and
trustworthy. Exemplars (Metanorma, moxml) give large weight to the name and
the mark; follow that.

MUST contain:

1. **What the product is** — one paragraph a newcomer can repeat.
2. **The problem** — what is broken or missing without it.
3. **The model / how it works** — the core idea in prose (the architecture in
   brief), with a diagram or list where useful.
4. **Name and logo** — what the name means and what the mark represents (this
   is a Ribose convention; see `metanorma.org/about/` and the moxml About
   page for the standard of depth).
5. **Who builds it** — per category: network sites say "developed by Ribose
   Inc." with a link to <https://www.ribose.com> and name the open-source
   community if applicable; customer sites name the customer as the operator
   and Ribose only as the agreement allows; SDO/community sites name the SDO
   or community and may list Ribose as a contributor; secret sites name only
   their own owner and never mention Ribose.
6. **Licence** — the software licence(s) and where they are declared; the site
   content licence for prose (CC BY 4.0).
7. **Where to find the code** — the GitHub organisation/repo links.
8. **Status** — where the project is: released, early, experimental, roadmap.
   Honest, dated where possible.
9. Links onward to docs, projects, and news.

SHOULD contain: governance (how decisions are made), partners/standards
bodies, acknowledgements, a timeline/history, and contact channel.

### News index (`/blog/` or `/news/`)

MUST contain:

- Page title and a one-line description of what is posted here.
- Every post in reverse-chronological order: date (ISO 8601, visible), title
  as a link, description/excerpt, author where known.
- The feed links, rendered as **icon + name**: `RSS`, and where the site
  publishes them, `JSON` (ninjs) and `NewsML-G2`. Example markup:

  ```html
  <a href="/rss.xml">[rss icon] RSS</a>
  <a href="/news-data/feed.json">[json icon] JSON</a>
  <a href="/news-data/newsml.xml">[newsml icon] NewsML-G2</a>
  ```

  No paragraph explaining what these are.
- `<link rel="alternate" type="application/rss+xml" href="/rss.xml">` in the
  document head.

SHOULD contain: tag/category filtering, pagination when more than ~10 posts,
and a search box.

### Post page (`/blog/YYYY-MM-DD-slug/`)

MUST contain:

- One `<h1>` (the post title); the body never repeats the title as a heading.
- Visible publication date (`<time datetime="YYYY-MM-DD">`) and author(s).
- The article body: headings in a strict hierarchy, code blocks with a
  language label, images with alt text, links with descriptive text.
- A back link to the news index.
- `<title>`, description meta, canonical URL, Open Graph tags
  (`og:type=article`), `BlogPosting` JSON-LD, and publication date meta.
- Previous/next post links where the collection allows.
- RSS/OG-consistent author and date; stable canonical slug.
- A dated correction note where a published post is materially corrected.

MUST NOT contain: placeholder text, empty sections, "coming soon" pages
published as posts, or sales copy without substance. A stub post is a defect:
a post is either a real article (see [02](02-content-and-editorial.md)) or it
does not ship.

### Privacy and Terms (`/privacy/`, `/terms/`)

Required; see [02-content-and-editorial.md](02-content-and-editorial.md) for
the content requirements and forbidden template remnants.

### 404 page

- Returns HTTP 404 (static host mapping) and carries `noindex`.
- Says plainly the page was not found; links to home and the top hubs.
- Decorated in the site's own voice (the exemplars make it a small moment of
  personality), never an error stack trace or server default.
- No canonical URL.

## Navigation

### Header

- **Logo/home link** — the site mark links to `/`. Accessible name "Home" or
  the product name.
- **Primary navigation** — 4–6 top-level items, one per main hub. Not more:
  a mega-menu (Metanorma) or a flat row (RNP) both work, but the top level
  stays readable at desktop widths. Typical sets:
  - Small site: `Docs · News · About` (+ `Projects` if Tier 2).
  - Product: `Docs · Software · News · About` (+ `Specs`/`Develop`).
  - Flagship: `Get Started · Docs · Flavors · Developers · Blog`.
- **Active state** — the current section is marked (`aria-current="page"` or
  an equivalent visual state).
- **Theme toggle** — a `<button>` with a label or id mentioning theme/dark
  (`aria-label="Toggle color theme"`, `aria-pressed` or equivalent), switching
  light/dark and persisting the choice.
- **Search control** — SHOULD: pagefind-backed search; a header button or
  dialog is preferred over a bare `/search/` page.
- **GitHub/source link** — a link to the repository or org, in the header or
  footer (MUST be present somewhere on every page; header or footer).
- **Mobile nav** — below the breakpoint, a toggle (`<button>` or `<details>`
  with `aria-label` mentioning "Menu"/"navigation", `aria-expanded` and
  `aria-controls`) opens the navigation; Escape closes it; it is keyboard
  operable; links are reachable without horizontal scrolling.
- **Skip link** — the first focusable element on every page:
  `<a href="#main">Skip to content</a>`, visually hidden until focused.
- **Header must not depend on JavaScript to be understandable**; no
  client-side-only navigation or auth.

### Footer

The footer is the shared chrome. It MUST contain, on every page:

1. **Attribution** — per the site's category
   ([00](00-site-categories.md)):
   - **Network**: the phrase **"An open source project of Ribose"** with a
     link to <https://www.ribose.com>.
   - **Affiliated by customer**: the customer's name (e.g. "An OIML SMART
     program site"); "maintained by Ribose" only where the customer agreement
     allows.
   - **Affiliated by SDO / community**: the project/community (e.g. "A
     CalConnect community project"); Ribose may be named as a contributor,
     never as owner.
   - **Affiliated but secret**: the site's own identity only. **Never** the
     word "Ribose", a ribose.com link, or a Ribose mark anywhere on the site.
2. **Copyright** — `© {current year} {owner}`: Ribose Group Inc. for network
   sites (e.g. "© 2026 Ribose · example.org · An open source project of
   Ribose" or "Copyright © 2026 Ribose Group Inc. All rights reserved."); the
   customer, the SDO/community, or the site's own owner for the other
   categories.
3. **Content licence link** — a link to the licence the site's content is
   published under (CC BY 4.0 for network sites,
   <https://creativecommons.org/licenses/by/4.0/>), described in the text.
4. **Legal links** — `/privacy/` and `/terms/` (or the equivalent labels
   "Privacy Policy", "Terms of Service").
5. **GitHub link** — to the organisation or repository that owns the site
   (header or footer).
6. **Site identity** — the site's name, mark, and one-line tagline.

The machine conformance check looks for the network wording ("An open source
project of Ribose", "© year Ribose") and is run in full only for network sites;
for the other categories the owner's equivalent attribution and copyright are
required by review (see [07](07-conformance-checklist.md)).

### Internal linking

- Every page is reachable from the home page in at most two clicks (home →
  hub → leaf).
- No dead ends: every page links back to its parent hub and to home.
- Every external link opens without handing over the referrer's window
  (`rel="noopener"` is added automatically by Astro for `target="_blank"`;
  a plain link is fine but never `target="_blank"` without `rel`).
- A link checker (lychee or `scripts/check-links.mjs`) runs in CI; a broken
  internal link fails the build; external broken links are surfaced and fixed.

## Information-flow invariants

- The news index is **generated from the same data** as the NewsML-G2 feed
  and the RSS feed — one post source, three renderings. Never hand-maintain a
  second list.
- The site's own pages are the canonical source; the hub republishes with a
  canonical link back to the origin (see
  [05-newsml-and-news-network.md](05-newsml-and-news-network.md)).
- Every page has exactly one `<h1>` and a unique `<title>`.
- Sitemap contains every public page; 404 is excluded.
