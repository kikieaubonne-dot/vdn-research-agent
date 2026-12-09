---
id: "vdn-632bada61e33"
title: "MrChickenRocket/sdf-procedural-toolkit — Procedural signed-distance-field (SDF) mesh toolkit for Roblox: primitives in, MeshPart out. Two meshers (v1 smooth Sur"
domain: "rendering"
subdomain: "rendering"
status: "candidat"
tested_in_studio: "non"
confidence: "faible"
confidence_reason: "7 passage(s) technique(s), 1 instruction(s) explicite(s) repérée(s), source de niveau 3 ; procédure à approfondir et à tester."
engine_version: "inconnue"
source_tier: 3
provider: "github"
official: false
sources:
  - "https://github.com/mrchickenrocket/sdf-procedural-toolkit"
accessed: "2026-12-09"
queries:
  - "MeshPart limitations"
created: "2026-12-09"
updated: "2026-12-09"
tags:
  - "vdn"
  - "rendering"
  - "rendering"
  - "candidat"
stars: 3
pushed: "2026-06-20"
license: "MIT"
---

# MrChickenRocket/sdf-procedural-toolkit — Procedural signed-distance-field (SDF) mesh toolkit for Roblox: primitives in, MeshPart out. Two meshers (v1 smooth Sur

> **Candidat** · source [GitHub](https://github.com/MrChickenRocket/sdf-procedural-toolkit) · consultée le 2026-12-09 · **non testée dans Roblox Studio**

## Objectif

Répondre à : *MeshPart limitations* (sujet : Rendu PBR et maillages).

## Description technique

À rédiger à partir des extraits ci-dessous (analyse humaine ou Ollama). Rien n'est affirmé ici sans source.

## Étapes reproductibles

Instructions extraites automatiquement : procedure partielle, ordre et fonctionnement non verifies.

1. for skinned meshes that must deform, route the bake single-step. -- [GitHub](https://github.com/MrChickenRocket/sdf-procedural-toolkit)

## Paramètres (sourcés)

- « { smoothBlend = 2, renderFidelity = Enum.RenderFidelity.Precise, » — [GitHub](https://github.com/MrChickenRocket/sdf-procedural-toolkit)
- « collisionFidelity = Enum.CollisionFidelity.Box } » — [GitHub](https://github.com/MrChickenRocket/sdf-procedural-toolkit)

## Limites connues de Roblox

Aucune limite explicite trouvée dans les extraits.

## Extraits justificatifs

> « ├── ReplicatedAttributeRebake.luau ← re-bake on server-driven attrs »
> — [GitHub](https://github.com/MrChickenRocket/sdf-procedural-toolkit), consulté le 2026-12-09

> « - `ReplicatedFirst/Examples/EvalSet` — one-click eval-set bake »
> — [GitHub](https://github.com/MrChickenRocket/sdf-procedural-toolkit), consulté le 2026-12-09

> « ## Quickstart 1 — one-shot bake (no ProceduralModel) »
> — [GitHub](https://github.com/MrChickenRocket/sdf-procedural-toolkit), consulté le 2026-12-09

> « { smoothBlend = 2, renderFidelity = Enum.RenderFidelity.Precise, »
> — [GitHub](https://github.com/MrChickenRocket/sdf-procedural-toolkit), consulté le 2026-12-09

> « collisionFidelity = Enum.CollisionFidelity.Box } »
> — [GitHub](https://github.com/MrChickenRocket/sdf-procedural-toolkit), consulté le 2026-12-09

> « - **Skinning caveat:** there is a current Roblox regression where the two-step bake »
> — [GitHub](https://github.com/MrChickenRocket/sdf-procedural-toolkit), consulté le 2026-12-09

> « for skinned meshes that must deform, route the bake single-step. »
> — [GitHub](https://github.com/MrChickenRocket/sdf-procedural-toolkit), consulté le 2026-12-09


## Problèmes connus

À compléter.

## Alternatives

À compléter.

## Tests dans Roblox Studio

- Testé : **non**
- Conditions : —
- Résultat : —

## Questions ouvertes

- Quelles limites Roblox (performances, rendu à distance, appareils) pour « MeshPart limitations » ?
- Le résultat tient-il de nuit, à la lampe torche, sur mobile ?

## Scores (diagnostic, pas une preuve)

- Pertinence sujet : 0.8 · Contenu technique : 1.0 · Lien Roblox : oui
- Termes techniques repérés : meshpart, bake, baking, triangle, vertex, skinned, skinning, bone, foliage, renderfidelity, collisionfidelity, resolution
