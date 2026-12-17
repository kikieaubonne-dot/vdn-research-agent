---
id: "vdn-fada23152c09"
title: "Place model distance limit / part touch?"
domain: "animation"
subdomain: "rigging"
status: "candidat"
tested_in_studio: "non"
confidence: "faible"
confidence_reason: "4 passage(s) technique(s), 0 instruction(s) explicite(s) repérée(s), source de niveau 2 ; procédure à approfondir et à tester."
engine_version: "inconnue"
source_tier: 2
provider: "devforum"
official: false
sources:
  - "https://devforum.roblox.com/t/3130163"
accessed: "2026-12-17"
queries:
  - "Model limitations"
created: "2026-12-17"
updated: "2026-12-17"
tags:
  - "vdn"
  - "animation"
  - "rigging"
  - "candidat"
staff_posts: 0
accepted_answer: false
last_posted: "2024-08-23"
---

# Place model distance limit / part touch?

> **Candidat** · source [Roblox DevForum](https://devforum.roblox.com/t/place-model-distance-limit-part-touch/3130163) · consultée le 2026-12-17 · **non testée dans Roblox Studio**

## Objectif

Répondre à : *Model limitations* (sujet : Rigging et skinning).

## Description technique

À rédiger à partir des extraits ci-dessous (analyse humaine ou Ollama). Rien n'est affirmé ici sans source.

## Étapes reproductibles

Instructions extraites automatiquement : procedure partielle, ordre et fonctionnement non verifies.

Aucune instruction complete identifiee. Ne pas présenter cette fiche comme un tutoriel. Consulter la source.

## Paramètres (sourcés)

- « clonedBrick.Close.Cooler.Transparency = .5 » — [Roblox DevForum](https://devforum.roblox.com/t/place-model-distance-limit-part-touch/3130163)
- « local ray = workspace:Raycast(mray.Origin,mray.Direction,rp) » — [Roblox DevForum](https://devforum.roblox.com/t/place-model-distance-limit-part-touch/3130163)
- « local ray = workspace:Raycast(mray.Origin, mray.Direction * 500, rp) » — [Roblox DevForum](https://devforum.roblox.com/t/place-model-distance-limit-part-touch/3130163)

## Limites connues de Roblox

Aucune limite explicite trouvée dans les extraits.

## Extraits justificatifs

> « clonedBrick.Close.Cooler.Transparency = .5 »
> — [Roblox DevForum](https://devforum.roblox.com/t/place-model-distance-limit-part-touch/3130163), consulté le 2026-12-17

> « local ray = workspace:Raycast(mray.Origin,mray.Direction,rp) »
> — [Roblox DevForum](https://devforum.roblox.com/t/place-model-distance-limit-part-touch/3130163), consulté le 2026-12-17

> « local ray = workspace:Raycast(mray.Origin, mray.Direction * 500, rp) »
> — [Roblox DevForum](https://devforum.roblox.com/t/place-model-distance-limit-part-touch/3130163), consulté le 2026-12-17

> « if ray and (ray.Instance:IsA("Terrain") or ray.Instance.Name == "Ground") then »
> — [Roblox DevForum](https://devforum.roblox.com/t/place-model-distance-limit-part-touch/3130163), consulté le 2026-12-17


## Problèmes connus

À compléter.

## Alternatives

À compléter.

## Tests dans Roblox Studio

- Testé : **non**
- Conditions : —
- Résultat : —

## Questions ouvertes

- Quelles limites Roblox (performances, rendu à distance, appareils) pour « Model limitations » ?
- Le résultat tient-il de nuit, à la lampe torche, sur mobile ?

## Scores (diagnostic, pas une preuve)

- Pertinence sujet : 0.5 · Contenu technique : 0.68 · Lien Roblox : oui
- Termes techniques repérés : meshpart, transparency, collision, raycast, terrain
