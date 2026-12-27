---
id: "vdn-40333460d178"
title: "Sun Shadow vs Light Shadow Resolution"
domain: "lighting"
subdomain: "lighting"
status: "candidat"
tested_in_studio: "non"
confidence: "faible"
confidence_reason: "2 passage(s) technique(s), 0 instruction(s) explicite(s) repérée(s), source de niveau 2 ; procédure à approfondir et à tester."
engine_version: "inconnue"
source_tier: 2
provider: "devforum"
official: false
sources:
  - "https://devforum.roblox.com/t/4106814"
accessed: "2026-12-27"
queries:
  - "light shadows performance"
created: "2026-12-27"
updated: "2026-12-27"
tags:
  - "vdn"
  - "lighting"
  - "lighting"
  - "candidat"
staff_posts: 0
accepted_answer: false
last_posted: "2026-04-09"
---

# Sun Shadow vs Light Shadow Resolution

> **Candidat** · source [Roblox DevForum](https://devforum.roblox.com/t/sun-shadow-vs-light-shadow-resolution/4106814) · consultée le 2026-12-27 · **non testée dans Roblox Studio**

## Objectif

Répondre à : *light shadows performance* (sujet : Éclairage de nuit et lampe torche).

## Description technique

À rédiger à partir des extraits ci-dessous (analyse humaine ou Ollama). Rien n'est affirmé ici sans source.

## Étapes reproductibles

Instructions extraites automatiquement : procedure partielle, ordre et fonctionnement non verifies.

Aucune instruction complete identifiee. Ne pas présenter cette fiche comme un tutoriel. Consulter la source.

## Paramètres (sourcés)

Aucun paramètre chiffré trouvé dans les extraits.

## Limites connues de Roblox

- « Local lights, on the other hand, only need to shadow a small focused area, so they can dedicate more resolution to that smaller region, producing sharper shadows. » — [Roblox DevForum](https://devforum.roblox.com/t/sun-shadow-vs-light-shadow-resolution/4106814)

## Extraits justificatifs

> « Sun shadows use cascaded shadow maps (CSM), which need to cover the entire visible scene across a large area. »
> — [Roblox DevForum](https://devforum.roblox.com/t/sun-shadow-vs-light-shadow-resolution/4106814), consulté le 2026-12-27

> « Local lights, on the other hand, only need to shadow a small focused area, so they can dedicate more resolution to that smaller region, producing sharper shadows. »
> — [Roblox DevForum](https://devforum.roblox.com/t/sun-shadow-vs-light-shadow-resolution/4106814), consulté le 2026-12-27


## Problèmes connus

À compléter.

## Alternatives

À compléter.

## Tests dans Roblox Studio

- Testé : **non**
- Conditions : —
- Résultat : —

## Questions ouvertes

- Quels réglages exacts (valeurs, propriétés) pour « light shadows performance » ?
- Le résultat tient-il de nuit, à la lampe torche, sur mobile ?

## Scores (diagnostic, pas une preuve)

- Pertinence sujet : 0.583 · Contenu technique : 0.44 · Lien Roblox : oui
- Termes techniques repérés : shadow, shadows, render, rendering, resolution
