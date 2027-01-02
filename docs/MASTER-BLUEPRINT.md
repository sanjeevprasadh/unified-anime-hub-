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
   searched, award tallies), never linked to identities. These counters are
   computed **only from actions on our own platform** (our searches, our
   votes, our native records) — never by reading, harvesting or analysing
   anyone's external tracker account through any API.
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

- **What:** seasons/movies/OVAs/spin-offs grouped under one franchise.
  **Bundling is fully optional, at three levels:** (1) turn bundling **off
  totally** on your profile — every entry counts separately, everywhere;
  (2) turn off **one single franchise bundle** — that franchise counts
  entry-by-entry while others stay bundled; (3) **remove/push out one entry**
  from a bundle in your view — e.g. count a spin-off separately while the
  main series stays bundled. Your choices change only your profile, counts
  and shelves; the community catalog definition stays intact for everyone
  else, and every choice is reversible.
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
  only, allowlist + report tool).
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


### 4.13 Clubs, challenges and watching together (Phase 3)

- **What:** fan clubs (by city, college, genre or franchise), seasonal
  challenges ("finish 5 winter shows"), reading clubs, and watch-together
  planning: shared Planning lists, "neither of us has seen it" picker,
  scheduled rewatch events with spoiler-safe episode threads.
- **How:** clubs are community spaces with their own moderators under the
  Code of Conduct; challenges are opt-in, computed from first-party/native
  or user-confirmed data, never from harvested external lists. We coordinate
  watching; we never stream anything.

### 4.14 Events, conventions and anime movies (Phase 3)

- **What:** convention/meetup calendar, anime movie theatre-release tracker
  by country/city (release dates, sub/dub versions, booking-open alerts as
  plain-text information), club screening announcements.
- **How:** community-submitted, steward-verified event records with dates and
  city; no ticket selling, no booking links that violate platform rules —
  information only, so a fan never misses a film like a limited theatrical
  run in their city.

### 4.15 Physical collection: manga volumes, figures, merch (Phase 3)

- **What:** track what you *own*, not only what you read: ISBN barcode scan
  for manga volumes, owned/missing volume grids, edition/format/language
  tracking, wishlist, lending tracker (who has my Vol. 3, since when),
  condition and shelf organisation, figures/merch showcase.
- **How:** ISBN lookup against open book catalogues; collection data is
  first-party and exportable; duplicate warning when scanning in a shop.
  Free forever like every core feature — no 50-volume paywall.

### 4.16 Music: OP/ED and soundtrack catalogue (Phase 2–3)

- **What:** opening/ending theme credits per entry (song, artist, episodes
  used), composer/staff pages, personal OP/ED ranking shelves, seasonal
  theme charts voted by fans.
- **How:** text metadata only — no audio hosting. Credits are steward-verified
  catalog data, linked to entries, people and franchises.

### 4.17 Characters, people and studios encyclopedia (Phase 2–3)

- **What:** character pages (appearances, voice actors by language),
  people pages (seiyuu, directors, mangaka, composers — full filmography),
  studio pages (catalogue, active years, style tags), seiyuu cross-matrix
  ("these two voices together"), character ranking shelves.
- **How:** one encyclopedia graph on Internal IDs: entry ↔ character ↔ person
  ↔ studio. Spoiler-gated character details by your progress.

### 4.18 News and announcements, curated (Phase 3)

- **What:** season announcements, sequel confirmations, dub announcements,
  hiatus/return news — filtered to franchises you follow, in your language.
- **How:** steward-curated records linked to catalog entries (not scraped
  articles, no copied text); every item names its source type and date.
  Follow a franchise once, hear only what matters to you.

### 4.19 Fan creativity and learning (Phase 3–4)

- **What:** fan-art/cosplay showcase (external image links only, allowlist +
  report tool, creator credit required), AMV/edit credits directory,
  Japanese-learning corner (title/character name readings, common terms
  glossary), spoiler-safe quote collection.
- **How:** showcase, never hosting; strict credit and takedown rules;
  learning content is community-written and reviewed.

### 4.20 Wider ecosystem, gated (Phase 4, community vote)

Donghua (Chinese animation) as a first-class catalog category beside anime.
Adapted games only as catalog neighbours: when a game is adapted from, or
adapted into, an anime/manga franchise, it appears on that franchise page
as metadata — we are not becoming a general games tracker.
Scene-identification bridge (trace.moe-style, metadata answer only).
**Public developer API** in a later phase, once the platform is stable, with
the same privacy rules: fans and developers can build clients and tools on
open data, never on other people's private lists. Federation research so
other community instances can interoperate without a centre.
Each addition must pass the Tier 1 constitution first.


