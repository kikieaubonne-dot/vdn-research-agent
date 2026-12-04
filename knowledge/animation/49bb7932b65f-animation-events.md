---
id: "vdn-49bb7932b65f"
title: "Animation events"
domain: "animation"
subdomain: "blender_animation"
status: "candidat"
tested_in_studio: "non"
confidence: "faible"
confidence_reason: "5 passage(s) technique(s), 0 instruction(s) explicite(s) repérée(s), source de niveau 1 ; procédure à approfondir et à tester."
engine_version: "inconnue"
source_tier: 1
provider: "roblox_docs"
official: true
sources:
  - "https://create.roblox.com/docs/animation/events"
accessed: "2026-12-04"
queries:
  - "Animation limitations"
created: "2026-12-04"
updated: "2026-12-04"
tags:
  - "vdn"
  - "animation"
  - "blender_animation"
  - "candidat"
---

# Animation events

> **Candidat** · source [Documentation Roblox](https://create.roblox.com/docs/en-us/animation/events.md) · consultée le 2026-12-04 · **non testée dans Roblox Studio**

## Objectif

Répondre à : *Animation limitations* (sujet : Animations Blender vers Roblox).

## Description technique

À rédiger à partir des extraits ci-dessous (analyse humaine ou Ollama). Rien n'est affirmé ici sans source.

## Étapes reproductibles

Instructions extraites automatiquement : procedure partielle, ordre et fonctionnement non verifies.

Aucune instruction complete identifiee. Ne pas présenter cette fiche comme un tutoriel. Consulter la source.

## Paramètres (sourcés)

- « local walkAnim = Instance.new("Animation") » — [Documentation Roblox](https://create.roblox.com/docs/en-us/animation/events.md)

## Limites connues de Roblox

- « As you create events, they become available for usage throughout the whole animation, not only at the frame position where you originally created them. » — [Documentation Roblox](https://create.roblox.com/docs/en-us/animation/events.md)

## Extraits justificatifs

> « You can define animation **event markers** across the timeline span and use `Class.AnimationTrack:GetMarkerReachedSignal()|GetMarkerReachedSignal()` to detect those markers as the animation runs. »
> — [Documentation Roblox](https://create.roblox.com/docs/en-us/animation/events.md), consulté le 2026-12-04

> « local walkAnim = Instance.new("Animation") »
> — [Documentation Roblox](https://create.roblox.com/docs/en-us/animation/events.md), consulté le 2026-12-04

> « -- Set its "AnimationId" to the corresponding animation asset ID »
> — [Documentation Roblox](https://create.roblox.com/docs/en-us/animation/events.md), consulté le 2026-12-04

> « > **Info:** You can specify a **Parameter** value for any event marker within the animation editor. »
> — [Documentation Roblox](https://create.roblox.com/docs/en-us/animation/events.md), consulté le 2026-12-04

> « As you create events, they become available for usage throughout the whole animation, not only at the frame position where you originally created them. »
> — [Documentation Roblox](https://create.roblox.com/docs/en-us/animation/events.md), consulté le 2026-12-04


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

- Pertinence sujet : 0.75 · Contenu technique : 0.64 · Lien Roblox : oui
- Termes techniques repérés : animation
