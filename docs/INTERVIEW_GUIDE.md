# SyncCanvas — System Design & Interview Master Guide

> [!TIP]
> **How to use this guide:** Read Section 1 for your 60-second pitch, study the 6 visual diagrams so you can whiteboard them from memory, and practice the **Top 12 Hard Interview Questions** in Section 9. Every claim here matches your live deployed codebase (`Bramhaaa/SyncCanvas`).

---

## 1. The 60-Second Interview Pitch

> _"I built **SyncCanvas**, an offline-first real-time collaborative whiteboard powered by a **custom field-level LWW-Map CRDT** and **Hybrid Logical Clocks** — no Yjs, no Automerge — with identical merge semantics proven across TypeScript and Java via 29 RFC 8785 JCS SHA-256 golden vectors._
>
> _Edits apply locally in 0 ms to IndexedDB with outbox coalescing (600 drag ops compress to 2 frames), sync over WebSockets to a horizontally scalable **Java 21 / Spring Boot 3.5** backend using **per-board `FOR UPDATE` gap-free sequencing** in PostgreSQL 16 and **Redis 7 Pub/Sub** fan-out, and recover from dropped messages or offline partitions via gap detection and snapshot merging._
>
> _I deployed the multi-node stack (`Caddy + 2× Spring Boot + Redis`) on Azure + Neon Postgres + Vercel, load-tested it with k6 at **5,191 WS msgs/s** across 200 concurrent VUs (~360 MiB RAM/node), and built a zero-login split-screen playground where you can kill the network and watch both replicas converge to the exact same SHA-256 state hash."_

### Core Architectural Principle

**The server is a durable sequencer and relay — NOT a conflict arbitrator.**
Conflict resolution happens identically on every client and server using deterministic CRDT math (`LwwMap.apply(op)`). The server's job is only to validate, assign a gap-free per-board `serverSeq`, persist to Postgres, and fan out via Redis.

### High-Level Architecture

```mermaid
flowchart LR
  subgraph Client["Browser (Next.js 15 + React 19)"]
    UI["SVG + HTML Canvas\n(useSyncExternalStore)"] --> SC["@synccanvas/sync-engine\nHlcClock · LwwMap · SyncClient"]
    SC <--> IDB["IndexedDB (Dexie)\nregisters + coalesced outbox"]
  end

  SC <-->|"WSS /ws/boards/{id}\nREST /api/v1/boards"| Caddy["Caddy 2\nAuto-HTTPS + Round-Robin LB"]

  subgraph AzureVM["Azure VM (Ubuntu 24.04 · Docker Compose)"]
    Caddy --> S1["Spring Boot Node 1\n(Java 21 Virtual Threads)"]
    Caddy --> S2["Spring Boot Node 2\n(Java 21 Virtual Threads)"]
    S1 <--> Redis["Redis 7 Pub/Sub\nboard:ops:{id}\nboard:presence:{id}"]
    S2 <--> Redis
  end

  S1 <--> PG["Neon PostgreSQL 16\nboards · crdt_operations · board_snapshots"]
  S2 <--> PG
```

---

## 2. CRDT Theory Made Simple

### Why CRDTs? (OT vs. CRDTs vs. Server Locks)

| Approach                                      | How It Works                                                                                  | Pros                                                                                            | Cons                                                                                         | Used By                                       |
| :-------------------------------------------- | :-------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------- | :-------------------------------------------- |
| **Central Server Lock**                       | Client sends edit, waits for server approval before updating UI                               | Simple                                                                                          | Feels laggy, unusable offline                                                                | Legacy enterprise apps                        |
| **OT (Operational Transformation)**           | Server transforms concurrent ops against each other (`T(opA, opB)`)                           | Compact history for rich text                                                                   | Central server bottleneck, notoriously bug-prone transformation matrix, poor offline support | Google Docs                                   |
| **CRDT (Conflict-free Replicated Data Type)** | Data structure whose merge function guarantees identical state regardless of op arrival order | **0 ms local UI**, true offline-first, no central conflict resolver, trivial multi-node scaling | Slightly larger metadata (HLC per register, tombstones)                                      | Figma (CRDT-inspired), Linear, **SyncCanvas** |

### The 3 Laws of Strong Eventual Consistency (SEC)

