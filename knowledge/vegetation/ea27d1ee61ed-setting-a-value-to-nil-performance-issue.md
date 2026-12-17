---
id: "vdn-ea27d1ee61ed"
title: "Setting a value to nil: performance issue?"
domain: "vegetation"
subdomain: "rocks"
status: "candidat"
tested_in_studio: "non"
confidence: "faible"
confidence_reason: "3 passage(s) technique(s), 0 instruction(s) explicite(s) repérée(s), source de niveau 2 ; procédure à approfondir et à tester."
engine_version: "inconnue"
source_tier: 2
provider: "devforum"
official: false
sources:
  - "https://devforum.roblox.com/t/1271028"
accessed: "2026-12-17"
queries:
  - "rock scatter performance settings"
created: "2026-12-17"
updated: "2026-12-17"
tags:
  - "vdn"
  - "vegetation"
  - "rocks"
  - "candidat"
staff_posts: 0
accepted_answer: false
last_posted: "2022-06-05"
---

# Setting a value to nil: performance issue?

> **Candidat** · source [Roblox DevForum](https://devforum.roblox.com/t/setting-a-value-to-nil-performance-issue/1271028) · consultée le 2026-12-17 · **non testée dans Roblox Studio**

## Objectif

Répondre à : *rock scatter performance settings* (sujet : Rochers, souches, sous-bois).

## Description technique

À rédiger à partir des extraits ci-dessous (analyse humaine ou Ollama). Rien n'est affirmé ici sans source.

## Étapes reproductibles

Instructions extraites automatiquement : procedure partielle, ordre et fonctionnement non verifies.

Aucune instruction complete identifiee. Ne pas présenter cette fiche comme un tutoriel. Consulter la source.

## Paramètres (sourcés)

- « If I would have a dictionary with hundreds of thousands of values, and I would like to “remove” half of them (remove = either completely delete them from the dictionary or just set them to nil), would I clog up memory/cause slight performance issues by just setting them to NIL instead of using table.remove()? » — [Roblox DevForum](https://devforum.roblox.com/t/setting-a-value-to-nil-performance-issue/1271028)
- « I would have 50 array indexes used at the same time on average, but my question was asked this way, because if I just set them to NIL instead of just removing them, after a few minutes the complete list (10k+) indexes will be set to NIL, which is why I had the concern that it would cause performance issues. » — [Roblox DevForum](https://devforum.roblox.com/t/setting-a-value-to-nil-performance-issue/1271028)

## Limites connues de Roblox

Aucune limite explicite trouvée dans les extraits.

## Extraits justificatifs

> « If I would have a dictionary with hundreds of thousands of values, and I would like to “remove” half of them (remove = either completely delete them from the dictionary or just set them to nil), would I clog up memory/cause slight performance issues by just setting them to NIL instead of using table.remove()? »
> — [Roblox DevForum](https://devforum.roblox.com/t/setting-a-value-to-nil-performance-issue/1271028), consulté le 2026-12-17

> « I mean to start off, having a dictionary with loads and loads of values isn’t really the best for performance, and I mean; table.remove() would be better than just setting it to a nil value. »
> — [Roblox DevForum](https://devforum.roblox.com/t/setting-a-value-to-nil-performance-issue/1271028), consulté le 2026-12-17

> « I would have 50 array indexes used at the same time on average, but my question was asked this way, because if I just set them to NIL instead of just removing them, after a few minutes the complete list (10k+) indexes will be set to NIL, which is why I had the concern that it would cause performance issues. »
> — [Roblox DevForum](https://devforum.roblox.com/t/setting-a-value-to-nil-performance-issue/1271028), consulté le 2026-12-17


## Problèmes connus

À compléter.

## Alternatives

À compléter.

## Tests dans Roblox Studio

- Testé : **non**
- Conditions : —
- Résultat : —

## Questions ouvertes

- Quelles limites Roblox (performances, rendu à distance, appareils) pour « rock scatter performance settings » ?
- Le résultat tient-il de nuit, à la lampe torche, sur mobile ?

## Scores (diagnostic, pas une preuve)

- Pertinence sujet : 0.5 · Contenu technique : 0.4 · Lien Roblox : oui
- Termes techniques repérés : performance
