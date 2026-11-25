---
id: "2026-11-25-herdr-app-y-hc-desde-sus-canales-oficiales-con-sha256-verificado"
title: "herdr-app y hc desde sus canales oficiales con sha256 verificado"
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

bond-app necesita herdr-app >= 0.1.12 y hc >= 0.1.17 en el host; releases.herdr.dev publica manifiestos con sha256 por plataforma.

## Decision

setup instala o actualiza herdr-app y hc desde releases.herdr.dev (o el instalador oficial que corresponda, confirmado en P1), verificando el sha256 del manifiesto, en el directorio de usuario; nunca binarios sin verificar.

## Rejected alternatives

Pedir al usuario que los instale a mano (el error llega tarde).
