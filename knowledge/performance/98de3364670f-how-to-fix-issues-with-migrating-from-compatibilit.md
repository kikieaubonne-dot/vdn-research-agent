---
id: "vdn-98de3364670f"
title: "How to fix issues with Migrating from Compatibility to Voxel/Emulate Compatibility in Voxel"
domain: "performance"
subdomain: "performance"
status: "documente"
tested_in_studio: "non"
confidence: "faible"
confidence_reason: "5 passages techniques dont 1 avec action et objet identifiables, source de niveau 2 ; indice technique seulement, procédure complète non garantie ; aucun test dans Roblox Studio."
engine_version: "inconnue"
source_tier: 2
provider: "devforum"
official: false
sources:
  - "https://devforum.roblox.com/t/3136894"
accessed: "2026-12-06"
queries:
  - "MicroProfiler rendering tutorial Roblox Studio implementation compatibility"
created: "2026-12-06"
updated: "2026-12-06"
tags:
  - "vdn"
  - "performance"
  - "performance"
  - "documente"
staff_posts: 0
accepted_answer: false
last_posted: "2024-08-27"
---

# How to fix issues with Migrating from Compatibility to Voxel/Emulate Compatibility in Voxel

> **Documenté** · source [Roblox DevForum](https://devforum.roblox.com/t/how-to-fix-issues-with-migrating-from-compatibility-to-voxelemulate-compatibility-in-voxel/3136894) · consultée le 2026-12-06 · **non testée dans Roblox Studio**

## Objectif

Répondre à : *MicroProfiler rendering tutorial Roblox Studio implementation compatibility* (sujet : Performances et niveaux de détail).

## Description technique

À rédiger à partir des extraits ci-dessous (analyse humaine ou Ollama). Rien n'est affirmé ici sans source.

## Étapes reproductibles

Instructions extraites automatiquement : procedure partielle, ordre et fonctionnement non verifies.

1. Basicaly what I did was clone the thin part, set the clone/ShadowPart’s Transparency to 0.8, then set the original part’s CastShadow to false. -- [Roblox DevForum](https://devforum.roblox.com/t/how-to-fix-issues-with-migrating-from-compatibility-to-voxelemulate-compatibility-in-voxel/3136894)

## Paramètres (sourcés)

- « Thankfully Roblox added the new ColorGrading instance which replicates the old Compatibility colors if ToneMapPreset is set to Retro, However ColorGrading does not clamp the Brightness! » — [Roblox DevForum](https://devforum.roblox.com/t/how-to-fix-issues-with-migrating-from-compatibility-to-voxelemulate-compatibility-in-voxel/3136894)

## Limites connues de Roblox

- « Thankfully Roblox added the new ColorGrading instance which replicates the old Compatibility colors if ToneMapPreset is set to Retro, However ColorGrading does not clamp the Brightness! » — [Roblox DevForum](https://devforum.roblox.com/t/how-to-fix-issues-with-migrating-from-compatibility-to-voxelemulate-compatibility-in-voxel/3136894)

## Extraits justificatifs

> « Thankfully Roblox added the new ColorGrading instance which replicates the old Compatibility colors if ToneMapPreset is set to Retro, However ColorGrading does not clamp the Brightness! »
> — [Roblox DevForum](https://devforum.roblox.com/t/how-to-fix-issues-with-migrating-from-compatibility-to-voxelemulate-compatibility-in-voxel/3136894), consulté le 2026-12-06

> « We can fix this by using what I call shadow parts. »
> — [Roblox DevForum](https://devforum.roblox.com/t/how-to-fix-issues-with-migrating-from-compatibility-to-voxelemulate-compatibility-in-voxel/3136894), consulté le 2026-12-06

> « Basicaly what I did was clone the thin part, set the clone/ShadowPart’s Transparency to 0.8, then set the original part’s CastShadow to false. »
> — [Roblox DevForum](https://devforum.roblox.com/t/how-to-fix-issues-with-migrating-from-compatibility-to-voxelemulate-compatibility-in-voxel/3136894), consulté le 2026-12-06

> « However don’t just go disabling CastShadows on every BasePart in your map, and cloning everything then setting the Transparencies to 0.8, instead of cloning everything, for medium/big/large maps, instead your gonna want to disable CastShadows on thin parts, then manualy place Shadow Parts around the map with varying Transparencies. »
> — [Roblox DevForum](https://devforum.roblox.com/t/how-to-fix-issues-with-migrating-from-compatibility-to-voxelemulate-compatibility-in-voxel/3136894), consulté le 2026-12-06

> « And better/more ways to fix lighting migration issues. »
> — [Roblox DevForum](https://devforum.roblox.com/t/how-to-fix-issues-with-migrating-from-compatibility-to-voxelemulate-compatibility-in-voxel/3136894), consulté le 2026-12-06


## Problèmes connus

À compléter.

## Alternatives

À compléter.

## Tests dans Roblox Studio

- Testé : **non**
- Conditions : —
- Résultat : —

## Questions ouvertes

- Le résultat tient-il de nuit, à la lampe torche, sur mobile ?

## Scores (diagnostic, pas une preuve)

- Pertinence sujet : 0.55 · Contenu technique : 0.8 · Lien Roblox : oui
- Termes techniques repérés : transparency, shadow, lighting, performance, brightness
