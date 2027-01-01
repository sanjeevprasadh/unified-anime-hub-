# Internal Tracker: Working Principles, Fan-Wanted Features & Build Plan

Status: **research + planning document.** Personal tracker work is paused.
Nothing here is built yet; this is for community discussion before code.

Sources checked 2027-01-01 include current tracker comparisons, sync-tool
documentation/issues, and newer indie trackers showing what fans are building
for themselves because the big trackers do not offer it. Key references are
listed at the end.

---

## 1. What fans want that is missing today

### 1.1 The core complaint: trackers do not talk to each other

AniList and MyAnimeList do not sync with each other; keeping both updated
means a third-party tool or double entry. Imports are one-time snapshots, not
connections: progress, scores, dates, notes, tags and custom lists can be lost
or rounded in transit (for example decimal/100-point scores becoming whole
numbers on MAL, custom lists having no MAL equivalent, AniList-only titles
having nowhere to go).

**Already in our plan:** cross-tracker sync manager, Mismatch Hub,
import/export. **Still missing / under-specified:**

- A **loss report before any migration/sync**: "these 12 scores will be
  rounded, these 3 custom lists cannot move, these 5 titles have no match" —
  shown before, not discovered after.
- **List health check**: duplicates, impossible progress (episode 30 of 24),
  completed with no score/date, entries stuck in Watching for years.
- **Bulk editing** with preview + undo (MAL is criticised for lacking it).

### 1.2 Mapping is where sync breaks — and fans know it

Seasons, split cours, OVAs, specials and recap movies are separate entries on
trackers but one show elsewhere. Real sync tools report seasons/OVAs sharing
one external ID overwriting each other's scores, absolute vs per-season
episode numbering confusion, and near-identical titles (spin-offs, one-shots,
novel entries) being auto-matched wrongly.

**Already in our plan:** per-entry Internal IDs, legal ID-mapping datasets,
franchise bundles. **Still missing:**

- **Never key user data by a shared external ID.** Every entry keeps its own
  native identity; a bundle is a view, never a merge. (Direct lesson from
  sync-tool bug reports where 619 scores collapsed to 425.)
- **User-fixable mappings**: "this matched the wrong season" → fix once,
  remembered for that user, proposed to stewards for everyone.
- **Confidence + confirmation**: low-confidence matches ask; they never
  silently merge. Manual-confirmation mode as a first-class setting.
- **Mapping audit trail**: why the system thinks entry A = entry B.

### 1.3 Sub and dub are different releases

Fans do not just ask "is there a Hindi/Tamil/Telugu dub?" — newer tools split
**sub and dub release times** in the airing calendar, with separate reminders,
because they rarely arrive together. In India, regional dubs are growing fast
across Crunchyroll, Netflix, JioHotstar and official YouTube channels, but no
official app publishes a clean dub list — which is why fan-made dub trackers
exist at all.

**Already in our plan:** crowdsourced regional dub verification.
**Still missing:**

