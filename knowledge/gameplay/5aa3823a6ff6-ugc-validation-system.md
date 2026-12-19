---
id: "vdn-5aa3823a6ff6"
title: "UGC validation system"
domain: "gameplay"
subdomain: "immersive_gameplay"
status: "documente"
tested_in_studio: "non"
confidence: "moyenne"
confidence_reason: "8 passages techniques dont 2 avec action et objet identifiables, source de niveau 1 (réponse du personnel Roblox / doc officielle) ; indice technique seulement, procédure complète non garantie ; aucun test dans Roblox Studio."
engine_version: "inconnue"
source_tier: 1
provider: "roblox_docs"
official: true
sources:
  - "https://create.roblox.com/docs/marketplace/validation-system"
accessed: "2026-12-19"
queries:
  - "stealth detection system tutorial Roblox Studio implementation compatibility"
created: "2026-12-19"
updated: "2026-12-19"
tags:
  - "vdn"
  - "gameplay"
  - "immersive_gameplay"
  - "documente"
---

# UGC validation system

> **Documenté** · source [Documentation Roblox](https://create.roblox.com/docs/en-us/marketplace/validation-system.md) · consultée le 2026-12-19 · **non testée dans Roblox Studio**

## Objectif

Répondre à : *stealth detection system tutorial Roblox Studio implementation compatibility* (sujet : Gameplay immersif et infiltration).

## Description technique

À rédiger à partir des extraits ci-dessous (analyse humaine ou Ollama). Rien n'est affirmé ici sans source.

## Étapes reproductibles

Instructions extraites automatiquement : procedure partielle, ordre et fonctionnement non verifies.

1. | **Rigging / skinning** | <ul><li>Bodies and layered accessories must include skinning data</li><li>Rigid accessories must not include skinning data</li><li>Skin weight count must match vertex count</li></ul> | -- [Documentation Roblox](https://create.roblox.com/docs/en-us/marketplace/validation-system.md)
2. Please verify the values match.` | This error fires when two or more `Class.MeshPart` instances within the same upload have different **AvatarPartScaleType** values, such as one set to `Classic` and another to `ProportionsNormal`.<br><br>To fix it, ensure every `Class.MeshPart` in the asset has an identical **AvatarPartScaleType** `Class.StringValue` child. -- [Documentation Roblox](https://create.roblox.com/docs/en-us/marketplace/validation-system.md)

## Paramètres (sourcés)

Aucun paramètre chiffré trouvé dans les extraits.

## Limites connues de Roblox

- « | **Texture / materials** | <ul><li>Max resolution</li><li>Valid UV maps</li><li>PBR texture validation for `Class.SurfaceAppearance` objects</li><li>If the asset contains any invalid vertex colors</li></ul> | » — [Documentation Roblox](https://create.roblox.com/docs/en-us/marketplace/validation-system.md)

## Extraits justificatifs

> « For requirements and upload steps specific to locomotion animations, see [Create and publish animation packs](/docs/en-us/avatar/animation-packs.md). »
> — [Documentation Roblox](https://create.roblox.com/docs/en-us/marketplace/validation-system.md), consulté le 2026-12-19

> « | **Texture / materials** | <ul><li>Max resolution</li><li>Valid UV maps</li><li>PBR texture validation for `Class.SurfaceAppearance` objects</li><li>If the asset contains any invalid vertex colors</li></ul> | »
> — [Documentation Roblox](https://create.roblox.com/docs/en-us/marketplace/validation-system.md), consulté le 2026-12-19

> « | **Rigging / skinning** | <ul><li>Bodies and layered accessories must include skinning data</li><li>Rigid accessories must not include skinning data</li><li>Skin weight count must match vertex count</li></ul> | »
> — [Documentation Roblox](https://create.roblox.com/docs/en-us/marketplace/validation-system.md), consulté le 2026-12-19

> « | **Inner and outer cages** | <ul><li>All body parts must include cages for full-body validation</li><li>Cage mesh must closely match the render mesh</li><li>Render mesh must be inside outer cage</li><li>Cage UVs must match Roblox's provided [cage templates](/docs/en-us/avatar/resources.md#project-files)</li></ul> | »
> — [Documentation Roblox](https://create.roblox.com/docs/en-us/marketplace/validation-system.md), consulté le 2026-12-19

> « | **Dynamic head** | <ul><li>At least 17 FACS poses</li><li>Cage landmark projection onto the head mesh</li><li>Facial animation detection: landmarks must move for blink, mouth opening, and happy/sad expressions</li></ul> | »
> — [Documentation Roblox](https://create.roblox.com/docs/en-us/marketplace/validation-system.md), consulté le 2026-12-19

> « Please fix the animation.` | This error triggers when a `Class.NumberValue` named **Weight** inside the animation hierarchy has a value of zero or below.<br><br>To fix it, open your animation asset and set the **Weight** value to a positive number (typically `1.0`). »
> — [Documentation Roblox](https://create.roblox.com/docs/en-us/marketplace/validation-system.md), consulté le 2026-12-19

> « Please verify the values match.` | This error fires when two or more `Class.MeshPart` instances within the same upload have different **AvatarPartScaleType** values, such as one set to `Classic` and another to `ProportionsNormal`.<br><br>To fix it, ensure every `Class.MeshPart` in the asset has an identical **AvatarPartScaleType** `Class.StringValue` child. »
> — [Documentation Roblox](https://create.roblox.com/docs/en-us/marketplace/validation-system.md), consulté le 2026-12-19

> « Each `Class.MeshPart` in a multi-part asset must declare the same **AvatarPartScaleType** so the system knows which size bounds to enforce. »
> — [Documentation Roblox](https://create.roblox.com/docs/en-us/marketplace/validation-system.md), consulté le 2026-12-19


## Problèmes connus

À compléter.

## Alternatives

À compléter.

## Tests dans Roblox Studio

- Testé : **non**
- Conditions : —
- Résultat : —

## Questions ouvertes

- Quels réglages exacts (valeurs, propriétés) pour « stealth detection system tutorial Roblox Studio implementation compatibility » ?
- Le résultat tient-il de nuit, à la lampe torche, sur mobile ?

## Scores (diagnostic, pas une preuve)

- Pertinence sujet : 0.5 · Contenu technique : 1.0 · Lien Roblox : oui
- Termes techniques repérés : surfaceappearance, meshpart, uv, transparency, triangle, triangles, vertex, vertices, skinned, skinning, bone, bones, rig, lighting, texture
