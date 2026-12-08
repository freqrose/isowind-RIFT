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
