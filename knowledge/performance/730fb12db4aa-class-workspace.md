---
id: "vdn-730fb12db4aa"
title: "Class: Workspace"
domain: "performance"
subdomain: "performance"
status: "candidat"
tested_in_studio: "non"
confidence: "faible"
confidence_reason: "7 passage(s) technique(s), 0 instruction(s) explicite(s) repérée(s), source de niveau 1 ; procédure à approfondir et à tester."
engine_version: "inconnue"
source_tier: 1
provider: "roblox_docs"
official: true
sources:
  - "https://create.roblox.com/docs/reference/engine/classes/Workspace"
accessed: "2026-12-01"
queries:
  - "Workspace StreamingEnabled"
created: "2026-12-01"
updated: "2026-12-01"
tags:
  - "vdn"
  - "performance"
  - "performance"
  - "candidat"
---

# Class: Workspace

> **Candidat** · source [Documentation Roblox](https://create.roblox.com/docs/en-us/reference/engine/classes/Workspace.md) · consultée le 2026-12-01 · **non testée dans Roblox Studio**

## Objectif

Répondre à : *Workspace StreamingEnabled* (sujet : Performances et niveaux de détail).

## Description technique

À rédiger à partir des extraits ci-dessous (analyse humaine ou Ollama). Rien n'est affirmé ici sans source.

## Étapes reproductibles

Instructions extraites automatiquement : procedure partielle, ordre et fonctionnement non verifies.

Aucune instruction complete identifiee. Ne pas présenter cette fiche comme un tutoriel. Consulter la source.

## Paramètres (sourcés)

- « render using SLIM in the same way that setting [Model.LevelOfDetail](/docs/reference/engine/classes/Model.md) » — [Documentation Roblox](https://create.roblox.com/docs/en-us/reference/engine/classes/Workspace.md)

## Limites connues de Roblox

- « - **Method `GetMaxCollisionGroups(): int`**: Returns the maximum number of collision groups in this world. » — [Documentation Roblox](https://create.roblox.com/docs/en-us/reference/engine/classes/Workspace.md)

## Extraits justificatifs

> « [Workspace.Terrain](/docs/reference/engine/classes/Workspace.md) property. »
> — [Documentation Roblox](https://create.roblox.com/docs/en-us/reference/engine/classes/Workspace.md), consulté le 2026-12-01

> « render using SLIM in the same way that setting [Model.LevelOfDetail](/docs/reference/engine/classes/Model.md) »
> — [Documentation Roblox](https://create.roblox.com/docs/en-us/reference/engine/classes/Workspace.md), consulté le 2026-12-01

> « When set to [Enabled](/docs/reference/engine/enums/RolloutState.md), avatars use SLIM rendering. »
> — [Documentation Roblox](https://create.roblox.com/docs/en-us/reference/engine/classes/Workspace.md), consulté le 2026-12-01

> « set to [Disabled](/docs/reference/engine/enums/RolloutState.md), avatars use the traditional rendering »
> — [Documentation Roblox](https://create.roblox.com/docs/en-us/reference/engine/classes/Workspace.md), consulté le 2026-12-01

> « This property determines whether in-experience content streaming is »
> — [Documentation Roblox](https://create.roblox.com/docs/en-us/reference/engine/classes/Workspace.md), consulté le 2026-12-01

> « This property is a reference to the [Terrain](/docs/reference/engine/classes/Terrain.md) object parented to the »
> — [Documentation Roblox](https://create.roblox.com/docs/en-us/reference/engine/classes/Workspace.md), consulté le 2026-12-01

> « - **Method `GetMaxCollisionGroups(): int`**: Returns the maximum number of collision groups in this world. »
> — [Documentation Roblox](https://create.roblox.com/docs/en-us/reference/engine/classes/Workspace.md), consulté le 2026-12-01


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

- Pertinence sujet : 1.0 · Contenu technique : 1.0 · Lien Roblox : oui
- Termes techniques repérés : meshpart, lod, performance, render, rendering, animation, streaming, density, terrain
