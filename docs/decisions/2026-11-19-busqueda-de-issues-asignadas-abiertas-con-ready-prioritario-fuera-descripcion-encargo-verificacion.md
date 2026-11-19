---
id: "2026-11-19-busqueda-de-issues-asignadas-abiertas-con-ready-prioritario-fuera-descripcion-encargo-verificacion"
title: "Búsqueda de issues: asignadas abiertas con ready prioritario; fuera descripción/encargo/verificación"
status: "accepted"
date: "2026-11-19"
decided_by: "agent:pi"
accepted_by: "tus propuestas valen, añade tambien que el titulo \"se genere\" de forma automatica a partir del ticket, pero que sea editable"
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "plan: docs/plans/2026-11-19-bond-app-nuevo-ticket.md#p2"
  - "branch: main"
  - "head: 33831cc"
---


## Decision

La búsqueda de issues devuelve las asignadas al usuario y abiertas; las marcadas ready (etiqueta ready en GitHub, estado "Ready" en Jira) encabezan la lista con marca. El diálogo quita Descripción, Encargo y Verificación (siguen opcionales en la API: el story lo da la issue al lanzar) y mantiene el modo sin issue.
