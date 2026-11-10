---
id: "2026-11-10-bond-app-token-de-github-como-fichero-secreto-propuesta"
title: "bond-app: token de GitHub como fichero secreto (propuesta)"
status: "superseded"
date: "2026-11-10"
decided_by: "agent:claude/refino"
accepted_by: "usuario, 2026-11-10, en conversación: «Sustituirlas»"
accepted_via: "user"
supersedes: ""
superseded_by: "2026-11-10-bond-app-el-token-de-github-llega-al-contenedor-por-stdin-de-docker-exec-propuesta"
links:
  - "branch: main"
  - "head: d7ba42d"
---


## Context

Una variable de entorno es visible con docker inspect.

## Decision

Propuesta: fichero secreto montado de solo lectura en vez de variable de entorno.

## Consequences

Propuesta pendiente de aprobación; no aceptada.
