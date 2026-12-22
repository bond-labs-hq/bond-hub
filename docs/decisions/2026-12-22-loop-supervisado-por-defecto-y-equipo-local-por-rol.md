---
id: "2026-12-22-loop-supervisado-por-defecto-y-equipo-local-por-rol"
title: "Loop supervisado por defecto y equipo local por rol"
status: "accepted"
date: "2026-12-22"
decided_by: "agent:codex"
accepted_by: "me parece perfecto todo lo que comentas. De hecho el loop supervisado ha de ser el loop por defecto. Implementalo asi."
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "plan: 2026-12-22-loop-supervisado"
  - "branch: main"
  - "head: 1908f04"
---


## Context

El loop libre cuenta iteraciones sin exigir una revisión independiente. Las instalaciones disponen de agentes y modelos distintos.

## Decision

Ofrecer por defecto un loop secuencial por fases con Gru como coordinador, desarrollo y revisión independientes, integración sobre la rama del ticket y preferencias locales por rol. Mantener el modo libre como alternativa.

## Rejected alternatives

Fijar modelos concretos excluiría a equipos sin esos proveedores. Delegar el avance solo en instrucciones de texto impediría verificar el commit revisado.
