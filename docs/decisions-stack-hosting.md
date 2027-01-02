# Decision: Tech Stack & Hosting Shape

Status: **proposal for community consensus** (Tier 2 decision, see
[GOVERNANCE.md](../GOVERNANCE.md)). Nothing is bought or signed up for.
Prices checked 2027-01-01; re-verify before any purchase. All costs must be
paid from donations and recorded in the public ledger (Tier 1).

## What the shape must survive

- Decades, not quarters: boring, portable, self-hostable technology; no
  vendor whose shutdown or price change can kill the project.
- Donation-funded: predictable, low, flat costs; no per-request billing
  surprises and no free tier that becomes a trap.
- Volunteer-maintained: one codebase, one deploy command, runs on a
  contributor's laptop; new maintainers should not need cloud expertise.
- Privacy constitution: no ad-tech, no behavioural tracking, minimal stored
  personal data, OAuth tokens encrypted at rest.
- Workload reality: catalog reads are cacheable and mostly public; writes are
  human-paced sync signals. This is a small database + API workload, not a
  video or social-feed workload. Metadata only — we never host media files.

## Option A — Single VPS, monolith, PostgreSQL (recommended)

- **Stack:** TypeScript end-to-end (one language for contributors) —
  SvelteKit or Nuxt for web + API in one app; PostgreSQL; a background job
  table in Postgres for the sync retry queue (no separate queue service at
  launch); Caddy reverse proxy (automatic HTTPS); Docker Compose for deploy.
  All open source; AGPL-compatible.
- **Hosting:** one small VPS (e.g. Hetzner CX-class: 2 vCPU / 4 GB RAM /
  40 GB NVMe, roughly €4–6/month in 2026 pricing) + domain (~€10–15/year) +
  off-site encrypted backups (object storage, ~€1–2/month at our size).
  **Total ≈ €6–9/month** at launch scale.
- **Pros:** flat predictable cost; full control of data and logs (privacy);
  portable to any host in an afternoon; Postgres handles catalog, mappings,
  signals, queue and search (full-text) without extra services; simple
  mental model for volunteers.
- **Cons:** we patch the OS and run backups ourselves; single server =
  downtime during failures/upgrades (acceptable at launch; the offline queue
  means no user data is lost); scaling later means a bigger box or a second
  node, decided then.
- **Growth path:** bigger VPS → separate DB host → read replica + CDN for
  public catalog pages. Each step is a ledger-visible, community-approved
  cost increase.

## Option B — Serverless edge (Cloudflare Pages/Workers + D1)

- **Stack:** static/SSR frontend on Pages, API in Workers, SQLite (D1),
  KV cache. Free tier is generous (100k Worker requests/day, D1 5 GB);
  paid tier starts at $5/month.
- **Pros:** near-zero ops; global edge caching; $0–5/month to start.
- **Cons:** vendor lock-in in practice (Workers/D1 APIs are not portable);
  free-tier CPU limits (10 ms/request) fight auth/SSR workloads; account
  ownership by one person is a governance risk; terms/pricing can change
  under us; debugging distributed limits is harder for volunteers. A project
  meant to outlive companies should not be built inside one company's
  proprietary runtime.
- **Verdict:** fine for a static announcement/docs site; not for the core.

## Option C — Federated/self-host-first (ActivityPub-style instances)

- **Stack:** same monolith as A, but designed so communities run their own
  instances that federate catalog corrections and dub votes.
- **Pros:** maximally aligned with "owned by no one"; no single server to fund.
- **Cons:** federation multiplies moderation, spam, identity and sync
  complexity before we have even one working instance; cross-tracker OAuth
  tokens on many small instances is a security burden; launch would be years
  later.
- **Verdict:** keep the data model export-friendly so federation stays
  possible later; do not start here.

## Recommendation

**Option A**, with these guardrails:

1. **Portability test:** the whole stack must run from `docker compose up`
   on a laptop, and a full export (catalog + mappings + user data) must
   restore onto a fresh server. Tested in CI, not just promised.
2. **Cost ceiling:** launch budget ≤ €10/month all-in; any increase needs a
   public ledger entry and community notice before purchase.
3. **No proprietary services** in the core path. Email/push providers, if
   added, must be replaceable and listed in the ledger.
4. **Backups:** automated, encrypted, off-site, restore-tested quarterly;
   backup keys held by ≥2 ledger stewards (never one person).
5. **Static docs/announcement** may live on GitHub Pages (free, already
   where the repo is) — separate from the app server.
6. **Region:** EU hosting is a reasonable default (GDPR, cheap VPS market);
   final region is a community decision recorded here.

## Open questions for the community

- SvelteKit vs Nuxt vs plain server-rendered templates (contributor pool)?
- Do we need Redis at launch? (Proposal: no — Postgres queue + in-process
  cache until measured need.)
- Search: Postgres full-text first; dedicated engine only if proven needed.
- Who are the first ≥2 stewards with server/backup access?

## References

- Hetzner entry VPS pricing/specs (2026): https://serverspotter.com/tool/hetzner-cloud
- Cloudflare free-tier limits: https://freetiertracker.com/cloudflare/
