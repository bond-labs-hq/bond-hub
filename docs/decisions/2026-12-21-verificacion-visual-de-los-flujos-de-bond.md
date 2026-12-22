---
id: "2026-12-21-verificacion-visual-de-los-flujos-de-bond"
title: "Verificación visual de los flujos de Bond"
status: "accepted"
date: "2026-12-21"
decided_by: "agent:codex"
accepted_by: "Sí, guardar el plan y sus decisiones"
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "plan: docs/plans/2026-12-21-bond-app-revision-ui.md"
  - "phase: P1-P4"
---


## Context

En una ventana estrecha se pierde parte del acceso al supervisor. Las pruebas que comprueban la presencia de controles no detectan recortes ni errores al pulsarlos.

## Decision

Incluir en las cuatro fases pruebas de interacción y capturas comparables. Revisar la interfaz de escritorio en ventanas estrechas y normales, con teclado, estados de error, textos largos, temas claro y oscuro e idiomas español e inglés.

## Rejected alternatives

Validar solo el árbol de componentes dejaría fuera la geometría, los cambios de foco y el desplazamiento real.
