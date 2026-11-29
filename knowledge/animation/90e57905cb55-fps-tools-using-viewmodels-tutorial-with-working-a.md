---
id: "vdn-90e57905cb55"
title: "FPS Tools Using ViewModels Tutorial (With Working ADS!)[R6/R15 Compatible]"
domain: "animation"
subdomain: "fp_hands"
status: "candidat"
tested_in_studio: "non"
confidence: "faible"
confidence_reason: "8 passage(s) technique(s), 0 instruction(s) explicite(s) repérée(s), source de niveau 2 ; procédure à approfondir et à tester."
engine_version: "inconnue"
source_tier: 2
provider: "devforum"
official: false
sources:
  - "https://devforum.roblox.com/t/1000436"
accessed: "2026-11-29"
queries:
  - "viewmodel animation tutorial"
created: "2026-11-29"
updated: "2026-11-29"
tags:
  - "vdn"
  - "animation"
  - "fp_hands"
  - "candidat"
staff_posts: 0
accepted_answer: false
last_posted: "2023-04-29"
---

# FPS Tools Using ViewModels Tutorial (With Working ADS!)[R6/R15 Compatible]

> **Candidat** · source [Roblox DevForum](https://devforum.roblox.com/t/fps-tools-using-viewmodels-tutorial-with-working-adsr6r15-compatible/1000436) · consultée le 2026-11-29 · **non testée dans Roblox Studio**

## Objectif

Répondre à : *viewmodel animation tutorial* (sujet : Mains et bras en vue FPS).

## Description technique

À rédiger à partir des extraits ci-dessous (analyse humaine ou Ollama). Rien n'est affirmé ici sans source.

## Étapes reproductibles

Instructions extraites automatiquement : procedure partielle, ordre et fonctionnement non verifies.

Aucune instruction complete identifiee. Ne pas présenter cette fiche comme un tutoriel. Consulter la source.

## Paramètres (sourcés)

- « animations.HoldAnimation = 6283727388 -- // REPLACE THIS WITH YOUR OWN ANIMATION ID!!! » — [Roblox DevForum](https://devforum.roblox.com/t/fps-tools-using-viewmodels-tutorial-with-working-adsr6r15-compatible/1000436)
- « local AnimationConfig = require(script.Parent:WaitForChild("LocalAnimations")) -- // Loading out animation config » — [Roblox DevForum](https://devforum.roblox.com/t/fps-tools-using-viewmodels-tutorial-with-working-adsr6r15-compatible/1000436)

## Limites connues de Roblox

- « Now after we welded all gun parts, we need to animate them, but because welds cannot be animated, we have to create a separate model for animation, since animations that will be displayed globally won’t have moving parts such as magazine, bolt, etc » — [Roblox DevForum](https://devforum.roblox.com/t/fps-tools-using-viewmodels-tutorial-with-working-adsr6r15-compatible/1000436)

## Extraits justificatifs

> « Step 2: Coding the ViewModel & Creating Basic Animation »
> — [Roblox DevForum](https://devforum.roblox.com/t/fps-tools-using-viewmodels-tutorial-with-working-adsr6r15-compatible/1000436), consulté le 2026-11-29

> « Now after we welded all gun parts, we need to animate them, but because welds cannot be animated, we have to create a separate model for animation, since animations that will be displayed globally won’t have moving parts such as magazine, bolt, etc »
> — [Roblox DevForum](https://devforum.roblox.com/t/fps-tools-using-viewmodels-tutorial-with-working-adsr6r15-compatible/1000436), consulté le 2026-11-29

> « Tip: You can set the framerate of the animation to 60 FPS by selecting it from the drop menu on the top right of the plugin’s window. »
> — [Roblox DevForum](https://devforum.roblox.com/t/fps-tools-using-viewmodels-tutorial-with-working-adsr6r15-compatible/1000436), consulté le 2026-11-29

> « Make sure animation priority is set to Action »
> — [Roblox DevForum](https://devforum.roblox.com/t/fps-tools-using-viewmodels-tutorial-with-working-adsr6r15-compatible/1000436), consulté le 2026-11-29

> « animations.HoldAnimation = 6283727388 -- // REPLACE THIS WITH YOUR OWN ANIMATION ID!!! »
> — [Roblox DevForum](https://devforum.roblox.com/t/fps-tools-using-viewmodels-tutorial-with-working-adsr6r15-compatible/1000436), consulté le 2026-11-29

> « EquipTime is the time taken to equip the tool, to make our Equip/Unequip animations we will be adjusting the speed of the animation, when the animation reachs the equip time it will have speed adjusted to 0, when we are unequipping it will adjust the speed to -1. »
> — [Roblox DevForum](https://devforum.roblox.com/t/fps-tools-using-viewmodels-tutorial-with-working-adsr6r15-compatible/1000436), consulté le 2026-11-29

> « local AnimationConfig = require(script.Parent:WaitForChild("LocalAnimations")) -- // Loading out animation config »
> — [Roblox DevForum](https://devforum.roblox.com/t/fps-tools-using-viewmodels-tutorial-with-working-adsr6r15-compatible/1000436), consulté le 2026-11-29

> « I’ve updated the post to fix some mistakes and the AimPart animation problem + added R15 result video, to use R15 all you need to do is change avatar type to R15 instead of R6 and make sure your animations are R15 animations »
> — [Roblox DevForum](https://devforum.roblox.com/t/fps-tools-using-viewmodels-tutorial-with-working-adsr6r15-compatible/1000436), consulté le 2026-11-29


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

- Pertinence sujet : 0.833 · Contenu technique : 1.0 · Lien Roblox : oui
- Termes techniques repérés : collision, animation
