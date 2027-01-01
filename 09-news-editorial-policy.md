# 09 — News editorial policy (what is newsworthy)

The news index is not a log. It is the project's public record of things worth a reader's time — the standard to aim for is a top-tier engineering blog (GitHub's blog is the reference the owner named): every post is a **feature article** about something that matters, written so a newcomer understands why.

This policy applies to every category in [00-site-categories.md](00-site-categories.md) on the site's own news index; the hub republishes network posts, so a weak post on a spoke is a weak post on ribose.com.

The writing standard this policy is judged against is the Ribose human style: [feature articles, introductions and release announcements](https://github.com/riboseinc/branding/blob/main/style/feature-articles.md) and [press releases](https://github.com/riboseinc/branding/blob/main/style/press-release.md).

## The rule

**One post, one newsworthy thing, told in full.**

A post is newsworthy when a reader who has never heard of the project can answer, after reading it: *what changed, why it matters to me, how it works, and what I can do with it today.* If the only thing that changed is a version number, it is not a post — it is a changelog entry.

## Post categories and minimums

| Category | What it covers | Minimum length | Required contents |
| --- | --- | --- | --- |
| **Launch / announcement** | A new project, product, org site, or a major milestone (1.0, a standard published, a foundation) | **2,000 words** | The problem; what it is; how it works (the model/architecture); the ecosystem; what exists today; getting started with real commands; status, honestly stated; links |
| **Feature release** | A capability a user can adopt | **800 words** | The user story; what the capability does; how it works; a real example or before/after; availability and upgrade; limits |
| **Engineering deep dive** | A problem, the design, the evidence | **800 words** | The problem with numbers; the options considered; the design; benchmarks/results with method; what it means for users; reproducibility |
| **Standards / specification milestone** | A spec published, adopted, or a conformance result | **800 words** | What the spec says; who it serves; how it was validated; links to the normative text; adoption status |
| **Case study / adoption** | A real deployment or user outcome | **800 words** | The user and their problem; what they deployed; measured outcome; quotes only if real and permitted |
| **Security advisory** | A vulnerability or a security-relevant fix | as needed |Affected versions; impact; fix and upgrade path; CVE/ID; credit; timeline |

A post that fits none of these categories does not ship as a post.

## Title rules

- The title names the **outcome or the subject**, never a bare version: "Zero-copy restores cut restore time by 40%", not "v0.3.77 released".
- No "release notes", "weekly update", "status update", "changelog", "what's new", "news", "update" as the subject of a title.
- No version number as the leading token. A version may appear in the title only when the post is the digest of a release train ("LimniFS engine 0.3.73–0.3.86: smaller vaults, faster restores").
- No site plumbing: nothing about the website, the feed, the blog, the domain, the redesign, the favicon, "goes live", "welcome", "hello world".
- Sentence case; specific; under ~90 characters.

## Release trains, not release notes

Patch and minor releases are changelog entries. When a burst of releases adds up to a story, write **one digest post per train**:

- The digest names the span in the title, states the through-line (what the train achieved), gives the evidence (benchmarks, bug classes fixed, behaviour changes), and links to the changelog and the compare views for the per-version detail.
- The per-version notes stay in the changelog. If per-version posts already exist, fold them into the digest and redirect their URLs to the digest's anchor — never leave a published URL 404ing.
- Rate limit: at most **two release-related posts per week per project**. If there are more releases than that, they belong in the changelog until a train is worth a digest.

## Body rules

- Frontmatter: `title`, `date`/`pubDate`, `description` (one or two sentences that stand alone in a feed), `author`/`authors`; optional `tags`.
- One `h1` (from the title); headings in a strict hierarchy; no duplicated title heading in the body.
- Real examples: commands that work against the shipped version, code that compiles, output that was actually produced.
- Numbers with method: "40% faster" says on what corpus, compared to what, measured how.
- State limits and status honestly. Early is early; roadmap is roadmap.
- No feed plumbing, no hub mechanics, no ingestion talk in prose.
- No placeholders, "coming soon" sections, TODOs, lorem ipsum, or empty sections.
- Every link resolves; every canonical URL is the final URL (no redirect stubs) — for Astro's directory pages that means the trailing slash (`/blog/<date>-<slug>/`), set explicitly in the emitter because `newsmlg2` derives the canonical without one; every image has alt text.

## URL and history rules

- A published URL is forever: if a post is consolidated, removed from the index, or rewritten, its URL redirects (301 or meta-refresh) to the digest or the replacement; it never 404s.
- Material corrections to a published post add a dated correction note at the top; do not silently rewrite history.
- Removing a post from the feed is a retraction: use the feed's withdrawal semantics (`pubstatus="withdrawn"` / `retracted`) so the hub de-lists it cleanly rather than keeping a stale copy.

## The quality gate

Every site runs `news-quality-check` in CI (a `WARNING` first, blocking once a site is cleaned up). It checks the built site and the emitted feed:

| Check | Rule |
| --- | --- |
| Title subject | Fails on version-only titles and on plumbing words (release notes, weekly update, status update, changelog, what's new, welcome, goes live, redesign, blog, feed, site) |
| Length | Launch posts ≥ 2,000 words of prose; every other post ≥ 800 words (sites may set a transitional floor of 500 during cleanup) |
| Release rate | No more than 2 release-related posts per rolling 7 days |
| Series throttle | No more than 2 posts sharing a 3-word title prefix within 7 days |
| Canonical resolution | Every canonical in the feed returns 200 without a redirect; the article page exists |
| Duplicates | No duplicate or near-duplicate titles within the site |
| Feed hygiene | Feed lists every non-draft post, no withdrawn items, guids stable, dates ISO 8601 |

Output is a per-post report (site, date, title, flags) so an editor can act on it; it does not rewrite content.

**Implementation.** The network-wide report is `scripts/news-quality-check.mjs` in `riboseinc/www.ribose.com` (`npm run audit:news-quality`; helpers in `scripts/news-quality.mjs`, unit-tested). It reads every feed in the wire registry, fetches each canonical page, and prints the report; the weekly `news quality` workflow runs it advisory (`--no-fail`) and uploads the report. A site being cleaned up copies the helpers into its own CI and drops `--no-fail` once its report is clean.

## Cleaning up an existing news index

Use this procedure when a site's news has drifted (the network audit of 2026-12-26 found 223 of 515 posts version-titled, 134 under 300 words, 13 release-train clusters, 2 "welcome"/"goes live" posts, and 13 redirect-stub canonicals):

1. **Meta posts** — delist; redirect to About or the first real post.
2. **Redirect-stub canonicals** — make every feed canonical the final URL (trailing-slash policy applied consistently).
3. **Duplicates** — merge; redirect the loser.
4. **Release trains** — one digest per train; fold the per-version posts in; redirect them to the digest anchor; keep the changelog as the per-version record.
5. **Short posts** — rewrite into a feature article or fold into a digest, shortest first. A short announcement survives only if it points at a substantive post.
6. **Re-import** — after each site merges, the hub rebuilds (notify-hub or schedule) and the network audit + link check confirm: feed counts, no withdrawn items, no redirect canonicals, no broken internal links.

Do not rewrite history for its own sake: posts older than the policy that are accurate and newsworthy stay as they are; only the categories above are cleaned.

## Editorial checklist (per post)

- [ ] One newsworthy thing; category chosen; minimum length met (prose, not code)
- [ ] Title names the outcome; no version-only or plumbing words
- [ ] First paragraph tells a newcomer what changed and why it matters
- [ ] Real example / evidence with method; commands tested
- [ ] Status and limits stated honestly
- [ ] No feed/hub/ingestion prose; no placeholders
- [ ] Links resolve; canonical is the final URL; alt text present
- [ ] Added to the news index, RSS and NewsML feed by the same source (never by hand)
