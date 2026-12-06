# Audit initial — 2026-12-06

## Périmètre et état de référence

Audit effectué avant édition sur le dépôt GitHub public Caelvanost/BCBS-Respawn-Patch, branche main, commit `6de370ff3f0c4ab1434eaa5c5840f616f45cda52` (2026-10-26, version 0.3.2). Arbre Git : `6b48558f7c53e8b30b9f7727c773259c94adcbcc`. L'historique accessible remonte à août 2026 (78 commits depuis l'ancien main d'août, plus l'historique initial). Les branches historiques sont `agent/standalone-checkpoints` (0.2.3) et `agent/universal-runtime-1.7` (0.3.2, précédemment intégrée à main par avance rapide). Ce constat est celui du dernier état vérifié, pas une affirmation sur de futurs changements distants.

Arborescence avant migration documentaire :

```text
.gitignore
CHANGELOG.md
CMakeLists.txt
README.md
VERSION
vcpkg.json
build_release.bat
src/
  PCH.h
  main.cpp
Source/
  Plugin/
    BCBSRespawnPatch.esp
    PLUGIN_SETUP.md
  Scripts/
    BCBSRespawnCheckpointAlias.psc
    BCBSRespawnMCM.psc
```

Pas de CI/test automatisé, AGENTS, docs/, licence de projet explicite ni configuration vcpkg de registre dans cet arbre. Le fichier ESP (907 octets, blob `58f81e7614a7e8ccb1b1a64dccf2b6b317b18db6`) est présent. Son en-tête et ses chaînes binaires inspectés confirment un master Skyrim.esm et la présence des quatre EditorIDs, de la quête, de l'alias Player et des noms de propriétés/scripts ; cette inspection ne remplace pas un audit complet des valeurs, flags et liaisons VMAD avec SSEEdit/CK.

## Constats

- Architecture fonctionnelle séparée en DLL, alias et MCM ; pas de raison de déplacer le code. L'ancien script tiers est absent de l'arbre courant depuis le refactor, mais peut subsister dans l'historique ; ne pas l'effacer par réécriture.
- Build de release Windows (CMake/C++23/MSVC/vcpkg statique + Papyrus Compiler + Compress-Archive). Références et versions observées dans DEVELOPMENT. Dépendances natives vcpkg non épinglées ; CommonLib épinglée.
- Implémenté : écoute des saves, polling serial, marqueur local, transitions impliquant un intérieur, timer extérieur, MCM, journalisation, packaging. Partiellement validé : comportement runtime de l'ancienne 0.2.3 ; pas de preuve de test runtime de la 0.3.2. Prévu : validation 1.6.1170 et 1.7.x, wipe complet, déduplication éventuelle. Détails et priorités : TESTING et ROADMAP.
- Documentation initiale utile mais dispersée entre README, CHANGELOG, PLUGIN_SETUP et échanges. Divergences : README emploie parfois « supported » pour cibles non validées, changelog Unreleased contient des notes historiques déjà livrées, cache .deps annoncé mais build observé sous build/_deps, aucune preuve d'achèvement de toutes les sauvegardes. Clarifier dans les documents sans changer le logiciel.
- .gitignore excluait déjà build, .deps, package, dist, PEX/DLL, fichiers IDE et répertoires .codex/.entire. Renforcement documentaire de l'hygiène des logs et fichiers .env. Pas de suppression ni renommage de source ; voir KNOWN_ISSUES pour la dette.

## Sources et limites

- Git : arbre, historique de commits et fichiers lus à la référence ci-dessus (voir DECISIONS pour les SHA).
- Conversations accessibles du projet : création CK, diagnostic SkyUI 6, builds 0.2.2/0.2.3, publication bêta rapportée, commentaire Nexus 1.7.104, migration 0.3.x et merge. Les informations sont reprises comme observations rapportées quand les pièces brutes ne sont plus accessibles.
- Log de build 0.3.2 fourni dans la conversation : succès des cinq étapes, deux PEX sans erreur ni warning, CMake 4.4 et warnings C4624 CommonLib. Log SKSE 0.2.3 : cinq événements save signalés dans un échange ; les types de save ne sont pas distingués.
- Pas d'accès au checkout Windows, aux modifications non commitées, aux hooks locaux actuels, à la mémoire locale de Codex ni à l'intégralité des conversations passées. Pas d'accès en jeu, à une installation 1.7.104, au ZIP local, aux fichiers de logs bruts historiques ou à l'état courant Nexus non consulté. Aucune validation locale inventée.
- Aucun secret ou chemin contenant un identifiant personnel n'est ajouté. L'audit n'inclut pas les sources complètes de mods tiers. Les droits de redistribution et licences des dépendances restent à confirmer avant publication.
