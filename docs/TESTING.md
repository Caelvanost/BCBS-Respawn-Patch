# Validation et preuves

## Résultats effectivement connus

| Version / cible | Preuve | Résultat et limite |
|---|---|---|
| 0.2.3, environnement 1.6.1170 rapporté | Échanges utilisateur : build complet, « ça semble fonctionner », log SKSE résumé (init et cinq signaux de save, sans warning/error signalé). | Build et premier fonctionnement rapportés. Types de save, persistance du marqueur, comportement de chaque client et wipe complet non établis. |
| 0.2.3, 1.7.104 | Commentaire Nexus rapporté par utilisateur : REL/Relocate.h(1104) failed to open adress library file. | Échec rapporté ; migration motivée par incompatibilité ancienne CommonLib/V5, possibilité d'Address Library absente aussi. |
| 0.3.0/0.3.1 | Logs de configuration et échec fmt 10.0.0 en 0.3.1. | Échec build ; corrigé en 0.3.2. |
| 0.3.2 | Log complet fourni : vcpkg réussi, AE ON SE/VR OFF, DLL produite, deux PEX 0 error(s), 0 warning(s), SUCCESS et archive dist/BCBS-Respawn-Patch-v0.3.2.zip. | Build validé sur VS 2026. Warning FetchContent_Populate et trois C4624 CommonLib. Aucun test en jeu 0.3.2 explicitement rapporté. |
| 0.3.3 | Maintenance documentaire, sources gameplay et ESP inchangés. | Aucun build ou runtime exécuté pour cette version ; ne pas transférer automatiquement le statut compilé de 0.3.2. |

L'utilisateur ne dispose pas d'une installation Skyrim 1.7.104. Les trois runtimes ciblés 1.6.1170, 1.7.99, 1.7.104 doivent être testés avec le même DLL, sans prétendre au support confirmé avant preuve. Pas de CI/tests automatisés existants. Un build réussi ne démontre ni ABI correcte ni comportement STR.

## Protocole avant publication

| ID | Exigences | Procédure et résultat attendu |
|---|---|---|
| T-01 | R-08,R-11 | Clean build Windows, version cohérente, deux PEX sans erreur, vérifier ZIP et exports/imports du DLL ; conserver log et SHA. |
| T-02 | R-01,R-07,R-09 | SSEEdit/CK : seul master attendu Skyrim.esm, vérifier globals 0/5/1/1 selon leurs noms, quête, alias PlayerRef, VMAD et properties ; lancer jeu, MCM visible et valeurs par défaut. |
| T-03 | R-08,R-12 | Installer le même ZIP sur 1.6.1170 puis 1.7.104, et 1.7.99 si disponible ; SKSE/Address Library compatibles. Aucun rejet loader ; log runtime exact + signal initialized. Examiner log SKSE si le nôtre manque. |
| T-04 | R-03 | Charger une save, attendre > 1 s sans autre déclencheur, vérifier qu'aucun point n'est créé par le chargement ; tester séparément save manuelle, quicksave, autosave. Après chaque événement, vérifier log serial et déplacement effectif du marqueur (console/CK si applicable). Recharger et contrôler persistance. |
| T-05 | R-04 | Tester extérieur→intérieur, intérieur→intérieur, intérieur→extérieur, extérieur→extérieur (aucun checkpoint de transition). Désactiver autosaves si besoin pour isoler. Puis réactiver et observer les doublons potentiels. |
| T-06 | R-05,R-07 | Régler 1 min, attendre dehors hors combat, vérifier déplacement, puis combat prolongé et sortie de combat. Tester limite 30 min, désactivation timer, réactivation ; saves et transitions restent actives. |
| T-07 | R-06 | Tester downed / Health <= 0 pendant save, timer et transition (y compris les 2 s d'attente). Aucun déplacement pendant état protégé ; vérifier comportement réel BCBS. |
| T-08 | R-07,R-09 | Désactiver notifications : pas de message normal, mouvement effectif. Réglages persistent après rechargement. Tester marqueur/ESP manquant en profil isolé ; diagnostic visible, pas de fallback inventé. |
| T-09 | R-02 | Deux clients avec même version ; créer des checkpoints volontairement distincts, provoquer wipe complet, vérifier chaque destination et reprise effective. Tester qu'un save P1 n'actualise pas P2. Répéter en intérieur/extérieur. |
| T-10 | R-10,R-12 | Mettre à jour depuis bêta précédente sur copie de save ; contrôler MCM et scripts, log natif ; ne pas garantir désinstallation mid-save. Tester Address Library absente en profil isolé et relever rejet loader ou log inactive. |
| T-11 | R-14 | Session longue, transitions rapides, saves rapprochées, contrôle des logs/perf et du comportement quand aucun joueur n'est en combat. Pas de mesure existante. |

## Critères de release

Bêta : build et package vérifiés, validation 1.6.1170 souhaitée avant upload, mention explicite des cibles non testées, licence/attributions et exigences vérifiées. Stable : T-01 à T-11 pertinents validés sur environnements cibles et tests multijoueur, aucun blocage connu, version et changelog cohérents. Une validation communauté doit inclure runtime, SKSE/Address Library, version du mod, reproduction, log et résultat concret. Ne pas présenter « log serial » comme preuve de respawn.

## Fiche de résultat à compléter à chaque test

Date ; commit/ZIP/version ; runtime, SKSE, Address Library, SkyUI, STR, BCBS ; profil test ; ID de test ; procédure ; résultat observé/attendu ; logs anonymisés ; statut PASS/FAIL/NON EXÉCUTÉ ; éventuel KI. Éviter les logs personnels dans Git ; consigner les extraits utiles sans identifiants.
