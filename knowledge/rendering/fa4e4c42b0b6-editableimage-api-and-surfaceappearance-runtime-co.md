---
id: "vdn-fa4e4c42b0b6"
title: "EditableImage API and SurfaceAppearance Runtime Compatibility"
domain: "rendering"
subdomain: "rendering"
status: "documente"
tested_in_studio: "non"
confidence: "faible"
confidence_reason: "2 passages techniques dont 1 avec action et objet identifiables, source de niveau 2 ; indice technique seulement, procédure complète non garantie ; aucun test dans Roblox Studio."
engine_version: "inconnue"
source_tier: 2
provider: "devforum"
official: false
sources:
  - "https://devforum.roblox.com/t/4651983"
accessed: "2026-12-09"
queries:
  - "SurfaceAppearance settings Roblox Studio implementation compatibility"
created: "2026-12-09"
updated: "2026-12-09"
tags:
  - "vdn"
  - "rendering"
  - "rendering"
  - "documente"
staff_posts: 0
accepted_answer: false
last_posted: "2026-05-24"
---

# EditableImage API and SurfaceAppearance Runtime Compatibility

> **Documenté** · source [Roblox DevForum](https://devforum.roblox.com/t/editableimage-api-and-surfaceappearance-runtime-compatibility/4651983) · consultée le 2026-12-09 · **non testée dans Roblox Studio**

## Objectif

Répondre à : *SurfaceAppearance settings Roblox Studio implementation compatibility* (sujet : Rendu PBR et maillages).

## Description technique

À rédiger à partir des extraits ci-dessous (analyse humaine ou Ollama). Rien n'est affirmé ici sans source.

## Étapes reproductibles

Instructions extraites automatiquement : procedure partielle, ordre et fonctionnement non verifies.

1. We want to modify the SurfaceAppearance to set its NormalMapContent so that the (u,v) location of the tank shell hit location induces a deformation in the normal map of that texture. -- [Roblox DevForum](https://devforum.roblox.com/t/editableimage-api-and-surfaceappearance-runtime-compatibility/4651983)

## Paramètres (sourcés)

Aucun paramètre chiffré trouvé dans les extraits.

## Limites connues de Roblox

- « The problem: We cannot write to NormalMapContent and other Content data types corresponding to SurfaceAppearances/Textures/Decals during runtime » — [Roblox DevForum](https://devforum.roblox.com/t/editableimage-api-and-surfaceappearance-runtime-compatibility/4651983)

## Extraits justificatifs

> « The problem: We cannot write to NormalMapContent and other Content data types corresponding to SurfaceAppearances/Textures/Decals during runtime »
> — [Roblox DevForum](https://devforum.roblox.com/t/editableimage-api-and-surfaceappearance-runtime-compatibility/4651983), consulté le 2026-12-09

> « We want to modify the SurfaceAppearance to set its NormalMapContent so that the (u,v) location of the tank shell hit location induces a deformation in the normal map of that texture. »
> — [Roblox DevForum](https://devforum.roblox.com/t/editableimage-api-and-surfaceappearance-runtime-compatibility/4651983), consulté le 2026-12-09


## Problèmes connus

À compléter.

## Alternatives

À compléter.

## Tests dans Roblox Studio

- Testé : **non**
- Conditions : —
- Résultat : —

## Questions ouvertes

- Quels réglages exacts (valeurs, propriétés) pour « SurfaceAppearance settings Roblox Studio implementation compatibility » ?
- Le résultat tient-il de nuit, à la lampe torche, sur mobile ?

## Scores (diagnostic, pas une preuve)

- Pertinence sujet : 0.55 · Contenu technique : 0.44 · Lien Roblox : oui
- Termes techniques repérés : surfaceappearance, texture, textures, performance, decal
