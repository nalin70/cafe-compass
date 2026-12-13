# PRD: Real-Time Collaborative Editing Backend

**Working name:** SyncDoc
**Owner:** You | **Status:** Draft v1 | **Date:** 13 Dec 2026
**Stack:** Node.js + TypeScript, `ws`, Yjs (Phase 1) → custom CRDT (Phase 2), Redis, Postgres, Docker Compose

---

## 1. Overview

### 1.1 Problem
Real-time collaborative editing (Google Docs, Figma, Notion) is a hard backend problem: many clients edit the same state at once, networks drop, servers restart, and everyone must still converge to the identical document with no lost edits.

### 1.2 Product vision
A production-grade collaboration backend that lets multiple users edit a shared text document in real time, with presence, offline tolerance, durable storage and horizontal scaling. A minimal web editor serves as the demo client.

### 1.3 Goals
1. Multiple users edit one document concurrently and always converge.
2. Edits survive client disconnects, server crashes and restarts.
3. The system scales horizontally: two or more server nodes can serve the same document.
4. Behavior is **proven** by automated chaos tests and published load benchmarks.
5. Phase 2: replace Yjs with a self-implemented sequence CRDT, validated by property-based tests.

### 1.4 Non-goals (v1)
- Rich-text formatting, images, tables (plain text only in v1)
- Mobile apps, end-to-end encryption, billing
- Full user management UI (minimal auth only)
- Peer-to-peer (WebRTC) sync

### 1.5 Success criteria

| Metric | Target |
|---|---|
| Concurrent editors in one doc | 500 |
| p99 update broadcast latency (same region, one node) | < 100 ms |
| p99 under 2-node setup | < 150 ms |
| Data loss after server `kill -9` mid-edit | 0 acknowledged updates lost |
| Convergence in chaos test (1,000 runs) | 100% |
| Reconnect-to-synced time after 30 s offline, 500 buffered ops | < 2 s |
| Cold load of a doc with 1M historical updates | < 1 s (via snapshot) |

---

## 2. Users and use cases

**Primary persona: end user (editor).** Wants to type with others and see changes and cursors live, keep working through a flaky connection, and never lose work.

**Secondary persona: reviewer/interviewer.** Wants to understand quickly what's hard here, see evidence (benchmarks, chaos tests) and read the design reasoning.

**Key user stories**
- US-1: As a user, I create a document and share a link with a collaborator.
- US-2: As an editor, I see others' edits appear within ~100 ms.
- US-3: As an editor, I see other users' cursors and names.
- US-4: As an editor, if my Wi-Fi drops, I keep typing and my changes merge when I reconnect.
- US-5: As a viewer, I can read live but cannot edit (enforced server-side).
- US-6: As an owner, I can view version history and restore an earlier version (stretch).

---

## 3. Scope and phasing

| Phase | Scope |
|---|---|
| **MVP (Weeks 1-2)** | Single node, Yjs, WebSocket sync, persistence, reconnect, presence, basic demo editor |
| **V1 (Weeks 3-4)** | Auth + roles, multi-doc, multi-node via Redis, snapshots/compaction, load + chaos tests, observability, deployment |
| **V2 (Weeks 5-6)** | Custom CRDT (RGA/YATA-style) behind the same interface, property-based convergence tests, comparison benchmark vs Yjs |
| **Stretch** | Version history/restore, comments, offline-first client (IndexedDB), rate limiting, rich text |

---

## 4. Functional requirements

### 4.1 Documents
| ID | Requirement | Priority |
|---|---|---|
| FR-1 | Create, list, rename, delete documents via REST | P0 |
| FR-2 | Each document has a unique ID and an owner | P0 |
| FR-3 | Share a doc with another user with role `editor` or `viewer` | P1 |
| FR-4 | Optional share-link with role (token-based) | P2 |

### 4.2 Real-time sync
| ID | Requirement | Priority |
|---|---|---|
| FR-5 | Client connects via WebSocket to `/ws/docs/:docId?token=...` | P0 |
| FR-6 | On connect, client and server exchange state vectors and each sends only missing updates | P0 |
| FR-7 | Local edits are broadcast to all other clients in the room | P0 |
| FR-8 | Updates are idempotent; duplicate or out-of-order delivery never corrupts state | P0 |
| FR-9 | Concurrent edits from multiple clients always converge to the same state | P0 |
| FR-10 | Server rejects update messages from `viewer` connections | P0 |

