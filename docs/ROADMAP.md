# Feuille de route

Les éléments marqués Demande utilisateur proviennent d'une demande explicite. Les éléments marqués Suggestion sont des améliorations proposées et non des engagements.

## Priorité immédiate

### R-001 — Valider le build 0.10.5 / 0.11.0

- Type : nécessaire avant publication
- État : à faire
- Contexte : les deux derniers échecs de compilation Papyrus ont été corrigés dans le dépôt, le dernier par le commit 5154da1.
- Critère : build_release.bat termine les cinq étapes et produit le ZIP vérifié.
- Dépendance : aucune.

### R-002 — Revalider le chargement de sauvegarde sur 1.6.1170

- Type : non-régression
- État : à faire
- Critère : charger la sauvegarde historiquement problématique sans crash avant ouverture de RaceMenu, puis ouvrir RaceMenu sans crash.

### R-003 — Valider Full Body Hair

- Type : Demande utilisateur / bug
- État : correctif implémenté, test à faire
- Scénario : Full Body -> régional -> Full Body.
- Critère : le full-body apparaît sans nécessiter manuellement la mise à zéro d'un autre slider ; les sliders exclusifs sont visuellement synchronisés.

### R-004 — Valider Body Hair Color sur tous les overlays

- Type : Demande utilisateur / bug
- État : correctif ARGB implémenté, test à faire
- Critère : la couleur modifie pubic, torso, arms, hands, legs, feet et autres régions actives compatibles, pas seulement le pubis.

## Court terme

### R-005 — Ajouter un aperçu couleur natif

- Type : Demande utilisateur
- État : à concevoir
- Besoin : afficher à côté de Body Hair Color un losange/swatch semblable aux contrôles couleur natifs de RaceMenu.
- Contrainte : ne pas bricoler un faux aperçu avec AddSlider si RaceMenu fournit un mécanisme dédié ; étudier le flux Scaleform/tint natif.
- Critère : le swatch reflète immédiatement Match Hair ou le preset choisi.

### R-006 — Revalider le bug de déformation du visage

- Type : bug historique
- État : à vérifier
- Critère : déplacer rapidement plusieurs sliders modernes sans déformation cumulative du visage ; fermer/réouvrir RaceMenu et comparer.

### R-007 — Préparer la publication Nexus suivante

- Type : Demande implicite récurrente
- État : bloqué par R-001 à R-006
- Critère : checklist TESTING complète et NEXUS.md cohérent avec la version réellement validée.

## Moyen terme

### R-008 — Retester la matrice de compatibilité

- Type : non-régression
- État : à planifier
- Cibles :
  - Skyrim 1.5.97 / legacy SKEE v1 ;
  - Skyrim 1.6.640 / RaceMenu 0.4.19.14 observé en v1 ;
  - Skyrim 1.6.1170 / SKEE v2.
- Critère : build, ouverture RaceMenu, application/clear, recoloration, persistance.

### R-009 — Automatiser les validations statiques des providers

- Type : Suggestion
- État : non commencé
- Idée : validation JSON/schema, unicité des IDs, région/location autorisées, cohérence FOMOD/build_fomod.

### R-010 — Ajouter une CI de compilation lorsque l'environnement le permet

- Type : Suggestion
- État : non commencé
- Limite : la compilation Papyrus dépend actuellement d'une installation Skyrim locale et de sources RaceMenu/vanilla.

### R-011 — Réduire les duplications utilitaires C++

- Type : Suggestion
- État : non commencé
- Cibles : NormalizeTexturePath, MakeNodeName, ToOverlayLocation et helpers de capture actuellement dupliqués entre OverlayManager et OverlayState.
- Précaution : aucune refactorisation avant stabilisation des bugs 0.10.5.

## Long terme

### R-012 — Merge de la ligne unifiée vers main

- Type : action contrôlée
- État : interdit sans autorisation explicite
- Précondition : compatibilité et publication validées.
- Règle : ne pas effectuer ce merge automatiquement.

## Éléments abandonnés ou remplacés

- Initialisation SKEE à DataLoaded : remplacée par initialisation différée.
- Refresh global ActorUpdateManager à chaque slider : abandonné.
- Wrapper C++ unique pour ABI SKEE v1/v2 : abandonné.
