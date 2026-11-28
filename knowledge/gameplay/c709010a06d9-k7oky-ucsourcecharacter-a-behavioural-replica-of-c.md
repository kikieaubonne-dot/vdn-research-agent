---
id: "vdn-c709010a06d9"
title: "K7oky/UCSourceCharacter — A behavioural replica of CS:GO player movement in Unreal Engine 5.6 — a line-by-line port of Source's CGameMovement/CCSGameMovement. B"
domain: "gameplay"
subdomain: "movement"
status: "candidat"
tested_in_studio: "non"
confidence: "faible"
confidence_reason: "8 passage(s) technique(s), 1 instruction(s) explicite(s) repérée(s), source de niveau 3 ; procédure à approfondir et à tester."
engine_version: "inconnue"
source_tier: 3
provider: "github"
official: false
sources:
  - "https://github.com/k7oky/ucsourcecharacter"
accessed: "2026-11-28"
queries:
  - "crouch sprint stamina Roblox Studio implementation compatibility"
created: "2026-11-28"
updated: "2026-11-28"
tags:
  - "vdn"
  - "gameplay"
  - "movement"
  - "candidat"
stars: 7
pushed: "2026-10-08"
license: "NOASSERTION"
---

# K7oky/UCSourceCharacter — A behavioural replica of CS:GO player movement in Unreal Engine 5.6 — a line-by-line port of Source's CGameMovement/CCSGameMovement. B

> **Candidat** · source [GitHub](https://github.com/K7oky/UCSourceCharacter) · consultée le 2026-11-28 · **non testée dans Roblox Studio**

## Objectif

Répondre à : *crouch sprint stamina Roblox Studio implementation compatibility* (sujet : Mouvements et contrôleur de personnage).

## Description technique

À rédiger à partir des extraits ci-dessous (analyse humaine ou Ollama). Rien n'est affirmé ici sans source.

## Étapes reproductibles

Instructions extraites automatiquement : procedure partielle, ordre et fonctionnement non verifies.

1. Create a **Physical Material** and set its **Surface Type** to it. -- [GitHub](https://github.com/K7oky/UCSourceCharacter)

## Paramètres (sourcés)

Aucun paramètre chiffré trouvé dans les extraits.

## Limites connues de Roblox

Aucune limite explicite trouvée dans les extraits.

## Extraits justificatifs

> « A fresh clone therefore opens to an empty level: create or import one, »
> — [GitHub](https://github.com/K7oky/UCSourceCharacter), consulté le 2026-11-28

> « Import the Sound Wave assets anywhere in `Content/`. »
> — [GitHub](https://github.com/K7oky/UCSourceCharacter), consulté le 2026-11-28

> « Create a **Physical Material** and set its **Surface Type** to it. »
> — [GitHub](https://github.com/K7oky/UCSourceCharacter), consulté le 2026-11-28

> « | Ladder | 200 ms interval, fixed volume 0.5, using the ladder's own material | »
> — [GitHub](https://github.com/K7oky/UCSourceCharacter), consulté le 2026-11-28

> « Export as **`gltf`, not `glb`** — GLB is capped at 2 GB by the spec and map exports do not fit. »
> — [GitHub](https://github.com/K7oky/UCSourceCharacter), consulté le 2026-11-28

> « The exported geometry is in **raw Source units**, and `UnitsToUU` is `1.0`, so the correct import »
> — [GitHub](https://github.com/K7oky/UCSourceCharacter), consulté le 2026-11-28

> « Set **Collision Complexity** to `Use Complex Collision As Simple`. »
> — [GitHub](https://github.com/K7oky/UCSourceCharacter), consulté le 2026-11-28

> « Disabling **Auto Generate Collision** in the import options avoids creating the hulls in the first »
> — [GitHub](https://github.com/K7oky/UCSourceCharacter), consulté le 2026-11-28


## Problèmes connus

À compléter.

## Alternatives

À compléter.

## Tests dans Roblox Studio

- Testé : **non**
- Conditions : —
- Résultat : —

## Questions ouvertes

- Quels réglages exacts (valeurs, propriétés) pour « crouch sprint stamina Roblox Studio implementation compatibility » ?
- Quelles limites Roblox (performances, rendu à distance, appareils) pour « crouch sprint stamina Roblox Studio implementation compatibility » ?
- Le résultat tient-il de nuit, à la lampe torche, sur mobile ?

## Scores (diagnostic, pas une preuve)

- Pertinence sujet : 0.9 · Contenu technique : 1.0 · Lien Roblox : oui
- Termes techniques repérés : triangle, triangles, vertices, shadow, material, render, collision, export, import
