# 08 — Onboarding runbook: a new Ribose product site

Use this runbook when a new Ribose project/org has an org name and needs its
public site (like `selagraph`, `eikomatrix`, `eikopixel`, `moxml`, `arrolio`).
It assumes the org exists (or will be created) on GitHub and the product has
at least a repository with a README.

Order of work: the site exists before the wire entry, and the wire entry
exists before the hub import. Every step has a verification command.

## 0. Category, then prerequisites

Decide the site's **category** first ([00](00-site-categories.md)):
**network**, **affiliated but secret**, **affiliated by customer**, or
**affiliated by SDO / community**. Everything in this runbook about structure
(pages, content, UX, feeds, conformance) applies to all four. Steps marked
**network-only** — the wire registry entry, the portfolio suite, the origin
chip, the `HUB_DISPATCH_TOKEN` secret and the notify-hub job — are done *only*
for network sites; for the others they are forbidden, and a secret site must
additionally carry no Ribose reference anywhere.

## 0b. Prerequisites and identity

Decide, and write down in the PR:

- **Org / repo** — `<org>`; the site repo is `<org>/<org>.github.io`
  (public). Default branch `main`.
- **Domain** — `www.<org>.org` (or the product's actual domain). Apex and
  www both resolve to GitHub Pages; `www.` is canonical.
- **Registry id** — `<name>-org` (e.g. `eikopixel-org`), matching the pattern
  of existing sites (`eikogram-org`, `limnium-org`, `semalume-org`).
- **Display name** — the capitalized product name (`Eikopixel`); the hub's
  origin chip id is this lowercased (`eikopixel`).
- **Spoke id** — the local id in `spoke.yaml` (usually the lowercase name).
- **Positions** — one-sentence description; problem; model; siblings;
  licence; status. These become the home page, About page, and launch post.
  Read the product's READMEs and design docs; never invent facts.

## 1. Create the site repository

**Existing org with a site repo**: work in a PR against the repo's default
branch.

**New repo**:

- Create `<org>/<org>.github.io` (public, default branch `main`).
- Either click **Use this template** on `riboseinc/site-template`, or copy the
  scaffold conventions (Astro 7 + Vite 8 + Tailwind 4 + Vue + Tailwind
  tokens): `astro.config.mjs`, `package.json`, `tsconfig.json`,
  `.gitignore`, `public/`, `scripts/emit-newsml.mjs`,
  `scripts/site-conformance-check.mjs`, `spoke.yaml`,
  `.github/workflows/deploy.yml`.
- Keep the changes in a PR (`feat/site` branch) and merge after checks pass.

Rename/customize:

- `package.json` name, `astro.config.mjs` `site` (canonical URL),
  `spoke.yaml` (`id`, `name`, `base`, `contentDir`, `outDir`, and `siteId`
  when the registry id differs).
- `public/CNAME` = canonical host (`www.<org>.org`); `public/robots.txt`
  with `Sitemap: https://www.<org>.org/sitemap-index.xml`.
- Favicon/mark, OG image (1200×630), `public/manifest.webmanifest` if icons.
- Base layout: `lang`, title pattern, canonical/OG/Twitter/JSON-LD, theme
  init script (site-specific localStorage key), skip link.

## 2. Content (before the site can be called done)

- **Home** — hero thesis + one-sentence description + artifact/example +
  feature/model points + latest news + CTAs (see
  [01](01-information-architecture.md), [02](02-content-and-editorial.md)).
- **About** (`/about/`) — what, problem, model, name/logo meaning, Ribose,
  licence, status, links.
- **News index** (`/blog/` or `/news/`) + **launch post**
  `/blog/YYYY-MM-DD-introducing-<name>.md` — **≥ 2,000 words**; sections per
  [02](02-content-and-editorial.md); real install commands; honest status.
  Frontmatter: title, date/pubDate, description/excerpt, author(s).
- **Privacy** (`/privacy/`) and **Terms** (`/terms/`) — real text: no
  analytics, theme localStorage key, GitHub Pages hosting, contact; CC BY 4.0
  content licence, software licences, trademark, external links.
- **404** — friendly, noindex, no canonical, links home.
- **Look** — light/dark tokens, mobile nav, theme toggle, skip link, focus
  states, responsive to 320 px (see [03](03-design-and-accessibility.md)).
- **Tier 2+** (if software is released): `/docs/` (getting started, install,
  reference), projects/software register, contribute page, changelog/release
  posts, search.

Verification:

```sh
npm ci
npm run build
npm run check:conformance      # must be 16/16
npm test                       # if the repo has tests
```

## 3. NewsML-G2 feed

- Add/confirm `spoke.yaml`.
- Add `scripts/emit-newsml.mjs` (or the site's emitter) and wire it into the
  build: `"build": "astro build && node scripts/emit-newsml.mjs"` (add
  `pagefind --site dist` before emission if the site uses search).
- Dependencies: `newsmlg2` (plus `js-yaml`, `marked` for the Markdown
  emitter) in devDependencies as the site's convention.
- Validate: `dist/news-data/newsml.xml` exists; `validateOutput` passes in
  the build; the index lists every non-draft post with the right guid, date,
  canonical link; article package XML exists with the body.
- News index shows the feeds as icon + name (RSS/JSON/NewsML-G2), no prose.

Verification:

```sh
ls dist/news-data/newsml.xml
head -40 dist/news-data/newsml.xml | grep -E "guid|headline|link"
curl -sI https://www.<org>.org/news-data/newsml.xml   # after deploy
```

See [05-newsml-and-news-network.md](05-newsml-and-news-network.md) for the
full contract.

## 4. Deploy workflow and Pages

- `.github/workflows/deploy.yml`: build → test → `check:conformance` →
  upload artifact → deploy-pages; after deploy the `notify-hub` job reading
  the site id from `spoke.yaml` (see [05](05-newsml-and-news-network.md)).
- `.github/workflows/ci.yml` (or build.yml) on PRs: same gates without deploy.
- Permissions least privilege; concurrency group `pages`, do not cancel
  in-progress.
- Set the repo's default branch to `main` (a repo whose default is a feature
  branch is a defect — PRs and clones land in the wrong place).
- GitHub Pages: Settings → Pages → Source = GitHub Actions; custom domain =
  canonical host; wait for the certificate; **Enforce HTTPS**.
- DNS: `www.<org>.org` CNAME → `<org>.github.io` (plus apex).

Verification:

```sh
curl -sI https://www.<org>.org/ | head -1                  # 200/301 → 200
curl -sI https://<org>.github.io/ | head -1
openssl s_client -connect www.<org>.org:443 -servername www.<org>.org </dev/null 2>/dev/null \
  | grep -E "subject=|Verify return code"
```

The certificate must be for the custom domain (or cover it); if the
certificate is `*.github.io` only, wait for provisioning / re-request the
custom domain in Pages settings.

## 5. Register in the wire and the hub (network-only)

1. **`riboseinc/wire`** — add to `registries/sites.yaml`:

   ```yaml
   - id: <name>-org
     name: <Display Name>
     url: https://www.<org>.org
     newsml: https://www.<org>.org/news-data/newsml.xml
   ```

   PR → merge → new wire patch tag (follow the wire tag series; the hub pins
   the package to a tag).
2. **`riboseinc/www.ribose.com`** — PR:
   - bump `@riboseinc/wire` pin to the new tag (and the lockfile `resolved`
     sha update, as prior bumps do),
   - add the origin chip: `public/suites/<chip-id>/symbol.svg` (plus
     `symbol-dark.svg` when the mark needs one) — take the site's mark,
     plate it if needed, verify legible in light and dark; name by the
     lowercased `name` (add to `PRODUCT_MARKS` in `src/lib/identity.ts` only
     if a custom mapping is needed),
   - let CI build + tests pass (the dispatch-coverage spec is registry-derived).
3. **Secret** — on the spoke repo:

   ```sh
   gh secret set HUB_DISPATCH_TOKEN --repo <org>/<org>.github.io   # value = hub dispatch PAT
   gh secret list --repo <org>/<org>.github.io
   ```

4. **Notify-hub** — the deploy workflow's `notify-hub` job must pass the
   hub's `dispatch-coverage` analysis:

   ```sh
   # in riboseinc/www.ribose.com
   npm run check:dispatch-coverage -- --only <name>-org --no-fail
   ```

## 6. End-to-end verification

Network sites verify the hub import below; non-network sites stop at step 4 of
the verification (their own feed, pages and conformance) and must confirm that
nothing about them appears on ribose.com.

After the site's deploy and the hub's deploy:

- `https://www.<org>.org/news-data/newsml.xml` returns 200 and lists the posts.
- Trigger a spoke deploy (`gh workflow run deploy.yml --repo <org>/<org>.github.io`);
  the `Notify the hub` job succeeds (dispatch) and a hub
  `spoke-published` deploy run runs and succeeds.
- `https://www.ribose.com/news/` shows the post(s) with the origin chip.
- The hub article page `/news/<date>-<slug>/` renders with a canonical link
  back to the spoke and the origin label.
- `node scripts/site-conformance-check.mjs --url https://www.<org>.org` → all
  passed (16/16); run the extended checklist in
  [07-conformance-checklist.md](07-conformance-checklist.md).
- Run the network audit for the new id:
  `npm run audit:conformance -- --only <name>-org` (in the hub repo).

## 7. Close out

- [ ] PRs merged (site, wire, hub); no worktrees or temp branches left.
- [ ] Default branch is `main`; branch protection sane.
- [ ] `HUB_DISPATCH_TOKEN` set; notify-hub green on a real deploy.
- [ ] Hub feed contains the new site's posts; chips render in light and dark.
- [ ] Links workflow green on the new repo (or exclusions documented).
- [ ] Site README lists the site's URLs, commands, and any deviations (SHOULD
      that were skipped with reasons).

