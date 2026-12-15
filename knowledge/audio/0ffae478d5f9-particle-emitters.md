---
id: "vdn-0ffae478d5f9"
title: "Particle emitters"
domain: "audio"
subdomain: "spatial_audio"
status: "documente"
tested_in_studio: "non"
confidence: "moyenne"
confidence_reason: "8 passages techniques dont 4 avec action et objet identifiables, source de niveau 1 (réponse du personnel Roblox / doc officielle) ; indice technique seulement, procédure complète non garantie ; aucun test dans Roblox Studio."
engine_version: "inconnue"
source_tier: 1
provider: "roblox_docs"
official: true
sources:
  - "https://create.roblox.com/docs/effects/particle-emitters"
accessed: "2026-12-15"
queries:
  - "spatial audio emitter"
created: "2026-12-15"
updated: "2026-12-15"
tags:
  - "vdn"
  - "audio"
  - "spatial_audio"
  - "documente"
---

# Particle emitters

> **Documenté** · source [Documentation Roblox](https://create.roblox.com/docs/en-us/effects/particle-emitters.md) · consultée le 2026-12-15 · **non testée dans Roblox Studio**

## Objectif

Répondre à : *spatial audio emitter* (sujet : Sons spatialisés et ambiance).

## Description technique

À rédiger à partir des extraits ci-dessous (analyse humaine ou Ollama). Rien n'est affirmé ici sans source.

## Étapes reproductibles

Instructions extraites automatiquement : procedure partielle, ordre et fonctionnement non verifies.

1. By default, particle emitters have particles with a white sparkle texture, but you can change it to any texture to achieve interesting effects. -- [Documentation Roblox](https://create.roblox.com/docs/en-us/effects/particle-emitters.md)
2. If you're creating an image to use as a particle texture, it's best to use `.png` format with a transparent background. -- [Documentation Roblox](https://create.roblox.com/docs/en-us/effects/particle-emitters.md)
3. > **Info:** For steps on how to import an image for use as a particle texture, see [here](/docs/en-us/projects/assets/manager.md#asset-import). -- [Documentation Roblox](https://create.roblox.com/docs/en-us/effects/particle-emitters.md)
4. For details on how to set particles to either a specific opacity or to a number sequence, follow the process in customizing [Size](#size) but use the emitter's `Class.ParticleEmitter.Transparency|Transparency` property field instead. -- [Documentation Roblox](https://create.roblox.com/docs/en-us/effects/particle-emitters.md)

## Paramètres (sourcés)

Aucun paramètre chiffré trouvé dans les extraits.

## Limites connues de Roblox

Aucune limite explicite trouvée dans les extraits.

## Extraits justificatifs

> « The `Class.ParticleEmitter.Texture|Texture` property renders the image that each particle displays. »
> — [Documentation Roblox](https://create.roblox.com/docs/en-us/effects/particle-emitters.md), consulté le 2026-12-15

> « By default, particle emitters have particles with a white sparkle texture, but you can change it to any texture to achieve interesting effects. »
> — [Documentation Roblox](https://create.roblox.com/docs/en-us/effects/particle-emitters.md), consulté le 2026-12-15

> « If you're creating an image to use as a particle texture, it's best to use `.png` format with a transparent background. »
> — [Documentation Roblox](https://create.roblox.com/docs/en-us/effects/particle-emitters.md), consulté le 2026-12-15

> « If your texture is grayscale with no alpha channel, try setting the particle emitter's `Class.ParticleEmitter.LightEmission|LightEmission` property to `1` to hide the darker regions. »
> — [Documentation Roblox](https://create.roblox.com/docs/en-us/effects/particle-emitters.md), consulté le 2026-12-15

> « > **Info:** For steps on how to import an image for use as a particle texture, see [here](/docs/en-us/projects/assets/manager.md#asset-import). »
> — [Documentation Roblox](https://create.roblox.com/docs/en-us/effects/particle-emitters.md), consulté le 2026-12-15

> « The `Class.ParticleEmitter.Color|Color` property tints each particle's texture to either a specific hue, or to a color gradient across its [lifetime](#lifetime). »
> — [Documentation Roblox](https://create.roblox.com/docs/en-us/effects/particle-emitters.md), consulté le 2026-12-15

> « The `Class.ParticleEmitter.Transparency|Transparency` property sets the opacity of each particle as a consistent value, or as an opacity sequence across its [lifetime](#lifetime). »
> — [Documentation Roblox](https://create.roblox.com/docs/en-us/effects/particle-emitters.md), consulté le 2026-12-15

> « For details on how to set particles to either a specific opacity or to a number sequence, follow the process in customizing [Size](#size) but use the emitter's `Class.ParticleEmitter.Transparency|Transparency` property field instead. »
> — [Documentation Roblox](https://create.roblox.com/docs/en-us/effects/particle-emitters.md), consulté le 2026-12-15


## Problèmes connus

À compléter.

## Alternatives

À compléter.

## Tests dans Roblox Studio

- Testé : **non**
- Conditions : —
- Résultat : —

## Questions ouvertes

- Quels réglages exacts (valeurs, propriétés) pour « spatial audio emitter » ?
- Quelles limites Roblox (performances, rendu à distance, appareils) pour « spatial audio emitter » ?
- Le résultat tient-il de nuit, à la lampe torche, sur mobile ?

## Scores (diagnostic, pas une preuve)

- Pertinence sujet : 0.667 · Contenu technique : 1.0 · Lien Roblox : oui
- Termes techniques repérés : transparency, lighting, texture, textures, performance, render, import, animation, brightness, resolution
