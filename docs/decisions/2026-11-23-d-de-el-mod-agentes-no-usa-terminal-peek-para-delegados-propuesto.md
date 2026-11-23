---
id: "2026-11-23-d-de-el-mod-agentes-no-usa-terminal-peek-para-delegados-propuesto"
title: "D-DE: el mod Agentes no usa terminal.peek para delegados (propuesto)"
status: "proposed"
date: "2026-11-23"
decided_by: "agent:pi"
accepted_by: ""
accepted_via: ""
supersedes: ""
superseded_by: ""
links:
  - "plan: docs/plans/2026-11-23-bond-app-agentes-modos-view.md#p1"
  - "branch: main"
  - "head: e42dfa5"
---


## Context

Los peek abiertos por Sincronizar Terminal no se pueden cerrar desde el mod y sobrevivían a los cambios de modo tapando el tablero.

## Decision

«Sincronizar Terminal» sustituye terminal.peek por keep+pane.focus en modo PESTAÑAS y pane.focus del bloque en modo PANELES; el peek queda fuera del flujo de delegados por ser la fuente de overlays huérfanos.
