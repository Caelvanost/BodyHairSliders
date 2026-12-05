# Conventions de développement

## Langue

- Documentation de projet : français.
- Noms de classes, fonctions, variables, chemins techniques et API : conserver l'anglais existant.
- Logs runtime : anglais.
- Messages de commit : anglais, courts et descriptifs.

## C++

Le projet compile en C++23.

Conventions observées :

- namespace BHS ;
- types/classes en PascalCase : OverlayManager, RaceMenuIntegration ;
- fonctions/méthodes en PascalCase : EnsureInitialized, GetStylesForRegion ;
- membres privés avec suffixe underscore lorsque pertinent : initialized_, backend_ ;
- variables locales en camelCase ;
- constantes locales préfixées k lorsqu'elles sont constexpr ;
- helpers internes dans namespace anonyme.

Préserver le style du fichier modifié plutôt que reformater globalement.

## Papyrus

- Script natif : BodyHairSliders.psc.
- Frontend RaceMenu : BodyHairSlidersRaceMenu.psc.
- Helpers propres au frontend : préfixe BHS_.
- Éviter les dépendances à des membres RaceMenuBase non présents dans le stub compile-only ou les versions historiques ciblées.
- Ne jamais empaqueter les scripts compiler_stubs.

## Providers JSON

- IDs stables et uniques.
- region et location en minuscules.
- Valeurs connues de location : body, hand/hands, feet/foot, face si un futur provider l'exige.
- Sex : male, female ou any.
- Préférer des scanRules déterministes ; les fichiers sont triés avant création des styles.
- Ne pas renommer un provider existant sans migration documentée.

## Gestion des erreurs

- Échec de configuration critique : log error et retour propre.
- Provider/entrée optionnelle invalide : warn ou error ciblé sans faire tomber le plugin entier si possible.
- Toujours logguer suffisamment provider, region, node et texture pour diagnostiquer un overlay.

## Journalisation

Fichier runtime :

Documents/My Games/Skyrim Special Edition/SKSE/BodyHairSliders.log

Les logs doivent rester exploitables pour les tests A/B. Ne pas logguer de données personnelles ou de chemins secrets.

## Versionnement

Convention utilisateur :

- petit ajout fonctionnel ou bugfix : incrémenter le dernier nombre ;
- changement structurel conséquent : incrémenter le deuxième nombre et remettre le dernier à zéro.

VERSION est la source primaire.

Lors d'un bump, vérifier :

- VERSION ;
- vcpkg.json ;
- README.md ;
- NEXUS.md ;
- CHANGELOG.md ;
- docs/STATUS.md ;
- noms d'artefacts documentés.

## Git

- Ne jamais force-push.
- Ne jamais réécrire l'historique.
- Ne jamais merger dev/unified-runtime-support vers main sans autorisation explicite.
- Préserver les modifications locales.
- Commits petits et cohérents lorsqu'une tâche s'y prête.
- Pour une restructuration documentaire transversale, un commit atomique unique est acceptable.
- Examiner le diff avant publication.

## Documentation

Éviter de recopier la même information complète dans plusieurs fichiers :

- état présent -> STATUS ;
- contexte historique implicite -> MEMORY ;
- choix -> DECISIONS ;
- bugs -> KNOWN_ISSUES ;
- comportement attendu -> REQUIREMENTS ;
- prochaines étapes -> ROADMAP/HANDOVER.

Utiliser des liens relatifs.

## Maintenabilité

- Ne pas refactorer pendant un debug critique sans besoin direct.
- Préférer un changement minimal avec scénario de validation clair.
- Conserver les branches de compatibilité tant que leurs enseignements sont utiles.
- Toute nouvelle API SKEE déclarée localement doit être vérifiée contre la vraie interface avant utilisation.
