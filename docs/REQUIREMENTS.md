# Exigences fonctionnelles et techniques

Les exigences décrivent l'attendu ; leur état de vérification est dans [TESTING](TESTING.md). Identifiants stables pour relier tests et changements.

| ID | Exigence / critère d'acceptation |
|---|---|
| R-01 | Le patch est autonome côté implémentation : ESP, alias, MCM et DLL propres. Aucun override de scripts SM Essential Player ou BCBS ; BCBS reste requis. |
| R-02 | Chaque client STR gère son marqueur BCBS local indépendamment ; lors d'un wipe complet, chaque joueur revient au dernier point local valide et peut reprendre. Pas de synchronisation du marqueur par le patch. |
| R-03 | Une sauvegarde locale (manuelle, rapide, automatique) déclenche une mise à jour du checkpoint à proximité de la position de save, à condition que le joueur ne soit pas downed. Une simple lecture de save n'en crée pas volontairement. Valider chaque type et distinguer instant de save et instant de poll. |
| R-04 | Entrer/sortir d'un intérieur et passer entre deux cellules intérieures déclenche un checkpoint après transition ; extérieur→extérieur seul ne déclenche pas ce mécanisme. |
| R-05 | Dehors, un checkpoint périodique optionnel toutes les N minutes réelles hors combat ; N = 1–30, 5 par défaut. Un checkpoint réussi réinitialise le timer. Le timer désactivé n'affecte pas les autres déclencheurs. |
| R-06 | Aucun déplacement de marqueur quand le joueur est à Health <= 0 ; vérifier que ce garde-fou correspond aux états de bleedout réels de BCBS. Ne pas modifier le respawn BCBS lui-même. |
| R-07 | Le MCM SkyUI présente les trois réglages définis (timer, intervalle, notifications), défauts 1/5/1, slider désactivé quand timer OFF, persistance locale ; messages normaux facultatifs, erreurs visibles. Pas de MCM Helper. |
| R-08 | Un seul DLL cible 1.6.1170 et 1.7.x (1.7.99 et 1.7.104 identifiées), avec SKSE et Address Library propres à chaque runtime. 1.5.97 et VR hors périmètre. Compiler ne suffit pas à valider les runtimes. |
| R-09 | Le marqueur est résolu via Game.GetFormFromFile(0x000001, "PartyBleedoutCheck.esp") ; ESP local et globals canoniques. Un marqueur manquant est signalé, pas silencieusement remplacé. |
| R-10 | Installation par gestionnaire de mods, même version sur chaque client ; préserver les saves autant que possible, sans garantir de migration ou désinstallation non testée. |
| R-11 | Le script de release produit exactement ESP + deux PEX + DLL sous les bons chemins, version cohérente, sans artefacts tiers de développement ; notices de licence à examiner avant redistribution. |
| R-12 | Journalisation native exploitable (runtime, init, signal de save, échecs), log local. L'absence d'Address Library doit être diagnostiquable ; aucun succès runtime ne doit être inventé. |
| R-13 | Versionnement, publication Git et mémoire persistante conformes à AGENTS ; ne pas casser les fonctionnalités pour changer la documentation. |
| R-14 | Pas de dépendance réseau, de stockage externe ni de hook arbitraire ajouté. Polling prévu à environ 1 s, pas de mesure de performance disponible ; toute optimisation doit préserver les checkpoints. |

Les cas limites (downed pendant Wait, save suivie d'autosave de transition, changement de monde, chargement d'ancienne save, combat long, valeurs globals manquantes, version de BCBS différente) sont explicitement à tester. Aucun SLA de performance ni support de toutes les variantes Skyrim 1.7 futures n'est promis.