### 4.21 Invented for our fans — new ideas, all buildable

Beyond collecting known features, we invent where fans have a real itch.
Every idea below is possible with metadata, community data and first-party
records only — no science fiction, no piracy, no tracking:

1. **Continue-the-Story Path.** Finished the anime? One page shows the exact
   manga chapter / light-novel volume where the story continues, the next
   season/movie order, and what is filler — a guided path across media.
2. **Spoiler Shield.** Your progress travels with you: character pages,
   discussions, tags, quotes and recommendations hide anything beyond the
   episode/chapter you reached, everywhere on the site.
3. **Language Passport.** Set your languages once (e.g. Tamil dub, Hindi dub,
   English sub). Every entry, calendar and recommendation instantly shows
   what exists for *you*, and alerts fire only for your languages.
4. **Adaptation Radar.** Follow a manga/manhwa/novel and get alerted the
   moment an anime/donghua adaptation is announced, cast, dated or dubbed.
5. **Backlog Doctor.** Your Planning list, diagnosed: total hours, finished
   vs airing, dubbed in your language, shortest-first and mood-based
   prescriptions — "clear 3 shows this month in 6 hours."
6. **Franchise Completion Ring.** One ring per franchise: seasons, movies,
   OVAs, manga, novel — what you finished, what remains, in watch/read order.
7. **Memory Lane.** Anniversaries of your fan life: "1 year since you
   finished Frieren", your first anime, seasonal yearbook pages — computed
   from your own dates, shareable as cards.
8. **Character Birthday Calendar.** Daily character birthdays from the
   encyclopedia, your favourites highlighted, club celebration threads.
9. **People Paths.** Follow a voice actor, director, composer or mangaka and
   walk their whole filmography as a path, marking what you've seen.
10. **Accessibility & Content Info.** Community-verified metadata: subtitle/
    dub availability by language, content-warning tags (gore, flashing
    lights), episode runtimes — so every fan can choose safely.
11. **Random Pick, Fairly.** Can't decide? A slot-machine pick from your own
    Planning list with your filters (finished, dubbed, under 13 episodes) —
    no algorithm, your list, your rules.
12. **Season Survival Kit.** Before each season: your watchlist builder,
    dub/sub schedule in your timezone, club picks, and a mid-season
    "drop/keep" review from your own scores.
13. **Quote Cards.** Spoiler-gated famous lines with episode/chapter source,
    turned into shareable cards with full credit — text metadata only.
14. **Export Capsule.** One file containing your whole fan life here (lists,
    shelves, collection, clubs, notes) in open formats, restorable anywhere.
    Leaving must always be as easy as joining.

Each invented feature enters through the same gate as everything else:
community discussion, Tier 1 check, phase assignment, acceptance test.


### 4.22 Seasonal & yearly fan voting — community awards (Phase 3)

- **What:** fans vote for the best anime of each season, best of the year,
  best by genre, best OP/ED, best character and more — including voting for
  **past seasons and past years**, so history can be re-judged by today's
  fans. Yearly top-anime lists become a permanent community record.
- **How:** open nominations, anonymous voting, public tallies. One fan, one
  vote per category; results computed only from votes on our own platform
  (first-party anonymous counters — never from external tracker data).
  Categories and rules are decided by community consensus each cycle, with
  anti-brigading checks and published counts. This is recognition by fans,
  not an industry award and not a popularity harvest.

**Every entry belongs to a franchise in the catalog.** Each anime/manga entry
(Internal ID) is a member of exactly one franchise bundle — even a
standalone movie is a single-entry bundle — so counting, completion rings,
watch order and voting categories always have a consistent home. This is
catalog structure only: how bundles appear on *your* profile is your choice
(off totally, off per-franchise, or push out single entries — see §4.3). Entries can additionally appear in
curated collections (e.g. "Studio Ghibli films") without leaving their
franchise.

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

## 9. System components — what a developer builds

No code lives in this blueprint, but every component a developer must build
is named here, with its job and its boundaries:

