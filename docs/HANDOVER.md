# Passation — reprise sans mémoire externe

Tu reprends BCBS Respawn Patch, complément pour Skyrim Together Reborn et Basic Co-op Bleedout System. Lis [AGENTS](../AGENTS.md), [STATUS](STATUS.md), [INDEX](INDEX.md), puis [ARCHITECTURE](ARCHITECTURE.md). Les connaissances historiques sont dans [MEMORY](MEMORY.md) et [DECISIONS](DECISIONS.md). Aucun historique ChatGPT/Codex externe n'est nécessaire pour comprendre le périmètre actuel.

## État de départ

main après la migration universelle (0.3.2 compilée, documentation 0.3.3). Ne pas repartir de l'ancienne branche 0.2.3, ni modifier un script SM Essential Player. L'ESP canonique existe déjà. Le code est volontairement petit : src/main.cpp pour kSaveGame et le global, deux PSC pour alias/MCM. CommonLib fork MIT épinglé, AE seul, triplet statique. Le mainteneur utilise Windows, Vortex, Visual Studio 2026, SkyUI 6 et CK. Les versions et chemins adaptables sont dans DEVELOPMENT.

## Reprise concrète

1. Vérifier Git et préserver les modifications locales. Si checkout à jour, git switch main puis git pull --ff-only ; s'il y a divergence, inspecter avant tout merge/reset.
2. Vérifier VCPKG_ROOT, SKYRIM_DIR, SDK SkyUI, flags et ESP. Lancer .\build_release.bat sur Windows ; noter le SHA, la version, le résultat, les warnings. Aucun build 0.3.3 attesté à ce jour.
3. Vérifier ZIP et DLL ; tester d'abord 1.6.1170 avec SKSE/Address Library correspondants, notamment T-03/04 et MCM/transition/timer. Le précédent succès de 0.2.3 n'établit pas la non-régression du DLL 0.3.x.
4. Le mainteneur n'a pas Skyrim 1.7.104. Demander un test au rapporteur Nexus si le mainteneur le souhaite, en envoyant une bêta explicitement non validée pour ce runtime. Collecter version, log et déplacement effectif du marqueur. Ne pas installer/modifier son Skyrim sans demande.
5. Tester wipe complet sur deux clients, consigner preuve et limites. Contrôler 1.7.99 si disponible. Examiner droits de redistribution/notices avant upload Nexus.
6. Si un bug est reproduit, lire KI correspondant, corriger de façon ciblée, incrémenter version, mettre à jour docs et publier Git dans la branche demandée.

## Points de vigilance

- SaveSerial change sur message natif ; un log seul ne prouve ni mouvement du marqueur ni persistance dans la sauvegarde. Timer et transitions ont leurs propres gardes. Ne pas introduire synchronisation STR du marqueur.
- Ne pas attribuer automatiquement toute erreur 1.7 à V5 ; vérifier Address Library exacte et SKSE. Le loader peut rejeter avant notre log. Éviter de revenir à CommonLib 3.5.3.
- Ne pas réintroduire l'ancien baseline vcpkg (fmt 10 échouait). Warning FetchContent à traiter séparément, C4624 amont à surveiller. Ne pas effacer des hooks privés, fichiers ou historique sans autorisation.
- Publication : conserver code et version cohérents, pas de nouvelle release Nexus, de merge main d'une branche de travail ni de changement licence sans demande.

Informations potentiellement manquantes : état du checkout Windows, mémoire locale Codex, logs bruts antérieurs, runtime/versions exactes de chaque dépendance BCBS/STR, résultats de tests multiplayer, état Nexus actuel, droits des anciennes sources et obligations de notices. Rechercher la preuve adéquate au moment où cela devient nécessaire, jamais la reconstruire fictivement.
