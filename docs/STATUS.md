# État actuel — 2026-12-06

- Version de dépôt après maintenance documentaire : **0.3.3**. Dernière build réellement confirmée : **0.3.2** (log utilisateur, ZIP produit). Aucun changement du code de jeu/ESP en 0.3.3, aucun nouveau build/test revendiqué.
- Branche de référence : main ; état avant maintenance au commit 6de370ff3f0c4ab1434eaa5c5840f616f45cda52. L'ancienne branche agent/universal-runtime-1.7 a été intégrée à main ; agent/standalone-checkpoints conserve l'historique 0.2.3.
- Fonctionnalités présentes : alias autonome, save bridge, timer extérieur configurable, transitions, notifications, MCM, garde Health, ESP canonique, build automatisé et DLL AE avec support V5 déclaré.
- Validation : 0.2.3 initialement fonctionnelle selon utilisateur et log de cinq événements ; 0.3.2 build complet réussi (DLL, deux PEX, ZIP), warnings CMake/CommonLib. **Aucune preuve de test en jeu de 0.3.x sur 1.6.1170, 1.7.99 ou 1.7.104.** L'utilisateur n'a pas 1.7.104 installé.
- Nexus : bêta 0.2.3 et commentaire d'incompatibilité 1.7.104 rapportés. Publication 0.3.x et état exact des fichiers Nexus non vérifiés.
- Dette : FetchContent déprécié, ports vcpkg non épinglés, warnings C4624 amont, risque de dédup/persistance et absence de tests automatisés. Voir KNOWN_ISSUES.
- Blocages : pas de runtime 1.7.104 local, pas de logs de validation universelle, droits/notices à clarifier avant redistribution, aucun accès au checkout local/Codex. Aucun build supplémentaire exécuté pendant la restructuration.

**Prochaine action** : suivre [HANDOVER](HANDOVER.md) pour repartir de main, build 0.3.3 si souhaité, tester d'abord 1.6.1170 puis faire tester le même ZIP sur 1.7.104. Mettre à jour [TESTING](TESTING.md) avec preuves. Ne pas fusionner de futures branches ou publier Nexus sans accord. Mettre à jour ce fichier à chaque session.
