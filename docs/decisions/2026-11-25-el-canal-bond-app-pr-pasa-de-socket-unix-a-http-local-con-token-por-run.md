---
id: "2026-11-25-el-canal-bond-app-pr-pasa-de-socket-unix-a-http-local-con-token-por-run"
title: "El canal bond-app pr pasa de socket Unix a HTTP local con token por run"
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

Cada run abre un socket Unix en el tmp del host y lo monta en el contenedor (orchestrator.ts:3388); Docker Desktop en Windows no puede montar sockets del host en un contenedor Linux.

## Decision

El canal de bond-app pr dentro del contenedor usa HTTP local hacia el orquestador con un token propio del run (por stdin, nunca en argv/env/imagen), igual en Linux, macOS y Windows.

## Rejected alternatives

Retirar bond-app pr (Entregar de la tarjeta hace lo mismo); mantener el socket solo fuera de Windows.
