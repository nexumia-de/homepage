---
type: Checklist
title: Owner checks
description: What only the owner can do or confirm for this repository - settings, legal details, registrations.
tags: [owner, checklist, settings, legal]
generated: { by: claude-code/2, at: 2026-11-22T00:00:00Z }
---

Agents add to this list instead of asking; tick or delete an item when
it is done.

# Repository settings (#5)

- [x] Import the ruleset: Settings → Rules → Rulesets → New ruleset →
  Import a ruleset → `.github/rulesets/main.json`. Do this after the
  pull request that adds it is merged, so that `check` has run once. (phone 2026-12-01, read-only GitHub API: ruleset "protect main" is active on the default branch and requires `check`)
- [x] Dependabot: Settings → Advanced Security → enable *Dependabot
  version updates* if it is off (the file `.github/dependabot.yml` is
  there). (phone 2026-12-01: on - Dependabot's pull request #10 was merged on 2026-11-30)

# Legal notice and privacy notice (#2)

Why: [decision](decisions/legal-pages.md). Not legal advice; have the
texts checked if in doubt.

- [ ] `site/imprint.html`: replace every `<span class="todo"
  data-owner-todo>…</span>` with your first and last name, a postal
  address where mail reaches you (no P.O. box), an email address and a
  second quick contact (phone number or contact form). Then delete the
  `<p class="notice" data-owner-todo>` paragraph. CI warns while a
  placeholder is left. Best done before merging the pull request, or
  right after.
- [ ] Decide whether "Responsible for the content (§ 18 (2) MStV)"
  stays; it is only required for journalistic-editorial content and
  harmless otherwise.
- [ ] Cloudflare dashboard: keep Web Analytics, Logpush and Workers
  Logs off for `nexumia.de`, or tell an agent to update
  `site/privacy.html`. Confirm that the Cloudflare data processing
  addendum applies to your account (it is part of the self-serve
  terms) and that Cloudflare is still listed under the EU–US Data
  Privacy Framework.
- [ ] games.nexumia.de (LocalGameGalaxy) and flatpak.nexumia.de
  (phosh-apps): add a footer link to `https://nexumia.de/imprint` and a
  privacy text of their own that describes their hosting and what they
  process. Not done here because it is outside this repository.

# Name and logo (#3)

Why: [decision](decisions/trademark.md).

- [ ] Search once for older marks named "Nexumia" (free): DPMAregister
  (<https://register.dpma.de/>) and TMview (<https://www.tmdn.org/tmview/>),
  classes 9, 41 and 42. If there is a hit for similar goods, reopen the
  decision before the name spreads further.
- [ ] If you want the registration anyway: file the word mark online at
  the DPMA (DPMAdirektWeb). That needs your name, address and the fee,
  so only you can do it.
