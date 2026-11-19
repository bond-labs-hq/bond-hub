---
id: "2026-11-19-bond-board-stats-solo-con-carga-exitosa-barra-de-titulo-con"
title: "bond.board_stats solo con carga exitosa; barra de título con «—»"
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

renderBoard publicaba estadísticas con ceros aunque el refresco fallara, y la barra de título defaulteaba a 0, dando a entender un tablero vacío real cuando la API estaba caída.

## Decision

El tablero solo publica la clave compartida bond.board_stats tras un refresco exitoso; sin estadísticas publicadas la barra de título muestra «Tablero: —» y «Gasto: —» en lugar de ceros.
