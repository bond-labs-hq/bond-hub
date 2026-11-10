---
id: "2026-11-10-bond-app-un-hub-contenedor-por-ticket-un-agente-por-repo"
title: "bond-app: un hub-contenedor por ticket, un agente por repo"
status: "accepted"
date: "2026-11-10"
decided_by: "agent:claude/refino"
accepted_by: "Usuario, 2026-11-10, al aprobar el plan bond-app: \"si, apruebo, arrancamos\" (plan docs/plans/2026-11-10-bond-app.md)"
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "branch: main"
  - "head: d7ba42d"
---


## Context

El modo hub de bond reparte una rama vertical con un agente por repo de la sesión.

## Decision

Cada ticket corre en su propio hub-contenedor con bond; dentro hay un agente por repo del ticket, trabajando en paralelo.
