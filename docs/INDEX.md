# Index de la documentation

Ce répertoire constitue la mémoire durable de BodyHairSliders. Un nouvel agent doit pouvoir reprendre le projet sans accès aux anciennes conversations.

| Fichier | Rôle | Quand le consulter |
| --- | --- | --- |
| [../AGENTS.md](../AGENTS.md) | Règles opérationnelles obligatoires pour les agents | Au début de chaque session |
| [MEMORY.md](MEMORY.md) | Connaissances historiques et implicites durables | Pour comprendre pourquoi le projet est dans son état actuel |
| [ARCHITECTURE.md](ARCHITECTURE.md) | Architecture technique, modules, flux et persistance | Avant de modifier le code ou les interfaces |
| [DECISIONS.md](DECISIONS.md) | Registre des décisions techniques et fonctionnelles | Avant de remettre en cause une approche existante |
| [ROADMAP.md](ROADMAP.md) | Priorités, demandes explicites et suggestions | Pour planifier la suite |
| [STATUS.md](STATUS.md) | État exact de la branche et des validations connues | Au début et à la fin de chaque session |
| [KNOWN_ISSUES.md](KNOWN_ISSUES.md) | Incidents connus, résolus ou ouverts | Pour le debug et la non-régression |
| [REQUIREMENTS.md](REQUIREMENTS.md) | Exigences fonctionnelles et techniques traçables | Avant toute évolution fonctionnelle |
| [CONVENTIONS.md](CONVENTIONS.md) | Style, versionnement, Git et documentation | Avant de coder ou publier |
| [DEVELOPMENT.md](DEVELOPMENT.md) | Installation, compilation, debug et packaging | Pour mettre en place un environnement |
| [TESTING.md](TESTING.md) | Stratégie et scénarios de validation | Avant une release ou après une correction |
| [HANDOVER.md](HANDOVER.md) | Passation immédiate sans mémoire préalable | Pour reprendre le travail en cours |
| [../CHANGELOG.md](../CHANGELOG.md) | Historique reconstitué des changements significatifs | Pour comprendre les versions |
| [../NEXUS.md](../NEXUS.md) | Brouillon de publication Nexus Mods | Lors de la préparation d'une publication |

## Hiérarchie de fiabilité

1. Le code et les fichiers suivis par Git décrivent le comportement actuellement implémenté.
2. Les résultats de tests explicitement consignés décrivent ce qui a réellement été observé.
3. [REQUIREMENTS.md](REQUIREMENTS.md) décrit le comportement attendu, même lorsqu'il n'est pas encore atteint.
4. [MEMORY.md](MEMORY.md) et [DECISIONS.md](DECISIONS.md) conservent les connaissances historiques récupérées.
5. Les hypothèses et propositions sont toujours étiquetées comme telles.

En cas de contradiction, la contradiction doit être conservée dans [STATUS.md](STATUS.md) ou [KNOWN_ISSUES.md](KNOWN_ISSUES.md) jusqu'à résolution.
