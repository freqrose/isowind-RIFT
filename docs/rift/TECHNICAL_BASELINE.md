# Technical baseline (Phase 0, in progress)

Date: 8 Dec 2026 · Status: audit only, **nothing built yet**

## Source
- Upstream: https://github.com/pw-tf/isowind (remote `upstream`)
- Fork: https://github.com/freqrose/isowind-RIFT (remote `origin`)
- **Baseline upstream commit: `71d06290340019e40b08b2015bed8b0671449754`** (Merge pull request #12, 4 Nov 2026). VERIFIED (git log).
- Local branch: `phase0/audit`. First RIFT commit `143b5ceb...` adds CLAUDE.md and the bible.
- Layout: `C:\dev\rift-root\rift` (build script puts crabnet, dist and backups beside the repo, in `rift-root`).

## Machine (VERIFIED from user output unless noted)
- Windows, Hungarian locale. Git 2.56.1.windows.2. About 28 GB free on C: at audit time.
- CMake, Python, 7-Zip, Visual Studio 2022: **installing; versions not yet recorded.**
- Morrowind GOTY owned by user (stated). `Tribunal.esm` / `Bloodmoon.esm` presence: UNKNOWN until checked.

## Build (from upstream README, "Building on Windows"; re-check before use)
- Requires on PATH: Git for Windows, CMake, Visual Studio 2022 with "Desktop development with C++", Python 3, 7-Zip (unless Windows 11).
- Command, from repo root: `.\isowind\windows\build.ps1` (first run builds CrabNet, downloads the dependency pack, builds the engine and launcher, packages).
- `-NoLto` shortens the final link from 10-20 min to 1-2 min (development only). `-SkipDependencies` for later runs.
- Outputs: engine in `MSVC2022_64\Release`, package in `<root>\dist\Isowind`.
- Known blockers: none recorded yet.
