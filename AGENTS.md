# Instructions permanentes — BCBS Respawn Patch

Ce dépôt contient un complément autonome à Basic Co-op Bleedout System (BCBS) pour Skyrim Together Reborn. Il déplace le marqueur de rappel local de BCBS, sans remplacer sa logique de défaite. La documentation versionnée est la mémoire de référence : aucune mémoire ChatGPT/Codex n'est nécessaire pour reprendre le projet.

## Début de session (obligatoire)

1. Lire ce fichier, puis [STATUS](docs/STATUS.md), [HANDOVER](docs/HANDOVER.md) et [INDEX](docs/INDEX.md).
2. Lire les sections pertinentes des exigences, décisions, architecture et problèmes connus.
3. Vérifier `git status --short --branch`, la branche, le diff local (staged et unstaged), les commits récents et, si possible, les refs distantes. Ne pas écraser les travaux locaux. Si seul GitHub est accessible, signaler que le checkout local est inconnu.
4. Identifier les contraintes, les critères de validation et les risques de régression avant toute modification.

## Règles impératives

- Préserver les fonctionnalités, les modifications existantes et l'organisation technique sauf nécessité justifiée. Faire des changements ciblés.
- Ne pas réintroduire de scripts de SM Essential Player SE, ni synchroniser les marqueurs entre clients. BCBS demeure responsable de la défaite et de la récupération.
- L'ESP canonique est `Source/Plugin/BCBSRespawnPatch.esp` ; ne jamais substituer silencieusement l'ESP du dossier Data.
- Maintenir un seul DLL pour les cibles AE 1.6.1170 et 1.7.x ; ne pas revendiquer des runtimes non testés. Ne pas remplacer la CommonLib épinglée sans analyser API, ABI, licence et compatibilité.
- Version canonique : `VERSION`. Incrémenter le troisième nombre pour un correctif/ajout mineur ou une maintenance ; le deuxième pour un changement structurel conséquent, avec remise à zéro du troisième. Synchroniser README et vcpkg.json. CMake et le ZIP lisent VERSION.
- L'utilisateur demande de publier les modifications sur le dépôt GitHub correspondant (autorisation permanente de commit/push pour les tâches demandées). Utiliser la branche explicitement demandée ; sinon vérifier la branche de travail. Ne pas fusionner une branche de développement vers main sans demande explicite. Aucun push forcé, réécriture d'historique, suppression de branche ou publication Nexus sans autorisation.
- Ne jamais versionner secrets, logs privés, authentification, caches, artefacts de compilation ou mémoire brute de Codex. Vérifier les licences avant redistribution.
- Conserver les identifiants techniques et les textes UI/logs en anglais ; documentation interne en français. README/changelog en anglais (convention existante). Ne jamais inventer un résultat ou masquer une contradiction.

## Développement et validation

Suivre [DEVELOPMENT](docs/DEVELOPMENT.md) et [TESTING](docs/TESTING.md). Sous Windows, à la racine :

```powershell
git status --short --branch
.\build_release.bat
git diff --check
```

Configurer au préalable VCPKG_ROOT, Skyrim/Creation Kit et les sources Papyrus/SkyUI. Le build produit `dist/BCBS-Respawn-Patch-v<VERSION>.zip` (staging package/). Ne pas annoncer un build ou un test réussi sans l'avoir exécuté ou disposer d'une preuve explicitement identifiée. Aucun test automatisé n'est actuellement versionné.

## Fin de session (obligatoire)

1. Revoir le diff, les fichiers et les liens ; exécuter les validations pertinentes quand l'environnement le permet.
2. Actualiser STATUS et HANDOVER ; compléter MEMORY pour les connaissances durables, DECISIONS pour les choix importants (garder l'historique), KNOWN_ISSUES pour les problèmes et solutions, ROADMAP pour les priorités, REQUIREMENTS/ARCHITECTURE/DEVELOPMENT/TESTING pour les changements concernés.
3. Mettre à jour CHANGELOG et la version selon la règle ci-dessus. Publier les changements autorisés sans écraser d'autres travaux.
4. Rapporter les changements, preuves de test, limites, risques et prochaines actions. Séparer faits, hypothèses et propositions ; ne jamais transformer un test prévu en test réussi.
