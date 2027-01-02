# ID-Mapping Sources: Legal Open Datasets

Status: research checked **2027-01-01**. Licence/coverage/refresh must be
re-verified at adoption time and at every refresh; record the exact release
used. Mapping data is metadata about identifiers — using it never licences
copying a tracker's catalog content (synopses, images, reviews).

## ⚠ Critical constraint found: AniList API terms

AniList's API terms prohibit use "within competing, non-complementary
services of the same nature… anime and manga list or tracker services",
applying to user **and** media data, and prohibit hoarding/mass collection:
https://docs.anilist.co/guide/terms-of-use

Implications we must resolve **in public, before launch**:

1. The Sync Manager must be positioned and operated as **complementary**
   (it sends a user's own updates to their AniList account; it does not
   build a rival catalog/list from AniList data), and we should seek
   AniList's written clarification/permission before public launch.
2. The optional Native Tracker must **not** be built on AniList API data.
   Its catalog must come from open datasets (below) and community data.
3. No mass collection/caching of AniList media data. Catalog metadata comes
   from open datasets + per-user-session API calls only.
4. Rate limit is normally 90 req/min and was degraded to 30/min when
   checked; design against the live `X-RateLimit-Limit` header:
   https://docs.anilist.co/guide/rate-limiting

## Anime mapping datasets

### 1. anime-offline-database (manami-project → cedya77 continuation) ⭐ primary candidate

- **What:** merged entries carrying cross-reference IDs/URLs for MAL,
  AniList, Kitsu, AniDB, Anime-Planet, aniSearch, ANN, LiveChart, Simkl.
- **Coverage (checked):** original final release 2026-27: 41,537 entries
  (MAL 30,570; Kitsu 22,139; AniList 20,691; AniDB 14,517; 65% reviewed).
  Continuation week 36/2026: 38,137 entries, 76% reviewed.
- **Licence:** ODbL v1.0 (database) + DbCL v1.0 (contents) — share/adapt
  with attribution; redistributed derived databases stay ODbL. Compatible
  with our open-database-dump promise; attribution must name both projects.
- **Refresh:** weekly releases (original archived 2026-07-04; continuation
  publishes release assets incl. JSONL). Pin a release, diff before import.
- **Links:** https://github.com/cedya77/anime-offline-database/ ·
  https://raw.githubusercontent.com/manami-project/anime-offline-database/HEAD/README.md

### 2. Fribb/anime-lists

- **What:** ID-only mapping files (full/mini/reduced + indices) generated
  from anime-offline-database and Anime-Lists; adds TVDB/TMDB/IMDb IDs —
  useful for multi-source ratings later.
- **Licence:** ODbL-1.0.
- **Refresh:** generated; corrections must go to source projects (no direct
  correction path) — a steward-workflow drawback.
- **Link:** https://github.com/Fribb/anime-lists

### 3. anibridge-mappings

- **What:** episode-level mappings across AniDB/AniList/MAL/TMDB/TVDB/IMDb;
  daily releases; schema + validation pipeline; open for anyone to use.
- **Licence:** MIT (repo). Verify data-source terms inside before adopting.
- **Use:** later phase (absolute vs per-season episode numbering), not MVP.
- **Link:** https://github.com/anibridge/anibridge-mappings

### 4. nattadasu/animeApi

- **What:** relation-mapping API + dataset across ~22 databases
  (AniList 22,757; MAL 31,239; Kitsu 22,532; AniDB 14,786 when checked).
- **Licence:** code MIT; database ODbL+DbCL. Prefer consuming a dataset
  release over depending on a third-party API at runtime.
- **Link:** https://github.com/nattadasu/animeApi

### 5. Wikidata (CC0)

- **What:** identifier properties for AniList/MAL/Kitsu/AniDB/MangaUpdates
  (anime and manga), SPARQL/dump access.
- **Licence:** CC0 — the freest option; ideal for gap-filling and for
  manga IDs (below).
- **Coverage:** sparse compared with the datasets above (notable titles
  mainly); treat as corroborating evidence, not the spine.
- **Link:** https://www.wikidata.org/wiki/Category:Anime_and_Manga_properties

### Official cross-references (per-entry, not bulk)

- AniList media exposes `idMal`; Kitsu media exposes `mappings`
  (externalSite/externalId, e.g. `myanimelist/anime`, `anilist/anime`).
  Use these only in user-session/per-entry verification — never mass
  collection (see AniList terms above; respect each API's terms).

## Manga / manhwa mapping — the gap

No single open dataset covers AniList/MAL/Kitsu/MangaUpdates manga IDs at
anime-dataset quality. Building blocks found:

- **Wikidata CC0** manga identifier properties (AniList, MAL, Kitsu,
  MangaUpdates base36 slug) — sparse but legally clean.
- **MangaDex link data:** series carry external links (al/mal/kt/mu/…);
  community processors (e.g. nekomangaorg/similar-processor) derive mapping
  files from it. Check MangaDex API terms + repo licence before use;
  metadata/IDs only, never chapter content or scanlation links.
  https://github.com/nekomangaorg/similar-processor
- **MangaUpdates API** itself for per-entry verification (series search,
  lists, rating); attribution + reasonable request spacing required.
  Note its ID spaces: website base36 slug vs API integer ID.
  https://github.com/belphemur/mangal/blob/HEAD/mangaupdates/README.md
- **Our own steward-verified mapping table** is therefore a core community
  asset from day one: seeded from the above, corrected by users
  (fix-once proposals), published as an open dump under ODbL.

## Adoption rules

1. **Licence first:** no dataset without a clear licence file; ODbL
   attribution + share-alike for derived databases is honoured in our dumps.
2. **Pin + diff:** import a named release; show stewards a diff (added /
   changed / dead entries) before applying; never auto-apply mapping changes
   that would move user data.
3. **Confidence levels:** dataset mapping = medium; two independent sources
   agreeing or steward-verified = high; user-fixed = personal override +
   steward proposal. Low confidence asks the user; it never merges silently.
4. **Dead-entry handling:** datasets publish removed IDs; our Internal IDs
   are never reused or deleted — mappings are tombstoned with history.
5. **Refresh cadence:** weekly check, monthly steward-reviewed import at
   launch; faster only for seasonal premieres via per-entry verification.
6. **Provenance:** every mapping row records source, release, confidence,
   verified-by — the audit trail behind "why A = B".
