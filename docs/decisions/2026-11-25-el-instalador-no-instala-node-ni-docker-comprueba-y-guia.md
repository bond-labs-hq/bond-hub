---
id: "2026-11-25-el-instalador-no-instala-node-ni-docker-comprueba-y-guia"
title: "El instalador no instala Node ni Docker: comprueba y guía"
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

Instalar Node o Docker exige sudo o tocar el sistema y cambia por distro.

## Decision

Si falta Node 22.15+ o Docker (servicio, permisos sin sudo), setup y doctor lo dicen con el comando exacto para la plataforma y paran; nunca usan sudo ni tocan grupos del sistema.

## Rejected alternatives

Instalar Node con fnm en ~/.local; instalar Docker con sudo según la distro, preguntando.
