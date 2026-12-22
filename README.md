# CollaBoard — Real-Time Collaborative Whiteboard

CollaBoard is a full-stack collaborative whiteboard designed around **event sourcing, server-authoritative synchronization, and room-based collaboration**. Multiple participants can draw, annotate, erase, and share a persistent canvas while the backend coordinates committed operations through PostgreSQL and Socket.IO.

**[Live Demo](https://collaboard-delta.vercel.app/)** · **[Source Code](https://github.com/karann0077/collaboard)**

## Screenshots

### Homepage

![CollaBoard homepage](assets/homepage.png)

### Collaborative whiteboard

![CollaBoard whiteboard](assets/whiteboard.png)

## Features

- **Real-time collaboration:** Create or join a board using an eight-character room code, with Socket.IO communication between participants.
- **Canvas tools:** Freehand drawing, rectangles, circles, lines, arrows, text annotations, object-based erasing, adjustable colors, stroke thickness, and solid, dashed, or dotted styles.
- **Persistent board state:** PostgreSQL stores canonical drawing operations with unique event IDs and monotonic per-room sequence numbers.
- **Collaborative undo/redo:** The server selects reversible operations for the current actor and appends control events instead of modifying the historical event log.
- **Sequence-aware synchronization:** Clients track document versions, discard already-applied events, buffer incoming operations during synchronization, and request missing events when detecting a sequence gap.
- **Periodic snapshots:** Document projections are stored at sequence checkpoints to support snapshot-plus-delta synchronization.
- **Live presence:** Redis tracks active connections through expiring records and heartbeats. Remote cursors are displayed with actor-specific colors.
- **Guest sessions and access roles:** Signed guest-session cookies identify actors; the backend supports owner, editor, and viewer roles and expiring role-based invitations.
- **Automatic room cleanup:** A scheduled job identifies inactive rooms and checks active Redis presence before attempting deletion.

## Tech Stack

| Layer | Technologies |
| --- | --- |
| Frontend | React 18, Vite, React Router, HTML5 Canvas |
| Backend | Node.js, Express.js, Socket.IO |
| Shared domain model | TypeScript, npm workspaces |
| Persistence | PostgreSQL 15, JSONB, SQL migrations |
| Real-time infrastructure | Redis 7, Socket.IO Redis adapter |
| Scheduled jobs | node-cron |
| Testing | Node.js built-in test runner, node:assert |
| Deployment | Vercel, Render, Supabase, Upstash |
| Local infrastructure | Docker Compose |

## System Architecture

```mermaid
flowchart LR
    A["React / Canvas client A"] <-->|Socket.IO| S1["Node.js instance A"]
    B["React / Canvas client B"] <-->|Socket.IO| S2["Node.js instance B"]
    S1 <-->|Pub/Sub| R[("Redis")]
    S2 <-->|Pub/Sub| R
    S1 <-->|Transactions and replay| P[("PostgreSQL")]
    S2 <-->|Transactions and replay| P
    R --- PR["Presence, rate limits, locks"]
    P --- EV["Events, room sequences, snapshots, memberships"]
```

The PostgreSQL event log acts as the durable source of truth. Redis distributes room broadcasts across server instances and maintains short-lived collaboration metadata. Each browser maintains a local document replica derived from server-issued events.

### Command lifecycle

```mermaid
sequenceDiagram
    participant C as React client
    participant S as Express / Socket.IO
    participant P as PostgreSQL
    participant R as Redis adapter
    participant O as Other clients

    C->>S: command (requestId, eventId, type, payload)
    S->>S: Check session, room, role and rate limit
    S->>S: Validate drawing command
    S->>P: Begin transaction and check event identity
    P->>P: Allocate next room sequence and insert event
    P-->>S: Committed event
    S-->>C: command-ack
    S->>R: Broadcast event-committed
    R-->>O: Deliver committed event
    O->>O: Apply event or request synchronization
```

The diagram describes the normal drawing-command path. Undo and redo are processed by their own server-side transaction handlers.

## Core Engineering Design

### 1. Append-only event sourcing

Instead of storing the board as a mutable JSON blob, CollaBoard persists individual domain events in the canonical `events` table. A database trigger rejects direct updates and deletes on that table.

Each event contains:

| Field | Purpose |
| --- | --- |
| `event_id` | Globally unique event identity |
| `room_id` | Board to which the event belongs |
| `seq` | Canonical ordering within a room |
| `event_type` | Drawing operation or control event |
| `actor_id` | Server-recognized actor |
| `payload` | JSONB operation data |
| `target_event_id` | Event referenced by an undo/redo control event |
| `created_at` | Database-generated creation timestamp |

Supported events:

| Domain events | Control events |
| --- | --- |
| `stroke.created` | `event.undone` |
| `shape.created` | `event.redone` |
| `text.created` | |
| `object.updated` | |
| `object.deleted` | |
| `board.cleared` | |

The shared `projectEvents()` function reconstructs the document by sorting events by sequence, resolving the latest control event for each target, and applying the effective domain events in order. Both backend and frontend use the shared domain model.

### 2. Atomic sequencing and idempotency

Concurrent clients can submit operations to different backend instances. The server uses PostgreSQL's `next_seq_for_room()` function, which performs an atomic `UPDATE ... RETURNING` on the room's sequence counter.

- Allocation and event insertion occur in the same transaction.
- A unique constraint on `(room_id, seq)` protects sequence uniqueness.
- The normal event append path takes a transaction-scoped advisory lock keyed by the event ID.
- An existing event ID with matching room, actor, event type, payload, and target is returned instead of creating a duplicate.
- Reusing the same ID for different event data is rejected.

This provides a server-assigned total order within each room rather than relying on client timestamps or network arrival order.

### 3. Server-authoritative undo and redo

Undo and redo are represented by new immutable control events referencing previously committed domain events.

- **Undo:** Selects the latest effective domain event belonging to the current actor.
- **Redo:** Selects the actor's latest applicable undone event.
- **Redo invalidation:** A newer domain operation by that actor can invalidate redo.
- **Projection:** The newest control event determines whether a targeted domain event contributes to the reconstructed document.

Undo is scoped by actor ownership of the operation, not by a global stack. Operations such as clearing or deleting an object can still have room-wide visual effects.

The original `draw_events` / `undone` soft-delete implementation is legacy. The canonical migration converts that history to the `events` model.

### 4. Client synchronization and recovery

The client sync engine tracks `lastAppliedSeq`, document state, a syncing flag, and buffered events.

- On joining, the server sends a projected document and its base sequence.
- A live event with an already-applied sequence is ignored.
- A sequence gap triggers a synchronization request.
- During synchronization, incoming events can be buffered.
- The server can respond with missing events or a snapshot followed by the subsequent events.
- The client rejects an authoritative document installation older than its current version.

A server-side gap threshold of 50 events influences when snapshot-based synchronization is considered. If a suitable snapshot is unavailable, the server returns events instead.

### 5. Distributed real-time communication

The Socket.IO Redis adapter uses separate Redis publishing and subscription connections to distribute room broadcasts.

Redis also supports:

- **Presence:** Sorted sets track connection expiry, while hashes store participant identity and display information.
- **Heartbeats:** Clients send a heartbeat every 15 seconds; presence records use a 45-second expiry window.
- **Rate limiting:** Redis-backed fixed-window counters limit operations per actor.
- **Distributed locks:** Snapshot generation and room cleanup use expiring Redis locks to coordinate work across instances.

Cursor updates are throttled on the client to approximately **33 ms** between emissions (roughly 30 FPS). Cursor movement is transient and is not written to the canonical event log.

### 6. Snapshots and room lifecycle

By default, the snapshot service checks for checkpoints every 50 committed sequence positions. It uses a Redis lock to coordinate snapshot creation, replays the event history up to the checkpoint, and stores the result in PostgreSQL.

Snapshots can be used by the sync endpoint; the current initial room-join path still performs a full projection.

The room cleanup job runs daily at 02:00 in the server's configured timezone. It selects rooms inactive for seven days by default, checks Redis for active presence, and attempts to delete eligible rooms under a distributed lock. Activity timestamps are updated on joins, heartbeats, and drawing commands.

### 7. Sessions, authorization and validation

- Guest actor IDs are issued by the server and authenticated using HMAC-SHA256-signed cookies.
- Session cookies are HttpOnly; production configuration enables Secure and SameSite=None for the cross-site frontend/backend deployment.
- Room creators are assigned the owner role.
- Guests joining by room code default to editor unless an explicit membership role exists.
- Viewers are blocked from modifying the board by server-side authorization and disabled drawing controls.
- Owners can create editor or viewer invitations through the backend API; invitations expire after 24 hours by default.
- Express uses Helmet, configured CORS, Origin/Referer-based CSRF checks for HTTP requests, and a 64 KB JSON body limit.
- Drawing commands validate event and object IDs, supported event types, coordinates, stroke length, text length, and selected properties.

The current application exposes guest authentication only. Older account-registration code and user tables remain in the repository, but registration and login routes are not mounted.

### Rate limits

| Operation | Maximum | Window |
| --- | ---: | --- |
| Drawing | 50 | 1 second |
| Cursor updates | 30 | 1 second |
| Undo/redo | 10 | 1 second |
| Clear board | 2 | 60 seconds |
| Sync requests | 10 | 1 second |

## Database Design

| Table | Responsibility |
| --- | --- |
| `rooms` | Room metadata, owner actor, and activity timestamps |
| `room_sequences` | Atomic per-room sequence counters |
| `events` | Canonical append-only event log |
| `snapshots` | Versioned document projections |
| `room_members` | Actor membership and room roles |
| `room_invites` | Invite codes, roles, creators, and expiration |
| `schema_migrations` | Applied SQL migration tracking |

The migration history also includes the legacy `users` table and the archived drawing-event table. Indexes support ordered room replay, per-actor event lookup, control-event target lookup, and membership queries.

## API Reference

### HTTP endpoints

| Method | Endpoint | Purpose |
| --- | --- | --- |
| POST | `/api/auth/guest` | Create or reuse a signed guest session |
| POST | `/api/rooms` | Create a room and assign its creator as owner |
| POST | `/api/rooms/:roomId/invites` | Create a role-based invite as room owner |
| POST | `/api/invites/:code/redeem` | Redeem an invite for the current actor |
| GET | `/health` | Basic server health response |

### Socket.IO events

| Client to server | Server to client |
| --- | --- |
| `join-room` | `initial-state`, `participants` |
| `command` | `command-ack`, `event-committed` |
| `sync-request` | `sync-response` |
| `cursor-move` | `remote-cursor` |
| `heartbeat` | — (refreshes presence and room activity) |

On disconnect, the server broadcasts `participants` and `remote-cursor-removed`. The server also emits `room-not-found` and `error-message` for applicable errors.

## Project Structure

```text
collaboard/
├── assets/
├── client/
│   ├── src/
│   │   ├── canvas/
│   │   │   └── renderer.js
│   │   ├── collaboration/
│   │   │   ├── commandClient.js
│   │   │   ├── socket.js
│   │   │   └── syncEngine.js
│   │   ├── components/
│   │   ├── hooks/
│   │   ├── pages/
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── package.json
│   └── vite.config.js
├── packages/
│   └── shared/
│       ├── src/
│       │   ├── applyDomainEvent.ts
│       │   ├── commandTypes.ts
│       │   ├── document.ts
│       │   └── eventTypes.ts
│       └── package.json
├── server/
│   ├── auth/
│   ├── collaboration/
│   ├── db/
│   │   ├── migrations/
│   │   ├── migrate.js
│   │   ├── postgres.js
│   │   └── redis.js
│   ├── events/
│   ├── jobs/
│   ├── middleware/
│   ├── presence/
│   ├── rateLimit/
│   ├── rooms/
│   ├── services/
│   ├── snapshots/
│   ├── test/
│   ├── utils/
│   └── index.js
├── docker-compose.yml
├── package.json
├── package-lock.json
└── vercel.json
```

## Getting Started

### Prerequisites

- Node.js 18+ and npm with workspace support
- Docker and Docker Compose
- Git

### 1. Clone and install dependencies

```bash
git clone https://github.com/karann0077/collaboard.git
cd collaboard
npm install
```

Install from the repository root. The workspace postinstall script builds the shared TypeScript package.

### 2. Start PostgreSQL and Redis

```bash
docker compose up -d
docker compose ps
```

PostgreSQL runs on port 5432 and Redis runs on port 6379 by default.

### 3. Configure environment variables

Create `server/.env`:

```dotenv
PORT=4000
NODE_ENV=development
DATABASE_URL=postgresql://postgres:password@localhost:5432/collaboard
REDIS_URL=redis://localhost:6379
ALLOWED_ORIGIN=http://localhost:5173
SESSION_SECRET=replace-with-a-local-development-secret
ROOM_TTL_DAYS=7
SNAPSHOT_INTERVAL=50
```

The database username and password above are exclusively for the local Docker Compose configuration. Use unique, strong secrets for any shared or deployed environment. Never commit actual environment secrets.

Create `client/.env`:

```dotenv
VITE_SERVER_URL=http://localhost:4000
```

### 4. Apply database migrations

```bash
npm run migrate --workspace=server
```

Docker initializes the first two schema files on a fresh PostgreSQL volume. The migration runner applies and records the remaining migrations, including the canonical event conversion and guest actor membership model. Run the complete migration process before starting collaboration services.

For an existing production database, back up the database and pause writes before applying legacy-to-canonical migrations.

### 5. Start the backend

```bash
npm run start --workspace=server
```

### 6. Start the frontend

In a second terminal, from the repository root:

```bash
npm run dev --workspace=client
```

Open **http://localhost:5173**. Create or join a room through the homepage to obtain a guest session before connecting to the room.

## Testing

Build the shared package and run the server test suite from the root:

```bash
npm run build:shared
npm run test --workspace=server
```

The checked-in tests cover repeated undo/redo cycles, reversible board clearing, and independent reversibility during full document projection. They are focused unit tests rather than a comprehensive distributed-system integration or load test suite.

## Deployment

| Service | Provider |
| --- | --- |
| Frontend | Vercel |
| Node.js backend | Render |
| PostgreSQL | Supabase |
| Redis | Upstash |

### Frontend

The root-level `vercel.json` configures:

- Install command: `npm install`
- Build command: `npm run build:client`
- Output directory: `client/dist`

Set `VITE_SERVER_URL` to the deployed backend URL.

### Backend

Configure the service with the repository root as its working directory and install workspace dependencies.

```bash
# Build
npm ci && npm run build:server

# Apply migrations before starting the application
npm run migrate --workspace=server

# Start
npm run start --workspace=server
```

Required production environment configuration:

```dotenv
NODE_ENV=production
DATABASE_URL=<postgresql-connection-string>
REDIS_URL=<redis-connection-string>
ALLOWED_ORIGIN=https://collaboard-delta.vercel.app
SESSION_SECRET=<strong-random-signing-secret>
ROOM_TTL_DAYS=7
SNAPSHOT_INTERVAL=50
```

Keep the session signing secret consistent across backend instances. For a multi-instance deployment, configure the hosting infrastructure for Socket.IO transport requirements (including sticky sessions when HTTP long-polling is enabled).

## Current Scope and Future Improvements

The repository demonstrates a centralized event-sourcing approach to collaborative editing, with shared projection logic and Redis-backed coordination. It is not a CRDT or operational-transformation implementation.

Areas for further development include:

- Applying control events to live client replicas, including undo/redo that targets events before a snapshot.
- Extending end-to-end duplicate-command handling to undo/redo and failure recovery.
- Optimizing initial room joins using compatible snapshots and incremental replay.
- Testing room cleanup against the event immutability trigger and cascading foreign keys.
- Completing invite-based user flows and improving direct-link guest session initialization.
- Adding multi-instance integration tests, failure-injection tests and reproducible latency/throughput benchmarks.

The project includes mechanisms intended to support horizontal scaling; maximum concurrency and latency have not been established by published load tests.

---

Built by **[Karan Raj](https://github.com/karann0077)**.
