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

## Spike 1: server-owned damage (8 Dec 2026)
Branch `feature/server-damage-spike`. Module `isowind/server/CoreScripts/scripts/custom/riftMatch.lua`, loaded from `customScripts.lua`.
Command `/riftattack <player name>`: damage fixed on the server (20), client sends only the target, 1 s cooldown, dead targets rejected.
Evidence: server console log pasted by the user. One player (pid 0), host and client on the same PC (127.0.0.1).

### Results from the log (VERIFIED)
| Case | Log evidence | Result |
|---|---|---|
| No argument | 22:49:49, 22:51:10 `rejected ... usage` | Rejected |
| Valid hit with forged extra argument `9999` | 22:49:59 `40 -> 20` | Server applied its own 20; extra argument ignored |
| Unknown player | 22:50:20, 22:50:59, 22:51:06 `no such player online: nobody` | Rejected |
| Hit to zero | 22:51:25 `20 -> 0`, then `Received ID_PLAYER_DEATH`, one `Called "OnPlayerDeath"` | Death fired once |

**Not exercised in this log:** cooldown rejection, attack on an already-dead target, two-player test (only pid 0 appears), range/team checks. An earlier version of this doc wrongly listed cooldown and already-dead as covered; corrected.

### Proven
Server Lua decides the damage amount, lowers health once, and pushes it to the client (`target:SetHealthCurrent` + `tes3mp.SendStatsDynamic`). The client dies at 0 and reports `ID_PLAYER_DEATH`; the server's `OnPlayerDeath` runs once.

### Other findings from the same log (VERIFIED)
- **Cell authority is held by a player's client:** `Authority of cell ... is now Gusztávó (0)`. That client sends `ID_ACTOR_LIST`, containers and actor equipment for the cell.
- **Creature spawns are client-reported:** `ObjectSpawn ... packetOrigin was CLIENT_GAMEPLAY` (rats, mudcrabs accepted).
- A "server-only object" concept exists (`ActorCellChange`: "As a server-only object, it was moved entirely").
- **Default respawn:** after death the player was moved to exterior cell `0, -7` (Ascadian Isles region). Why is not verified; RIFT will need its own respawn logic (`OnPlayerDeath` validator exists).
- **The server log is the console window.** Chat commands are logged as `Name (pid): /command`.
- Server config line: `Isowind MMO, PvP on, difficulty 0, respawns x1, time x1, single-player characters not allowed`.
- `[ERR] Could not find Lua CJSON`: falls back to dkjson (slower). Harmless so far.

### Still UNKNOWN
- Whether a client can undo or ignore the server's health change locally.
- Range, team and visibility validation (no position/team API read yet).
- Two-player consistency; cooldown and already-dead behavior.
