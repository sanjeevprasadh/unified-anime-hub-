# Phase B Spec: Sync Manager MVP (Public Launch Core)

Status: **spec for community review — not built.** Implements Phase B of
[internal-tracker-principles-and-plan.md](internal-tracker-principles-and-plan.md)
under the Tier 1 constitution: metadata-only/zero-piracy, AGPL, no data
selling, donations-only ledger, **no silent overwrites**.
Conversion rules: [conversion-tables.md](conversion-tables.md).
Mapping sources: [id-mapping-sources.md](id-mapping-sources.md).
Stack proposal: [decisions-stack-hosting.md](decisions-stack-hosting.md).

## 1. Goal and non-goals

**Goal:** a fan connects AniList and/or MyAnimeList, sees one unified
workspace list, updates progress/status/score once, and every connected
tracker receives the update through its official API — with a loss report
before bulk changes, a visible sync log, and undo.

**Out of scope for MVP:** Kitsu/MangaUpdates sync (Phase D), native tracker,
public profiles/shelves/themes, dub verification, calendar/reminders,
recommendations, discussions, apps, scrobbling, where-to-watch links of any
kind. Catalog is metadata only; no streaming/reading links, ever.

**Launch gate (blocking):** AniList API terms prohibit use in competing
tracker services and mass data collection. Before public launch we must
(a) operate the Sync Manager as a complementary user-session tool,
(b) build no catalog from AniList data, and (c) seek AniList's written
clarification. See id-mapping-sources.md. MAL integration uses the official
API v2 only (never Jikan for writes).

## 2. Screens

1. **Landing / explain:** what this is, the rules, "connect a tracker to
   start". No account wall for reading docs/roadmap.
2. **Connect trackers:** AniList OAuth, MAL OAuth (PKCE); per-tracker state
   (connected as @user / reconnect needed / disconnect). Plain-language
   scope explanation before redirect.
3. **Bootstrap / Mismatch Hub:** pick master tracker (or manual review);
   side-by-side diff table (status/progress/score per tracker); loss report;
   approve alignment per-entry or one confirmed bulk action.
4. **Workspace list:** unified anime + manga lists; status sections;
   search/filter/sort; bundled/unbundled franchise count toggle + push-out;
   +1 progress, status picker, score editor (1.0–10.0); per-entry sync
   badges (AniList ✓ · MAL queued · conflict ⚠).
