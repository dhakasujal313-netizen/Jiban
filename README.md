# Private Social Universe

> A private digital home where friendships live, moments are shared, and memories never disappear.

Private Social Universe (PSU) is a **room-first private social network**. Friends create permanent rooms, and every room is its own independent social network with its own feed, reels, photos, blogs, chat, calls, memories, and profiles. There is no public feed, no public profile, and no public media.

> **Status:** Pre-implementation. This README documents the product specification, architecture, and acceptance criteria. Nothing listed here should be treated as implemented until its checklist item is ticked and its tests pass.

---

## Table of Contents

1. [Core Rule](#1-core-rule)
2. [Feature Overview](#2-feature-overview)
3. [Tech Stack](#3-tech-stack)
4. [Architecture](#4-architecture)
5. [Identity and Authentication](#5-identity-and-authentication)
6. [Rooms, Roles and Permissions](#6-rooms-roles-and-permissions)
7. [Data Model](#7-data-model)
8. [Security and Storage](#8-security-and-storage)
9. [Uploads and Realtime Sync](#9-uploads-and-realtime-sync)
10. [Demo Content and Cleanup](#10-demo-content-and-cleanup)
11. [Voice, Video and Live](#11-voice-video-and-live)
12. [AI Layer](#12-ai-layer)
13. [Navigation and UX](#13-navigation-and-ux)
14. [Project Structure](#14-project-structure)
15. [Getting Started](#15-getting-started)
16. [Environment Variables](#16-environment-variables)
17. [Testing](#17-testing)
18. [Implementation Phases](#18-implementation-phases)
19. [Acceptance Criteria](#19-acceptance-criteria)
20. [Known Risks and Open Decisions](#20-known-risks-and-open-decisions)
21. [Deployment](#21-deployment)
22. [Contributing and Engineering Rules](#22-contributing-and-engineering-rules)

---

## 1. Core Rule

**A user must create or join a room before accessing any social feature.**

- Every social object (post, reel, photo, blog, comment, reaction, message, album, memory, notification, call, search result, AI output, media file) belongs to exactly one room.
- Users only see content from rooms where they are **active, authorized members**.
- Access cannot be gained by manipulating IDs, URLs, API requests, or storage paths.
- Leaving a room revokes access immediately. Leaving never deletes a room.
- Rooms are permanent until the **host** explicitly deletes them.
- One identity can belong to many rooms.
- Explore, search, and AI are also strictly room-scoped.

---

## 2. Feature Overview

| Area | Highlights |
|---|---|
| **Feed** | Pinterest-style masonry, cursor pagination, infinite scroll, lazy loading, exactly **5** initial skeleton cards |
| **Reels** | TikTok-style vertical video, autoplay (muted), audio toggle, likes, comments, saves, playlists |
| **Photos / Albums** | Galleries, shared albums, tags, captions, featured photos, search |
| **Blogs** | Rich-text editor, drafts, cover images, embeds, comments, reactions |
| **Profiles** | One account, a separate customizable profile per room |
| **Chat** | Channels, group chat, DMs, replies, reactions, edit/delete, pins, search, read receipts, typing, presence, voice notes, attachments |
| **Calls and Live** | LiveKit voice/video, screen share, persistent voice channels, live rooms, watch-together |
| **Memories** | Timelines, monthly/yearly collections, on-this-day, anniversaries, AI recaps (never invented) |
| **Explore** | Trending, popular, recommended, featured, all room-scoped |
| **AI** | Captions, blog assist, tagging, natural-language search, summaries, recommendations, moderation assist |
| **Activity** | Room-aware notifications, quiet hours, muting, push, privacy-safe previews |
| **Customization** | Per-room theme, icon, cover, accent colors, widgets, pinned memories, announcements |

---

## 3. Tech Stack

**Frontend:** Next.js, React, TypeScript, Tailwind CSS, PWA support, reusable component architecture.

**Mobile:** Capacitor (Android and iOS), shared app logic, native camera/gallery, push notifications where configured.

**Backend (Supabase):** PostgreSQL (single source of truth), Auth, Row Level Security, Storage, Realtime, Edge Functions, migrations.

**Communication:** LiveKit (WebRTC).

**Optional infrastructure:** Redis only where caching, background jobs, or rate limiting is justified. A provider-independent AI integration layer. Workers where background processing requires them.

**Principles:** No second database. No hardcoded secrets. Service-role keys never reach the client.

---

## 4. Architecture

```
┌────────────────────────────┐
│  Next.js PWA / Capacitor   │  Android, iOS, Web
└──────────────┬─────────────┘
               │ HTTPS / WSS
┌──────────────▼─────────────┐      ┌──────────────┐
│  Next.js server routes     │─────▶│   LiveKit    │ (token issued only after
│  + Supabase Edge Functions │      │   (WebRTC)   │  room membership check)
└──────────────┬─────────────┘      └──────────────┘
               │
┌──────────────▼──────────────────────────────────┐
│ Supabase                                        │
│  PostgreSQL + RLS   Auth   Storage (private)    │
│  Realtime           Edge Functions              │
└──────────────┬──────────────────────────────────┘
               │
        ┌──────▼───────┐        ┌────────────────┐
        │ AI providers │        │ Redis (optional)│
        │ (server-side)│        └────────────────┘
        └──────────────┘
```

Key decisions:

- **Postgres is the source of truth.** Realtime only signals changes; clients re-fetch persisted data on reconnect to recover missed events.
- **Authorization is enforced in the database (RLS)** and re-checked in server code. The frontend is never trusted.
- **Versioned APIs** (`/api/v1/...`) with generated OpenAPI documentation.
- **Modular backend domains:** auth, users, profiles, rooms, membership, invitations, posts, media, reels, blogs, albums, memories, messaging, calls, live, notifications, explore, AI, moderation, admin.

---

## 5. Identity and Authentication

Email-free onboarding. No mandatory email or phone.

**Create identity:** full name, country, unique User ID, and three user-chosen security questions with answers.

**Log in on a new device:** enter User ID, answer the three questions, establish a session, restore profile and room memberships.

**Implementation notes:**

- Use Supabase Auth for session infrastructure, with a **server-side identity mapping** from User ID to an auth user. Only supported Supabase mechanisms are used.
- Security answers hashed with **Argon2id** (normalized before hashing).
- Refresh-token rotation, rate limiting, progressive login delays, suspicious-login detection, device session management, session revocation, secure logout.
- **Recovery codes** issued at signup as a second recovery factor.
- Security questions alone are weak. Users are told plainly that easily guessed answers (nickname, favourite food) are a risk, and recovery codes are strongly encouraged.

**Identifiers kept strictly separate:** Internal User ID, Public Username, Host ID, Room ID, Invitation Code.

---

## 6. Rooms, Roles and Permissions

**Creation fields:** name, description, country, password, cover image, icon. Generates Room ID, host identity, invitation link, optional invitation codes.

**Join methods:** Room ID + password, invitation link, invitation code, direct invitation by User ID or username.

**Invitation codes** support expiry, usage limits, revocation, and permission restrictions.

**Capacity:** max **25 members including the host**, enforced **transactionally in PostgreSQL** (safe under simultaneous joins).

**Persistence:** rooms and content survive everyone leaving, and app and server restarts. Delete is a separate, host-only, explicitly confirmed action.

| Role | Capabilities |
|---|---|
| **Host** | Full ownership, settings, invite/remove, assign admins, permissions, moderation, transfer ownership, delete room |
| **Admin** | Manage members, invitations, settings; moderate content |
| **Moderator** | Moderate posts and comments, review reports |
| **Member** | Upload, post, create reels/blogs, comment, react, join calls, create albums where permitted |

All permissions are enforced on the backend.

---

## 7. Data Model

Normalized PostgreSQL schema with primary keys, foreign keys, unique constraints, indexes, timestamps, soft deletion where needed, and transactional operations.

```
Identity & devices   users, user_security_questions, user_devices, user_sessions
Rooms                rooms, room_members, room_roles, room_invitations, room_settings, room_profiles
Content              posts, post_media, reels, blogs, albums, album_items, memories, memory_items
Interaction          comments, reactions, saved_items
Messaging            chat_channels, conversations, conversation_members, messages,
                     message_attachments, voice_messages
Realtime comms       calls, call_participants, live_sessions, watch_parties
Notifications        notifications, notification_preferences
Moderation & audit   reports, moderation_actions, audit_logs
AI & activity        ai_jobs, ai_embeddings, activity_events
```

Every room-owned table carries a `room_id` and an RLS policy requiring active membership. Demo rows carry an explicit `is_demo` flag. All schema changes ship as migrations in `supabase/migrations/`.

---

## 8. Security and Storage

**RLS is mandatory** on posts, media, profiles, comments, reactions, messages, attachments, blogs, albums, memories, and notifications.

**Private storage buckets:** `profile-images`, `room-covers`, `posts`, `reels`, `blog-media`, `chat-attachments`, `voice-messages`, `memory-albums`.

- Room-aware object paths, e.g. `{room_id}/{user_id}/{object_id}`.
- Signed URLs or authorized media delivery only. **No permanent public URLs** for private content.
- Upload validation: MIME type, size limits, **file signature (magic bytes)**.
- LiveKit and AI tokens/keys issued and used server-side only, after membership checks.
- Notification previews never leak private content to unauthorized viewers.
- RLS tested with multiple independent users and rooms.

---

## 9. Uploads and Realtime Sync

**Upload pipeline:**

1. Select file(s) (gallery, camera, drag and drop).
2. Validate type, size, signature.
3. Verify room membership.
4. Upload binary to private Supabase Storage (resumable/multipart for large files).
5. Create the PostgreSQL media record bound to room and uploader.
6. Generate thumbnails and previews.
7. Confirm publish, then notify room subscribers via Realtime.

**States:** Preparing → Uploading → Processing → Publishing → Published | Failed. **"Published" is shown only after the database confirms the record.**

Also required: progress, cancel, retry (idempotent, no duplicate records), edit, delete, and safe handling of orphaned media.

**Sync:** Supabase Realtime for change notifications, room-scoped channels, with replace-on-switch subscriptions (no duplicates, no cross-room events). On reconnect, the client fetches the latest persisted state to recover missed events.

Browser-local storage is never the primary media store.

---

## 10. Demo Content and Cleanup

- All sample content is flagged `is_demo = true` and never mixed with real uploads.
- When a room publishes its **first genuine post**: mark the room as having real content, then run an authorized server-side cleanup that deletes only `is_demo` posts, media, reels, blogs, matching Storage objects, and sample metadata, then records completion.
- Cleanup is **idempotent**, **per-room**, and must preserve real content under every failure condition.
- A room with real content never returns to demo mode. If nothing remains, show a designed empty state.

---

## 11. Voice, Video and Live

Powered by **LiveKit**. Access tokens are issued only after server-side room membership verification.

- 1:1 and group voice, group video, persistent voice channels
- Camera/mic controls, screen sharing, participant list, host controls
- Connection-quality indicators, reconnection, call invitations, missed-call records
- Live rooms: group sessions, streaming, participant management, live chat, reactions
- Watch Together: synchronized play/pause/seek, shared playlists, invitations, live discussion (legally supported sources only)
- Call state is independent of room-browsing state, so switching rooms does not drop a call where supported

---

## 12. AI Layer

Provider-independent, server-side only. Features: caption generation, blog assistance, smart tagging, natural-language search, memory organization, conversation summaries, recommendations, recaps, moderation assistance, activity suggestions.

Rules:

- AI only reads content the requesting user is authorized to see, within the active room.
- AI **never invents** events, dates, conversations, or memories.
- Users control which content feeds automated recaps.
- Usage limits, error handling, and cost monitoring are required.
- No API keys in the client. If no provider is configured, features report that clearly rather than faking output.

---

## 13. Navigation and UX

**Mobile bottom nav:** Home, Explore, Create, Activity, Profile, with a persistent, easily reachable room switcher.

**Desktop:** adaptive sidebar (room selector, Home, Explore, Create, Chat, Activity, Profile). Not a stretched mobile layout.

**Room switcher:** recents, favourites, pins, search, icons, unread indicators, per-room notifications.

**Switching requirements:** no full reload; per-room navigation and scroll state preserved; stale data cleared immediately; Realtime subscriptions replaced without duplicates; no cross-room events.

**Feed skeletons:** exactly **five** masonry-style placeholders on initial load (image block, caption lines, small avatar, variable heights); a lightweight spinner for pagination; retry control on failure; no endless skeletons; no layout jumping.

**Design and accessibility:** dark and light themes, safe-area support, keyboard-aware chat, semantic HTML, labels, keyboard and screen-reader support, good contrast, reduced-motion support.

---

## 14. Project Structure

Proposed layout (to be adjusted after inspecting the actual repository):

```
.
├── apps/
│   └── web/                  # Next.js app (PWA) + Capacitor wrapper
│       ├── app/              # routes, server routes (/api/v1)
│       ├── components/
│       ├── features/         # feed, reels, blogs, chat, calls, memories, ...
│       ├── lib/              # supabase client, livekit, ai adapter
│       └── tests/
├── supabase/
│   ├── migrations/           # schema + RLS
│   ├── functions/            # edge functions (cleanup, tokens, AI, jobs)
│   ├── seed/                 # sample content (is_demo = true)
│   └── tests/                # RLS tests
├── docs/                     # API docs, OpenAPI, architecture notes
├── .env.example
└── README.md
```

---

## 15. Getting Started

**Prerequisites:** Node.js (LTS), a package manager (pnpm or npm), Supabase CLI, Docker (for local Supabase), a LiveKit project (cloud or self-hosted), an AI provider key (optional), Android Studio / Xcode for native builds.

```bash
# 1. Install dependencies
pnpm install

# 2. Start local Supabase and apply migrations
supabase start
supabase db reset

# 3. Configure environment
cp .env.example .env.local   # then fill in values

# 4. Run the app
pnpm dev

# 5. Mobile (after a web build)
pnpm build
npx cap sync
npx cap open android   # or ios
```

If a credential is missing, the related feature must show a clear "not configured" state. It must never fake a successful connection.

---

## 16. Environment Variables

Document every variable in `.env.example`. Expected set:

| Variable | Scope | Purpose |
|---|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | client | Supabase project URL |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | client | Public anon key (RLS-protected) |
| `SUPABASE_SERVICE_ROLE_KEY` | **server only** | Never exposed to the client |
| `LIVEKIT_URL` | client/server | LiveKit server URL |
| `LIVEKIT_API_KEY` | **server only** | Token signing |
| `LIVEKIT_API_SECRET` | **server only** | Token signing |
| `AI_PROVIDER` | server | Selected AI provider |
| `AI_API_KEY` | **server only** | Provider key |
| `AI_MONTHLY_BUDGET` | server | Cost cap / monitoring |
| `REDIS_URL` | server (optional) | Rate limiting / caching |
| `PUSH_*` | server (optional) | Push notification credentials |

---

## 17. Testing

Unit, integration, and end-to-end tests are required. Mandatory scenarios:

- **A** Identity creation and recovery
- **B** Create and join a room
- **C** Join three rooms and switch without logging out
- **D** Rooms persist after everyone leaves
- **E** Photo upload on Android appears on desktop
- **F** Video upload plays on another device
- **G** Blog publishes in real time
- **H** Chat persistence across devices
- **I** Voice and video calls
- **J** Shared memories
- **K** Unauthorized cross-room access blocked
- **L** Copied private media links fail
- **M** Room switching during active calls
- **N** Recovery on a different device
- **O** Mobile and desktop responsive layouts
- **P** Simultaneous joins against the 25-member limit
- **Q** Upload failure and recovery
- **R** Demo-content cleanup
- **S** Realtime reconnection and missed-event recovery
- **T** Notification privacy

**All critical privacy tests (K, L, T and RLS suites) must pass before release.**

---

## 18. Implementation Phases

| # | Phase | Status |
|---|---|---|
| 1 | Architecture, environment inspection, Supabase configuration | ☐ |
| 2 | Database schema, migrations, RLS | ☐ |
| 3 | Identity creation, authentication, recovery | ☐ |
| 4 | Room creation, joining, permissions, membership | ☐ |
| 5 | Global room switcher and navigation | ☐ |
| 6 | Responsive design system | ☐ |
| 7 | Masonry feed and real media uploads | ☐ |
| 8 | Realtime sync and demo cleanup | ☐ |
| 9 | Reels, photos, blogs, profiles | ☐ |
| 10 | Chat and private messaging | ☐ |
| 11 | Voice, video, live rooms, watch parties | ☐ |
| 12 | Albums and memories | ☐ |
| 13 | Explore and AI | ☐ |
| 14 | Notifications and customization | ☐ |
| 15 | Security, optimization, QA | ☐ |
| 16 | Production deployment and documentation | ☐ |

Security foundations (phases 2 to 4) must not be skipped to speed up UI work.

---

## 19. Acceptance Criteria

The product is complete only when all of the following hold:

1. Email-free identities can be created and securely recovered.
2. Permanent rooms can be created and joined by credentials or invitations.
3. Capacity is capped at 25 and enforced transactionally.
4. Users can join multiple rooms and switch without logging out.
5. Social features are unreachable without room membership.
6. Every feed, chat, profile, and media object is private to its room.
7. Masonry feed works; exactly five initial skeletons appear.
8. Real photos and videos upload to Supabase Storage, persist, and sync across devices in real time.
9. Demo content is safely removed after each room's first genuine post.
10. Reels play real videos; blogs and photos work.
11. Chat and voice messages work in real time.
12. Voice and video calls run on real LiveKit infrastructure.
13. Memories persist; Explore respects room permissions.
14. AI uses real configured providers.
15. Notifications work and respect privacy.
16. Mobile and desktop layouts both work.
17. Unauthorized cross-room access is blocked.
18. Data survives restarts.
19. All critical workflows have automated tests.

---

## 20. Known Risks and Open Decisions

These are worth resolving early, before the relevant phase begins:

- **Email-free auth on Supabase Auth.** Supabase Auth is built around email, phone, OAuth, and anonymous sign-in. The User ID flow likely needs a server-side mapping (for example a synthetic internal identifier, or custom session minting from an Edge Function). Prototype this in Phase 3 before building on it.
- **Account recovery strength.** Three security questions are guessable, especially among friends who know each other. Recovery codes, attempt throttling, and notifying existing devices are essential, not optional.
- **Room password plus invite code plus Room ID** are three overlapping join paths. Define precedence, brute-force protection, and rate limits for each.
- **Realtime plus RLS scale.** Realtime with RLS-filtered `postgres_changes` has throughput limits; consider Broadcast channels per room for chat and presence, with Postgres as the durable record.
- **Video processing.** Thumbnails, transcoding, and adaptive streaming are not provided by Supabase Storage alone. Decide on an external worker or transcoding service.
- **Signed URL volume.** A masonry feed can require many signed URLs per page; batch generation and sensible expiry/caching are needed.
- **LiveKit during room switches.** Keeping a call alive while navigating requires call state to live above the room-scoped React tree.
- **Watch Together media sources.** Only legally permitted content; define supported sources (user-uploaded videos, licensed embeds).
- **Scope.** This is a very large product. Treat the phases as milestones with working, tested increments, not a single delivery.
- **Minors and moderation.** Define age policy, reporting, and content-moderation obligations before launch.

---

## 21. Deployment

- **Supabase:** hosted project; apply migrations via CI (`supabase db push`); deploy Edge Functions; configure Storage buckets as private; verify RLS before go-live.
- **Web:** deploy Next.js to a Node-capable host (e.g. Vercel or a container platform) with server-only secrets configured in the host.
- **LiveKit:** managed cloud or self-hosted; configure TURN for restrictive networks.
- **Mobile:** build with Capacitor and publish through Google Play and the App Store; configure push credentials.
- **Do not claim a deployment succeeded without verifying it** (health checks, smoke tests, RLS checks).

---

## 22. Contributing and Engineering Rules

**Never:**

- Fake uploads, calls, Realtime, or AI responses
- Use hardcoded posts as production data
- Leave primary buttons non-functional
- Expose secrets or the service-role key to the client
- Bypass RLS or expose another room's content
- Delete genuine content during demo cleanup
- Claim functionality that does not work

**Always:**

- Write modular, typed (TypeScript) code
- Ship schema changes as migrations
- Test every major feature and fix failures
- Keep this README, `.env.example`, setup, API docs, testing, and deployment instructions current
- Track completed and pending work in the phase table above

---

**The central rule never changes:** a user must create or join a room to use the application. Every room is an independent private social network.
