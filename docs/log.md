# Directory Update Log

## 2026-12-01
* **Update**: [Owner checks](owner-checks.md): checked through the read-only GitHub API by an agent on the owner's phone: the ruleset requiring `check` is imported and active, and Dependabot version updates are on (#10). The legal, Cloudflare and trademark items stay with the owner.

## 2026-11-22
* **Creation**: [No trademark registration for now](decisions/trademark.md), #3: "Nexumia" and the couch logo are not registered for now (cost and enforcement out of proportion for a free project without a known conflict); the legal notice gets a section "Name and logo"; the decision names the events that reopen it and the owner's one-time search.
* **Creation**: [Legal notice and privacy notice](decisions/legal-pages.md), #2: `site/imprint.html` and `site/privacy.html` in the site's design, linked from every footer. The privacy text describes what the site really does (static files on Cloudflare Workers, no cookies, scripts, analytics or third-party requests). One legal notice for all nexumia.de sites, privacy notices per site. Name, address and contact are placeholders marked `data-owner-todo`; what the owner fills in is in [owner checks](owner-checks.md).
* **Creation**: [Checks before deploy](checks.md), [Dependencies](dependencies.md), [Owner checks](owner-checks.md), #5: the workflow gets a job `check` that `deploy` needs (REUSE, html-validate, linkinator for internal links, assets and anchors, `wrangler deploy --dry-run`); tools pinned in `tools/package.json`, which is also the one place for the wrangler version; Dependabot for actions and tools; `.github/rulesets/main.json` requiring `check`; `AGENTS.md` importing the toolkit's core rules. The new HTML check found one real error (`aria-label` on a `pre`), fixed in its own commit.
