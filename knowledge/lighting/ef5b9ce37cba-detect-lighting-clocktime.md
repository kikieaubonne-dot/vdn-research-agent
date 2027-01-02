---
id: "vdn-ef5b9ce37cba"
title: "Detect Lighting Clocktime"
domain: "lighting"
subdomain: "lighting"
status: "documente"
tested_in_studio: "non"
confidence: "faible"
confidence_reason: "4 passages techniques dont 1 avec action et objet identifiables, source de niveau 2 ; indice technique seulement, procédure complète non garantie ; aucun test dans Roblox Studio."
engine_version: "inconnue"
source_tier: 2
provider: "devforum"
official: false
sources:
  - "https://devforum.roblox.com/t/1662018"
accessed: "2027-01-02"
queries:
  - "Lighting ClockTime"
created: "2027-01-02"
updated: "2027-01-02"
tags:
  - "vdn"
  - "lighting"
  - "lighting"
  - "documente"
staff_posts: 0
accepted_answer: false
last_posted: "2022-02-09"
duplicate_excerpts: 1
---

# Detect Lighting Clocktime

> **Documenté** · source [Roblox DevForum](https://devforum.roblox.com/t/detect-lighting-clocktime/1662018) · consultée le 2027-01-02 · **non testée dans Roblox Studio**

## Objectif

Répondre à : *Lighting ClockTime* (sujet : Éclairage de nuit et lampe torche).

## Description technique

À rédiger à partir des extraits ci-dessous (analyse humaine ou Ollama). Rien n'est affirmé ici sans source.

## Étapes reproductibles

Instructions extraites automatiquement : procedure partielle, ordre et fonctionnement non verifies.

1. Connection = Lighting.LightingChanged:Connect(function(Sky) -- [Roblox DevForum](https://devforum.roblox.com/t/detect-lighting-clocktime/1662018)

## Paramètres (sourcés)

- « Connection = Lighting.LightingChanged:Connect(function(Sky) » — [Roblox DevForum](https://devforum.roblox.com/t/detect-lighting-clocktime/1662018)

## Limites connues de Roblox

Aucune limite explicite trouvée dans les extraits.

## Extraits justificatifs

> « if game:GetService("Lighting").ClockTime == 17.9 then »
> — [Roblox DevForum](https://devforum.roblox.com/t/detect-lighting-clocktime/1662018), consulté le 2027-01-02

> « if game.Lighting.TimeOfDay == "17:54:00" then »
> — [Roblox DevForum](https://devforum.roblox.com/t/detect-lighting-clocktime/1662018), consulté le 2027-01-02

> « Connection = Lighting.LightingChanged:Connect(function(Sky) »
> — [Roblox DevForum](https://devforum.roblox.com/t/detect-lighting-clocktime/1662018), consulté le 2027-01-02

> « if (math.round(Lighting.ClockTime * 10) / 10) == 18 then »
> — [Roblox DevForum](https://devforum.roblox.com/t/detect-lighting-clocktime/1662018), consulté le 2027-01-02


## Problèmes connus

À compléter.

## Alternatives

À compléter.

## Tests dans Roblox Studio

- Testé : **non**
- Conditions : —
- Résultat : —

## Questions ouvertes

- Quelles limites Roblox (performances, rendu à distance, appareils) pour « Lighting ClockTime » ?
- Le résultat tient-il de nuit, à la lampe torche, sur mobile ?

## Scores (diagnostic, pas une preuve)

- Pertinence sujet : 0.667 · Contenu technique : 0.64 · Lien Roblox : oui
- Termes techniques repérés : lighting
