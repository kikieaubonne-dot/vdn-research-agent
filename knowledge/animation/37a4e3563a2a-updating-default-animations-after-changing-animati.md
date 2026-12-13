---
id: "vdn-37a4e3563a2a"
title: "Updating default animations after changing AnimationIds within the Animate Script"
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
  - "https://devforum.roblox.com/t/2315083"
accessed: "2026-12-13"
queries:
  - "Animation AnimationId"
created: "2026-12-13"
updated: "2026-12-13"
tags:
  - "vdn"
  - "animation"
  - "blender_animation"
  - "candidat"
staff_posts: 1
accepted_answer: true
last_posted: "2023-05-01"
---

# Updating default animations after changing AnimationIds within the Animate Script

> **Candidat** · source [Roblox DevForum](https://devforum.roblox.com/t/updating-default-animations-after-changing-animationids-within-the-animate-script/2315083) · consultée le 2026-12-13 · **non testée dans Roblox Studio**

## Objectif

Répondre à : *Animation AnimationId* (sujet : Animations Blender vers Roblox).

## Description technique

À rédiger à partir des extraits ci-dessous (analyse humaine ou Ollama). Rien n'est affirmé ici sans source.

## Étapes reproductibles

Instructions extraites automatiquement : procedure partielle, ordre et fonctionnement non verifies.

Aucune instruction complete identifiee. Ne pas présenter cette fiche comme un tutoriel. Consulter la source.

## Paramètres (sourcés)

- « animNames[v][1].id = script[v]:FindFirstChildWhichIsA("Animation").AnimationId » — [Roblox DevForum](https://devforum.roblox.com/t/updating-default-animations-after-changing-animationids-within-the-animate-script/2315083)

## Limites connues de Roblox

Aucune limite explicite trouvée dans les extraits.

## Extraits justificatifs

> « Basically, my goal is to be able to, from without the Animate script, update the animationid’s of the relevant Animation instances (idle, walk, jump, fall, etc.), and then somehow cause the script to use the new animations. »
> — [Roblox DevForum](https://devforum.roblox.com/t/updating-default-animations-after-changing-animationids-within-the-animate-script/2315083), consulté le 2026-12-13

> « Your function just need to access the animate script, then the values, and change the animation ID. »
> — [Roblox DevForum](https://devforum.roblox.com/t/updating-default-animations-after-changing-animationids-within-the-animate-script/2315083), consulté le 2026-12-13

> « Be sure to Stop() the previous animation track for example the idle track, so the change is inmediate. »
> — [Roblox DevForum](https://devforum.roblox.com/t/updating-default-animations-after-changing-animationids-within-the-animate-script/2315083), consulté le 2026-12-13

> « animNames[v][1].id = script[v]:FindFirstChildWhichIsA("Animation").AnimationId »
> — [Roblox DevForum](https://devforum.roblox.com/t/updating-default-animations-after-changing-animationids-within-the-animate-script/2315083), consulté le 2026-12-13


## Problèmes connus

À compléter.

## Alternatives

À compléter.

## Tests dans Roblox Studio

- Testé : **non**
- Conditions : —
- Résultat : —

## Questions ouvertes

- Quelles limites Roblox (performances, rendu à distance, appareils) pour « Animation AnimationId » ?
- Le résultat tient-il de nuit, à la lampe torche, sur mobile ?

## Scores (diagnostic, pas une preuve)

- Pertinence sujet : 0.75 · Contenu technique : 0.52 · Lien Roblox : oui
- Termes techniques repérés : animation
