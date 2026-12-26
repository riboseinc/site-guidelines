# 07 — Conformance checklist

The checklist a site is audited against. It has three parts: the
**machine-enforced baseline** (16 checks, run by
`scripts/site-conformance-check.mjs`), the **extended guidelines checks**
(machine-assisted or manual, per the page set in
[01](01-information-architecture.md)), and the **tier matrix** telling you
what is required when.

## Category scope

The checklist applies to every category. Items marked **network** are required
only for Ribose network sites ([00](00-site-categories.md)); for the other
categories the equivalent is the owner's attribution, copyright and licence in
the footer, and no network surface at all (no registry entry, no hub chip, no
dispatch, no Technologies listing). A non-network site that *is* listed anywhere
on ribose.com fails this checklist.

## A. Machine-enforced baseline (16 checks)

The 16 checks encode the network wording (Ribose attribution and copyright)
by default. For non-network sites the same routes and chrome are checked with
the owner's wording: pass the publisher to the checker and the gate stays
hard —

```sh
# signatif.org / unitsml.org — CalConnect projects
node scripts/site-conformance-check.mjs --owner CalConnect \
  --owner-url https://www.calconnect.org --attribution "A CalConnect standard"
# sinocrypt.org — its own publisher, no external publisher link
node scripts/site-conformance-check.mjs --owner SinoCrypt
```

With a non-default `--owner` the attribution and publisher-link checks are
skipped unless `--attribution` / `--owner-url` are given, and the copyright
check looks for `© <year> <owner>`. The checker copy in
`riboseinc/site-template` carries these flags; copy it into the site.

Run with:

```sh
npm run build
npm run check:conformance
node scripts/site-conformance-check.mjs --url https://www.example.org
```

`site-conformance-check.mjs` exits 0 when all checks pass, 1 on failure, 2 on
usage error. CI runs it after every build and blocks the deploy on failure.

### Required routes (7)

| # | Check | Level | Evidence |
| --- | --- | --- | --- |
| R1 | `/` serves content | MUST | build has `index.html`; URL returns 200 with HTML |
| R2 | `/privacy/` (or `/privacy`) serves content | MUST | 200 |
| R3 | `/terms/` (or `/terms`) serves content | MUST | 200 |
| R4 | 404 handling (`/404.html`; URL mode unknown path returns 404) | MUST | `dist/404.html` exists; served for unknown paths |
| R5 | `/sitemap-index.xml` or `/sitemap.xml` exists | MUST | 200 |
| R6 | `/robots.txt` exists | MUST | 200 |
| R7 | `/news-data/newsml.xml` exists | MUST | 200; valid NewsML-G2 (validated at build) |

### Home-page chrome (9)

Checked against the rendered markup of `/`:

| # | Check | Level | Evidence |
| --- | --- | --- | --- |
| H1 | `<footer>` element exists | MUST | HTML |
| H2 | Footer Ribose attribution: "An open source project of Ribose" | MUST | footer text |
| H3 | Footer copyright line: © + year + "Ribose" | MUST | footer text |
| H4 | Footer link to `ribose.com` | MUST | anchor in footer |
| H5 | GitHub link present (nav or footer) | MUST | any anchor to github.com |
| H6 | Theme toggle control (button/input/label mentioning theme/dark/color scheme) | MUST | control present |
| H7 | Mobile nav control (button/summary mentioning menu/navigation/nav/drawer) | MUST | control present |
| H8 | Footer content-licence link (creativecommons.org / license / licensing / cc by) | MUST | anchor in footer |
| H9 | Internal links resolve (every local href maps to a build file / URL response) | MUST | no broken internal links |

`section 3` of the checker is the internal-link integrity pass (H9).

## B. Extended guidelines checks

These are required by this set; they are not all machine-enforced by the
current checker — audit them in review (and extend the checker over time).

### Routes (beyond the baseline)

