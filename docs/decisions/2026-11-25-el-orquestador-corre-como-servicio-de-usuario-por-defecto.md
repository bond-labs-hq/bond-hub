---
id: "2026-11-25-el-orquestador-corre-como-servicio-de-usuario-por-defecto"
title: "El orquestador corre como servicio de usuario por defecto"
status: "accepted"
date: "2026-11-25"
decided_by: "agent:claude/dev-claude-2"
accepted_by: "sí, inclúyelo; acepto tus recomendaciones y guarda el plan (usuario, 2026-11-25, plan bond-app-instalador)"
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "plan: docs/plans/2026-11-25-bond-app-instalador.md"
  - "branch: main"
  - "head: accb550"
---


## Context

bond-app start ocupa una terminal en primer plano y hay que acordarse de lanzarlo.

## Decision

setup instala el orquestador como servicio de usuario (systemd --user en Linux, launchd en macOS, tarea programada al iniciar sesión en Windows), gestionado con bond-app service status|restart|uninstall; bond-app start en primer plano sigue disponible.

## Rejected alternatives

Primer plano por defecto con el servicio como opción.
