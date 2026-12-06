# Architecture technique

## Composants et responsabilités

| Composant | Chemin / symboles | Responsabilité |
|---|---|---|
| DLL SKSE | `src/main.cpp`, `src/PCH.h` | `SKSEPlugin_Version`, `SKSEPlugin_Query`, `SKSEPlugin_Load`, `InitLogging`, `OnSKSEMessage`, `SignalSaveEvent`. Pas de hook à offset codé en dur. |
| Contrôleur | `Source/Scripts/BCBSRespawnCheckpointAlias.psc` | Alias Player, `InitializeCheckpointSystem`, `OnUpdate`, `UpdateCoopCheckpointSystem`, `SetCoopCheckpoint`. Seul composant qui déplace le marqueur. |
| MCM | `Source/Scripts/BCBSRespawnMCM.psc` | Hérite de SKI_ConfigBase ; OnPageReset, handlers de toggle/slider/default/highlight ; lit/écrit globals. GetVersion() vaut 1 (version de schéma MCM, pas version de release). |
| ESP | `Source/Plugin/BCBSRespawnPatch.esp` | Quête Start Game Enabled, alias PlayerRef et globals avec propriétés Papyrus. Configuration attendue dans [PLUGIN_SETUP](../Source/Plugin/PLUGIN_SETUP.md). |
| BCBS externe | PartyBleedoutCheck.esp | Possède le marqueur et gère bleedout, wipe, téléportation et reprise. Aucun script BCBS remplacé. |

```mermaid
flowchart TD
    Save[Local game save] --> Msg[SKSE kSaveGame]
    Msg --> DLL[SignalSaveEvent]
    DLL --> Serial[BCBSRP_SaveSerial]
    Serial --> Poll[Player alias OnUpdate]
    Cell[Cell or interior transition] --> Poll
    Timer[Outdoor real-time timer] --> Poll
    MCM[SkyUI MCM] --> Globals[Patch settings globals]
    Globals --> Poll
    Poll --> Guard{Player health positive?}
    Guard -->|Yes| Marker[Move local BCBS recall marker]
    Guard -->|No| Skip[Skip checkpoint]
    Marker --> Defeat[BCBS recovery destination on party wipe]
```

## Cycle de vie

- Au chargement DLL : métadonnées SKSE exportées, déclaration UsesAddressLibrary et UsesAddressLibraryV5 et UsesNoStructs. Query refuse l'éditeur et ne retient que la famille AE. Load initialise le log, vérifie FindAddressLibrary avant SKSE::Init ; si absence, journalise et retourne true sans listener (plugin natif inactif). Si l'interface messaging manque ou si l'inscription échoue, retourne false. Le loader peut toutefois rejeter avant Load.
- À kDataLoaded : vérifie la présence du global SaveSerial par EditorID. À kSaveGame : recherche à nouveau TESGlobal, incrémente value de 1, wrap à 1 si > 1 000 000, log. Les autres messages sont ignorés.
- OnInit et OnPlayerLoadGame : résolution du marqueur via Game.GetFormFromFile(0x000001, "PartyBleedoutCheck.esp"), capture cellule/état intérieur, serial initial et heure réelle, RegisterForSingleUpdate(1.0). Charger une sauvegarde ne crée pas intentionnellement de nouveau checkpoint.
- OnUpdate : lecture serial prioritaire. Si changé, mémorise le nouveau serial, déplace si Health > 0 puis retourne. Sinon bloque les checkpoints si Health <= 0. Sur changement de cellule, mémorise la cellule et le statut ; si ancienne ou nouvelle cellule intérieure, attend 2 s puis appelle SetCoopCheckpoint. Fallback pour changement du seul statut intérieur. Extérieur→extérieur : aucun checkpoint de transition.
- Timer : uniquement dehors, option activée, temps réel écoulé >= intervalle borné 1–30 min, pas en combat. Le timer est remis à zéro après tout déplacement réussi, pas uniquement les checkpoints timer. SetCoopCheckpoint revérifie l'acteur et Health, retente la résolution si marqueur absent, puis MoveTo(playerRef,0,0,0,true) et notification facultative. Les erreurs marqueur restent visibles.
- Les saves et transitions ne sont pas bloqués par le combat ; ne pas élargir cette contrainte sans demande.

## Données et persistance

| Global float | Initial | Utilisation |
|---|---:|---|
| BCBSRP_SaveSerial | 0.0 | Signal natif → Papyrus ; pas un compteur de checkpoints garanti. |
| BCBSRP_OutdoorIntervalMinutes | 5.0 | Intervalle en minutes réelles, clamp 1–30. |
| BCBSRP_TimedOutdoorEnabled | 1.0 | >= 0.5 = actif. |
| BCBSRP_ShowNotifications | 1.0 | >= 0.5 = visible. |

Variables alias : HKPBCRecallPoint, lastOutdoorCheckpointTime, lastSeenSaveSerial, checkpointLastCell, checkpointWasInterior, checkpointSystemInitialized. Données de jeu/sauvegarde Papyrus locales ; aucune persistance externe. La persistance précise du marqueur au moment où le fichier save est écrit reste à tester (KI-009). Des saves rapprochées peuvent se regrouper entre deux polls ; le code ne mémorise pas une position par événement.

## Compatibilité et extension

CMake C++23, CommonLibSSE-NG MIT épinglée, build AE seul (SE/VR OFF), Address Library correspondante au runtime. Cibles 1.6.1170, 1.7.99, 1.7.104 ; compatibilité effective non validée en 0.3.x. TESForm::LookupByEditorID et accès TESGlobal::value sont les principaux points ABI à contrôler. Les globals et FormIDs de l'ESP sont le contrat avec Papyrus et les saves existantes. Conserver les noms et propriétés lors d'une mise à jour ; ne pas changer les IDs ni compacter l'ESP sans analyse de migration. La preuve du layout et des champs VMAD nécessite CK/SSEEdit. Voir [REQUIREMENTS](REQUIREMENTS.md) et [KNOWN_ISSUES](KNOWN_ISSUES.md).
