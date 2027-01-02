# Conversion Tables: Score / Status / Progress

Status: **publishable draft, version 0.1** — community comment welcome.
These tables are versioned; any change bumps the version and is announced,
because silent conversion changes would violate "no silent overwrites".
Hub canonical values: score **1.0–10.0 decimal** (or unscored), the statuses
below, integer episodes, decimal chapters, integer volumes.

## 1. Score conversion

| Hub | AniList (scoreRaw) | MyAnimeList | Kitsu (ratingTwenty) | MangaUpdates |
|---|---|---|---|---|
| unscored | 0 / omitted | 0 | null | no rating |
| 1.0 | 10 | 1 | 2 | 1.0 |
| 5.5 | 55 | 6 ⚠ | 11 | 5.5 |
| 7.3 | 73 | 7 ⚠ | 15 ⚠ | 7.3 |
| 8.5 | 85 | 9 ⚠ | 17 | 8.5 |
| 10.0 | 100 | 10 | 20 | 10.0 |

Rules:

- **AniList:** `scoreRaw = round(hub × 10)` (0–100). Lossless from hub.
  Reading back: `hub = scoreRaw / 10`, regardless of the user's display
  format (POINT_100 / POINT_10_DECIMAL / POINT_10 / POINT_5 / POINT_3).
  Never read the display score; always `scoreRaw`.
- **MyAnimeList:** whole 1–10 only. `mal = round(hub)`, halves round up
  (5.5 → 6, 8.5 → 9). **Lossy** — every affected entry appears in the loss
  report before sync. Reading back: hub = MAL value exactly (7 → 7.0);
  we never invent a decimal MAL did not have.
- **Kitsu:** `ratingTwenty` is 2–20 in whole steps (= 1.0–10.0 in 0.5 steps).
  `kitsu = round(hub × 2)`. **Lossy** for non-.0/.5 hub scores (7.3 → 15 =
  7.5). Disclosed in the loss report. Reading back: hub = ratingTwenty / 2.
- **MangaUpdates:** 0.0–10.0 decimal rating. Lossless from hub (verify
  accepted precision against the live API before launch; if it accepts only
  one decimal, hub matches exactly).
- **Unscored is not zero-scored.** Unscored stays unscored everywhere;
  a hub score is never created from an unscored external entry, and clearing
  a score here clears it on destinations only after explicit user action.
- **Precise-original rule:** if the user set 7.3 here, the hub remembers 7.3
  even though MAL shows 7 and Kitsu shows 7.5. A later read-back of MAL 7
  does **not** overwrite the hub's 7.3 (it is the expected converted value,
  not a conflict). If MAL later shows 8, that *is* an external change and
  goes to the Mismatch Hub.

## 2. Status conversion

| Hub status | AniList | MyAnimeList (anime / manga) | Kitsu | MangaUpdates |
|---|---|---|---|---|
| Watching / Reading | CURRENT | watching / reading | current | Reading list |
| Planning | PLANNING | plan_to_watch / plan_to_read | planned | Wish list |
| Completed | COMPLETED | completed / completed | completed | Complete list |
| Paused | PAUSED | on_hold / on_hold | on_hold | On Hold list |
| Dropped | DROPPED | dropped / dropped | dropped | Unfinished list ⚠ |
| Repeating | REPEATING | watching+is_rewatching / reading+is_rereading | current+reconsuming | Reading list ⚠ |

Rules:

- MangaUpdates has no true Dropped/Repeating: Dropped → Unfinished and
  Repeating → Reading are **lossy**, listed in the loss report; the hub
  keeps the precise status.
- MAL/Kitsu repeating is a flag on Watching/Reading, not a status; repeat
  **count** syncs separately (below). Reading back a flag without a count
  change is not a conflict.
- Custom lists (AniList/MangaUpdates) and tags (MAL) do not convert into
  each other. They sync only to destinations that support the same concept;
  otherwise they are named in the loss report, never silently dropped.
- "Marinating" (letting chapters pile up) is a hub-only sub-state of Paused
  until destinations support it; externally it syncs as Paused, disclosed.

## 3. Progress conversion

| Field | AniList | MyAnimeList | Kitsu | MangaUpdates |
|---|---|---|---|---|
| Episodes | progress | num_watched_episodes | progress | — |
| Chapters | progress | num_chapters_read | progress | status.chapter |
| Volumes | progressVolumes | num_volumes_read | volumesOwned* | status.volume |
| Repeat count | repeat | num_times_rewatched / _reread | reconsumeCount | — ⚠ |
| Start/finish dates | startedAt/completedAt | start_date/finish_date | startedAt/finishedAt | — ⚠ |
| Notes | notes | comments | notes | — ⚠ |
| Private flag | private | — ⚠ | private | list privacy |

\* Verify Kitsu volume semantics against the live API before launch;
if it means ownership rather than read progress, do not sync volumes there.

Rules:

- **Decimal chapters:** hub keeps 45.5. All four destinations take whole
  chapters, so externally we send `floor(45.5) = 45`, disclosed in the loss
  report; the hub value is never rounded. Reading back 45 is expected, not
  a conflict; reading back 46 is an external change.
- **Progress never regresses silently.** A signal that would lower progress
  on a destination (e.g. master tracker behind another) requires explicit
  per-entry or bulk approval in the Mismatch Hub.
- **Completion:** progress reaching a known total proposes Completed; it is
  applied automatically only if the user enabled auto-complete, and is
  always visible in the sync log with undo.
- **Unknown totals** (airing/ongoing): progress syncs as-is; no completion
  is inferred.
- **Dates:** partial dates (year only) stay partial where supported;
  destinations needing full dates receive none rather than an invented day.

## 4. Loss disclosure rules (binding)

1. Before any bulk sync/migration, show a **loss report**: counts and the
   actual entries affected, grouped by cause (score rounding, decimal
   chapters, unsupported status/field, unmapped title).
2. Nothing lossy happens without the user seeing that report and approving.
3. Expected converted values read back later are not conflicts; anything
   else is. Conflicts go to the Mismatch Hub — never auto-resolved.
4. Every conversion applied is recorded in the user's sync log with the
   table version used, and is undoable.
5. These tables are tested as code: property tests must prove round-trips
   (hub → destination → hub) match this document for every value.

## References

- MAL API v2 list fields/statuses: https://myanimelist.net/apiconfig/references/api/v2
- AniList SaveMediaListEntry / scoreRaw: https://docs.anilist.co/guide/rate-limiting
- Kitsu ratingTwenty/status mappings (client evidence):
  https://git.mlesniak.pl/kapitan/AnimeEasySync/raw/branch/master/anime_easy_sync/model.py
- MangaUpdates lists/rating API: https://github.com/belphemur/mangal/blob/HEAD/mangaupdates/README.md
