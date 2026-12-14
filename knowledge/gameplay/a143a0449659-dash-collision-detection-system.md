---
id: "vdn-a143a0449659"
title: "Dash collision detection system"
domain: "gameplay"
subdomain: "immersive_gameplay"
status: "candidat"
tested_in_studio: "non"
confidence: "faible"
confidence_reason: "3 passage(s) technique(s), 0 instruction(s) explicite(s) repérée(s), source de niveau 2 ; procédure à approfondir et à tester."
engine_version: "inconnue"
source_tier: 2
provider: "devforum"
official: false
sources:
  - "https://devforum.roblox.com/t/3591411"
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
staff_posts: 0
accepted_answer: false
last_posted: "2025-04-12"
---

# Dash collision detection system

> **Candidat** · source [Roblox DevForum](https://devforum.roblox.com/t/dash-collision-detection-system/3591411) · consultée le 2026-12-14 · **non testée dans Roblox Studio**

## Objectif

Répondre à : *stealth detection system* (sujet : Gameplay immersif et infiltration).

## Description technique

À rédiger à partir des extraits ci-dessous (analyse humaine ou Ollama). Rien n'est affirmé ici sans source.

## Étapes reproductibles

Instructions extraites automatiquement : procedure partielle, ordre et fonctionnement non verifies.

Aucune instruction complete identifiee. Ne pas présenter cette fiche comme un tutoriel. Consulter la source.

## Paramètres (sourcés)

- « Then, if the raycast result is nil or the distance of result position is above the max dash range, the tween go to the max distance, otherwise, if the distance of result position is under the max dash range, the tween go to the result position - 3 studs. » — [Roblox DevForum](https://devforum.roblox.com/t/dash-collision-detection-system/3591411)

## Limites connues de Roblox

- « Then, if the raycast result is nil or the distance of result position is above the max dash range, the tween go to the max distance, otherwise, if the distance of result position is under the max dash range, the tween go to the result position - 3 studs. » — [Roblox DevForum](https://devforum.roblox.com/t/dash-collision-detection-system/3591411)

## Extraits justificatifs

> « Then, if the raycast result is nil or the distance of result position is above the max dash range, the tween go to the max distance, otherwise, if the distance of result position is under the max dash range, the tween go to the result position - 3 studs. »
> — [Roblox DevForum](https://devforum.roblox.com/t/dash-collision-detection-system/3591411), consulté le 2026-12-14

> « make it create a raycast that has the same distance of the dash to the direction the humanoidrootpart is moving, then check if the raycast is colliding with something. »
> — [Roblox DevForum](https://devforum.roblox.com/t/dash-collision-detection-system/3591411), consulté le 2026-12-14

> « If sending a raycast in the dash direction doesn’t work then create a part around the player and once it is hit and the player is dashing then destroy the velocity you can add some other validations for your specific needs »
> — [Roblox DevForum](https://devforum.roblox.com/t/dash-collision-detection-system/3591411), consulté le 2026-12-14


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

- Pertinence sujet : 0.667 · Contenu technique : 0.4 · Lien Roblox : oui
- Termes techniques repérés : raycast
