---
id: "vdn-05e58d7435f5"
title: "How to slowly change lighting brightness depending on clocktime?"
domain: "lighting"
subdomain: "lighting"
status: "candidat"
tested_in_studio: "non"
confidence: "faible"
confidence_reason: "7 passage(s) technique(s), 0 instruction(s) explicite(s) repérée(s), source de niveau 2 ; procédure à approfondir et à tester."
engine_version: "inconnue"
source_tier: 2
provider: "devforum"
official: false
sources:
  - "https://devforum.roblox.com/t/3163039"
accessed: "2027-01-02"
queries:
  - "Lighting ClockTime"
created: "2027-01-02"
updated: "2027-01-02"
tags:
  - "vdn"
  - "lighting"
  - "lighting"
  - "candidat"
staff_posts: 0
accepted_answer: false
last_posted: "2024-09-23"
duplicate_excerpts: 1
---

# How to slowly change lighting brightness depending on clocktime?

> **Candidat** · source [Roblox DevForum](https://devforum.roblox.com/t/how-to-slowly-change-lighting-brightness-depending-on-clocktime/3163039) · consultée le 2027-01-02 · **non testée dans Roblox Studio**

## Objectif

Répondre à : *Lighting ClockTime* (sujet : Éclairage de nuit et lampe torche).

## Description technique

À rédiger à partir des extraits ci-dessous (analyse humaine ou Ollama). Rien n'est affirmé ici sans source.

## Étapes reproductibles

Instructions extraites automatiquement : procedure partielle, ordre et fonctionnement non verifies.

Aucune instruction complete identifiee. Ne pas présenter cette fiche comme un tutoriel. Consulter la source.

## Paramètres (sourcés)

- « this script im trying to do to change the brightness slowly depending on the times, no errors but does not work » — [Roblox DevForum](https://devforum.roblox.com/t/how-to-slowly-change-lighting-brightness-depending-on-clocktime/3163039)
- « if l.ClockTime >= 17.5 and l.ClockTime <= 6 and l.Brightness <= 5 then » — [Roblox DevForum](https://devforum.roblox.com/t/how-to-slowly-change-lighting-brightness-depending-on-clocktime/3163039)
- « if l.ClockTime <= 17.9 and l.ClockTime >= 6 and l.Brightness >= 1.36 then » — [Roblox DevForum](https://devforum.roblox.com/t/how-to-slowly-change-lighting-brightness-depending-on-clocktime/3163039)
- « game.Lighting.Ambient = Color3.new(1, 0, 0.0156863) » — [Roblox DevForum](https://devforum.roblox.com/t/how-to-slowly-change-lighting-brightness-depending-on-clocktime/3163039)
- « if lighting.ClockTime > 17.5 and lighting.ClockTime < 6 and lighting.Brightness <= 5 then » — [Roblox DevForum](https://devforum.roblox.com/t/how-to-slowly-change-lighting-brightness-depending-on-clocktime/3163039)
- « if lighting.ClockTime < 17.9 and lighting.ClockTime > 6 and lighting.Brightness >= 1.36 then » — [Roblox DevForum](https://devforum.roblox.com/t/how-to-slowly-change-lighting-brightness-depending-on-clocktime/3163039)
- « Instead of trying to manually calculate the brightness using math, create a number/color curve and set the values of the curve to what you want them as when it hits a certain clock time. » — [Roblox DevForum](https://devforum.roblox.com/t/how-to-slowly-change-lighting-brightness-depending-on-clocktime/3163039)

## Limites connues de Roblox

- « this script im trying to do to change the brightness slowly depending on the times, no errors but does not work » — [Roblox DevForum](https://devforum.roblox.com/t/how-to-slowly-change-lighting-brightness-depending-on-clocktime/3163039)

## Extraits justificatifs

> « this script im trying to do to change the brightness slowly depending on the times, no errors but does not work »
> — [Roblox DevForum](https://devforum.roblox.com/t/how-to-slowly-change-lighting-brightness-depending-on-clocktime/3163039), consulté le 2027-01-02

> « if l.ClockTime >= 17.5 and l.ClockTime <= 6 and l.Brightness <= 5 then »
> — [Roblox DevForum](https://devforum.roblox.com/t/how-to-slowly-change-lighting-brightness-depending-on-clocktime/3163039), consulté le 2027-01-02

> « if l.ClockTime <= 17.9 and l.ClockTime >= 6 and l.Brightness >= 1.36 then »
> — [Roblox DevForum](https://devforum.roblox.com/t/how-to-slowly-change-lighting-brightness-depending-on-clocktime/3163039), consulté le 2027-01-02

> « game.Lighting.Ambient = Color3.new(1, 0, 0.0156863) »
> — [Roblox DevForum](https://devforum.roblox.com/t/how-to-slowly-change-lighting-brightness-depending-on-clocktime/3163039), consulté le 2027-01-02

> « if lighting.ClockTime > 17.5 and lighting.ClockTime < 6 and lighting.Brightness <= 5 then »
> — [Roblox DevForum](https://devforum.roblox.com/t/how-to-slowly-change-lighting-brightness-depending-on-clocktime/3163039), consulté le 2027-01-02

> « if lighting.ClockTime < 17.9 and lighting.ClockTime > 6 and lighting.Brightness >= 1.36 then »
> — [Roblox DevForum](https://devforum.roblox.com/t/how-to-slowly-change-lighting-brightness-depending-on-clocktime/3163039), consulté le 2027-01-02

> « Instead of trying to manually calculate the brightness using math, create a number/color curve and set the values of the curve to what you want them as when it hits a certain clock time. »
> — [Roblox DevForum](https://devforum.roblox.com/t/how-to-slowly-change-lighting-brightness-depending-on-clocktime/3163039), consulté le 2027-01-02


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

- Pertinence sujet : 0.667 · Contenu technique : 1.0 · Lien Roblox : oui
- Termes techniques repérés : lighting, brightness
