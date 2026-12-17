---
id: "vdn-ca8b5eaca0f1"
title: "njanakiev/blender-scripting — Introduction to blender scripting"
domain: "animation"
subdomain: "rigging"
status: "candidat"
tested_in_studio: "non"
confidence: "faible"
confidence_reason: "8 passage(s) technique(s), 1 instruction(s) explicite(s) repérée(s), source de niveau 3 ; procédure à approfondir et à tester."
engine_version: "inconnue"
source_tier: 3
provider: "github"
official: false
sources:
  - "https://github.com/njanakiev/blender-scripting"
accessed: "2026-12-17"
queries:
  - "Blender rig R15 tutorial"
created: "2026-12-17"
updated: "2026-12-17"
tags:
  - "vdn"
  - "animation"
  - "rigging"
  - "candidat"
stars: 823
pushed: "2021-09-28"
license: "MIT"
---

# njanakiev/blender-scripting — Introduction to blender scripting

> **Candidat** · source [GitHub](https://github.com/njanakiev/blender-scripting) · consultée le 2026-12-17 · **non testée dans Roblox Studio**

## Objectif

Répondre à : *Blender rig R15 tutorial* (sujet : Rigging et skinning).

## Description technique

À rédiger à partir des extraits ci-dessous (analyse humaine ou Ollama). Rien n'est affirmé ici sans source.

## Étapes reproductibles

Instructions extraites automatiquement : procedure partielle, ordre et fonctionnement non verifies.

1. Then the subdivision surface modifier is added to the object to increase the resolution of the mesh and afterwards all the faces of the object are set to a smooth shading -- [GitHub](https://github.com/njanakiev/blender-scripting)

## Paramètres (sourcés)

- « mat = bpy.data.materials.new('Material') » — [GitHub](https://github.com/njanakiev/blender-scripting)
- « texture = bpy.data.textures.new('Texture', 'MUSGRAVE') » — [GitHub](https://github.com/njanakiev/blender-scripting)
- « bumptex = bpy.data.textures.new('BumpMapTexture', 'CLOUDS') » — [GitHub](https://github.com/njanakiev/blender-scripting)

## Limites connues de Roblox

Aucune limite explicite trouvée dans les extraits.

## Extraits justificatifs

> « Then the subdivision surface modifier is added to the object to increase the resolution of the mesh and afterwards all the faces of the object are set to a smooth shading »
> — [GitHub](https://github.com/njanakiev/blender-scripting), consulté le 2026-12-17

> « In order to create a material for the tetrahedron the material is assigned as shown here: »
> — [GitHub](https://github.com/njanakiev/blender-scripting), consulté le 2026-12-17

> « mat = bpy.data.materials.new('Material') »
> — [GitHub](https://github.com/njanakiev/blender-scripting), consulté le 2026-12-17

> « # Append frame change handler on frame change for playback and rendering (before) »
> — [GitHub](https://github.com/njanakiev/blender-scripting), consulté le 2026-12-17

> « texture = bpy.data.textures.new('Texture', 'MUSGRAVE') »
> — [GitHub](https://github.com/njanakiev/blender-scripting), consulté le 2026-12-17

> « # Create displace modifier and apply texture »
> — [GitHub](https://github.com/njanakiev/blender-scripting), consulté le 2026-12-17

> « # Create Empty to control texture coordinates »
> — [GitHub](https://github.com/njanakiev/blender-scripting), consulté le 2026-12-17

> « bumptex = bpy.data.textures.new('BumpMapTexture', 'CLOUDS') »
> — [GitHub](https://github.com/njanakiev/blender-scripting), consulté le 2026-12-17


## Problèmes connus

À compléter.

## Alternatives

À compléter.

## Tests dans Roblox Studio

- Testé : **non**
- Conditions : —
- Résultat : —

## Questions ouvertes

- Quelles limites Roblox (performances, rendu à distance, appareils) pour « Blender rig R15 tutorial » ?
- Le résultat tient-il de nuit, à la lampe torche, sur mobile ?

## Scores (diagnostic, pas une preuve)

- Pertinence sujet : 0.75 · Contenu technique : 1.0 · Lien Roblox : oui
- Termes techniques repérés : material, texture, textures, render, rendering, import, animation, resolution
