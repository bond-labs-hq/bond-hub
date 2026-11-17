---
id: "2026-11-10-bond-app-copia-de-la-credencial-del-agente-por-run-por-stdin-propuesta"
title: "bond-app: copia de la credencial del agente por run, por stdin (propuesta)"
status: "accepted"
date: "2026-11-10"
decided_by: "agent:claude/refino"
accepted_by: "aceptamos la 1"
accepted_via: "user"
supersedes: "2026-11-10-bond-app-autenticacion-de-agentes-en-el-contenedor-propuesta"
superseded_by: ""
links:
  - "plan: docs/plans/2026-11-10-bond-app.md"
  - "supersedes-context: 2026-11-10-bond-app-credenciales-de-agentes-sin-api-de-pago-login-desde-ajustes-y-sin-volumenes-compartidos"
  - "branch: main"
  - "head: 7b0646e"
---


## Context

La credencial se guarda una vez en los ajustes de bond-app y los contenedores no comparten volúmenes. Falta saber cómo llega a cada run y si varias copias de la misma sesión se invalidan al renovar.

## Decision

Propuesta: cada run recibe su propia copia de la credencial por stdin de docker exec, como el token de GitHub en P0, sin montajes ni variables de entorno. Se acepta solo si P1 demuestra que tres runs concurrentes con la misma credencial no se invalidan entre sí; si fallan, se estudia un único proceso que renueve o un token de larga duración sin renovación.

## Consequences

Propuesta pendiente de la prueba de P1; no aceptada.
