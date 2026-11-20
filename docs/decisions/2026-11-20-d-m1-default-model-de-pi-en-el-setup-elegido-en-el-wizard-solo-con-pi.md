---
id: "2026-11-20-d-m1-default-model-de-pi-en-el-setup-elegido-en-el-wizard-solo-con-pi"
title: "D-M1: default_model de pi en el setup, elegido en el wizard solo con pi"
status: "accepted"
date: "2026-11-20"
decided_by: "agent:pi"
accepted_by: "«venga y pon a agy a currar en ese plan» (aprobación del plan que contiene D-M1 y D-M2)"
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "plan: docs/plans/2026-11-20-bond-app-modelo-defecto-y-borrado.md#p1"
  - "branch: main"
  - "head: adfb717"
---


## Context

Los tickets sin modelo explícito caían al primer modelo horneado del provider (qwen3.5-2b, sin tools) y los runs fallaban por timeout; sugerencias ya tenía su propio modelo pero no había forma de fijar el de trabajo.

## Decision

La selección del setup gana un campo default_model (editable en el wizard —solo cuando pi está entre los agentes elegidos— y en Ajustes); el lanzador lo inyecta como --model cuando el ticket no especifica modelo; sugerencias (suggestions_model) queda independiente.
