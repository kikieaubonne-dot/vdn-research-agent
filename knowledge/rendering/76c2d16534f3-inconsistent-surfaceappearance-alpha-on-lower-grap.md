---
id: "vdn-76c2d16534f3"
title: "Inconsistent SurfaceAppearance Alpha On Lower Graphics Settings"
domain: "rendering"
subdomain: "rendering"
status: "documente"
tested_in_studio: "non"
confidence: "faible"
confidence_reason: "6 passages techniques dont 3 avec action et objet identifiables, source de niveau 2 ; indice technique seulement, procédure complète non garantie ; aucun test dans Roblox Studio."
engine_version: "inconnue"
source_tier: 2
provider: "devforum"
official: false
sources:
  - "https://devforum.roblox.com/t/1326592"
accessed: "2026-12-09"
queries:
  - "SurfaceAppearance settings Roblox Studio implementation compatibility"
created: "2026-12-09"
updated: "2026-12-09"
tags:
  - "vdn"
  - "rendering"
  - "rendering"
  - "documente"
staff_posts: 0
accepted_answer: false
last_posted: "2021-07-27"
---

# Inconsistent SurfaceAppearance Alpha On Lower Graphics Settings

> **Documenté** · source [Roblox DevForum](https://devforum.roblox.com/t/inconsistent-surfaceappearance-alpha-on-lower-graphics-settings/1326592) · consultée le 2026-12-09 · **non testée dans Roblox Studio**

## Objectif

Répondre à : *SurfaceAppearance settings Roblox Studio implementation compatibility* (sujet : Rendu PBR et maillages).

## Description technique

À rédiger à partir des extraits ci-dessous (analyse humaine ou Ollama). Rien n'est affirmé ici sans source.

## Étapes reproductibles

Instructions extraites automatiquement : procedure partielle, ordre et fonctionnement non verifies.

1. When using lower graphics settings (both in Studio and Run Time), SurfaceAppeance.AlphaMode set to Transparency makes any Alpha layer on the MeshPart’s texture into a Ben-Day dot pattern or show transparency values inconsistently, instead of accurately showing the texture’s transparency. -- [Roblox DevForum](https://devforum.roblox.com/t/inconsistent-surfaceappearance-alpha-on-lower-graphics-settings/1326592)
2. In order to have the see-through/alpha-blend behavior, you will need to set SurfaceAppearance.AlphaMode to Transparency and Part.Transparency > 0. -- [Roblox DevForum](https://devforum.roblox.com/t/inconsistent-surfaceappearance-alpha-on-lower-graphics-settings/1326592)
3. When SurfaceAppearance.AlphaMode set to Transparency and Part.Transparency = 0, currently we are using Ben-Day/screen-door as implementation detail. -- [Roblox DevForum](https://devforum.roblox.com/t/inconsistent-surfaceappearance-alpha-on-lower-graphics-settings/1326592)

## Paramètres (sourcés)

- « When using lower graphics settings (both in Studio and Run Time), SurfaceAppeance.AlphaMode set to Transparency makes any Alpha layer on the MeshPart’s texture into a Ben-Day dot pattern or show transparency values inconsistently, instead of accurately showing the texture’s transparency. » — [Roblox DevForum](https://devforum.roblox.com/t/inconsistent-surfaceappearance-alpha-on-lower-graphics-settings/1326592)
- « In order to have the see-through/alpha-blend behavior, you will need to set SurfaceAppearance.AlphaMode to Transparency and Part.Transparency > 0. » — [Roblox DevForum](https://devforum.roblox.com/t/inconsistent-surfaceappearance-alpha-on-lower-graphics-settings/1326592)
- « When SurfaceAppearance.AlphaMode set to Transparency and Part.Transparency = 0, currently we are using Ben-Day/screen-door as implementation detail. » — [Roblox DevForum](https://devforum.roblox.com/t/inconsistent-surfaceappearance-alpha-on-lower-graphics-settings/1326592)

## Limites connues de Roblox

- « Replicate the Ben-Day dot pattern bug by using the texture above on any UV unwrapped MeshPart, and setting your Studio or at Run Time graphics settings to 16 or lower (Studio), or 7 or lower (Run Time). » — [Roblox DevForum](https://devforum.roblox.com/t/inconsistent-surfaceappearance-alpha-on-lower-graphics-settings/1326592)
- « I can reasonably assume these were actually intended properties for the SurfaceAppearance feature (likely for performance reasons), but as a developer I cannot recommend using this feature because Ben-Day dot patterns are not a replacement for transparency - they make any asset just look out-of-place especially when the player camera is moving. » — [Roblox DevForum](https://devforum.roblox.com/t/inconsistent-surfaceappearance-alpha-on-lower-graphics-settings/1326592)

## Extraits justificatifs

> « When using lower graphics settings (both in Studio and Run Time), SurfaceAppeance.AlphaMode set to Transparency makes any Alpha layer on the MeshPart’s texture into a Ben-Day dot pattern or show transparency values inconsistently, instead of accurately showing the texture’s transparency. »
> — [Roblox DevForum](https://devforum.roblox.com/t/inconsistent-surfaceappearance-alpha-on-lower-graphics-settings/1326592), consulté le 2026-12-09

> « Replicate the Ben-Day dot pattern bug by using the texture above on any UV unwrapped MeshPart, and setting your Studio or at Run Time graphics settings to 16 or lower (Studio), or 7 or lower (Run Time). »
> — [Roblox DevForum](https://devforum.roblox.com/t/inconsistent-surfaceappearance-alpha-on-lower-graphics-settings/1326592), consulté le 2026-12-09

> « Replicate the transparency inconsistencies by using the texture above on any UV unwrapped MeshPart, and setting your Studio graphics settings to 17. »
> — [Roblox DevForum](https://devforum.roblox.com/t/inconsistent-surfaceappearance-alpha-on-lower-graphics-settings/1326592), consulté le 2026-12-09

> « I can reasonably assume these were actually intended properties for the SurfaceAppearance feature (likely for performance reasons), but as a developer I cannot recommend using this feature because Ben-Day dot patterns are not a replacement for transparency - they make any asset just look out-of-place especially when the player camera is moving. »
> — [Roblox DevForum](https://devforum.roblox.com/t/inconsistent-surfaceappearance-alpha-on-lower-graphics-settings/1326592), consulté le 2026-12-09

> « In order to have the see-through/alpha-blend behavior, you will need to set SurfaceAppearance.AlphaMode to Transparency and Part.Transparency > 0. »
> — [Roblox DevForum](https://devforum.roblox.com/t/inconsistent-surfaceappearance-alpha-on-lower-graphics-settings/1326592), consulté le 2026-12-09

> « When SurfaceAppearance.AlphaMode set to Transparency and Part.Transparency = 0, currently we are using Ben-Day/screen-door as implementation detail. »
> — [Roblox DevForum](https://devforum.roblox.com/t/inconsistent-surfaceappearance-alpha-on-lower-graphics-settings/1326592), consulté le 2026-12-09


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

- Pertinence sujet : 0.675 · Contenu technique : 1.0 · Lien Roblox : oui
- Termes techniques repérés : surfaceappearance, alphamode, meshpart, uv, transparency, texture, textures, performance
