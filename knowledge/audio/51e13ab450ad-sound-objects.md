---
id: "vdn-51e13ab450ad"
title: "Sound objects"
domain: "audio"
subdomain: "spatial_audio"
status: "candidat"
tested_in_studio: "non"
confidence: "faible"
confidence_reason: "2 passage(s) technique(s), 0 instruction(s) explicite(s) repérée(s), source de niveau 1 ; procédure à approfondir et à tester."
engine_version: "inconnue"
source_tier: 1
provider: "roblox_docs"
official: true
sources:
  - "https://create.roblox.com/docs/sound/objects"
accessed: "2026-12-14"
queries:
  - "Sound RollOff distance"
created: "2026-12-14"
updated: "2026-12-14"
tags:
  - "vdn"
  - "audio"
  - "spatial_audio"
  - "candidat"
---

# Sound objects

> **Candidat** · source [Documentation Roblox](https://create.roblox.com/docs/en-us/sound/objects.md) · consultée le 2026-12-14 · **non testée dans Roblox Studio**

## Objectif

Répondre à : *Sound RollOff distance* (sujet : Sons spatialisés et ambiance).

## Description technique

À rédiger à partir des extraits ci-dessous (analyse humaine ou Ollama). Rien n'est affirmé ici sans source.

## Étapes reproductibles

Instructions extraites automatiquement : procedure partielle, ordre et fonctionnement non verifies.

Aucune instruction complete identifiee. Ne pas présenter cette fiche comme un tutoriel. Consulter la source.

## Paramètres (sourcés)

- « emitter.Texture = "rbxassetid://1266170131" » — [Documentation Roblox](https://create.roblox.com/docs/en-us/sound/objects.md)
- « emitter.Transparency = NumberSequence.new{NumberSequenceKeypoint.new(0, 1), NumberSequenceKeypoint.new(0.25, 0), NumberSequenceKeypoint.new(1, 1)} » — [Documentation Roblox](https://create.roblox.com/docs/en-us/sound/objects.md)

## Limites connues de Roblox

Aucune limite explicite trouvée dans les extraits.

## Extraits justificatifs

> « emitter.Texture = "rbxassetid://1266170131" »
> — [Documentation Roblox](https://create.roblox.com/docs/en-us/sound/objects.md), consulté le 2026-12-14

> « emitter.Transparency = NumberSequence.new{NumberSequenceKeypoint.new(0, 1), NumberSequenceKeypoint.new(0.25, 0), NumberSequenceKeypoint.new(1, 1)} »
> — [Documentation Roblox](https://create.roblox.com/docs/en-us/sound/objects.md), consulté le 2026-12-14


## Problèmes connus

À compléter.

## Alternatives

À compléter.

## Tests dans Roblox Studio

- Testé : **non**
- Conditions : —
- Résultat : —

## Questions ouvertes

- Quelles limites Roblox (performances, rendu à distance, appareils) pour « Sound RollOff distance » ?
- Le résultat tient-il de nuit, à la lampe torche, sur mobile ?

## Scores (diagnostic, pas une preuve)

- Pertinence sujet : 0.833 · Contenu technique : 0.4 · Lien Roblox : oui
- Termes techniques repérés : meshpart, transparency, material, texture
