---
id: "vdn-30718495e2a3"
title: "Create flickering lights"
domain: "architecture"
subdomain: "manor"
status: "documente"
tested_in_studio: "non"
confidence: "moyenne"
confidence_reason: "7 passages techniques dont 1 avec action et objet identifiables, source de niveau 1 (réponse du personnel Roblox / doc officielle) ; indice technique seulement, procédure complète non garantie ; aucun test dans Roblox Studio."
engine_version: "inconnue"
source_tier: 1
provider: "roblox_docs"
official: true
sources:
  - "https://create.roblox.com/docs/tutorials/use-case-tutorials/lighting/create-flickering-lights"
accessed: "2026-12-26"
queries:
  - "interior horror lighting tutorial Roblox Studio implementation compatibility"
created: "2026-12-26"
updated: "2026-12-26"
tags:
  - "vdn"
  - "architecture"
  - "manor"
  - "documente"
duplicate_excerpts: 1
---

# Create flickering lights

> **Documenté** · source [Documentation Roblox](https://create.roblox.com/docs/en-us/tutorials/use-case-tutorials/lighting/create-flickering-lights.md) · consultée le 2026-12-26 · **non testée dans Roblox Studio**

## Objectif

Répondre à : *interior horror lighting tutorial Roblox Studio implementation compatibility* (sujet : Manoir victorien horreur).

## Description technique

À rédiger à partir des extraits ci-dessous (analyse humaine ou Ollama). Rien n'est affirmé ici sans source.

## Étapes reproductibles

Instructions extraites automatiquement : procedure partielle, ordre et fonctionnement non verifies.

1. url: /docs/en-us/tutorials/use-case-tutorials/lighting/create-flickering-lights -- [Documentation Roblox](https://create.roblox.com/docs/en-us/tutorials/use-case-tutorials/lighting/create-flickering-lights.md)

## Paramètres (sourcés)

- « This type of data type is useful for creating flickering lights because you can specify how you want the lamp light's brightness to change over its lifetime, and when you change brightness from full intensity to no light at all in short succession, you can achieve a flickering effect. » — [Documentation Roblox](https://create.roblox.com/docs/en-us/tutorials/use-case-tutorials/lighting/create-flickering-lights.md)
- « Each square at the start and end of the number sequence is a **keypoint** that determines the value of the property at that point of the light brightness's lifetime. » — [Documentation Roblox](https://create.roblox.com/docs/en-us/tutorials/use-case-tutorials/lighting/create-flickering-lights.md)
- « When you first create a `Datatype.NumberSequence`, the graph is a straight line and the light remains the same brightness intensity throughout its lifetime, but by adding and moving keypoints around, you can create curves within the sequence and change the lamp's brightness over time. » — [Documentation Roblox](https://create.roblox.com/docs/en-us/tutorials/use-case-tutorials/lighting/create-flickering-lights.md)
- « While the lamp doesn't have a brightness `Datatype.NumberSequence` by default, you can create a brightness attribute, set it to a `Datatype.NumberSequence` type, then experiment by adding keypoints with different values until the light flickers at your set cadence. » — [Documentation Roblox](https://create.roblox.com/docs/en-us/tutorials/use-case-tutorials/lighting/create-flickering-lights.md)

## Limites connues de Roblox

- « In this guide, you can quickly create a flickering light animation using tools and methods available only within Studio with only a few basic assets, including a `.rbxm` file for the banker's lamp model that contains child `Class.MeshParts` you can customize to fit the aesthetic of your own games. » — [Documentation Roblox](https://create.roblox.com/docs/en-us/tutorials/use-case-tutorials/lighting/create-flickering-lights.md)
- « While the lamp doesn't have a brightness `Datatype.NumberSequence` by default, you can create a brightness attribute, set it to a `Datatype.NumberSequence` type, then experiment by adding keypoints with different values until the light flickers at your set cadence. » — [Documentation Roblox](https://create.roblox.com/docs/en-us/tutorials/use-case-tutorials/lighting/create-flickering-lights.md)

## Extraits justificatifs

> « url: /docs/en-us/tutorials/use-case-tutorials/lighting/create-flickering-lights »
> — [Documentation Roblox](https://create.roblox.com/docs/en-us/tutorials/use-case-tutorials/lighting/create-flickering-lights.md), consulté le 2026-12-26

> « In this guide, you can quickly create a flickering light animation using tools and methods available only within Studio with only a few basic assets, including a `.rbxm` file for the banker's lamp model that contains child `Class.MeshParts` you can customize to fit the aesthetic of your own games. »
> — [Documentation Roblox](https://create.roblox.com/docs/en-us/tutorials/use-case-tutorials/lighting/create-flickering-lights.md), consulté le 2026-12-26

> « To import the [BankersLamp](../../../assets/tutorials/creating-flickering-lights/BankersLamp.rbxm) `.rbxm`: »
> — [Documentation Roblox](https://create.roblox.com/docs/en-us/tutorials/use-case-tutorials/lighting/create-flickering-lights.md), consulté le 2026-12-26

> « This type of data type is useful for creating flickering lights because you can specify how you want the lamp light's brightness to change over its lifetime, and when you change brightness from full intensity to no light at all in short succession, you can achieve a flickering effect. »
> — [Documentation Roblox](https://create.roblox.com/docs/en-us/tutorials/use-case-tutorials/lighting/create-flickering-lights.md), consulté le 2026-12-26

> « Each square at the start and end of the number sequence is a **keypoint** that determines the value of the property at that point of the light brightness's lifetime. »
> — [Documentation Roblox](https://create.roblox.com/docs/en-us/tutorials/use-case-tutorials/lighting/create-flickering-lights.md), consulté le 2026-12-26

> « When you first create a `Datatype.NumberSequence`, the graph is a straight line and the light remains the same brightness intensity throughout its lifetime, but by adding and moving keypoints around, you can create curves within the sequence and change the lamp's brightness over time. »
> — [Documentation Roblox](https://create.roblox.com/docs/en-us/tutorials/use-case-tutorials/lighting/create-flickering-lights.md), consulté le 2026-12-26

> « While the lamp doesn't have a brightness `Datatype.NumberSequence` by default, you can create a brightness attribute, set it to a `Datatype.NumberSequence` type, then experiment by adding keypoints with different values until the light flickers at your set cadence. »
> — [Documentation Roblox](https://create.roblox.com/docs/en-us/tutorials/use-case-tutorials/lighting/create-flickering-lights.md), consulté le 2026-12-26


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
- Termes techniques repérés : meshpart, lighting, export, import, animation, brightness
