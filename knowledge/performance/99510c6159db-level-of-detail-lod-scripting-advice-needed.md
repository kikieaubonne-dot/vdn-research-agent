---
id: "vdn-99510c6159db"
title: "Level of Detail (LOD) - Scripting Advice Needed"
domain: "performance"
subdomain: "performance"
status: "documente"
tested_in_studio: "non"
confidence: "faible"
confidence_reason: "5 passages techniques dont 3 avec action et objet identifiables, source de niveau 2 ; indice technique seulement, procédure complète non garantie ; aucun test dans Roblox Studio."
engine_version: "inconnue"
source_tier: 2
provider: "devforum"
official: false
sources:
  - "https://devforum.roblox.com/t/430910"
accessed: "2026-12-04"
queries:
  - "instance streaming level settings"
created: "2026-12-04"
updated: "2026-12-04"
tags:
  - "vdn"
  - "performance"
  - "performance"
  - "documente"
staff_posts: 0
accepted_answer: false
last_posted: "2020-01-13"
---

# Level of Detail (LOD) - Scripting Advice Needed

> **Documenté** · source [Roblox DevForum](https://devforum.roblox.com/t/level-of-detail-lod-scripting-advice-needed/430910) · consultée le 2026-12-04 · **non testée dans Roblox Studio**

## Objectif

Répondre à : *instance streaming level settings* (sujet : Performances et niveaux de détail).

## Description technique

À rédiger à partir des extraits ci-dessous (analyse humaine ou Ollama). Rien n'est affirmé ici sans source.

## Étapes reproductibles

Instructions extraites automatiquement : procedure partielle, ordre et fonctionnement non verifies.

1. You could identify when a player is close to a part using magnitude, and set the building with high detail transparency to 0, and the one with low detail to 1. -- [Roblox DevForum](https://devforum.roblox.com/t/level-of-detail-lod-scripting-advice-needed/430910)
2. @Conejin_Alt’s method of LOD is pretty simple, just have checks when a player is in a certain chunk, then “load” chunks by making them appear via transparency from 0 to 1(though if there are parts with different transparencies, you’ll have to store a table of some sort to keep track of the transparency and set them as usual). -- [Roblox DevForum](https://devforum.roblox.com/t/level-of-detail-lod-scripting-advice-needed/430910)
3. Just setting transparency or parent to something other than workspace will see a tender time improvement though. -- [Roblox DevForum](https://devforum.roblox.com/t/level-of-detail-lod-scripting-advice-needed/430910)

## Paramètres (sourcés)

- « StreamingEnabled is basically only creating instances that are nearby you, a LOD system essentially. » — [Roblox DevForum](https://devforum.roblox.com/t/level-of-detail-lod-scripting-advice-needed/430910)

## Limites connues de Roblox

- « The issue here is that I want to craft the best possible LOD system for my games that would actually reduce server strain noticeably and be worth the time and effort to create. » — [Roblox DevForum](https://devforum.roblox.com/t/level-of-detail-lod-scripting-advice-needed/430910)
- « StreamingEnabled is basically only creating instances that are nearby you, a LOD system essentially. » — [Roblox DevForum](https://devforum.roblox.com/t/level-of-detail-lod-scripting-advice-needed/430910)

## Extraits justificatifs

> « The issue here is that I want to craft the best possible LOD system for my games that would actually reduce server strain noticeably and be worth the time and effort to create. »
> — [Roblox DevForum](https://devforum.roblox.com/t/level-of-detail-lod-scripting-advice-needed/430910), consulté le 2026-12-04

> « You could identify when a player is close to a part using magnitude, and set the building with high detail transparency to 0, and the one with low detail to 1. »
> — [Roblox DevForum](https://devforum.roblox.com/t/level-of-detail-lod-scripting-advice-needed/430910), consulté le 2026-12-04

> « @Conejin_Alt’s method of LOD is pretty simple, just have checks when a player is in a certain chunk, then “load” chunks by making them appear via transparency from 0 to 1(though if there are parts with different transparencies, you’ll have to store a table of some sort to keep track of the transparency and set them as usual). »
> — [Roblox DevForum](https://devforum.roblox.com/t/level-of-detail-lod-scripting-advice-needed/430910), consulté le 2026-12-04

> « Just setting transparency or parent to something other than workspace will see a tender time improvement though. »
> — [Roblox DevForum](https://devforum.roblox.com/t/level-of-detail-lod-scripting-advice-needed/430910), consulté le 2026-12-04

> « StreamingEnabled is basically only creating instances that are nearby you, a LOD system essentially. »
> — [Roblox DevForum](https://devforum.roblox.com/t/level-of-detail-lod-scripting-advice-needed/430910), consulté le 2026-12-04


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

- Pertinence sujet : 1.0 · Contenu technique : 0.88 · Lien Roblox : oui
- Termes techniques repérés : lod, transparency, performance, render, collision, streaming, terrain
