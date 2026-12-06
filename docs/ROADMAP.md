# Feuille de route

## Priorité immédiate (demandes et validations existantes)

| Priorité | Tâche | Critère de fin / dépendance |
|---|---|---|
| P0 | Valider 0.3.x sur Skyrim 1.6.1170 | T-01 à T-08 pertinents, logs runtime et preuve de checkpoint. La dernière compilation confirmée est 0.3.2. |
| P0 | Valider 1.7.104 avec le même DLL | Dépend de P0 et d'un testeur disposant du runtime ; le rapporteur Nexus est un candidat, aucune prise de contact confirmée. T-03/04 puis tests fonctionnels. |
| P1 | Valider 1.7.99 si environnement disponible | Même procédure ; ne pas extrapoler à des versions futures. |
| P1 | Wipe multijoueur et non-régression | T-09 à T-11 ; checkpoints distincts, reprise normale, sauvegardes et réglages persistants. |
| P1 | Préparer bêta Nexus | Une fois les contrôles locaux faits, publier uniquement sur demande ; indiquer statut non testé de 1.7.x si nécessaire, vérifier licences et dépendances. |

## Propositions techniques (non demandées comme implémentation immédiate)

- P1 : traiter l'hygiène de redistribution (KI-012), notices, vérifier ESP dans SSEEdit (KI-016). Pas de changement de licence sans décision utilisateur.
- P2 : moderniser FetchContent (KI-006), sélectionner baseline vcpkg récent testé et documenter SHA (KI-010), améliorer fiabilité du batch (KI-011).
- P2 : automatiser vérification versions, structure ZIP et exports DLL (tests statiques/CI Windows ; Papyrus SDK et CK locaux peuvent limiter CI complète).
- P2 : reproduire les doubles notifications et la persistance des saves (KI-008/009), concevoir dédup seulement si nécessaire ; ne pas modifier timer/guards arbitrairement.
- P3 : profiler longues sessions et améliorer diagnostics sur absence de dépendances (KI-015).

## Hors périmètre / reporté

Support SE 1.5.97/VR, synchronisation des checkpoints réseau, remplacement de la logique bleedout, redistribution de scripts tiers : non retenus. Deux DLL distincts : non retenus pour la migration actuelle. Refonte de l'architecture logicielle : aucune nécessité identifiée. Le passage à une release stable exige les preuves définies dans TESTING, pas seulement la date ou le nombre de téléchargements.
