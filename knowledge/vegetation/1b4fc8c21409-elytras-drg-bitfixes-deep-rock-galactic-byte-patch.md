---
id: "vdn-1b4fc8c21409"
title: "Elytras/drg-bitfixes — Deep Rock Galactic byte patches for bitfix: crash fixes and limit raises"
domain: "vegetation"
subdomain: "rocks"
status: "candidat"
tested_in_studio: "non"
confidence: "faible"
confidence_reason: "7 passage(s) technique(s), 1 instruction(s) explicite(s) repérée(s), source de niveau 3 ; procédure à approfondir et à tester."
engine_version: "inconnue"
source_tier: 3
provider: "github"
official: false
sources:
  - "https://github.com/elytras/drg-bitfixes"
accessed: "2026-12-18"
queries:
  - "rock scatter performance Roblox Studio implementation compatibility"
created: "2026-12-18"
updated: "2026-12-18"
tags:
  - "vdn"
  - "vegetation"
  - "rocks"
  - "candidat"
stars: 4
pushed: "2026-12-17"
---

# Elytras/drg-bitfixes — Deep Rock Galactic byte patches for bitfix: crash fixes and limit raises

> **Candidat** · source [GitHub](https://github.com/Elytras/drg-bitfixes) · consultée le 2026-12-18 · **non testée dans Roblox Studio**

## Objectif

Répondre à : *rock scatter performance Roblox Studio implementation compatibility* (sujet : Rochers, souches, sous-bois).

## Description technique

À rédiger à partir des extraits ci-dessous (analyse humaine ou Ollama). Rien n'est affirmé ici sans source.

## Étapes reproductibles

Instructions extraites automatiquement : procedure partielle, ordre et fonctionnement non verifies.

1. patterns of the terrain fix are kept unchanged, so it still covers release; this check could not rerun -- [GitHub](https://github.com/Elytras/drg-bitfixes)

## Paramètres (sourcés)

Aucun paramètre chiffré trouvé dans les extraits.

## Limites connues de Roblox

- « | `stickier_flame.lua` | **Stickier Flame.** Not a fix: sticky flames from the flamethrower stick to any actor they hit, not only terrain (so does the cryo cannon's sticky effect, which goes through the same spawner). » — [GitHub](https://github.com/Elytras/drg-bitfixes)
- « Flame wall segments and the Shard Diffractor's beam still stick to terrain only. » — [GitHub](https://github.com/Elytras/drg-bitfixes)
- « matches as often as it should (the terrain memory fix matches one of each pair of limit-check shapes, as on » — [GitHub](https://github.com/Elytras/drg-bitfixes)

## Extraits justificatifs

> « | `terrain_memory_crash_fix.lua` | **Terrain Memory Crash Fix.** "FSDVirtualMem::Commit failed with error: 487" (or "ExpandingArray out of range (MAXSIZE 67108864)") during heavy terrain destruction, such as chains of exploders. »
> — [GitHub](https://github.com/Elytras/drg-bitfixes), consulté le 2026-12-18

> « | `carve_crash_fix.lua` | **Carve Crash Fix.** An access violation (at 0x440, 0x630 or 0x3C0) while terrain is carved: a cell that is all rock or all air has no planes, and three routines read that empty plane list. »
> — [GitHub](https://github.com/Elytras/drg-bitfixes), consulté le 2026-12-18

> « | `stickier_flame.lua` | **Stickier Flame.** Not a fix: sticky flames from the flamethrower stick to any actor they hit, not only terrain (so does the cryo cannon's sticky effect, which goes through the same spawner). »
> — [GitHub](https://github.com/Elytras/drg-bitfixes), consulté le 2026-12-18

> « Flame wall segments and the Shard Diffractor's beam still stick to terrain only. »
> — [GitHub](https://github.com/Elytras/drg-bitfixes), consulté le 2026-12-18

> « | `terrain_spawn_crash_fix.lua` | **Terrain Spawn Crash Fix.** An access violation reading 0x3 at `FSD-Win64-Shipping.exe+0x1578230` mid-mission, on the experimental build CL-166125: while the game picks free spots on the cave surface (for enemy spawns), it reads a terrain chunk whose triangle group has no index list. »
> — [GitHub](https://github.com/Elytras/drg-bitfixes), consulté le 2026-12-18

> « matches as often as it should (the terrain memory fix matches one of each pair of limit-check shapes, as on »
> — [GitHub](https://github.com/Elytras/drg-bitfixes), consulté le 2026-12-18

> « patterns of the terrain fix are kept unchanged, so it still covers release; this check could not rerun »
> — [GitHub](https://github.com/Elytras/drg-bitfixes), consulté le 2026-12-18


## Problèmes connus

À compléter.

## Alternatives

À compléter.

## Tests dans Roblox Studio

- Testé : **non**
- Conditions : —
- Résultat : —

## Questions ouvertes

- Quels réglages exacts (valeurs, propriétés) pour « rock scatter performance Roblox Studio implementation compatibility » ?
- Le résultat tient-il de nuit, à la lampe torche, sur mobile ?

## Scores (diagnostic, pas une preuve)

- Pertinence sujet : 0.6 · Contenu technique : 1.0 · Lien Roblox : oui
- Termes techniques repérés : triangle, vertex, rendering, terrain
