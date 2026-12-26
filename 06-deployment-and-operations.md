# 06 — Deployment and operations

How Ribose product sites are built, gated, deployed, and kept healthy.

## Hosting model

- **GitHub Pages**, deployed by GitHub Actions from an org repository named
  `<org>/<org>.github.io` (e.g. `eikogram/eikogram.github.io`,
  `metanorma/metanorma.org`, `rnpgp/rnpgp.org`).
- **Custom domain** via `public/CNAME` (single line, e.g. `www.example.org`)
  and the repository's Pages settings; DNS at Cloudflare as CNAME to
  `<org>.github.io`.
- **HTTPS is enforced** on the custom domain once the certificate is
  provisioned (GitHub Pages → Enforce HTTPS). A custom domain with a broken
  certificate is a deploy defect: the site is unreachable over
  `https://www.<domain>` even though `https://<org>.github.io` serves.
- Both `www.` and the apex resolve; one is canonical (prefer `www.` for
  parity with `www.ribose.com` and `www.metanorma.org`); the other redirects.
- Static output only: `dist/` is uploaded as a Pages artifact; no server
  runtime, no database.

## Workflows

Every site repository has:

### `deploy.yml` — build, check, deploy, notify

- Triggers: `push` to the default branch (`main`, or the repo's declared
  default branch — make sure the repo's **default branch is `main`**),
  `workflow_dispatch`, and optionally a schedule for build-drift detection.
- `permissions`: `contents: read`, `pages: write`, `id-token: write` for the
  deploy jobs; `{}` for the notify-hub job.
- `concurrency: { group: pages, cancel-in-progress: false }` — never cancel a
  production deploy in flight.
- Steps (build job):
  1. `actions/checkout@v6`
  2. `actions/setup-node@v6` with `node-version: 24` (or `withastro/action@v6`
     which provisions Node 24) and `cache: npm`
  3. `npm ci`
  4. `npm test` (if the repo has tests)
  5. `npm run build` — produces `dist/` including `/news-data/`
  6. `npm run check:conformance` — the network baseline checker
  7. `actions/upload-pages-artifact@v4` (`path: dist`)
- Deploy job: `actions/deploy-pages@v5` in the `github-pages` environment.
- `notify-hub` job after deploy — see
  [05-newsml-and-news-network.md](05-newsml-and-news-network.md).

### `ci.yml` / `build.yml` — pull-request gate

- On `pull_request`: install, build, test, `check:conformance` — the same
  gates as deploy, without deploying.
- CodeQL scanning and/or `astro check`/eslint are encouraged.
- A PR may only merge when the build, tests and conformance are green.

### `links.yml` — link checker (SHOULD)

- lychee on push/PR and a weekly/daily schedule; exclusions live in
  `.lycheeignore` (rate-limited hosts, deliberately unreachable archives),
  not by weakening content.
- Link checking failures are triaged: fix the link or exclude the host with a
  comment.

## Conformance gate (MUST)

`scripts/site-conformance-check.mjs` (carried in every site repo, copied from
`riboseinc/site-template` and `riboseinc/www.ribose.com`) enforces the
network baseline against `dist/` or a deployed URL:

- Required routes: `/`, `/privacy/`, `/terms/`, 404 handling, sitemap, robots,
  `/news-data/newsml.xml`.
- Home chrome: `<footer>`, Ribose attribution, copyright line, ribose.com
  link, GitHub link, theme toggle, mobile nav control, content-licence link.
- Internal link integrity: every local href resolves.

It runs in CI after every build and before every deploy. The 16 checks encode
the **network** attribution wording; for secret, customer and SDO/community
sites ([00](00-site-categories.md)) the same routes and chrome are required with
the owner's attribution and copyright in place of the Ribose line, and with no
network surface (no registry entry, hub chip, dispatch secret or notify job). It can also be run
against production:

```sh
node scripts/site-conformance-check.mjs --url https://www.example.org
```

The network-wide audit (`npm run audit:conformance` in
`riboseinc/www.ribose.com`) runs the same checker against every registered
site. See `riboseinc/site-template/docs/conformance.md` for the full check
reference and CLI options, and
[07-conformance-checklist.md](07-conformance-checklist.md) for the extended
guidelines checklist.

## Secrets

- `HUB_DISPATCH_TOKEN` — per-repository secret on each spoke repo: a
  fine-grained PAT (or GitHub App token) with `contents: write` on
  `riboseinc/www.ribose.com` only. The same value is copied into every spoke
  repo's secrets. Rotation: update all spokes together.
- No other secrets are needed for a static site. If a site adds a
  build-time secret (e.g. API token for an upstream fetch), it is stored in
  repository secrets, referenced only via `${{ secrets.NAME }}`, never
  printed, and documented in the site README.
- Never commit secrets; never put secrets in workflow `run:` literals.

## Branch and release policy

- **All changes through PRs.** No direct commits to the default branch; no
  agent pushes to protected branches without an explicit owner instruction.
- PRs are squash-merged or rebase-merged per the repo's convention; the
  branch must be up to date and checks green.
- **Release tags and versions are the owner's decision** — the owner cuts
  versions/tags and dispatches release workflows. Never bump a product's
  version number or push a tag unilaterally; follow the project's release
  workflow where one exists.
- Never commit build output, node_modules, caches, or local worktrees.
- No AI attribution trailers in commit messages; the author is a real person
  / the repo's configured owner.

## Domains and certificate operations

- **Add a custom domain**:
  1. `public/CNAME` in the repo (e.g. `www.example.org`).
  2. DNS: `www.example.org` CNAME → `<org>.github.io`; apex A/AAAA or CNAME
     via the DNS provider (Cloudflare handles apex flattening). The org's
     standard wildcard may already point names at GitHub Pages.
  3. GitHub Pages settings: custom domain = the canonical host; wait for the
     certificate to provision (usually minutes; may take hours).
  4. Enable **Enforce HTTPS** once the certificate is active; verify:
     `curl -sI https://www.example.org` returns 200 and the certificate
     includes the host.
- **Verify after every domain change** with both the `www.` and apex hosts;
  a host with an untrusted certificate is a P0 deploy failure (the
  `*.github.io` certificate is served until the custom-domain cert is
  provisioned — do not "fix" by disabling HTTPS).
- `www.ribose.com` (the hub) is on Cloudflare Pages, not GitHub Pages; the
  hub's own deploy workflow is the model for a Pages-style deploy with
  dispatch guard and `WIRE_REFRESH`.

## Version alignment

- The uniform stack targets are checked by
  `riboseinc/www.ribose.com/scripts/stack-versions-check.mjs` and the
  alignment sweep; a new site adopts the targets at creation and follows
  bumps in the normal cycle.
- Wire registry tags: the hub pins `@riboseinc/wire` to a git tag; when a new
  site is registered the registry PR merges, a new wire patch tag is cut by
  the owner/normal process, and the hub pin is bumped in the same cycle.
- No dependency is added without a reason in the PR description.

## Monitoring and maintenance

- **Deploy health**: every deploy run must be green; a failed deploy blocks
  the site's previous good state (Pages keeps the last successful artifact) —
  fix forward with a PR.
- **Link health**: the links workflow surfaces external breakage; fix or
  exclude with justification.
- **Content freshness**: the daily hub build re-imports feeds; a spoke whose
  feed goes missing shows up in the audit (`audit:conformance`,
  `check:dispatch-coverage`).
- **Dispatch coverage**: `npm run check:dispatch-coverage` in the hub audits
  every registered spoke's workflow for the spoke.yaml-driven, non-blocking
  notify-hub step and recent dispatch activity; new spokes must pass it.
- **Renovate/dependabot** proposals are reviewed like any PR; version
  floor/pin decisions belong to the owner.
- **Incident/rollback**: revert the offending commit via a PR (Pages redeploys
  the last good build); for a bad data/feed change the site's own repository
  is the rollback point. Record post-incident fixes in the PR.
