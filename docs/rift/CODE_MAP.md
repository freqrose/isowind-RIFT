# Code map (from upstream README and user-run searches, 8 Dec 2026)

## Layout (VERIFIED)
| Area | Path |
|---|---|
| Engine | `apps/`, `components/`, `files/shaders/` |
| Multiplayer server (TES3MP port) | `apps/openmw-mp` |
| Server Lua CoreScripts | `isowind/server/CoreScripts` (68 files) |
| Client mod (OpenMW Lua) | `isowind/mod`: `isowind.omwscripts`, `scripts/`, `shaders/`, `l10n/` |
| Profiles | `isowind/profiles/pixelart`, `normal` |
| Launcher | `Isowind.exe` / `isowind.sh`; Windows sources in `isowind/windows` |
| Windows build | `isowind/windows/build.ps1`, `make_package.ps1` |

## Server script entry points (VERIFIED)
- `scripts/serverCore.lua`: global callbacks `OnPlayerDeath` (l.396), `OnObjectHit` (l.559) forward to `eventHandler`.
- `scripts/eventHandler.lua`:
  - `OnPlayerDeath` (l.998): runs validators, then `Players[pid]:ProcessDeath()` only if `validDefaultHandler`, then handlers.
  - `OnObjectHit` handler (l.365): **logs** hits (`object.hit.success`, `hittingPid`, `refId`); no damage applied or vetoed there.
  - Player dynamic stats saved from client packets: `SaveStatsDynamic(packetReader.GetPlayerPacketTables(pid, "PlayerStatsDynamic"))` (l.648, l.972).
- `scripts/commandHandler.lua` l.767-768: `tes3mp.SetHealthCurrent(pid, 0)` then `tes3mp.SendStatsDynamic(pid)` (server can write and push health).
- `scripts/player/base.lua`: `BasePlayer:SetHealthCurrent` / `SetHealthBase` wrappers (l.484-496).
- `scripts/customCommandHooks.lua`: `registerCommand(cmd, callback)` with `callback(pid, cmd)`, rank/name gating; driven by an `OnPlayerSendMessage` validator (l.97).

## Custom module loading (VERIFIED)
`scripts/customScripts.lua` requires: `custom/isowindHost`, `isowindFollowers`, `isowindMmo`, `isowindParty`, `isowindLocks`, `isowindAdmin`, `isowindPortable`.
Hooks seen in those modules: `OnServerInit`, `OnServerPostInit`, `OnActorDeath` (isowindHost.lua:88, isowindMmo.lua:1349), `OnActorAI` validator, `OnClientScriptLocal` validator, `OnObjectSpawn`, `OnCellLoad`, `OnPlayerAuthentified`, `OnPlayerDisconnect`.
Commands registered: `companions`, `dismiss`, `follow` (isowindFollowers), `party`, `p` (isowindParty).

## Client mod (VERIFIED by search)
No server-send calls found in `isowind/mod` Lua. Multiplayer mentions are settings and display (healthbars, party rings, arrows in `topdown.lua`).

## UNKNOWN
- Engine C++ that applies client-side damage; whether the server can block it.
- How kills/damage are reported in `OnActorDeath`.
- Whether `isowind.omwscripts` registers any input-to-server path.
- Where minion-like actors could be spawned and controlled from server Lua (hooks exist; APIs not read).
