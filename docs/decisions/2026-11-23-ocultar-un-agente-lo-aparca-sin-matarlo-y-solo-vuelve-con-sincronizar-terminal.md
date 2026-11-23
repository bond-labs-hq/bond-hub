---
id: "2026-11-23-ocultar-un-agente-lo-aparca-sin-matarlo-y-solo-vuelve-con-sincronizar-terminal"
title: "Ocultar un agente lo aparca sin matarlo y solo vuelve con Sincronizar Terminal"
status: "accepted"
date: "2026-11-23"
decided_by: "agent:claude/dev-claude-2"
accepted_by: "«guarda y ejecuta P1» tras elegir las opciones recomendadas (2026-11-23)"
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "plan: docs/plans/2026-11-23-bond-app-pestanas-paneles.md"
  - "phase: P1"
  - "branch: main"
  - "head: 73ddf99"
---


## Context

En herdr-app tab.close y pane.close terminan sus terminales: cerrar la pestaña de un agente lo mata. Un mod no puede interceptar el cierre nativo (atajo o menú).

## Decision

En la barra de pestañas del layout y en la fila del agente, la acción es Ocultar (terminal.park): el agente sigue vivo, la fila se marca oculta y el reconciliador lo respeta (por run) hasta que el usuario pulsa Sincronizar Terminal. El cierre nativo se documenta como que mata al agente; si muere t1 con el ticket vivo, el run pasa a Waiting con aviso. No se intenta rebind del atajo de cierre.

## Rejected alternatives

Que lo oculto vuelva solo en el siguiente refresco: anula la intención del usuario. Rebind del atajo de cierre en keys.json: descartado por ahora.
