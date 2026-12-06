---
id: "vdn-6affff3163cb"
title: "Psychronic-Games/RPGReactor — Open-source, cross-platform RPG editor and modern PIXI 8 + Three.js runtime for RPG Maker MV/MZ-compatible projects: map/event/dat"
domain: "animation"
subdomain: "blender_animation"
status: "candidat"
tested_in_studio: "non"
confidence: "faible"
confidence_reason: "8 passage(s) technique(s), 4 instruction(s) explicite(s) repérée(s), source de niveau 3 ; procédure à approfondir et à tester."
engine_version: "inconnue"
source_tier: 3
provider: "github"
official: false
sources:
  - "https://github.com/psychronic-games/rpgreactor"
accessed: "2026-12-06"
queries:
  - "Keyframe tutorial Roblox Studio implementation compatibility"
created: "2026-12-06"
updated: "2026-12-06"
tags:
  - "vdn"
  - "animation"
  - "blender_animation"
  - "candidat"
stars: 63
pushed: "2026-12-03"
license: "NOASSERTION"
---

# Psychronic-Games/RPGReactor — Open-source, cross-platform RPG editor and modern PIXI 8 + Three.js runtime for RPG Maker MV/MZ-compatible projects: map/event/dat

> **Candidat** · source [GitHub](https://github.com/Psychronic-Games/RPGReactor) · consultée le 2026-12-06 · **non testée dans Roblox Studio**

## Objectif

Répondre à : *Keyframe tutorial Roblox Studio implementation compatibility* (sujet : Animations Blender vers Roblox).

## Description technique

À rédiger à partir des extraits ci-dessous (analyse humaine ou Ollama). Rien n'est affirmé ici sans source.

## Étapes reproductibles

Instructions extraites automatiquement : procedure partielle, ordre et fonctionnement non verifies.

1. The 3D category does not delete or merge existing models, but desktop users can import one validated GLB/OBJ/FBX/STL/USDZ/3MF/DXF into a new user-named `3d/<folder>/` containing `source/` and an empty `textures/`; `.blend` must first be exported. -- [GitHub](https://github.com/Psychronic-Games/RPGReactor)
2. - **Model optimization**: GLB import can cap textures at 2K, pack skin weights, reduce geometry, and reorder triangles for the GPU vertex cache. -- [GitHub](https://github.com/Psychronic-Games/RPGReactor)
3. Both presets can change geometry; aggressive reduction targets fewer triangles. -- [GitHub](https://github.com/Psychronic-Games/RPGReactor)
4. - **Animation Generator**: 76 procedural 2D animations across eight categories, including Portal, with layered composition, per-layer keyframe timelines, a 3D shape pipeline, custom textures, and export to bake-ready sprite sheets or animated GIFs. -- [GitHub](https://github.com/Psychronic-Games/RPGReactor)

## Paramètres (sourcés)

- « - **Model optimization**: GLB import can cap textures at 2K, pack skin weights, reduce geometry, and reorder triangles for the GPU vertex cache. » — [GitHub](https://github.com/Psychronic-Games/RPGReactor)

## Limites connues de Roblox

- « - [Importing older RPG Maker projects](docs/IMPORTING-LEGACY-PROJECTS.md): File › Import Project… makes a new Reactor project from a 2000, 2003, XP, VX or VX Ace game; what converts and what the format cannot hold. » — [GitHub](https://github.com/Psychronic-Games/RPGReactor)
- « - **Project-wide Resource Manager**: browse locale-sorted nested MZ/Reactor image, audio, effect, movie, font, icon, and 3D assets; preview media and orbit/zoom models through Reactor3D; batch-import safely on desktop; multi-select nested exports with Ctrl/Cmd or Shift; export decrypted bytes from encrypted projects; and delete only after path, project-lock, and symlink checks. » — [GitHub](https://github.com/Psychronic-Games/RPGReactor)
- « The 3D category does not delete or merge existing models, but desktop users can import one validated GLB/OBJ/FBX/STL/USDZ/3MF/DXF into a new user-named `3d/<folder>/` containing `source/` and an empty `textures/`; `.blend` must first be exported. » — [GitHub](https://github.com/Psychronic-Games/RPGReactor)

## Extraits justificatifs

> « - [Importing older RPG Maker projects](docs/IMPORTING-LEGACY-PROJECTS.md): File › Import Project… makes a new Reactor project from a 2000, 2003, XP, VX or VX Ace game; what converts and what the format cannot hold. »
> — [GitHub](https://github.com/Psychronic-Games/RPGReactor), consulté le 2026-12-06

> « - **Project-wide Resource Manager**: browse locale-sorted nested MZ/Reactor image, audio, effect, movie, font, icon, and 3D assets; preview media and orbit/zoom models through Reactor3D; batch-import safely on desktop; multi-select nested exports with Ctrl/Cmd or Shift; export decrypted bytes from encrypted projects; and delete only after path, project-lock, and symlink checks. »
> — [GitHub](https://github.com/Psychronic-Games/RPGReactor), consulté le 2026-12-06

> « The 3D category does not delete or merge existing models, but desktop users can import one validated GLB/OBJ/FBX/STL/USDZ/3MF/DXF into a new user-named `3d/<folder>/` containing `source/` and an empty `textures/`; `.blend` must first be exported. »
> — [GitHub](https://github.com/Psychronic-Games/RPGReactor), consulté le 2026-12-06

> « - **Model optimization**: GLB import can cap textures at 2K, pack skin weights, reduce geometry, and reorder triangles for the GPU vertex cache. »
> — [GitHub](https://github.com/Psychronic-Games/RPGReactor), consulté le 2026-12-06

> « Both presets can change geometry; aggressive reduction targets fewer triangles. »
> — [GitHub](https://github.com/Psychronic-Games/RPGReactor), consulté le 2026-12-06

> « Separate distance-level file generation is disabled in both presets, while the runtime still supports existing authored LOD files. »
> — [GitHub](https://github.com/Psychronic-Games/RPGReactor), consulté le 2026-12-06

> « - **Quests and BGM sequences**: author quests in the database, import VisuStella/Yanfly/GS definitions, and manage objectives through events. »
> — [GitHub](https://github.com/Psychronic-Games/RPGReactor), consulté le 2026-12-06

> « - **Animation Generator**: 76 procedural 2D animations across eight categories, including Portal, with layered composition, per-layer keyframe timelines, a 3D shape pipeline, custom textures, and export to bake-ready sprite sheets or animated GIFs. »
> — [GitHub](https://github.com/Psychronic-Games/RPGReactor), consulté le 2026-12-06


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

- Pertinence sujet : 0.75 · Contenu technique : 1.0 · Lien Roblox : oui
- Termes techniques repérés : lod, bake, triangles, vertex, rig, shadow, shadows, lighting, texture, textures, rendering, fbx, export, import, animation
