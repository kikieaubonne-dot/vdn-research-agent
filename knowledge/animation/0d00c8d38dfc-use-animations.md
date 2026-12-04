---
id: "vdn-0d00c8d38dfc"
title: "Use animations"
domain: "animation"
subdomain: "blender_animation"
status: "candidat"
tested_in_studio: "non"
confidence: "faible"
confidence_reason: "8 passage(s) technique(s), 0 instruction(s) explicite(s) repérée(s), source de niveau 1 ; procédure à approfondir et à tester."
engine_version: "inconnue"
source_tier: 1
provider: "roblox_docs"
official: true
sources:
  - "https://create.roblox.com/docs/animation/using"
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

# Use animations

> **Candidat** · source [Documentation Roblox](https://create.roblox.com/docs/en-us/animation/using.md) · consultée le 2026-12-04 · **non testée dans Roblox Studio**

## Objectif

Répondre à : *Animation limitations* (sujet : Animations Blender vers Roblox).

## Description technique

À rédiger à partir des extraits ci-dessous (analyse humaine ou Ollama). Rien n'est affirmé ici sans source.

## Étapes reproductibles

Instructions extraites automatiquement : procedure partielle, ordre et fonctionnement non verifies.

Aucune instruction complete identifiee. Ne pas présenter cette fiche comme un tutoriel. Consulter la source.

## Paramètres (sourcés)

- « local kickAnimation = Instance.new("Animation") » — [Documentation Roblox](https://create.roblox.com/docs/en-us/animation/using.md)

## Limites connues de Roblox

Aucune limite explicite trouvée dans les extraits.

## Extraits justificatifs

> « Once you have [created an animation](/docs/en-us/animation/editor.md), you need to use scripts to include them in your game. »
> — [Documentation Roblox](https://create.roblox.com/docs/en-us/animation/using.md), consulté le 2026-12-04

> « Create a new `Class.Animation` instance with the proper `Class.Animation.AnimationId|AnimationId`. »
> — [Documentation Roblox](https://create.roblox.com/docs/en-us/animation/using.md), consulté le 2026-12-04

> « Load the animation via `Class.Animator:LoadAnimation()` to create an `Class.AnimationTrack`. »
> — [Documentation Roblox](https://create.roblox.com/docs/en-us/animation/using.md), consulté le 2026-12-04

> « -- Create a new "Animation" instance and assign an animation asset ID »
> — [Documentation Roblox](https://create.roblox.com/docs/en-us/animation/using.md), consulté le 2026-12-04

> « local kickAnimation = Instance.new("Animation") »
> — [Documentation Roblox](https://create.roblox.com/docs/en-us/animation/using.md), consulté le 2026-12-04

> « - For a custom animation built with the [Animation Editor](/docs/en-us/animation/editor.md), follow the [export](/docs/en-us/animation/editor.md#exporting-an-animation) instructions. »
> — [Documentation Roblox](https://create.roblox.com/docs/en-us/animation/using.md), consulté le 2026-12-04

> « For example, to replace the default run animation with the [Ninja Run](https://www.roblox.com/catalog/658830056/Ninja-Run) variant, use `656118852`. »
> — [Documentation Roblox](https://create.roblox.com/docs/en-us/animation/using.md), consulté le 2026-12-04

> « For example, to change the default run animation to the [Ninja Run](https://www.roblox.com/catalog/658830056/Ninja-Run) variant:```lua »
> — [Documentation Roblox](https://create.roblox.com/docs/en-us/animation/using.md), consulté le 2026-12-04


## Problèmes connus

À compléter.

## Alternatives

À compléter.

## Tests dans Roblox Studio

- Testé : **non**
- Conditions : —
- Résultat : —

## Questions ouvertes

- Quelles limites Roblox (performances, rendu à distance, appareils) pour « Animation limitations » ?
- Le résultat tient-il de nuit, à la lampe torche, sur mobile ?

## Scores (diagnostic, pas une preuve)

- Pertinence sujet : 0.75 · Contenu technique : 1.0 · Lien Roblox : oui
- Termes techniques repérés : rig, export, animation