| Check | Level | How to verify |
| --- | --- | --- |
| `/about/` serves a real About page (see [02](02-content-and-editorial.md)) | MUST | URL 200 + manual review |
| `/blog/` or `/news/` serves the news index | MUST | URL 200 + manual review |
| At least one post exists at `/blog/YYYY-MM-DD-slug/` (or `/news/...`) and the launch announcement is ≥ 2,000 words | MUST | word count of the prose body |
| Post page has `<h1>`, visible date, author, canonical, `BlogPosting` JSON-LD | MUST | view-source / JSON-LD |
| `/rss.xml` serves a valid RSS feed listing the posts | SHOULD | 200 + feed parser |
| News index shows feed links as icon + name (no feed prose) | MUST | manual |
| `/docs/` exists (Tier 2+) or the README states why not | SHOULD | URL 200 / README |
| `/software/` or `/projects/` register exists (Tier 2+) | SHOULD | URL 200 |
| `/contribute/` exists (Tier 2+) | SHOULD | URL 200 |
| `/search/` or pagefind control exists (Tier 2+) | SHOULD | UI |
| `/404.html` has noindex, no canonical, links home | MUST | HTML |
| Privacy policy names the theme `localStorage` key, hosting, no tracking | MUST | manual review |
| Terms state CC BY 4.0 for site prose, per-repo licences for software | MUST | manual review |
| Home contains a real artifact (code/sample/diagram) and latest posts | MUST | manual review |
| About covers: what, problem, model, name/logo, maker (Ribose), licence, status | MUST | manual review |

### SEO and metadata

| Check | Level | How to verify |
| --- | --- | --- |
| Unique `<title>` + `<meta name="description">` per page | MUST | crawl |
| Self-referencing canonical on indexable pages (absent on 404) | MUST | view-source |
| OG tags (title, description, url, type, image) and Twitter card | MUST | view-source |
| `Organization` JSON-LD on home; `BlogPosting` on posts | MUST | JSON-LD validator |
| `rel="alternate"` RSS link in `<head>` | SHOULD | view-source |
| `robots.txt` includes `Sitemap:` line | MUST | content |
| Sitemap includes all public pages, excludes 404/redirects | MUST | sitemap XML |
| `<html lang>` set (and per-edition `lang`) | MUST | view-source |
| Default OG image 1200×630 exists and renders | SHOULD | URL 200 |
| Favicon (`/favicon.svg`) present; PNG/manifest recommended | MUST | URL 200 |

### NewsML-G2 / network

The first four rows apply to every category; the registry, chip, dispatch and
hub rows are **network-only**.

| Check | Level | How to verify |
| --- | --- | --- |
| `spoke.yaml` present with `id`, `name`, `base`, `contentDir`, `outDir` (+ `siteId` where the registry id differs) | MUST | repo |
| `npm run build` emits `dist/news-data/newsml.xml` and validates it (`validateOutput`), failing the build on error | MUST | CI log |
| GUID convention `urn:<publisher>:news:YYYY-MM-DD:<spoke>:<slug>` (`urn:ribose:news:` for network sites; own `guidPrefix` for the others) | MUST | inspect XML |
| Canonical link in item points at the site's own post URL | MUST | inspect XML |
| Feed includes every non-draft post; no drafts | MUST | index vs posts |
| Registered in `riboseinc/wire/registries/sites.yaml` with id/name/url/newsml | MUST | registry diff |
| Hub has `public/suites/<chip-id>/symbol.svg` (and dark where needed) | MUST | hub repo |
| `notify-hub` job in deploy workflow: reads `spoke.yaml` for the site id, `spoke-published` event, non-blocking, warns/summarises failures | MUST | workflow YAML + `check:dispatch-coverage` |
| `HUB_DISPATCH_TOKEN` repository secret exists | MUST | `gh secret list` |
| A spoke deploy triggers a green hub deploy and the article appears on `www.ribose.com/news/…` with origin chip and canonical back to the spoke | MUST | end-to-end check |
| No user-facing prose about feeds/NewsML/ingestion; feed links are icon + name | MUST | manual |

### Design and accessibility

