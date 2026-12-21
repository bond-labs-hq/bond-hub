---
id: "2026-12-21-edicion-de-textos-largos-en-bond"
title: "Edición de textos largos en Bond"
status: "accepted"
date: "2026-12-21"
decided_by: "agent:codex"
accepted_by: "Sí, guardar el plan y sus decisiones"
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "plan: docs/plans/2026-12-21-bond-app-revision-ui.md"
  - "phase: P2"
---


## Context

Historia, instrucciones y mensajes conviven con formularios desplazables. El contador de instrucciones puede permanecer a cero con texto escrito y los errores pueden quedar fuera de la vista.

## Decision

Aplicar un comportamiento común a los campos multilínea. El editor consume el desplazamiento mientras pueda avanzar y el formulario sigue siendo accesible en los extremos. Verificar cursor, contador, borrador y primer error con interacciones reales.

## Rejected alternatives

Aumentar una altura fija consume espacio en ventanas bajas y deja sin verificar la interacción entre campo y diálogo.
