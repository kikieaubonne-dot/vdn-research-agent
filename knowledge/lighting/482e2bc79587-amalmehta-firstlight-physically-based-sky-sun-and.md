---
id: "vdn-482e2bc79587"
title: "amalmehta/Firstlight — Physically based sky, sun and haze for three.js: one atmosphere model lights the whole scene"
domain: "lighting"
subdomain: "lighting"
status: "candidat"
tested_in_studio: "non"
confidence: "faible"
confidence_reason: "4 passage(s) technique(s), 1 instruction(s) explicite(s) repérée(s), source de niveau 3 ; procédure à approfondir et à tester."
engine_version: "inconnue"
source_tier: 3
provider: "github"
official: false
sources:
  - "https://github.com/amalmehta/firstlight"
accessed: "2026-12-28"
queries:
  - "Atmosphere density haze"
created: "2026-12-28"
updated: "2026-12-28"
tags:
  - "vdn"
  - "lighting"
  - "lighting"
  - "candidat"
stars: 0
pushed: "2026-12-22"
license: "MIT"
---

# amalmehta/Firstlight — Physically based sky, sun and haze for three.js: one atmosphere model lights the whole scene

> **Candidat** · source [GitHub](https://github.com/amalmehta/Firstlight) · consultée le 2026-12-28 · **non testée dans Roblox Studio**

## Objectif

Répondre à : *Atmosphere density haze* (sujet : Éclairage de nuit et lampe torche).

## Description technique

À rédiger à partir des extraits ci-dessous (analyse humaine ou Ollama). Rien n'est affirmé ici sans source.

## Étapes reproductibles

Instructions extraites automatiquement : procedure partielle, ordre et fonctionnement non verifies.

1. | Terrain sky occlusion: GPU bake vs CPU reference | 0.002 max difference | -- [GitHub](https://github.com/amalmehta/Firstlight)

## Paramètres (sourcés)

- « const terrain = await Terrain.load({ seed: 7 }); // eroded valley, built in a Web Worker » — [GitHub](https://github.com/amalmehta/Firstlight)

## Limites connues de Roblox

- « | Terrain sky occlusion: GPU bake vs CPU reference | 0.002 max difference | » — [GitHub](https://github.com/amalmehta/Firstlight)

## Extraits justificatifs

> « import { createStage, Terrain } from 'firstlight'; »
> — [GitHub](https://github.com/amalmehta/Firstlight), consulté le 2026-12-28

> « const terrain = await Terrain.load({ seed: 7 }); // eroded valley, built in a Web Worker »
> — [GitHub](https://github.com/amalmehta/Firstlight), consulté le 2026-12-28

> « | Terrain sky occlusion: GPU bake vs CPU reference | 0.002 max difference | »
> — [GitHub](https://github.com/amalmehta/Firstlight), consulté le 2026-12-28

> « | Cloud lighting vs a Monte Carlo path trace of a thick cloud slab | 35% RMS, worst 1.7× (the usual a = b = c = ½ octaves: 2.5–6× too dark) | »
> — [GitHub](https://github.com/amalmehta/Firstlight), consulté le 2026-12-28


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

- Pertinence sujet : 0.667 · Contenu technique : 0.76 · Lien Roblox : oui
- Termes techniques repérés : bake, shadow, shadows, lighting, import, atmosphere, terrain
