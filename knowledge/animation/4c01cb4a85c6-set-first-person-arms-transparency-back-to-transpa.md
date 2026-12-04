---
id: "vdn-4c01cb4a85c6"
title: "Set first person arms transparency back to transparent"
domain: "animation"
subdomain: "fp_hands"
status: "documente"
tested_in_studio: "non"
confidence: "faible"
confidence_reason: "3 passages techniques dont 2 avec action et objet identifiables, source de niveau 2 ; indice technique seulement, procédure complète non garantie ; aucun test dans Roblox Studio."
engine_version: "inconnue"
source_tier: 2
provider: "devforum"
official: false
sources:
  - "https://devforum.roblox.com/t/2041507"
accessed: "2026-12-04"
queries:
  - "first person arms settings"
created: "2026-12-04"
updated: "2026-12-04"
tags:
  - "vdn"
  - "animation"
  - "fp_hands"
  - "documente"
staff_posts: 0
accepted_answer: false
last_posted: "2022-11-03"
---

# Set first person arms transparency back to transparent

> **Documenté** · source [Roblox DevForum](https://devforum.roblox.com/t/set-first-person-arms-transparency-back-to-transparent/2041507) · consultée le 2026-12-04 · **non testée dans Roblox Studio**

## Objectif

Répondre à : *first person arms settings* (sujet : Mains et bras en vue FPS).

## Description technique

À rédiger à partir des extraits ci-dessous (analyse humaine ou Ollama). Rien n'est affirmé ici sans source.

## Étapes reproductibles

Instructions extraites automatiquement : procedure partielle, ordre et fonctionnement non verifies.

1. You can’t set the transparency back because of this code you wrote. -- [Roblox DevForum](https://devforum.roblox.com/t/set-first-person-arms-transparency-back-to-transparent/2041507)
2. Maybe instead of setting the modifier to the transparency of the part, set it to a variable, and use RunService to set the modifier every frame. -- [Roblox DevForum](https://devforum.roblox.com/t/set-first-person-arms-transparency-back-to-transparent/2041507)

## Paramètres (sourcés)

- « bodyPart.LocalTransparencyModifier = bodyPart.Transparency » — [Roblox DevForum](https://devforum.roblox.com/t/set-first-person-arms-transparency-back-to-transparent/2041507)

## Limites connues de Roblox

Aucune limite explicite trouvée dans les extraits.

## Extraits justificatifs

> « bodyPart.LocalTransparencyModifier = bodyPart.Transparency »
> — [Roblox DevForum](https://devforum.roblox.com/t/set-first-person-arms-transparency-back-to-transparent/2041507), consulté le 2026-12-04

> « You can’t set the transparency back because of this code you wrote. »
> — [Roblox DevForum](https://devforum.roblox.com/t/set-first-person-arms-transparency-back-to-transparent/2041507), consulté le 2026-12-04

> « Maybe instead of setting the modifier to the transparency of the part, set it to a variable, and use RunService to set the modifier every frame. »
> — [Roblox DevForum](https://devforum.roblox.com/t/set-first-person-arms-transparency-back-to-transparent/2041507), consulté le 2026-12-04


## Problèmes connus

À compléter.

## Alternatives

À compléter.

## Tests dans Roblox Studio

- Testé : **non**
- Conditions : —
- Résultat : —

## Questions ouvertes

- Quelles limites Roblox (performances, rendu à distance, appareils) pour « first person arms settings » ?
- Le résultat tient-il de nuit, à la lampe torche, sur mobile ?

## Scores (diagnostic, pas une preuve)

- Pertinence sujet : 0.5 · Contenu technique : 0.4 · Lien Roblox : oui
- Termes techniques repérés : transparency
