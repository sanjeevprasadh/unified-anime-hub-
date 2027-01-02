# Unified Anime Hub — Master Blueprint

**The one document that explains everything:** what we are building, why,
every feature, how each feature works, and how we will build it — written for
fans first, builders second.

> **Honest status:** today this repository contains **plans and rules only —
> no platform code yet.** That is deliberate. First we publish the idea, the
> rules and the full plan in the open; then the community builds it. Nothing
> in this blueprint is a finished product claim.

**Document map** (this blueprint summarises; these go deep):
[Master Planning Guide](master-planning-guide.md) ·
[Internal Tracker Principles & Plan](internal-tracker-principles-and-plan.md) ·
[API Sync Architecture](architecture-api-sync.md) ·
[Conversion Tables](conversion-tables.md) ·
[ID Mapping Sources](id-mapping-sources.md) ·
[Stack & Hosting Decision](decisions-stack-hosting.md) ·
[Phase B MVP Spec](phase-b-mvp-spec.md) ·
[Roadmap](../ROADMAP.md) · [Governance](../GOVERNANCE.md) ·
[Contributing](../CONTRIBUTING.md) · [Announcement](announcement.md)

---

## 1. The idea in one page

Every fan's history is scattered: anime on AniList or MyAnimeList, manga
somewhere else, ratings on one site, dub information on none, and no tracker
counts a whole franchise the way fans think about it. Starting over on a new
tracker means losing years of fan life.

**Unified Anime Hub is one workspace that sits on top of the trackers fans
already use.** Connect your accounts, update an episode once, and it syncs
everywhere. See a franchise bundled as one or split apart — your choice.
Check if a show is dubbed in your language, verified by fans. Show your top
shelves on one clean profile page.

And the part that matters most: **nobody owns it.** Strictly open source,
community-maintained, no data selling, no ad trackers, server bills paid only
by community donations through a public open ledger. An ecosystem built to
survive for decades because it depends on no single person or company.

**By fans, for fans, owned by no one.**

## 2. Non-negotiable rules (Tier 1 constitution)

1. **Metadata only, zero piracy.** No hosting, streaming, reading, indexing or
   linking pirated video, manga scans, novel text, torrents or aggregators.
2. **Strictly open source, AGPL-3.0-or-later.** Every core feature free
   forever. No paywalls. Network deployments must share their source.
3. **Owned by no single person.** Community organisation, public governance,
   decisions by consensus in the open.
4. **No revenue trackers, no data selling.** No ad-tech, no behavioural
   profiling. Only anonymous counters fans directly benefit from (top
   searched, award tallies), never linked to identities.
5. **Donations only, public ledger.** Hosting/domain/API/app-store costs
   only. **0% developer or maintainer stipends.** Every transaction visible.
6. **Your tracker data stays yours.** Linked accounts are used only with your
   OAuth permission to sync your own progress. External lists are never
   harvested for rankings or analytics; platform metrics are first-party only.
7. **No silent overwrites.** Conflicts and bulk changes always need your
   explicit approval, with undo.

## 3. What fans told us is missing (research summary)

Researched 2027-01-01 from tracker comparisons, sync-tool bug reports and
newer indie trackers fans built for themselves:

- **Trackers don't talk to each other.** AniList ↔ MyAnimeList needs a
  third-party tool or double entry; imports are snapshots that silently lose
  decimal scores, custom lists, notes and unmatched titles.
- **Sync breaks on mapping.** Seasons, split cours, OVAs and specials are
  separate entries on trackers but one show elsewhere; real tools have
  collapsed hundreds of scores by keying them to a shared external ID.
- **Sub and dub are different releases.** Fans want split sub/dub calendars
  and per-language reminders — especially Hindi/Tamil/Telugu, where no
  official app publishes a clean dub list.
- **Daily life is underserved:** catch-up queues, pace planning,
  hiatus-return alerts, decimal chapters, reread progress.
- **Profile is identity:** shareable stat cards, 3×3 collages, tier lists,
  taste profiles — fans build separate tools for these today.
