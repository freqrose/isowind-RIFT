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
