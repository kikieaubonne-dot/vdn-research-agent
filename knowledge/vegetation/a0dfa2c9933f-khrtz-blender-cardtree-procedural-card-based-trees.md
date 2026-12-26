---
id: "vdn-a0dfa2c9933f"
title: "khrtz/blender-cardtree — Procedural card-based trees for games in Blender: crown lobes filled with leaf cards, blended volume/card normals, dark inner shell, wi"
domain: "vegetation"
subdomain: "spruce"
status: "candidat"
tested_in_studio: "non"
confidence: "faible"
confidence_reason: "8 passage(s) technique(s), 1 instruction(s) explicite(s) repérée(s), source de niveau 3 ; procédure à approfondir et à tester."
engine_version: "inconnue"
source_tier: 3
provider: "github"
official: false
sources:
  - "https://github.com/khrtz/blender-cardtree"
accessed: "2026-12-26"
queries:
  - "tree foliage cards"
created: "2026-12-26"
updated: "2026-12-26"
tags:
  - "vdn"
  - "vegetation"
  - "spruce"
  - "candidat"
stars: 0
pushed: "2026-12-14"
license: "MIT"
---

# khrtz/blender-cardtree — Procedural card-based trees for games in Blender: crown lobes filled with leaf cards, blended volume/card normals, dark inner shell, wi

> **Candidat** · source [GitHub](https://github.com/khrtz/blender-cardtree) · consultée le 2026-12-26 · **non testée dans Roblox Studio**

## Objectif

Répondre à : *tree foliage cards* (sujet : Épicéa enneigé réaliste).

## Description technique

À rédiger à partir des extraits ci-dessous (analyse humaine ou Ollama). Rien n'est affirmé ici sans source.

## Étapes reproductibles

Instructions extraites automatiquement : procedure partielle, ordre et fonctionnement non verifies.

1. Procedural card-based trees for games in Blender: crown lobes filled with leaf cards, blended volume/card normals, dark inner shell, wind weights in COLOR_0, leaf atlas baking, LODs, glTF export. -- [GitHub](https://github.com/khrtz/blender-cardtree)

## Paramètres (sourcés)

- « 樹皮のテクスチャ（Poly Haven の CC0、1k）は `cardtree/textures/` に同梱しています。スキャンの葉・README の絵の空と地面は、使うときだけ取得します。 » — [GitHub](https://github.com/khrtz/blender-cardtree)
- « objs, report = blender_io.build_objects(p) # LOD ごとに 1 オブジェクト » — [GitHub](https://github.com/khrtz/blender-cardtree)
- « | `LodSpec(tri_budget, cards=None, card_scale, fold, shell_scale)` | LOD ごとの三角形の予算。`cards` を指定するとカード数を固定 | » — [GitHub](https://github.com/khrtz/blender-cardtree)

## Limites connues de Roblox

Aucune limite explicite trouvée dans les extraits.

## Extraits justificatifs

> « Procedural card-based trees for games in Blender: crown lobes filled with leaf cards, blended volume/card normals, dark inner shell, wind weights in COLOR_0, leaf atlas baking, LODs, glTF export. »
> — [GitHub](https://github.com/khrtz/blender-cardtree), consulté le 2026-12-26

> « | 風の揺れの重みを手で塗る | 手間、LOD ごとにずれる | `COLOR_0` に R = 高さ、G = 葉の揺れ、B = カードごとの位相を入れる。全 LOD で LOD0 の高さを基準にする | »
> — [GitHub](https://github.com/khrtz/blender-cardtree), consulté le 2026-12-26

> « python -c "import shutil; shutil.make_archive('cardtree', 'zip', '.', 'cardtree')" »
> — [GitHub](https://github.com/khrtz/blender-cardtree), consulté le 2026-12-26

> « 樹皮のテクスチャ（Poly Haven の CC0、1k）は `cardtree/textures/` に同梱しています。スキャンの葉・README の絵の空と地面は、使うときだけ取得します。 »
> — [GitHub](https://github.com/khrtz/blender-cardtree), consulté le 2026-12-26

> « objs, report = blender_io.build_objects(p) # LOD ごとに 1 オブジェクト »
> — [GitHub](https://github.com/khrtz/blender-cardtree), consulté le 2026-12-26

> « from cardtree.geometry import build_tree »
> — [GitHub](https://github.com/khrtz/blender-cardtree), consulté le 2026-12-26

> « **N パネル**: プリセットを選ぶと値が入ります。シード、法線の混ぜ比、樹冠の塊の数と大きさ、樹冠の中心と半径、幹の先の位置と太さ（樅は高さと裾の半径）、LOD ごとの三角形の予算、LOD0 のカード数を変えて「Generate tree」。3D カーソルの位置に、LOD ごとのオブジェクトを持つコレクションができます。「Export .glb」でそのコレクションを書き出します。 »
> — [GitHub](https://github.com/khrtz/blender-cardtree), consulté le 2026-12-26

> « | `LodSpec(tri_budget, cards=None, card_scale, fold, shell_scale)` | LOD ごとの三角形の予算。`cards` を指定するとカード数を固定 | »
> — [GitHub](https://github.com/khrtz/blender-cardtree), consulté le 2026-12-26


## Problèmes connus

À compléter.

## Alternatives

À compléter.

## Tests dans Roblox Studio

- Testé : **non**
- Conditions : —
- Résultat : —

## Questions ouvertes

- Quelles limites Roblox (performances, rendu à distance, appareils) pour « tree foliage cards » ?
- Le résultat tient-il de nuit, à la lampe torche, sur mobile ?

## Scores (diagnostic, pas une preuve)

- Pertinence sujet : 0.889 · Contenu technique : 1.0 · Lien Roblox : oui
- Termes techniques repérés : alphamode, uv, atlas, lod, bake, baking, triangles, vertex, vertices, foliage, material, textures, export, import, 1024
