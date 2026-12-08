# Technical baseline (Phase 0)

Date: 8 Dec 2026 · Status: **unmodified upstream builds and single-player runs. Two-client host/join NOT yet tested.**

## Source
- Upstream: https://github.com/pw-tf/isowind (remote `upstream`)
- Fork: https://github.com/freqrose/isowind-RIFT (remote `origin`)
- **Baseline upstream commit: `71d06290340019e40b08b2015bed8b0671449754`** (Merge pull request #12, 4 Nov 2026). VERIFIED.
- Branch `phase0/audit`. RIFT commits on top: `143b5ceb` (rules, bible), `2688daf` (audit docs).
- Layout: `C:\dev\rift-root\rift` (repo). The build script put `crabnet\` and `dist\` beside it in `C:\dev\rift-root`.

## Machine
- Windows 10 build 19045 (from CMake output: "target Windows 10.0.19045"), Hungarian locale. VERIFIED.
- Git 2.56.1.windows.2; Visual Studio 2022 Community (MSVC 19.44.35230, Windows SDK 10.0.26100.0); CMake (winget offered 4.4.4); Python and 7-Zip installed via winget/installers. VERIFIED from tool output.
- Morrowind GOTY owned and detected by the OpenMW first-run wizard (user reports it works).

## Build, as actually run (VERIFIED)
```powershell
cd C:\dev\rift-root\rift
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
.\isowind\windows\build.ps1 -NoLto
```
- Steps seen succeeding: CrabNet at `19e6619` (Release and Debug), OpenMW dependency pack `vcpkg-x64-windows-2022-2026-02-24`, Qt 6.6.3 via aqtinstall, engine configure and build, launcher, package.
- Outputs: `MSVC2022_64\Release\openmw.exe`, `MSVC2022_64\launcher\Isowind.exe`, package `C:\dev\rift-root\dist\Isowind` (+ `Isowind.zip`). Existence confirmed by user ("all works").
- `-NoLto` used (development build; slightly slower at runtime).

## Runtime check (user-reported)
- `Isowind.exe` launched, OpenMW first-run wizard found Morrowind, a new character started and could move in single-player.

## Known issues
1. **Qt download timeouts.** aqtinstall timed out reading from mirror `ftp.fau.de` (`Read timed out`) on `qttools`. The script then treated the partial `MSVC2022_64\deps\Qt` folder as complete, and CMake failed with `Could NOT find Qt6LinguistTools`. Fix: delete `MSVC2022_64\deps\Qt` and rerun; it needed more than one retry.
2. Free disk space on C: was about 28 GB before Visual Studio; keep a margin during builds.
3. Server prints `[ERR] Could not find Lua CJSON` and falls back to dkjson (slower). Harmless so far.

## Gate 0 status
| Check | Status |
|---|---|
| Unmodified upstream builds from documented steps | PASSED |
| Single-player launches | PASSED (user-reported) |
| Two clients host/join, recorded | **ASSUMED working (user decision, 8 Dec 2026); no recorded test** |
