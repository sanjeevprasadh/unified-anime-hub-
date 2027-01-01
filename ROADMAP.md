# Roadmap (community-evolvable, no rigid deadlines)

Features are not a closed list. The community can propose, reprioritise, or retire features by consensus, inside the Tier 1 constitution (see GOVERNANCE.md).

## Phase 0 — Foundation (now)

- Publish this repository, README, governance, conduct and contribution rules.
- Publish the master planning guide as readable docs/wiki.
- Announce the idea to fans; invite developers, designers, creators and stewards.
- Decide final name, tech stack, and hosting/ledger setup in public.

## Phase 1 — Core foundation & workspace MVP

- Catalog with per-entry Internal IDs and external ID mapping (AniList/MAL/Kitsu/MangaUpdates/AniDB/IMDb/TMDb) bootstrapped from legal open mapping datasets.
- Cross-tracker sync manager (official APIs, OAuth, 1.0–10.0 decimal scoring with conversion, +1 quick actions, offline-safe retry queue, local cache).
- Cross-Tracker Mismatch Hub with master-tracker bootstrap and manual-approval alignment.
- Seasonal airing calendar with separate sub/dub release times + manga/manhwa release alerts, timezone conversion, spoiler-safe tags.
- Sync loss report, list health check, user-fixable ID mappings, visible sync log with undo (see docs/internal-tracker-principles-and-plan.md).
- Advanced multi-filter search; watch/read pace estimator; list sorting/custom shelves.
- Import/export: MAL XML, AniList JSON, CSV/JSON backup.
- Direct franchise relationship links on entry pages.

## Phase 2 — Community data layer

- Franchise bundling with bundled/unbundled profile toggle and push-out entries.
- Crowdsourced regional dub verification (3-step, anonymous voting).
- Server-stored multi-source ratings with refresh timestamps.
- Studio/director/staff explorer; OP/ED theme credits (text only).
- Merchandise/collection showcase (external HTTPS image links only, allowlist, report tool).
- Episode discussions/reviews (spoiler-safe), opt-in activity stream, explainable recommendations, private tags/notes.
- Catch-up queue, hiatus-return alerts with pause notes, decimal chapters, bulk editing with preview/undo.

## Phase 3 — Showcase & fandom

- Ranked top shelves, character rankings, public profile themes + sandboxed custom CSS.
- Seasonal/year-end recap cards and shareable stat/3×3/tier-list images (privacy-first, computed on-device where external data is involved).
- Manga pickup indexer, watch-order guides + interactive sequel/prequel story map, seiyuu cross-matrix, trace.moe scene-search bridge.
- Community moderation governance tooling; community-voted Anime Awards (open nominations, anonymous voting, public tallies).

## Phase 4 — Native tracker parity & apps

- Optional native tracker as an equal peer on the same Internal IDs (never forced).
- Adapted light/web novel tracking gate (only titles with released/confirmed anime/donghua adaptations).
- Open database dumps.
- Cross-platform apps (Android, iOS, Windows, macOS, Linux) via open channels (F-Droid, GitHub Releases, Flathub, Winget) and official stores, fees paid from the public ledger.
