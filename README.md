# Mangasm — Backend

The Supabase backend for **Mangasm**, an 18+ LGBTQ+ social / dating platform:
a Sniffies-style live map feed, member-hosted events with RSVPs, direct
messaging, and a behaviour-based reputation + safety system.

This repository is the **data + server layer**. The iOS app (SwiftUI) lives
separately. This layer is deliberately platform-agnostic so the same schema and
functions serve the iOS client today and any web client later.

> **Why this repo exists:** the database schema had been *designed* but never
> committed as a runnable migration, which is what caused the recurring
> `PGRST205 "Could not find table public.events"` error in the app. The
> migrations here are the real, version-controlled source of truth. Run them and
> that error goes away.

## Layout

```
supabase/
  migrations/
    0001_initial_schema.sql   # extensions, tables, helper fns, map RPC, triggers
    0002_rls_policies.sql     # Row Level Security for every table
  functions/
    recalculate-score/        # reputation scoring (edge function)
    file-report/              # report + spite-report shield
    _shared/cors.ts
  seed.sql                    # optional local dev seed
  config.toml                 # Supabase CLI config
docs/
  ARCHITECTURE.md             # data model + how the iOS app connects
.env.example                  # template for local secrets (never commit real keys)
```

## Quick start

### Option A — Supabase CLI (recommended)

```bash
# 1. Install the CLI: https://supabase.com/docs/guides/cli
# 2. Link to your project (or `supabase start` for a local stack)
supabase link --project-ref YOUR-PROJECT-REF

# 3. Apply the migrations
supabase db push

# 4. Deploy edge functions
supabase functions deploy recalculate-score
supabase functions deploy file-report
```

### Option B — SQL Editor (no CLI)

Open the Supabase dashboard → **SQL Editor** and run, in order:

1. `supabase/migrations/0001_initial_schema.sql`
2. `supabase/migrations/0002_rls_policies.sql`

Then, if the schema cache looks stale:

```sql
notify pgrst, 'reload schema';
```

## Core tables

| Table                | What it holds                                                |
| -------------------- | ----------------------------------------------------------- |
| `profiles`           | 1:1 with `auth.users` — handle, bio, tags, membership, location, presence |
| `privacy_zones`      | Home-location disguise (free for everyone, always)          |
| `events`             | Member-hosted events (type, content tag, geo, RSVP capacity)|
| `event_rsvps`        | Going / maybe / declined per member                         |
| `messages`           | Direct messages                                             |
| `blocks`             | Block list (bidirectional content hiding)                   |
| `reports`            | Reports + `timing_flag` spite-report shield                 |
| `vouches`            | Positive-only "thumbs up" (one per ordered pair)            |
| `reputation_scores`  | Cached 0–100 score + tier (written by edge function only)   |
| `referrals`          | 5-char referral codes                                       |

## The map feed query

```sql
select * from public.users_within_radius(
  lat := 34.0100, lng := -118.4900, radius_m := 8047  -- ~5 miles
);
```

Returns nearby, non-blocked, non-banned profiles ordered by distance, using a
PostGIS GiST index. Locations are stored already privacy-adjusted.

## Security model

- **RLS on every table.** Visibility, the event-hosting gate (Plus + verified +
  30 days), the 14-day vouch gate, and block-based hiding are all enforced in
  `0002_rls_policies.sql` — not just in the app.
- **Reputation scores are read-only to clients.** Only the service-role edge
  function writes them, so members can't inflate their own score.
- **Service-role key never ships to the client.** It belongs in edge functions
  and server environments only. See `.env.example`.

See [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) for the full data model and
how the iOS app wires up to this layer.

## Status / honesty note

Both migrations were executed against a throwaway **PostgreSQL 16 + PostGIS 3.4**
instance (with a minimal `auth.users` / `auth.uid()` shim to stand in for
Supabase) and applied cleanly. A smoke test confirmed: the new-user trigger
auto-creates `profiles` + `reputation_scores` rows, `users_within_radius`
returns neighbours with correct distances, the self-message and handle-format
constraints reject bad input, and re-running `0001` is idempotent.

What was **not** validated here: Supabase-specific runtime behaviour — real
`auth.uid()` under a logged-in JWT, the actual RLS allow/deny decisions per role,
Realtime, and the Deno edge functions. Apply against a staging Supabase project
and exercise those before promoting to production.
