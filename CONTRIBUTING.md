# Contributing

Thank you for helping build a hub that belongs to fans. You do not need to be a programmer: design, documentation, catalog stewardship, dub verification, translation and moderation are all real contributions.

## Before you start

1. Read the non-negotiable rules in [README.md](README.md) and [GOVERNANCE.md](GOVERNANCE.md). Proposals that break Tier 1 (piracy links, paywalls, data selling, stipends) will be closed.
2. Check existing issues/discussions so effort isn't duplicated.
3. For anything large, open a proposal issue first and let the community discuss scope before you build.

## Hard rules for every contribution

- **Legal data only.** Use official public APIs and open datasets within their terms. No scraping that violates a platform's ToS, no unauthorised data harvesting, no piracy sources — in code, data, docs or examples.
- **Privacy by design.** External tracker data is only ever used, with the user's OAuth permission, to sync that user's own progress. Never aggregate external lists into rankings/analytics.
- **AGPL-3.0-or-later.** By contributing you agree your work is licensed under the project licence.
- **AI-assisted work is allowed** — and you are fully accountable for it: review it, test it, understand it, and say in the PR how you verified it.

## Pull requests

- Small, focused PRs merge fastest. Explain *why*, not just *what*.
- Include tests/verification steps where applicable.
- UI changes: include screenshots (desktop + mobile, dark mode).
- API/sync changes: explain rate-limit, retry and failure behaviour (see docs/architecture-api-sync.md).

## Catalog / data contributions

- Franchise bundles contain every tied entry by default (seasons, movies, OVAs, specials, spin-offs).
- Dub records: one record per entry per language; add your vote instead of a duplicate. No proof links, no streaming links — platform name as plain text only.
- Report wrong/missing data via the data issue template; stewards log every fix publicly.

## Getting recognised

Contributors are credited in release notes and the contributors list. There are no paid roles — see GOVERNANCE.md.
