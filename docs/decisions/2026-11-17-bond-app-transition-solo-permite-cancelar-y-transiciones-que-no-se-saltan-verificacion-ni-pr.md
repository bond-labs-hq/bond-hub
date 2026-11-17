---
id: "2026-11-17-bond-app-transition-solo-permite-cancelar-y-transiciones-que-no-se-saltan-verificacion-ni-pr"
title: "bond-app: /transition solo permite cancelar y transiciones que no se saltan verificación ni PR"
status: "accepted"
date: "2026-11-17"
decided_by: "agent:claude/reviewer-1"
accepted_by: "si, guárdalo y lanza P1"
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "docs/plans/2026-11-17-bond-app-deuda.md"
  - "branch: main"
  - "head: b46356d"
---


## Context

Deuda de P4: POST /api/v1/runs/:id/transition permite saltarse verificación y PR.

## Decision

El endpoint /transition solo admite cancelar y las transiciones que no se saltan la verificación ni el PR; el resto responde 4xx con mensaje.

## Rejected alternatives

Quitar el endpoint; mantenerlo abierto para administración.
