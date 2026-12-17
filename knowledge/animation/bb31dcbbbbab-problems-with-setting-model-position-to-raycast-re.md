---
id: "vdn-bb31dcbbbbab"
title: "Problems with setting model position to raycast result position using :PivotTo()"
domain: "animation"
subdomain: "rigging"
status: "candidat"
tested_in_studio: "non"
confidence: "faible"
confidence_reason: "5 passage(s) technique(s), 0 instruction(s) explicite(s) repérée(s), source de niveau 1 ; procédure à approfondir et à tester."
engine_version: "inconnue"
source_tier: 1
provider: "devforum"
official: true
sources:
  - "https://devforum.roblox.com/t/2889386"
accessed: "2026-12-17"
queries:
  - "Model settings"
created: "2026-12-17"
updated: "2026-12-17"
tags:
  - "vdn"
  - "animation"
  - "rigging"
  - "candidat"
staff_posts: 1
accepted_answer: true
last_posted: "2024-03-25"
---

# Problems with setting model position to raycast result position using :PivotTo()

> **Candidat** · source [Roblox DevForum](https://devforum.roblox.com/t/problems-with-setting-model-position-to-raycast-result-position-using-pivotto/2889386) · consultée le 2026-12-17 · **non testée dans Roblox Studio**

## Objectif

Répondre à : *Model settings* (sujet : Rigging et skinning).

## Description technique

À rédiger à partir des extraits ci-dessous (analyse humaine ou Ollama). Rien n'est affirmé ici sans source.

## Étapes reproductibles

Instructions extraites automatiquement : procedure partielle, ordre et fonctionnement non verifies.

Aucune instruction complete identifiee. Ne pas présenter cette fiche comme un tutoriel. Consulter la source.

## Paramètres (sourcés)

- « local raycastResult = workspace:Raycast(origin, direction, raycastParams) » — [Roblox DevForum](https://devforum.roblox.com/t/problems-with-setting-model-position-to-raycast-result-position-using-pivotto/2889386)

## Limites connues de Roblox

Aucune limite explicite trouvée dans les extraits.

## Extraits justificatifs

> « so when i try setting Model Position to raycast result position using PivotTo() this happens: »
> — [Roblox DevForum](https://devforum.roblox.com/t/problems-with-setting-model-position-to-raycast-result-position-using-pivotto/2889386), consulté le 2026-12-17

> « local raycastResult = workspace:Raycast(origin, direction, raycastParams) »
> — [Roblox DevForum](https://devforum.roblox.com/t/problems-with-setting-model-position-to-raycast-result-position-using-pivotto/2889386), consulté le 2026-12-17

> « if Part:IsA("MeshPart") and Part.Transparency <= 0.95 or Part:IsA("BasePart") and Part.Transparency <= 0.95 or Part:IsA("UnionOperation") and Part.Transparency <= 0.95 then »
> — [Roblox DevForum](https://devforum.roblox.com/t/problems-with-setting-model-position-to-raycast-result-position-using-pivotto/2889386), consulté le 2026-12-17

> « if Part2:IsA("MeshPart") and Part2.Transparency <= 0.95 or Part2:IsA("BasePart") and Part2.Transparency <= 0.95 or Part2:IsA("UnionOperation") and Part2.Transparency <= 0.95 then »
> — [Roblox DevForum](https://devforum.roblox.com/t/problems-with-setting-model-position-to-raycast-result-position-using-pivotto/2889386), consulté le 2026-12-17

> « Here is where Position Change happens and Raycast »
> — [Roblox DevForum](https://devforum.roblox.com/t/problems-with-setting-model-position-to-raycast-result-position-using-pivotto/2889386), consulté le 2026-12-17


## Problèmes connus

À compléter.

## Alternatives

À compléter.

## Tests dans Roblox Studio

- Testé : **non**
- Conditions : —
- Résultat : —

## Questions ouvertes

- Quelles limites Roblox (performances, rendu à distance, appareils) pour « Model settings » ?
- Le résultat tient-il de nuit, à la lampe torche, sur mobile ?

## Scores (diagnostic, pas une preuve)

- Pertinence sujet : 0.5 · Contenu technique : 0.72 · Lien Roblox : oui
- Termes techniques repérés : meshpart, transparency, raycast