- **Dub release calendar + per-language reminders** (e.g. "Tamil dub episode
  drops Thursday"), not only dub existence.
- **Dub progress tracking**: "watched 40 episodes subbed, 25 dubbed" as two
  progress lines on one entry.
- **Country/platform-name availability** (plain-text mention only, keeping
  our zero-links rule) with "last checked" dates, since rights differ by
  country and season.

### 1.4 Catch-up, pace and hiatus — the daily-life features

Newer indie trackers compete on: a catch-up view (watched vs aired vs total,
"you are 6 episodes behind"), pace planning ("2 episodes/day to finish by
Sunday"), hiatus-return alerts with a private pause note ("stopped at the
tournament arc, waiting for the dub"), and granular notification control
(before/at/after airing, quiet hours, timezone).

**Already in our plan:** seasonal calendar, pace estimator, release alerts.
**Still missing:**

- **Behind-by-X catch-up queue** across anime + manga in one "Continue" view.
- **Hiatus/return alerts** for manga/manhwa/season breaks, with pause notes.
- **Notification centre with per-title, per-language switches** — and a weekly
  digest option instead of pings (anti-addiction by design).

### 1.5 Manga/manhwa/novel tracking is not anime tracking

Readers want: decimal chapters (45.5), volume + chapter progress together,
reread progress kept separate from first read, "marinating" (letting chapters
pile up) as a real status, new-chapter detection with release-day learning,
and adapted light/web novel tracking where trackers only list the manga.

**Already in our plan:** adapted-novel gate, manga pickup indexer, chapter
alerts. **Still missing:** decimal chapters, volume progress, separate reread
progress, marinate status, and a clear rule for how decimal progress converts
when an external tracker only accepts whole chapters (round down, and say so).

### 1.6 Profile as identity, not just a list

Fans build their own tools for shareable stat cards, 3×3 collages, tier-list
images, taste profiles (genre/tag/studio/voice-actor affinity), year-end
"wrapped" recaps, and friend comparison ("duo blend" — what should we watch
together?). Profile customisation is a major reason people stay on AniList.

**Already in our plan:** `/@username` profiles, top shelves, themes/custom
CSS, recap cards. **Still missing:**

- **Share-image generator** (stats card, 3×3, tier list, top shelves) sized
  for Instagram/story sharing, computed on-device where external data is used.
- **Taste profile** from first-party/native data only, explainable in plain
  language ("you rate slow-burn sci-fi highly"), never behavioural profiling.
- **Friend compare / shared watchlist** (opt-in, both sides consent): overlap,
  "neither of us has seen", a shared Planning list for watch-together picks.

### 1.7 Discovery fans can trust

Complaints: recommendations that repeat the same top-100, genre tags that are
inconsistent, no way to say *why* you liked something, spoiler-heavy pages.
Wanted: mood/trope/pacing search, "hide everything I've seen", spoiler-safe
tags and discussions, watch-order and filler guidance at the point of decision.

**Already in our plan:** multi-filter search, community recommendations,
watch orders, filler guides, spoiler-safe tags. **Still missing:**

- **Explainable recommendations**: every suggestion says why ("because you
  scored X and Y highly; same studio; 12 episodes, finished") — no opaque feed.
- **Entry-point filter**: "show me only first seasons / entry points, hide
  sequels I can't start yet" (partially planned; make it a headline filter).
- **Time-budget discovery**: "finished, under 13 episodes, dubbed in Tamil,
  not in my list" as one query.

### 1.8 Ownership, offline, and trust

The newest trackers sell themselves on: no ads, no data selling, export
anytime in open formats, offline library access, PWA/widgets, permanent
account deletion, and fast catalog corrections. AniList has no official app;
MAL has ads and a dated UI; Kitsu's development has slowed. Ownership changes
at big trackers push fans to look for alternatives they control.

**Already in our plan:** AGPL, zero data selling, donation ledger, export,
account wipe. **Still missing:**

- **Offline-first PWA** with local library snapshot + queued updates, home
  widgets, and an .ics calendar feed for airing shows.
- **Catalog correction fast lane**: missing/wrong title submission with public
  steward response times and status — fans forgive errors, not silence.
- **Public status/bug page** and transparent moderation logs (partially
  planned; make it a launch feature, not a later phase).
- **Accessibility + regional-language UI** (starting with the languages our
  dub community uses) and low-end-device performance budgets.

### 1.9 Automation fans ask for — carefully

Auto-scrobbling from Plex/Jellyfin/media players and browser extensions that
update progress as you watch/read are popular, and equally known for wrong
matches and one-way overwrites.

**Proposal (later phase, opt-in only):** official-API scrobbler integrations
with per-title mapping confirmation, an undo window, and a visible sync log.
Never scraping, never silent. Community vote before building.

---

## 2. The internal tracker: principles of working

### 2.1 Two layers, named clearly

1. **Sync Manager (the "maintainer" layer).** Not a tracker. It maintains the
   ID mapping and API protocol, and carries each user's update signals to
   their connected trackers (AniList, MAL, Kitsu, MangaUpdates) through
   official APIs with that user's OAuth permission. It prevents API overload
   and misuse. It stores no one's history as its own.
2. **Native Tracker (optional, later).** Our own first-party watch/read log
   on the same Internal IDs, for fans who want a home here. Equal peer, never
   forced, never prioritised over external trackers.

A fan can use either or both. The workspace UI is the same; only the
destinations of each update signal differ.

### 2.2 Non-negotiable principles

1. **The user owns the data.** Export everything, anytime, in open formats.
   Delete everything, permanently, in one action. No lock-in, ever.
2. **No silent overwrites.** Any conflict, bulk change, or low-confidence
   match is shown to the user and needs explicit approval. Undo is always
   available for sync actions.
3. **Signals, not scraping.** Official APIs + OAuth only. Updates are the
   user's own actions, sent at human pace. External lists are never harvested
   for rankings, analytics or recommendations.
4. **Every entry is itself.** Internal ID per season/movie/OVA/special.
   Bundles group; they never merge. Scores/progress are keyed per entry, so
   an OVA can never overwrite its main series.
5. **A conflict is a question, not a guess.** When trackers disagree, the
   Mismatch Hub asks — with a master-tracker shortcut the user chooses.
6. **Conversion is honest.** Score/status/progress conversion between
   trackers follows published tables (below), and any loss (rounding,
   decimal chapters) is disclosed before it happens.
7. **Offline-safe.** Updates queue on-device and retry with backoff. A down
   or rate-limited tracker never loses progress and never blocks others.
8. **API citizenship.** Per-tracker rate budgets, caching of catalog data,
   jittered retries, respect for 429s and each platform's terms. If a
   platform says stop, we stop.
9. **First-party metrics only.** Trending/awards/search counters come from
   on-platform actions, anonymously. Nothing is mined from linked accounts.
10. **Visible sync history.** Every signal sent, failed, retried or undone is
    in a log the user can read. Trust is a feature.
11. **Metadata only.** No hosting/streaming/reading/linking pirated content,
    in any feature, including automation and dub records.
12. **Community-governed.** Rules, mappings and roadmap changes happen in
    public under the Tier 1 constitution; no single owner.

### 2.3 How an update flows

1. Fan presses **+1 episode** (or changes status/score) in the workspace.
2. The workspace updates instantly on-device and creates a **signal**:
   `{internal_id, field, old_value, new_value, timestamp, source}`.
3. The Sync Manager resolves the Internal ID to each connected tracker's
   entry ID, converts the value (score scale, status name, chapter rounding),
   and dispatches one official-API call per tracker, in parallel.
4. Each destination answers independently: success → signal marked delivered;
   failure/rate-limit → queued with backoff; conflict (tracker changed since
   last sync) → held for the Mismatch Hub, never forced.
5. The fan sees per-tracker status ("AniList ✓ · MAL queued · Kitsu ✓") and
   can undo, which sends the reverse signal.
6. If the Native Tracker is enabled, it is simply one more destination —
   same signal, same rules.

### 2.4 Conversion tables (to publish and version)

- **Score:** hub 1.0–10.0 decimal → AniList 100-point (×10), MAL whole 1–10
  (round, disclose), Kitsu ratingTwenty (×2), MangaUpdates 0.0–10.0.
  Reverse conversions keep the hub value as the precise original where the
  user set it here.
- **Status:** Watching/Reading, Planning, Completed, Paused, Dropped,
  Repeating mapped per tracker, with manga wording (Reading/Rereading).
- **Progress:** episodes; chapters (decimal kept natively, floored externally
  with disclosure); volumes where supported; rewatch/reread counts separate.
- **Dates/notes/tags/custom lists:** synced where the destination supports
  them; listed in the loss report where it does not.

### 2.5 Data model sketch

- `CatalogEntry(internal_id, type, format, titles, relations, bundle_id)`
- `ExternalMapping(internal_id, tracker, external_id, confidence, verified_by)`
- `FranchiseBundle(bundle_id, name, entry_ids[])` — view only, never a merge
- `UserLink(user, tracker, oauth_token_encrypted, scopes, master_tracker?)`
- `Signal(id, user, internal_id, field, old, new, created_at, undo_of?)`
- `SyncJob(signal_id, tracker, state, attempts, next_retry, last_error)`
- `Conflict(user, internal_id, field, values_by_tracker, resolution)`
- `AuditEvent(user, kind, detail, created_at)` — the user-visible sync log
- Native tracker: `NativeEntry(user, internal_id, status, progress, score, …)`

### 2.6 Cold start (day one for a new fan)

1. Connect one or more trackers (OAuth). Nothing is imported silently.
2. Pick a **master tracker** (most accurate list) or review manually.
3. Mismatch Hub shows side-by-side differences + the loss report.
4. One approved alignment syncs everything; the audit log records it.
5. From then on, update once here — or keep updating on the tracker itself;
   the next visit detects external changes and offers to reconcile.

---

## 3. Build plan

### Phase A — Foundations before features
- Publish this document + conversion tables for community comment.
- Decide stack/hosting that donations can sustain; set performance and
  cost budgets. Register official API clients (AniList first).
- ID-mapping pipeline from legal open datasets + steward verification queue.
- **Acceptance:** a contributor can run the whole stack locally from the README.

### Phase B — Sync Manager MVP (public launch core)
- AniList + MAL connect (OAuth), catalog search, entry pages, workspace list.
- +1/status/score signals with per-tracker delivery status, retry queue, undo,
  sync log. Mismatch Hub with master-tracker bootstrap + loss report.
- Franchise bundles (bundled/unbundled count, push-out) as a view layer.
- Import/export (MAL XML, AniList JSON, CSV/JSON) + list health check.
- **Acceptance:** update once → both trackers change; kill one tracker →
  other still updates, queued signal delivers later; no silent overwrite in
  any test; export re-imports losslessly into a fresh account.

### Phase C — Daily-life layer
- Airing calendar with sub/dub split, per-language reminders, timezone,
  catch-up queue, pace planner, hiatus alerts + pause notes.
- Regional dub verification + dub calendar/progress.
- Multi-source ratings with freshness timestamps; advanced search incl.
  entry-point and time-budget filters; explainable recommendations.
- **Acceptance:** a fan can answer "what's out today in Tamil, what am I
  behind on, and what finished show fits my weekend" in under a minute.

### Phase D — Profile & community
- `/@username` profile first, then tracker: shelves, themes/sandboxed CSS,
  share-image generator, taste profile, recap cards, friend compare.
- Kitsu + MangaUpdates sync; decimal chapters/volumes/reread progress;
  adapted-novel tracking; watch orders, filler guides, manga pickup indexer.
- Moderation/steward tooling, public status page, community awards.
- **Acceptance:** bio link opens a profile a visitor understands in seconds;
  owner edits only after login; visitors can never edit.

### Phase E — Native tracker & apps
- Optional native tracker as equal peer; open database dumps.
- PWA offline-first, widgets, .ics feed; then cross-platform apps via open
  channels. Opt-in scrobbler integrations only after community vote.
- **Acceptance:** a fan with no external tracker gets full value; a fan with
  three trackers loses nothing by also enabling the native one.

### Risks to decide in public
- API terms per platform (e.g. non-commercial limits) and what happens if a
  platform revokes access — the export/undo/audit design must make exit safe.
- Mapping dataset licences and refresh cadence.
- Token storage model: browser-held vs encrypted server-side, per tracker.
- Where-to-watch boundary: platform-name mentions only (current rule) vs
  official links — Tier 1 says no links; changing it needs constitutional
  discussion, not a feature PR.
- Notification channels and costs (push/email) within the donation ledger.

---

## 4. Priority backlog (new ideas from this research)

**P0 (launch):** loss report, list health check, user-fixable mappings,
sync log + undo, sub/dub calendar split, catch-up queue, offline queue.
**P1:** hiatus alerts + pause notes, decimal chapters, bulk edit, share
images, taste profile, explainable recommendations, .ics feed, widgets.
**P2:** friend compare/shared lists, scrobbler integrations, mood search,
group planning, merch showcase expansion, awards.

## References

- AniList vs MyAnimeList comparison (sync gap, scoring, apps):
  https://darshaka.in/blog/anilist-vs-myanimelist/
- MAL→AniList import loss checklist:
  https://www.animetracking.com/blog/import-myanimelist-to-anilist
- Sync mapping bug (seasons/OVAs overwriting scores):
  https://github.com/cenodude/CrossWatch/issues/2169
- Sub/dub split calendar + reminders (indie tracker):
  https://darshaka.in/
- Regional dub landscape in India:
  https://indiananimenetwork.com/hindi-dubbed-anime-india/
- Hiatus alerts + pause notes (manhwa tracker): https://toonboxd.app/en/
- Ownership/offline/export positioning (indie trackers):
  https://play.google.com/store/apps/details?id=live.hanko.twa
- Shareable stat cards: https://github.com/RLAlpha49/AniCards
- Watch orders/filler/taste features: https://myanimeatlas.com/features