### 4.3 Presence
| ID | Requirement | Priority |
|---|---|---|
| FR-11 | Clients broadcast cursor/selection, name and color | P0 |
| FR-12 | Presence is ephemeral: never persisted, expires after 30 s without heartbeat | P0 |
| FR-13 | Presence is removed immediately on clean disconnect | P0 |
| FR-14 | Presence works across nodes | P1 |

### 4.4 Persistence
| ID | Requirement | Priority |
|---|---|---|
| FR-15 | Every accepted update is durably appended to an update log | P0 |
| FR-16 | Periodic compaction merges the log into a snapshot | P0 |
| FR-17 | Loading a doc = latest snapshot + updates since | P0 |
| FR-18 | Idle docs are evicted from memory and reloaded on demand | P1 |

### 4.5 Reconnect and resilience
| ID | Requirement | Priority |
|---|---|---|
| FR-19 | Client auto-reconnects with exponential backoff + jitter | P0 |
| FR-20 | Edits made while offline are buffered and merged on reconnect | P0 |
| FR-21 | Server detects dead connections via ping/pong (30 s interval, 2 missed = close) | P0 |
| FR-22 | Slow consumers are handled via bounded send queues; on overflow the connection is closed and the client resyncs | P0 |

### 4.6 Auth
| ID | Requirement | Priority |
|---|---|---|
| FR-23 | Register/login returns a JWT (short-lived access token) | P0 |
| FR-24 | WebSocket connection authenticated and authorized (role lookup) at handshake | P0 |
| FR-25 | Permission revocation disconnects the user within 5 s | P2 |

### 4.7 Scaling
| ID | Requirement | Priority |
|---|---|---|
| FR-26 | Multiple server nodes can host the same document; updates propagate via Redis pub/sub | P0 (V1) |
| FR-27 | A node crash causes clients to reconnect to another node with no data loss | P0 (V1) |

### 4.8 Version history (stretch)
| ID | Requirement | Priority |
|---|---|---|
| FR-28 | Named or automatic snapshots; list and preview versions | P3 |
| FR-29 | Restore a version as a new forward edit (not a history rewrite) | P3 |

---

## 5. Non-functional requirements

| Category | Requirement |
|---|---|
| **Performance** | See success criteria (section 1.5). Memory per active doc < 5 MB for a 100 KB document |
| **Durability** | An update acknowledged as "saved" survives process crash and Redis loss; Postgres is the source of truth |
| **Availability** | Any single node can die without service interruption beyond reconnect time |
| **Consistency** | Strong eventual consistency: all replicas that have seen the same set of updates are identical |
| **Security** | JWT auth, server-side role enforcement, max message size (1 MB), per-connection rate limit, origin checks |
| **Observability** | Structured logs, Prometheus metrics, tracing for sync handshake |
| **Testability** | Deterministic simulation of network faults; seeded randomized tests |
| **Portability** | `docker compose up` brings up the entire system |

---

## 6. Architecture

```
┌──────────┐   WS   ┌────────────────────┐        ┌────────────┐
│ Browser  │◄──────►│  Node A            │◄──────►│            │
│ Editor   │        │  - WS gateway      │ pub/sub│   Redis    │
└──────────┘        │  - Doc manager     │        │            │
┌──────────┐   WS   │  - Persistence     │        └────────────┘
│ Browser  │◄──────►├────────────────────┤              ▲
└──────────┘        │  Node B (same)     │◄─────────────┘
                    └─────────┬──────────┘
                              ▼
                       ┌─────────────┐
                       │  Postgres   │  users, docs, members,
                       │             │  update log, snapshots
                       └─────────────┘
```

### 6.1 Components

1. **HTTP API (REST):** auth, document CRUD, membership.
2. **WebSocket gateway:** handshake auth, room join, heartbeat, framing, backpressure, rate limiting.
3. **Document manager:** keeps hot docs in memory (`Map<docId, DocRoom>`), reference-counts connections, loads from Postgres on first join, evicts after idle timeout (e.g. 60 s with 0 connections).
4. **Sync engine:** wraps the CRDT behind an interface (section 8), so Yjs and your custom CRDT are swappable.
5. **Persistence layer:** batched append to the update log, snapshot compaction job.
6. **Pub/sub bridge:** publishes local updates to `doc:{id}` in Redis; subscribes only for docs with local connections; tags messages with `originNodeId` to avoid echo.
7. **Presence service:** in-memory per-room awareness map with TTL; relayed through the same pub/sub bridge on a separate channel.
8. **Demo client:** CodeMirror 6 + provider that speaks the protocol; used for demos and E2E tests.

