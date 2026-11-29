---
id: "vdn-c5bd1abd9ad5"
title: "berkan6/texferry — Texture transfer and high-to-low baking for Blender 4.5. Explicit source and target pickers, PBR maps, tangent normals and cage projection."
domain: "rendering"
subdomain: "rendering"
status: "candidat"
tested_in_studio: "non"
confidence: "faible"
confidence_reason: "8 passage(s) technique(s), 4 instruction(s) explicite(s) repérée(s), source de niveau 3 ; procédure à approfondir et à tester."
engine_version: "inconnue"
source_tier: 3
provider: "github"
official: false
sources:
  - "https://github.com/berkan6/texferry"
accessed: "2026-11-29"
queries:
  - "normal map baking Blender step by step implementation tutorial code"
created: "2026-11-29"
updated: "2026-11-29"
tags:
  - "vdn"
  - "rendering"
  - "rendering"
  - "candidat"
stars: 0
pushed: "2026-11-26"
license: "GPL-3.0"
---

# berkan6/texferry — Texture transfer and high-to-low baking for Blender 4.5. Explicit source and target pickers, PBR maps, tangent normals and cage projection.

> **Candidat** · source [GitHub](https://github.com/berkan6/texferry) · consultée le 2026-11-29 · **non testée dans Roblox Studio**

## Objectif

Répondre à : *normal map baking Blender step by step implementation tutorial code* (sujet : Rendu PBR et maillages).

## Description technique

À rédiger à partir des extraits ci-dessous (analyse humaine ou Ollama). Rien n'est affirmé ici sans source.

## Étapes reproductibles

Instructions extraites automatiquement : procedure partielle, ordre et fonctionnement non verifies.

1. Transfer textures between aligned meshes with different UV layouts, or bake high-poly detail onto a low-poly mesh in Blender 4.5. -- [GitHub](https://github.com/berkan6/texferry)
2. Choose **Target model**: the new-UV/low-poly model to bake ONTO. -- [GitHub](https://github.com/berkan6/texferry)
3. Click **Bake & create target material**. -- [GitHub](https://github.com/berkan6/texferry)
4. | Normal | Actual tangent-space normal bake, accounting for source geometry/normal inputs and the target UV basis | -- [GitHub](https://github.com/berkan6/texferry)

## Paramètres (sourcés)

Aucun paramètre chiffré trouvé dans les extraits.

## Limites connues de Roblox

Aucune limite explicite trouvée dans les extraits.

## Extraits justificatifs

> « Transfer textures between aligned meshes with different UV layouts, or bake high-poly detail onto a low-poly mesh in Blender 4.5. »
> — [GitHub](https://github.com/berkan6/texferry), consulté le 2026-11-29

> « - You want cage-assisted high-to-low projection without manually rebuilding bake targets for every channel. »
> — [GitHub](https://github.com/berkan6/texferry), consulté le 2026-11-29

> « If you installed the earlier local Bake Transfer preview, disable/remove it before installing TexFerry: the internal `bake_transfer` package and operator IDs are intentionally unchanged. »
> — [GitHub](https://github.com/berkan6/texferry), consulté le 2026-11-29

> « Source images and their UV/vector connections must be valid. »
> — [GitHub](https://github.com/berkan6/texferry), consulté le 2026-11-29

> « Choose **Target model**: the new-UV/low-poly model to bake ONTO. »
> — [GitHub](https://github.com/berkan6/texferry), consulté le 2026-11-29

> « Click **Bake & create target material**. »
> — [GitHub](https://github.com/berkan6/texferry), consulté le 2026-11-29

> « Files from a partially failed bake may remain in that run's separate output folder; the target is not assigned a partial result. »
> — [GitHub](https://github.com/berkan6/texferry), consulté le 2026-11-29

> « | Normal | Actual tangent-space normal bake, accounting for source geometry/normal inputs and the target UV basis | »
> — [GitHub](https://github.com/berkan6/texferry), consulté le 2026-11-29


## Problèmes connus

À compléter.

## Alternatives

À compléter.

## Tests dans Roblox Studio

- Testé : **non**
- Conditions : —
- Résultat : —

## Questions ouvertes

- Quels réglages exacts (valeurs, propriétés) pour « normal map baking Blender step by step implementation tutorial code » ?
- Quelles limites Roblox (performances, rendu à distance, appareils) pour « normal map baking Blender step by step implementation tutorial code » ?
- Le résultat tient-il de nuit, à la lampe torche, sur mobile ?

## Scores (diagnostic, pas une preuve)

- Pertinence sujet : 0.857 · Contenu technique : 1.0 · Lien Roblox : oui
- Termes techniques repérés : roughness, uv, atlas, bake, baking, transparency, vertex, shadows, lighting, material, texture, textures, render, import, resolution
