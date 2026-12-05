# Registre des décisions

Format inspiré des ADR. Les décisions historiques sont conservées même lorsqu'elles sont remplacées.

## ADR-001 — Frontend hébergé par un ESP dédié

- Date : 2026-08-16
- Statut : acceptée
- Contexte : les sliders RaceMenu ont besoin d'un script de quest.
- Décision : utiliser package/BodyHairSliders.esp avec BodyHairSlidersRaceMenu.psc.
- Conséquence : l'ESP fait partie du core FOMOD et doit rester activé.
- Références : commits ece6f6c2 et f4289e2c.

## ADR-002 — Sliders dans l'onglet Hair natif

- Date : 2026-08-16
- Statut : acceptée
- Problème : éviter une catégorie RaceMenu séparée pour la pilosité.
- Décision : injecter les contrôles dans CATEGORY_HAIR.
- Références : commit c12de271.

## ADR-003 — Providers externes et assets non redistribués

- Date : historique, au plus tard 2026-08-17
- Statut : acceptée
- Décision : BodyHairSliders ne redistribue pas les textures ; les JSON décrivent les providers et le FOMOD installe seulement les définitions sélectionnées.
- Conséquence : les mods providers originaux doivent rester installés.
- Références : providers/, build_fomod.ps1, fomod/ModuleConfig.xml.

## ADR-004 — Ne jamais caster SKEE v1 vers l'ABI v2

- Date : 2026-08, après le CTD 0.7.x
- Statut : acceptée
- Contexte : la branche 1.5.97 a montré qu'un cast d'interface legacy vers les wrappers modernes pouvait appeler un slot virtuel incorrect.
- Décision : interroger IPluginInterface, lire GetVersion, puis caster seulement si Overlay >= 2 et Override >= 2.
- Alternative rejetée : utiliser le même wrapper C++ pour v1 et v2.
- Conséquence : les interfaces v1 sont routées vers le backend Papyrus legacy.
- Références : src/RaceMenuIntegration.cpp.

## ADR-005 — Backend legacy via NiOverride Papyrus

- Date : 2026-08
- Statut : acceptée
- Contexte : l'ABI C++ v1 n'est pas compatible avec le wrapper moderne.
- Décision : les configurations Overlay=1 et Override=1 utilisent les natives NiOverride depuis BodyHairSlidersRaceMenu.psc.
- Conséquence : compiler_stubs/NiOverride.psc existe uniquement pour compiler le frontend.
- Références : compat/skyrim-1.5.97, papyrus/BodyHairSlidersRaceMenu.psc.

## ADR-006 — Une archive unifiée, backend choisi à l'exécution

- Date : 2026-09
- Statut : acceptée
- Décision : dev/unified-runtime-support supporte legacy-papyrus et modern dans le même plugin.
- Motivation : ne pas demander à l'utilisateur de sélectionner sa version Skyrim dans le FOMOD.
- Références : src/RaceMenuIntegration.*, version 0.9.0.

## ADR-007 — Initialisation SKEE différée

- Date : 2026-09-13
- Statut : acceptée
- Contexte : sur 1.6.1170, une sauvegarde crashait dans skee64.dll pendant des tâches d'overlay alors qu'aucun Apply/Clear BodyHairSliders n'avait encore été exécuté. La même sauvegarde chargeait avec BodyHairSliders désactivé.
- Décision : ne plus échanger les interfaces SKEE à DataLoaded ou pendant le chargement normal ; déclencher EnsureInitialized à la première utilisation RaceMenu.
- Alternative remplacée : initialisation à DataLoaded.
- Résultat observé : la sauvegarde problématique a chargé et RaceMenu s'est ouvert sans crash.
- Références : src/main.cpp, src/RaceMenuIntegration.*.

## ADR-008 — Pas de flush global ActorUpdateManager dans le chemin normal

- Date : 2026-09
- Statut : acceptée
- Contexte : crashs SKEE et rapport de déformation cumulative du visage.
- Décision : ne plus appeler AddOverlayUpdate, AddNodeOverrideUpdate ou Flush après chaque slider.
- Évolution : SetNodeProperties global a ensuite été remplacé par SetNodeProperty ciblé.
- Références : src/OverlayManager.cpp, 0.10.2 à 0.10.4.

## ADR-009 — SetNodeProperty ciblé sur backend moderne

- Date : 2026-09-14
- Statut : acceptée
- Contexte : l'interface locale SKEEInterfaces.h omettait initialement SetNodeProperty, bien que l'interface v2 réelle le fournisse.
- Décision : déclarer le slot v2 et appliquer texture/tint/alpha au node live précis tout en conservant AddNodeOverride pour la persistance.
- Conséquence : aucune reconstruction globale de tous les nodes de l'acteur dans le chemin normal.
- Références : src/SKEEInterfaces.h, src/OverlayManager.cpp.

## ADR-010 — Extended Overlay Slots reste optionnel

- Date : 2026-09
- Statut : acceptée
- Contexte : les slots RaceMenu par défaut peuvent être insuffisants ; un crash de chargement avait d'abord fait suspecter la configuration étendue.
- Décision : conserver l'option FOMOD Body=20, Hands=10, Feet=10, recommandée lorsque nécessaire.
- Test : retirer l'option n'a pas supprimé le crash 0.10.2, donc elle n'en était pas la cause directe.
- Références : optional/overlay_capacity/skee64_custom.ini.

## ADR-011 — Couleurs d'overlay au format ARGB

- Date : 2026-09-14
- Statut : acceptée, validation en jeu encore requise
- Contexte : la couleur ne changeait visuellement que le pubis.
- Décision : encoder le tint comme RaceMenu, alpha dans l'octet haut puis RGB.
- Références : src/PapyrusAPI.cpp, src/OverlayManager.cpp.

## ADR-012 — Full Body exclusif avec les régions Body qui le recouvrent

- Date : 2026-09-14
- Statut : acceptée, validation en jeu encore requise
- Contexte : Full Body Hair ne devenait visible qu'après mise à zéro d'un autre slider Body.
- Décision : sélectionner Full Body remet armpits, chest, stomach, back, arms, legs et butt à zéro ; sélectionner l'une de ces régions remet Full Body à zéro. Pubic, hands et feet restent indépendants.
- Références : papyrus/BodyHairSlidersRaceMenu.psc.

## ADR-013 — Compatibilité avec un RaceMenuBase minimal

- Date : 2026-09-15
- Statut : acceptée, build final à confirmer
- Contexte : le compilateur Papyrus local ne connaissait ni SetSliderParameters, ni _targetMenu/_targetRoot.
- Décision : ne dépendre d'aucun de ces symboles et appeler directement le menu standard RaceSex Menu pour RSM_SetSliderParameters.
- Référence : commit 5154da1.

## ADR-014 — Documentation comme mémoire persistante du projet

- Date : 2026-12-06
- Statut : acceptée
- Problème : la continuité dépendait trop de la mémoire ChatGPT/Codex.
- Décision : AGENTS.md et docs/ deviennent la source de passation durable et doivent être maintenus à chaque session.
- Conséquence : toute évolution significative doit mettre à jour STATUS, HANDOVER et les documents concernés.