## Appendices

### A. What to check when "the site exists but is not proper"

Common gaps found on fast-built sites:

| Symptom | Fix |
| --- | --- |
| No `/about/` page | Write a real About page ([02](02-content-and-editorial.md)); link it in nav/footer. |
| No `/blog/` or `/news/` | Create the news index from the existing post source; add a launch post if none exists. |
| Intro post is a stub (< 2,000 words) | Expand it to the launch-announcement standard ([02](02-content-and-editorial.md)); do not pad — add the missing model/ecosystem/status/install sections from the product's docs. |
| No NewsML feed | Add `spoke.yaml`, emitter, build step, validation, conformance route check ([05](05-newsml-and-news-network.md)). |
| No notify-hub / secret | Add the job + secret per [05](05-newsml-and-news-network.md). |
| Missing footer chrome | Add the mandatory footer block (attribution, copyright, CC BY 4.0, legal, GitHub). |
| Feed plumbing prose on the site | Delete the prose; replace with icon + name links. |
| Placeholder legal text | Replace with the real privacy/terms text. |
| Custom domain certificate broken | Pages custom domain + CNAME; wait for/re-request the certificate; enforce HTTPS. |
| Default branch is not `main` | Set default branch to `main`; make deploy trigger match. |
| Not registered | Wire registry PR → tag → hub pin + chip; verify end-to-end. |

### B. Commands cheat-sheet

```sh
# site
npm ci && npm run build && npm run check:conformance && npm test
node scripts/site-conformance-check.mjs --url https://www.<org>.org

# hub (in riboseinc/www.ribose.com, on a worktree off main)
npm run audit:conformance -- --only <name>-org
npm run check:dispatch-coverage -- --only <name>-org --no-fail

# secrets
gh secret set HUB_DISPATCH_TOKEN --repo <org>/<org>.github.io
gh secret list --repo <org>/<org>.github.io

# trigger + observe
gh workflow run deploy.yml --repo <org>/<org>.github.io
gh run list --repo <org>/<org>.github.io --workflow=deploy.yml --limit 3
gh run list --repo riboseinc/www.ribose.com --workflow=deploy.yml --limit 5
```
