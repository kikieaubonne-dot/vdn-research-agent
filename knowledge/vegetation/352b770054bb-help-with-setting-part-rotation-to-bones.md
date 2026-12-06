---
id: "vdn-352b770054bb"
title: "Help with setting part rotation to bones!"
domain: "vegetation"
subdomain: "spruce"
status: "documente"
tested_in_studio: "non"
confidence: "faible"
confidence_reason: "5 passages techniques dont 2 avec action et objet identifiables, source de niveau 2 ; indice technique seulement, procédure complète non garantie ; aucun test dans Roblox Studio."
engine_version: "inconnue"
source_tier: 2
provider: "devforum"
official: false
sources:
  - "https://devforum.roblox.com/t/3195353"
accessed: "2026-12-06"
queries:
  - "Bone limitations"
created: "2026-12-06"
updated: "2026-12-06"
tags:
  - "vdn"
  - "vegetation"
  - "spruce"
  - "documente"
staff_posts: 0
accepted_answer: false
last_posted: "2024-10-14"
---

# Help with setting part rotation to bones!

> **Documenté** · source [Roblox DevForum](https://devforum.roblox.com/t/help-with-setting-part-rotation-to-bones/3195353) · consultée le 2026-12-06 · **non testée dans Roblox Studio**

## Objectif

Répondre à : *Bone limitations* (sujet : Épicéa enneigé réaliste).

## Description technique

À rédiger à partir des extraits ci-dessous (analyse humaine ou Ollama). Rien n'est affirmé ici sans source.

## Étapes reproductibles

Instructions extraites automatiquement : procedure partielle, ordre et fonctionnement non verifies.

1. local test = bone.Parent.WorldCFrame:Inverse() -- [Roblox DevForum](https://devforum.roblox.com/t/help-with-setting-part-rotation-to-bones/3195353)
2. local destCFrame = (test*newRotationWorldSpace).Rotation + bone.CFrame.Position -- [Roblox DevForum](https://devforum.roblox.com/t/help-with-setting-part-rotation-to-bones/3195353)

## Paramètres (sourcés)

- « local defaultCFrame = rootPart.CFrame:Inverse() * bone.WorldCFrame » — [Roblox DevForum](https://devforum.roblox.com/t/help-with-setting-part-rotation-to-bones/3195353)
- « local test = bone.Parent.WorldCFrame:Inverse() » — [Roblox DevForum](https://devforum.roblox.com/t/help-with-setting-part-rotation-to-bones/3195353)
- « bone.Orientation = getWorldOrientation(bone, offset) » — [Roblox DevForum](https://devforum.roblox.com/t/help-with-setting-part-rotation-to-bones/3195353)
- « bone.WorldPosition = basePart.CFrame.Position » — [Roblox DevForum](https://devforum.roblox.com/t/help-with-setting-part-rotation-to-bones/3195353)

## Limites connues de Roblox

Aucune limite explicite trouvée dans les extraits.

## Extraits justificatifs

> « local defaultCFrame = rootPart.CFrame:Inverse() * bone.WorldCFrame »
> — [Roblox DevForum](https://devforum.roblox.com/t/help-with-setting-part-rotation-to-bones/3195353), consulté le 2026-12-06

> « local test = bone.Parent.WorldCFrame:Inverse() »
> — [Roblox DevForum](https://devforum.roblox.com/t/help-with-setting-part-rotation-to-bones/3195353), consulté le 2026-12-06

> « local destCFrame = (test*newRotationWorldSpace).Rotation + bone.CFrame.Position »
> — [Roblox DevForum](https://devforum.roblox.com/t/help-with-setting-part-rotation-to-bones/3195353), consulté le 2026-12-06

> « bone.Orientation = getWorldOrientation(bone, offset) »
> — [Roblox DevForum](https://devforum.roblox.com/t/help-with-setting-part-rotation-to-bones/3195353), consulté le 2026-12-06

> « bone.WorldPosition = basePart.CFrame.Position »
> — [Roblox DevForum](https://devforum.roblox.com/t/help-with-setting-part-rotation-to-bones/3195353), consulté le 2026-12-06


## Problèmes connus

À compléter.

## Alternatives

À compléter.

## Tests dans Roblox Studio

- Testé : **non**
- Conditions : —
- Résultat : —

## Questions ouvertes

- Quelles limites Roblox (performances, rendu à distance, appareils) pour « Bone limitations » ?
- Le résultat tient-il de nuit, à la lampe torche, sur mobile ?

## Scores (diagnostic, pas une preuve)

- Pertinence sujet : 0.556 · Contenu technique : 0.68 · Lien Roblox : oui
- Termes techniques repérés : bone, bones
