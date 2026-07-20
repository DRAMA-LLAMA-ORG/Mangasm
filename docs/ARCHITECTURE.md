# Architecture

## System shape

```
┌──────────────────────┐        ┌───────────────────────────────┐
│  iOS app (SwiftUI)    │        │  Supabase                      │
│                       │        │                                │
│  AuthManager  ───────────────► │  Auth (phone OTP + OAuth/PKCE) │
│  MapViewModel ───────────────► │  Postgres + PostGIS            │
│  ChatViewModel───────────────► │   - profiles, events, messages │
│  EventViewModel──────────────► │   - reputation, vouches, …     │
│                       │        │  Realtime  (presence, DMs)     │
│                       │        │  Edge Functions (Deno)         │
└──────────────────────┘        │   - recalculate-score          │
                                 │   - file-report                │
                                 └───────────────────────────────┘
```

The iOS client talks to Supabase with the **anon key** only. Privileged work
(scoring, report flagging, future selfie verification) runs in edge functions
with the **service-role key**, which never leaves the server.

## Data model (entities)

- **profiles** — one row per `auth.users` row, created automatically by the
  `handle_new_user` trigger. Holds handle, display name, bio, `tags[]`,
  membership tier, verification flag, presence status, and the
  privacy-adjusted `location` (a PostGIS `geography(Point)`).
- **privacy_zones** — per-user home disguise. The app computes a disguised point
  (hidden / drift / landmark) and stores *that* as `profiles.location`; the raw
  GPS is never persisted server-side.
- **events** + **event_rsvps** — member-hosted events with a type, content tag
  (sfw/adult/explicit), geo point, optional capacity, and visibility. The street
  `address` is withheld by the app until ~2h before `starts_at`.
- **messages** — direct messages; Realtime delivers them live.
- **blocks**, **reports**, **vouches** — the safety + reputation inputs.
- **reputation_scores** — cached output of the scoring edge function.

## Reputation flow

1. Members **vouch** (positive only) and **report**.
2. `file-report` sets `timing_flag` when a report follows a recent block
   (spite-report shield).
3. `recalculate-score` aggregates vouches, events hosted, valid (non-flagged)
   reports, and blocks into a 0–100 score + tier, and upserts
   `reputation_scores`. Clients can read scores but never write them (RLS).

## Key RLS gates (enforced in DB, mirror these in the app's UI)

| Action          | Requirement                                         |
| --------------- | --------------------------------------------------- |
| Host an event   | Plus member **and** verified **and** account ≥ 30 days |
| Vouch           | Account ≥ 14 days, not blocked with the vouchee     |
| See a profile   | Not banned, not blocked in either direction         |
| Premium events  | `visibility='premium'` visible only to Plus members |

## iOS client wiring (reference)

```swift
let url = Bundle.main.object(forInfoDictionaryKey: "SUPABASE_URL") as! String
let key = Bundle.main.object(forInfoDictionaryKey: "SUPABASE_ANON_KEY") as! String

let client = SupabaseClient(
    supabaseURL: URL(string: url)!,
    supabaseKey: key,
    options: .init(auth: .init(emitLocalSessionAsInitialSession: true))
)

// Map feed
let nearby: [NearbyUser] = try await client
    .rpc("users_within_radius", params: ["lat": lat, "lng": lng, "radius_m": 8047])
    .execute().value

// Events (this is the table that was missing before — it exists now)
let events: [Event] = try await client
    .from("events")
    .select()
    .eq("status", value: "live")
    .gte("starts_at", value: ISO8601DateFormatter().string(from: Date()))
    .order("starts_at", ascending: true)
    .execute().value
```

> Keys belong in a gitignored `Config.xcconfig` referenced from `Info.plist`
> (`SUPABASE_URL = $(SUPABASE_URL)`), not hardcoded in Swift.

## Not included here (intentionally)

Tokens/wallet, video rooms, and AI matchmaking are real product features but are
**not** in this initial schema — they add significant surface area and should
land as their own migrations (`0003_tokens.sql`, `0004_video_rooms.sql`,
`0005_matchmaking.sql`) once the core map/events/messaging/reputation loop is
proven against real usage. Ship the core, then layer them on.
