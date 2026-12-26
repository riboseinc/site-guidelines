# Ribose Site Guidelines

The standards for every site Ribose builds — the public web home of a Ribose
project, library or product family (for example `www.rnpgp.org`,
`www.metanorma.org`, `www.eikogram.org`, `www.moxml.org`), and equally for
affiliated sites of other kinds (secret, customer, SDO / community — see
[00](00-site-categories.md)). The structure, UX, content and feed rules are the
same for all of them; only the network membership differs.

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

## Site categories — read this first

Not every site that follows these guidelines is a **Ribose network site**.
[00-site-categories.md](00-site-categories.md) defines four categories —
**Network**, **Affiliated but secret** (sinocrypt), **Affiliated by customer**
(OIML SMART, which belongs to OIML), **Affiliated by SDO / community**
(Signatif and UnitsML, both CalConnect projects) — and the
one rule that overrides everything else here: **the category decides whether a
site may be listed on ribose.com; the structure never does.** Every category
follows the full guidelines (IA, UX, content, feeds, conformance). Only the
network category is registered in the wire, imported by the hub, given an origin
chip, a portfolio suite, or a notify-hub dispatch. The attribution in the footer
and the About page follows the category (see the table in 00).

## How to read this set

| Document | What it decides |
| --- | --- |
| [00-site-categories.md](00-site-categories.md) | Network vs secret / customer / SDO-community: what may be listed on ribose.com, and the attribution per category |
| [01-information-architecture.md](01-information-architecture.md) | What pages every site has, what each page must contain, navigation and footer |
| [02-content-and-editorial.md](02-content-and-editorial.md) | What the words say: page copy, launch announcements, release notes, legal pages |
| [03-design-and-accessibility.md](03-design-and-accessibility.md) | Visual system, light/dark themes, responsive behaviour, WCAG 2.2 AA |
| [04-technical-foundation.md](04-technical-foundation.md) | Stack, repo layout, SEO, structured data, feeds, search, security, performance |
| [05-newsml-and-news-network.md](05-newsml-and-news-network.md) | The NewsML-G2 spoke contract, wire registration, hub import and notify-hub dispatch (network category) |
| [06-deployment-and-operations.md](06-deployment-and-operations.md) | GitHub Pages, CI gates, conformance checks, domains/TLS, secrets, releases |
| [07-conformance-checklist.md](07-conformance-checklist.md) | The machine and manual checklists, and the product-site tiers |
| [08-onboarding-runbook.md](08-onboarding-runbook.md) | Step-by-step onboarding of a new site, by category |
| [09-news-editorial-policy.md](09-news-editorial-policy.md) | What is newsworthy: post categories, length floors, title rules, release-train digests, the quality gate |
| [10-ux-guidelines.md](10-ux-guidelines.md) | Navigation, reading, search, interaction, states, mobile, dark mode, microcopy |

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

0. **Category before structure.** Decide the site's category
   ([00](00-site-categories.md)) before anything else; only **network** sites
   are registered, imported, chipped, listed in Technologies or dispatched to
   the hub. A secret, customer or SDO-community site follows every rule below
   except the network ones — and is never listed on ribose.com.
1. **Every site has an About page and a News page.** No exceptions; both are
   entry points from search and, for network sites, from the hub.
2. **Every new product gets a launch announcement of at least 2,000 words**
   that introduces the project, its problem, its model, its ecosystem, and its
   status — published on its own `/blog/` (or `/news/`) and, for network
   sites, carried to the hub by the NewsML-G2 feed.
3. **No placeholder or template text ships.** Privacy, terms, and every page
   is written for the actual site and its owner.
4. **A static site has no trackers and no accounts.** No analytics scripts, no
   advertising, no third-party embeds that track. The only browser storage is
   the theme preference, named in the privacy policy.
5. **The footer carries the attribution, copyright, content-licence link, legal
   links, and GitHub link** — per category: network sites say "An open source
   project of Ribose" with a ribose.com link; secret, customer and
   SDO-community sites carry their own owner's attribution and copyright, and
   never the Ribose line. Every page, light and dark.
6. **Light and dark modes both work, the mobile navigation works, and the
   skip link is first in the tab order.**
7. **Every site emits and validates a NewsML-G2 feed at build time.** Network
   sites are additionally registered in `riboseinc/wire`, dispatch
   `notify-hub` after deploy, and have an origin chip on the hub; non-network
   sites stop at their own validated feed.
8. **Feeds are displayed as icon + name only.** No prose about feeds, NewsML,
   or ingestion on any user-facing page.
9. **Build, test, and conformance checks gate every deploy.** No red deploy.
10. **Every post is newsworthy.** One newsworthy thing per post, in one of the
    categories and at the length floor in
    [09-news-editorial-policy.md](09-news-editorial-policy.md); version bumps
    live in the changelog and release trains become one digest post.
11. **State status honestly.** If something is early, unimplemented, or a
    roadmap item, say so.

## Precedence

This set applies to new sites from birth and is the reference when bringing an
existing site forward. **Category overrides network steps:** nothing in this
set may be used as a reason to list a non-network site on ribose.com or in any
network registry. Where a site's own product imposes a stricter rule (safety,
legal, customer or standards-body requirements), the stricter rule wins. Where the
network's machine checks change, the checks and this set change together in the
same PR cycle — never silently diverge.
