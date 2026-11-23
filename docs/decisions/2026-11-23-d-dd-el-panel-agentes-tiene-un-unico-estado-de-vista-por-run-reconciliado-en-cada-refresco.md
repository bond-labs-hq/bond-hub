---
id: "2026-11-23-d-dd-el-panel-agentes-tiene-un-unico-estado-de-vista-por-run-reconciliado-en-cada-refresco"
title: "D-DD: el panel Agentes tiene un único estado de vista por run reconciliado en cada refresco"
status: "accepted"
date: "2026-11-23"
decided_by: "agent:pi"
accepted_by: "\"haz un plan para solucionarlo y pasale a agy el encargo\" (y tras presentar el plan: \"siempre delegamos en agy, cual es el problema?\")"
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "plan: docs/plans/2026-11-23-bond-app-agentes-modos-view.md"
  - "branch: main"
  - "head: e42dfa5"
---


## Context

El chip PESTAÑAS/PANELES limpiaba solo en la transición: quedaban pestañas kept, peek huérfano y bloques de layout a la vez, con terminales duplicados y el tablero tapado.

## Decision

Modos PESTAÑAS/PANELES por run con reconciliación idempotente en cada tick (contratos C1–C3, C5, C6 del plan bond-app-agentes-modos-view): PESTAÑAS = delegados solo como pestañas kept, sin bloque bond-runterm; PANELES = solo bloques de layout (≤4) con terminal.park de todos los panes kept del run; al morir el run o desactivar el modo, layout y pane vuelven al estado limpio instalado; escrituras del layout solo si el contenido parseado cambia.
