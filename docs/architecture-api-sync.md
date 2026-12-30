# Architecture note: the inbuilt sync manager (“maintainer” layer)

This answers the hardest design question in the project: *how do we provide one unified workspace, let each fan log in to their own tracker accounts, and send updates to every tracker — without overloading or misusing any tracker's API?*

## Two distinct layers (do not confuse them)

### Layer 1 — Inbuilt Cross-Tracker Sync Manager (day one)

This is **not** a tracker and stores no one's history as its own. It is the orchestration/signal layer:

- Maps each catalog entry's **Internal ID** to that entry's IDs on AniList, MyAnimeList, Kitsu, MangaUpdates, etc.
- When a user updates progress/status/score/rewatches in our workspace, it dispatches that exact signal to each connected tracker through that tracker's **official API**, using **that user's own OAuth permission**.
- Fault-tolerant: if one tracker is down or rate-limited, the others still update; the failed signal goes into an **offline-safe retry queue** in the user's browser/app storage and retries when the API recovers. No lost progress.
- Score conversion: user rates 1.0–10.0 decimal here; the manager converts to each tracker's scale (e.g. AniList 100-point, MAL whole 1–10, Kitsu ratingTwenty).

### Layer 2 — Optional Native Tracker (Phase 4)

A first-party watch/read log on our server, on the same Internal IDs, for users who want it. Strictly an equal peer — never forced, never prioritised over external trackers.

## How API overload/misuse is prevented

1. **Official APIs + OAuth only.** No scraping, no credential sharing, no ToS violations. (Example: MAL list writes go through the official MAL API, never Jikan, which is read-only.)
2. **User-session signals.** Sync calls are made for the logged-in user's own account, at human pace (a person pressing +1), not bulk harvesting.
3. **Caching.** Catalog metadata and multi-source ratings are cached server-side per Internal ID with refresh schedules and “last updated” timestamps, so browsing never hammers external APIs.
4. **Rate-limit respect.** Per-tracker request budgets, backoff on 429s, queued retries with jitter, and bulk alignment in the Mismatch Hub only after explicit user approval.
5. **Data isolation.** External lists are never harvested, aggregated, or mined for rankings/analytics. All platform metrics are first-party only (on-platform searches/votes/native records), via anonymous counters.
6. **Token safety.** OAuth tokens encrypted at rest, minimal scopes, revocable any time, 1-click account/data wipe, JSON/CSV export of everything first-party.

## Cold start: the Mismatch Hub

New users already have years of history elsewhere and an empty account here. Instead of re-typing everything, the user picks a **master tracker** (their most accurate account); the hub compares episode/chapter counts, status, rewatches and scores across linked trackers side by side, and the user approves alignment per-entry or in one confirmed bulk action. **No silent background overwrites, ever.**

## Open questions for the community

- Tech stack and hosting shape that keeps costs donation-coverable for decades.
- Which tracker integrations land first (AniList is the natural first: public GraphQL catalog + OAuth list mutations).
- ID-mapping dataset refresh process and steward verification workflow.
