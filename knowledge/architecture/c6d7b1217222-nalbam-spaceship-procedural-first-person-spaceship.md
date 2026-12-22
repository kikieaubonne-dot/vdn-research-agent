---
id: "vdn-c6d7b1217222"
title: "nalbam/spaceship — Procedural first-person spaceship interior with interactive rooms, lighting, and audio, built with Three.js."
domain: "architecture"
subdomain: "manor"
status: "candidat"
tested_in_studio: "non"
confidence: "faible"
confidence_reason: "4 passage(s) technique(s), 0 instruction(s) explicite(s) repérée(s), source de niveau 3 ; procédure à approfondir et à tester."
engine_version: "inconnue"
source_tier: 3
provider: "github"
official: false
sources:
  - "https://github.com/nalbam/spaceship"
accessed: "2026-12-22"
queries:
  - "interior horror lighting"
created: "2026-12-22"
updated: "2026-12-22"
tags:
  - "vdn"
  - "architecture"
  - "manor"
  - "candidat"
stars: 5
pushed: "2026-11-08"
---

# nalbam/spaceship — Procedural first-person spaceship interior with interactive rooms, lighting, and audio, built with Three.js.

> **Candidat** · source [GitHub](https://github.com/nalbam/spaceship) · consultée le 2026-12-22 · **non testée dans Roblox Studio**

## Objectif

Répondre à : *interior horror lighting* (sujet : Manoir victorien horreur).

## Description technique

À rédiger à partir des extraits ci-dessous (analyse humaine ou Ollama). Rien n'est affirmé ici sans source.

## Étapes reproductibles

Instructions extraites automatiquement : procedure partielle, ordre et fonctionnement non verifies.

Aucune instruction complete identifiee. Ne pas présenter cette fiche comme un tutoriel. Consulter la source.

## Paramètres (sourcés)

Aucun paramètre chiffré trouvé dans les extraits.

## Limites connues de Roblox

- « (calls/triangles before/after, differing pixels and maximum channel » — [GitHub](https://github.com/nalbam/spaceship)

## Extraits justificatifs

> « | Graphics quality | `high` (default) | original look: N8AO (Medium) + full-resolution bloom, pixel ratio min(devicePixelRatio, 1.75); N8AO renders the scene (RenderPass off) | »
> — [GitHub](https://github.com/nalbam/spaceship), consulté le 2026-12-22

> « (calls/triangles before/after, differing pixels and maximum channel »
> — [GitHub](https://github.com/nalbam/spaceship), consulté le 2026-12-22

> « | `src/main.js` | renderer, scene, PMREM env, frame loop (`player.update`, then the `#room` HUD from `player.position`, then the other modules), settings menu wiring (load → apply before first frame, save on change, pause screen, game keys blocked while the overlay is visible), debug rig | »
> — [GitHub](https://github.com/nalbam/spaceship), consulté le 2026-12-22

> « | `src/settings.js` | settings defaults, validation/clamping, JSON parse/serialize, `localStorage` read/write with injected storage (no browser access at import) | »
> — [GitHub](https://github.com/nalbam/spaceship), consulté le 2026-12-22


## Problèmes connus

À compléter.

## Alternatives

À compléter.

## Tests dans Roblox Studio

- Testé : **non**
- Conditions : —
- Résultat : —

## Questions ouvertes

- Quels réglages exacts (valeurs, propriétés) pour « interior horror lighting » ?
- Le résultat tient-il de nuit, à la lampe torche, sur mobile ?

## Scores (diagnostic, pas une preuve)

- Pertinence sujet : 0.833 · Contenu technique : 0.96 · Lien Roblox : oui
- Termes techniques repérés : triangles, rig, lighting, material, textures, performance, render, collision, import, raycast, atmosphere, resolution
