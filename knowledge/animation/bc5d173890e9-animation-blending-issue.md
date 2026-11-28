---
id: "vdn-bc5d173890e9"
title: "Animation Blending Issue"
domain: "animation"
subdomain: "blender_animation"
status: "candidat"
tested_in_studio: "non"
confidence: "faible"
confidence_reason: "4 passage(s) technique(s), 0 instruction(s) explicite(s) repérée(s), source de niveau 1 ; procédure à approfondir et à tester."
engine_version: "inconnue"
source_tier: 1
provider: "devforum"
official: true
sources:
  - "https://devforum.roblox.com/t/2227523"
accessed: "2026-11-28"
queries:
  - "animation priority blending tutorial"
created: "2026-11-28"
updated: "2026-11-28"
tags:
  - "vdn"
  - "animation"
  - "blender_animation"
  - "candidat"
staff_posts: 1
accepted_answer: true
last_posted: "2023-03-25"
---

# Animation Blending Issue

> **Candidat** · source [Roblox DevForum](https://devforum.roblox.com/t/animation-blending-issue/2227523) · consultée le 2026-11-28 · **non testée dans Roblox Studio**

## Objectif

Répondre à : *animation priority blending tutorial* (sujet : Animations Blender vers Roblox).

## Description technique

À rédiger à partir des extraits ci-dessous (analyse humaine ou Ollama). Rien n'est affirmé ici sans source.

## Étapes reproductibles

Instructions extraites automatiquement : procedure partielle, ordre et fonctionnement non verifies.

Aucune instruction complete identifiee. Ne pas présenter cette fiche comme un tutoriel. Consulter la source.

## Paramètres (sourcés)

- « local animation = humanoid.Animatior:LoadAnimation(--[[Your Animation Here]]--) » — [Roblox DevForum](https://devforum.roblox.com/t/animation-blending-issue/2227523)
- « animation.Priority = Enum.AnimationPriority.Action4 » — [Roblox DevForum](https://devforum.roblox.com/t/animation-blending-issue/2227523)

## Limites connues de Roblox

Aucune limite explicite trouvée dans les extraits.

## Extraits justificatifs

> « You need to change the animation track’s priority via Enum.AnimationPriority »
> — [Roblox DevForum](https://devforum.roblox.com/t/animation-blending-issue/2227523), consulté le 2026-11-28

> « local animation = humanoid.Animatior:LoadAnimation(--[[Your Animation Here]]--) »
> — [Roblox DevForum](https://devforum.roblox.com/t/animation-blending-issue/2227523), consulté le 2026-11-28

> « animation.Priority = Enum.AnimationPriority.Action4 »
> — [Roblox DevForum](https://devforum.roblox.com/t/animation-blending-issue/2227523), consulté le 2026-11-28

> « [RÉPONSE ACCEPTÉE] you need to set the arms as a keyframe so it isn’t going to be empty for another animation to take its slot »
> — [Roblox DevForum](https://devforum.roblox.com/t/animation-blending-issue/2227523), consulté le 2026-11-28


## Problèmes connus

À compléter.

## Alternatives

À compléter.

## Tests dans Roblox Studio

- Testé : **non**
- Conditions : —
- Résultat : —

## Questions ouvertes

- Quelles limites Roblox (performances, rendu à distance, appareils) pour « animation priority blending tutorial » ?
- Le résultat tient-il de nuit, à la lampe torche, sur mobile ?

## Scores (diagnostic, pas une preuve)

- Pertinence sujet : 0.625 · Contenu technique : 0.52 · Lien Roblox : oui
- Termes techniques repérés : animation
