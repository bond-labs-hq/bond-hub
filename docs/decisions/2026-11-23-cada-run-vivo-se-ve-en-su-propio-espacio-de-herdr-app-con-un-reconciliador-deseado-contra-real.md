---
id: "2026-11-23-cada-run-vivo-se-ve-en-su-propio-espacio-de-herdr-app-con-un-reconciliador-deseado-contra-real"
title: "Cada run vivo se ve en su propio espacio de herdr-app con un reconciliador deseado-contra-real"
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

El tablero hacía terminal.show de t1 sobre la pestaña que estuviera activa (a veces una shell del host) y el panel Agentes decidía con una memoria propia (autoMirror) sin mirar panes(), así que una pestaña cerrada o aparcada no volvía.

## Decision

Al seleccionar un run vivo se muestra el espacio de su máquina (bond-<run>), creado si falta y nombrado con el ticket. En cada refresco el panel Agentes compara lo deseado (agentes vivos de /terminals y modo del run) con lo real (panes() de esa máquina) y solo hace keep de lo que falta y park de lo que sobra, siempre de terminales de esa máquina. El modo se guarda por run. Sustituye C2, C3 y C5 del plan bond-app-agentes-modos-view.

## Rejected alternatives

Seguir con terminal.show sobre la pestaña activa y autoMirror: la vista depende de lo que hubiera abierto y no se recupera tras cerrar.
