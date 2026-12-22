---
id: "vdn-0df3dbb111ca"
title: "Binok123456hi/antilag — for _,v in pairs(workspace:GetDescendants()) do if v.ClassName == \"Part\" or v.ClassName == \"SpawnLocation\" or v.ClassName == \"WedgePart\""
domain: "snow"
subdomain: "snow"
status: "candidat"
tested_in_studio: "non"
confidence: "faible"
confidence_reason: "1 passage(s) technique(s), 0 instruction(s) explicite(s) repérée(s), source de niveau 3 ; procédure à approfondir et à tester."
engine_version: "inconnue"
source_tier: 3
provider: "github"
official: false
sources:
  - "https://github.com/binok123456hi/antilag"
accessed: "2026-12-22"
queries:
  - "MeshPart Material"
created: "2026-12-22"
updated: "2026-12-22"
tags:
  - "vdn"
  - "snow"
  - "snow"
  - "candidat"
stars: 0
pushed: "2023-08-27"
---

# Binok123456hi/antilag — for _,v in pairs(workspace:GetDescendants()) do if v.ClassName == "Part" or v.ClassName == "SpawnLocation" or v.ClassName == "WedgePart"

> **Candidat** · source [GitHub](https://github.com/Binok123456hi/antilag) · consultée le 2026-12-22 · **non testée dans Roblox Studio**

## Objectif

Répondre à : *MeshPart Material* (sujet : Neige, givre et traces).

## Description technique

À rédiger à partir des extraits ci-dessous (analyse humaine ou Ollama). Rien n'est affirmé ici sans source.

## Étapes reproductibles

Instructions extraites automatiquement : procedure partielle, ordre et fonctionnement non verifies.

Aucune instruction complete identifiee. Ne pas présenter cette fiche comme un tutoriel. Consulter la source.

## Paramètres (sourcés)

- « for _,v in pairs(workspace:GetDescendants()) do if v.ClassName == "Part" or v.ClassName == "SpawnLocation" or v.ClassName == "WedgePart" or v.ClassName == "Terrain" or v.ClassName == "MeshPart" then v.Material = "Plastic" end end » — [GitHub](https://github.com/Binok123456hi/antilag)

## Limites connues de Roblox

Aucune limite explicite trouvée dans les extraits.

## Extraits justificatifs

> « for _,v in pairs(workspace:GetDescendants()) do if v.ClassName == "Part" or v.ClassName == "SpawnLocation" or v.ClassName == "WedgePart" or v.ClassName == "Terrain" or v.ClassName == "MeshPart" then v.Material = "Plastic" end end »
> — [GitHub](https://github.com/Binok123456hi/antilag), consulté le 2026-12-22


## Problèmes connus

À compléter.

## Alternatives

À compléter.

## Tests dans Roblox Studio

- Testé : **non**
- Conditions : —
- Résultat : —

## Questions ouvertes

- Quelles limites Roblox (performances, rendu à distance, appareils) pour « MeshPart Material » ?
- Le résultat tient-il de nuit, à la lampe torche, sur mobile ?

## Scores (diagnostic, pas une preuve)

- Pertinence sujet : 0.833 · Contenu technique : 0.24 · Lien Roblox : oui
- Termes techniques repérés : meshpart, material, terrain
