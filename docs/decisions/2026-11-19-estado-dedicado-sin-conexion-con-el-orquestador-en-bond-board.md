---
id: "2026-11-19-estado-dedicado-sin-conexion-con-el-orquestador-en-bond-board"
title: "Estado dedicado «Sin conexión con el orquestador» en bond-board"
status: "accepted"
date: "2026-11-19"
decided_by: "agent:pi"
accepted_by: "vamos con la propuesta de trabajo"
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "plan: docs/plans/2026-11-19-bond-app-primer-arranque.md#p1"
  - "branch: main"
  - "head: 33831cc"
---


## Context

En la revisión manual de bond-app (captura 2026-11-19), el primer arranque sin el orquestador en marcha mostraba un banner rojo con el mensaje crudo de reqwest sobre un tablero negro, sin orientación alguna.

## Decision

Con la API sin responder desde el arranque, bond-board muestra una tarjeta centrada dedicada (título, cómo arrancar bond-app start, aviso de reintento cada 3 s, botón Reintentar y el error crudo en texto pequeño tenue) en lugar del banner rojo con el error crudo + kanban de ceros. Si la API cae tras una carga exitosa, se conserva el último kanban con un banner compacto sin el mensaje crudo.
