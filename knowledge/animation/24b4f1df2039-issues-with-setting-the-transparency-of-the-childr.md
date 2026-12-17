---
id: "vdn-24b4f1df2039"
title: "Issues with setting the transparency of the children in a model"
domain: "animation"
subdomain: "rigging"
status: "documente"
tested_in_studio: "non"
confidence: "faible"
confidence_reason: "3 passages techniques dont 2 avec action et objet identifiables, source de niveau 2 ; indice technique seulement, procédure complète non garantie ; aucun test dans Roblox Studio."
engine_version: "inconnue"
source_tier: 2
provider: "devforum"
official: false
sources:
  - "https://devforum.roblox.com/t/2527459"
accessed: "2026-12-17"
queries:
  - "Model settings"
created: "2026-12-17"
updated: "2026-12-17"
tags:
  - "vdn"
  - "animation"
  - "rigging"
  - "documente"
staff_posts: 0
accepted_answer: false
last_posted: "2023-08-18"
---

# Issues with setting the transparency of the children in a model

> **Documenté** · source [Roblox DevForum](https://devforum.roblox.com/t/issues-with-setting-the-transparency-of-the-children-in-a-model/2527459) · consultée le 2026-12-17 · **non testée dans Roblox Studio**

## Objectif

Répondre à : *Model settings* (sujet : Rigging et skinning).

## Description technique

À rédiger à partir des extraits ci-dessous (analyse humaine ou Ollama). Rien n'est affirmé ici sans source.

## Étapes reproductibles

Instructions extraites automatiquement : procedure partielle, ordre et fonctionnement non verifies.

1. Yeah I don’t know why I set all of the body parts transparency to 1 and when I set it to 0 and play the game the body parts are intact so there shouldn’t be an issue of the bodyparts falling out of the void or smthin -- [Roblox DevForum](https://devforum.roblox.com/t/issues-with-setting-the-transparency-of-the-children-in-a-model/2527459)
2. The bodyparts are still intact even when I set it to transparency = 1 and transparency = 0 to clear things up here -- [Roblox DevForum](https://devforum.roblox.com/t/issues-with-setting-the-transparency-of-the-children-in-a-model/2527459)

## Paramètres (sourcés)

- « local npcLocation: Model = game.ReplicatedStorage:WaitForChild("Rig") » — [Roblox DevForum](https://devforum.roblox.com/t/issues-with-setting-the-transparency-of-the-children-in-a-model/2527459)
- « The bodyparts are still intact even when I set it to transparency = 1 and transparency = 0 to clear things up here » — [Roblox DevForum](https://devforum.roblox.com/t/issues-with-setting-the-transparency-of-the-children-in-a-model/2527459)

## Limites connues de Roblox

- « Yeah I don’t know why I set all of the body parts transparency to 1 and when I set it to 0 and play the game the body parts are intact so there shouldn’t be an issue of the bodyparts falling out of the void or smthin » — [Roblox DevForum](https://devforum.roblox.com/t/issues-with-setting-the-transparency-of-the-children-in-a-model/2527459)

## Extraits justificatifs

> « local npcLocation: Model = game.ReplicatedStorage:WaitForChild("Rig") »
> — [Roblox DevForum](https://devforum.roblox.com/t/issues-with-setting-the-transparency-of-the-children-in-a-model/2527459), consulté le 2026-12-17

> « Yeah I don’t know why I set all of the body parts transparency to 1 and when I set it to 0 and play the game the body parts are intact so there shouldn’t be an issue of the bodyparts falling out of the void or smthin »
> — [Roblox DevForum](https://devforum.roblox.com/t/issues-with-setting-the-transparency-of-the-children-in-a-model/2527459), consulté le 2026-12-17

> « The bodyparts are still intact even when I set it to transparency = 1 and transparency = 0 to clear things up here »
> — [Roblox DevForum](https://devforum.roblox.com/t/issues-with-setting-the-transparency-of-the-children-in-a-model/2527459), consulté le 2026-12-17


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

- Pertinence sujet : 0.75 · Contenu technique : 0.48 · Lien Roblox : oui
- Termes techniques repérés : transparency, rig, decal