For any two replicas that have received the **same set of ops** (in **any order**, even with **duplicates**) to converge to the **exact same state**, `merge(state, op)` must satisfy:

1. **Commutative:** `apply(apply(S, A), B) == apply(apply(S, B), A)` _(order doesn't matter)_
2. **Associative:** `merge(merge(A, B), C) == merge(A, merge(B, C))` _(grouping doesn't matter)_
3. **Idempotent:** `apply(apply(S, A), A) == apply(S, A)` _(receiving the same op twice is a safe no-op — this is why origin-included broadcasts work!)_

### Why Field-Level LWW-Map (Not Object-Level LWW)?

If you store a whole rectangle as one JSON blob `{ x: 100, y: 50, fill: "blue" }` with a single timestamp:

- **User A (offline)** drags it to `x = 320`.
- **User B (online)** recolors it to `fill = "green"`.
- On reconnect, whoever had the later timestamp **wipes out the other user's edit**.

In **SyncCanvas**, every object is decomposed into **independent `(objectId, field)` LWW-Registers**:

```mermaid
flowchart TD
  Start["Initial Shape: obj_1\n(x=100, fill=#bfdbfe)"] --> A["User A (OFFLINE)\nWrites (obj_1, x) = 320 @ hlc_A"]
  Start --> B["User B (ONLINE)\nWrites (obj_1, fill) = #dcfce7 @ hlc_B"]
  A --> Merge["Deterministic LwwMap.apply()"]
  B --> Merge
  Merge --> Final["Converged Shape: obj_1\n(x=320 @ hlc_A, fill=#dcfce7 @ hlc_B)\nBOTH edits survive · Same SHA-256 hash"]
```

- **Same-field conflict** (both A and B drag `x` offline): `compareHlc(op.hlc, current.hlc) > 0` picks a single deterministic winner across all replicas.
- **Different-field concurrent edit** (`x` vs `fill`): completely disjoint registers → **both survive**.
- **Delete-wins tombstones:** Deleting sets `(obj_1, deleted) = true`. An object is visible iff it has a `type` register and `deleted !== true`. Why not physically delete the row? If an older delayed op for `(obj_1, x)` arrived after deletion, a physical delete would "resurrect" a zombie ghost object. Tombstones are bounded in v1 by the 500-object-per-board cap and 24-hour demo board TTL.

### Cross-Language Parity: RFC 8785 JCS + SHA-256

How do we **prove** TypeScript (`packages/sync-engine`) and Java (`server/.../crdt`) compute bit-for-bit identical state?

- Naive `JSON.stringify` fails across languages: JavaScript serializes `420.0` as `"420"`, Java Jackson serializes `Double(420.0)` as `"420.0"`, and map key ordering differs.
- **SyncCanvas solution:** Collect all `[objectId, field, value, hlc]` tuples (including tombstones), sort by `(objectId, field)`, canonicalize with **RFC 8785 JSON Canonicalization Scheme (JCS)** (`canonicalize` in TS, `java-json-canonicalization` in Java), and SHA-256 hash the UTF-8 bytes.
- **29 shared golden vectors** (`spec/vectors/hlc.json` + `spec/vectors/merge.json`) run in both Vitest and JUnit 5 in CI, plus **10,000-op property-based chaos tests** (`fast-check` in TS, `jqwik` in Java).

---

## 3. Hybrid Logical Clocks (HLC)

### Why Not Just Wall Clock (`Date.now()`) or Lamport Clocks?

- **Wall clock alone:** Two laptops can be seconds or minutes apart (NTP drift). If User B's clock is 10s behind User A's, User B's newer reply looks "older" and gets silently discarded.
- **Lamport clock alone (`c = max(c, remote) + 1`):** Captures causality, but has no tie to real wall time (can't enforce clock-skew bounds or reason about timestamps).
- **HLC (Kulkarni et al., 2014):** Combines physical time + a logical counter + a unique `nodeId` tie-breaker:

```text
{13-digit physicalTime ms}:{5-digit counter}:{nodeId}
Example: 1732579200000:00003:usr_a8k2p
```

Because `physicalTime` (13 digits) and `counter` (5 digits) are **fixed-width zero-padded decimals** and `nodeId` matches `^[a-z0-9_]{1,32}$` (no colons), **plain ASCII/UTF-16 string comparison IS a strict total order**! No parsing needed during `LwwMap.apply()`.

### HLC `tick()` & `receive(remote)` Logic

```mermaid
flowchart TD
  subgraph Tick["Local Write: clock.tick(now)"]
    T1["pt = max(now, last.pt)"] --> T2{"pt > last.pt?"}
    T2 -->|Yes| T3["counter = 0"]
    T2 -->|No| T4["counter = last.counter + 1\n(if > 99999: pt++, counter = 0)"]
    T3 --> T5["last = (pt, counter, nodeId)"]
    T4 --> T5
  end

  subgraph Recv["Remote Op: clock.receive(remote, now)"]
    R0{"On server AND\nremote.pt > now + 60s?"} -->|Yes| RSkew["Reject: CLOCK_SKEW"]
    R0 -->|No| R1["pt = max(now, last.pt, remote.pt)"]
    R1 --> R2{"Which equals pt?"}
    R2 -->|"pt == last.pt == remote.pt"| R3["c = max(last.c, remote.c) + 1"]
    R2 -->|"pt == last.pt only"| R4["c = last.c + 1"]
    R2 -->|"pt == remote.pt only"| R5["c = remote.c + 1"]
    R2 -->|"pt == now (strictly newer)"| R6["c = 0"]
  end
```

> [!IMPORTANT]
> **Subtle Edge Case — Server-Only Skew Enforcement:**
> The server rejects incoming `SYNC_PUSH` ops whose `physicalTime > now + 60_000ms` (prevents a malicious or misconfigured client from poisoning the board with year-2099 timestamps that can never be overwritten).
> **However, clients NEVER drop a `SYNC_BROADCAST` op** even if the client's own laptop clock is behind and `clock.receive()` throws `ClockSkewError` — the client catches the error, leaves its local clock unchanged, and **still applies the op to `LwwMap`** so replicas never diverge.

---

## 4. End-to-End Write Path & Gap-Free Sequencing

### Tracing One Edit Across Two Nodes

```mermaid
sequenceDiagram
  participant A as Browser A
  participant IDB as IndexedDB (A)
  participant S1 as Spring Boot Node 1
  participant PG as Neon PostgreSQL 16
  participant R as Redis 7 Pub/Sub
  participant S2 as Spring Boot Node 2
  participant B as Browser B

  A->>A: 1. clock.tick() → LwwMap.apply() (0ms UI!)
  A->>IDB: 2. Persist register + coalesce outbox (objectId|field)
  A->>S1: 3. Throttled (40ms) SYNC_PUSH { clientId, ops }
  S1->>S1: 4. OpValidator (whitelist, skew ≤ 60s, ≤ 500 objs, rate limit)
  S1->>PG: 5. TX: SELECT boards FOR UPDATE → dedup → next_seq += n → INSERT ops
  S1->>R: 6. PUBLISH board:ops:{id} (SYNC_BROADCAST seqStart..seqEnd)
  R-->>S1: 7a. Fan-out to Node 1
  R-->>S2: 7b. Fan-out to Node 2
  S1-->>A: 8a. SYNC_BROADCAST (origin included → A acks outbox by HLC nodeId)
  S2-->>B: 8b. SYNC_BROADCAST → B merges via LwwMap.apply() → UI updates
```

### Why Origin-Included Broadcast as Ack?

Instead of building two separate protocols (`SYNC_ACK` for sender + `SYNC_BROADCAST` for peers):

- Every node pushes `SYNC_BROADCAST` to **all** subscribed clients on that board, **including the sender**.
- Because `LwwMap.apply()` is **idempotent**, re-applying your own op is a no-op.
- The sender clears any outbox op whose HLC `nodeId` matches its own and `hlc <= broadcastOp.hlc`, and advances `lastSyncedSeq` in one unified path!

### Deep Dive: Why Per-Board `FOR UPDATE` Instead of `BIGSERIAL`?

This is a classic senior backend interview question. Global `BIGSERIAL` breaks sync in two ways:

1. **Commit-Order Skew (Silent Data Loss):**
   - Tx A grabs `seq = 10`, takes 20ms.
   - Tx B grabs `seq = 11`, commits in 2ms.
   - Client polls `sinceSeq = 9`, sees `seq = 11`, advances `lastSyncedSeq = 11`.
   - Tx A commits `seq = 10` — the client **permanently misses op 10**!
2. **Cross-Board Contention:** Every board fights over one global sequence.

**SyncCanvas's Solution (`JdbcOpLogRepository`):**
Inside one database transaction:

1. `SELECT next_seq FROM boards WHERE id = :boardId FOR UPDATE` (locks **only** that board's row — other boards run 100% in parallel).
2. Deduplicate intra-batch and already-persisted `(object_id, field_name, hlc)` ops.
3. `UPDATE boards SET next_seq = next_seq + :n RETURNING next_seq` (reserves `n` contiguous sequence numbers).
4. Batch `INSERT` into `crdt_operations` and commit.

**Guarantee:** Sequence order **strictly equals** commit order with **zero gaps** per board!

### PostgreSQL Schema (`V1__init.sql`)

```mermaid
erDiagram
  BOARDS ||--o{ CRDT_OPERATIONS : "has gap-free ops"
  BOARDS ||--o| BOARD_SNAPSHOTS : "compacts into"

  BOARDS {
    varchar id PK "brd_xxxxxxxx"
    varchar title
    bigint next_seq "gap-free counter (FOR UPDATE)"
    boolean is_demo "24h TTL cleanup"
    timestamptz created_at
    timestamptz last_active_at
  }

  CRDT_OPERATIONS {
    varchar board_id PK
    bigint server_seq PK "1, 2, 3... gap-free"
    varchar object_id
    varchar field_name
    jsonb value
    varchar hlc "000...000:00000:nodeId"
    varchar client_id
    timestamptz created_at
  }

  BOARD_SNAPSHOTS {
    varchar board_id PK
    bigint snapshot_seq "highest compacted seq"
    jsonb state "materialized LwwMap"
    timestamptz updated_at
  }
```

---

## 5. Failure Modes, Multi-Node Sync & Recovery

### Client Sync & Recovery State Machine

```mermaid
stateDiagram-v2
  [*] --> Connecting: start() + load IndexedDB
  Connecting --> Live: WS open + SYNC_PULL(lastSyncedSeq)
  Live --> Offline: Network lost / Kill Network
  Offline --> Offline: Local writes -> 0ms UI + Coalesced Outbox
  Offline --> Connecting: Reconnect (exp backoff)

  Live --> GapBuffering: Broadcast seqStart > lastSyncedSeq + 1
  GapBuffering --> Live: SYNC_PULL fills gap + drains buffer

  Live --> SnapshotMerge: Server sends SNAPSHOT_REQUIRED (ops pruned)
  SnapshotMerge --> Live: GET /snapshot -> LwwMap.apply() MERGE -> flush outbox
```

### Key Distributed-Systems Edge Cases Handled

1. **Redis Pub/Sub is Best-Effort (At-Most-Once):**
   - If Redis restarts or drops a message, the next broadcast has `serverSeqStart > lastSyncedSeq + 1`.
   - `SyncClient` buffers the future frame, immediately sends `SYNC_PULL { lastSyncedSeq }`, receives the missing ops from Postgres, and drains the buffer in order.
2. **Compaction & Snapshot Recovery (`SNAPSHOT_REQUIRED`):**
   - `CompactionJob` materializes `board_snapshots` every 500 ops / periodically and prunes ops older than 24h.
   - A client returning after 3 days sends `SYNC_PULL { lastSyncedSeq: 12 }` where `oldestAvailableSeq = 800`.
   - Server responds `SNAPSHOT_REQUIRED`. Client fetches `GET /api/v1/boards/{id}/snapshot` and **MERGES** every register through `LwwMap.apply()` — **never replaces** local state — so any offline edits made during those 3 days survive and flush right after!
3. **Multi-Node In-Memory Cache Consistency (`BoardStateService`):**
   - Each Spring Boot node keeps a bounded LRU cache (`MAX_CACHED_BOARDS = 256`) of `LwwMap` for fast validation and snapshots.
   - When `server1` persists ops and publishes to Redis, `server2`'s `SessionRegistry.onOps` feeds those broadcasts into `BoardStateService.applyRemoteBroadcast` (and falls back to Postgres `readSince` if a gap is detected), keeping both nodes warm and consistent.
4. **Presence Echo Prevention:**
   - Ephemeral cursors (`PRESENCE`) never hit Postgres. `RedisBoardBus` tags each envelope with `nodeInstanceId`, delivers locally immediately, and ignores its own `nodeInstanceId` when Redis echoes it back.
5. **Ownership-Checked CRDT Undo/Redo (`createUndoManager`):**
   - Naive `Ctrl+Z` in collaborative apps accidentally overwrites a teammate's newer edit.
   - SyncCanvas records the exact `writtenHlc` for every local mutation; on Undo, it checks `map.get(objectId, field)?.hlc === writtenHlc` and only reverts fields that haven't been overwritten by a peer!

---

## 6. Frontend Systems Engineering (60 FPS Canvas & Offline Engine)

1. **Coalesced Offline Outbox (`packages/sync-engine/src/storage/indexeddb.ts`):**
   - IndexedDB stores `outbox` keyed by `objectId|field`, keeping only the highest HLC.
   - Dragging a shape for 5 seconds at 60 FPS generates **600 local mutations** (`300 × x`, `300 × y`), which coalesce into **just 2 ops** in IndexedDB while offline (or 1 frame every 40ms while online).
2. **Per-Object React 19 Render Isolation (`apps/web/src/sync/sync-store.ts`):**
   - Storing all shapes in a single React `useState` causes all 1,000 shapes to re-render on every mousemove.
   - `SyncStore` caches referentially stable snapshots per `objectId` and exposes `useObject(id)` backed by `useSyncExternalStore`. Dragging 1 shape re-renders **only** that single `<ShapeNode />` — proven at **16.8 ms p95** across 1,000 objects in `/bench`.
3. **Fractional Indexing (`zIndex`):**
   - Reordering layers with integers (`1, 2, 3...`) requires updating O(N) objects and causes collisions offline.
   - Fractional strings (e.g., `"a0"`, `"a0V"`, `"a1"`) let any replica insert between any two layers in **O(1)** with a single register write, sorted deterministically by `(zIndex, objectId)`.
4. **Ramer-Douglas-Peucker (RDP) Freehand Simplification:**
   - Raw pointer streams generate hundreds of collinear points per stroke. RDP simplifies paths client-side before writing the `points` register, shrinking payload size by ~70–85% with imperceptible visual difference.

---

## 7. Stack Choices & "Why X Over Y?" Cheat Sheet

| Component              | Chosen                                      | Alternative Considered   | Why Chosen (Interview Answer)                                                                                                                                                                                                   |
| :--------------------- | :------------------------------------------ | :----------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **CRDT**               | Custom Field-Level LWW-Map + HLC            | Yjs / Automerge          | Canvas objects are structured key-value maps (not character-level prose); custom CRDT gives full control, identical TS+Java implementation, zero black-box magic, and trivial debuggability via the Inspector.                  |
| **Backend Runtime**    | Java 21 + Spring Boot 3.5 (Virtual Threads) | Node.js / Go             | Virtual Threads (`spring.threads.virtual.enabled=true`) handle thousands of blocking JDBC + WebSocket I/O tasks cleanly with low memory (~360 MiB/node under 200 VUs) and strong type safety.                                   |
| **WebSockets**         | Raw `TextWebSocketHandler`                  | STOMP / Socket.IO        | Minimal wire overhead, full control over custom JSON protocol frames (`SYNC_PUSH`, `SYNC_BROADCAST`, `SYNC_PULL`, `PRESENCE`), zero extra client SDK bloat.                                                                     |
| **Multi-Node Fan-Out** | Redis 7 Pub/Sub                             | Apache Kafka / NATS      | Lightweight (~3.7 MiB RAM on a single VM!), sub-ms fan-out, and Postgres is already the durable op log — we don't need Kafka's durable log duplication because gap detection + `SYNC_PULL` recovers any missed Pub/Sub message. |
| **Database**           | PostgreSQL 16 (Neon)                        | MongoDB / DynamoDB       | Strict ACID transactions + `SELECT ... FOR UPDATE` row locking are essential for gap-free per-board sequencing (`next_seq += n`) and atomic deduplication.                                                                      |
| **Reverse Proxy**      | Caddy 2                                     | Nginx + Certbot          | Automatic Let's Encrypt HTTPS + zero-config WebSocket proxying + round-robin load balancing in 15 lines (`Caddyfile.prod`).                                                                                                     |
| **Canvas Rendering**   | Hybrid SVG + HTML overlay                   | HTML5 `<canvas>` / WebGL | Crisp vector scaling at any zoom, native DOM hit-testing, easy accessibility/text editing overlays, and fast enough for 1,000 objects at 60 FPS with per-object `useSyncExternalStore`.                                         |

---

## 8. Live Benchmarks & The Little's Law Story _(Your Secret Weapon)_

> [!IMPORTANT]
> Interviewers **love** when you can diagnose a real production bottleneck with first-principles math instead of reciting idealized numbers.

### Real Measured Numbers (Live Azure + Neon + Vercel, 2026-12-01)

- **Throughput (200 VUs, 10 boards × 20 users):** **5,191 WS msgs/s** fan-out, **764.7 CRDT ops/s** delivered, `0%` HTTP errors, `99.9994%` clean WebSocket delivery (3 errors across 533,496 frames).
- **Multi-Node Balance (`docker stats` mid-load):**
  - `server1`: **53.2% CPU**, **362.9 MiB RAM (9.4%)**
  - `server2`: **52.7% CPU**, **360.6 MiB RAM (9.4%)**
  - `redis`: **6.0% CPU**, **3.7 MiB RAM (0.1%)**
  - `caddy`: **33.9% CPU**, **52.7 MiB RAM (1.4%)**
- **Frontend Performance (`/bench`, headless Chrome 1440×900):**
  - **500-op in-process CRDT sync:** `p50 0.0 ms`, `p95 0.1 ms`, `p99 0.1 ms`
  - **1,000-object drag (60 frames):** `p50 16.7 ms`, `p95 16.8 ms` (~59.5 FPS)

### The Cross-Region Bottleneck & Little's Law Analysis

When we ran k6 against our live deployment:

- At **50 VUs (5 boards × 10 users)**, `broadcast_latency_ms` had a floor of **261 ms** (`p50 536 ms`).
- At **200 VUs (10 boards × 20 users)**, latency queued up to **6.9 s median** even though both Java nodes were only at **53% CPU and 9.4% RAM**!

**Why?**

1. The Azure VM was in **Central India**, while Neon Postgres was in **Singapore (`ap-southeast-1`)**. Each `SYNC_PUSH` transaction makes 3–4 SQL round-trips (~75 ms each) → **~260 ms minimum** holding the board's `FOR UPDATE` row lock.
2. By **Little's Law**, a 260 ms lock hold time caps a single board at `1000 / 260 ≈ 3.8 txns/s`. With 20 writers pushing every 2s (`10 txns/s > 3.8 txns/s`), arrival rate exceeded service rate (`λ > μ`), creating a pure DB lock queue.
3. **The Fix:** Colocating VM + DB in the same region (**Azure Southeast Asia / Singapore**) drops TX time from ~260 ms to ~3–5 ms, raising the single-board ceiling from `3.8 txns/s` to **> 200 txns/s** without changing a line of code! (And at mega-scale, you can add a server-side micro-batcher / group-commit buffer that coalesces multiple clients' `SYNC_PUSH` frames into one DB transaction every 10–20ms.)

---

## 9. Top 12 Hard Interview Questions & Winning Answers

1. **Q: What if two users edit the exact same field at the exact same millisecond?**
   - **A:** HLC format is `{ms}:{counter}:{nodeId}`. If both `ms` and `counter` tie, the globally unique `nodeId` breaks the tie lexicographically. Every replica picks the exact same winner with zero coordination.

2. **Q: What if a user's laptop clock is set 1 year in the future?**
   - **A:** `OpValidator` on the server enforces `MAX_DRIFT_MS = 60_000ms` on `SYNC_PUSH` and rejects the frame atomically with `ERROR { code: CLOCK_SKEW, rejectedHlcs }`, so a broken clock can never poison the board with unbeatable timestamps.

3. **Q: Why don't clients also drop ops that fail the 60s skew check?**
   - **A:** Because if the server already accepted and sequenced an op, dropping it on a client whose own local clock is 2 minutes slow would cause permanent divergence. Clients catch `ClockSkewError`, leave their local HLC untouched, and still apply the op to `LwwMap`.

4. **Q: What happens if Redis crashes or restarts right in the middle of an active board?**
   - **A:** Ops are persisted to Postgres _before_ publishing to Redis. Clients that miss a broadcast detect `serverSeqStart > lastSyncedSeq + 1` on the next message (or on reconnect), buffer the out-of-order frame, and send `SYNC_PULL { lastSyncedSeq }` to pull the exact missing range from Postgres. We literally test this in `e2e/multinode/chaos.mjs` with a live `docker compose restart redis`!

5. **Q: Why didn't you use Kafka instead of Redis Pub/Sub?**
   - **A:** Postgres is already our durable, strictly ordered op log per board. Redis Pub/Sub is just a low-latency (<1ms, 3.7 MiB RAM) fan-out bus; any dropped Pub/Sub message is self-healed by gap detection + `SYNC_PULL`. Adding Kafka would duplicate durability and blow up VM memory for zero correctness gain at this scale.

6. **Q: Why `SELECT ... FOR UPDATE` on `boards` instead of a Postgres `BIGSERIAL` column?**
   - **A:** `BIGSERIAL` causes **commit-order skew** (tx 11 commits before tx 10; a polling client advances to 11 and permanently misses 10) and global contention across unrelated boards. Locking the single `boards` row guarantees gap-free, commit-ordered per-board sequences while different boards run in parallel.

7. **Q: What happens if a user goes offline for a week, makes edits, and the server has compacted/pruned the op log?**
   - **A:** When they reconnect and send `SYNC_PULL { lastSyncedSeq }`, the server sees `lastSyncedSeq < oldestAvailableSeq - 1` and replies `SNAPSHOT_REQUIRED`. The client fetches `GET /api/v1/boards/{id}/snapshot` and **merges** every register via `LwwMap.apply()` (never overwrites!), advances `lastSyncedSeq = snapshotSeq`, pulls any tail ops, and flushes its offline outbox. Zero offline work is lost.

8. **Q: How does Undo (`Ctrl+Z`) work in a multiplayer CRDT without overwriting a teammate's edits?**
   - **A:** Our `UndoManager` records the exact `writtenHlc` for each local edit. Before reverting `(objectId, field)`, it checks if `map.get(objectId, field)?.hlc === writtenHlc`. If a peer edited that field since, Undo skips that field instead of clobbering the peer's newer work.

9. **Q: How do you prove your TypeScript client and Java server have identical CRDT semantics?**
   - **A:** We define 29 language-neutral golden test vectors (`spec/vectors/hlc.json` and `merge.json`) with expected **RFC 8785 JCS SHA-256** state hashes that run in both Vitest and JUnit 5 in CI, backed by 10,000-op property-based chaos simulations (`fast-check` + `jqwik`).

10. **Q: Why does SyncCanvas use an IndexedDB outbox instead of just retrying in memory?**
    - **A:** If the user edits offline and closes or refreshes the browser tab, in-memory queues are lost. Persisting both registers and the coalesced outbox (`objectId|field`) in IndexedDB means the board reloads instantly offline and syncs automatically whenever connectivity returns.

11. **Q: How would you scale SyncCanvas from 1,000 users to 100,000 users on a single mega-board?**
    - **A:** Three steps: (1) **Server-side micro-batching / group commit** — coalesce incoming `SYNC_PUSH` frames for the same board over a 15–25ms window into a single Postgres transaction (eliminates `FOR UPDATE` contention); (2) **Shard boards by consistent hashing** across stateful WebSocket nodes so Redis only relays when a board spans nodes; (3) **Presence sampling / viewport culling** so a user only receives cursors inside their visible viewport.

12. **Q: What's the biggest limitation of v1, and how would you evolve it?**
    - **A:** Text boxes use whole-string LWW registers (concurrent typing inside the same text box picks one winner rather than merging characters). To support Google-Docs-style co-typing inside a single sticky note, I'd swap the `text` register value for a sequence CRDT like **Fugue** or **RGA** while keeping the outer field-level LWW-Map intact for geometry and styling.
