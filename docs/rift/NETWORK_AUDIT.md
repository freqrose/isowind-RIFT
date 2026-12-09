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

## Spike 1 addendum: second server session, 23:02-23:06 (VERIFIED from log)
- The server read fractional health `35.63353729248`. Damage the game itself dealt (a hostile creature) is simulated by the client and reported; the server did not compute it.
- Death fired once each time: 23:06:03 and 23:06:24 (`ID_PLAYER_DEATH`, one `OnPlayerDeath`).
- **Cooldown still not demonstrated.** Attacks one second apart (23:06:02/03 and 23:06:22/23) were both accepted: the check compares whole `os.time()` seconds (`1 < 1` is false). Changed to 2 s in the next version. A good test needs two commands within about a second.
- **Already-dead rejection still not exercised.**
- Player name lookup is exact: `Gusztávo` (no accent) -> `no such player online`.
- Typing commands in the server console sends them as chat ("said to everyone"), not as commands. Use game chat.
- Log wording bug fixed: rejections from `/riftspawn` were logged as "rejected attack".

## Spike 2 part 1: server-side spawn (VERIFIED from log)
- `/riftspawn rat` -> `spawned Rat as 0-15` (23:03:41); `/riftspawn` with no argument -> Rat `0-16`; `/riftspawn mudcrab` -> `0-17`; `zzz` -> rejected by the allowlist.
- The creature appeared and was hostile: within 3 s the client reported `ObjectHit ... for players: Gusztávó`. (The attacker is not printed in that line; timing suggests the new creature.) Imperial Guards then killed each spawn (`Imperial Guard 474381-0 has successfully hit Rat 0-15`).
- Deaths of server-spawned creatures are reported by the client: `OnActorDeath ... 0-15, deathReason: killed by actor Imperial Guard 474381-0`.
- A server-script spawn did not produce a client `OnObjectSpawn` event.
- Hit reports carry attacker refId and uniqueIndex but no damage amount.

## AI orders (VERIFIED from code; not yet run)
`logicHandler.SetAIForActor(cell, actorUniqueIndex, action, targetPid, targetUniqueIndex, posX, posY, posZ, distance, duration, shouldRepeat)`:
- saves non-ACTIVATE packages in `cell.data.objectData[id].ai` and `cell.data.packets.ai`, then `cell:QuicksaveToDrive()`;
- builds the packet for **`cell.authority`** and sends it to all cell visitors (`tes3mp.SendActorAI(true, false)`) so a new authority can resume it.
So orders are *executed by the authority player's client*. `logicHandler.SetCellAuthority(pid, cellDescription)` exists. Actions: `CANCEL ACTIVATE COMBAT ESCORT FOLLOW TRAVEL WANDER`.

## Match module v0.2, solo test (VERIFIED from server log, 9 Dec 01:59-02:08)
- **Cell size 8192 confirmed.** The `/riftstart` self-check passed twice: anchor positions computed to cells `-1, -7` and `0, -7`, matching the game's own cell names. Bases are placed 3000 units apart (blue `-2761,-56679`, red `239,-56679` in the first match).
- **Solo match flow works:** join, start (teleport to base), countdown, active, scoring. A second `/riftstart` after the first match ended was accepted (rematch).
- **Respawn at team base works.** After each death the game's own respawn moved the player to cell `0, -7` at death+5 s, and RIFT's teleport back to the blue base followed at death+7 s (`config.deathTime` appears to be 5).
- **Cooldown verified:** `/riftattack` one second after an accepted attack was rejected (02:04:57).
- **Win at 5 kills is consistent with the log:** after the fifth death there was no respawn teleport. The win message itself is not in the server log (broadcasts were not logged until v0.3); needs on-screen confirmation.
- **Minions:** with `/riftminions on`, two waves of six (blue and red) were spawned, the 12-minion cap held, and `TRAVEL` orders were sent to cell authority pid 0 without errors (`SetCellAuthority` ran at match start). Movement is not logged, so behavior is unobserved. No `OnObjectHit` or `OnActorDeath` appeared for the minions in two minutes.
- **Server-spawned creatures persist across sessions and come back:** `Rat 0-15` (spawned in the previous session) fought again at 02:00:08; `mudcrab 0-17` was activated at 02:05:46. Minions will persist too unless deleted.

### Still untested
Two players; range check; friendly-fire block; natural PvP kill credit; minion behavior and team targeting; `logicHandler.DeleteObject` on spawned actors (body not read).