| Check | Level | How to verify |
| --- | --- | --- |
| Light and dark themes both render legibly (text contrast ≥ 4.5:1 body / 3:1 large & UI) | MUST | manual + contrast tool |
| Theme preference persists in `localStorage`, no flash of wrong theme | MUST | manual |
| Skip link is the first focusable element | MUST | keyboard Tab |
| Visible focus indicators on all interactive elements | MUST | keyboard |
| Mobile nav operable by keyboard, Escape closes it, returns focus | MUST | keyboard |
| Single `<h1>` per page; heading order sound | MUST | manual |
| Alt text on informative images; `alt=""` on decorative | MUST | manual |
| Responds at 320 px width and 200% zoom without horizontal scroll/loss | MUST | browser |
| `prefers-reduced-motion` respected | MUST | CSS check |
| Tap targets ≥ 24×24 px | MUST | manual |
| Fonts self-hosted or declared in privacy policy; `font-display: swap` | SHOULD | CSS |
| No layout shift (CLS ≤ 0.1) / LCP ≤ 2.5 s on a typical page | SHOULD | Lighthouse |
| Works with JavaScript disabled for reading content | MUST | browser |
| No analytics/tracking scripts/embeds | MUST | view-source / network |

### Newsworthiness (every category)

| Check | Level | How to verify |
| --- | --- | --- |
| Every post is one of the categories and meets the length floor in [09](09-news-editorial-policy.md) | MUST | `news-quality-check` report |
| No version-only or plumbing titles; no "welcome"/"goes live" posts | MUST | `news-quality-check` |
| Release trains consolidated into digest posts; per-version detail in the changelog | MUST | review |
| Every feed canonical resolves without a redirect; no withdrawn items listed | MUST | `news-quality-check` + link check |
| No duplicate or near-duplicate titles | MUST | `news-quality-check` |

## C. Tier matrix

| Item | T1 Launch | T2 Product | T3 Flagship |
| --- | --- | --- | --- |
| Baseline 16 checks | MUST | MUST | MUST |
| About page (real content) | MUST | MUST | MUST |
| News index + posts | MUST | MUST | MUST |
| Launch post ≥ 2,000 words | MUST | MUST | MUST |
| Privacy / Terms (real) | MUST | MUST | MUST |
| NewsML-G2 feed + validation | MUST | MUST | MUST |
| Wire registry + hub chip + notify-hub + secret | MUST | MUST | MUST |
| RSS feed | SHOULD | MUST | MUST |
| Docs (`/docs/`) | — | MUST | MUST |
| Projects/software register | — | MUST | MUST |
| Contribute page | — | SHOULD | MUST |
| Search (pagefind) | — | SHOULD | MUST |
| Changelog / release-notes flow | — | SHOULD | MUST |
| Specs page | — | — | MUST (where the project has specs) |
| Advisories page | — | — | MUST (where the product has a security surface) |
| Tutorials/learn, developer docs | — | — | SHOULD/MUST per product |
| OG image generation per post | — | — | SHOULD |
| End-to-end tests | — | — | SHOULD |
| Generated schemas/content checks | — | — | where applicable |

## D. The audit procedure

1. **Mechanical**: run `site-conformance-check.mjs --url <site>` and the
   extended route/SEO checks (crawl `/`, `/about/`, `/blog/`,
   `/blog/<first post>/`, `/rss.xml`, `/privacy/`, `/terms/`, `/404.html`).
2. **Content review**: About page completeness against [02](02-content-and-editorial.md);
   launch post word count and section coverage; legal pages for real text;
   no feed-plumbing prose; no placeholders.
3. **Network**: `npm run check:dispatch-coverage -- --only <id>` / live
   dispatch test; hub article appearance with chip and canonical.
4. **Design/a11y**: keyboard pass, both themes, mobile width, reduced
   motion, contrast.
5. **Record evidence in the PR**: commands run + results (URLs/status codes),
   not assertions.

A site is **conformant** when every MUST applicable to its tier passes and
every SHOULD either passes or is documented in the site README or the PR.
