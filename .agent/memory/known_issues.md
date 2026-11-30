# SyncCanvas — Known Issues

Record only confirmed issues, TODOs, broken tests, or visible blockers.

- **Local JDK 22 vs CI JDK 21:** Local machine has JDK 22.0.2; `server/build.gradle.kts` sets `options.release.set(21)` so local builds enforce Java 21 API compatibility and emit Java 21 bytecode while CI runs Temurin 21.
- **Cross-region VM ↔ DB latency:** Azure VM is in `Central India` while Neon Postgres is in `Singapore (ap-southeast-1)`, adding ~260ms minimum per `SYNC_PUSH` transaction (documented in `loadtest/RESULTS.md`). Moving the VM to `Southeast Asia` eliminates the cross-region RTT.
