---
id: "vdn-ff27e74c6764"
title: "ItsCubeTime/FastPBR — Fast PBR Viewport Render is a tool that lets you fetch curvature, AO, normal maps, transparency, matID and height from the camera youre cu"
domain: "rendering"
subdomain: "rendering"
status: "candidat"
tested_in_studio: "non"
confidence: "faible"
confidence_reason: "8 passage(s) technique(s), 2 instruction(s) explicite(s) repérée(s), source de niveau 3 ; procédure à approfondir et à tester."
engine_version: "inconnue"
source_tier: 3
provider: "github"
official: false
sources:
  - "https://github.com/itscubetime/fastpbr"
accessed: "2026-12-01"
queries:
  - "SurfaceAppearance settings"
created: "2026-12-01"
updated: "2026-12-01"
tags:
  - "vdn"
  - "rendering"
  - "rendering"
  - "candidat"
stars: 26
pushed: "2023-04-24"
---

# ItsCubeTime/FastPBR — Fast PBR Viewport Render is a tool that lets you fetch curvature, AO, normal maps, transparency, matID and height from the camera youre cu

> **Candidat** · source [GitHub](https://github.com/ItsCubeTime/FastPBR) · consultée le 2026-12-01 · **non testée dans Roblox Studio**

## Objectif

Répondre à : *SurfaceAppearance settings* (sujet : Rendu PBR et maillages).

## Description technique

À rédiger à partir des extraits ci-dessous (analyse humaine ou Ollama). Rien n'est affirmé ici sans source.

## Étapes reproductibles

Instructions extraites automatiquement : procedure partielle, ordre et fonctionnement non verifies.

1. In other words, you cant bake using a target mesh based on another mesh's UV. -- [GitHub](https://github.com/ItsCubeTime/FastPBR)
2. This has very little to do with PBR however :P , but is useful for when preparing your geometry for export using something like FBX or glTF. -- [GitHub](https://github.com/ItsCubeTime/FastPBR)

## Paramètres (sourcés)

- « It works by modifying your render settings and renderer (it uses Eevee and workbench for maximum performance), it can render out several 4K maps in the matter of seconds, making it versatile and useable for projects where you need to do a lot of rendering (and hence cant afford any time lost for waiting). » — [GitHub](https://github.com/ItsCubeTime/FastPBR)

## Limites connues de Roblox

- « It works by modifying your render settings and renderer (it uses Eevee and workbench for maximum performance), it can render out several 4K maps in the matter of seconds, making it versatile and useable for projects where you need to do a lot of rendering (and hence cant afford any time lost for waiting). » — [GitHub](https://github.com/ItsCubeTime/FastPBR)
- « * Can only bake from a single perspective (of which you choose) as the addon uses Eevee and workbench to perform the bakes. » — [GitHub](https://github.com/ItsCubeTime/FastPBR)

## Extraits justificatifs

> « Therefore its extremely flexible as "what you see is what you get" and as you can use it ANYWHERE to render ANY sort of geometry or scene. »
> — [GitHub](https://github.com/ItsCubeTime/FastPBR), consulté le 2026-12-01

> « It works by modifying your render settings and renderer (it uses Eevee and workbench for maximum performance), it can render out several 4K maps in the matter of seconds, making it versatile and useable for projects where you need to do a lot of rendering (and hence cant afford any time lost for waiting). »
> — [GitHub](https://github.com/ItsCubeTime/FastPBR), consulté le 2026-12-01

> « * Can only bake from a single perspective (of which you choose) as the addon uses Eevee and workbench to perform the bakes. »
> — [GitHub](https://github.com/ItsCubeTime/FastPBR), consulté le 2026-12-01

> « In other words, you cant bake using a target mesh based on another mesh's UV. »
> — [GitHub](https://github.com/ItsCubeTime/FastPBR), consulté le 2026-12-01

> « * Bake any visible geometry, could be curves, text, objects w modifiers (etc). »
> — [GitHub](https://github.com/ItsCubeTime/FastPBR), consulté le 2026-12-01

> « * Supports baking geometry that has Z fighting (the Z fighting wont show in the renders) as well as geometry with inverted normals (the addon tries to automatically detect inverted normals and corrects them once found through a fast post process filter). »
> — [GitHub](https://github.com/ItsCubeTime/FastPBR), consulté le 2026-12-01

> « It lets you fetch data like the image resolution, folder name, file type (etc) and insert such data anywhere in the path that you want to export your images to or the images names themselves. »
> — [GitHub](https://github.com/ItsCubeTime/FastPBR), consulté le 2026-12-01

> « This has very little to do with PBR however :P , but is useful for when preparing your geometry for export using something like FBX or glTF. »
> — [GitHub](https://github.com/ItsCubeTime/FastPBR), consulté le 2026-12-01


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

- Pertinence sujet : 0.65 · Contenu technique : 1.0 · Lien Roblox : oui
- Termes techniques repérés : roughness, uv, bake, baking, transparency, lighting, material, texture, textures, performance, render, rendering, fbx, export, resolution
