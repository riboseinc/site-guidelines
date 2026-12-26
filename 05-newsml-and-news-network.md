# 05 — NewsML-G2 and the news network

Every site publishes its own news as static NewsML-G2 files on its own origin.
For **network** sites ([00](00-site-categories.md)) the site is additionally a
**spoke** in the Ribose news network: it is registered in the shared wire
registry and notifies the hub (`www.ribose.com`) when it publishes; the hub
imports its items into the network newsroom with a canonical link back to the
site and an origin chip for the spoke.

**Scope by category:** the published tree, emission, validation and lifecycle
rules apply to every category. The wire registry entry, the hub import, the
origin chip and the notify-hub dispatch are **network-only** — a secret,
customer or SDO/community site never registers, never dispatches to the Ribose
hub, and never appears in the hub's newsroom. The checklist at the end marks
which steps are network-only.

The normative publishing contract is
`riboseinc/www.ribose.com/TODO.import-network/03-spoke-contract.md`; this
document is the site-side guidelines view of it.

## The published tree (MUST)

Every spoke exposes a static tree under its own origin, emitted at build
time (no server):

```
/news-data/newsml.xml                                   NewsMessage index (metadata for all items)
/news-data/articles/<YYYY-MM-DD>-<slug>/newsml.xml      full NewsItem for one article
/news-data/articles/<YYYY-MM-DD>-<slug>/body.adoc       AsciiDoc (or Markdown) rendition
/news-data/articles/<YYYY-MM-DD>-<slug>/media/<...>     media referenced by renditions (optional)
```

- **Index** (`newsml.xml`) — a `NewsMessage` whose `itemSet` carries one
  metadata-only `NewsItem` per article: `guid`, `itemClass` (`ninat:text`),
  provider (`nprov:<spoke>`), `versionCreated`, `headline`, `description`,
  `by`, link to the article's canonical page, link to the item package.
- **Item** (`articles/<date>-<slug>/newsml.xml`) — the full envelope plus the
  content set: headline, slugline/description, byline, dateline, subjects,
  `contentSet` with the body XHTML and the renditions (`body.adoc`, media).
- **GUID** — `urn:<publisher>:news:YYYY-MM-DD:<spoke>:<slug>`, globally
  unique, date-full, stable across corrections. Network sites use the
  publisher prefix `ribose` (`urn:ribose:news:…`). A non-network site uses
  its own publisher prefix (`guidPrefix` in `spoke.yaml`: `urn:calconnect:news:`
  for the CalConnect projects, `urn:sinocrypt:news:` for sinocrypt) — the
  secret category in particular must never carry a Ribose identifier.
- **Canonical URL** — the spoke's own article page (`/blog/YYYY-MM-DD-slug/`
  or `/news/YYYY-MM-DD-slug/`), carried in the item as
  `itemMeta/link @rel="canonical"`. The hub republishes with the canonical
  link back to the spoke, never claiming the origin.
- **Item URL** — the public article page path and the package path share the
  `YYYY-MM-DD-slug` date-slug pair.
- **Language** — `language: en` (or the edition's BCP 47 tag) on the envelope.
- **Dates** — ISO 8601 UTC timestamps; the publication date matches the
  article's date in the page/feed.
- **Deterministic output** — byte-stable per commit (same serialization,
  stable ordering); no timestamps that change on rebuild unless the content
  changed.
- **No secrets, no dynamic endpoints** — any static host works.

### Lifecycle

- **Corrections** bump `version` on the same guid and set `supersedes`; the
  feed carries the corrected version. The hub imports the highest version per
  story (older versions superseded).
- **Retractions** mark the item `pubstatus="withdrawn"` (or the wire's
  `retracted` status) and the hub de-lists it, keeping a stub where policy
  says so.
- **Withdrawn/draft** items are never in the index.
- An article must not change its slug after publication (a new URL breaks
  canonical and feed identity).

## Emission at build time

The site's `npm run build` emits `/news-data/` as part of the build so the
feed ships atomically with the pages in the same Pages artifact.

Two supported approaches (both use the `newsmlg2` library and validate the
output):

**A. `newsmlg2` + `scripts/emit-newsml.mjs`** (used by eikogram, eikopixel,
moxml, site-template):

```js
// scripts/emit-newsml.mjs
import { readFileSync } from "node:fs";
import { load as yamlLoad } from "js-yaml";
import { marked } from "marked";
import { emitNewsml, loadMarkdownPosts, validateOutput } from "newsmlg2";

const cfg = yamlLoad(readFileSync("spoke.yaml", "utf8"));
const n = emitNewsml({
  spoke: { id: cfg.id, name: cfg.name, base: cfg.base },
  posts: loadMarkdownPosts({ contentDir: cfg.contentDir }),
  outDir: cfg.outDir,
  renderBody: (md) => marked.parse(md, { async: false }),
});
const errors = validateOutput(cfg.outDir);
if (errors.length) { for (const e of errors) console.error(`newsml: ${e}`); process.exit(1); }
console.log(`newsml: ${n} item(s) -> ${cfg.outDir}`);
```

package.json: `"build": "astro build && node scripts/emit-newsml.mjs"`
(dependencies: `js-yaml`, `marked`, `newsmlg2` as appropriate).

**B. `scripts/emit-newsml.ts` over a shared pipeline** (used by
metanorma.org, which pre-renders AsciiDoc bodies through its own renderer
before calling `emitNewsml`).

Either way:

- **`spoke.yaml`** is required at the repo root:

  ```yaml
  id: example                 # local spoke id (used in guids/feed)
  siteId: example-org         # wire registry id, when it differs from id
  name: Example               # display name (the hub's origin chip label)
  base: https://www.example.org
  contentDir: src/pages/blog  # where the posts live
  outDir: dist/news-data
  guidPrefix: urn:ribose:news:  # publisher namespace; non-network sites use their own
  ```

  `id` names the spoke in the feed; **`siteId`** (or `hubSiteId`) is the wire
  registry `id` used in the notify-hub payload (the hub's dispatch guard
  rejects unknown ids; network category only — non-network sites omit it).
  If the registry id equals `id`, `siteId` may be omitted. **`guidPrefix`**
  is the publisher's GUID namespace (`urn:ribose:news:` by default; every
  non-network site sets its own, see [00](00-site-categories.md)).

