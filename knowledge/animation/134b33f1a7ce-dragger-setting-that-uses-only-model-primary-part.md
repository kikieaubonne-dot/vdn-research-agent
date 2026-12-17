---
id: "vdn-134b33f1a7ce"
title: "Dragger setting that uses only model primary part for collision checking"
domain: "animation"
subdomain: "rigging"
status: "candidat"
tested_in_studio: "non"
confidence: "faible"
confidence_reason: "3 passage(s) technique(s), 0 instruction(s) explicite(s) repérée(s), source de niveau 2 ; procédure à approfondir et à tester."
engine_version: "inconnue"
source_tier: 2
provider: "devforum"
official: false
sources:
  - "https://devforum.roblox.com/t/465390"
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
staff_posts: 0
accepted_answer: false
last_posted: "2020-02-22"
---

# Dragger setting that uses only model primary part for collision checking

> **Candidat** · source [Roblox DevForum](https://devforum.roblox.com/t/dragger-setting-that-uses-only-model-primary-part-for-collision-checking/465390) · consultée le 2026-12-17 · **non testée dans Roblox Studio**

## Objectif

Répondre à : *Model settings* (sujet : Rigging et skinning).

## Description technique

À rédiger à partir des extraits ci-dessous (analyse humaine ou Ollama). Rien n'est affirmé ici sans source.

## Étapes reproductibles

Instructions extraites automatiquement : procedure partielle, ordre et fonctionnement non verifies.

Aucune instruction complete identifiee. Ne pas présenter cette fiche comme un tutoriel. Consulter la source.

## Paramètres (sourcés)

Aucun paramètre chiffré trouvé dans les extraits.

## Limites connues de Roblox

- « This bug happens everytime I try to click and drag the meshpart on to the part, it seems to mess with the hitbox somehow, the only current way to fix this is to use the transform tool to re-align the parts every time and sometimes this doesn’t wo… » — [Roblox DevForum](https://devforum.roblox.com/t/dragger-setting-that-uses-only-model-primary-part-for-collision-checking/465390)

## Extraits justificatifs

> « There should be a toggleable setting that causes move tools to use the bounding box of the primary part of the model for all collision calculations, ignoring all other parts in the model and allowing them to clip with other parts in Workspace. »
> — [Roblox DevForum](https://devforum.roblox.com/t/dragger-setting-that-uses-only-model-primary-part-for-collision-checking/465390), consulté le 2026-12-17

> « If I could specifically define collision boxes (that don’t necessarily collide ingame) for dragging these models in Studio, I wouldn’t have these annoying alignment problems; the dragger would just use the primary part (a single simple part) for collision, and so these models would always align perfectly. »
> — [Roblox DevForum](https://devforum.roblox.com/t/dragger-setting-that-uses-only-model-primary-part-for-collision-checking/465390), consulté le 2026-12-17

> « This bug happens everytime I try to click and drag the meshpart on to the part, it seems to mess with the hitbox somehow, the only current way to fix this is to use the transform tool to re-align the parts every time and sometimes this doesn’t wo… »
> — [Roblox DevForum](https://devforum.roblox.com/t/dragger-setting-that-uses-only-model-primary-part-for-collision-checking/465390), consulté le 2026-12-17


## Problèmes connus

À compléter.

## Alternatives

À compléter.

## Tests dans Roblox Studio

- Testé : **non**
- Conditions : —
- Résultat : —

## Questions ouvertes

- Quels réglages exacts (valeurs, propriétés) pour « Model settings » ?
- Le résultat tient-il de nuit, à la lampe torche, sur mobile ?

## Scores (diagnostic, pas une preuve)

- Pertinence sujet : 0.5 · Contenu technique : 0.44 · Lien Roblox : oui
- Termes techniques repérés : meshpart, collision
