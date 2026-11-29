---
id: "vdn-e661209abb7c"
title: "Issue with FBX Animation Import"
domain: "animation"
subdomain: "blender_animation"
status: "documente"
tested_in_studio: "non"
confidence: "faible"
confidence_reason: "3 passages techniques dont 2 avec action et objet identifiables, source de niveau 2 ; indice technique seulement, procédure complète non garantie ; aucun test dans Roblox Studio."
engine_version: "inconnue"
source_tier: 2
provider: "devforum"
official: false
sources:
  - "https://devforum.roblox.com/t/1127320"
accessed: "2026-11-29"
queries:
  - "Animation Editor import fbx Roblox Studio implementation compatibility"
created: "2026-11-29"
updated: "2026-11-29"
tags:
  - "vdn"
  - "animation"
  - "blender_animation"
  - "documente"
staff_posts: 0
accepted_answer: true
last_posted: "2021-03-24"
---

# Issue with FBX Animation Import

> **Documenté** · source [Roblox DevForum](https://devforum.roblox.com/t/issue-with-fbx-animation-import/1127320) · consultée le 2026-11-29 · **non testée dans Roblox Studio**

## Objectif

Répondre à : *Animation Editor import fbx Roblox Studio implementation compatibility* (sujet : Animations Blender vers Roblox).

## Description technique

À rédiger à partir des extraits ci-dessous (analyse humaine ou Ollama). Rien n'est affirmé ici sans source.

## Étapes reproductibles

Instructions extraites automatiquement : procedure partielle, ordre et fonctionnement non verifies.

1. I’m trying to import the following FBX animation into Roblox Studio using the animation editor’s “Import from FBX” feature. -- [Roblox DevForum](https://devforum.roblox.com/t/issue-with-fbx-animation-import/1127320)
2. After importing the rig+animation successfully, the goal is to remove the bowstring mesh and use the “StringTop” and “StringBottom” meshes/joints as attachment points for a Beam so that the bowstring can be posed however we want independent of the animation. -- [Roblox DevForum](https://devforum.roblox.com/t/issue-with-fbx-animation-import/1127320)

## Paramètres (sourcés)

Aucun paramètre chiffré trouvé dans les extraits.

## Limites connues de Roblox

Aucune limite explicite trouvée dans les extraits.

## Extraits justificatifs

> « I’m trying to import the following FBX animation into Roblox Studio using the animation editor’s “Import from FBX” feature. »
> — [Roblox DevForum](https://devforum.roblox.com/t/issue-with-fbx-animation-import/1127320), consulté le 2026-11-29

> « After importing, the animation keyframe rotations for any joints not directly parented under the “Main” joint after import (“String”, “StringTop”, and “StringBottom” joints. »
> — [Roblox DevForum](https://devforum.roblox.com/t/issue-with-fbx-animation-import/1127320), consulté le 2026-11-29

> « After importing the rig+animation successfully, the goal is to remove the bowstring mesh and use the “StringTop” and “StringBottom” meshes/joints as attachment points for a Beam so that the bowstring can be posed however we want independent of the animation. »
> — [Roblox DevForum](https://devforum.roblox.com/t/issue-with-fbx-animation-import/1127320), consulté le 2026-11-29


## Problèmes connus

À compléter.

## Alternatives

À compléter.

## Tests dans Roblox Studio

- Testé : **non**
- Conditions : —
- Résultat : —

## Questions ouvertes

- Quels réglages exacts (valeurs, propriétés) pour « Animation Editor import fbx Roblox Studio implementation compatibility » ?
- Quelles limites Roblox (performances, rendu à distance, appareils) pour « Animation Editor import fbx Roblox Studio implementation compatibility » ?
- Le résultat tient-il de nuit, à la lampe torche, sur mobile ?

## Scores (diagnostic, pas une preuve)

- Pertinence sujet : 0.917 · Contenu technique : 0.56 · Lien Roblox : oui
- Termes techniques repérés : bones, rig, fbx, import, animation
