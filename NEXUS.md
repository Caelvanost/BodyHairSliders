# Nexus Mods publication pack — BodyHairSliders v0.11.0

> Statut : brouillon de développement. Ne pas publier cette version tant que la checklist de docs/TESTING.md n'est pas validée, en particulier le build final, Full Body Hair, Body Hair Color et la non-régression du visage.

## Mod name

Body Hair Sliders - RaceMenu Body Hair Integration

## One-line summary

Adds unified RaceMenu Hair-tab sliders for compatible male and female body-hair overlay packs with automatic legacy/modern SKEE backend selection.

## Short description

Body Hair Sliders exposes compatible third-party body-hair overlays directly in RaceMenu's Hair category. It detects existing supported overlays, supports legacy SKEE v1 through NiOverride and modern SKEE v2+ through a targeted native backend, and does not redistribute provider assets.

## Compatibility

Intended architecture:

~~~text
Overlay v1 + Override v1 -> legacy-papyrus
Overlay v2+ + Override v2+ -> modern
~~~

Known targets:

- Skyrim SE 1.5.97 — legacy path historically field-tested.
- Skyrim 1.6.640 with RaceMenu 0.4.19.14 — observed as SKEE v1/v1/v1 and routed to legacy.
- Skyrim SE/AE 1.6.1170 — modern path and current primary test target.

v0.11.0 is not yet validated as a release build.

## Main features

Depending on installed providers:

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

Every region includes None / Shaved.

Existing supported overlays are detected when RaceMenu opens so the sliders can reflect the current state.

## Supported providers

- Nordic Warmaiden Body Hair
- HIMBO V3 Bodyhair Overlays for Racemenu
- Pubes Forever Female / Pubic Hairstyles All In One CBBE
- Pubes Forever Male
- OPubes NG compatibility
- More Pubes for SlaveTats
- Natural Pubic Hairstyles
- Natural Pubic Hairstyles UBE
- Body Hair Overlays for Male and Female

The original provider mods remain required.

## Modern backend stability design

The current modern path:

- defers the SKEE interface exchange until RaceMenu actually requests BodyHairSliders controls;
- never casts SKEE v1 interfaces as v2 wrappers;
- persists only BodyHairSliders-owned node overrides;
- applies live texture/tint/alpha updates through targeted SetNodeProperty calls;
- does not use ActorUpdateManager::Flush, AddOverlayUpdate or AddNodeOverrideUpdate for normal slider changes.

This architecture follows the fixes developed after save-load crash reports and cumulative face-distortion reports.

## Current development changes inherited from 0.10.5

- Overlay tint values are encoded as ARGB to match RaceMenu.
- Full Body Hair is mutually exclusive with armpits, chest, stomach, back, arms, legs and butt to avoid Body overlay stacking that hides the full-body layer.
- Pubic, hands and feet remain independent.
- Papyrus frontend avoids RaceMenuBase symbols missing from older source versions.

These changes still require final runtime validation before publication.

## Requirements

- SKSE64 matching the Skyrim runtime
- Address Library matching the runtime
- RaceMenu/SKEE matching the runtime
- at least one supported provider pack

## Installation

1. Install SKSE64, Address Library and RaceMenu.
2. Install supported body-hair provider mods.
3. Install BodyHairSliders-v0.11.0-FOMOD.zip.
4. Select only providers present in the setup.
5. Optionally select Extended Overlay Slots.
6. Enable BodyHairSliders.esp.
7. Open RaceMenu and Hair.

## Extended Overlay Slots

Optional FOMOD configuration:

~~~ini
[Overlays/Body]
iNumOverlays=20

[Overlays/Hands]
iNumOverlays=10

[Overlays/Feet]
iNumOverlays=10
~~~

This option addresses slot capacity. Testing showed that removing it did not eliminate the historical 0.10.2 save-load crash.

## Diagnostics

Log:

Documents/My Games/Skyrim Special Edition/SKSE/BodyHairSliders.log

Include the full log and exact Skyrim/SKSE/RaceMenu versions in bug reports.

## v0.11.0 draft changelog

- Added repository-level persistent project memory and handover documentation.
- Synchronized project versioning/documentation after the 0.10.5 development fixes.
- No new runtime logic is introduced by the 0.11.0 documentation restructuring itself.
- Runtime changes inherited from 0.10.5 remain pending final validation.

## Main file name

BodyHairSliders-v0.11.0-FOMOD.zip

## Main file label

Body Hair Sliders v0.11.0 - Universal FOMOD

## Publication checklist

Do not publish until all applicable items in docs/TESTING.md have been executed and recorded.

Minimum:

- release build succeeds;
- save-load regression test succeeds;
- Full Body Hair behavior validated;
- Body Hair Color validated across multiple Body/Hands/Feet overlays;
- None / Shaved validated;
- existing overlay recovery validated;
- face distortion not reproduced under repeated slider changes;
- documentation updated with actual results.
