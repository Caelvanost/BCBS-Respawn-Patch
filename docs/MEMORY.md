# Mémoire persistante

## Origine et intention

Le projet cherche à rendre les wipes Skyrim Together moins frustrants en faisant revenir chaque client au dernier checkpoint local utile, sans modifier la logique de BCBS. Initialement, le patch modifiait `aaaessentialplayerscript.psc` de SM Essential Player SE. Le refactor d'août 2026 (`273bd393`) l'a remplacé par un alias autonome pour éviter conflits de scripts et redistribution de code tiers. BCBS conserve ses propres prérequis, y compris SM Essential Player si sa version l'exige. Ne pas confondre indépendance de notre implémentation et indépendance de BCBS.

Le joueur peut configurer des checkpoints périodiques extérieurs sans désactiver ceux des saves/transitions. Les clients n'ont pas de marqueur partagé et leurs intervalles peuvent différer. Le point est déplacé vers le joueur local, pas l'inverse ; la téléportation de récupération est effectuée par BCBS. Il n'y a pas de serveur, protocole réseau, synchronisation ou fichier de configuration externe ajouté par ce patch.

## Savoir-faire acquis

- Le raccourci F5 historique a été remplacé par le message SKSE `kSaveGame`, pour ne pas dépendre de la touche de quicksave. Le global float fait le pont ; les types de sauvegarde sont à valider séparément. Ne pas prétendre que le log natif démontre le déplacement réel du marqueur.
- Le joueur a créé l'ESP dans Creation Kit puis l'a ajouté à Git (`92d4a5fa`). Les propriétés héritées de SkyUI ont nécessité des sources/PEX compatibles ; `ModName` a été renseigné dans CK et le script le définit aussi dans `OnConfigInit`. Pages était laissé vide. Les PEX SkyUI extraits de la BSA ne doivent pas être intégrés au ZIP du patch.
- Le développeur utilise SkyUI 6 Community Update (doodlum/SkyUI-Community). L'absence de `SKI_ConfigManager.psc` provoquait des erreurs de liaison sur `_configManager`, `OnConfigManagerReset`, `OnConfigManagerReady`. Ajouter les sources de la même version et les PEX CK nécessaires a permis de compiler. Voir DEVELOPMENT et KI-002.
- Les drapeaux Papyrus résident dans `Data/Source/Scripts/TESV_Papyrus_Flags.flg`, et non à la racine du jeu dans l'environnement observé (0.2.2).
- L'ancien générateur CommonLib produisait un littéral `sv` non résolu avec MSVC 19.51 ; le PCH l'exposait en 0.2.3. La génération n'est plus utilisée en 0.3.x ; ne pas réintroduire le correctif historique sans nécessité.
- Un utilisateur Nexus a signalé `REL/Relocate.h(1104): failed to open adress library file` sur 1.7.104. C'est l'origine de la migration 0.3.x vers CommonLib MIT de Zzyxz : support V5, runtime AE, DLL unique. Une Address Library manquante ou mal installée reste une autre cause possible ; le commentaire seul ne prouve pas le format exact du fichier. Ne pas annoncer la compatibilité effective sans test.
- Le baseline vcpkg ancien forçait fmt 10.0.0 et spdlog 1.12.0. Le build fmt échouait ; le log interne fmt n'a pas été fourni. Le retrait du baseline en 0.3.2 a résolu le build avec fmt 12.2.0/spdlog 1.17.0. Conserver cette leçon et l'objectif de reproductibilité.
- Les warnings CMake FetchContent_Populate et C4624 de SkyrimVM.h ont été observés sur la compilation 0.3.2 ; ne pas les masquer globalement. Aucune erreur ni warning Papyrus observé.
- Entire/Codex : les métadonnées suivies ont été retirées ; des hooks locaux Entire pouvaient rester actifs après un merge. Inspecter uniquement les hooks concernés avant action ; ne pas supprimer des hooks utilisateur sans justification/autorisation. Un ancien merge incomplet se concluait par `git commit --no-edit` après résolution, pas par un commit partiel.

## Préférences permanentes et limites

Le mainteneur souhaite des réponses en français, des changements directement publiés dans le repo correspondant, une incrémentation de version systématique et un package final dans dist/ avec staging package/. Une nouvelle branche est privilégiée pour une migration conséquente lorsque demandée, sans merge implicite. Ne pas reposer une question déjà résolue (notamment l'ESP est déjà présent). Le README public et les textes Nexus sont anglais. Les documents versionnés remplacent la mémoire d'agent, pas les preuves de test.

L'utilisateur a rapporté une bêta fonctionnelle 0.2.3 et transmis un log natif montrant plusieurs événements ; aucune validation 1.7.104 locale n'est disponible. Le build 0.3.2 a réussi, mais il n'y a pas de preuve explicite d'un test en jeu de cette version sur 1.6.1170. Une bêta universelle pourrait être proposée au rapporteur Nexus après non-régression locale. Aucun résultat de test communauté ni publication 0.3.x confirmé dans les sources accessibles.

Voir [DECISIONS](DECISIONS.md) pour les choix et alternatives, [KNOWN_ISSUES](KNOWN_ISSUES.md) pour les diagnostics, [TESTING](TESTING.md) pour les preuves. Historique reconstruit uniquement depuis échanges disponibles et Git ; les dates de conversation non vérifiables ne sont pas inventées.