- **Feed validation in the build**: `validateOutput(outDir)` is called after
  emission and non-zero errors fail `npm run build`. The CI must fail rather
  than deploy a malformed feed.
- **Tests for the emitter**: where the emission has custom logic, unit tests
  cover date → guid, slug, index/package structure.
- **News posts as the source**: the feed is generated from the same post
  collection as the news index and the RSS feed. Never maintain a separate
  list.
- **Content licence/rights per item**: state the site's CC BY 4.0 content
  licence (or item rights) in the article metadata if the emitter supports it.

## Registration in the wire registry (MUST — network category only)

The shared registry is `riboseinc/wire` → `registries/sites.yaml`, consumed
by the hub as `@riboseinc/wire/sites`. Register each new site there:

```yaml
- id: example-org            # registry id — this is the dispatch payload site id
  name: Example              # display name; the hub's origin chip key (lowercased)
  url: https://www.example.org
  newsml: https://www.example.org/news-data/newsml.xml
```

- **`id`** — the network id: `<name>-org` for organization sites, matching the
  spoke's `siteId`. It is the id the hub dispatch guard accepts and the id
  used by coverage/audit tooling (`site.repo` may be added when the repo
  cannot be inferred: `inferRepoFromSite` derives `<org>/<org>.github.io`
  from `https://www.<org>.org` by default, with overrides).
- **`name`** — the human display name. The hub derives the origin chip from
  it: chip id = name lowercased (`Example` → `example`).
- **`url`** — the canonical site origin (trailing slash optional; no path).
- **`newsml`** — the absolute URL of the `newsml.xml` index.
- The registry is the **single source of truth** for the network directory:
  adding a site = one registry PR + a wire tag (the hub pins the package to a
  wire tag and bumps the pin when a tag is cut). Existing entries are not
  edited for cosmetic reasons; URL changes are their own PR.

## Hub import side

- The hub's build fetches every registered site's `newsml.xml` index and item
  package over HTTPS (`spokeSource` in `www.ribose.com`), dedupes by guid,
  and renders the article on `www.ribose.com/news/<date>-<slug>/` with a
  canonical link back to the spoke and the origin label.
- **Origin chip**: the newsroom renders a chip per origin (name + symbol)
  from the hub's `public/suites/<chip-id>/symbol.svg` (and optional
  `symbol-dark.svg`). When a new site is registered, add its symbol to the
  hub repo in the same PR as the wire bump: take the site's favicon/mark,
  place it on a plate if needed, verify on both light and dark backgrounds,
  and name it with the lowercased origin name. If the origin string is
  special-cased, add it to `PRODUCT_MARKS` in `src/lib/identity.ts`;
  otherwise `suiteMark(origin.toLowerCase())` finds the file automatically.
- The hub re-imports feeds on push to `main`/`staging`, the daily schedule,
  and `repository_dispatch` from spokes. The hub skips a site whose feed is
  down only with a warning; feed uptime matters (the site is static; the feed
  ships with the site).

## Notify the hub on publish (MUST — network category only)

Each spoke's deploy workflow has a `notify-hub` job that runs after a
successful deploy and POSTs a `repository_dispatch` to the hub:

