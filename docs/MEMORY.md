# Mémoire persistante du projet

## But de ce fichier

Cette mémoire conserve les connaissances utiles qui ne sont pas toutes déductibles du code. Elle a été reconstruite à partir du dépôt Git, de l'historique de développement disponible dans le projet et des résultats de test explicitement rapportés. Elle ne contient pas de secrets ni de données personnelles.

L'état local non commité d'un ordinateur et une éventuelle mémoire locale Codex non synchronisée ne sont pas accessibles depuis le dépôt ; ils ne sont donc pas prétendus ici.

## Intention du projet

BodyHairSliders a été créé pour fournir une interface RaceMenu unique aux overlays de pilosité de plusieurs mods tiers. Les objectifs stables sont :

- intégrer les contrôles dans l'onglet Hair de RaceMenu ;
- ne pas redistribuer les assets tiers ;
- détecter les providers installés et n'exposer que leurs styles ;
- détecter les overlays déjà présents sur le joueur et refléter leur état dans les sliders ;
- supporter plusieurs générations de Skyrim/RaceMenu sans multiplier les archives ;
- conserver la stabilité de RaceMenu/SKEE comme priorité.

## Préférences et exigences de développement

- Les changements demandés sont publiés sur le dépôt du projet.
- main ne doit pas recevoir la branche de développement unifiée sans autorisation explicite.
- Versionnement : patch pour correctif/petit ajout ; deuxième nombre pour restructuration conséquente.
- Les diagnostics et le code restent en anglais ; la documentation de projet est en français.
- Les corrections doivent être testables et les résultats non exécutés ne doivent jamais être présentés comme validés.
- Les modifications sans rapport avec la demande sont à éviter.

## Jalons historiques confirmés

- 0.4.3 : détection de l'état live des overlays pour initialiser les sliders.
- 0.4.4 : correction de la recherche de région insensible à la casse.
- 0.5.0 : intégration native dans l'onglet Hair.
- 0.6.0 : ajout de More Pubes for SlaveTats et Natural Pubic Hairstyles.
- 0.7.0 : ajout du provider Natural Pubic Hairstyles UBE.
- 0.7.1 : première correction legacy après CTD lié à l'ABI SKEE v1.
- 0.7.2 : correction de compilation de la branche Skyrim 1.5.97 ; cette ligne a été testée avec succès en jeu.
- 0.8.0 : tentative dédiée Skyrim 1.6.640 fondée sur une hypothèse SKEE v2 incorrecte.
- 0.8.1 : 1.6.640 routé vers le fallback legacy après observation Overlay=1 / Override=1 / ActorUpdate=1.
- 0.8.2 : optimisation de la recoloration legacy par cache et un seul ApplyNodeOverrides final.
- 0.9.0 : architecture unifiée multi-runtime.
- 0.10.0 : provider Body Hair Overlays for Male and Female et slider Full Body Hair.
- 0.10.1 : optimisation legacy de Body Hair Color ; cette version a été publiée sur Nexus Mods.
- 0.10.2 : suppression des flushes ActorUpdateManager du chemin moderne ; le crash au chargement persistait.
- 0.10.3 : initialisation SKEE différée jusqu'à l'utilisation de RaceMenu. La sauvegarde problématique a alors chargé, RaceMenu s'est ouvert sans crash et les anciens overlays ont été récupérés avec les slots étendus.
- 0.10.4 : ajout du SetNodeProperty ciblé après vérification de l'interface SKEE v2 ; les tests ont encore montré Full Body Hair et la couleur incorrects.
- 0.10.5 : implémentation ARGB pour les tints, exclusivité Full Body / régions qui se recouvrent, puis corrections de compatibilité Papyrus avec un RaceMenuBase ancien. La compilation finale après le commit 5154da1 reste à confirmer.
- 0.11.0 : restructuration documentaire et mémoire persistante ; aucun changement de logique runtime prévu par cette étape.

Voir CHANGELOG.md et DECISIONS.md.

## Leçons techniques importantes

### ABI SKEE

Les interfaces C++ SKEE v1 et v2 ne sont pas interchangeables. Il faut toujours interroger IPluginInterface, lire GetVersion(), puis seulement caster les interfaces v2. Le cast direct d'un objet v1 vers le wrapper moderne peut appeler un mauvais slot virtuel et provoquer un CTD.

### Compatibilité 1.6.640

