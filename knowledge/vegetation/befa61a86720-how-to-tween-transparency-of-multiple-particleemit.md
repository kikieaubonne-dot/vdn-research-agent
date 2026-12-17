---
id: "vdn-befa61a86720"
title: "How to tween transparency of multiple ParticleEmitters? (Using for loop)"
domain: "vegetation"
subdomain: "spruce"
status: "documente"
tested_in_studio: "non"
confidence: "moyenne"
confidence_reason: "5 passages techniques dont 1 avec action et objet identifiables, source de niveau 1 (réponse du personnel Roblox / doc officielle) ; indice technique seulement, procédure complète non garantie ; aucun test dans Roblox Studio."
engine_version: "inconnue"
source_tier: 1
provider: "devforum"
official: true
sources:
  - "https://devforum.roblox.com/t/2651140"
accessed: "2026-12-17"
queries:
  - "ParticleEmitter Transparency"
created: "2026-12-17"
updated: "2026-12-17"
tags:
  - "vdn"
  - "vegetation"
  - "spruce"
  - "documente"
staff_posts: 1
accepted_answer: true
last_posted: "2023-10-18"
---

# How to tween transparency of multiple ParticleEmitters? (Using for loop)

> **Documenté** · source [Roblox DevForum](https://devforum.roblox.com/t/how-to-tween-transparency-of-multiple-particleemitters-using-for-loop/2651140) · consultée le 2026-12-17 · **non testée dans Roblox Studio**

## Objectif

Répondre à : *ParticleEmitter Transparency* (sujet : Épicéa enneigé réaliste).

## Description technique

À rédiger à partir des extraits ci-dessous (analyse humaine ou Ollama). Rien n'est affirmé ici sans source.

## Étapes reproductibles

Instructions extraites automatiquement : procedure partielle, ordre et fonctionnement non verifies.

1. local Tween = TS:Create(NumVal,TweenInfo,{Value = --[[Transparency]]) -- [Roblox DevForum](https://devforum.roblox.com/t/how-to-tween-transparency-of-multiple-particleemitters-using-for-loop/2651140)

## Paramètres (sourcés)

- « local Tween = TS:Create(NumVal,TweenInfo,{Value = --[[Transparency]]) » — [Roblox DevForum](https://devforum.roblox.com/t/how-to-tween-transparency-of-multiple-particleemitters-using-for-loop/2651140)
- « ParticleEmitter.Transparency = NumberSequence.new(NumVal.Value) » — [Roblox DevForum](https://devforum.roblox.com/t/how-to-tween-transparency-of-multiple-particleemitters-using-for-loop/2651140)
- « v.Transparency = NumberSequence.new(NumVal.Value) » — [Roblox DevForum](https://devforum.roblox.com/t/how-to-tween-transparency-of-multiple-particleemitters-using-for-loop/2651140)
- « particle.Transparency = NumberSequence.new(NumberValue.Value) » — [Roblox DevForum](https://devforum.roblox.com/t/how-to-tween-transparency-of-multiple-particleemitters-using-for-loop/2651140)

## Limites connues de Roblox

- « I found only how to tween transparency of one ParticleEmitter on the Developer Hub (using NumberValue), but what if I want multiple effects to appear at some point and then they fade out smoothly? » — [Roblox DevForum](https://devforum.roblox.com/t/how-to-tween-transparency-of-multiple-particleemitters-using-for-loop/2651140)

## Extraits justificatifs

> « I found only how to tween transparency of one ParticleEmitter on the Developer Hub (using NumberValue), but what if I want multiple effects to appear at some point and then they fade out smoothly? »
> — [Roblox DevForum](https://devforum.roblox.com/t/how-to-tween-transparency-of-multiple-particleemitters-using-for-loop/2651140), consulté le 2026-12-17

> « local Tween = TS:Create(NumVal,TweenInfo,{Value = --[[Transparency]]) »
> — [Roblox DevForum](https://devforum.roblox.com/t/how-to-tween-transparency-of-multiple-particleemitters-using-for-loop/2651140), consulté le 2026-12-17

> « ParticleEmitter.Transparency = NumberSequence.new(NumVal.Value) »
> — [Roblox DevForum](https://devforum.roblox.com/t/how-to-tween-transparency-of-multiple-particleemitters-using-for-loop/2651140), consulté le 2026-12-17

> « v.Transparency = NumberSequence.new(NumVal.Value) »
> — [Roblox DevForum](https://devforum.roblox.com/t/how-to-tween-transparency-of-multiple-particleemitters-using-for-loop/2651140), consulté le 2026-12-17

> « particle.Transparency = NumberSequence.new(NumberValue.Value) »
> — [Roblox DevForum](https://devforum.roblox.com/t/how-to-tween-transparency-of-multiple-particleemitters-using-for-loop/2651140), consulté le 2026-12-17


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

- Pertinence sujet : 0.6 · Contenu technique : 0.68 · Lien Roblox : oui
- Termes techniques repérés : transparency, animation
