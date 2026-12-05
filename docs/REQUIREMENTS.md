# Exigences fonctionnelles et techniques

Les identifiants servent à relier exigences, tests et décisions.

## Fonctionnel

### FR-001 — Interface RaceMenu unifiée

BodyHairSliders doit exposer les overlays compatibles dans l'onglet Hair natif de RaceMenu.

Critère : les sliders apparaissent uniquement pour les régions disposant de styles détectés.

### FR-002 — None / Shaved

Chaque région doit accepter la valeur 0 comme None / Shaved et retirer visuellement l'overlay BodyHairSliders correspondant.

### FR-003 — Détection de l'état existant

Lors de l'ouverture de RaceMenu, un overlay compatible déjà présent sur le joueur doit être détecté et le slider correspondant doit refléter ce style.

### FR-004 — Couleur de pilosité

Body Hair Color doit proposer Match Hair et les presets internes. Le changement doit affecter toutes les régions BodyHairSliders actives et compatibles, pas uniquement le pubis.

Critère : validation sur Body, Hands et Feet avec au moins HIMBO et un provider pubic.

### FR-005 — Aperçu visuel de couleur

Demande utilisateur explicite : Body Hair Color doit afficher un losange/swatch donnant un aperçu de la couleur, dans l'esprit des contrôles couleur natifs de RaceMenu.

État : non implémenté.

### FR-006 — Full Body Hair

Full Body Hair doit produire un changement visible sans exiger une mise à zéro manuelle d'un autre slider.

L'implémentation actuelle choisit l'exclusivité avec armpits/chest/stomach/back/arms/legs/butt pour éviter la superposition conflictuelle. Ce choix reste à valider en jeu.

### FR-007 — Assets tiers

BodyHairSliders ne doit pas redistribuer les textures ou meshes des providers. Les mods originaux restent requis.

### FR-008 — Providers optionnels

Le FOMOD doit permettre de sélectionner indépendamment les providers installés et recommander les choix lorsqu'un plugin/asset détectable est présent.

## Compatibilité

### CR-001 — Skyrim 1.5.97 / SKEE v1

Le plugin unifié doit router Overlay=1 et Override=1 vers le backend legacy NiOverride sans utiliser les wrappers C++ modernes.

### CR-002 — Skyrim 1.6.640

Ne pas supposer qu'une version RaceMenu récente implique SKEE v2. RaceMenu 0.4.19.14 a été observé en Overlay=1 / Override=1 / ActorUpdate=1.

### CR-003 — Skyrim 1.6.1170 / SKEE v2+

Overlay>=2 et Override>=2 doivent utiliser le backend moderne.

### CR-004 — Pas de choix de runtime dans le FOMOD

La sélection legacy/modern doit être automatique à l'exécution.

## Stabilité et performance

### TR-001 — Pas d'ABI invalide

Un objet SKEE v1 ne doit jamais être casté vers une interface wrapper v2.

### TR-002 — Initialisation différée

BodyHairSliders ne doit pas initier l'échange d'interface SKEE pendant le chargement normal de la sauvegarde. L'initialisation doit être effectuée à la demande lorsque RaceMenu utilise les contrôles.

### TR-003 — Pas de flush global par slider

Le chemin normal moderne ne doit pas appeler ActorUpdateManager::Flush, AddOverlayUpdate ou AddNodeOverrideUpdate après chaque changement de slider.

### TR-004 — Mise à jour ciblée

Les propriétés live modernes doivent être appliquées au node BodyHairSliders concerné via SetNodeProperty, tout en stockant les overrides persistants.

### TR-005 — Capacité d'overlay configurable

Le FOMOD peut proposer une configuration étendue Body=20, Hands=10, Feet=10 sans l'imposer aux utilisateurs qui gèrent déjà skee64_custom.ini.

### TR-006 — Recoloration legacy bornée

Le backend legacy doit éviter de rescanner inutilement tous les slots à chaque changement de couleur et grouper le refresh final lorsque possible.

## Build et packaging

### BR-001 — VERSION source de vérité

CMake, vcpkg et le nom du FOMOD doivent être cohérents avec VERSION.

### BR-002 — Build release complet

build_release.bat doit compiler :

- le DLL ;
- BodyHairSliders.pex ;
- BodyHairSlidersRaceMenu.pex ;
- le FOMOD vérifié.

### BR-003 — Stubs compile-only

compiler_stubs ne doit pas être inclus dans le FOMOD final.

### BR-004 — Aucune donnée sensible

Le dépôt ne doit contenir ni jeton, mot de passe, authentification ChatGPT/Codex, ni état local .codex.

## Documentation et continuité

### DR-001 — Reprise sans mémoire externe

Un agent disposant uniquement du dépôt doit pouvoir comprendre l'état, les contraintes et la prochaine action via AGENTS.md, STATUS.md et HANDOVER.md.

### DR-002 — Documentation synchronisée

Tout changement de comportement significatif doit mettre à jour les documents concernés avant fin de session.

### DR-003 — Statut des preuves

Un test non exécuté ne doit jamais être décrit comme réussi.