### 6.2 Write path
1. Client sends `UPDATE` frame.
2. Gateway checks role, size and rate limit.
3. Doc manager applies the update to the in-memory CRDT (idempotent).
4. Update is queued for batch persistence to `document_updates` (flush every ≤ 50 ms or 100 updates, in a single transaction).
5. After flush, the update is published to Redis and an `ACK` (with the server sequence number) goes to the sender.
6. Update is broadcast to local peers immediately after step 3. Remote nodes broadcast on receipt from Redis.

> **Decision:** local broadcast happens *before* persistence (low latency), but the sender's `ACK` waits for persistence (durability signal). If persistence fails, the room is flagged and clients receive an error and resync.

### 6.3 Read/connect path
1. WS handshake → JWT verified → role fetched.
2. Join room (load doc if cold: latest snapshot + tail updates).
3. Server sends `SYNC_STEP1` (its state vector). Client replies with `SYNC_STEP2` (updates the server lacks) and its own `SYNC_STEP1`. Server replies with the updates the client lacks.
4. Server sends the current awareness states.
5. Steady-state incremental updates.

---

## 7. Data model (Postgres)

```sql
users(
  id uuid pk, email text unique, password_hash text,
  display_name text, created_at timestamptz
)

documents(
  id uuid pk, owner_id uuid fk, title text,
  last_seq bigint default 0,
  created_at timestamptz, updated_at timestamptz,
  deleted_at timestamptz null
)

document_members(
  doc_id uuid fk, user_id uuid fk,
  role text check (role in ('owner','editor','viewer')),
  primary key (doc_id, user_id)
)

document_updates(
  doc_id uuid, seq bigint,            -- per-doc monotonic sequence
  update bytea not null,
  client_id text, created_at timestamptz default now(),
  primary key (doc_id, seq)
)

document_snapshots(
  doc_id uuid, up_to_seq bigint,
  state bytea not null, created_at timestamptz default now(),
  primary key (doc_id, up_to_seq)
)
```

**Sequence assignment:** per-doc counter via `UPDATE documents SET last_seq = last_seq + n ... RETURNING` inside the flush transaction.

**Compaction:** triggered when `updates since last snapshot > 500` or `bytes > 1 MB`, or on idle eviction. In one transaction: load snapshot + updates ≤ N, merge into new state, insert the snapshot with `up_to_seq = N`, delete updates ≤ N, and keep the last 2 snapshots.

---

## 8. Sync engine and CRDT design

### 8.1 Interface (so implementations are swappable)

```ts
interface CollabDoc {
  applyUpdate(update: Uint8Array, origin: string): void;      // idempotent
  encodeStateVector(): Uint8Array;
  encodeDiff(remoteStateVector: Uint8Array): Uint8Array;
  encodeFullState(): Uint8Array;
  on(event: 'update', cb: (update: Uint8Array, origin: string) => void): void;
  getText(): string;                                           // for tests/debug
}
```

### 8.2 Phase 1: Yjs
Use `Y.Doc` behind the interface. Protocol messages follow the y-protocols pattern (sync step 1/2, update, awareness).

