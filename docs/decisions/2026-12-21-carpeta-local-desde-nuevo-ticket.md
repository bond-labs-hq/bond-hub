---
id: "2026-12-21-carpeta-local-desde-nuevo-ticket"
title: "Carpeta local desde Nuevo ticket"
status: "accepted"
date: "2026-12-21"
decided_by: "agent:codex"
accepted_by: "Sí, guardar el plan y sus decisiones"
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "plan: docs/plans/2026-12-21-bond-app-revision-ui.md"
  - "phase: P3"
---


## Context

El formulario Dockerless de carpeta solo envía título, ruta, historia y agente. El orquestador admite supervisión y tiempo límite pero distingue una carpeta existente de un clon local.

## Decision

Integrar Carpeta local en Nuevo ticket y conservar el acceso rápido. Compartir validación, historia, resumen, tiempo límite y Supervisable. Indicar la carpeta y la configuración local del agente, y excluir opciones incompatibles con host_path.

## Rejected alternatives

Duplicar todas las opciones del ticket de repositorio presentaría controles sin efecto o incompatibles con el contrato de carpeta.