```yaml
  notify-hub:
    needs: deploy
    runs-on: ubuntu-latest
    permissions: {}
    steps:
      - name: Trigger the hub rebuild
        env:
          HUB_DISPATCH_TOKEN: ${{ secrets.HUB_DISPATCH_TOKEN }}
        run: |
          SITE_ID=$(node -e "const fs=require('fs');const t=fs.readFileSync('spoke.yaml','utf8');const m=t.match(/^(?:hubSiteId|siteId|id):\s*(\S+)/m);console.log(m?m[1]:'')")
          if [ -z "$SITE_ID" ]; then
            echo "::warning title=Hub dispatch skipped::Could not read site id from spoke.yaml."
            echo "- **Hub dispatch**: SKIPPED (could not read site id from \`spoke.yaml\`)." >> "$GITHUB_STEP_SUMMARY"
            exit 0
          fi
          if [ -z "$HUB_DISPATCH_TOKEN" ]; then
            echo "::warning title=Hub dispatch skipped::HUB_DISPATCH_TOKEN is not set for spoke \"$SITE_ID\"."
            echo "- **Hub dispatch (\`$SITE_ID\`)**: FAILED (HUB_DISPATCH_TOKEN is not set)." >> "$GITHUB_STEP_SUMMARY"
            exit 0
          fi
          STATUS=$(curl -sS -o /tmp/body -w "%{http_code}" -X POST \
            -H "Authorization: Bearer $HUB_DISPATCH_TOKEN" \
            -H "Accept: application/vnd.github+json" \
            https://api.github.com/repos/riboseinc/www.ribose.com/dispatches \
            -d "{\"event_type\":\"spoke-published\",\"client_payload\":{\"site\":\"$SITE_ID\"}}" || true)
          STATUS="${STATUS:-000}"
          if [ "$STATUS" -ge 200 ] && [ "$STATUS" -lt 300 ]; then
            echo "- **Hub dispatch (\`$SITE_ID\`)**: triggered hub rebuild (HTTP $STATUS)." >> "$GITHUB_STEP_SUMMARY"
          else
            MSG=$(tr '\n' ' ' < /tmp/body | head -c 200)
            echo "::warning title=Hub dispatch failed::Failed to trigger hub rebuild for \"$SITE_ID\" (HTTP $STATUS: $MSG)."
            echo "- **Hub dispatch (\`$SITE_ID\`)**: FAILED (HTTP $STATUS: $MSG)." >> "$GITHUB_STEP_SUMMARY"
          fi
```

Rules the job must satisfy (the hub's `dispatch-coverage` check analyses
spoke workflows against these):

1. **`event_type` is `spoke-published`** and the payload carries
   `client_payload.site` = the **wire registry id**.
2. **Read the site id from `spoke.yaml`** — never hardcode it in the
   workflow. Use `hubSiteId` / `siteId` preferred over `id` (see above). The
   only literal in the curl body is `"site":"$SITE_ID"`.
3. **Non-blocking and honest**: a failed/missing dispatch must not fail the
   Pages deploy and must not fail silently — emit a `::warning` annotation
   and a `$GITHUB_STEP_SUMMARY` line naming the spoke and failure reason
   (the `if ! curl …` / `|| true` + status capture pattern above).
4. **`HUB_DISPATCH_TOKEN`** is a repository secret on the spoke repo: a
   fine-grained PAT (or GitHub App token) with `contents: write` on
   `riboseinc/www.ribose.com` only — the same value copied into each spoke's
   repository secrets (org secrets cannot cross organisations). Rotate in all
   spokes together. **Never** commit the value.
5. If the token is missing, the job exits without failing the deploy and
   with a warning + summary line that the token is not set (this is the
   onboarding state until the secret is provisioned).
6. Dispatch only on the default branch's successful deploy (a push or
   dispatch-driven deploy that actually published the site).

## The hub's built-in feed surfaces (reference)

The hub itself (www.ribose.com) serves, for the whole network news stream:

- `/news-data/feed.xml` — RSS/Atom of the hub news stream
- `/news-data/feed.json` — ninjs-style JSON feed
- `/news-data/newsml.xml` — NewsML-G2 index generated by the hub

Spokes do not mirror these; spokes publish their **own** feed at
`/news-data/newsml.xml` in the shape above. On a spoke's news page, feed
links are shown as icon + name only.

## Checklist for a new spoke

Steps 5–9 are network-only; every category does steps 1–4.

1. `spoke.yaml` exists with `id`, `name`, `base`, `contentDir`, `outDir`
   (and `siteId` if the registry id differs).
2. `npm run build` emits and validates `dist/news-data/newsml.xml`.
3. The emitted index lists every non-draft post with the right guid, date,
   canonical link; the item XML includes the body.
4. `scripts/site-conformance-check.mjs` passes (includes the
   `/news-data/newsml.xml` route check).
5. `riboseinc/wire/registries/sites.yaml` has the entry (id, name, url,
   newsml); a wire tag includes it and the hub pin is bumped.
6. The hub has `public/suites/<chip-id>/symbol.svg` for the origin chip.
7. The spoke repo has an `HUB_DISPATCH_TOKEN` secret, and the `notify-hub` job
   is present, non-blocking, and reads the site id from `spoke.yaml`.
8. Run the spoke deploy; the hub receives `repository_dispatch` and the
   article appears at `www.ribose.com/news/<date>-<slug>/` with the origin
   chip and a canonical link back to the spoke.
9. The site's news index shows the feed icon links (RSS/JSON/NewsML-G2) and
   no prose about feeds.
