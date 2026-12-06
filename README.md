# BCBS Respawn Patch

**Current repository version: `0.3.3` (documentation maintenance; last confirmed build: `0.3.2`)**

Standalone dynamic checkpoint add-on for **Basic Co-op Bleedout System for Skyrim Together**.

## Target Skyrim runtimes

Since version 0.3.0 the project targets one SKSE DLL for the AE-family runtimes used by this project:

- **Skyrim 1.6.1170** — intended target, runtime verification pending for 0.3.x.
- **Skyrim 1.7.99** — intended target, runtime verification pending for 0.3.x.
- **Skyrim 1.7.104** — intended target, runtime verification pending for 0.3.x.

The 0.2.x DLL was built against CommonLibSSE-NG 3.5.3 and cannot read Skyrim 1.7's Address Library V5 files. Version 0.3.0 migrates the native plugin to the MIT universal-runtime CommonLibSSE-NG fork by Zzyxz, pinned to commit `6fcfb68af0870e345a3656ac6da371a694fdb374`. That fork supports Address Library format 2 used by Skyrim 1.6.x and format 5 used by Skyrim 1.7.x.

The 0.3.2 build succeeded. In-game verification of the universal DLL on 1.6.1170, 1.7.99 and 1.7.104 is still pending in the available test records. Use the SKSE and Address Library releases matching the exact game runtime. The parent BCBS and Skyrim Together setup must also support that runtime.

This project does not modify or redistribute `aaaEssentialPlayerScript` from SM Essential Player SE. The checkpoint logic lives in its own player alias script, while a very small SKSE plugin listens for game-save events.

## Features

- Checkpoint after **any local game save event**: manual save, quicksave, or autosave.
- Each Skyrim Together client updates its own BCBS checkpoint independently.
- Checkpoint when entering an interior.
- Checkpoint when leaving an interior.
- Checkpoint when moving between interior cells.
- Configurable automatic outdoor checkpoints while outside combat.
- SkyUI MCM with a **1-30 minute** outdoor interval, **5 minutes by default**.
- Option to disable timed outdoor checkpoints without disabling save/interior checkpoints.
- Option to hide normal `Checkpoint updated.` notifications.
- No checkpoint updates while the local player is downed.
- Uses the existing BCBS recall marker from `PartyBleedoutCheck.esp`.

## MCM

The **BCBS Respawn Patch** SkyUI MCM contains three settings:

- **Timed outdoor checkpoints** — enabled by default.
- **Outdoor checkpoint interval** — 1 to 30 real-time minutes, default 5 minutes.
- **Checkpoint notifications** — enabled by default.

MCM settings are local to each client. Player 1 and Player 2 can use different outdoor intervals if desired.

The MCM uses the standard SkyUI `SKI_ConfigBase` API. MCM Helper is not required.

## Architecture

Papyrus checkpoint logic:

`Source/Scripts/BCBSRespawnCheckpointAlias.psc`

SkyUI MCM:

`Source/Scripts/BCBSRespawnMCM.psc`

Creation Kit plugin source:

`Source/Plugin/BCBSRespawnPatch.esp`

Native SKSE save-event listener:

`src/main.cpp`

SKSE broadcasts `kSaveGame` when the local game is saved. The native listener increments the patch-owned `BCBSRP_SaveSerial` global. The player alias script observes that signal and moves the existing BCBS recall marker to the local player's position.

MCM settings are stored in patch-owned globals so the checkpoint controller can read changes immediately at runtime.

The patch does **not** alter the BCBS bleedout or party-defeat logic. It only moves the recall marker BCBS already uses as its respawn destination.

## Multiplayer behavior

Checkpoints are intentionally **local per client**.

If Player 1 saves, Player 1's local BCBS recall marker is updated. If Player 2 saves, Player 2's local marker is updated. Automatic interior and outdoor checkpoints are also evaluated independently on each client.

## Requirements

- Skyrim Special Edition / Anniversary Edition
- SKSE64
- Address Library for SKSE Plugins
- SkyUI
- Skyrim Together Reborn
- Basic Co-op Bleedout System for Skyrim Together (`PartyBleedoutCheck.esp`)

The parent BCBS mod may have additional requirements of its own.

MCM Helper is **not** required.

## Installation and use

Install the matching requirements, install the ZIP with a mod manager such as Vortex, enable `BCBSRespawnPatch.esp` and launch through your normal SKSE/Skyrim Together workflow. Use the same patch version on all clients. Open the SkyUI MCM to configure the optional outdoor timer and notifications. The checkpoint marker is moved automatically; BCBS controls recovery. Back up saves before upgrading; removal or migration mid-playthrough has not been validated.