RaceMenu 0.4.19.14 sur Skyrim 1.6.640 a été observé avec Overlay=1, Override=1, ActorUpdate=1. Ne pas déduire le niveau ABI depuis le seul numéro de version de RaceMenu.

### Initialisation SKEE

Un crash reproductible au chargement d'une sauvegarde sur Skyrim 1.6.1170 disparaissait lorsque BodyHairSliders était désactivé. Les logs BodyHairSliders montraient qu'aucun Apply/Clear n'avait été exécuté avant le crash. La correction décisive a été de ne plus effectuer l'échange d'interface SKEE à DataLoaded ou pendant le chargement normal ; EnsureInitialized() est appelé à la demande lorsque RaceMenu utilise les contrôles.

### Refresh moderne

Les chemins AddOverlayUpdate, AddNodeOverrideUpdate et Flush ont été supprimés du fonctionnement normal. Ils peuvent traiter du travail SKEE sans rapport avec BodyHairSliders. Le chemin moderne écrit les overrides persistants et met à jour le node concerné avec SetNodeProperty.

### Slots étendus

Le FOMOD peut installer Body=20, Hands=10 et Feet=10. Un test a montré que retirer cette option ne supprimait pas le crash de l'ancien chemin 0.10.2 : elle n'était donc pas la cause du CTD. Elle reste utile lorsque les slots normaux sont insuffisants.

### Couleur

RaceMenu traite la couleur d'overlay comme une valeur ARGB. Les versions antérieures envoyaient seulement RGB, ce qui a été identifié comme une cause plausible du fait que seuls certains overlays, notamment le pubis, réagissaient. La correction ARGB est implémentée en 0.10.5 mais doit encore être validée en jeu.

### Full Body Hair

Le full-body et plusieurs overlays régionaux utilisent tous des nodes Body. Le full-body pouvait se retrouver sous des overlays régionaux et être visuellement masqué. En 0.10.5, le frontend rend Full Body Hair exclusif avec armpits, chest, stomach, back, arms, legs et butt. Pubic, hands et feet restent indépendants. Cette politique doit encore être validée en jeu.

### Compatibilité Papyrus

Le RaceMenuBase.psc réellement utilisé par certains environnements ne contient ni SetSliderParameters(), ni les variables internes _targetMenu/_targetRoot. Le frontend ne doit pas dépendre de ces symboles. Le commit 5154da1 utilise directement le menu standard RaceSex Menu et le chemin Scaleform RaceSexMenuBaseInstance pour réinitialiser visuellement un slider.

## Approches rejetées ou remplacées

- Caster SKEE v1 vers les wrappers modernes : rejeté, ABI incompatible.
- Initialiser SKEE à DataLoaded : remplacé, déclenchait le crash de chargement observé.
- Appeler AddOverlays à chaque mouvement de slider : abandonné.
- Flusher ActorUpdateManager après chaque slider : abandonné pour éviter les mises à jour globales et réentrantes.
- Supposer que Extended Overlay Slots était la cause du crash : infirmé par test.
- Utiliser SetSliderParameters() directement depuis BodyHairSlidersRaceMenu.psc : incompatible avec le RaceMenuBase local observé.
- Utiliser _targetMenu/_targetRoot depuis le script enfant : incompatible avec le RaceMenuBase local observé.

## Providers connus

Le build FOMOD contient actuellement neuf définitions optionnelles :

- Nordic Warmaiden Body Hair
- HIMBO V3 Bodyhair Overlays for Racemenu
- Pubes Forever Female / Pubic Hairstyles All In One CBBE
- Pubes Forever Male
- OPubes NG compatibility
- More Pubes for SlaveTats
- Natural Pubic Hairstyles
- Natural Pubic Hairstyles UBE
- Body Hair Overlays for Male and Female

Le fichier config.json central ne contient plus une liste monolithique : les définitions sont chargées depuis Data/SKSE/Plugins/BodyHairSliders/providers.

## Branches historiques utiles

- main : ancienne ligne stable 0.7.0.
- compat/skyrim-1.5.97 : ligne legacy validée autour de 0.7.2.
- compat/skyrim-1.6.640-racemenu-0.4.19.14 : ligne de test dédiée jusqu'à 0.8.2.
- dev/unified-runtime-support : ligne actuelle unifiée.

Ne pas merger la branche unifiée vers main sans autorisation explicite.
