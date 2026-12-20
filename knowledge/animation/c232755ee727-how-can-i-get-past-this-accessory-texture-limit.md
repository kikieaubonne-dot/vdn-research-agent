---
id: "vdn-c232755ee727"
title: "How Can I Get Past This \"Accessory Texture Limit\"?"
domain: "animation"
subdomain: "rigging"
status: "documente"
tested_in_studio: "non"
confidence: "moyenne"
confidence_reason: "8 passages techniques dont 5 avec action et objet identifiables, source de niveau 1 (réponse du personnel Roblox / doc officielle) ; indice technique seulement, procédure complète non garantie ; aucun test dans Roblox Studio."
engine_version: "inconnue"
source_tier: 1
provider: "devforum"
official: true
sources:
  - "https://devforum.roblox.com/t/2995323"
accessed: "2026-12-20"
queries:
  - "Accessory settings"
created: "2026-12-20"
updated: "2026-12-20"
tags:
  - "vdn"
  - "animation"
  - "rigging"
  - "documente"
staff_posts: 1
accepted_answer: true
last_posted: "2024-05-30"
---

# How Can I Get Past This "Accessory Texture Limit"?

> **Documenté** · source [Roblox DevForum](https://devforum.roblox.com/t/how-can-i-get-past-this-accessory-texture-limit/2995323) · consultée le 2026-12-20 · **non testée dans Roblox Studio**

## Objectif

Répondre à : *Accessory settings* (sujet : Rigging et skinning).

## Description technique

À rédiger à partir des extraits ci-dessous (analyse humaine ou Ollama). Rien n'est affirmé ici sans source.

## Étapes reproductibles

Instructions extraites automatiquement : procedure partielle, ordre et fonctionnement non verifies.

1. Is there a better way to export my Texture Files so that they fit better inside Roblox’s constraints? -- [Roblox DevForum](https://devforum.roblox.com/t/how-can-i-get-past-this-accessory-texture-limit/2995323)
2. The way it works is that Roblox’s Humanoid turns anything that has texture under the humanoid rig into 1 big texture sheet PNG for itself to use. -- [Roblox DevForum](https://devforum.roblox.com/t/how-can-i-get-past-this-accessory-texture-limit/2995323)
3. The quality of accessories drastically decreases the more you insert accessories with textures under a rig with humanoid because the sheet texture resolution is hard set and can’t be changed, hence it gets more compressed the more you add to it. -- [Roblox DevForum](https://devforum.roblox.com/t/how-can-i-get-past-this-accessory-texture-limit/2995323)
4. mmm do you think you could use a semi-transparent surface material and change the Meshcolor? -- [Roblox DevForum](https://devforum.roblox.com/t/how-can-i-get-past-this-accessory-texture-limit/2995323)
5. I only use SpecialMeshes due to their VertexColor property, and a SurfaceAppearance.Color property will provide the same functionality but on a MeshPart, which isn’t affected by the issue I’m experiencing here. -- [Roblox DevForum](https://devforum.roblox.com/t/how-can-i-get-past-this-accessory-texture-limit/2995323)

## Paramètres (sourcés)

Aucun paramètre chiffré trouvé dans les extraits.

## Limites connues de Roblox

- « This only happens to SpecialMeshes, and only happens when an Accessory is worn by a Rig. » — [Roblox DevForum](https://devforum.roblox.com/t/how-can-i-get-past-this-accessory-texture-limit/2995323)
- « R15 Has a bigger resolution limit and R6 has a smaller » — [Roblox DevForum](https://devforum.roblox.com/t/how-can-i-get-past-this-accessory-texture-limit/2995323)
- « I only use SpecialMeshes due to their VertexColor property, and a SurfaceAppearance.Color property will provide the same functionality but on a MeshPart, which isn’t affected by the issue I’m experiencing here. » — [Roblox DevForum](https://devforum.roblox.com/t/how-can-i-get-past-this-accessory-texture-limit/2995323)

## Extraits justificatifs

> « This only happens to SpecialMeshes, and only happens when an Accessory is worn by a Rig. »
> — [Roblox DevForum](https://devforum.roblox.com/t/how-can-i-get-past-this-accessory-texture-limit/2995323), consulté le 2026-12-20

> « Is there a better way to export my Texture Files so that they fit better inside Roblox’s constraints? »
> — [Roblox DevForum](https://devforum.roblox.com/t/how-can-i-get-past-this-accessory-texture-limit/2995323), consulté le 2026-12-20

> « I feel like solving my question is a better solution than solving yours, which likely includes a hacky workaround or increased memory from bigger texture sizes. »
> — [Roblox DevForum](https://devforum.roblox.com/t/how-can-i-get-past-this-accessory-texture-limit/2995323), consulté le 2026-12-20

> « R15 Has a bigger resolution limit and R6 has a smaller »
> — [Roblox DevForum](https://devforum.roblox.com/t/how-can-i-get-past-this-accessory-texture-limit/2995323), consulté le 2026-12-20

> « The way it works is that Roblox’s Humanoid turns anything that has texture under the humanoid rig into 1 big texture sheet PNG for itself to use. »
> — [Roblox DevForum](https://devforum.roblox.com/t/how-can-i-get-past-this-accessory-texture-limit/2995323), consulté le 2026-12-20

> « The quality of accessories drastically decreases the more you insert accessories with textures under a rig with humanoid because the sheet texture resolution is hard set and can’t be changed, hence it gets more compressed the more you add to it. »
> — [Roblox DevForum](https://devforum.roblox.com/t/how-can-i-get-past-this-accessory-texture-limit/2995323), consulté le 2026-12-20

> « mmm do you think you could use a semi-transparent surface material and change the Meshcolor? »
> — [Roblox DevForum](https://devforum.roblox.com/t/how-can-i-get-past-this-accessory-texture-limit/2995323), consulté le 2026-12-20

> « I only use SpecialMeshes due to their VertexColor property, and a SurfaceAppearance.Color property will provide the same functionality but on a MeshPart, which isn’t affected by the issue I’m experiencing here. »
> — [Roblox DevForum](https://devforum.roblox.com/t/how-can-i-get-past-this-accessory-texture-limit/2995323), consulté le 2026-12-20


## Problèmes connus

À compléter.

## Alternatives

À compléter.

## Tests dans Roblox Studio

- Testé : **non**
- Conditions : —
- Résultat : —

## Questions ouvertes

- Quels réglages exacts (valeurs, propriétés) pour « Accessory settings » ?
- Le résultat tient-il de nuit, à la lampe torche, sur mobile ?

## Scores (diagnostic, pas une preuve)

- Pertinence sujet : 0.5 · Contenu technique : 1.0 · Lien Roblox : oui
- Termes techniques repérés : surfaceappearance, meshpart, rig, material, texture, textures, fbx, export, resolution
