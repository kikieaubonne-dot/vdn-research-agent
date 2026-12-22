---
id: "vdn-d02775056743"
title: "Cant make characters pelvis move up and down on ik foot placement"
domain: "animation"
subdomain: "traversal"
status: "candidat"
tested_in_studio: "non"
confidence: "faible"
confidence_reason: "8 passage(s) technique(s), 0 instruction(s) explicite(s) repérée(s), source de niveau 1 ; procédure à approfondir et à tester."
engine_version: "inconnue"
source_tier: 1
provider: "devforum"
official: true
sources:
  - "https://devforum.roblox.com/t/3419249"
accessed: "2026-12-22"
queries:
  - "IK foot placement"
created: "2026-12-22"
updated: "2026-12-22"
tags:
  - "vdn"
  - "animation"
  - "traversal"
  - "candidat"
staff_posts: 1
accepted_answer: true
last_posted: "2025-01-27"
---

# Cant make characters pelvis move up and down on ik foot placement

> **Candidat** · source [Roblox DevForum](https://devforum.roblox.com/t/cant-make-characters-pelvis-move-up-and-down-on-ik-foot-placement/3419249) · consultée le 2026-12-22 · **non testée dans Roblox Studio**

## Objectif

Répondre à : *IK foot placement* (sujet : Parkour et obstacles forestiers).

## Description technique

À rédiger à partir des extraits ci-dessous (analyse humaine ou Ollama). Rien n'est affirmé ici sans source.

## Étapes reproductibles

Instructions extraites automatiquement : procedure partielle, ordre et fonctionnement non verifies.

Aucune instruction complete identifiee. Ne pas présenter cette fiche comme un tutoriel. Consulter la source.

## Paramètres (sourcés)

- « IKs.IK_LEFT_FOOTSTEP.Enabled = Footstep_left_ik_raycast ~= nil and Footstep_left_ik_raycast.Distance <= 2 » — [Roblox DevForum](https://devforum.roblox.com/t/cant-make-characters-pelvis-move-up-and-down-on-ik-foot-placement/3419249)
- « LEFT_FOOTSTEP_TARGET.WorldPosition = Footstep_left_ik_raycast.Position + Vector3.new(0,0.2,0) » — [Roblox DevForum](https://devforum.roblox.com/t/cant-make-characters-pelvis-move-up-and-down-on-ik-foot-placement/3419249)
- « IKs.IK_RIGHT_FOOTSTEP.Enabled = Footstep_right_ik_raycast ~= nil and Footstep_right_ik_raycast.Distance <= 2 » — [Roblox DevForum](https://devforum.roblox.com/t/cant-make-characters-pelvis-move-up-and-down-on-ik-foot-placement/3419249)
- « RIGHT_FOOTSTEP_TARGET.WorldPosition = Footstep_right_ik_raycast.Position + Vector3.new(0,0.2,0) » — [Roblox DevForum](https://devforum.roblox.com/t/cant-make-characters-pelvis-move-up-and-down-on-ik-foot-placement/3419249)

## Limites connues de Roblox

Aucune limite explicite trouvée dans les extraits.

## Extraits justificatifs

> « local Footstep_left_ik_raycast = workspace:Raycast(script.Parent.Ragdoll.Activator.LeftFoot.Position + Vector3.new(0,2,0),Vector3.new(0,-2.3,0),rayparams) »
> — [Roblox DevForum](https://devforum.roblox.com/t/cant-make-characters-pelvis-move-up-and-down-on-ik-foot-placement/3419249), consulté le 2026-12-22

> « IKs.IK_LEFT_FOOTSTEP.Enabled = Footstep_left_ik_raycast ~= nil and Footstep_left_ik_raycast.Distance <= 2 »
> — [Roblox DevForum](https://devforum.roblox.com/t/cant-make-characters-pelvis-move-up-and-down-on-ik-foot-placement/3419249), consulté le 2026-12-22

> « if Footstep_left_ik_raycast and Footstep_left_ik_raycast.Distance <= 2.2 then »
> — [Roblox DevForum](https://devforum.roblox.com/t/cant-make-characters-pelvis-move-up-and-down-on-ik-foot-placement/3419249), consulté le 2026-12-22

> « LEFT_FOOTSTEP_TARGET.WorldPosition = Footstep_left_ik_raycast.Position + Vector3.new(0,0.2,0) »
> — [Roblox DevForum](https://devforum.roblox.com/t/cant-make-characters-pelvis-move-up-and-down-on-ik-foot-placement/3419249), consulté le 2026-12-22

> « local Footstep_right_ik_raycast = workspace:Raycast(script.Parent.Ragdoll.Activator.RightFoot.Position + Vector3.new(0,2,0),Vector3.new(0,-2.3,0),rayparams) »
> — [Roblox DevForum](https://devforum.roblox.com/t/cant-make-characters-pelvis-move-up-and-down-on-ik-foot-placement/3419249), consulté le 2026-12-22

> « IKs.IK_RIGHT_FOOTSTEP.Enabled = Footstep_right_ik_raycast ~= nil and Footstep_right_ik_raycast.Distance <= 2 »
> — [Roblox DevForum](https://devforum.roblox.com/t/cant-make-characters-pelvis-move-up-and-down-on-ik-foot-placement/3419249), consulté le 2026-12-22

> « if Footstep_right_ik_raycast and Footstep_right_ik_raycast.Distance <= 2.2 then »
> — [Roblox DevForum](https://devforum.roblox.com/t/cant-make-characters-pelvis-move-up-and-down-on-ik-foot-placement/3419249), consulté le 2026-12-22

> « RIGHT_FOOTSTEP_TARGET.WorldPosition = Footstep_right_ik_raycast.Position + Vector3.new(0,0.2,0) »
> — [Roblox DevForum](https://devforum.roblox.com/t/cant-make-characters-pelvis-move-up-and-down-on-ik-foot-placement/3419249), consulté le 2026-12-22


## Problèmes connus

À compléter.

## Alternatives

À compléter.

## Tests dans Roblox Studio

- Testé : **non**
- Conditions : —
- Résultat : —

## Questions ouvertes

- Quelles limites Roblox (performances, rendu à distance, appareils) pour « IK foot placement » ?
- Le résultat tient-il de nuit, à la lampe torche, sur mobile ?

## Scores (diagnostic, pas une preuve)

- Pertinence sujet : 0.75 · Contenu technique : 1.0 · Lien Roblox : oui
- Termes techniques repérés : raycast
