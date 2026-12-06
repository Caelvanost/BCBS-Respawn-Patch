# Changelog

## 0.3.3 - Documentation maintenance (2026-12-06)

- Added persistent project documentation and agent instructions, including audit, architecture, requirements, decisions, roadmap, known issues, testing, conventions and handover.
- Clarified intended runtime compatibility versus verified build/runtime status and preserved the historical implementation and troubleshooting notes.
- Updated version metadata and ignored local logs and environment files. No gameplay, native implementation, Papyrus or ESP changes; no 0.3.3 build or runtime test claimed.

## Unreleased (historical standalone development notes)

These retained notes describe the earlier standalone development sequence; some changes were delivered in 0.2.x.

- Refactored the checkpoint controller into a standalone player alias script.
- Removed the modified `aaaessentialplayerscript.psc` from the repository.
- Removed the dependency on SM Essential Player SE source code for this patch's implementation.
- Added plugin setup documentation for a dedicated Start Game Enabled quest and PlayerRef alias.
- Added a minimal CommonLibSSE-NG SKSE plugin that listens for `kSaveGame`.
- Replaced the hardcoded F5 trigger with checkpoints after local game-save events; intended coverage is manual saves, quicksaves, and autosaves.
- Added the patch-owned `BCBSRP_SaveSerial` global as the native-to-Papyrus save-event bridge.
- Added a SkyUI MCM for client-local checkpoint configuration.
- Added a 1-30 minute outdoor checkpoint interval slider, defaulting to 5 minutes.
- Added an option to disable timed outdoor checkpoints while preserving save/interior checkpoints.
- Added an option to hide normal checkpoint notifications.
- Added patch-owned globals for MCM configuration state.
- Preserved interior transition, combat, and bleedout checkpoint protections.
- Added `build_release.bat` to build the native DLL, compile both Papyrus scripts, stage the mod in `package/`, and create the versioned deployment archive in `dist/`.
- Added `VERSION` as the canonical version source and bumped the development version to `0.2.1`.
- Release archives now derive their version directly from `VERSION`.
- The canonical Creation Kit plugin is now `Source/Plugin/BCBSRespawnPatch.esp`.
- Adopted semantic project versioning: small changes increment the third number; larger changes increment the second number and reset the third to zero.
- Bumped the development version to `0.2.2` and corrected the default Papyrus flags path to `Data/Source/Scripts/TESV_Papyrus_Flags.flg`.
- Bumped the development version to `0.2.3` and exposed the standard `string_view` literal namespace in the private PCH so CommonLibSSE-NG's generated plugin metadata compiles with MSVC 19.51 / Visual Studio 2026.

## 0.3.0 - Universal runtime beta

- Migrated the native plugin away from CommonLibSSE-NG 3.5.3.
- Added Address Library V5 support for Skyrim 1.7.x.
- Added one-DLL support targeting Skyrim 1.6.1170, 1.7.99 and 1.7.104.
- Added explicit SKSE plugin metadata for both Address Library legacy and V5 formats.
- Pinned the MIT universal-runtime CommonLibSSE-NG fork by Zzyxz at commit `6fcfb68af0870e345a3656ac6da371a694fdb374`.
- Removed the obsolete colorglass vcpkg registry.
- Switched native dependencies to the static vcpkg triplet for a self-contained plugin DLL.
- Added a pre-init Address Library presence check with runtime-specific logging.
- Skyrim 1.7.104 runtime behavior still requires in-game beta validation.

## 0.3.1 - Build fix

- Added the host `vcpkg-cmake-config` dependency required by the pinned CommonLib build environment.
- The release batch file now prints `vcpkg-manifest-install.log` automatically when CMake configuration fails.

## 0.3.2 - VS 2026 vcpkg fix

- Removed the old 2023 vcpkg builtin baseline that forced fmt 10.0.0 and spdlog 1.12.0.
- The universal build now uses the current ports from the developer's vcpkg checkout, matching the newer fmt/spdlog toolchain already used successfully by the other SKSE projects on MSVC 19.51 / Visual Studio 2026.
