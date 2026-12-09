# Risk register

| Risk | Likelihood | Impact | Evidence | Mitigation |
|---|---|---|---|---|
| Combat is client-resolved; clients can alter their own damage/health | High | High | Hits are reports (`eventHandler.lua:365`); stats saved from client packets (l.648, l.972) | Server computes damage and overwrites health; test whether local changes persist; engine patch only as last resort |
| No verified hotkey-to-server path | Medium | Medium | No send calls in `isowind/mod` | Start with chat commands; investigate engine/mod input later |
| Engine edits change the multiplayer version hash | Certain if C++ touched | Medium | README version-hash note | Prefer server Lua; rebuild after any engine commit |
| Interaction with Isowind's MMO/party/kill-sharing scripts | Medium | Medium | `isowindMmo`, `isowindParty`, `eventHandler.lua:209` | Read them before writing RIFT rules; test in co-op mode first |
| Morrowind dependency | Certain | Medium | README | Assets out of scope; keep data out of repo |
| Disk space (about 28 GB free) | Medium | High | Measured | Free space before installing Visual Studio |
| Direct host needs port forwarding | High | Medium | README | LAN test first; relay later |
| Cannot test two clients on one PC | UNKNOWN | High | Not documented | Find a second machine or test option |
| Semi-manual workflow errors (missed output, typos) | Medium | Low | Process | Paste exact output; label unverified claims |
| Host/join never tested or recorded | UNKNOWN | High | Decision 8 | Re-run a recorded two-client test before relying on multiplayer results |
| Spike 1 did not test client-side tampering with own health | Medium | High | Spike 1 notes | Spike 2/3: check whether client packets overwrite server-set health |
| Actor/NPC simulation is client-authoritative (cell authority held by a player's client) | High | High | Log: `Authority of cell ... is now <player>`; `ObjectSpawn` from `CLIENT_GAMEPLAY` | Before designing minion waves, test server-only spawned actors and who runs their AI |
| Default respawn teleports player to a default cell | Certain | Low | Log after death at 22:51:25 | Own the respawn through the `OnPlayerDeath` validator |
| Kill and damage events (actor deaths, hits) are reported by the authority client | High | High | `OnActorDeath` / `OnObjectHit` entries from `Gusztávó (0)` in log | Treat gold/XP triggers as client-reported; validate plausibility server-side; consider forcing host as cell authority |
| Minion movement/combat is executed on a player's client | High | High | `SetAIForActor` comments and code | Test `/riftorder` before designing waves; use `SetCellAuthority` to pin authority |
| Cooldown timing with `os.time()` is only 1 s resolution | Certain | Low | 23:06:02/03 accepted | Use a finer clock if one is verified, or longer limits |
| Server-spawned creatures persist in cell data and return next session | Certain | Medium | `Rat 0-15` fighting again at 02:00:08 | v0.3 cleans minions at match end and adds `/riftclean`, `/riftdelete`; `logicHandler.DeleteObject` body not read, calls are pcall-wrapped |
| Two-player behavior untested (range check, friendly fire, kill credit from natural PvP) | High | High | Only pid 0 in all logs | Get a second client before building further |
