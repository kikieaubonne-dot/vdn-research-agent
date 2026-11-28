---
id: "vdn-0c93fca2be8e"
title: "Godlander/objmc — A tool to bypass Minecraft Java Edition model limits by baking vertex data into texture."
domain: "animation"
subdomain: "blender_animation"
status: "candidat"
tested_in_studio: "non"
confidence: "faible"
confidence_reason: "8 passage(s) technique(s), 1 instruction(s) explicite(s) repérée(s), source de niveau 3 ; procédure à approfondir et à tester."
engine_version: "inconnue"
source_tier: 3
provider: "github"
official: false
sources:
  - "https://github.com/godlander/objmc"
accessed: "2026-11-28"
queries:
  - "animation priority blending tutorial"
created: "2026-11-28"
updated: "2026-11-28"
tags:
  - "vdn"
  - "animation"
  - "blender_animation"
  - "candidat"
stars: 649
pushed: "2026-02-19"
license: "MIT"
---

# Godlander/objmc — A tool to bypass Minecraft Java Edition model limits by baking vertex data into texture.

> **Candidat** · source [GitHub](https://github.com/Godlander/objmc) · consultée le 2026-11-28 · **non testée dans Roblox Studio**

## Objectif

Répondre à : *animation priority blending tutorial* (sujet : Animations Blender vers Roblox).

## Description technique

À rédiger à partir des extraits ci-dessous (analyse humaine ou Ollama). Rien n'est affirmé ici sans source.

## Étapes reproductibles

Instructions extraites automatiquement : procedure partielle, ordre et fonctionnement non verifies.

1. `offset` and `scale`: just adds & multiplies vertex positions before encoding, so you dont have to re-export the model. -- [GitHub](https://github.com/Godlander/objmc)

## Paramètres (sourcés)

- « a objmc entity model with 20k faces should expect similar performance to rendering 556 NoAI zombies on the screen. » — [GitHub](https://github.com/Godlander/objmc)
- « similarly, a objmc block model with 20k faces should expect similar performance to rendering 3333 blocks on screen, *without any culling*. » — [GitHub](https://github.com/Godlander/objmc)

## Limites connues de Roblox

- « model geometry complexity is limited per skin, and textures must be 32x32 » — [GitHub](https://github.com/Godlander/objmc)

## Extraits justificatifs

> « these must have same number of vertices if used in same animation. »
> — [GitHub](https://github.com/Godlander/objmc), consulté le 2026-11-28

> « the minimum size is 8x8, but a wider texture is recommended if model has a lot of vertices or is animated. »
> — [GitHub](https://github.com/Godlander/objmc), consulté le 2026-11-28

> « `offset` and `scale`: just adds & multiplies vertex positions before encoding, so you dont have to re-export the model. »
> — [GitHub](https://github.com/Godlander/objmc), consulté le 2026-11-28

> « *for custom entity model rotation and controllable animation to work, the model has to be an item with overlay color, like Potion or dyed Leather Armor (can use `CustomModelData`).* »
> — [GitHub](https://github.com/Godlander/objmc), consulté le 2026-11-28

> « model geometry complexity is limited per skin, and textures must be 32x32 »
> — [GitHub](https://github.com/Godlander/objmc), consulté le 2026-11-28

> « a objmc entity model with 20k faces should expect similar performance to rendering 556 NoAI zombies on the screen. »
> — [GitHub](https://github.com/Godlander/objmc), consulté le 2026-11-28

> « similarly, a objmc block model with 20k faces should expect similar performance to rendering 3333 blocks on screen, *without any culling*. »
> — [GitHub](https://github.com/Godlander/objmc), consulté le 2026-11-28

> « there is no support for stitching multiple textures. »
> — [GitHub](https://github.com/Godlander/objmc), consulté le 2026-11-28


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

- Pertinence sujet : 0.625 · Contenu technique : 1.0 · Lien Roblox : oui
- Termes techniques repérés : uv, atlas, bake, baking, vertex, vertices, material, texture, textures, performance, rendering, export, animation