5. **Catalog search & entry page:** metadata from open datasets; relations
   (sequel/prequel/spin-off); "add to list" with status; mapping provenance
   ("AniList 1535 · MAL 1535 · source: anime-offline-database 2026-27,
   steward-verified") and "report wrong mapping".
6. **Sync log:** every signal, destination, result, conversion applied,
   retry state; undo per signal; filter by tracker/entry.
7. **List health check:** duplicates, impossible progress, unmapped entries,
   stale Watching; fix actions route through the same approval flow.
8. **Settings / data:** export (JSON/CSV, MAL XML), import, disconnect
   tracker, delete account + all data, notification-free by default.

## 3. Core flows

### 3.1 Connect + bootstrap
OAuth → fetch user's lists (user session only) → resolve entries to Internal
IDs via mapping table → unmatched entries listed for manual match (search +
confirm; never auto-merge low confidence) → diff + loss report → user
approves → alignment signals dispatched → sync log records everything.
Nothing is written to any tracker before approval.

### 3.2 Daily update
+1/status/score → optimistic local update → signal created → per-tracker
jobs dispatched in parallel with converted values → badges update per
destination → failure queues with backoff+jitter → conflict (destination
changed since last sync, beyond expected conversion) holds for Mismatch Hub.
Undo sends the reverse signal; undo of a queued job cancels it.

### 3.3 External change detection
On workspace load (and manual refresh), re-read connected lists at human
pace within rate budgets; differences from last-known state become
"external changes" offered for reconciliation — never auto-applied to other
trackers without approval.

### 3.4 Add / remove
Add from catalog → create on each connected tracker (explicit status;
note AniList defaults bare creates to CURRENT, so always send status).
Remove → confirm dialog naming every destination it will delete from;
deletion signals are undoable only by re-adding with prior values from the
sync log (state this honestly in the dialog).

## 4. Data model (MVP subset)

- `catalog_entry(internal_id, media_type, format, titles{romaji,english,native,synonyms}, episode_count, chapter_count, volume_count, season, year, relations[])`
- `external_mapping(internal_id, tracker, external_id, confidence, source, source_release, verified_by, tombstoned_at)`
- `franchise_bundle(bundle_id, name)` + `bundle_member(bundle_id, internal_id)` — view only, never a merge
- `hub_user(id, created_at)` — minimal; no behavioural profile fields
- `user_link(user_id, tracker, external_username, oauth_token_encrypted, refresh_token_encrypted, scopes, master_tracker, connected_at)`
- `user_entry(user_id, internal_id, status, progress, progress_volumes, score, repeat_count, started_on, finished_on, notes, precise_originals jsonb, updated_at)`
- `signal(id, user_id, internal_id, field, old_value, new_value, origin, conversion_version, undo_of, created_at)`
- `sync_job(id, signal_id, tracker, state[pending|sent|failed|conflict|cancelled], attempts, next_retry_at, last_error)`
- `conflict(id, user_id, internal_id, field, values_by_tracker jsonb, resolution, resolved_at)`
- `audit_event(id, user_id, kind, detail jsonb, created_at)` — user-visible log
- `mapping_report(id, user_id, internal_id, proposed_mapping, state)` — steward queue

Invariants: user data keyed by `(user_id, internal_id)` only — never by a
shared external ID; Internal IDs never reused; tokens encrypted at rest
with keys outside the DB; external list data stored only as the user's own
workspace state + last-known snapshots needed for conflict detection, never
aggregated across users.

## 5. API calls per tracker

### AniList (GraphQL, user OAuth)
- Read viewer: `Viewer { id name }`
- Read lists: `MediaListCollection(userId, type)` incl. `scoreRaw`,
  progress, progressVolumes, repeat, status, dates, notes, customLists;
  media `id`, `idMal`, titles, format, episodes/chapters.
- Write: `SaveMediaListEntry(mediaId, status, scoreRaw, progress,
  progressVolumes, repeat, startedAt, completedAt, notes)` — always send
  status explicitly.
- Delete: `DeleteMediaListEntry(id)`.
- Rate budget: honour live `X-RateLimit-Limit` (90/min normal, 30/min
  degraded when checked); global per-IP pacing because server calls share
  one IP; respect `Retry-After`; no background polling.

### MyAnimeList (official API v2, OAuth2 + PKCE)
- Read lists: `GET /users/@me/animelist|mangalist?fields=list_status,...`
  (limit ≤1000, paginate). Note response field `num_episodes_watched`.
- Write: `PATCH /anime|manga/{id}/my_list_status` (form-encoded; only sent
  fields change; creates if absent). Anime progress field on write is
  `num_watched_episodes`; manga `num_chapters_read` + `num_volumes_read`;
  score 0–10 whole; status watching/reading/completed/on_hold/dropped/
  plan_to_watch/plan_to_read; is_rewatching/is_rereading + counts; tags;
  comments.
- Delete: `DELETE /anime|manga/{id}/my_list_status` (treat as idempotent;
  verify by read-back in tests).
- Catalog search/detail with client ID only where needed; never scrape;
  Jikan is not used for writes.

### Internal API (workspace ↔ server)
REST/JSON, session cookie (httpOnly, SameSite), CSRF protection:
`GET /api/workspace`, `POST /api/signals`, `POST /api/signals/:id/undo`,
`GET /api/sync-log`, `GET /api/conflicts`, `POST /api/conflicts/:id/resolve`,
`GET /api/catalog/search`, `POST /api/mapping-reports`,
`GET /api/export`, `POST /api/import`, `DELETE /api/account`.
All list mutations go through signals — there is no direct-write endpoint.

## 6. Acceptance tests (must pass before launch)

1. Update once → both trackers change; badges show per-tracker success.
2. Kill/block one tracker → other still updates; queued job delivers after
   recovery; no progress lost; sync log shows the whole story.
3. Score 7.3 → AniList 73, MAL 7; loss report named this entry before bulk
   sync; read-back creates no false conflict; external MAL change to 8
   creates a real conflict, resolved only by user choice.
4. Decimal chapter 45.5 → destinations receive 45, hub keeps 45.5,
   disclosed in loss report.
5. Season/OVA entries in one bundle keep separate scores/progress on every
   tracker (regression test for the shared-ID overwrite bug class).
6. Bootstrap with disagreeing lists writes nothing until approval; bulk
   alignment matches the approved diff exactly.
7. Undo restores prior values on all destinations; undo of queued job
   cancels dispatch.
8. Export → fresh account import reproduces workspace losslessly;
   delete-account removes user rows and tokens, verified by query.
9. Rate-limit simulation (429 + Retry-After) → backoff, no retry storm,
   no duplicate writes (idempotent jobs).
10. Low-confidence/unmapped title → manual match flow; no silent merge in
    any automated test.
11. Contributor runs full stack locally from README (`docker compose up`)
    with seeded sample catalog and mock tracker servers.
12. Accessibility basics: keyboard-operable list actions, visible focus,
    works on a low-end Android browser; performance budget recorded.

## 7. Risks & decisions needed

- AniList terms clarification (launch gate, §1) and MAL API terms review.
- Token storage: server-side encrypted (needed for retry queue) vs
  browser-held (breaks queued delivery) — proposal: server-side encrypted,
  minimal scopes, revocable, documented in privacy page.
- Catalog metadata licensing per field (titles/counts from ODbL dataset;
  images/synopses only from sources whose terms allow it, else omitted).
- Abuse/spam on mapping reports; steward capacity at launch.
- Name, domain, hosting region, first stewards (Tier 2, in public).
