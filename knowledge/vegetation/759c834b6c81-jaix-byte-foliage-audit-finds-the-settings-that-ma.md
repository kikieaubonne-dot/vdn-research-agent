---
id: "vdn-759c834b6c81"
title: "JaiX-byte/foliage-audit — Finds the settings that make Unreal Engine trees look wrong. Read-only, one Python file."
domain: "vegetation"
subdomain: "spruce"
status: "candidat"
tested_in_studio: "non"
confidence: "faible"
confidence_reason: "4 passage(s) technique(s), 2 instruction(s) explicite(s) repérée(s), source de niveau 3 ; procédure à approfondir et à tester."
engine_version: "inconnue"
source_tier: 3
provider: "github"
official: false
sources:
  - "https://github.com/jaix-byte/foliage-audit"
accessed: "2026-12-29"
queries:
  - "foliage SurfaceAppearance transparency settings"
created: "2026-12-29"
updated: "2026-12-29"
tags:
  - "vdn"
  - "vegetation"
  - "spruce"
  - "candidat"
stars: 0
pushed: "2026-12-25"
license: "MIT"
---

# JaiX-byte/foliage-audit — Finds the settings that make Unreal Engine trees look wrong. Read-only, one Python file.

> **Candidat** · source [GitHub](https://github.com/JaiX-byte/foliage-audit) · consultée le 2026-12-29 · **non testée dans Roblox Studio**

## Objectif

Répondre à : *foliage SurfaceAppearance transparency settings* (sujet : Épicéa enneigé réaliste).

## Description technique

À rédiger à partir des extraits ci-dessous (analyse humaine ou Ollama). Rien n'est affirmé ici sans source.

## Étapes reproductibles

Instructions extraites automatiquement : procedure partielle, ordre et fonctionnement non verifies.

1. import sys; sys.path.append(r"C:\path\to\foliage-audit"); import foliage_audit; foliage_audit.run("/Game/MyTrees") -- [GitHub](https://github.com/JaiX-byte/foliage-audit)
2. - Materials that use Material Attributes are not traced for wind or opacity. -- [GitHub](https://github.com/JaiX-byte/foliage-audit)

## Paramètres (sourcés)

- « & "C:\path\to\UE_5.8\Engine\Binaries\Win64\UnrealEditor-Cmd.exe" "C:\path\to\MyGame.uproject" -run=pythonscript '-script="C:\path\to\foliage-audit\foliage_audit.py /Game/MyTrees"' -nullrhi -unattended -NoLiveCoding » — [GitHub](https://github.com/JaiX-byte/foliage-audit)

## Limites connues de Roblox

- « | Material | Wind (World Position Offset) has no maximum displacement | INFO | » — [GitHub](https://github.com/JaiX-byte/foliage-audit)

## Extraits justificatifs

> « import sys; sys.path.append(r"C:\path\to\foliage-audit"); import foliage_audit; foliage_audit.run("/Game/MyTrees") »
> — [GitHub](https://github.com/JaiX-byte/foliage-audit), consulté le 2026-12-29

> « & "C:\path\to\UE_5.8\Engine\Binaries\Win64\UnrealEditor-Cmd.exe" "C:\path\to\MyGame.uproject" -run=pythonscript '-script="C:\path\to\foliage-audit\foliage_audit.py /Game/MyTrees"' -nullrhi -unattended -NoLiveCoding »
> — [GitHub](https://github.com/JaiX-byte/foliage-audit), consulté le 2026-12-29

> « | Material | Wind (World Position Offset) has no maximum displacement | INFO | »
> — [GitHub](https://github.com/JaiX-byte/foliage-audit), consulté le 2026-12-29

> « - Materials that use Material Attributes are not traced for wind or opacity. »
> — [GitHub](https://github.com/JaiX-byte/foliage-audit), consulté le 2026-12-29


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

- Pertinence sujet : 0.568 · Contenu technique : 0.76 · Lien Roblox : oui
- Termes techniques repérés : roughness, lighting, foliage, material, texture, textures, import
