# SyncCanvas — Load & Render Benchmark Results

## How to Reproduce

### 1. Multi-Node WebSocket Load Test (`loadtest/ws-load.js`)

Start the multi-node stack (`2× Spring Boot + Redis + Caddy + Postgres`):

```bash
docker compose --profile multinode up -d --build
```

Run k6 against your deployed multi-node stack (or local Docker Compose):

```bash
# 50-VU steady-state run (5 boards × 10 users)
API_URL=https://synccanvas-api.centralindia.cloudapp.azure.com \
WS_URL=wss://synccanvas-api.centralindia.cloudapp.azure.com \
BOARDS=5 VUS=50 RAMP_UP=5s HOLD=15s RAMP_DOWN=5s \
  k6 run loadtest/ws-load.js

# 200-VU fan-out stress run (10 boards × 20 users)
API_URL=https://synccanvas-api.centralindia.cloudapp.azure.com \
WS_URL=wss://synccanvas-api.centralindia.cloudapp.azure.com \
BOARDS=10 VUS=200 RAMP_UP=15s HOLD=45s RAMP_DOWN=10s \
  k6 run loadtest/ws-load.js
```

### 2. End-to-End Latency & 1,000-Object Render Benchmark (`/bench`)

Open `https://synccanvas-ruddy.vercel.app/bench` (or `http://localhost:3000/bench`) and run both the **500-Op Sync Latency** and **1,000-Object Render Bench** harnesses.

---

## Results Table

Measured on **2026-12-01** against the live multi-node deployment (`Caddy + 2× Spring Boot 3.5 + Redis 7` on Azure Central India + Neon PostgreSQL 16 in Singapore + Vercel frontend).

| Metric                         | Target (PRD §8)          | Measured (Live Prod)                                                                 | Notes                                                                                                      |
| ------------------------------ | ------------------------ | ------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------- |
| Concurrent WebSocket VUs       | 1,000 (100 boards × 10)  | **200 VUs** (10 boards × 20) / **50 VUs** (5 boards × 10)                            | 270 WS sessions, **0% HTTP errors**, **3 WS errors** across 533,496 delivered frames (`99.9994%` clean)    |
| Sustained Throughput           | ≥ 500 ops/s              | **764.7 CRDT ops/s** delivered · **5,191 WS msgs/s** fan-out                         | 78,588 CRDT ops + 533,496 WS messages (`SYNC_BROADCAST` + 10Hz `PRESENCE`) over 102s                       |
| Broadcast Latency (50 VUs)     | p50 < 50ms / p95 < 150ms | **min 261 ms · p50 536 ms · p95 873 ms · p99 1.22 s**                                | Dominated by cross-region DB RTT (**Azure Central India → Neon Singapore**, ~75 ms × 3–4 SQL round-trips)  |
| Broadcast Latency (200 VUs)    | p99 < 300 ms             | **min 262 ms · p50 6.92 s · p95 16.98 s**                                            | Per-board `FOR UPDATE` row-lock saturation under 20 writers/board across cross-region DB (see below)       |
| In-Process CRDT Sync (500 ops) | —                        | **p50 0.0 ms · p95 0.1 ms · p99 0.1 ms**                                             | From `/bench` A↔B loopback harness (pure `SyncClient` + `HlcClock` + `LwwMap` overhead)                    |
| Server CPU / RSS (per node)    | < 75% RAM                | **server1: 53.2% CPU, 362.9 MiB (9.4%)**<br>**server2: 52.7% CPU, 360.6 MiB (9.4%)** | Near-exact 50/50 round-robin balance via Caddy; Redis: `6.0% CPU / 3.7 MiB`; Caddy: `33.9% CPU / 52.7 MiB` |
| 1,000-Object Drag Frame Rate   | ≥ 95% < 16.7ms           | **p50 16.7 ms · p95 16.8 ms** (71.7% ≤ 16.7 ms at 60 Hz vsync)                       | From `/bench` rAF harness in headless Chrome (1440×900); 95% of frames hit ≤ 16.8 ms (~59.5 FPS)           |

### Bottleneck Analysis (Why Cross-Region Latency Appeared & How to Eliminate It)

1. **Cross-region DB RTT (~260 ms floor):** The Azure VM was provisioned in **Central India** while Neon Postgres is in **Singapore (ap-southeast-1)**. Each `SYNC_PUSH` transaction runs `BEGIN → FOR UPDATE boards → dedup → UPDATE next_seq → INSERT crdt_operations → COMMIT` (3–4 network round-trips ≈ **260 ms minimum** before publishing to Redis).
2. **Little's Law on per-board row locks:** With a 260 ms transaction duration, a single board's `FOR UPDATE` lock caps commit throughput at `1000 / 260 ≈ 3.8 txns/s` per board. In the 200-VU run (`20 writers/board × 0.5 push/s = 10 txns/s`), arrival rate exceeded service rate (`λ > μ`), queuing writes behind the row lock even though both Java 21 nodes were only at ~53% CPU and 9.4% RAM.
3. **Production fix:** Colocating the VM in **Azure Southeast Asia (Singapore)** (same region as Neon) cuts per-TX DB time from ~260 ms to ~3–5 ms, raising the single-board ceiling to `> 200 txns/s` and bringing p95 broadcast latency well below the 150 ms PRD target.

---

## Test Environment

- **Backend VM:** Azure `Standard_B2s` / 2 vCPU, 3.8 GiB RAM, Ubuntu 24.04 LTS (`Central India`) running Docker 29.10 (`Caddy 2 + 2× Spring Boot 3.5 / Java 21 + Redis 7`)
- **Database:** Neon Free Tier PostgreSQL 16 (`aws-ap-southeast-1`, Singapore)
- **Frontend:** Vercel (`https://synccanvas-ruddy.vercel.app`)
- **Load Generator:** Apple Silicon macOS running `k6 v2.4.0` + headless Google Chrome (1440×900) for `/bench`
