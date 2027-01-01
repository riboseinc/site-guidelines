# 02 — Content and editorial standards

What the words on a Ribose product site say, and how they are written.

## The Ribose human style

Two worked guides derived from Ribose's own hand-written posts are the
writing reference for news and press releases:

- [Ribose human style: feature articles, introductions and release announcements](https://github.com/riboseinc/branding/blob/main/style/feature-articles.md)
  — the templates, voice, evidence and length rules for feature, introduction
  and release posts, with the A1–A18 checklist.
- [Ribose human style: press releases](https://github.com/riboseinc/branding/blob/main/style/press-release.md)
  — the English, zh-Hant and zh-Hans press-release structure, boilerplate and
  terminology.

## Voice and tone

- **Factual, direct, confident.** Say what the product does and what it does
  not do. Avoid superlatives without evidence ("revolutionary", "world-class",
  "seamless", "cutting-edge").
- **Plain language first.** A newcomer should understand the first paragraph
  without prior vocabulary. Technical precision follows; jargon is introduced
  once and used consistently.
- **Second person for tasks** ("you can install…"), third person for the
  project ("eikopixel provides…"). Don't mix "we" into reference pages;
  "we" is reserved for project voice in About and blog posts.
- **State scope honestly.** Early software says so; a roadmap is labelled a
  roadmap; an unimplemented capability is never implied to exist.
- **Sentence case** for headings and navigation labels.
- **Sentence-case product names as the product writes them** (`eikopixel`,
  `moxml`, `Metanorma`, `RNP`); do not "correct" a project's own casing.
- **Dashes and punctuation**: use proper em dashes (—) sparingly; no spaces
  around them. No double spaces. Use the serial comma consistently.
- **Numbers, units, standards**: ISO/IEC references written as
  `ISO/IEC 18004`; versions written as the package writes them (`0.6.72`,
  `v3.0.26` — pick one style per site and keep it). Dates in the UI use the
  ISO form (`2026-12-25`) or the site's chosen long form consistently.
- **No emoji** in product copy unless the product's own brand uses them.
- **No internal-plumbing talk in user-facing copy.** Feed ingestion, NewsML
  talks, hub dispatch, and repository mechanics belong in READMEs and
  guidelines — not on the page. Feeds are shown as icon + name only.

## Page copy requirements

### Home

- **The hero is a thesis.** In one viewport: the product name, what it is,
  and the one thing it gives the reader. It must contain a concrete artifact
  from the product's world (a code sample, a sample rendering, a model grid,
  an architecture diagram) — not only abstract claims.
- **What it is in one sentence** that a reader can repeat.
- **Show the model**: 3–6 points on how it works, ideally with the real types
  and names (e.g. a `Matrix` of modules and a quiet zone; a `Surface` and its
  projection traits).
- **What exists today**: the released packages and where (crates.io,
  rubygems, npm, PyPI), or the current status if early.
- **Call to action**: install / get started / read the docs — verb-led links
  with a visible destination.
- **Latest news**: 3–4 post titles + dates.
- **Correctness**: the home page never states a capability the product does
  not have; every claim links to where it is shown.

### About

Every About page MUST answer these questions in this order, in prose (not a
bullet dump). The exemplars — `metanorma.org/about/` and the moxml v1.5
About page — set the depth standard.

1. **What is this?** One paragraph a person can repeat at a conference.
2. **Why does it exist?** The problem: what breaks or costs too much without
   it, with a concrete example.
3. **How does it work?** The model, the key names, how the pieces fit.
4. **Why this name and this logo?** The name's origin and the meaning of the
   mark; an image of the mark in light and dark where available.
5. **Who makes it?** Ribose Inc. (link <https://www.ribose.com>), and any
   community or partner organisations.
6. **What licence is it under?** The software licence(s), with links, and the
   CC BY 4.0 licence for the site prose.
7. **Where does the status stand?** Released/early/experimental, with dates
   or versions where relevant — truthful and current.
8. **How do I get involved?** Links to the repository, issues, and (where it
   exists) the contribute page.

### Legal pages — no placeholders

Both pages are written for the actual site. **Never ship the template text**
or lorem ipsum.

**Privacy policy** MUST state:

- Who operates the site (Ribose Inc.; the site name/domain).
- That the site is served as static files, collects no personal data, sets no
  analytics, advertising, or tracking cookies, and has no user accounts.
- The single piece of browser storage the site uses, if any: the theme
  preference, its `localStorage` key (e.g. `example-theme`), that it stays on
  the device and is never transmitted.
- The hosting provider and the standard request metadata it may process
  (e.g. GitHub Pages: IP address, user agent, requested path).
- That external links (ribose.com, github.com, etc.) are governed by their own
  policies.
- A contact route (a `mailto:` address or a link to
  <https://www.ribose.com>).

**Terms of use** MUST state:

- That the site is operated by Ribose Inc. / an open-source project of Ribose.
- The **site content licence**: unless otherwise noted, prose and
  documentation are licensed under
  [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — with the
  attribution terms.
- That **software** published in the project's GitHub organisation is under
  each repository's own licence.
- That the product name, logo, and Ribose name remain the property of
  Ribose Inc.
- That external links are subject to the external site's terms.

The last reviewed/effective date is good practice (MAY).

## The launch announcement

Every new product, library or org site gets a **launch announcement** —
the "Introducing <Product>" post. This is the network standard: it gives
readers a proper introduction and gives the hub something worth carrying.

Requirements:

- **At least 2,000 words.** Count the prose, not the code blocks. Two thousand
  words is the minimum, not the target; 2,000–2,600 is the norm.
- **Published on the site's own news index** at
  `/blog/YYYY-MM-DD-introducing-<name>/` (or `/news/...`), dated the launch
  date, authored by the project team.
- **Sections** (headings as appropriate to the product):
  1. **The problem** — what is wrong today; a concrete example.
  2. **What <name> is** — the model, the core type(s), what it is not.
  3. **How it works** — architecture, the package map, the boundary between
     the model and the format/library crates.
  4. **The ecosystem** — siblings, protocols/standards covered, where it sits
     in the family.
  5. **What exists today** — released packages, versions, install commands;
     what is a roadmap item and what is implemented (honest).
  6. **Getting started** — install and a runnable example (real commands).
  7. **Links** — repositories, docs, sites of siblings.
- **Describe present state, not future promises.** If a component is not
  built, say so plainly.
- **Every example must be real** — copy-pasteable, matching the shipped API
  version.
- It MUST NOT mention NewsML, feeds, the hub, or ingestion mechanics (see
  "No plumbing talk").
- A post must not be padded with repetition; if a section has nothing to say,
  omit it.

### Release notes posts

- Title carries the product and exact version:
  `moxml 0.6.72`, `RNP 0.18.1 released`.
- Lead with what changed, for whom it matters, and whether it is
  backwards-compatible.
- List notable fixes/features; link to the changelog or compare view.
- State the upgrade path with an install/update command.
- Corrections to earlier posts get a dated note at the top of the affected
  post (never silently edit history beyond typo-level fixes).

### Technical notes / articles

- One idea per post; an example that works; the exact version it was tested
  against.
- Show commands and output where useful.
- Link to the docs page for the feature rather than duplicating the docs.

## Post conventions

- **Filename**: `YYYY-MM-DD-slug.md` (or `.adoc`) — the date is the URL date.
  Lowercase kebab-case slug, no stop-word trimming beyond common sense.
- **Canonical URL**: `/<blog|news>/YYYY-MM-DD-slug/`.
- **Frontmatter** (Markdown fields used across the network):
  - `title` (required)
  - `date` or `pubDate` (required; the collection coerces it to `Date`)
  - `description` or `excerpt` (required — used in the index, meta description,
    and feeds; one or two sentences)
  - `author` or `authors` (required — a string; or a list of objects with
    `name`, optional `email`)
  - `tags` / `categories` / `subjects` (optional)
- **Body**: starts with prose; the title comes from frontmatter, not from a
  duplicate `# Heading` in the body.
- **One post, one feed item**: the post is the source for the RSS item and the
  NewsML-G2 item; never hand-write feed XML.
- **No draft posts in the production feed**: draft filtering is in the
  content loader or build.
- **Reading time** is optional; **previous/next** is recommended on posts.

## About the "About page must be real" rule

Search engines and the hub both use the About page as the project's
description. "About us" copy pulled from a template ("Welcome to our website,
we are a company that…") is a defect because it says nothing a reader can
verify. The exemplars' About pages are used as the standard for depth:
name + mark story, model, people, licence, status, links.

## Legal and attribution strings

Per the site's category ([00](00-site-categories.md)). For **network** sites
use these exact phrases, which the conformance checker looks for (they are also
good copy in their own right):

- `An open source project of Ribose` (linked to <https://www.ribose.com>)
- `© {year} Ribose` (or `Copyright © {year} Ribose Group Inc. All rights
  reserved.`)
- `CC BY 4.0` (linked to <https://creativecommons.org/licenses/by/4.0/>)

For **customer** sites, substitute the customer's name and copyright; for
**SDO / community** sites, the project's; for **secret** sites, the site's own
identity with no reference to Ribose anywhere (footer, About, privacy, terms,
repository metadata or feeds). The voice and structure rules in this document
are otherwise identical for every category.

## Newsworthiness

The launch announcement rules above are one instance of the general editorial
policy: every post must be a newsworthy feature article — categories, length
floors, title rules, release-train digests, URL preservation and the CI quality
gate are defined in [09-news-editorial-policy.md](09-news-editorial-policy.md).
That policy applies to every category on its own news index.

## Language scope

- English (`en`) is the default and mandatory language for every site.
- Additional language editions (zh-hant, zh-hans…) are optional and follow
  the hub's i18n conventions; if present, each edition has its own `lang`
  attribute, its own `<hreflang>` links, and its own news feed entries.
- Dates follow ISO 8601 (`2026-12-25`) in metadata and URLs; the visible
  format may be `25 December 2026` if applied consistently.

## Accessibility of content

- Alt text is required for every informative image; decorative images have
  `alt=""`.
- Link text describes the destination ("read the installation guide"), never
  "click here".
- Headings follow the hierarchy (`h1` → `h2` → `h3`), never skip a level.
- No text baked into images without a text alternative.
- Code blocks declare their language and have sufficient contrast.

## Change log discipline

- A product site's "what's new" is its blog; a separate changelog page MUST
  be generated from release data or kept current with the latest release.
- Broken links, stale versions, and TODO placeholders are treated as defects
  and fixed in the normal PR flow.
