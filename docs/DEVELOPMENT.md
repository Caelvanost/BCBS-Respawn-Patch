# Développement et déploiement

## Environnement

Windows x64, Visual Studio 2026 / MSVC, CMake >= 3.24, Git, vcpkg, Skyrim SE/AE et Creation Kit avec Papyrus Compiler. Le build observé 0.3.2 utilise VS 18 2026, MSVC 19.51.36256 / tools 14.51.36231, SDK 10.0.26100.0 et CMake 4.4. Pas de secrets à configurer dans Git.

| Dépendance native | État 0.3.2 / 0.3.3 (code identique) |
|---|---|
| CommonLibSSE-NG | Zzyxz/CommonLibSSE-NG, commit 6fcfb68af0870e345a3656ac6da371a694fdb374, sous extern/CommonLibSSE dans le dépôt amont ; MIT déclaré par amont. |
| vcpkg | Pas de builtin-baseline ; ports du checkout local. Triplet x64-windows-static ; hôte x64-windows. |
| rapidcsv / spdlog | 8.99 / 1.17.0#1 (observés, non épinglés). |
| fmt | 12.2.0#1 (transitif observé). |
| vcpkg-cmake-config / vcpkg-cmake | 2026-07-21 / 2024-04-23 (observés). |

Le fork CommonLib est fixé à un commit, les ports vcpkg ne le sont pas. Relever le SHA réel de vcpkg pour une release reproductible (`git -C $env:VCPKG_ROOT rev-parse HEAD`). Ne pas confondre le triplet hôte et cible. Le runtime MSVC est statique par défaut. Vérifier les licences/attributions de CommonLib et dépendances statiques avant redistribution.

## Setup local

```powershell
git clone https://github.com/Caelvanost/BCBS-Respawn-Patch.git
cd BCBS-Respawn-Patch
git status --short --branch
$env:VCPKG_ROOT = "C:\dev\vcpkg"
$env:SKYRIM_DIR = "C:\Games\Steam\steamapps\common\Skyrim Special Edition"
```

Adapter les deux chemins au PC ; le chemin Skyrim ci-dessus correspond au défaut du batch. Vérifier git/cmake dans PATH et le compilateur Visual Studio installé. Préparer les sources vanilla issues du CK (`Data/Source/Scripts`) et les sources SKSE requises par SkyUI (souvent `Data/Scripts/Source` ; le batch ne l'inclut pas directement, donc vérifier la visibilité de toutes les dépendances dans son import path).

SkyUI 6 Community Update : installer le SDK/source compatible avec les PEX du mod. Les trois sources minimales pré-vérifiées par le batch sont `SKI_ConfigBase.psc`, `SKI_ConfigManager.psc`, `SKI_QuestBase.psc` dans Data/Source/Scripts. Pour le CK, mettre les trois PEX correspondants extraits de la BSA dans Data/Scripts si nécessaire. Ne pas distribuer ces sources/PEX tiers. Les erreurs de type _configManager disparaissent quand la chaîne complète est disponible (historique 0.2.x).
 
```powershell
Test-Path "$env:SKYRIM_DIR\Papyrus Compiler\PapyrusCompiler.exe"
Test-Path "$env:SKYRIM_DIR\Data\Source\Scripts\TESV_Papyrus_Flags.flg"
Test-Path "$env:VCPKG_ROOT\scripts\buildsystems\vcpkg.cmake"
```

Overrides : SKYRIM_DIR, PAPYRUS_COMPILER et PAPYRUS_FLAGS. PAPYRUS_IMPORTS est construit par le batch : Data/Source/Scripts + Source/Scripts du repo.

## ESP et compilation

L'ESP est déjà versionné ; ne le reconstruire que si un changement de records/propriétés le justifie. Suivre [PLUGIN_SETUP](../Source/Plugin/PLUGIN_SETUP.md), conserver les quatre globals, la quête et les scripts. En CK/SSEEdit, vérifier master Skyrim.esm, VMAD, propriétés, flags Start Game Enabled/Run Once et alias PlayerRef. Ne pas modifier l'ESP du jeu à la place du fichier canonique. Le binaire n'est pas éditable de façon fiable comme texte.

```powershell
.\build_release.bat
```

Les cinq phases : configure CMake/vcpkg/FetchContent, build Release, compilation des deux PSC, staging ESP + DLL + PEX, compression ZIP. Si triplet/manifeste changent ou cache incohérent, après vérification que build/ ne contient rien à conserver, nettoyer uniquement ce dossier généré puis relancer. Le cache FetchContent est normalement .deps/ selon CMake, mais le log réussi a utilisé build/_deps ; vérifier CMakeCache.txt avant suppression.

Compilation native seule :

```powershell
cmake -S . -B build -DCMAKE_TOOLCHAIN_FILE="$env:VCPKG_ROOT/scripts/buildsystems/vcpkg.cmake" -DVCPKG_TARGET_TRIPLET=x64-windows-static
cmake --build build --config Release
```

Sortie normale : build/Release/BCBSRespawnPatch.dll. Le batch cherche aussi un autre emplacement si nécessaire ; voir KI-011. Les PEX sont compilés directement vers package/Scripts ; n'inclure ni anciens PEX ni scripts tiers.

## Packaging et logs

Archive attendue après build de la version courante : `dist/BCBS-Respawn-Patch-v0.3.3.zip` (0.3.2 dernière archive dont la création est attestée). Contenu fonctionnel :

```text
BCBSRespawnPatch.esp
Scripts/BCBSRespawnCheckpointAlias.pex
Scripts/BCBSRespawnMCM.pex
SKSE/Plugins/BCBSRespawnPatch.dll
```

Vérifier le ZIP et les dépendances DLL (`dumpbin /DEPENDENTS`, `dumpbin /EXPORTS` depuis Developer PowerShell), notamment SKSEPlugin_Version, SKSEPlugin_Query et SKSEPlugin_Load. Examiner les obligations de notices avant publication. Ne pas uploader de nouveaux fichiers Nexus sans demande.

Install via Vortex sur tous les clients, activer ESP, utiliser SKSE/STR et dépendances compatibles. Lire [TESTING](TESTING.md). Log : Documents/My Games/Skyrim Special Edition/SKSE/BCBSRespawnPatch.log (varie selon profil). Si configure échoue, lire build/vcpkg-manifest-install.log (affiché par batch), puis le log de port indiqué par vcpkg. Pour une erreur Address Library, vérifier d'abord runtime exact, SKSE, version de la bibliothèque, chemin du fichier, version DLL et log SKSE. Ne pas utiliser un ancien DLL d'un autre build.

## Git

Avant chaque session : git status, git diff et git diff --cached, git log -n 10 --oneline, git branch -avv. Après modification : git diff --check, vérifier files et version, lancer tests selon environnement, mettre à jour mémoire. Aucun script d'automatisation CI versionné. Pas de force-push. Voir AGENTS et [CONVENTIONS](CONVENTIONS.md).
