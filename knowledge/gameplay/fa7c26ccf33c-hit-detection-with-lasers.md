---
id: "vdn-fa7c26ccf33c"
title: "Hit detection with lasers"
domain: "gameplay"
subdomain: "immersive_gameplay"
status: "candidat"
tested_in_studio: "non"
confidence: "faible"
confidence_reason: "7 passage(s) technique(s), 0 instruction(s) explicite(s) repérée(s), source de niveau 1 ; procédure à approfondir et à tester."
engine_version: "inconnue"
source_tier: 1
provider: "roblox_docs"
official: true
sources:
  - "https://create.roblox.com/docs/tutorials/use-case-tutorials/scripting/intermediate-scripting/hit-detection-with-lasers"
accessed: "2026-12-14"
queries:
  - "stealth detection system"
created: "2026-12-14"
updated: "2026-12-14"
tags:
  - "vdn"
  - "gameplay"
  - "immersive_gameplay"
  - "candidat"
---

# Hit detection with lasers

> **Candidat** · source [Documentation Roblox](https://create.roblox.com/docs/en-us/tutorials/use-case-tutorials/scripting/intermediate-scripting/hit-detection-with-lasers.md) · consultée le 2026-12-14 · **non testée dans Roblox Studio**

## Objectif

Répondre à : *stealth detection system* (sujet : Gameplay immersif et infiltration).

## Description technique

À rédiger à partir des extraits ci-dessous (analyse humaine ou Ollama). Rien n'est affirmé ici sans source.

## Étapes reproductibles

Instructions extraites automatiquement : procedure partielle, ordre et fonctionnement non verifies.

Aucune instruction complete identifiee. Ne pas présenter cette fiche comme un tutoriel. Consulter la source.

## Paramètres (sourcés)

- « local raycastResult = workspace:Raycast(screenToWorldRay.Origin, directionVector) » — [Documentation Roblox](https://create.roblox.com/docs/en-us/tutorials/use-case-tutorials/scripting/intermediate-scripting/hit-detection-with-lasers.md)
- « local weaponRaycastResult = workspace:Raycast(tool.Handle.Position, directionVector, weaponRaycastParams) » — [Documentation Roblox](https://create.roblox.com/docs/en-us/tutorials/use-case-tutorials/scripting/intermediate-scripting/hit-detection-with-lasers.md)
- « local rayResult = workspace:Raycast(toolHandle.Position, rayDirection * rayLength, raycastParams) » — [Documentation Roblox](https://create.roblox.com/docs/en-us/tutorials/use-case-tutorials/scripting/intermediate-scripting/hit-detection-with-lasers.md)

## Limites connues de Roblox

Aucune limite explicite trouvée dans les extraits.

## Extraits justificatifs

> « It's time to use the `Class.WorldRoot:Raycast()|Raycast` function to check if the ray hits an object. »
> — [Documentation Roblox](https://create.roblox.com/docs/en-us/tutorials/use-case-tutorials/scripting/intermediate-scripting/hit-detection-with-lasers.md), consulté le 2026-12-14

> « Call the `Class.WorldRoot:Raycast()|Raycast` function of workspace, passing the **Origin** property of `screenToWorldRay` as the first argument and `directionVector` as the second. »
> — [Documentation Roblox](https://create.roblox.com/docs/en-us/tutorials/use-case-tutorials/scripting/intermediate-scripting/hit-detection-with-lasers.md), consulté le 2026-12-14

> « local raycastResult = workspace:Raycast(screenToWorldRay.Origin, directionVector) »
> — [Documentation Roblox](https://create.roblox.com/docs/en-us/tutorials/use-case-tutorials/scripting/intermediate-scripting/hit-detection-with-lasers.md), consulté le 2026-12-14

> « Any parts included in the `Datatype.RaycastParams.FilterDescendantsInstances|FilterDescendantsInstances` property of a RaycastParams object will be **ignored** in the raycast. »
> — [Documentation Roblox](https://create.roblox.com/docs/en-us/tutorials/use-case-tutorials/scripting/intermediate-scripting/hit-detection-with-lasers.md), consulté le 2026-12-14

> « local weaponRaycastResult = workspace:Raycast(tool.Handle.Position, directionVector, weaponRaycastParams) »
> — [Documentation Roblox](https://create.roblox.com/docs/en-us/tutorials/use-case-tutorials/scripting/intermediate-scripting/hit-detection-with-lasers.md), consulté le 2026-12-14

> « The server now must receive the event that the client has fired and tell all clients the start and end position of the laser beam so they can also render it. »
> — [Documentation Roblox](https://create.roblox.com/docs/en-us/tutorials/use-case-tutorials/scripting/intermediate-scripting/hit-detection-with-lasers.md), consulté le 2026-12-14

> « local rayResult = workspace:Raycast(toolHandle.Position, rayDirection * rayLength, raycastParams) »
> — [Documentation Roblox](https://create.roblox.com/docs/en-us/tutorials/use-case-tutorials/scripting/intermediate-scripting/hit-detection-with-lasers.md), consulté le 2026-12-14


## Problèmes connus

À compléter.

## Alternatives

À compléter.

## Tests dans Roblox Studio

- Testé : **non**
- Conditions : —
- Résultat : —

## Questions ouvertes

- Quelles limites Roblox (performances, rendu à distance, appareils) pour « stealth detection system » ?
- Le résultat tient-il de nuit, à la lampe torche, sur mobile ?

## Scores (diagnostic, pas une preuve)

- Pertinence sujet : 0.667 · Contenu technique : 1.0 · Lien Roblox : oui
- Termes techniques repérés : material, render, collision, raycast, terrain
