# Problèmes connus et historique de régression

## KI-001 — CTD avec ABI SKEE v1 castée comme v2

- Statut : résolu
- Gravité : critique
- Symptôme : CTD sur anciennes versions RaceMenu/SKEE.
- Cause : vtables v1 et v2 incompatibles.
- Solution : lecture de GetVersion sur IPluginInterface avant tout cast ; v1/v1 route vers legacy-papyrus.
- Fichiers : src/RaceMenuIntegration.*, papyrus/BodyHairSlidersRaceMenu.psc.
- Prévention : ne jamais réintroduire un cast v1 vers IOverlayInterface/IOverrideInterface modernes.

## KI-002 — Crash au chargement de sauvegarde sur 1.6.1170

- Statut : corrigé dans le scénario reproduit, surveillance requise
- Gravité : critique
- Symptôme : EXCEPTION_ACCESS_VIOLATION dans skee64.dll, pile SKSETaskInstallOverlay / SKSETaskUpdateOverlays, notamment Hands [Ovl0].
- Conditions historiques : Skyrim 1.6.1170, SKEE v2, save avec overlays/TNG/3DNPC.
- Observation clé : aucun Apply/Clear BodyHairSliders n'était loggé avant le crash.
- A/B : la save chargeait avec BodyHairSliders désactivé.
- Cause retenue : interaction déclenchée par l'échange SKEE trop tôt pendant le chargement.
- Solution : initialisation SKEE différée jusqu'à l'utilisation RaceMenu, version 0.10.3.
- Résultat : la save a chargé puis RaceMenu s'est ouvert sans crash.
- Fichiers : src/main.cpp, src/RaceMenuIntegration.*.

## KI-003 — Full Body Hair invisible avec d'autres Body overlays

- Statut : correctif implémenté, non validé
- Gravité : élevée
- Symptôme : Full Body Hair ne devenait visible qu'en mettant un autre slider de pilosité à 0.
- Cause supposée avec preuve de log : plusieurs overlays occupaient des slots Body plus hauts et masquaient le full-body.
- Solution 0.10.5 : exclusivité avec armpits, chest, stomach, back, arms, legs et butt ; pubic/hands/feet indépendants.
- Fichier : papyrus/BodyHairSlidersRaceMenu.psc.
- À tester : synchronisation visuelle des sliders et persistance.

## KI-004 — Body Hair Color ne modifie visuellement que le pubis

- Statut : correctif implémenté, non validé
- Gravité : élevée
- Symptôme : les logs indiquaient la réapplication de toutes les régions, mais seul le pubis changeait visuellement.
- Cause identifiée : BodyHairSliders empaquetait la couleur en RGB alors que RaceMenu utilise un tint ARGB.
- Solution 0.10.5 : PackARGB avec alpha dans l'octet supérieur.
- Fichiers : src/PapyrusAPI.cpp et chemin moderne d'OverlayManager.
- À tester : HIMBO torso/arms/hands/legs/feet et autres providers.

## KI-005 — Compilation Papyrus incompatible avec RaceMenuBase local

- Statut : source corrigée, build final non confirmé
- Gravité : bloquante pour build
- Symptômes successifs :
  - SetSliderParameters is not a function ;
  - _targetMenu is undefined ;
  - _targetRoot is undefined.
- Cause : compiler_stubs/RaceMenuBase.psc et/ou sources locales RaceMenu plus minimales que les sources modernes consultées.
- Solution : appeler directement RSM_SetSliderParameters via RaceSex Menu et le chemin Scaleform standard, sans les symboles manquants.
- Référence : commit 5154da1.
- À faire : recompiler.

## KI-006 — Absence de swatch/losange pour Body Hair Color

- Statut : ouvert
- Gravité : amélioration UI
- Demande : utiliser un aperçu couleur similaire aux sliders couleur natifs RaceMenu.
- État actuel : Body Hair Color est ajouté avec AddSlider, donc sans swatch natif.
- Solution : à concevoir en étudiant le mécanisme Scaleform/tint de RaceMenu ; ne pas supposer qu'un paramètre AddSlider suffit.

## KI-007 — Capacité de slots par défaut insuffisante

- Statut : connu, contournement disponible
- Gravité : moyenne
- Symptôme : No free RaceMenu body overlay slot.
- Configuration observée par défaut : Body=6, Hands=3, Feet=3.
- Contournement FOMOD : Extended Overlay Slots -> Body=20, Hands=10, Feet=10.
- Note : cette option n'était pas la cause du crash KI-002 ; retirer l'option n'avait pas empêché le crash sur l'ancien chemin.

## KI-008 — Déformation cumulative du visage

- Statut : à revalider
- Gravité : élevée
- Origine : rapport utilisateur Nexus sur backend moderne lors de mouvements répétés de sliders.
- Mitigations implémentées : suppression des refreshes globaux ActorUpdateManager, puis SetNodeProperty ciblé.
- Preuve de résolution complète : non disponible.
- Test : manipuler rapidement plusieurs sliders et observer le visage avant/après réouverture RaceMenu.

## KI-009 — Documentation/version désynchronisées avant 0.11.0

- Statut : résolu par restructuration
- Gravité : maintenance
- Symptôme : VERSION/vcpkg.json étaient à 0.10.5 alors que README.md et NEXUS.md décrivaient encore 0.10.4.
- Solution : documentation centralisée et règle de synchronisation dans AGENTS.md.
