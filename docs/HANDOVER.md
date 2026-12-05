# Passation immédiate

## À lire en premier

1. [../AGENTS.md](../AGENTS.md)
2. [STATUS.md](STATUS.md)
3. ce fichier
4. [KNOWN_ISSUES.md](KNOWN_ISSUES.md)
5. [DECISIONS.md](DECISIONS.md)
6. [ARCHITECTURE.md](ARCHITECTURE.md)

## Contexte essentiel

BodyHairSliders est un plugin SKSE/RaceMenu qui transforme plusieurs packs tiers de pilosité en sliders unifiés dans Hair. Le projet doit fonctionner sur SKEE legacy v1 et moderne v2+ sans demander à l'utilisateur de choisir le runtime dans le FOMOD.

La branche active de développement est dev/unified-runtime-support. main est une ancienne ligne 0.7.0 et ne doit pas recevoir la branche unifiée sans autorisation explicite.

## État au moment de la passation

Version de dépôt : 0.11.0.

La restructuration 0.11.0 est documentaire. Le code runtime correspond au dernier état 0.10.5.

Le dernier commit fonctionnel audité avant la restructuration est 5154da1, qui supprime la dépendance Papyrus à _targetMenu/_targetRoot après deux échecs de compilation successifs.

Le build après ce commit n'a pas encore été confirmé.

## Ce qui a déjà été résolu

- ABI SKEE v1 : ne pas caster en v2 ; utiliser legacy-papyrus.
- Skyrim 1.6.640 RaceMenu 0.4.19.14 : observé v1/v1/v1, donc legacy.
- Crash save-load moderne : SKEE est maintenant initialisé uniquement à la demande lors de l'utilisation RaceMenu.
- Flushes ActorUpdateManager : retirés du chemin normal.
- Mise à jour live moderne : SetNodeProperty ciblé.
- Extended Overlay Slots : conservé comme capacité optionnelle, pas comme correctif de crash.

## Problèmes immédiatement en cours

### 1. Build Papyrus

Historique :

- SetSliderParameters absent ;
- puis _targetMenu/_targetRoot absents ;
- commit 5154da1 : invocation UI directe avec RaceSex Menu et le chemin RaceSexMenuBaseInstance.

Action suivante : recompiler.

### 2. Full Body Hair

Symptôme observé avant 0.10.5 : invisible tant qu'un autre slider Body n'était pas remis à zéro.

Correctif actuel : Full Body est exclusif avec armpits, chest, stomach, back, arms, legs et butt. À tester.

### 3. Body Hair Color

Symptôme : seul le pubis changeait visuellement.

Correctif actuel : ARGB au lieu de RGB. À tester sur HIMBO et les différents nodes.

### 4. Aperçu couleur

Demande utilisateur explicite : ajouter un losange/swatch de couleur similaire aux contrôles couleur natifs RaceMenu.

Ne pas commencer avant validation des corrections ci-dessus. L'actuel AddSlider n'affiche pas ce swatch ; il faut étudier le flux UI/Scaleform de RaceMenu.

## Commandes de reprise

Depuis la racine du dépôt local :

~~~text
git status --short
git branch --show-current
git pull
build_release.bat
~~~

Attention : si git status montre des changements locaux, les préserver avant git pull.

## Test prioritaire après build

1. Charger la sauvegarde problématique sans ouvrir RaceMenu.
2. Ouvrir RaceMenu/Hair.
3. Full Body -> Chest/Arms -> Full Body.
4. Changer Body Hair Color sur plusieurs overlays HIMBO.
5. Tester pubic, hands et feet.
6. Vérifier le visage après changements répétés.
7. Fermer/réouvrir RaceMenu et vérifier les valeurs.

La procédure détaillée est dans [TESTING.md](TESTING.md).

## Logs attendus

Le fichier BodyHairSliders.log doit montrer :

- version ;
- runtime ;
- chargement providers à DataLoaded ;
- initialisation SKEE seulement lors de l'utilisation RaceMenu ;
- versions Overlay/Override/ActorUpdate ;
- backend sélectionné ;
- Applied/Cleared avec node et texture ;
- pour le backend ciblé : refresh=targeted-node.

## Précautions particulières

- Ne pas réintroduire un échange SKEE au chargement de save.
- Ne pas utiliser ActorUpdateManager::Flush dans le chemin normal.
- Ne pas toucher à l'ordre de vtable SKEEInterfaces.h sans vérification de la vraie API.
- Ne pas installer les compiler_stubs.
- Ne pas considérer le swatch couleur comme un simple paramètre AddSlider sans preuve.
- Ne pas merger main automatiquement.
- Ne pas présenter 0.11.0 comme validée en jeu avant exécution de [TESTING.md](TESTING.md).

## Informations potentiellement manquantes

Cette passation ne peut pas connaître :

- les fichiers non commitées présents uniquement sur l'ordinateur de l'utilisateur ;
- le contenu d'une mémoire locale Codex non versionnée ;
- d'éventuels changements effectués sur une autre branche locale mais jamais poussés.

Toujours commencer par git status et comparer avec le dépôt distant.
