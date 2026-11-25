---
id: "2026-11-25-la-imagen-del-runner-se-construye-en-el-asistente-de-la-app"
title: "La imagen del runner se construye en el asistente de la app"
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

La imagen depende de los agentes elegidos y tarda minutos; el asistente ya tiene el paso Imagen.

## Decision

setup no construye la imagen: comprueba su estado y deja la construcción al paso Imagen del asistente, con los agentes elegidos; doctor avisa si falta o está desactualizada.

## Rejected alternatives

Construirla también desde setup con agentes por defecto.
