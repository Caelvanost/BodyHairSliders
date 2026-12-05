# Guide de développement

## Environnement

Le projet est développé pour Windows et Skyrim Special Edition / Anniversary Edition.

Outils requis :

- Git ;
- CMake >= 3.21 ;
- Visual Studio/MSVC x64 ;
- vcpkg ;
- Skyrim SE avec Papyrus Compiler et TESV_Papyrus_Flags.flg ;
- sources Papyrus vanilla disponibles dans Data/Source/Scripts.

Le build utilisateur observé le 2026-09-15 utilisait Visual Studio 18 2026 / MSVC 19.51 et a résolu CommonLibSSE-NG 3.5.3 et nlohmann-json 3.12.0#2. Ces numéros décrivent ce build observé ; le manifeste direct ne fixe que les noms des dépendances et les registries sont bornés par vcpkg-configuration.json.

## Dépendances

Dépendances directes de vcpkg.json :

- commonlibsse-ng ;
- nlohmann-json.

CMakeLists.txt exige CommonLibSSE et nlohmann_json et compile en C++23.

vcpkg-configuration.json fixe :

- registry Microsoft vcpkg baseline ef3a5a82e39424b7f5740c4576f027c3173767f4 ;
- registry colorglass baseline 9eae9f03f03e0ca96fce5031f44f4e64cd6debdc pour CommonLibSSE-NG.

## Variables d'environnement

VCPKG_ROOT est obligatoire pour build_release.bat.

SKYRIM_DIR est optionnel. Si absent, le script essaie C:\Games\Steam\steamapps\common\Skyrim Special Edition puis demande un chemin si le compilateur Papyrus n'est pas trouvé.

Ne jamais versionner un chemin utilisateur personnel ou un secret.

## Compilation release

Depuis la racine suivie par Git :

~~~bat
build_release.bat
~~~

Étapes :

1. suppression/recréation du build CMake ;
2. configuration via le toolchain vcpkg ;
3. compilation Release du DLL ;
4. copie dans package/SKSE/Plugins ;
5. compilation de papyrus/BodyHairSliders.psc ;
6. compilation de papyrus/BodyHairSlidersRaceMenu.psc ;
7. copie des sources Papyrus dans le package ;
8. exécution de build_fomod.ps1 ;
9. vérification du ZIP.

Artefact attendu pour VERSION 0.11.0 :

dist/BodyHairSliders-v0.11.0-FOMOD.zip

Note : l'environnement local historique a parfois utilisé une commande .\build\_release.bat ; ce fichier n'existe pas dans l'arborescence Git auditée. La commande canonique du dépôt est build_release.bat.

## CMakePresets

CMakePresets.json contient encore un preset Visual Studio 17 2022. build_release.bat n'utilise pas explicitement ce preset et laisse CMake choisir le générateur disponible. Le build observé a utilisé Visual Studio 18 2026.

Ce décalage n'est pas bloquant pour le script actuel mais doit être conservé comme information de maintenance.

## Compiler stubs

compiler_stubs/NiOverride.psc et compiler_stubs/RaceMenuBase.psc existent uniquement pour compiler les scripts sans distribuer les sources complètes de RaceMenu.

Ils ne doivent jamais être copiés dans package.

RaceMenuBase.psc est volontairement minimal ; toute fonction frontend qui exige une API RaceMenuBase supplémentaire doit être ajoutée avec prudence et validée contre les versions ciblées.

## Structure du package

package contient le core installé dans le stage 00 Core, notamment :

- BodyHairSliders.esp ;
- SKSE/Plugins/BodyHairSliders.dll après build ;
- SKSE/Plugins/BodyHairSliders/config.json ;
- Scripts/*.pex après compilation ;
- sources Papyrus copiées pour distribution.

providers contient les définitions optionnelles sources. build_fomod.ps1 les place dans des stages indépendants.

optional/overlay_capacity contient le skee64_custom.ini optionnel.

## Debug

Log principal :

Documents/My Games/Skyrim Special Edition/SKSE/BodyHairSliders.log

Pour un problème runtime, collecter :

- version BodyHairSliders ;
- runtime Skyrim ;
- versions SKEE loggées ;
- backend sélectionné ;
- lignes Applied/Cleared ;
- crashlog complet si CTD ;
- scénario exact.

Ne pas tirer de conclusion d'un crash SKEE en se basant uniquement sur la présence du DLL dans la liste des modules ; corréler avec le log BodyHairSliders et le timing des appels.

## Ajouter un provider

1. Créer providers/<provider>.json.
2. Définir plugin ou scanRules.
3. Ajouter le stage dans build_fomod.ps1.
4. Ajouter l'option FOMOD avec une détection si possible.
5. Mettre à jour README et docs.
6. Builder.
7. Tester chaque région, None, couleur et persistance.

## État Git local

Avant un pull ou une modification :

~~~text
git status --short
git branch --show-current
git log -1 --oneline
~~~

Cette documentation ne peut pas détecter les changements non commitées présents sur une autre machine. Ils doivent être traités comme prioritaires et préservés.
