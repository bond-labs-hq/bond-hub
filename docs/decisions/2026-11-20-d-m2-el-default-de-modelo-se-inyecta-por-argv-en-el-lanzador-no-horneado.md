---
id: "2026-11-20-d-m2-el-default-de-modelo-se-inyecta-por-argv-en-el-lanzador-no-horneado"
title: "D-M2: el default de modelo se inyecta por argv en el lanzador, no horneado"
status: "accepted"
date: "2026-11-20"
decided_by: "agent:pi"
accepted_by: "«venga y pon a agy a currar en ese plan» (aprobación del plan que contiene D-M1 y D-M2)"
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "plan: docs/plans/2026-11-20-bond-app-modelo-defecto-y-borrado.md#p2"
  - "branch: main"
  - "head: adfb717"
---


## Context

Había que decidir dónde aplicar el default_model: en la config horneada de la imagen o en el arranque del run.

## Decision

El default_model se aplica en el lanzador del orquestador (argv --model); cambiarlo no requiere reconstruir la imagen runner.
