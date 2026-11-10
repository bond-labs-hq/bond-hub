---
id: "2026-11-10-bond-app-el-token-de-github-llega-al-contenedor-por-stdin-de-docker-exec-propuesta"
title: "bond-app: el token de GitHub llega al contenedor por stdin de docker exec (propuesta)"
status: "accepted"
date: "2026-11-10"
decided_by: "agent:claude/refino"
accepted_by: "usuario, 2026-11-10, en conversación: «Rechazar API key, aceptar resto» (P-D8 de P0)"
accepted_via: "user"
supersedes: "2026-11-10-bond-app-token-de-github-como-fichero-secreto-propuesta"
superseded_by: ""
links:
  - "plan: docs/plans/2026-11-10-bond-app.md"
  - "evidence: bond-app plan/bond-app-p0 96b5735 spike/RESULTADO.md"
  - "branch: main"
  - "head: 7b0646e"
---


## Context

La propuesta inicial del hub era un fichero secreto montado de solo lectura. El spike de P0 implementó y verificó el paso por stdin (rama plan/bond-app-p0, commit 96b5735, criterio 4).

## Decision

Propuesta: el token de GitHub de cada run se pasa por stdin de docker exec a un helper que clona sin escribirlo en disco, en el entorno del contenedor ni en .git/config. Sin montajes.

## Rejected alternatives

Fichero secreto montado de solo lectura (sustituida: crea un montaje y P0 probó una vía sin montajes). Variable de entorno (visible con docker inspect).

## Consequences

Propuesta pendiente de aceptación del usuario.
