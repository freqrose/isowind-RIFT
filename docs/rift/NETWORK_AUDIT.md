# Network audit (README only; nothing tested yet)

## From upstream README (VERIFIED as documented, not tested)
- Host from the launcher: co-op (shared world) or MMO (per-player loot/quests, parties).
- Direct hosting: **UDP 25565** (or chosen port) forwarded on the router.
- Joining: type server address under Multiplayer, press Join.
- Match requirements: same Isowind release; Morrowind + Tribunal + Bloodmoon, no other mods.
- Version identity: a hash of `apps`, `components`, `files`, `extern`, `cmake`, `CMakeLists.txt` as committed, taken at each build. **Engine edits change the version hash**; mod and server script edits do not.

## Authority findings (VERIFIED from server scripts)
- Client-reported: hits (success/miss), player dynamic stats saved from client packets.
- Server-writable: health via `SetHealthCurrent` + `SendStatsDynamic`.
- Server can intercept: player death (validators), several object events, actor AI (validator registered).
- Client-to-server commands today: chat commands via `customCommandHooks`.

## UNKNOWN (needs the running build)
- LAN vs internet host/join behavior, host-exit and disconnect behavior, reconnection.
- Whether a client can locally lower its own health before the server overwrites it.
- Latency and packet behavior.
- Whether two game instances can run on one PC for testing.

## Gate 0 test log
| Date | Setup | Result |
|---|---|---|
| (not run) | | |
