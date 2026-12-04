---
id: "vdn-48fdb5967f18"
title: "Improvements to Model Level Of Detail (LOD)"
domain: "performance"
subdomain: "performance"
status: "documente"
tested_in_studio: "non"
confidence: "moyenne"
confidence_reason: "7 passages techniques dont 6 avec action et objet identifiables, source de niveau 1 (réponse du personnel Roblox / doc officielle) ; indice technique seulement, procédure complète non garantie ; aucun test dans Roblox Studio."
engine_version: "inconnue"
source_tier: 1
provider: "devforum"
official: true
sources:
  - "https://devforum.roblox.com/t/2204938"
accessed: "2026-12-04"
queries:
  - "instance streaming level settings"
created: "2026-12-04"
updated: "2026-12-04"
tags:
  - "vdn"
  - "performance"
  - "performance"
  - "documente"
staff_posts: 1
accepted_answer: false
last_posted: "2023-05-15"
---

# Improvements to Model Level Of Detail (LOD)

> **Documenté** · source [Roblox DevForum](https://devforum.roblox.com/t/improvements-to-model-level-of-detail-lod/2204938) · consultée le 2026-12-04 · **non testée dans Roblox Studio**

## Objectif

Répondre à : *instance streaming level settings* (sujet : Performances et niveaux de détail).

## Description technique

À rédiger à partir des extraits ci-dessous (analyse humaine ou Ollama). Rien n'est affirmé ici sans source.

## Étapes reproductibles

Instructions extraites automatiquement : procedure partielle, ordre et fonctionnement non verifies.

1. Check StreamingEnabled under Workspace Property->Streaming -- [Roblox DevForum](https://devforum.roblox.com/t/improvements-to-model-level-of-detail-lod/2204938)
2. Set LevelOfDetail property to StreamingMesh for a Model to generate LOD data. -- [Roblox DevForum](https://devforum.roblox.com/t/improvements-to-model-level-of-detail-lod/2204938)
3. Is there a possibility that this could be brought to experiences that don’t use streaming enabled? -- [Roblox DevForum](https://devforum.roblox.com/t/improvements-to-model-level-of-detail-lod/2204938)
4. In the past when I ran an ipairs loop to change the render fidelity of all the meshes in my game I quickly hit the moderation queue limit which caused an assortment of issues. -- [Roblox DevForum](https://devforum.roblox.com/t/improvements-to-model-level-of-detail-lod/2204938)
5. Similar to replies above, model LOD should be accessible even if you don’t use streaming enabled, I don’t use it because I need all parts to be on the client at all times, but I would still like to be able to use the LOD system. -- [Roblox DevForum](https://devforum.roblox.com/t/improvements-to-model-level-of-detail-lod/2204938)
6. Roblox has actually recently released something to allow you to enable certain models on the client at all times, a really good way to keep the parts you need clients to always see, but also still use streaming enabled New Improvements to Streaming Enabled -- [Roblox DevForum](https://devforum.roblox.com/t/improvements-to-model-level-of-detail-lod/2204938)

## Paramètres (sourcés)

- « Check StreamingEnabled under Workspace Property->Streaming » — [Roblox DevForum](https://devforum.roblox.com/t/improvements-to-model-level-of-detail-lod/2204938)
- « Set LevelOfDetail property to StreamingMesh for a Model to generate LOD data. » — [Roblox DevForum](https://devforum.roblox.com/t/improvements-to-model-level-of-detail-lod/2204938)

## Limites connues de Roblox

- « In the past when I ran an ipairs loop to change the render fidelity of all the meshes in my game I quickly hit the moderation queue limit which caused an assortment of issues. » — [Roblox DevForum](https://devforum.roblox.com/t/improvements-to-model-level-of-detail-lod/2204938)

## Extraits justificatifs

> « Check StreamingEnabled under Workspace Property->Streaming »
> — [Roblox DevForum](https://devforum.roblox.com/t/improvements-to-model-level-of-detail-lod/2204938), consulté le 2026-12-04

> « Set LevelOfDetail property to StreamingMesh for a Model to generate LOD data. »
> — [Roblox DevForum](https://devforum.roblox.com/t/improvements-to-model-level-of-detail-lod/2204938), consulté le 2026-12-04

> « Is there a possibility that this could be brought to experiences that don’t use streaming enabled? »
> — [Roblox DevForum](https://devforum.roblox.com/t/improvements-to-model-level-of-detail-lod/2204938), consulté le 2026-12-04

> « In the past when I ran an ipairs loop to change the render fidelity of all the meshes in my game I quickly hit the moderation queue limit which caused an assortment of issues. »
> — [Roblox DevForum](https://devforum.roblox.com/t/improvements-to-model-level-of-detail-lod/2204938), consulté le 2026-12-04

> « Is there any chance that we can have a function that can change the LoD level of instances manually? »
> — [Roblox DevForum](https://devforum.roblox.com/t/improvements-to-model-level-of-detail-lod/2204938), consulté le 2026-12-04

> « Similar to replies above, model LOD should be accessible even if you don’t use streaming enabled, I don’t use it because I need all parts to be on the client at all times, but I would still like to be able to use the LOD system. »
> — [Roblox DevForum](https://devforum.roblox.com/t/improvements-to-model-level-of-detail-lod/2204938), consulté le 2026-12-04

> « Roblox has actually recently released something to allow you to enable certain models on the client at all times, a really good way to keep the parts you need clients to always see, but also still use streaming enabled New Improvements to Streaming Enabled »
> — [Roblox DevForum](https://devforum.roblox.com/t/improvements-to-model-level-of-detail-lod/2204938), consulté le 2026-12-04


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

- Pertinence sujet : 0.875 · Contenu technique : 1.0 · Lien Roblox : oui
- Termes techniques repérés : lod, performance, render, rendering, streaming, terrain, resolution