### 8.3 Phase 2: custom sequence CRDT
- **Algorithm:** RGA first (simpler), optionally YATA-style later.
- **Item identity:** `(clientId, clock)`; each item holds `origin` (left neighbor at insert time), `char`, `deleted` flag.
- **Operations:** `insert(pos, text)`, `delete(pos, len)`; remote ops integrate by origin + deterministic tie-break on concurrent inserts (higher clientId wins, or YATA's rules).
- **State vector:** `Map<clientId, nextExpectedClock>`.
- **Encoding:** compact binary (varints) with run-length merging of consecutive inserts from the same client.
- **Tombstone GC:** safe removal when all known clients have seen the deletion (requires tracking minimum state vector per doc). Document the trade-off.
- **Validation:** property tests (section 10.2) plus a differential test against Yjs on the same op sequences (final text equality is not required if tie-breaks differ, but convergence *within* each implementation is).

---

## 9. Protocol specification

Binary WebSocket frames: `[1 byte type][payload]`.

| Type | Name | Direction | Payload |
|---|---|---|---|
| 0x00 | SYNC_STEP1 | both | state vector |
| 0x01 | SYNC_STEP2 | both | diff update |
| 0x02 | UPDATE | both | update bytes (client→server includes `clientMsgId` varint) |
| 0x03 | ACK | S→C | `clientMsgId`, `serverSeq` |
| 0x04 | AWARENESS | both | encoded awareness (cursor, name, color, clock) |
| 0x05 | ERROR | S→C | code + message (e.g. `FORBIDDEN`, `TOO_LARGE`, `RESYNC_REQUIRED`) |
| 0x06 | PING/PONG | both | none (also use WS-level ping) |

**Close codes:** 4001 unauthorized, 4003 forbidden/revoked, 4008 rate-limited, 4009 slow consumer (client should resync), 4010 server shutting down (reconnect immediately).

**Redis messages** (`doc:{id}`): `{originNodeId, type: update|awareness, payload}` (base64 or binary). Awareness uses a separate channel `doc:{id}:aw`.

**REST endpoints**

| Method | Path | Purpose |
|---|---|---|
| POST | `/auth/register`, `/auth/login` | Auth |
| GET/POST | `/docs` | List/create |
| GET/PATCH/DELETE | `/docs/:id` | Read/rename/delete |
| PUT/DELETE | `/docs/:id/members/:userId` | Share/revoke |
| GET | `/docs/:id/history` | Versions (stretch) |
| GET | `/healthz`, `/readyz`, `/metrics` | Ops |

---

## 10. Failure modes and testing

### 10.1 Failure matrix

| Failure | Expected behavior | Test |
|---|---|---|
| Client drops mid-edit | Edits buffered, merged on reconnect | Toxiproxy cut/restore |
| Duplicate update delivery | No state change | Replay same update N times |
| Out-of-order delivery | Pending updates held until deps arrive; final state identical | Shuffle updates in property test |
| Server `kill -9` | No acked update lost; clients reconnect and resync | Chaos script |
| Postgres temporarily unavailable | Room enters degraded mode, clients get error, no ack, resync when recovered | Stop DB container |
| Redis down | Single-node behavior continues; cross-node sync resumes and **reconciles via DB tail catch-up** on reconnect | Stop Redis |
| Node B misses pub/sub messages | Periodic anti-entropy: each node compares `last_seq` with Postgres every 5 s and pulls missing updates | Drop pub/sub messages |
| Slow client | Queue exceeds limit → close 4009 → client resyncs | Throttled client |
| Huge update | Rejected with `TOO_LARGE` | Fuzz |
| Role revoked | Connection closed within 5 s | Integration test |

### 10.2 Test strategy
1. **Unit tests:** framing, state vector math, permission checks, compaction logic.
2. **Property-based tests (`fast-check`):** random interleavings of insert/delete ops across N simulated clients, with random delivery order, duplication and delay; assert all replicas converge and that `getText()` equals across replicas. This is critical for the custom CRDT.
3. **Integration tests:** real server + real Postgres/Redis via Docker (Testcontainers), N headless WS clients.
4. **Chaos tests:** a script that runs M clients typing random edits for T minutes while randomly killing connections, restarting nodes and pausing Redis/Postgres; at the end, asserts convergence and zero lost acked updates. Seeded for reproducibility.
5. **Load tests (k6 or Artillery with a custom WS script):**
   - Scenario A: 1 doc × 500 editors, 2 ops/s each.
   - Scenario B: 2,000 docs × 5 editors.
   - Scenario C: reconnect storm (500 clients drop and reconnect at once).
   - Record p50/p95/p99 latency, CPU, memory, messages/s.
6. **E2E (Playwright):** two browsers editing, one goes offline, both converge.

---

## 11. Observability

**Metrics (Prometheus):** `ws_connections`, `active_rooms`, `updates_received_total`, `update_apply_seconds`, `broadcast_latency_seconds`, `persist_flush_seconds`, `persist_queue_depth`, `compaction_runs_total`, `slow_consumer_closes_total`, `redis_publish_errors_total`, `doc_memory_bytes`.

**Logs:** JSON with `docId`, `userId`, `connId`, `nodeId`, `requestId` (never log document content).

**Tracing (OpenTelemetry):** spans for handshake, doc load, persist flush.

**Dashboards:** Grafana board with connections, latency percentiles, queue depth, error rate.

---

## 12. Security

- Passwords hashed with argon2/bcrypt; JWT access tokens (15 min) + refresh tokens.
- Role checked on handshake and on every `UPDATE`; viewers' writes rejected and counted.
- Origin allowlist, max frame size 1 MB, per-connection rate limit (e.g. 100 msgs/s token bucket), per-user connection cap.
- Input validation on all REST payloads (zod).
- Malformed CRDT updates must not crash the process: wrap `applyUpdate` in try/catch, and fuzz test it.
- Secrets via env vars; no secrets in the repo.

---

## 13. Deployment and DevEx

- `docker-compose.yml`: 2 app nodes, nginx (WS-aware load balancer, no sticky sessions needed), Redis, Postgres, Prometheus, Grafana.
- CI (GitHub Actions): lint, typecheck, unit + property tests, integration tests, build image.
- Graceful shutdown: on SIGTERM, stop accepting connections, flush persist queue, close sockets with 4010.
- Live demo on a small VM or Fly.io/Railway; seed a public demo doc.
- Repo layout:

```
/apps/server      (api, ws gateway, doc manager)
/apps/web         (demo editor)
/packages/crdt    (interface, yjs adapter, custom crdt)
/packages/protocol(message encode/decode)
/tests/chaos /tests/load
/docs             (PRD, design doc, ADRs, benchmarks)
```

---

## 14. Milestones

| Week | Deliverable | Exit criteria |
|---|---|---|
| **1** | Single-node relay: WS server, Yjs doc rooms, CodeMirror demo, basic REST doc CRUD | Two browsers edit live and converge |
| **2** | Persistence (log + snapshot load), reconnect/backoff, presence, heartbeats, graceful shutdown | Kill server, restart, content intact; presence works |
| **3** | JWT auth + roles, multi-doc, compaction job, Redis pub/sub multi-node, anti-entropy | Two nodes serve the same doc; viewer can't write |
| **4** | Load + chaos tests, metrics/dashboards, deployment, README + architecture diagram, design doc | Success criteria table filled with real numbers |
| **5** | Custom RGA CRDT behind interface, property-based tests | 10k random runs converge |
| **6** | Tombstone GC, encoding optimization, benchmark vs Yjs, polish, demo video/GIF | Comparison report published |
| Stretch | Version history, comments, offline-first IndexedDB client, rich text | n/a |

---

## 15. Risks and mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| Custom CRDT subtle bugs | Divergence | Build property tests *before* the implementation; keep Yjs as the reference and fallback |
| Scope creep (rich text, comments) | Never finishes | Lock plain text for v1; stretch items only after the success criteria are met |
| Multi-node ordering/duplication | Inconsistency | Rely on CRDT idempotence plus seq-based anti-entropy instead of trusting pub/sub |
| Unbounded log/memory growth | Slow loads, OOM | Compaction thresholds, eviction, bounded queues |
| Load-testing WebSockets is fiddly | Weak numbers | Write a custom Node load client early (Week 2) and run it continuously |
| Time overrun | Incomplete | Weeks 1-4 deliver a complete project on their own; Weeks 5-6 are an upgrade |

---

## 16. Portfolio deliverables checklist

- [ ] Public repo with a clear README and architecture diagram
- [ ] Design doc (CRDT vs OT decision, sync protocol, compaction, multi-node consistency)
- [ ] ADRs for major decisions (3-6 short ones)
- [ ] Benchmarks table + graphs with methodology
- [ ] Chaos test report ("N runs, 0 divergences, 0 lost acked updates")
- [ ] Live demo link + a 60-90 s demo GIF/video (editing while a server is killed)
- [ ] CI badge, one-command local setup

---

## 17. Open questions

1. Document type: plain text only for v1, or a JSON/board-style doc (kanban/whiteboard) for more visual appeal?
2. Hosting budget for a live demo (free tier vs small VM)?
3. Should the custom CRDT target RGA (simpler) or YATA (matches Yjs behavior and is more impressive)?
4. Is TypeScript for everything acceptable, or do you want the hot path (e.g. the CRDT) experimented with in Rust/WASM as a stretch?
5. Timeline: is 4 weeks (Yjs-based) or 6 weeks (with custom CRDT) your real budget?