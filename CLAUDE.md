# RIFT: instructions for Claude Code

RIFT is a Morrowind-inspired isometric MOBA built on the ISOWIND fork of OpenMW 0.51 (TES3MP-derived server, Lua scripting). Target: direct host/join multiplayer, 2-10 players, 5v5 design target. The full plan is in `docs/DEVELOPMENT_BIBLE.pdf` (v0.1).

## Rules that always apply

1. **The repository wins.** If this file or the bible conflicts with the code, the code is right. Report the conflict and propose a doc update.
2. **Never invent.** Do not make up APIs, event names, functions, file paths, build flags or Lua modules. If you have not seen it in this repo or its docs, say "unverified" and go look.
3. **Label everything** as VERIFIED (you saw it in code or ran it), PROPOSED, or UNKNOWN. Never present a proposal as implemented.
4. **Server decides, client requests.** Clients send intent ("cast Q at X"). The host validates match phase, actor state, cooldown, cost, range, target and team rules, applies the result, and broadcasts it. Never accept client-supplied damage, gold, XP, kills or win states.
5. **One logical change per task.** Small diffs, limited file scope, no drive-by refactors or formatting churn.
6. **Plan first** when a change touches networking, more than one subsystem, or engine C++ code. Show the plan and wait for approval.
7. **Engine edits are a last resort.** Before touching C++ or shaders, write down: the player-facing requirement, the script-level approaches tried, the limitation found, and the smallest patch that fixes it.
8. **Do not claim a test passed unless you ran it.** If you cannot run something (for example a two-client test), say so and give the exact steps for the human to run.

## Hard prohibitions

- Never commit Morrowind/Tribunal/Bloodmoon data, personal saves, credentials, tokens or local machine paths.
- Never push to or open PRs against `upstream`. Work only on branches of this fork. Never force-push, reset or rebase shared work without asking.
- Never copy League of Legends, Warcraft III or other protected names, abilities, icons, art, fonts or audio. Use archetypes only; all names and assets are original.
- Add every new asset to `ASSET_LICENSES.md` (name, source, author, license, redistribution status).

## Workflow for every task

1. Restate the goal and acceptance criteria in two or three lines.
2. Inspect the real code. Cite file paths and symbols.
3. Checkpoint with a commit or branch (`feature/...`, `fix/...`).
4. Implement the smallest complete change.
5. Build and run the narrowest relevant test, then the regression smoke test.
6. Review your own diff for invented APIs, unrelated edits and missing cleanup.
7. Update the relevant doc in `docs/`, then commit.

**Definition of done:** behavior is reachable in game, uses only verified APIs, build or script validation passes, a runtime test was run, failure and cleanup paths were considered, no unrelated changes, docs updated.

## Report format (end of every task)

Files changed · what and why · tests run with actual results · tests NOT run, with exact commands or steps · risks · unverified assumptions · suggested next single task.

## Phase gates (do not skip ahead)

- **Gate 0:** unmodified upstream builds and runs; two clients host/join in a recorded test. **No gameplay code before this passes.**
- Then in order: repo foundation, launcher/match shell, combat vertical slice (move, attack, damage, death, respawn), map/minions/towers, ability framework, HUD, roster, modding, hardening. See `docs/ROADMAP.md`.
- Do not build ten champions, a visual scripting editor, matchmaking or accounts early.

## Docs to keep current

`README.md`, `docs/ROADMAP.md`, `docs/ARCHITECTURE.md`, `docs/TECHNICAL_BASELINE.md`, `docs/CODE_MAP.md`, `docs/NETWORK_AUDIT.md`, `docs/DECISIONS.md`, `docs/RISK_REGISTER.md`, `docs/AI_WORKFLOW.md`, `docs/MODDING.md`.

## Repo facts to verify, not trust

The bible records these from the upstream README (8 Dec 2026). Re-check them at the pinned commit: server at `apps/openmw-mp`, Lua CoreScripts under `isowind/server`, client mod under `isowind/mod`, Windows build via `isowind\windows\build.ps1`, launcher `Isowind.exe` / `isowind.sh`, direct host on UDP 25565 with port forwarding, GPL-3.0 license, matching Morrowind GOTY data required for online play.
