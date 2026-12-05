# Stratégie de test

## Principe

Le projet ne possède actuellement ni tests unitaires ni CI de runtime. Ne jamais présenter comme réussi un test qui n'a pas été exécuté.

La validation se divise en :

1. build et packaging ;
2. tests manuels RaceMenu ;
3. tests de non-régression de chargement de sauvegarde ;
4. tests de compatibilité par runtime.

## Vérifications automatisées existantes

build_release.bat vérifie que :

- CMake configure et compile le DLL ;
- BodyHairSliders.pex est généré ;
- BodyHairSlidersRaceMenu.pex est généré ;
- package/BodyHairSliders.esp existe.

build_fomod.ps1 vérifie :

- config core présente ;
- neuf JSON providers présents ;
- skee64_custom.ini présent ;
- ModuleConfig.xml et info.xml valides ;
- création du ZIP ;
- présence d'une liste d'entrées obligatoires dans l'archive.

Ces vérifications ne prouvent pas le bon fonctionnement en jeu.

## Matrice de compatibilité à maintenir

| Runtime | Backend attendu | État connu |
| --- | --- | --- |
| Skyrim 1.5.97 | legacy-papyrus SKEE v1 | ligne compat testée avec succès historiquement |
| Skyrim 1.6.640 + RM 0.4.19.14 | legacy-papyrus observé v1/v1/v1 | branche dédiée testée durant le développement ; revalidation unifiée souhaitable |
| Skyrim 1.6.1170 | modern SKEE v2+ | cible principale actuelle ; corrections 0.10.5 à valider |

## Résultats historiques importants

### Initialisation différée 0.10.3

Observé :

- la sauvegarde qui crashait en 0.10.2 a chargé ;
- sans ouvrir RaceMenu, aucun échange SKEE n'était loggé ;
- RaceMenu a ensuite été ouvert sans crash ;
- avec Extended Overlay Slots, les overlays définis auparavant ont été récupérés.

### Slots étendus

Observé :

- sans slots étendus, RaceMenu pouvait retourner No free RaceMenu body overlay slot ;
- retirer les slots étendus n'empêchait pas le crash de l'ancien 0.10.2 ;
- ils sont donc un outil de capacité, pas une correction du crash.

### 0.10.4

Observé après build :

- Full Body Hair ne fonctionnait que lorsqu'un autre slider Body était réglé à 0 ;
- Body Hair Color ne modifiait visuellement que le pubis.

### 0.10.5

Deux builds ont été interrompus par des erreurs Papyrus :

1. SetSliderParameters absent ;
2. _targetMenu et _targetRoot absents.

Le commit 5154da1 corrige le second problème. Aucun résultat de build ultérieur n'était disponible lors de la restructuration documentaire.

## Scénario de validation immédiat

### T-001 — Build complet

- Synchroniser la branche.
- Exécuter build_release.bat.
- Résultat attendu : cinq étapes réussies et ZIP BodyHairSliders-v0.11.0-FOMOD.zip.
- Statut : non exécuté après restructuration.

### T-002 — Chargement sans RaceMenu

- Installer le build avec le même environnement de test 1.6.1170.
- Charger la sauvegarde historiquement problématique.
- Ne pas ouvrir RaceMenu.
- Vérifier l'absence de CTD et l'absence d'initialisation SKEE BodyHairSliders avant usage.
- Statut : ancien scénario 0.10.3 réussi ; à revalider.

### T-003 — Ouverture RaceMenu

- Ouvrir showracemenu.
- Aller dans Hair.
- Vérifier backend modern et absence de crash.

### T-004 — Persistance

- Vérifier que les sliders récupèrent les overlays précédemment définis.
- Fermer puis rouvrir RaceMenu.
- Vérifier les mêmes valeurs.

### T-005 — Full Body Hair

- Partir avec plusieurs régions actives.
- Sélectionner Full Body Hair.
- Vérifier que les régions conflictuelles passent à 0 et que le full-body est visible.
- Sélectionner Chest ou Arms.
- Vérifier que Full Body passe à 0 et que la région est visible.

### T-006 — Couleur

Tester Match Hair puis plusieurs presets.

Vérifier au minimum :

- pubic ;
- chest/stomach/back ;
- arms ;
- hands ;
- legs ;
- feet ;
- fullbody lorsqu'il est actif.

Le log moderne doit montrer une valeur argb cohérente et refresh=targeted-node.

### T-007 — None / Shaved

Pour Body, Hands et Feet :

- appliquer un style ;
- passer à 0 ;
- vérifier disparition immédiate ;
- fermer/réouvrir RaceMenu ;
- vérifier que le style n'est pas redétecté.

### T-008 — Visage

- bouger rapidement plusieurs sliders pendant 1 à 2 minutes ;
- comparer le visage avant/après ;
- rouvrir RaceMenu ;
- confirmer l'absence de déformation cumulative.

### T-009 — Capacité

Tester une installation sans Extended Overlay Slots et une avec 20/10/10. Le comportement attendu sans capacité suffisante est un log clair, pas un crash.

## Checklist avant publication

- build complet réussi ;
- aucun crash save-load ;
- ouverture/fermeture RaceMenu stable ;
- Full Body validé ;
- couleur validée sur plusieurs locations ;
- None validé ;
- persistance validée ;
- déformation du visage non reproduite ;
- logs propres sans error inattendu ;
- documentation et NEXUS synchronisés ;
- compatibilité legacy revalidée si la release prétend la garantir.
