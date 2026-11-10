---
id: "2026-11-10-bond-app-orquestador-local-sin-servidor"
title: "bond-app: orquestador local, sin servidor"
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

La v2 de Bond lanza tickets en hub-contenedores desde un tablero.

## Decision

El orquestador corre en la máquina del usuario (daemon local), no en un servidor.
