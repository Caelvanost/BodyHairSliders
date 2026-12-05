# État actuel du projet

Dernière mise à jour : 2026-12-06.

## Version et branche

- Version de dépôt : 0.11.0.
- Branche auditée : dev/unified-runtime-support.
- HEAD de base avant la restructuration documentaire : 5154da1fe539c4f8a0eb670f02ccc47a9b2fe6d9.
- main reste sur l'ancienne ligne 0.7.0 et ne doit pas recevoir la branche unifiée sans autorisation explicite.

Important : 0.11.0 correspond à la restructuration conséquente du dépôt et de sa documentation. La logique runtime héritée de 0.10.5 n'a pas été modifiée par cette restructuration et reste partiellement non validée.

## Dernières modifications fonctionnelles avant la restructuration

- couleur des tints passée de RGB à ARGB ;
- Full Body Hair rendu exclusif avec armpits, chest, stomach, back, arms, legs et butt ;
- compatibilité Papyrus adaptée à un RaceMenuBase ancien ne fournissant pas SetSliderParameters, _targetMenu ou _targetRoot ;
- backend moderne ciblé avec SetNodeProperty ;
- initialisation SKEE différée conservée.

## Fonctionnalités opérationnelles confirmées antérieurement

- chargement et détection de providers JSON ;
- sliders intégrés dans Hair ;
- récupération d'overlays existants sur le joueur ;
- backend legacy NiOverride validé sur la ligne 1.5.97 ;
- routage 1.6.640 v1/v1 vers legacy ;
- initialisation SKEE différée : la sauvegarde problématique 1.6.1170 a chargé sans crash ;
- ouverture de RaceMenu sans crash après cette correction ;
- Extended Overlay Slots permet de récupérer les nombreux overlays antérieurs lorsque les slots par défaut sont insuffisants.

## Fonctionnalités implémentées mais à vérifier

- compilation finale du frontend après commit 5154da1 ;
- comportement Full Body Hair exclusif ;
- recoloration ARGB sur HIMBO et les autres régions ;
- absence de déformation cumulative du visage avec le backend ciblé ;
- conservation complète des choix après les nouveaux clear/exclusivités.

## Travail interrompu

Le développement a été interrompu pendant la correction 0.10.5. Le dernier résultat utilisateur connu était :

1. build C++ réussi ;
2. BodyHairSliders.psc compilé ;
3. frontend Papyrus échouant d'abord sur SetSliderParameters ;
4. correction ;
5. frontend échouant ensuite sur _targetMenu/_targetRoot ;
6. commit 5154da1 poussé pour supprimer cette dépendance ;
7. aucun nouveau résultat de build communiqué après ce commit.

## Blocages actuels

Aucun blocage de conception identifié. Le premier blocage pratique est simplement l'absence de validation du build et des tests en jeu après 5154da1.

## État des tests

Voir docs/TESTING.md.

Résumé :

- pas de suite de tests unitaires ;
- build_release.bat vérifie compilation et packaging ;
- tests runtime manuels nécessaires ;
- aucun test de la restructuration documentaire ne modifie le binaire.

## État local non vérifiable

Cette session peut auditer GitHub mais ne peut pas inspecter le working tree présent uniquement sur l'ordinateur de l'utilisateur ni une mémoire locale Codex non versionnée. Au début de la prochaine session locale :

~~~text
git status --short
git branch --show-current
git log -1 --oneline
~~~

Toute différence locale doit être préservée avant git pull ou nouvelle modification.

## Prochaines actions recommandées

1. Synchroniser la branche locale.
2. Vérifier git status.
3. Exécuter build_release.bat.
4. Installer le FOMOD produit avec Extended Overlay Slots dans l'environnement de test actuel.
5. Charger la sauvegarde historiquement problématique sans ouvrir RaceMenu.
6. Ouvrir RaceMenu.
7. Tester Full Body -> régional -> Full Body.
8. Tester plusieurs couleurs sur HIMBO et Pubes Forever.
9. Vérifier le visage lors de changements répétés.
10. Envoyer BodyHairSliders.log en cas d'anomalie.
11. Ensuite seulement développer le swatch couleur natif demandé.
