# Current Working State

## Current Feature
- **Deployed to Production & Benchmarked.** SyncCanvas is live across the full multi-node stack (`Caddy + 2× Spring Boot 3.5 + Redis 7` on Azure Central India + Neon PostgreSQL 16 in Singapore + Vercel frontend) with real k6 + `/bench` metrics populated in `loadtest/RESULTS.md`, `README.md`, and `docs/demo-script.md`.

## Live URLs
- **Frontend (Vercel):** `https://synccanvas-ruddy.vercel.app` (account `altbramhabajannavar-6022`)
- **Backend API/WSS (Azure VM):** `https://synccanvas-api.centralindia.cloudapp.azure.com` (SSH key at `~/.ssh/synccanvas-vm_key.pem`)
- **Database:** Neon PostgreSQL 16 (`ap-southeast-1`, Singapore)

## Verification
- **Live E2E:** `GET /actuator/health` → `{"status":"UP"}`, `POST /api/v1/boards` → `201`, `WSS /ws/boards/{id}` → `WS OPEN OK`, Vercel `/` & `/bench` → `HTTP/2 200`.
- **Live Benchmarks (`loadtest/RESULTS.md`):** 200 VUs / 5,191 WS msgs/s fan-out / 764.7 CRDT ops/s / ~360 MiB RAM (9.4%) per Java node; `/bench` 1,000-object drag p50 16.7ms / p95 16.8ms, 500-op in-process CRDT sync p99 0.1ms.
- **Test Suites:** 105/105 TS tests + Next.js production build + full Java/Gradle + Docker Testcontainers ITs.

## Next Task
- **SyncCanvas portfolio gate is complete!** Optional polish: rotate Neon DB password (and update `/opt/synccanvas/.env` on the VM), record 90s demo video (`docs/demo-script.md`), or begin Project #3.

## Blockers
- None.

## Branch
- `main` (synced with `origin/main`, tagged `v1.0.0`).
