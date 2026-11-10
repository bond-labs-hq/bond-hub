---
id: "2026-11-10-bond-app-el-orquestador-crea-la-rama-del-ticket-en-p1"
title: "bond-app: el orquestador crea la rama del ticket en P1"
status: "accepted"
date: "2026-11-10"
decided_by: "agent:claude/reviewer-1"
accepted_by: "usuario, 2026-11-10, en conversación: «2. p1» (la rama del ticket se crea en P1)"
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "branch: main"
  - "head: a67b2bd"
---


## Context

El criterio 1 de P1 pide que cada run tenga su rama, pero el código de P1 no usaba target_branch (revisión de P1, M10).

## Decision

Al arrancar un run, el orquestador crea y deja activa en el clon del contenedor la rama del ticket (feat/<ticket> o target_branch), antes de lanzar el agente. P3 solo hace commit, push y PR sobre esa rama.

## Rejected alternatives

Dejar la creación de la rama para P3: descartado por el usuario.
