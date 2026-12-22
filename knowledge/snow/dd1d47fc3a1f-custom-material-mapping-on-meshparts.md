---
id: "vdn-dd1d47fc3a1f"
title: "Custom material mapping on MeshParts"
domain: "snow"
subdomain: "snow"
status: "documente"
tested_in_studio: "non"
confidence: "faible"
confidence_reason: "2 passages techniques dont 2 avec action et objet identifiables, source de niveau 2 ; indice technique seulement, procédure complète non garantie ; aucun test dans Roblox Studio."
engine_version: "inconnue"
source_tier: 2
provider: "devforum"
official: false
sources:
  - "https://devforum.roblox.com/t/29650"
accessed: "2026-12-22"
queries:
  - "MeshPart Material"
created: "2026-12-22"
updated: "2026-12-22"
tags:
  - "vdn"
  - "snow"
  - "snow"
  - "documente"
staff_posts: 0
accepted_answer: false
last_posted: "2016-10-07"
---

# Custom material mapping on MeshParts

> **Documenté** · source [Roblox DevForum](https://devforum.roblox.com/t/custom-material-mapping-on-meshparts/29650) · consultée le 2026-12-22 · **non testée dans Roblox Studio**

## Objectif

Répondre à : *MeshPart Material* (sujet : Neige, givre et traces).

## Description technique

À rédiger à partir des extraits ci-dessous (analyse humaine ou Ollama). Rien n'est affirmé ici sans source.

## Étapes reproductibles

Instructions extraites automatiquement : procedure partielle, ordre et fonctionnement non verifies.

1. Even if I make sure that all faces have the same UV layout, so when applying an actual texture the texture would rotate as intended, materials do not seem to care about the UV map, maybe because they use some scary object space mapping (?), but some way to control the way materials are painted on meshes would be awesome. -- [Roblox DevForum](https://devforum.roblox.com/t/custom-material-mapping-on-meshparts/29650)
2. It’d also have the additional benefit that, if we can simply use a custom UV map, we could scale the material to whatever resolution we desire. -- [Roblox DevForum](https://devforum.roblox.com/t/custom-material-mapping-on-meshparts/29650)

## Paramètres (sourcés)

Aucun paramètre chiffré trouvé dans les extraits.

## Limites connues de Roblox

Aucune limite explicite trouvée dans les extraits.

## Extraits justificatifs

> « Even if I make sure that all faces have the same UV layout, so when applying an actual texture the texture would rotate as intended, materials do not seem to care about the UV map, maybe because they use some scary object space mapping (?), but some way to control the way materials are painted on meshes would be awesome. »
> — [Roblox DevForum](https://devforum.roblox.com/t/custom-material-mapping-on-meshparts/29650), consulté le 2026-12-22

> « It’d also have the additional benefit that, if we can simply use a custom UV map, we could scale the material to whatever resolution we desire. »
> — [Roblox DevForum](https://devforum.roblox.com/t/custom-material-mapping-on-meshparts/29650), consulté le 2026-12-22


## Problèmes connus

À compléter.

## Alternatives

À compléter.

## Tests dans Roblox Studio

- Testé : **non**
- Conditions : —
- Résultat : —

## Questions ouvertes

- Quels réglages exacts (valeurs, propriétés) pour « MeshPart Material » ?
- Quelles limites Roblox (performances, rendu à distance, appareils) pour « MeshPart Material » ?
- Le résultat tient-il de nuit, à la lampe torche, sur mobile ?

## Scores (diagnostic, pas une preuve)

- Pertinence sujet : 0.667 · Contenu technique : 0.4 · Lien Roblox : oui
- Termes techniques repérés : uv, material, texture, resolution
