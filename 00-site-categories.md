# 00 — Site categories

Not every site we build is a **Ribose network site**. This document defines the categories, what each one gets, and the one rule that overrides everything else in this set: **a site's category decides whether it may be listed on ribose.com. Structure never does.** Every category follows the same site guidelines (information architecture, UX, content, feeds, conformance); only the *network membership* differs.

## The categories

| Category | What it is | Examples | Listed on ribose.com? |
| --- | --- | --- | --- |
| **Network** | A Ribose open-source project or product. The default for sites the owner names as Ribose projects. | rnpgp.org, metanorma.org, lutaml.org, eikogram.org, selagraph.org, moxml.org, limnium.org, semalume.org, arrolio.org, unidpp.org | **Yes** — Technologies directory, news import, origin chip |
| **Affiliated but secret** | Ribose is involved, but the affiliation is not public. | sinocrypt.org | **Never.** No listing, no link, no shared identifier, no "Ribose" on the site |
| **Affiliated by customer** | Built and maintained for a customer; the customer owns the public identity. | oimlsmart.org (OIML SMART — belongs to OIML, the International Organization of Legal Metrology) | **No.** The customer's site is not a Ribose product |
| **Affiliated by SDO, as community** | A standards-body or community project Ribose contributes to; the SDO/community owns the identity. | signatif.org (CalConnect), unitsml.org (CalConnect) — both belong to CalConnect | **No.** Community/SDO project, not a Ribose product |

When a site's category is unclear, it is **not** network. Ask the owner; do not infer membership from a shared stack, a shared org member, or a Ribose-built site.

## What "listed on ribose.com" means

A network site is reflected on www.ribose.com in exactly two ways, and both are deliberate:

1. **News** — the site is registered in `riboseinc/wire/registries/sites.yaml` with its `newsml` feed, the hub imports its posts at build time, and the hub carries an origin chip (`public/suites/<name-lowercased>/symbol.svg`) so every imported post shows where it came from.
2. **Technologies** — the site has a suite entry in `riboseinc/portfolio/suites.yaml`, which generates the hub's `/technologies` directory and the software register shown there.

Non-network sites appear in **neither**. They may be mentioned in a historical Ribose news post (that is content, not a listing), and a customer may appear on `/customers` as a customer story — that is a customer relationship, not a network listing. Neither is a reason to add a Technologies entry or a news feed.

## Per-category rules

| Rule | Network | Secret | Customer | SDO / community |
| --- | --- | --- | --- | --- |
| Listed in `/technologies` (portfolio suite) | MUST | MUST NOT | MUST NOT | MUST NOT |
| Registered in wire sites registry | MUST | MUST NOT | MUST NOT | MUST NOT |
| Hub news import + origin chip | MUST | MUST NOT | MUST NOT | MUST NOT |
| `notify-hub` dispatch to the hub | MUST | MUST NOT | MUST NOT | MUST NOT |
| Emits and validates its own `/news-data/newsml.xml` | MUST | MUST | MUST | MUST |
| Follows the full site guidelines (IA, UX, content, conformance) | MUST | MUST | MUST | MUST |
| Footer: "An open source project of Ribose" + ribose.com link | MUST | MUST NOT | MUST NOT | MUST NOT |
| Footer: copyright holder | Ribose Group Inc. | The site's own owner (never Ribose) | The customer | The SDO / community |
| Footer: GitHub link | The project org | The site's own org | The customer's org (or as agreed) | The community org |
| Site content licence | CC BY 4.0 | The site's own licence | As agreed with the customer | The project's own licence |
| Links to ribose.com | Yes (footer, About) | **No** | Only if the customer agreement allows | Yes where a real contribution story exists; never as "a Ribose product" |
| Ribose named in About/Privacy | Yes ("developed by Ribose") | **No** | Only as the customer permits ("maintained by Ribose for OIML") | Yes as a contributor/maintainer, not as owner |
| Shared network assets (chips, hub dispatch token, wire registry) | Yes | No | No | No |
| Site search/SEO | Normal | Normal for its own identity; nothing that ties it to Ribose | Normal, customer-focused | Normal, project-focused |

### Affiliated but secret — the extra rules

The site is public; the *affiliation* is not. Therefore:

- The words "Ribose", the Ribose mark, ribose.com links, `riboseinc` GitHub links, and Ribose-owned analytics or shared accounts do not appear anywhere on the site, in its repository metadata, or in its feeds.
- No network surfaces: no portfolio suite, no wire registry entry, no hub chip, no notify-hub, no mention in any Ribose site, README, changelog or social account.
- The site has its own GitHub organisation and its own identity; repository descriptions and licences are written in that identity.
- Everything else — About, News (newsworthy posts), Privacy/Terms, footer with copyright and licence, theme toggle, mobile nav, skip link, 404, sitemap/robots, `/news-data/newsml.xml` validated at build, the conformance gate — is required exactly as for any other site.

### Affiliated by customer — the extra rules

- The customer is the publisher: the footer carries the customer's name and copyright; the About page says who runs the site and who built/maintains it only as the customer agreement allows.
- The customer's brand rules govern the design; the structure and UX rules of this set still apply underneath.
- No hub dispatch and no network listing. If the customer later wants their news carried on ribose.com, that is a customer decision and a separate agreement, not a default.

### Affiliated by SDO, as community — the extra rules

- The project is the publisher: "A community project of <SDO>" / "Maintained by the <project> community". Ribose may be named as a contributor or maintainer where that is public and true; the site is never presented as a Ribose product.
- Governance pages (how decisions are made, who the maintainers are, how to contribute) are expected — these projects live on their community.
- No network listing, no hub import, no notify-hub.

## Deciding a category

In order:

1. Did the owner name it as a Ribose project? → **Network**.
2. Did the owner say the affiliation is secret? → **Secret** (and nothing public may link it to Ribose).
3. Is it built for a customer under an engagement? → **Customer**.
4. Is it an SDO or community project Ribose contributes to? → **SDO / community**.
5. Still unsure → ask. Absence from ribose.com is never a bug to fix on your own.

## Changing a category

Categories change only by owner decision. A change from any non-network category to **Network** requires all of the network steps (portfolio suite + portfolio tag + hub pin bump, wire registry entry + wire tag + hub pin bump, origin chip, `HUB_DISPATCH_TOKEN`, notify-hub job) and a conformance run. A change from **Network** to a non-network category requires removing every network surface (portfolio suite, wire entry, hub chip, dispatch token) in the same cycle — leaving any of them behind is a defect.

## Current classification (2026-12-26)

- **Network** — the 44 feed sites plus primmel, conormis, edoxen, ribose.com (54 portfolio suites in total, including unidpp pending confirmation).
- **Affiliated but secret** — sinocrypt.org.
- **Affiliated by customer** — oimlsmart.org (OIML SMART; belongs to OIML).
- **Affiliated by SDO, as community** — signatif.org and unitsml.org (both CalConnect).

Open question for the owner: unidpp.org (ISO/IEC JTC 5 Digital Product Passport) is currently treated as **Network** because it was not reclassified; confirm or move it.
