---
id: "vdn-95c43ea40f6b"
title: "IK Foot Planting without using animations"
domain: "animation"
subdomain: "traversal"
status: "candidat"
tested_in_studio: "non"
confidence: "faible"
confidence_reason: "4 passage(s) technique(s), 0 instruction(s) explicite(s) repérée(s), source de niveau 2 ; procédure à approfondir et à tester."
engine_version: "inconnue"
source_tier: 2
provider: "devforum"
official: false
sources:
  - "https://devforum.roblox.com/t/3550516"
accessed: "2026-12-23"
queries:
  - "IK foot placement settings"
created: "2026-12-23"
updated: "2026-12-23"
tags:
  - "vdn"
  - "animation"
  - "traversal"
  - "candidat"
staff_posts: 0
accepted_answer: false
last_posted: "2025-03-15"
---

# IK Foot Planting without using animations

> **Candidat** · source [Roblox DevForum](https://devforum.roblox.com/t/ik-foot-planting-without-using-animations/3550516) · consultée le 2026-12-23 · **non testée dans Roblox Studio**

## Objectif

Répondre à : *IK foot placement settings* (sujet : Parkour et obstacles forestiers).

## Description technique

À rédiger à partir des extraits ci-dessous (analyse humaine ou Ollama). Rien n'est affirmé ici sans source.

## Étapes reproductibles

Instructions extraites automatiquement : procedure partielle, ordre et fonctionnement non verifies.

Aucune instruction complete identifiee. Ne pas présenter cette fiche comme un tutoriel. Consulter la source.

## Paramètres (sourcés)

- « local ray = workspace:Raycast(Char.LowerTorso.LeftHipRigAttachment.WorldCFrame.Position + StepSize * HRP.CFrame.LookVector, Vector3.new(0, -2* Hum.HipHeight, 0), params) » — [Roblox DevForum](https://devforum.roblox.com/t/ik-foot-planting-without-using-animations/3550516)
- « ray = workspace:Raycast(Char.LowerTorso.LeftHipRigAttachment.WorldCFrame.Position, Vector3.new(0, -2 * Hum.HipHeight, 0), params) » — [Roblox DevForum](https://devforum.roblox.com/t/ik-foot-planting-without-using-animations/3550516)
- « local ray = workspace:Raycast(Char.LowerTorso.RightHipRigAttachment.WorldCFrame.Position + StepSize * HRP.CFrame.LookVector, Vector3.new(0, -2 * Hum.HipHeight, 0), params) » — [Roblox DevForum](https://devforum.roblox.com/t/ik-foot-planting-without-using-animations/3550516)
- « ray = workspace:Raycast(Char.LowerTorso.RightHipRigAttachment.WorldCFrame.Position, Vector3.new(0, -2 * Hum.HipHeight, 0), params) » — [Roblox DevForum](https://devforum.roblox.com/t/ik-foot-planting-without-using-animations/3550516)

## Limites connues de Roblox

Aucune limite explicite trouvée dans les extraits.

## Extraits justificatifs

> « local ray = workspace:Raycast(Char.LowerTorso.LeftHipRigAttachment.WorldCFrame.Position + StepSize * HRP.CFrame.LookVector, Vector3.new(0, -2* Hum.HipHeight, 0), params) »
> — [Roblox DevForum](https://devforum.roblox.com/t/ik-foot-planting-without-using-animations/3550516), consulté le 2026-12-23

> « ray = workspace:Raycast(Char.LowerTorso.LeftHipRigAttachment.WorldCFrame.Position, Vector3.new(0, -2 * Hum.HipHeight, 0), params) »
> — [Roblox DevForum](https://devforum.roblox.com/t/ik-foot-planting-without-using-animations/3550516), consulté le 2026-12-23

> « local ray = workspace:Raycast(Char.LowerTorso.RightHipRigAttachment.WorldCFrame.Position + StepSize * HRP.CFrame.LookVector, Vector3.new(0, -2 * Hum.HipHeight, 0), params) »
> — [Roblox DevForum](https://devforum.roblox.com/t/ik-foot-planting-without-using-animations/3550516), consulté le 2026-12-23

> « ray = workspace:Raycast(Char.LowerTorso.RightHipRigAttachment.WorldCFrame.Position, Vector3.new(0, -2 * Hum.HipHeight, 0), params) »
> — [Roblox DevForum](https://devforum.roblox.com/t/ik-foot-planting-without-using-animations/3550516), consulté le 2026-12-23


## Problèmes connus

À compléter.

## Alternatives

À compléter.

## Tests dans Roblox Studio

- Testé : **non**
- Conditions : —
- Résultat : —

## Questions ouvertes

- Quelles limites Roblox (performances, rendu à distance, appareils) pour « IK foot placement settings » ?
- Le résultat tient-il de nuit, à la lampe torche, sur mobile ?

## Scores (diagnostic, pas une preuve)

- Pertinence sujet : 0.5 · Contenu technique : 0.56 · Lien Roblox : oui
- Termes techniques repérés : raycast, animation
