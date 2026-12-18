---
id: "vdn-b00708d1fca2"
title: "Setting animation weight to 0 permenantly freezes it"
domain: "animation"
subdomain: "rigging"
status: "candidat"
tested_in_studio: "non"
confidence: "faible"
confidence_reason: "4 passage(s) technique(s), 0 instruction(s) explicite(s) repérée(s), source de niveau 2 ; procédure à approfondir et à tester."
engine_version: "inconnue"
source_tier: 2
provider: "devforum"
official: false
sources:
  - "https://devforum.roblox.com/t/140723"
accessed: "2026-12-18"
queries:
  - "bones weight painting settings"
created: "2026-12-18"
updated: "2026-12-18"
tags:
  - "vdn"
  - "animation"
  - "rigging"
  - "candidat"
staff_posts: 0
accepted_answer: false
last_posted: "2026-08-10"
---

# Setting animation weight to 0 permenantly freezes it

> **Candidat** · source [Roblox DevForum](https://devforum.roblox.com/t/setting-animation-weight-to-0-permenantly-freezes-it/140723) · consultée le 2026-12-18 · **non testée dans Roblox Studio**

## Objectif

Répondre à : *bones weight painting settings* (sujet : Rigging et skinning).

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

> « Setting the weight to 0 puts the animation in limbo: It can’t be resumed without playing the animation again, but Stopped doesn’t fire and IsPlaying is true. »
> — [Roblox DevForum](https://devforum.roblox.com/t/setting-animation-weight-to-0-permenantly-freezes-it/140723), consulté le 2026-12-18

> « When you set the animationweight to 0 on the client, the server stops playing the animation. »
> — [Roblox DevForum](https://devforum.roblox.com/t/setting-animation-weight-to-0-permenantly-freezes-it/140723), consulté le 2026-12-18

> « This is unexpected behavior, and it means that you can never set weight to zero without stopping the animation. »
> — [Roblox DevForum](https://devforum.roblox.com/t/setting-animation-weight-to-0-permenantly-freezes-it/140723), consulté le 2026-12-18

> « Having to use a really small decimal number just to not have weights stop the animation at 0 is very annoying, can there please be a proper fix for this? »
> — [Roblox DevForum](https://devforum.roblox.com/t/setting-animation-weight-to-0-permenantly-freezes-it/140723), consulté le 2026-12-18


## Problèmes connus

À compléter.

## Alternatives

À compléter.

## Tests dans Roblox Studio

- Testé : **non**
- Conditions : —
- Résultat : —

## Questions ouvertes

- Quels réglages exacts (valeurs, propriétés) pour « bones weight painting settings » ?
- Quelles limites Roblox (performances, rendu à distance, appareils) pour « bones weight painting settings » ?
- Le résultat tient-il de nuit, à la lampe torche, sur mobile ?

## Scores (diagnostic, pas une preuve)

- Pertinence sujet : 0.5 · Contenu technique : 0.52 · Lien Roblox : oui
- Termes techniques repérés : animation
