# AGENTS.md — BodyHairSliders

Ce fichier est le point d'entrée obligatoire de tout agent de développement travaillant sur BodyHairSliders.

## Projet

BodyHairSliders est un plugin SKSE pour Skyrim Special Edition / Anniversary Edition. Il expose dans l'onglet Hair de RaceMenu des sliders unifiés pilotant des overlays de pilosité fournis par des mods tiers. Le dépôt ne redistribue pas les textures des fournisseurs.

Branche de développement unifiée actuelle : dev/unified-runtime-support.
Version de dépôt après la restructuration documentaire : 0.11.0.
La base fonctionnelle correspond aux changements 0.10.5 et reste à revalider en jeu.

## Lecture obligatoire au début d'une session

Avant toute modification :

1. Lire ce fichier.
2. Lire [docs/STATUS.md](docs/STATUS.md).
3. Lire [docs/HANDOVER.md](docs/HANDOVER.md).
4. Consulter [docs/INDEX.md](docs/INDEX.md).
5. Lire les sections pertinentes de [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md), [docs/DECISIONS.md](docs/DECISIONS.md), [docs/KNOWN_ISSUES.md](docs/KNOWN_ISSUES.md) et [docs/REQUIREMENTS.md](docs/REQUIREMENTS.md).
6. Vérifier l'état Git local avec git status --short et la branche active.
7. Préserver toute modification locale existante.
8. Examiner les décisions déjà prises avant de modifier le code.

## Règles impératives

- Ne jamais réécrire l'historique Git et ne jamais faire de force-push.
- Ne jamais merger dev/unified-runtime-support vers main sans autorisation explicite de l'utilisateur.
- Ne pas supprimer, déplacer ou renommer un fichier source sans justification technique claire.
- Ne pas publier de secrets, jetons, fichiers d'authentification, données personnelles ou contenu brut de .codex.
- Ne jamais installer ou empaqueter compiler_stubs/NiOverride.psc ou compiler_stubs/RaceMenuBase.psc dans Skyrim.
- Ne jamais caster une interface SKEE v1 vers les wrappers C++ SKEE v2.
- Ne pas réintroduire l'initialisation SKEE pendant le chargement normal d'une sauvegarde.
- Ne pas réintroduire ActorUpdateManager::Flush(), AddOverlayUpdate() ou AddNodeOverrideUpdate() dans le chemin normal des sliders sans nouvelle preuve technique et validation ciblée.
- Ne pas prétendre qu'un test est réussi sans résultat réellement observé.
- Ne pas traiter une hypothèse comme un fait. Employer les statuts confirmé, hypothèse, proposition, obsolète ou à vérifier.
- Les changements demandés doivent être publiés sur le dépôt et la branche correspondant au projet. La branche main reste protégée par la règle d'autorisation explicite ci-dessus.

## Versionnement

Convention utilisateur permanente :

- correctif de bug ou petit ajout fonctionnel : augmenter le dernier nombre ;
- changement structurel conséquent : augmenter le deuxième nombre et remettre le dernier à zéro.

VERSION est la source de vérité pour le numéro de version. Synchroniser au minimum vcpkg.json, README.md, NEXUS.md et les références d'artefact lorsqu'une version change.

## Conventions essentielles

- Documentation de projet : français.
- Identifiants techniques, noms de symboles, logs et messages de commit : conserver la convention anglaise existante.
- C++ : C++23, namespace BHS, style actuel du dépôt.
- Papyrus : préfixer les helpers du frontend par BHS_.
- Providers : régions et locations en minuscules ; préserver la compatibilité des identifiants existants.
- Commits : messages courts, impératifs, descriptifs, en anglais.
- Éviter les modifications sans rapport avec la tâche.

Voir [docs/CONVENTIONS.md](docs/CONVENTIONS.md) pour le détail.

## Compilation

Prérequis et configuration : [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md).

Commande canonique suivie dans le dépôt :

~~~bat
build_release.bat
~~~

Le script exige VCPKG_ROOT et un Skyrim SE disposant du compilateur Papyrus. Il compile le DLL, les deux scripts Papyrus, construit le FOMOD et vérifie les entrées obligatoires.

Aucun test automatisé en jeu n'existe actuellement. Voir [docs/TESTING.md](docs/TESTING.md).

## Pendant le développement

- Respecter les décisions validées dans [docs/DECISIONS.md](docs/DECISIONS.md).
- Préserver les fonctionnalités existantes.
- Éviter les modifications sans rapport avec la demande.
- Documenter toute nouvelle décision importante.
- Consigner les erreurs significatives et leur solution.
- Identifier les risques de régression.
- Mettre à jour la documentation lorsque le comportement évolue.
- Ne pas répéter une approche rejetée sans justification nouvelle.
- Si le code et les spécifications divergent, documenter explicitement la divergence.

## Fin de session

Avant de considérer une tâche comme terminée :

1. Examiner le diff.
2. Exécuter les tests pertinents lorsque l'environnement le permet.
3. Mettre à jour [docs/STATUS.md](docs/STATUS.md).
4. Mettre à jour [docs/HANDOVER.md](docs/HANDOVER.md).
5. Mettre à jour [docs/MEMORY.md](docs/MEMORY.md) si une connaissance durable a été acquise.
6. Mettre à jour [docs/DECISIONS.md](docs/DECISIONS.md) si une décision importante a été prise.
7. Mettre à jour [docs/KNOWN_ISSUES.md](docs/KNOWN_ISSUES.md) si un problème a été identifié ou résolu.
8. Mettre à jour [docs/ROADMAP.md](docs/ROADMAP.md) si les priorités ont changé.
9. Mettre à jour les spécifications et la documentation technique concernées.
10. Mettre à jour [CHANGELOG.md](CHANGELOG.md) lorsque pertinent.
11. Fournir un bilan des modifications et des vérifications réellement effectuées.

La maintenance documentaire fait partie du développement, elle n'est pas facultative.
