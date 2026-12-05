# BodyHairSliders

BodyHairSliders est un plugin SKSE pour Skyrim Special Edition / Anniversary Edition qui expose des overlays de pilosité de mods tiers sous forme de sliders unifiés dans l'onglet Hair de RaceMenu.

Le projet ne redistribue pas les textures ou meshes des providers : les mods d'origine doivent rester installés.

## État actuel

- Version de dépôt : 0.11.0.
- Branche de développement : dev/unified-runtime-support.
- Statut : développement, non validé pour publication.
- La restructuration 0.11.0 ajoute la mémoire documentaire persistante ; elle ne modifie pas la logique runtime héritée de 0.10.5.
- Le dernier correctif Papyrus doit encore être recompilé et les corrections Full Body / couleur doivent encore être revalidées en jeu.

Pour reprendre le développement, commencer par [AGENTS.md](AGENTS.md), puis [docs/STATUS.md](docs/STATUS.md) et [docs/HANDOVER.md](docs/HANDOVER.md).

## Fonctionnalités

Selon les providers installés, BodyHairSliders peut exposer :

- Full Body Hair
- Pubic Hair
- Armpit Hair
- Chest Hair
- Stomach Hair
- Back Hair
- Arm Hair
- Hand Hair
- Leg Hair
- Foot Hair
- Butt Hair
- Body Hair Color

Chaque région utilise 0 = None / Shaved.

Body Hair Color propose Match Hair et dix presets internes. L'aperçu couleur sous forme de swatch/losange natif RaceMenu est demandé mais pas encore implémenté.

Les overlays compatibles déjà présents sur le joueur sont détectés lorsque RaceMenu ouvre les contrôles afin de restaurer la position des sliders.

## Providers supportés

Le FOMOD contient actuellement des définitions optionnelles pour :

- Nordic Warmaiden Body Hair
- HIMBO V3 Bodyhair Overlays for Racemenu
- Pubes Forever Female / Pubic Hairstyles All In One CBBE
- Pubes Forever Male
- OPubes NG compatibility
- More Pubes for SlaveTats
- Natural Pubic Hairstyles
- Natural Pubic Hairstyles UBE
- Body Hair Overlays for Male and Female

Les définitions sont installées sous Data/SKSE/Plugins/BodyHairSliders/providers.

## Architecture de compatibilité

BodyHairSliders interroge l'ABI SKEE à l'exécution :

~~~text
Overlay v1 + Override v1
    -> legacy-papyrus
    -> NiOverride Papyrus natives

Overlay v2+ + Override v2+
    -> modern
    -> C++ SKEE wrapper
~~~

Cibles historiques :

- Skyrim 1.5.97 : backend legacy SKEE v1, ligne compat validée historiquement ;
- Skyrim 1.6.640 avec RaceMenu 0.4.19.14 : SKEE v1/v1/v1 observé, donc backend legacy ;
- Skyrim 1.6.1170 : backend moderne SKEE v2+, cible principale actuelle.

L'initialisation SKEE est différée jusqu'à l'utilisation de RaceMenu afin d'éviter l'interaction observée avec le chargement des overlays pendant le chargement d'une sauvegarde.

Voir [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) et [docs/DECISIONS.md](docs/DECISIONS.md).

## Prérequis

- Skyrim Special Edition / Anniversary Edition sur une cible compatible ;
- SKSE64 correspondant au runtime ;
- Address Library correspondant au runtime ;
- RaceMenu/SKEE correspondant au runtime ;
- au moins un provider supporté pour afficher des styles ;
- pour compiler : CMake, MSVC, vcpkg et le compilateur Papyrus de Skyrim.

## Installation utilisateur

1. Installer SKSE64, Address Library et RaceMenu.
2. Installer un ou plusieurs packs de pilosité supportés.
3. Installer l'archive FOMOD BodyHairSliders.
4. Sélectionner uniquement les providers réellement présents.
5. Sélectionner Extended Overlay Slots si aucune autre configuration ne fournit assez de slots.
6. Activer BodyHairSliders.esp.
7. Lancer Skyrim et ouvrir RaceMenu.
8. Ouvrir Hair.

L'option Extended Overlay Slots configure Body=20, Hands=10 et Feet=10. Elle sert à la capacité ; elle n'est pas le correctif du crash historique de chargement.

## Configuration

Fichier principal installé :

Data/SKSE/Plugins/BodyHairSliders/config.json

La configuration livrée active Match Hair par défaut et désactive le Proof of Concept.

## Compilation

Depuis la racine :

~~~bat
build_release.bat
~~~

VCPKG_ROOT est obligatoire. SKYRIM_DIR peut être défini pour pointer vers une installation Skyrim contenant Papyrus Compiler.

Le build produit normalement :

~~~text
package/BodyHairSliders.esp
package/SKSE/Plugins/BodyHairSliders.dll
package/Scripts/BodyHairSliders.pex
package/Scripts/BodyHairSlidersRaceMenu.pex
dist/BodyHairSliders-v0.11.0-FOMOD.zip
~~~

Le build vérifie aussi la structure du FOMOD.

La compilation finale 0.11.0 n'a pas encore été exécutée après la restructuration documentaire. Voir [docs/TESTING.md](docs/TESTING.md).

## Diagnostics

Log runtime :

Documents/My Games/Skyrim Special Edition/SKSE/BodyHairSliders.log

Un rapport utile doit inclure le log complet, la version Skyrim/SKSE/RaceMenu et le scénario précis.

## Documentation développeur

- [AGENTS.md](AGENTS.md) — règles obligatoires pour agents
- [docs/INDEX.md](docs/INDEX.md) — index documentaire
- [docs/MEMORY.md](docs/MEMORY.md) — mémoire persistante
- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) — architecture technique
- [docs/DECISIONS.md](docs/DECISIONS.md) — décisions/ADR
- [docs/ROADMAP.md](docs/ROADMAP.md) — feuille de route
- [docs/STATUS.md](docs/STATUS.md) — état courant
- [docs/KNOWN_ISSUES.md](docs/KNOWN_ISSUES.md) — bugs et régressions
- [docs/REQUIREMENTS.md](docs/REQUIREMENTS.md) — exigences
- [docs/CONVENTIONS.md](docs/CONVENTIONS.md) — conventions
- [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md) — environnement et build
- [docs/TESTING.md](docs/TESTING.md) — validation
- [docs/HANDOVER.md](docs/HANDOVER.md) — passation immédiate
- [CHANGELOG.md](CHANGELOG.md) — historique
- [NEXUS.md](NEXUS.md) — brouillon de publication

## Contribution et maintenance

Toute session de développement doit mettre à jour l'état documentaire concerné. Ne jamais présenter un test non exécuté comme réussi.

La branche dev/unified-runtime-support ne doit pas être mergée vers main sans autorisation explicite.