## Plugin setup

See [`Source/Plugin/PLUGIN_SETUP.md`](Source/Plugin/PLUGIN_SETUP.md).

## Versioning

`VERSION` is the canonical project version.

Version policy:

- small change / bugfix: increment the third number (`0.3.3` -> `0.3.4`);
- larger feature/change: increment the second number and reset the third to zero (`0.3.3` -> `0.4.0`).

When the version changes, keep the displayed version in this README and `vcpkg.json` synchronized with `VERSION`.

CMake reads `VERSION` directly, and `build_release.bat` uses the same file for the deployment archive name, so a build for version `X.Y.Z` produces:

```text
dist/BCBS-Respawn-Patch-vX.Y.Z.zip
```

## Build

The native listener uses a pinned MIT universal-runtime CommonLibSSE-NG fork that supports Skyrim 1.6.x and 1.7.x in the same DLL. CMake requests a `.deps/` FetchContent cache (the successful 0.3.2 build actually used `build/_deps`; inspect CMakeCache.txt); vcpkg supplies the remaining native dependencies with the `x64-windows-static` triplet. The manifest intentionally does not pin an old builtin baseline, so it uses the current ports from the local vcpkg checkout; this avoids obsolete fmt/spdlog ports that fail with Visual Studio 2026.

### Automated release build

The canonical Creation Kit plugin is already tracked in the repository. If you edit it in the Creation Kit, update it at:

```text
Source/Plugin/BCBSRespawnPatch.esp
```

Run from the repository root:

```bat
build_release.bat
```

The script:

1. reads the release version from `VERSION`;
2. configures and builds `BCBSRespawnPatch.dll` in Release mode;
3. compiles `BCBSRespawnCheckpointAlias.psc` and `BCBSRespawnMCM.psc`;
4. copies `Source/Plugin/BCBSRespawnPatch.esp` into the release package;
5. stages the deployable mod in `package/`;
6. creates `dist/BCBS-Respawn-Patch-v<VERSION>.zip`.

The build expects both `git` and `cmake` in `PATH`, and `VCPKG_ROOT` to point to the local vcpkg installation. `SKYRIM_DIR` can be set to override the default development path:

```text
C:\Games\Steam\steamapps\common\Skyrim Special Edition
```

The Papyrus environment must provide the SkyUI source dependencies in `Data/Source/Scripts`, including at least:

```text
SKI_ConfigBase.psc
SKI_ConfigManager.psc
SKI_QuestBase.psc
TESV_Papyrus_Flags.flg
```

By default, `build_release.bat` uses:

```text
Data/Source/Scripts/TESV_Papyrus_Flags.flg
```

You can override the flags file path by setting `PAPYRUS_FLAGS` before running the build.

The generated release package contains only:

```text
BCBSRespawnPatch.esp
Scripts/
  BCBSRespawnCheckpointAlias.pex
  BCBSRespawnMCM.pex
SKSE/
  Plugins/
    BCBSRespawnPatch.dll
```

### Manual native build

Typical configure/build commands:

```powershell
cmake -S . -B build `
  -DCMAKE_TOOLCHAIN_FILE="$env:VCPKG_ROOT/scripts/buildsystems/vcpkg.cmake" `
  -DVCPKG_TARGET_TRIPLET=x64-windows-static
cmake --build build --config Release
```

The CommonLib source is fetched from `Zzyxz/CommonLibSSE-NG` at the pinned revision recorded in `CMakeLists.txt`. The old `colorglass` vcpkg registry and CommonLibSSE-NG 3.5.3 package are no longer used.

Compile both Papyrus scripts:

```text
BCBSRespawnCheckpointAlias.psc
BCBSRespawnMCM.psc
```

Compiling the MCM script requires the SkyUI SDK/source scripts in the Papyrus compiler import path.

## Status

The 0.2.3 beta had successful initial user-reported testing and native save-event logging. Version 0.3.2 built the native DLL, both Papyrus scripts and release ZIP successfully. Version 0.3.3 changes documentation and version metadata only; no new build or in-game result is claimed. Universal runtime and multiplayer validation remain open. See [test status](docs/TESTING.md) and [known issues](docs/KNOWN_ISSUES.md).

## Developer documentation

Start with [AGENTS.md](AGENTS.md), [documentation index](docs/INDEX.md), [current status](docs/STATUS.md), and [handover](docs/HANDOVER.md). See the [development guide](docs/DEVELOPMENT.md), [architecture](docs/ARCHITECTURE.md), [requirements](docs/REQUIREMENTS.md), and [changelog](CHANGELOG.md).
