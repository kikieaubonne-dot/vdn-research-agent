---
id: "vdn-db9d054f0e97"
title: "molyswu/hand_detection — using Neural Networks (SSD) on Tensorflow. This repo documents steps and scripts used to train a hand detector using Tensorflow (Object"
domain: "animation"
subdomain: "traversal"
status: "candidat"
tested_in_studio: "non"
confidence: "faible"
confidence_reason: "7 passage(s) technique(s), 0 instruction(s) explicite(s) repérée(s), source de niveau 3 ; procédure à approfondir et à tester."
engine_version: "inconnue"
source_tier: 3
provider: "github"
official: false
sources:
  - "https://github.com/molyswu/hand_detection"
accessed: "2026-12-20"
queries:
  - "Model settings step by step implementation tutorial code"
created: "2026-12-20"
updated: "2026-12-20"
tags:
  - "vdn"
  - "animation"
  - "traversal"
  - "candidat"
stars: 291
pushed: "2022-01-11"
---

# molyswu/hand_detection — using Neural Networks (SSD) on Tensorflow. This repo documents steps and scripts used to train a hand detector using Tensorflow (Object

> **Candidat** · source [GitHub](https://github.com/molyswu/hand_detection) · consultée le 2026-12-20 · **non testée dans Roblox Studio**

## Objectif

Répondre à : *Model settings step by step implementation tutorial code* (sujet : Parkour et obstacles forestiers).

## Description technique

À rédiger à partir des extraits ci-dessous (analyse humaine ou Ollama). Rien n'est affirmé ici sans source.

## Étapes reproductibles

Instructions extraites automatiquement : procedure partielle, ordre et fonctionnement non verifies.

Aucune instruction complete identifiee. Ne pas présenter cette fiche comme un tutoriel. Consulter la source.

## Paramètres (sourcés)

- « ```python detection_graph = tf.Graph() with detection_graph.as_default(): od_graph_def = tf.GraphDef() with tf.gfile.GFile(PATH_TO_CKPT, 'rb') as fid: serialized_graph = fid.read() od_graph_def.ParseFromString(serialized_graph) tf.import_graph_def(od_graph_def, name='') sess = tf.Session(graph=detection_graph) print("> ====== Hand Inference graph loaded.") ``` - Detect hands. » — [GitHub](https://github.com/molyswu/hand_detection)

## Limites connues de Roblox

Aucune limite explicite trouvée dans les extraits.

## Extraits justificatifs

> « **Content of this document** - Motivation - Why Track/Detect hands with Neural Networks - Data preparation and network training in Tensorflow (Dataset, Import, Training) - Training the hand detection Model - Using the Detector to Detect/Track hands - Thoughts on Optimizations. »
> — [GitHub](https://github.com/molyswu/hand_detection), consulté le 2026-12-20

> « ## Data preparation and network training in Tensorflow (Dataset, Import, Training) **The Egohands Dataset** The hand detector model is built using data from the [Egohands Dataset](http://vision.soic.indiana.edu/projects/egohands/) dataset. »
> — [GitHub](https://github.com/molyswu/hand_detection), consulté le 2026-12-20

> « ```python detection_graph = tf.Graph() with detection_graph.as_default(): od_graph_def = tf.GraphDef() with tf.gfile.GFile(PATH_TO_CKPT, 'rb') as fid: serialized_graph = fid.read() od_graph_def.ParseFromString(serialized_graph) tf.import_graph_def(od_graph_def, name='') sess = tf.Session(graph=detection_graph) print("> ====== Hand Inference graph loaded.") ``` - Detect hands. »
> — [GitHub](https://github.com/molyswu/hand_detection), consulté le 2026-12-20

> « Use the [export_inference_graph.py](https://github.com/tensorflow/models/blob/master/research/object_detection/export_inference_graph.py) script provided in the tensorflow object detection api repo. »
> — [GitHub](https://github.com/molyswu/hand_detection), consulté le 2026-12-20

> « - Data preparation and network training in Tensorflow (Dataset, Import, Training) »
> — [GitHub](https://github.com/molyswu/hand_detection), consulté le 2026-12-20

> « ## Data preparation and network training in Tensorflow (Dataset, Import, Training) »
> — [GitHub](https://github.com/molyswu/hand_detection), consulté le 2026-12-20

> « tf.import_graph_def(od_graph_def, name='') »
> — [GitHub](https://github.com/molyswu/hand_detection), consulté le 2026-12-20


## Problèmes connus

À compléter.

## Alternatives

À compléter.

## Tests dans Roblox Studio

- Testé : **non**
- Conditions : —
- Résultat : —

## Questions ouvertes

- Quelles limites Roblox (performances, rendu à distance, appareils) pour « Model settings step by step implementation tutorial code » ?
- Le résultat tient-il de nuit, à la lampe torche, sur mobile ?

## Scores (diagnostic, pas une preuve)

- Pertinence sujet : 0.5 · Contenu technique : 1.0 · Lien Roblox : oui
- Termes techniques repérés : lighting, texture, performance, export, import
