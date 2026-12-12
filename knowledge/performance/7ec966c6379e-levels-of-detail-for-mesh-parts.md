---
id: "vdn-7ec966c6379e"
title: "Levels of Detail for Mesh Parts"
domain: "performance"
subdomain: "performance"
status: "documente"
tested_in_studio: "non"
confidence: "faible"
confidence_reason: "8 passages techniques dont 6 avec action et objet identifiables, source de niveau 2 ; indice technique seulement, procédure complète non garantie ; aucun test dans Roblox Studio."
engine_version: "inconnue"
source_tier: 2
provider: "devforum"
official: false
sources:
  - "https://devforum.roblox.com/t/280769"
accessed: "2026-12-12"
queries:
  - "instance streaming level detail step by step implementation tutorial code Roblox Studio implementation compatibility"
created: "2026-12-12"
updated: "2026-12-12"
tags:
  - "vdn"
  - "performance"
  - "performance"
  - "documente"
staff_posts: 0
accepted_answer: false
last_posted: "2019-07-22"
---

# Levels of Detail for Mesh Parts

> **Documenté** · source [Roblox DevForum](https://devforum.roblox.com/t/levels-of-detail-for-mesh-parts/280769) · consultée le 2026-12-12 · **non testée dans Roblox Studio**

## Objectif

Répondre à : *instance streaming level detail step by step implementation tutorial code Roblox Studio implementation compatibility* (sujet : Performances et niveaux de détail).

## Description technique

À rédiger à partir des extraits ci-dessous (analyse humaine ou Ollama). Rien n'est affirmé ici sans source.

## Étapes reproductibles

Instructions extraites automatiquement : procedure partielle, ordre et fonctionnement non verifies.

1. To activate mesh LoD, set the RenderFidelity property of the MeshPart to “Automatic”. -- [Roblox DevForum](https://devforum.roblox.com/t/levels-of-detail-for-mesh-parts/280769)
2. IMPORTANT: Newly-imported meshes are LoD-compatible by default, but if you choose to use LoD for an older mesh from the toolbox or a mesh you had imported before last week, that MeshPart will get a new MeshID. -- [Roblox DevForum](https://devforum.roblox.com/t/levels-of-detail-for-mesh-parts/280769)
3. The property value will change but LOD switching will not be activated. -- [Roblox DevForum](https://devforum.roblox.com/t/levels-of-detail-for-mesh-parts/280769)
4. A temporary workaround is to apply a texture to the meshParts. -- [Roblox DevForum](https://devforum.roblox.com/t/levels-of-detail-for-mesh-parts/280769)
5. There are certain methods I use when making meshes that I feel an automatically generated LoD level wouldn’t be able to handle properly. -- [Roblox DevForum](https://devforum.roblox.com/t/levels-of-detail-for-mesh-parts/280769)
6. I don’t want to import meshes that looks pixelated. -- [Roblox DevForum](https://devforum.roblox.com/t/levels-of-detail-for-mesh-parts/280769)

## Paramètres (sourcés)

- « To activate mesh LoD, set the RenderFidelity property of the MeshPart to “Automatic”. » — [Roblox DevForum](https://devforum.roblox.com/t/levels-of-detail-for-mesh-parts/280769)
- « RenderFidelity update for Meshparts broke .obj export Studio Bugs » — [Roblox DevForum](https://devforum.roblox.com/t/levels-of-detail-for-mesh-parts/280769)

## Limites connues de Roblox

- « This only happens to old, non-LOD compatible meshParts. » — [Roblox DevForum](https://devforum.roblox.com/t/levels-of-detail-for-mesh-parts/280769)

## Extraits justificatifs

> « To activate mesh LoD, set the RenderFidelity property of the MeshPart to “Automatic”. »
> — [Roblox DevForum](https://devforum.roblox.com/t/levels-of-detail-for-mesh-parts/280769), consulté le 2026-12-12

> « IMPORTANT: Newly-imported meshes are LoD-compatible by default, but if you choose to use LoD for an older mesh from the toolbox or a mesh you had imported before last week, that MeshPart will get a new MeshID. »
> — [Roblox DevForum](https://devforum.roblox.com/t/levels-of-detail-for-mesh-parts/280769), consulté le 2026-12-12

> « The property value will change but LOD switching will not be activated. »
> — [Roblox DevForum](https://devforum.roblox.com/t/levels-of-detail-for-mesh-parts/280769), consulté le 2026-12-12

> « This only happens to old, non-LOD compatible meshParts. »
> — [Roblox DevForum](https://devforum.roblox.com/t/levels-of-detail-for-mesh-parts/280769), consulté le 2026-12-12

> « RenderFidelity update for Meshparts broke .obj export Studio Bugs »
> — [Roblox DevForum](https://devforum.roblox.com/t/levels-of-detail-for-mesh-parts/280769), consulté le 2026-12-12

> « A temporary workaround is to apply a texture to the meshParts. »
> — [Roblox DevForum](https://devforum.roblox.com/t/levels-of-detail-for-mesh-parts/280769), consulté le 2026-12-12

> « There are certain methods I use when making meshes that I feel an automatically generated LoD level wouldn’t be able to handle properly. »
> — [Roblox DevForum](https://devforum.roblox.com/t/levels-of-detail-for-mesh-parts/280769), consulté le 2026-12-12

> « I don’t want to import meshes that looks pixelated. »
> — [Roblox DevForum](https://devforum.roblox.com/t/levels-of-detail-for-mesh-parts/280769), consulté le 2026-12-12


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

- Pertinence sujet : 0.667 · Contenu technique : 1.0 · Lien Roblox : oui
- Termes techniques repérés : meshpart, lod, triangles, texture, textures, performance, render, renderfidelity, fbx, export, import, resolution
