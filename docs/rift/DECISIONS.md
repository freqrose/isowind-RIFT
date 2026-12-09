# Decisions

| # | Date | Decision | Status | Reason |
|---|---|---|---|---|
| 1 | 2026-12-08 | Fork is `freqrose/isowind-RIFT`; upstream remote kept as `upstream` | Confirmed | Bible Phase 0 |
| 2 | 2026-12-08 | Repo lives at `C:\dev\rift-root\rift` | Confirmed | Build script writes `crabnet`, `dist`, `backups` beside the repo |
| 3 | 2026-12-08 | RIFT audit docs go in `docs/rift/` | Confirmed | Upstream already uses `docs/` |
| 4 | 2026-12-08 | AI workflow is semi-manual (no Claude Code subscription): human runs commands and pastes output into chat | Confirmed | Cost |
| 5 | 2026-12-08 | RIFT server logic goes in a new `isowind/server/CoreScripts/scripts/custom/riftMatch.lua`, loaded from `customScripts.lua` | PROPOSED | Matches how the seven Isowind modules load; no engine change |
| 6 | 2026-12-08 | First input path is a chat command registered with `customCommandHooks`; hotkeys later | PROPOSED | Only verified client-to-server path |
| 7 | 2026-12-08 | Use `-NoLto` for development builds | PROPOSED | Link time 10-20 min vs 1-2 min |
| 8 | 2026-12-08 | Gate 0 host/join treated as working by user decision; no recorded test | Confirmed (risk accepted) | User instruction; revisit if any bug looks like a connection problem |
| 9 | 2026-12-08 | Server-owned damage path = `target:SetHealthCurrent` + `tes3mp.SendStatsDynamic`, damage value fixed server-side | Confirmed by spike 1 (user-reported) | Single-player test passed; two-player consistency still to test |
| 10 | 2026-12-08 | Commands take intent only (target); never a client-supplied amount | Confirmed | CLAUDE.md authority rule |
| 11 | 2026-12-09 | Match anchors at the host's position on open exterior ground and uses existing Morrowind terrain (no custom map yet) | Confirmed (works in solo test) | Fastest path to a testable loop; designed map is a later content task |
| 12 | 2026-12-09 | `CELL_SIZE = 8192` | Confirmed by in-game self-check | Computed cells matched the game's cell names twice |
