---
id: "vdn-ee3ff01b77fa"
title: "ParticleEmitter2D renders blurry flipbook textures until Size is temporarily increased once"
domain: "audio"
subdomain: "spatial_audio"
status: "documente"
tested_in_studio: "non"
confidence: "faible"
confidence_reason: "8 passages techniques dont 1 avec action et objet identifiables, source de niveau 2 ; indice technique seulement, procédure complète non garantie ; aucun test dans Roblox Studio."
engine_version: "inconnue"
source_tier: 2
provider: "devforum"
official: false
sources:
  - "https://devforum.roblox.com/t/5034773"
accessed: "2026-12-20"
queries:
  - "ParticleEmitter2D settings"
created: "2026-12-20"
updated: "2026-12-20"
tags:
  - "vdn"
  - "audio"
  - "spatial_audio"
  - "documente"
staff_posts: 0
accepted_answer: false
last_posted: "2026-12-18"
---

# ParticleEmitter2D renders blurry flipbook textures until Size is temporarily increased once

> **Documenté** · source [Roblox DevForum](https://devforum.roblox.com/t/particleemitter2d-renders-blurry-flipbook-textures-until-size-is-temporarily-increased-once/5034773) · consultée le 2026-12-20 · **non testée dans Roblox Studio**

## Objectif

Répondre à : *ParticleEmitter2D settings* (sujet : Sons spatialisés et ambiance).

## Description technique

À rédiger à partir des extraits ci-dessous (analyse humaine ou Ollama). Rien n'est affirmé ici sans source.

## Étapes reproductibles

Instructions extraites automatiquement : procedure partielle, ordre et fonctionnement non verifies.

1. ParticleEmitter2D renders flipbook textures at a significantly lower resolution than expected, even when graphics quality is set to maximum. -- [Roblox DevForum](https://devforum.roblox.com/t/particleemitter2d-renders-blurry-flipbook-textures-until-size-is-temporarily-increased-once/5034773)

## Paramètres (sourcés)

- « local size, transparency = emitter.Size, emitter.Transparency » — [Roblox DevForum](https://devforum.roblox.com/t/particleemitter2d-renders-blurry-flipbook-textures-until-size-is-temporarily-increased-once/5034773)
- « emitter.Transparency = NumberSequence.new(1) » — [Roblox DevForum](https://devforum.roblox.com/t/particleemitter2d-renders-blurry-flipbook-textures-until-size-is-temporarily-increased-once/5034773)
- « emitter.Size, emitter.Transparency = size, transparency » — [Roblox DevForum](https://devforum.roblox.com/t/particleemitter2d-renders-blurry-flipbook-textures-until-size-is-temporarily-increased-once/5034773)

## Limites connues de Roblox

- « ParticleEmitter2D renders flipbook textures at a significantly lower resolution than expected, even when graphics quality is set to maximum. » — [Roblox DevForum](https://devforum.roblox.com/t/particleemitter2d-renders-blurry-flipbook-textures-until-size-is-temporarily-increased-once/5034773)

## Extraits justificatifs

> « ParticleEmitter2D renders flipbook textures at a significantly lower resolution than expected, even when graphics quality is set to maximum. »
> — [Roblox DevForum](https://devforum.roblox.com/t/particleemitter2d-renders-blurry-flipbook-textures-until-size-is-temporarily-increased-once/5034773), consulté le 2026-12-20

> « However, temporarily increasing the Size property from 60 to 1000 and then setting it back to 60 restores the texture’s original sharpness. »
> — [Roblox DevForum](https://devforum.roblox.com/t/particleemitter2d-renders-blurry-flipbook-textures-until-size-is-temporarily-increased-once/5034773), consulté le 2026-12-20

> « After performing this workaround, newly spawned particles using the same texture also render at full quality without requiring any further Size adjustments. »
> — [Roblox DevForum](https://devforum.roblox.com/t/particleemitter2d-renders-blurry-flipbook-textures-until-size-is-temporarily-increased-once/5034773), consulté le 2026-12-20

> « The final particle size and texture asset remain exactly the same before and after the workaround. »
> — [Roblox DevForum](https://devforum.roblox.com/t/particleemitter2d-renders-blurry-flipbook-textures-until-size-is-temporarily-increased-once/5034773), consulté le 2026-12-20

> « Texture quality should remain consistent regardless of the Size property’s previous values or whether the texture has previously been rendered at a larger size. »
> — [Roblox DevForum](https://devforum.roblox.com/t/particleemitter2d-renders-blurry-flipbook-textures-until-size-is-temporarily-increased-once/5034773), consulté le 2026-12-20

> « local size, transparency = emitter.Size, emitter.Transparency »
> — [Roblox DevForum](https://devforum.roblox.com/t/particleemitter2d-renders-blurry-flipbook-textures-until-size-is-temporarily-increased-once/5034773), consulté le 2026-12-20

> « emitter.Transparency = NumberSequence.new(1) »
> — [Roblox DevForum](https://devforum.roblox.com/t/particleemitter2d-renders-blurry-flipbook-textures-until-size-is-temporarily-increased-once/5034773), consulté le 2026-12-20

> « emitter.Size, emitter.Transparency = size, transparency »
> — [Roblox DevForum](https://devforum.roblox.com/t/particleemitter2d-renders-blurry-flipbook-textures-until-size-is-temporarily-increased-once/5034773), consulté le 2026-12-20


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

- Pertinence sujet : 0.5 · Contenu technique : 1.0 · Lien Roblox : oui
- Termes techniques repérés : transparency, texture, textures, render, streaming, resolution
