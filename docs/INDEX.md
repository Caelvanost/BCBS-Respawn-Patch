# Index de la documentation

Entrée obligatoire : [AGENTS.md](../AGENTS.md). Présentation publique : [README](../README.md). Historique : [CHANGELOG](../CHANGELOG.md). Les documents internes sont en français ; les symboles et chaînes du logiciel restent en anglais.

| Document | Rôle / quand le lire |
|---|---|
| [STATUS](STATUS.md) | État, version, validations et blocages ; au début de chaque session. |
| [HANDOVER](HANDOVER.md) | Reprise opérationnelle, ordre des actions et précautions ; au début de chaque session. |
| [MEMORY](MEMORY.md) | Connaissances durables, historique et leçons non évidentes ; pour comprendre le contexte. |
| [ARCHITECTURE](ARCHITECTURE.md) | Composants, données, API et cycle de vie ; avant modification technique. |
| [DECISIONS](DECISIONS.md) | ADR historiques et actuels ; avant de remettre un choix en cause. |
| [ROADMAP](ROADMAP.md) | Priorités, tâches et critères de fin ; avant de planifier. |
| [KNOWN_ISSUES](KNOWN_ISSUES.md) | Régressions, diagnostics et risques ; avant correction et publication. |
| [REQUIREMENTS](REQUIREMENTS.md) | Comportement attendu et critères d'acceptation ; avant développement/test. |
| [CONVENTIONS](CONVENTIONS.md) | Style, Git, versions et fiabilité ; avant toute contribution. |
| [DEVELOPMENT](DEVELOPMENT.md) | Environnement Windows, build, CK, packaging et diagnostic. |
| [TESTING](TESTING.md) | Matrice des preuves et procédures de validation ; avant de déclarer compatible. |
| [AUDIT](AUDIT.md) | Photographie du dépôt avant la restructuration, provenance et limites de l'audit. |
| [PLUGIN_SETUP](../Source/Plugin/PLUGIN_SETUP.md) | Référence détaillée pour l'ESP, globals, quête, propriétés et compilation Papyrus. |

## Règle de lecture

Le code et le binaire décrivent ce qui est livré ; REQUIREMENTS décrit le comportement voulu ; TESTING indique ce qui a réellement été vérifié. En cas d'écart, documenter l'écart, ne pas le résoudre silencieusement. Ne pas copier le même détail dans chaque document ; maintenir des renvois relatifs. Les sources historiques sont identifiées par commit, log ou échange rapporté, sans dépendance à une mémoire externe.
