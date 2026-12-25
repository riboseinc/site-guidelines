# Ribose Site Guidelines

The standards for every **Ribose product site** — the public web home of a
Ribose project, library, or product family (for example `www.rnpgp.org`,
`www.metanorma.org`, `www.eikogram.org`, `www.moxml.org`).

A Ribose product site is not a landing page. It is the canonical public
reference for a project: what it is, how it works, where its code lives, what
changed, and how to get involved. Readers arrive from a search result, a
repository README, a standards document, or a colleague's link; the site must
answer "what is this?" and "how do I use it?" in that order and without
guesswork.

The **exemplars** are:

- **www.rnpgp.org** — the reference for an established product site:
  home, about, blog, manual/docs, software catalog, specifications, security
  advisories, contribute, feedback, OpenPGP keys, RSS, search, full SEO and
  structured data, light/dark theme, and a complete footer.
  Source: <https://github.com/rnpgp/rnpgp.org>.
- **www.metanorma.org** — the reference for a flagship ecosystem site:
  home, about, get-started, install, learn, authoring guide, developer docs,
  flavor catalog, software catalog, specifications, paginated blog, contribute,
  search, privacy/terms, plus a content pipeline, generated schemas, navigation
  and content integrity checks, and a validated NewsML-G2 feed.
  Source: <https://github.com/metanorma/metanorma.org>.

When this set and an exemplar disagree, the exemplar is the evidence that the
rule is achievable; follow the rule and bring the exemplar forward, never the
other way round.

## How to read this set

| Document | What it decides |
| --- | --- |
| [01-information-architecture.md](01-information-architecture.md) | What pages every site has, what each page must contain, navigation and footer |
| [02-content-and-editorial.md](02-content-and-editorial.md) | What the words say: page copy, launch announcements, release notes, legal pages |
| [03-design-and-accessibility.md](03-design-and-accessibility.md) | Visual system, light/dark themes, responsive behaviour, WCAG 2.2 AA |
| [04-technical-foundation.md](04-technical-foundation.md) | Stack, repo layout, SEO, structured data, feeds, search, security, performance |
| [05-newsml-and-news-network.md](05-newsml-and-news-network.md) | The NewsML-G2 spoke contract, wire registration, hub import and notify-hub dispatch |
| [06-deployment-and-operations.md](06-deployment-and-operations.md) | GitHub Pages, CI gates, conformance checks, domains/TLS, secrets, releases |
| [07-conformance-checklist.md](07-conformance-checklist.md) | The machine and manual checklists, and the product-site tiers |
| [08-onboarding-runbook.md](08-onboarding-runbook.md) | Step-by-step onboarding of a new product site |

Existing network context:

- `riboseinc/www.ribose.com/TODO.import-network/03-spoke-contract.md` — the
  NewsML-G2 publishing contract (`/news-data/...`) and the notify-hub rules.
- `riboseinc/site-template` — the Astro 7 scaffold with NewsML-G2 emission,
  the RSS feed, and `docs/conformance.md` (the baseline conformance checker).

## Requirement levels

Every statement in this set carries one of three levels:

- **MUST** — required for every launched Ribose product site. Missing it is a
  defect, not an omission.
- **SHOULD** — required unless the product has a stated reason not to (a
  single-page data registry has no manual, for example). Record the reason in
  the site's README or PR.
- **MAY** — permitted and encouraged where it fits; no justification needed to
  skip.

The machine-enforced subset is defined in
[07-conformance-checklist.md](07-conformance-checklist.md) and implemented by
`scripts/site-conformance-check.mjs`.

## Product-site tiers

Sites differ in how much surface a product needs. Three tiers describe the
destination; every site starts at Tier 1 and grows.

| Tier | For | Adds on top of Tier 1 |
| --- | --- | --- |
| **Tier 1 — Launch** | Every product, library, or project org site. | Nothing: this is the floor. |
| **Tier 2 — Product** | A product with released software and users. | Documentation (`/docs/`), projects/software register, changelog or release notes, contribute, search. |
| **Tier 3 — Flagship** | Ecosystem platforms (`rnpgp.org`, `metanorma.org`). | Specifications, advisories, tutorials/learn, developer docs, generated schemas, OG image generation, i18n editions where needed, end-to-end tests. |

The tier is a property of the **product's needs**, not of its age. A one-week-old
library with an installable crate already needs Tier 2 docs if the crate is
released; a small registry site may stay Tier 1 for years.

## The Ten Rules

If nothing else survives the busy week, these do:

1. **Every site has an About page and a News page.** No exceptions; both are
   entry points from search and from the hub.
2. **Every new product gets a launch announcement of at least 2,000 words**
   that introduces the project, its problem, its model, its ecosystem, and its
   status — published on its own `/blog/` (or `/news/`) and carried to the hub
   by the NewsML-G2 feed.
3. **No placeholder or template text ships.** Privacy, terms, and every page
   is written for the actual product.
4. **A static site has no trackers and no accounts.** No analytics scripts, no
   advertising, no third-party embeds that track. The only browser storage is
   the theme preference, named in the privacy policy.
5. **The footer carries the Ribose attribution, copyright, CC BY 4.0 content
   licence link, legal links, and GitHub link.** Every page, light and dark.
6. **Light and dark modes both work, the mobile navigation works, and the
   skip link is first in the tab order.**
7. **The NewsML-G2 feed is emitted at build time and validated in CI; the
   site is registered in `riboseinc/wire`; the hub gets a notify-hub
   dispatch; the hub carries an origin chip for the site.**
8. **Feeds are displayed as icon + name only.** No prose about feeds, NewsML,
   or ingestion on any user-facing page.
9. **Build, test, and conformance checks gate every deploy.** No red deploy.
10. **State status honestly.** If something is early, unimplemented, or a
    roadmap item, say so.

## Precedence

This set applies to new sites from birth and is the reference when bringing an
existing site forward. Where a site's own product imposes a stricter rule
(safety, legal, standards-body requirements), the stricter rule wins. Where the
network's machine checks change, the checks and this set change together in the
same PR cycle — never silently diverge.
