---
id: "vdn-1a0f40b62446"
title: "Repex13/blender-roblox-morph-tools — Blender scripts that turn rigged characters into Roblox R15 morphs: clean, scale, map bones, fix weights, export FBX and ve"
domain: "animation"
subdomain: "rigging"
status: "candidat"
tested_in_studio: "non"
confidence: "faible"
confidence_reason: "8 passage(s) technique(s), 4 instruction(s) explicite(s) repérée(s), source de niveau 3 ; procédure à approfondir et à tester."
engine_version: "inconnue"
source_tier: 3
provider: "github"
official: false
sources:
  - "https://github.com/repex13/blender-roblox-morph-tools"
accessed: "2026-12-14"
queries:
  - "Blender rig R15 export"
created: "2026-12-14"
updated: "2026-12-14"
tags:
  - "vdn"
  - "animation"
  - "rigging"
  - "candidat"
stars: 1
pushed: "2026-11-21"
---

# Repex13/blender-roblox-morph-tools — Blender scripts that turn rigged characters into Roblox R15 morphs: clean, scale, map bones, fix weights, export FBX and ve

> **Candidat** · source [GitHub](https://github.com/Repex13/blender-roblox-morph-tools) · consultée le 2026-12-14 · **non testée dans Roblox Studio**

## Objectif

Répondre à : *Blender rig R15 export* (sujet : Rigging et skinning).

## Description technique

À rédiger à partir des extraits ci-dessous (analyse humaine ou Ollama). Rien n'est affirmé ici sans source.

## Étapes reproductibles

Instructions extraites automatiquement : procedure partielle, ordre et fonctionnement non verifies.

1. Blender scripts that turn rigged characters into Roblox R15 morphs: clean, scale, map bones, fix weights, export FBX and verify. -- [GitHub](https://github.com/Repex13/blender-roblox-morph-tools)
2. "$B" -b --python scripts/export_fbx.py -- work/weighted.blend --out export/model.fbx -- [GitHub](https://github.com/Repex13/blender-roblox-morph-tools)
3. "$B" -b --python scripts/verify.py -- export/model.fbx -- [GitHub](https://github.com/Repex13/blender-roblox-morph-tools)
4. Open the 3D Importer and choose `export/model.fbx`. -- [GitHub](https://github.com/Repex13/blender-roblox-morph-tools)

## Paramètres (sourcés)

- « | `scripts/weights.py` | Limits every vertex to 4 bone influences and normalizes the weights. » — [GitHub](https://github.com/Repex13/blender-roblox-morph-tools)
- « | `scripts/materials.py` | Lists textures, flags materials that need `SurfaceAppearance.AlphaMode = Transparency`, and can copy every texture into one folder for uploading. » — [GitHub](https://github.com/Repex13/blender-roblox-morph-tools)
- « | `scripts/verify.py` | Checks a `.blend` or the exported FBX: all 16 R15 bones, a single `HumanoidRootPart` root, ≤ 4 influences, every vertex weighted, ≤ 20,000 triangles per mesh, feet on the ground. » — [GitHub](https://github.com/Repex13/blender-roblox-morph-tools)

## Limites connues de Roblox

Aucune limite explicite trouvée dans les extraits.

## Extraits justificatifs

> « Blender scripts that turn rigged characters into Roblox R15 morphs: clean, scale, map bones, fix weights, export FBX and verify. »
> — [GitHub](https://github.com/Repex13/blender-roblox-morph-tools), consulté le 2026-12-14

> « They automate the steps I repeat on every conversion: clean up the import, scale it to Roblox size, rename the rig to R15, keep skinning within Roblox's limits, export, and check the result before it ever reaches Studio. »
> — [GitHub](https://github.com/Repex13/blender-roblox-morph-tools), consulté le 2026-12-14

> « | `scripts/weights.py` | Limits every vertex to 4 bone influences and normalizes the weights. »
> — [GitHub](https://github.com/Repex13/blender-roblox-morph-tools), consulté le 2026-12-14

> « | `scripts/materials.py` | Lists textures, flags materials that need `SurfaceAppearance.AlphaMode = Transparency`, and can copy every texture into one folder for uploading. »
> — [GitHub](https://github.com/Repex13/blender-roblox-morph-tools), consulté le 2026-12-14

> « | `scripts/verify.py` | Checks a `.blend` or the exported FBX: all 16 R15 bones, a single `HumanoidRootPart` root, ≤ 4 influences, every vertex weighted, ≤ 20,000 triangles per mesh, feet on the ground. »
> — [GitHub](https://github.com/Repex13/blender-roblox-morph-tools), consulté le 2026-12-14

> « "$B" -b --python scripts/export_fbx.py -- work/weighted.blend --out export/model.fbx »
> — [GitHub](https://github.com/Repex13/blender-roblox-morph-tools), consulté le 2026-12-14

> « "$B" -b --python scripts/verify.py -- export/model.fbx »
> — [GitHub](https://github.com/Repex13/blender-roblox-morph-tools), consulté le 2026-12-14

> « Open the 3D Importer and choose `export/model.fbx`. »
> — [GitHub](https://github.com/Repex13/blender-roblox-morph-tools), consulté le 2026-12-14


## Problèmes connus

À compléter.

## Alternatives

À compléter.

## Tests dans Roblox Studio

- Testé : **non**
- Conditions : —
- Résultat : —

## Questions ouvertes

- Quelles limites Roblox (performances, rendu à distance, appareils) pour « Blender rig R15 export » ?
- Le résultat tient-il de nuit, à la lampe torche, sur mobile ?

## Scores (diagnostic, pas une preuve)

- Pertinence sujet : 1.0 · Contenu technique : 1.0 · Lien Roblox : oui
- Termes techniques repérés : surfaceappearance, alphamode, transparency, triangle, triangles, vertex, vertices, skinned, skinning, bone, bones, rig, material, texture, textures
