# Changelog

Ce changelog a été reconstitué uniquement à partir de l'historique Git disponible et des résultats de développement conservés. Les versions dont le contenu ne pouvait pas être établi de façon fiable ne sont pas inventées.

## 0.11.0 — 2026-12-06

### Ajouts

- AGENTS.md comme point d'entrée permanent pour les agents.
- Documentation persistante complète sous docs/.
- Mémoire historique, registre de décisions, roadmap, statut, problèmes connus, exigences, conventions, développement, tests et passation.

### Modifications

- README réorganisé pour orienter vers la documentation durable.
- .gitignore protège désormais .codex/.
- Version de dépôt portée à 0.11.0 conformément à la règle de versionnement des restructurations conséquentes.

### Code runtime

- Aucun changement de logique runtime dans cette restructuration.
- La base fonctionnelle reste celle de 0.10.5 et doit encore être revalidée.

## 0.10.5 — 2026-09-14 / 2026-09-15

### Corrections implémentées

- Passage des tints d'overlay de RGB à ARGB.
- Full Body Hair rendu exclusif avec les régions Body qui le masquaient.
- Corrections de compatibilité Papyrus pour des RaceMenuBase plus anciens.
- Suppression de la dépendance à SetSliderParameters, _targetMenu et _targetRoot.

### Validation

- Les premiers builds 0.10.5 ont échoué sur les symboles RaceMenuBase ci-dessus.
- Le correctif final du commit 5154da1 n'avait pas encore de build confirmé au moment de la restructuration.

## 0.10.4 — 2026-09-14

### Modifications

- Ajout des méthodes v2 SetNodeProperty/GetNodeProperty dans le wrapper local SKEE.
- Application live ciblée texture/tint/alpha au node BodyHairSliders concerné.
- Maintien des overrides persistants via AddNodeOverride.

### Résultats de test

- Full Body Hair restait masqué lorsqu'un autre overlay Body était actif.
- La couleur ne changeait visuellement que le pubis.

## 0.10.3 — 2026-09-13

### Corrections

- Initialisation SKEE différée jusqu'à l'utilisation RaceMenu.
- Suppression de la réapplication automatique pendant PostLoadGame.

### Résultats observés

- La sauvegarde auparavant problématique a chargé sans crash.
- RaceMenu s'est ouvert sans crash.
- Les anciens overlays ont été récupérés avec la capacité étendue.

## 0.10.2 — 2026-09

### Modifications

- Suppression des AddOverlayUpdate/AddNodeOverrideUpdate/Flush du chemin moderne.
- Arrêt de AddOverlays à chaque mouvement de slider.
- Première tentative de rendre le refresh moderne plus sûr.

### Limite

- Le crash de chargement persistait tant que l'initialisation SKEE restait précoce.

## 0.10.1 — 2026

### Modifications

- Optimisation de Body Hair Color sur backend legacy par cache des sélections et refresh groupé.

### Publication

- Version connue comme publiée sur Nexus Mods.

## 0.10.0 — 2026

### Ajouts

- Provider Body Hair Overlays for Male and Female.
- Slider Full Body Hair.
- Mappings fullbody/arms/legs homme et femme.

## 0.9.0 — 2026

### Architecture

- Introduction de la branche unifiée legacy-papyrus / modern.

## 0.8.2 — 2026

### Legacy

- Optimisation de recoloration par un seul ApplyNodeOverrides final.

## 0.8.1 — 2026

### Compatibilité

- Skyrim 1.6.640 / RaceMenu 0.4.19.14 routé vers legacy après observation SKEE v1/v1/v1.

## 0.8.0 — 2026

### Tentative remplacée

- Hypothèse SKEE v2 pour 1.6.640 ; invalidée par test.

## 0.7.2 — 2026

### Corrections

- Correction de compilation legacy.
- Ligne 1.5.97 validée en jeu.

## 0.7.1 — 2026

### Corrections

- Correction du CTD causé par l'utilisation du mauvais ABI SKEE legacy.

## 0.7.0 — 2026-08-17

### Ajouts

- Support Natural Pubic Hairstyles UBE.

## 0.6.0 — 2026-08-17

### Ajouts

- More Pubes for SlaveTats.
- Natural Pubic Hairstyles.

## 0.5.0 — 2026-08-17

### Modifications

- Intégration des sliders dans l'onglet Hair natif de RaceMenu.

## 0.4.4 — 2026-08-16

### Corrections

- Recherche de région de pilosité insensible à la casse.

## 0.4.3 — 2026-08-16

### Ajouts

- Initialisation des sliders depuis les overlays RaceMenu déjà présents.
