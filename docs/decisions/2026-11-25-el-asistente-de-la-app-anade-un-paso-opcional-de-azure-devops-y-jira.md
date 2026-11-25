---
id: "2026-11-25-el-asistente-de-la-app-anade-un-paso-opcional-de-azure-devops-y-jira"
title: "El asistente de la app añade un paso opcional de Azure DevOps y Jira"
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

Azure DevOps y Jira solo se configuran desde Ajustes; el asistente recorre Agentes, GitHub e Imagen.

## Decision

El asistente de primer arranque añade un paso opcional (saltable) con Azure DevOps y Jira, el mismo formulario de Ajustes; Ajustes → Avanzado enseña también el estado de bond-app doctor.

## Rejected alternatives

Dejarlos solo en Ajustes.
