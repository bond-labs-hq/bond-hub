---
id: "2026-12-07-la-documentacion-de-bond-se-centra-en-bond-orchestrator-bond-y-bond-son-piezas"
title: "La documentación de bond se centra en bond-orchestrator; bond y Bond son piezas"
status: "accepted"
date: "2026-12-07"
decided_by: "agent:pi/gru"
accepted_by: "«si, creo que lo mejor es centrar el contenido sobre Bond-orchestrator. El resto son piezas que unimos para usarlo.» (usuario, 2026-12-07)"
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "plan: docs/plans/2026-12-07-bond-docs.md"
  - "branch: feat/ticket-75a6ffaa"
  - "head: a1ab000"
---


## Context

Al aprobar el plan de bond-docs, el usuario cambió el rumbo: el sitio no debe presentar bond y la app por igual, sino centrarse en bond-orchestrator, que es el producto; el resto son piezas que se unen para usarlo.

## Decision

El contenido del sitio bond-docs se estructura alrededor de bond-orchestrator (instalación, tablero, tickets, runs, delegados, ajustes, imagen, servicio, diagnóstico); la CLI bond, la app de escritorio Bond y hc se documentan como piezas del ecosistema que soportan el orquestador.
