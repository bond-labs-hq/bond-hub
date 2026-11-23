---
id: "2026-11-23-paneles-con-divisiones-nativas-en-una-pestana-agentes-del-espacio-del-run-sin-reescribir-el-layout"
title: "PANELES con divisiones nativas en una pestaña agentes del espacio del run, sin reescribir el layout"
status: "accepted"
date: "2026-11-23"
decided_by: "agent:claude/dev-claude-2"
accepted_by: "«guarda y ejecuta P1» tras elegir las opciones recomendadas (2026-11-23)"
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "plan: docs/plans/2026-11-23-bond-app-pestanas-paneles.md"
  - "phase: P2"
  - "branch: main"
  - "head: 73ddf99"
---


## Context

PANELES inyectaba un bloque bond-runterm en layouts/bond.json junto al bloque main, que seguía mostrando la pestaña activa: los agentes quedaban apretados abajo, el layout instalado divergía y app:install necesitaba --force.

## Decision

PANELES es una pestaña «agentes» en el espacio del run: t1 a la izquierda y hasta 3 delegados con terminal.keep place right/down (máx 4). Se elimina applyPanelLayout y el instalador limpia bond-runterm. El layout instalado no se modifica en caliente. Sustituye C3 y C6 del plan bond-app-agentes-modos-view.

## Rejected alternatives

Mantener bloques bond-runterm en el fichero del layout arreglando tamaño e ida y vuelta: sigue reescribiendo un fichero compartido y compitiendo con el bloque main.
