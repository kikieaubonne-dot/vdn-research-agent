---
id: "vdn-8253c0dc656c"
title: "Custom particle effects"
domain: "animation"
subdomain: "rigging"
status: "documente"
tested_in_studio: "non"
confidence: "moyenne"
confidence_reason: "5 passages techniques dont 4 avec action et objet identifiables, source de niveau 1 (réponse du personnel Roblox / doc officielle) ; indice technique seulement, procédure complète non garantie ; aucun test dans Roblox Studio."
engine_version: "inconnue"
source_tier: 1
provider: "roblox_docs"
official: true
sources:
  - "https://create.roblox.com/docs/tutorials/use-case-tutorials/vfx/custom-particle-effects"
accessed: "2026-12-22"
queries:
  - "custom rig Motor6D tutorial Roblox Studio implementation compatibility"
created: "2026-12-22"
updated: "2026-12-22"
tags:
  - "vdn"
  - "animation"
  - "rigging"
  - "documente"
---

# Custom particle effects

> **Documenté** · source [Documentation Roblox](https://create.roblox.com/docs/en-us/tutorials/use-case-tutorials/vfx/custom-particle-effects.md) · consultée le 2026-12-22 · **non testée dans Roblox Studio**

## Objectif

Répondre à : *custom rig Motor6D tutorial Roblox Studio implementation compatibility* (sujet : Rigging et skinning).

## Description technique

À rédiger à partir des extraits ci-dessous (analyse humaine ou Ollama). Rien n'est affirmé ici sans source.

## Étapes reproductibles

Instructions extraites automatiquement : procedure partielle, ordre et fonctionnement non verifies.

1. Change the emitter's **Texture** property to `rbxassetid://3845808160`. -- [Documentation Roblox](https://create.roblox.com/docs/en-us/tutorials/use-case-tutorials/vfx/custom-particle-effects.md)
2. Despite the change of texture, the volcano effect still doesn't look much like smoke. -- [Documentation Roblox](https://create.roblox.com/docs/en-us/tutorials/use-case-tutorials/vfx/custom-particle-effects.md)
3. Start with **Transparency** which can be used to create a fading effect. -- [Documentation Roblox](https://create.roblox.com/docs/en-us/tutorials/use-case-tutorials/vfx/custom-particle-effects.md)
4. Open the sequence window for the emitter's **Transparency** by clicking the three dots next to the property. -- [Documentation Roblox](https://create.roblox.com/docs/en-us/tutorials/use-case-tutorials/vfx/custom-particle-effects.md)

## Paramètres (sourcés)

Aucun paramètre chiffré trouvé dans les extraits.

## Limites connues de Roblox

- « Despite the change of texture, the volcano effect still doesn't look much like smoke. » — [Documentation Roblox](https://create.roblox.com/docs/en-us/tutorials/use-case-tutorials/vfx/custom-particle-effects.md)

## Extraits justificatifs

> « A `Class.ParticleEmitter` has a property called **Texture** that determines the image that will be repeated in the effect. »
> — [Documentation Roblox](https://create.roblox.com/docs/en-us/tutorials/use-case-tutorials/vfx/custom-particle-effects.md), consulté le 2026-12-22

> « Change the emitter's **Texture** property to `rbxassetid://3845808160`. »
> — [Documentation Roblox](https://create.roblox.com/docs/en-us/tutorials/use-case-tutorials/vfx/custom-particle-effects.md), consulté le 2026-12-22

> « Despite the change of texture, the volcano effect still doesn't look much like smoke. »
> — [Documentation Roblox](https://create.roblox.com/docs/en-us/tutorials/use-case-tutorials/vfx/custom-particle-effects.md), consulté le 2026-12-22

> « Start with **Transparency** which can be used to create a fading effect. »
> — [Documentation Roblox](https://create.roblox.com/docs/en-us/tutorials/use-case-tutorials/vfx/custom-particle-effects.md), consulté le 2026-12-22

> « Open the sequence window for the emitter's **Transparency** by clicking the three dots next to the property. »
> — [Documentation Roblox](https://create.roblox.com/docs/en-us/tutorials/use-case-tutorials/vfx/custom-particle-effects.md), consulté le 2026-12-22


## Problèmes connus

À compléter.

## Alternatives

À compléter.

## Tests dans Roblox Studio

- Testé : **non**
- Conditions : —
- Résultat : —

## Questions ouvertes

- Quels réglages exacts (valeurs, propriétés) pour « custom rig Motor6D tutorial Roblox Studio implementation compatibility » ?
- Le résultat tient-il de nuit, à la lampe torche, sur mobile ?

## Scores (diagnostic, pas une preuve)

- Pertinence sujet : 0.5 · Contenu technique : 0.72 · Lien Roblox : oui
- Termes techniques repérés : transparency, texture, textures
