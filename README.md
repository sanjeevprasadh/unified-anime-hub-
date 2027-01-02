# Unified Anime Hub (tentative title)

**A community-maintained, open-source, all-in-one hub for anime and manga fans — by fans, for fans, owned by no one.**

> Status: **planning / foundation stage.** No public service is running yet. This repository exists first to explain the idea, agree the rules in public, and invite contributors before code is written.
>
> **Start here: [docs/MASTER-BLUEPRINT.md](docs/MASTER-BLUEPRINT.md)** — the one document with everything: every feature, how it works, and how we will build it, written for fans first.

## Why this exists

Fans keep their watch/read history on trackers like AniList, MyAnimeList, Kitsu and MangaUpdates. Nobody wants to abandon years of history to join a new site, and no single tracker does everything: franchise-level counting, regional dub information, multi-source ratings, watch-order guides, and a clean public showcase profile.

Unified Anime Hub is planned as a **unified workspace on top of the trackers fans already use** — like a launcher that brings separate libraries into one place without replacing them. Update once here, and (with your permission, through each tracker's official API) the update is sent to your connected accounts.

## The non-negotiable rules

1. **Metadata only, zero piracy.** No hosting, streaming, reading, or linking to pirated video, manga scans, or novel text. Ever.
2. **Strictly open source (AGPL-3.0-or-later).** Every core feature free forever. No paywalls. Network deployments must share their source.
3. **Owned by no single person.** The project lives in a community GitHub organisation, governed in public (see [GOVERNANCE.md](GOVERNANCE.md)), so it can survive for decades even if the initiator steps back.
4. **No revenue trackers, no data selling.** No ad-tech, no behavioural profiling, no selling or sharing personal data. The only counters are anonymous, community-facing ones fans directly benefit from (e.g. top searched titles, community award tallies) — never linked to identities.
5. **Donations only, public ledger.** Server/domain/API costs are paid from community donations recorded in a public ledger. 0% developer/maintainer stipends. Donation money is never used for anything else.
6. **Your tracker data stays yours.** Linked external tracker accounts are used only, with your OAuth permission, to sync your own progress from your own session. We never harvest lists from external trackers to build rankings or analytics. Platform metrics come only from first-party, on-platform actions.

## What is planned (summary)

- **Cross-tracker sync manager** — connect AniList / MyAnimeList / Kitsu / MangaUpdates via official APIs; update progress, status, score (1.0–10.0 decimal, auto-converted per tracker) and rewatches once; offline-safe retry queue so a down/rate-limited tracker never loses your update.
- **Mismatch Hub** — see progress differences across your trackers side by side; pick a master tracker and align everything only with your explicit approval. No silent overwrites.
- **Franchise bundles** — seasons/movies/OVAs/spin-offs grouped under one franchise, with a profile toggle: count a franchise as 1, or count every entry separately. Push out individual spin-offs if you want.
- **Crowdsourced regional dub verification** — fan Yes/No votes per language, approximate dubbed episode counts, optional platform name (plain text, never links). Voters stay anonymous.
- **Multi-source ratings** — AniList, MyAnimeList, Kitsu, IMDb and more, cached server-side with “last updated” timestamps.
- **Public `/@username` profiles** — separated top shelves (Top Anime Series / Movies / Manga & Manhwa / Characters / Authors / Directors), external tracker profile links, optional theme colours and sandboxed custom CSS.
- **Discovery & planning** — advanced multi-filter search, seasonal calendar with timezone conversion and separate sub/dub release times, catch-up queue (watched vs aired vs total), watch/read pace estimator, hiatus-return alerts with private pause notes, filler/canon guides, watch-order maps, manga pickup indexer, OP/ED credits (text only), spoiler-safe tags.
- **Honest sync** — a loss report before any migration (rounded scores, unmappable titles, custom lists that cannot move), a list health check, user-fixable ID mappings, and a visible sync log with undo. No silent overwrites, ever.
- **Later phases** — an optional native tracker as an equal peer (never forced), adapted light/web novel tracking, community awards, open database dumps, and cross-platform apps.

Full detail: [docs/master-planning-guide.md](docs/master-planning-guide.md) and [ROADMAP.md](ROADMAP.md).

**Internal tracker plan:** [docs/internal-tracker-principles-and-plan.md](docs/internal-tracker-principles-and-plan.md) — research on features fans say are missing from today's trackers (sync loss reports, sub/dub release calendars, catch-up queues, hiatus alerts, shareable profile cards), the working principles of the sync manager + optional native tracker, and the phased build plan with acceptance tests. Community discussion welcome via issues.

## How it will be built

In the open, in phases, by volunteer developers, designers and fans — including people using AI coding tools, who remain fully responsible for reviewing and testing what they submit. See [CONTRIBUTING.md](CONTRIBUTING.md), [GOVERNANCE.md](GOVERNANCE.md) and [docs/architecture-api-sync.md](docs/architecture-api-sync.md).

## Get involved

- Read the [announcement draft](docs/announcement.md) — what this is and why it's worth building.
- Open an issue to discuss scope, propose a feature, or volunteer a skill (code, design, data stewardship, translation, moderation).
- Nothing here is final except the non-negotiable rules above; everything else is decided by community consensus in public.

## Licence

Licensed under **GNU AGPL-3.0-or-later** — see [LICENSE](LICENSE).
