---
id: "vdn-4117e5435b01"
title: "Ledge Grab System"
domain: "animation"
subdomain: "traversal"
status: "candidat"
tested_in_studio: "non"
confidence: "faible"
confidence_reason: "1 passage(s) technique(s), 0 instruction(s) explicite(s) repérée(s), source de niveau 2 ; procédure à approfondir et à tester."
engine_version: "inconnue"
source_tier: 2
provider: "devforum"
official: false
sources:
  - "https://devforum.roblox.com/t/2156422"
accessed: "2026-12-22"
queries:
  - "ledge shimmy system"
created: "2026-12-22"
updated: "2026-12-22"
tags:
  - "vdn"
  - "animation"
  - "traversal"
  - "candidat"
staff_posts: 0
accepted_answer: false
last_posted: "2023-01-20"
---

# Ledge Grab System

> **Candidat** · source [Roblox DevForum](https://devforum.roblox.com/t/ledge-grab-system/2156422) · consultée le 2026-12-22 · **non testée dans Roblox Studio**

## Objectif

Répondre à : *ledge shimmy system* (sujet : Parkour et obstacles forestiers).

## Description technique

À rédiger à partir des extraits ci-dessous (analyse humaine ou Ollama). Rien n'est affirmé ici sans source.

## Étapes reproductibles

Instructions extraites automatiquement : procedure partielle, ordre et fonctionnement non verifies.

Aucune instruction complete identifiee. Ne pas présenter cette fiche comme un tutoriel. Consulter la source.

## Paramètres (sourcés)

- « local RaycastResult = workspace:Raycast(Vector3.new(Character.PrimaryPart.Position.X,(Character.PrimaryPart.Position.Y-(Character.PrimaryPart.Size.Y*1.75))+(i/2),Character.PrimaryPart.Position.Z), Character.PrimaryPart.CFrame.LookVector * 10,RaycastParam) » — [Roblox DevForum](https://devforum.roblox.com/t/ledge-grab-system/2156422)

## Limites connues de Roblox

Aucune limite explicite trouvée dans les extraits.

## Extraits justificatifs

> « local RaycastResult = workspace:Raycast(Vector3.new(Character.PrimaryPart.Position.X,(Character.PrimaryPart.Position.Y-(Character.PrimaryPart.Size.Y*1.75))+(i/2),Character.PrimaryPart.Position.Z), Character.PrimaryPart.CFrame.LookVector * 10,RaycastParam) »
> — [Roblox DevForum](https://devforum.roblox.com/t/ledge-grab-system/2156422), consulté le 2026-12-22


## Problèmes connus

À compléter.

## Alternatives

À compléter.

## Tests dans Roblox Studio

- Testé : **non**
- Conditions : —
- Résultat : —

## Questions ouvertes

- Quelles limites Roblox (performances, rendu à distance, appareils) pour « ledge shimmy system » ?
- Le résultat tient-il de nuit, à la lampe torche, sur mobile ?

## Scores (diagnostic, pas une preuve)

- Pertinence sujet : 0.833 · Contenu technique : 0.2 · Lien Roblox : oui
- Termes techniques repérés : transparency, raycast