- **Ownership matters:** no ads, export anytime, offline access, permanent
  deletion. AniList has no official app; MAL has ads and a dated UI; Kitsu's
  development has slowed; ownership changes push fans to alternatives.

Every item above became a feature below.

## 4. Feature catalogue — what it is, how it works, when it ships

### 4.1 Cross-Tracker Sync Manager (Phase 1 — the core)

- **What:** connect AniList / MyAnimeList / Kitsu / MangaUpdates via OAuth;
  update progress, status, score (1.0–10.0 decimal) and rewatches once here;
  every connected tracker updates.
- **How it works:** see §5 — internal language, per-tracker translators,
  signal dispatch, retry queue, conflict holding, honest conversion.
- **Fan promise:** update once, everywhere, with per-tracker delivery status
  ("AniList ✓ · MAL queued") and undo.

### 4.2 Mismatch Hub + honest sync (Phase 1)

- **What:** cold-start alignment and ongoing conflict resolution.
- **How:** pick a master tracker (your most accurate list); differences are
  shown side by side; you approve per-entry or one confirmed bulk action.
  Before any migration you get a **loss report** (rounded scores, unmappable
  titles, custom lists that can't move). A **list health check** finds
  duplicates, impossible progress and stale entries. Bulk editing has preview
  + undo. Mappings are user-fixable ("wrong season" → fix once, propose to
  stewards). A visible **sync log** records every signal sent/failed/undone.

### 4.3 Franchise bundles (Phase 2)

- **What:** seasons/movies/OVAs/spin-offs grouped under one franchise, with a
  profile toggle: count the franchise as 1, or count every entry separately.
  Push out individual spin-offs if you want.
- **How:** bundles are a **view layer only** over per-entry Internal IDs —
  grouping never merges data, so an OVA score can never overwrite the main
  series. Community-curated bundle definitions, steward-verified.

### 4.4 Regional dub verification + dub calendar (Phase 2)

- **What:** crowdsourced Yes/No verification per language (Hindi, Tamil,
  Telugu, English and more), approximate dubbed episode counts, optional
  platform name in plain text (never links), anonymous voting.
- **How:** 3-step verification with vote thresholds and steward review;
  **separate sub/dub release times** in the calendar, **per-language
  reminders**, and **dub progress** tracked separately from sub progress.
  Availability shows country + "last checked" date because rights differ.

### 4.5 Multi-source ratings (Phase 2)

- **What:** AniList, MAL, Kitsu, IMDb and more side by side on each entry.
- **How:** server-cached per Internal ID with refresh schedules and visible
  "last updated" timestamps — browsing never hammers external APIs, and no
  rating is ever scraped in violation of a platform's terms.

### 4.6 Calendar, catch-up and pace (Phases 1–2)

- **What:** seasonal airing calendar in your timezone, manga/manhwa release
  alerts, catch-up queue (watched vs aired vs total, behind-by-X), pace
  planner ("2 episodes/day to finish by Sunday"), hiatus-return alerts with
  private pause notes, granular per-title/per-language notifications with
  quiet hours and a weekly-digest option.
- **How:** airing data cached centrally; reminders computed per user;
  notification control is per title and per language, anti-addiction by design.

### 4.7 Reading done properly (Phases 1–3)

- **What:** decimal chapters (45.5), volume + chapter progress, separate
  reread progress, "marinating" status, manga pickup indexer (where the
  manga continues after the anime), adapted light/web novel tracking (only
  titles with released/confirmed adaptations).
- **How:** the hub keeps precise progress natively; external trackers that
  only accept whole chapters get a floored value, disclosed in advance.

### 4.8 Profiles and showcase (Phase 3)

- **What:** public `/@username` profile first, then the tracker: separated
  top shelves (Top Anime Series / Movies / Manga & Manhwa / Characters /
  Authors / Directors, 15 slots), theme colours, sandboxed custom CSS,
  shareable stat cards / 3×3 collages / tier-list images, explainable taste
  profile, seasonal/year-end recap cards, friend compare and shared
  watchlists (opt-in, both sides consent).
- **How:** visitors see a read-only profile; only the owner edits, after
  login. Share images and recaps are computed on-device where external data
  is involved. Taste profile uses first-party data only, in plain language.

### 4.9 Discovery fans can trust (Phases 1–3)

- **What:** advanced multi-filter search, entry-point filter (first seasons
  only), time-budget search ("finished, under 13 episodes, dubbed in Tamil,
  not in my list"), explainable recommendations (every suggestion says why),
  watch-order guides + sequel/prequel story map, filler/canon guides,
  spoiler-safe tags and discussions, studio/staff/voice-actor explorer,
  OP/ED credits (text only), merch/collection showcase (external image links
  only, allowlist + report tool), community awards with anonymous voting.
- **How:** no opaque feed. Recommendations state their reasons; tags are
  spoiler-gated by your progress.

### 4.10 Ownership, offline and trust (all phases)

- **What:** import/export (MAL XML, AniList JSON, CSV/JSON backup),
  offline-first PWA with queued updates, home widgets, .ics calendar feed,
  catalog correction fast lane with public steward response times, public
  status/bug page, accessibility + regional-language UI, permanent account
  deletion, open database dumps (Phase 4), cross-platform apps via open
  channels (F-Droid, GitHub Releases, Flathub, Winget) and official stores.
- **How:** export is complete and re-importable; deletion is permanent;
  corrections and moderation are logged in public.

### 4.11 Automation — carefully (later, community vote first)

Opt-in official-API scrobbler integrations (media players, browser) with
per-title mapping confirmation, undo window and visible sync log. Never
scraping, never silent.

### 4.12 Optional Native Tracker (Phase 4)

Our own first-party watch/read log on the same Internal IDs, for fans who
want a home here. **Equal peer, never forced, never prioritised** over
external trackers. A fan with no external tracker gets full value; a fan
with three trackers loses nothing by also enabling it.

## 5. The internal tracker — how it actually works

Think of it as a **translator + post office** between you and each tracker.

**The problem:** every tracker speaks a different language. AniList: GraphQL,
scores /100, status `CURRENT`. MyAnimeList: REST, whole scores 1–10, status
`watching`. Kitsu: another format, 0.5-step scores. MangaUpdates: different
again, no "dropped" status.

**The design:**

1. **One internal language.** Inside the hub everything is stored one way:
   our Internal ID per entry, score 1.0–10.0, statuses Watching / Planning /
   Completed / Paused / Dropped / Repeating. The hub never thinks in
   tracker-language.
2. **One translator (adapter) per tracker.** Each adapter converts our
   signal into that tracker's API format and its replies back. If AniList
   changes its API, only the AniList adapter changes.
3. **ID mapping.** Each Internal ID maps to that entry's AniList / MAL /
   Kitsu / MangaUpdates IDs, bootstrapped from legal open datasets
   (anime-offline-database primary; see ID Mapping Sources) and
   steward-verified. Every season/movie/OVA keeps its own ID.
4. **Signal dispatch.** You press +1 episode → the workspace updates
   instantly and creates a signal `{entry, field, old, new, time}` → the
   post office copies it to each connected tracker → translators convert →
   each tracker answers independently. Failure or rate-limit → that copy
   waits in an offline-safe retry queue with backoff; others still update.
   Conflict (you edited on their site) → held for the Mismatch Hub, never
   forced. Undo sends the reverse signal.
5. **Honest conversion.** 8.5 → AniList 85 (exact), MAL 9 (rounded,
   disclosed before sending), Kitsu 17/20. The hub keeps your precise 8.5
   as the original; see Conversion Tables for the published rules.
6. **API citizenship.** Official APIs + your OAuth only; updates at human
   pace from your own actions; catalog data cached server-side; per-tracker
   rate budgets; 429s respected with backoff. External lists are never
   harvested for rankings or analytics.
7. **Two layers, never confused.** The **Sync Manager** (maintainer layer)
   stores no one's history as its own — it maps IDs and carries signals.
   The **Native Tracker** (Phase 4) is simply one more destination for the
   same signal, except it's ours, so no translation is needed.

**Data model sketch:** `CatalogEntry`, `ExternalMapping` (with confidence +
verifier), `FranchiseBundle` (view only), `UserLink` (encrypted OAuth token,
minimal scopes), `Signal`, `SyncJob` (state/attempts/next retry),
`Conflict`, `AuditEvent` (your visible sync log), `NativeEntry`.

**Cold start:** connect trackers → pick a master tracker → Mismatch Hub
shows differences + loss report → one approved alignment → from then on,
update once here, or keep updating on the tracker itself and reconcile on
your next visit.

## 6. How we build it — phases with acceptance tests

- **Phase 0 — Foundation (now).** Publish repo, rules, this blueprint,
  announcement; invite contributors; decide name/stack/hosting in public.
- **Phase A — Foundations before features.** Conversion tables and stack
  decision published for comment; ID-mapping pipeline; official API clients
  registered. *Acceptance: a contributor can run the whole stack locally
  from the README.*
- **Phase B — Sync Manager MVP.** AniList + MAL connect, catalog search,
  entry pages, workspace list, +1/status/score signals with delivery status,
  retry queue, undo, sync log, Mismatch Hub + loss report, bundles as view,
  import/export + list health check. *Acceptance: update once → both
  trackers change; kill one tracker → the other still updates and the queued
  signal delivers later; no silent overwrite in any test; export re-imports
  losslessly.*
- **Phase C — Daily-life layer.** Sub/dub calendar, per-language reminders,
  catch-up queue, pace planner, hiatus alerts, dub verification, multi-source
  ratings, advanced + explainable discovery. *Acceptance: "what's out today
  in Tamil, what am I behind on, what finished show fits my weekend" answered
  in under a minute.*
- **Phase D — Profile & community.** `/@username` profile, shelves, themes,
  share images, taste profile, recaps, friend compare; Kitsu + MangaUpdates
  sync; decimal chapters; watch orders, filler guides, pickup indexer;
  moderation tooling, public status page, awards. *Acceptance: a bio link
  opens a profile a visitor understands in seconds; visitors can never edit.*
- **Phase E — Native tracker & apps.** Optional native tracker, open dumps,
  offline PWA/widgets/.ics, cross-platform apps, opt-in scrobblers after
  community vote.

**Recommended stack** (community to confirm): TypeScript monolith
(SvelteKit or Nuxt) + PostgreSQL (also the retry queue) + Caddy, Docker
Compose on a small VPS (~€6–9/month) — portable, donation-sustainable, no
vendor lock-in. See Stack & Hosting Decision.

## 7. Risks and launch gates (decided in public)

- **AniList API terms** restrict use in competing tracker services.
  **Blocking gate:** position the Sync Manager as complementary user-session
  sync, build no catalog from AniList data, keep the native tracker off
  AniList data, seek AniList's written clarification before public launch.
- API terms/rate limits per platform, and safe exit if access is revoked
  (export/undo/audit design makes exit safe).
- Mapping dataset licences and refresh cadence; manga mapping is a gap
  needing stewards.
- Token storage model per tracker (browser-held vs encrypted server-side).
- Where-to-watch boundary: platform-name mentions only (current rule);
  changing it needs constitutional discussion, not a feature PR.
- Notification channels and costs inside the donation ledger.

## 8. How fans and contributors join

- **Fans:** read the [announcement](announcement.md), open an issue with
  opinions, feature proposals and dub knowledge. Nothing is final except the
  Tier 1 rules; everything else is community consensus.
- **Developers/designers/data stewards/translators/moderators:** see
  [CONTRIBUTING.md](../CONTRIBUTING.md). AI-assisted contributions are
  welcome; the human contributor remains fully responsible for reviewing,
  testing, understanding and licensing their submission.
- **Money:** donations only, public ledger, 0% stipends — see
  [GOVERNANCE.md](../GOVERNANCE.md).

*This blueprint evolves by community consensus. Propose changes by issue or
pull request.*
