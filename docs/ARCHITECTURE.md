# Architecture technique

## Vue d'ensemble

BodyHairSliders associe un frontend Papyrus RaceMenu, un backend natif SKSE et des définitions JSON de providers.

~~~mermaid
flowchart TD
    A[SKSE charge BodyHairSliders.dll] --> B[Enregistrement API Papyrus]
    A --> C[kDataLoaded]
    C --> D[Settings::Load]
    D --> E[config.json]
    D --> F[providers/*.json]
    F --> G[Scan plugins et DDS]
    H[Ouverture RaceMenu / onglet Hair] --> I[BodyHairSlidersRaceMenu.psc]
    I --> J[API native BodyHairSliders.psc]
    J --> K[RaceMenuIntegration::EnsureInitialized]
    K --> L{ABI SKEE}
    L -->|Overlay 1 + Override 1| M[Legacy Papyrus NiOverride]
    L -->|Overlay 2+ + Override 2+| N[Modern C++ OverlayManager]
    N --> O[AddNodeOverride persistant]
    N --> P[SetNodeProperty ciblé]
    M --> Q[NiOverride natives]
~~~

## Cycle de vie

### Chargement du plugin

src/main.cpp :

- initialise BodyHairSliders.log ;
- initialise CommonLibSSE/SKSE ;
- enregistre BHS::PapyrusAPI::Register ;
- enregistre le listener SKSE OnMessage.

À kDataLoaded, seule la configuration est chargée via Settings::Load(). L'intégration SKEE est volontairement différée.

À kPostLoadGame, aucune opération SKEE normale n'est effectuée. RunProofOfConcept() n'agit que si proofOfConcept.enabled vaut true ; la configuration livrée le laisse à false.

### Ouverture de RaceMenu

package/BodyHairSliders.esp héberge la quest et le script BodyHairSlidersRaceMenu. Le script étend RaceMenuBase et injecte les sliders dans CATEGORY_HAIR.

Le premier appel Papyrus qui vérifie le backend provoque RaceMenuIntegration::EnsureInitialized(). L'échange de message SKEE est donc tardif.

## Modules C++

### src/main.cpp

Responsabilités :

- bootstrap SKSE ;
- logging ;
- chargement de Settings à DataLoaded ;
- enregistrement Papyrus ;
- maintien de l'initialisation SKEE différée.

### src/Settings.h et src/Settings.cpp

Structures principales :

- OverlayStyle : id, provider, region, label, texture, textureDark, textureFair, sex, type, location ;
- ScanRule : règle de découverte d'assets ;
- Provider : définition et état detected ;
- Settings : collection de providers et configuration globale.

Settings::Load lit Data/SKSE/Plugins/BodyHairSliders/config.json puis tous les fichiers JSON sous Data/SKSE/Plugins/BodyHairSliders/providers. Les fichiers sont triés pour garder un chargement déterministe.

ScanProvider détecte un provider soit par présence d'un plugin, soit par présence d'un répertoire de textures correspondant aux scanRules.

GetStylesForRegion ne retourne que les styles de providers detected.

### src/RaceMenuIntegration.*

Responsabilité : négocier l'ABI SKEE sans appeler une vtable incompatible.

Backend :

- Unavailable
- LegacyPapyrus
- Modern

EnsureInitialized interroge Overlay, Override et ActorUpdateManager comme IPluginInterface, lit leur GetVersion(), puis :

- v1/v1 -> LegacyPapyrus ;
- v2+/v2+ -> Modern ;
- autre combinaison -> Unavailable.

Les pointeurs modernes ne sont renseignés qu'après validation de version.

### src/SKEEInterfaces.h

Déclarations locales des interfaces SKEE nécessaires. Ce fichier est sensible à l'ordre exact des méthodes virtuelles. Toute modification doit être comparée à l'en-tête RaceMenu/SKEE correspondant avant compilation.

En particulier IOverrideInterface v2 expose SetNodeProperties et SetNodeProperty. Le chemin normal moderne utilise SetNodeProperty pour cibler un node précis.

### src/OverlayManager.*

Responsabilités modernes :

- réserver ou récupérer un slot RaceMenu ;
- écrire texture, tint et alpha ;
- nettoyer les overrides BodyHairSliders ;
- détecter les slots persistants déjà présents ;
- éviter les refreshes globaux.

slots_ est un cache mémoire indexé par FormID acteur, puis région.

Les nodes sont construits depuis les formats SKEE, par exemple Body [OvlN], Hands [OvlN] et Feet [OvlN].

### src/OverlayState.cpp

Implémente OverlayManager::DetectStyleIndex. La méthode parcourt les styles connus et les slots RaceMenu, lit l'override de texture persistant puis compare le chemin normalisé.

C'est ce mécanisme qui permet de récupérer un choix existant lors de la réouverture de RaceMenu.

### src/PapyrusAPI.cpp

Expose les natives de papyrus/BodyHairSliders.psc.

État runtime en mémoire :

- g_currentSelections ;
- g_currentColorIndex ;
- g_currentFemale.

SetColorIndex réapplique les sélections courantes sur le backend moderne.

Important : ce cache C++ n'est pas la source de persistance du style. Les overrides SKEE présents dans la sauvegarde sont redétectés à l'ouverture.

### src/HairColor.*

Fournit :

- HairColor::FromActor ;
- dix presets de couleur ;
- PresetCount.

Les tints d'overlay doivent être encodés en ARGB pour correspondre au comportement RaceMenu.

## Frontend Papyrus

### papyrus/BodyHairSliders.psc

Déclarations natives minimalistes vers PapyrusAPI.cpp.

### papyrus/BodyHairSlidersRaceMenu.psc

Responsabilités :

- ajouter les sliders à Hair ;
- initialiser chaque position depuis l'état live ;
- router les changements vers backend legacy ou moderne ;
- maintenir le cache legacy ;
- recolorer les sélections legacy ;
- gérer l'exclusivité Full Body / régions de corps qui se recouvrent ;
- synchroniser visuellement les sliders remis à zéro.

Le frontend legacy appelle NiOverride via compiler_stubs/NiOverride.psc à la compilation. Le stub n'est jamais empaqueté.

## Providers

Les fichiers providers/*.json décrivent soit des styles explicites, soit des scanRules. Ils sont empaquetés séparément par le FOMOD afin que l'utilisateur n'installe que les providers correspondant à ses mods.

Le provider Body Hair Overlays for Male and Female fournit notamment fullbody, arms et legs pour les deux sexes.

## Persistance

Trois niveaux différents doivent être distingués :

1. Configuration statique : package/SKSE/Plugins/BodyHairSliders/config.json.
2. Définition des providers : providers/*.json installés sous SKSE/Plugins/BodyHairSliders/providers.
3. Sélections de joueur : overrides SKEE/NiOverride persistants dans la sauvegarde Skyrim.

Le cache interne slots_ et g_currentSelections ne doit pas être considéré comme persistant entre processus.

## Build et packaging

CMakeLists.txt compile un plugin CommonLibSSE en C++23.

build_release.bat :

1. configure CMake avec vcpkg ;
2. compile le DLL ;
3. compile BodyHairSliders.psc ;
4. compile BodyHairSlidersRaceMenu.psc ;
5. appelle build_fomod.ps1.

build_fomod.ps1 construit des stages :

- 00 Core ;
- 10 à 90 pour les providers ;
- 100 Extended Overlay Slots ;
- fomod.

Le script vérifie les XML et les entrées obligatoires du ZIP.

## Points d'extension

### Ajouter un provider

Ajouter un JSON dans providers, puis :

- l'ajouter à ProviderPackages dans build_fomod.ps1 ;
- ajouter une option FOMOD dans fomod/ModuleConfig.xml ;
- documenter le provider ;
- tester détection, style, couleur, clear et récupération après réouverture.

### Ajouter une région

Cela implique au minimum Settings, PapyrusAPI, BodyHairSlidersRaceMenu, tests de slot/location et documentation. Les régions doivent rester en minuscules.

### UI couleur native

Le contrôle actuel est un slider générique. La demande d'un losange d'aperçu similaire aux contrôles couleur natifs RaceMenu est ouverte. Elle nécessite d'utiliser ou d'étendre le mécanisme UI/Scaleform adapté plutôt que de supposer qu'AddSlider fournit un swatch.

## Contraintes de compatibilité

- SKEE v1 et v2 ont des ABI distinctes.
- L'ordre de vtable dans SKEEInterfaces.h est critique.
- RaceMenuBase.psc varie selon les versions ; le frontend ne doit pas dépendre de helpers/variables absents des versions historiques.
- L'échange SKEE ne doit pas intervenir pendant le chargement normal de la sauvegarde.