| Component | Job | Boundaries |
|---|---|---|
| Web app (PWA) | Profile-first UI, tracker workspace, calendar, discovery; offline snapshot + queued updates | Works on low-end phones; accessibility and regional-language UI |
| Internal API | One API the web/app clients use; auth, lists, signals, profiles | Versioned; public developer API later under same privacy rules |
| Catalog service | Entries, relations, bundles, characters/people/studios, OP/ED credits | Metadata only; steward-verified; cached, never scraped in violation of terms |
| ID-mapping service | Internal ID ↔ AniList/MAL/Kitsu/MangaUpdates/AniDB/IMDb/TMDb | Legal open datasets + steward queue; confidence + audit trail |
| Sync Manager | Signal dispatch, per-tracker adapters, retry queue, conflict holding | Official APIs + user OAuth only; rate budgets; no silent overwrites |
| Adapters (one per tracker) | Translate internal signal ⇄ tracker API format | Isolated: one tracker's API change touches one adapter |
| Ratings cache | Multi-source scores with refresh timestamps | Server-cached; freshness always shown |
| Dub verification service | Votes, thresholds, dub calendar/progress | Anonymous voting; plain-text platform names; no links |
| Notification service | Episode/dub/chapter/hiatus/event reminders, digest | Per-title/per-language switches, quiet hours, timezone-aware |
| Profile & share service | `/@username`, shelves, themes/sandboxed CSS, share images, recaps | Visitors read-only; on-device computation for external data |
| Community service | Clubs, challenges, discussions, awards, events | Spoiler-gating by progress; Code of Conduct; public mod logs |
| Collection service | ISBN volumes, missing-volume grids, lending, wishlist | First-party data; fully exportable |
| Moderation & steward tools | Catalog corrections, mapping fixes, reports, status page | Public response times and decision logs |
| Native tracker (Phase 4) | First-party list on Internal IDs | Equal peer destination for the same signals |
| Ops | Backups, monitoring, public status, ledger reporting | Donation-funded; cost ceiling published |

**Proposed repository shape** (community to confirm): `apps/web`,
`apps/api`, `packages/adapters/{anilist,mal,kitsu,mangaupdates}`,
`packages/catalog`, `packages/sync`, `docs/`, `infra/` (Docker Compose).
**Developer commands the project must support from day one** (exact tooling
chosen with the stack): clone → install → run locally with seeded demo data
→ run tests → run the acceptance suite for the current phase. A new
contributor reaching a running local stack from the README alone is a
Phase A acceptance test.

**Screens (Phase B MVP):** landing/profile, connect-trackers, mismatch hub,
workspace list, entry page, search/discovery, calendar, settings/sync log.
Later: dub hub, clubs, events, collection, encyclopedia, awards.

**Roles:** visitor (read-only), fan (own lists/profile), club moderator,
data steward (catalog/mapping/dub verification), maintainer (code/releases),
ledger keeper (donations reporting). No role can sell data, add paywalls or
override Tier 1 — governance is in [GOVERNANCE.md](../GOVERNANCE.md).

## 10. User journeys (start to end)

1. **New fan:** opens a bio link → sees a profile → joins → connects AniList
   → master-tracker alignment with loss report → updates once, syncs
   everywhere → shares their top shelves back to their own bio.
2. **Dub fan:** follows a franchise → Tamil dub announced → per-language
   reminder → dub progress tracked separately → votes to verify the dub for
   the next fan.
3. **Collector:** scans manga volumes → missing-volume grid → wishlist →
   lends Vol. 3 to a friend → lending reminder → collection on their profile.
4. **Club fan:** joins a city club → seasonal challenge → watch-together
   picker → spoiler-safe episode threads → convention meetup from the events
   calendar.
5. **Contributor:** reads this blueprint → picks a component → runs the stack
   locally → opens a PR → human-reviewed, AGPL, credited.

## 11. Glossary

- **Internal ID:** our per-entry identifier (each season/movie/OVA its own).
- **Signal:** one user update ("progress 7 → 8") dispatched to trackers.
- **Adapter:** translator module for one tracker's API.
- **Bundle:** franchise grouping as a view; never merges entry data.
- **Master tracker:** the user's most accurate external list, used to align.
- **Loss report:** pre-sync disclosure of anything that cannot move exactly.
- **Steward:** community volunteer verifying catalog/mapping/dub data.
- **Tier 1:** the non-negotiable constitution in §2.

## 12. Completeness checklist

Every section of the original Master Planning Guide maps into this blueprint:
philosophy/zero-piracy (§2), Internal ID architecture (§5), franchise
bundling (§4.3), dub verification (§4.4), mismatch hub (§4.2), multi-source
ratings (§4.5), title localisation + novel gate (§4.7, §4.9), top shelves +
`/@username` (§4.8), additional workspace modules (§4.6, §4.9–§4.20),
privacy/ledger/roadmap (§2, §6, §8) — plus the 2027-01-02 fan-wanted
features research (§3, §4.1–§4.12) and ecosystem ideas (§4.13–§4.20).
If a feature is ever added to the project, it is added here first.
