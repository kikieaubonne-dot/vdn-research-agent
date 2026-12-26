---
id: "vdn-037bdb6f86e3"
title: "monancho/pixel-biosphere — Procedural pixel-art planet generator in TypeScript + WebGPU (proof of concept). Zoom from an orbiting globe down to a single riverba"
domain: "lighting"
subdomain: "lighting"
status: "candidat"
tested_in_studio: "non"
confidence: "faible"
confidence_reason: "1 passage(s) technique(s), 0 instruction(s) explicite(s) repérée(s), source de niveau 3 ; procédure à approfondir et à tester."
engine_version: "inconnue"
source_tier: 3
provider: "github"
official: false
sources:
  - "https://github.com/monancho/pixel-biosphere"
accessed: "2026-12-26"
queries:
  - "ambient exposure night"
created: "2026-12-26"
updated: "2026-12-26"
tags:
  - "vdn"
  - "lighting"
  - "lighting"
  - "candidat"
stars: 6
pushed: "2026-11-29"
license: "NOASSERTION"
---

# monancho/pixel-biosphere — Procedural pixel-art planet generator in TypeScript + WebGPU (proof of concept). Zoom from an orbiting globe down to a single riverba

> **Candidat** · source [GitHub](https://github.com/monancho/pixel-biosphere) · consultée le 2026-12-26 · **non testée dans Roblox Studio**

## Objectif

Répondre à : *ambient exposure night* (sujet : Éclairage de nuit et lampe torche).

## Description technique

À rédiger à partir des extraits ci-dessous (analyse humaine ou Ollama). Rien n'est affirmé ici sans source.

## Étapes reproductibles

Instructions extraites automatiquement : procedure partielle, ordre et fonctionnement non verifies.

Aucune instruction complete identifiee. Ne pas présenter cette fiche comme un tutoriel. Consulter la source.

## Paramètres (sourcés)

Aucun paramètre chiffré trouvé dans les extraits.

## Limites connues de Roblox

Aucune limite explicite trouvée dans les extraits.

## Extraits justificatifs

> « | Per-pixel light, water, fog and weather are expensive | Static ground, water and plants are baked; sun, shadows, ripples, fog and clouds are computed per frame in WGSL shaders (~0.8 ms/frame on the ground view). »
> — [GitHub](https://github.com/monancho/pixel-biosphere), consulté le 2026-12-26


## Problèmes connus

À compléter.

## Alternatives

À compléter.

## Tests dans Roblox Studio

- Testé : **non**
- Conditions : —
- Résultat : —

## Questions ouvertes

- Quels réglages exacts (valeurs, propriétés) pour « ambient exposure night » ?
- Quelles limites Roblox (performances, rendu à distance, appareils) pour « ambient exposure night » ?
- Le résultat tient-il de nuit, à la lampe torche, sur mobile ?

## Scores (diagnostic, pas une preuve)

- Pertinence sujet : 0.667 · Contenu technique : 0.2 · Lien Roblox : oui
- Termes techniques repérés : shadows, terrain
