---
id: "2026-11-19-kanban-a-todo-el-workspace-min-del-bloque-board-a-240-px"
title: "Kanban a todo el workspace: min del bloque board a 240 px"
status: "accepted"
date: "2026-11-19"
decided_by: "agent:pi"
accepted_by: "quiero que el panel de kanban este ocupando todo el workspace y no cortado como sale ahora (no tenemos terminales por defecto)"
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "plan: docs/plans/2026-11-19-bond-app-primer-arranque.md#p1"
  - "branch: main"
  - "head: 33831cc"
---


## Context

El estado de clicks del usuario tenía board fijado a px:38 (el min del layout), recortando el kanban a la altura del banner; era la causa del aspecto cortado de la captura.

## Decision

El kanban debe ocupar todo el alto del workspace por defecto (sin terminales). En app/layouts/bond.json se sube el min del bloque board de 38 a 240 px para que ningún click (que sobrevive a reinicios en layouts/.state/) pueda aplastarlo hasta dejar las columnas a alto 0; el weight ya le da el alto completo con la consola oculta.
