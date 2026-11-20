---
id: "2026-11-19-d-g-el-run-del-runner-lanza-bond-tui-por-defecto-no-el-agente-pelado"
title: "D-G: el run del runner lanza bond (TUI por defecto), no el agente pelado"
status: "accepted"
date: "2026-11-19"
decided_by: "agent:pi"
accepted_by: "\"dentro de la imagen siempre es en modo TUI por defecto, generamos desde el app la instalacion de bond con los valores de lo que ya tenemos configurado. Haz un plan y vamos con ello\""
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "plan: docs/plans/2026-11-19-bond-app-runner-image-agentes.md#p4"
  - "plan: docs/plans/2026-11-19-bond-app-runner-image-agentes.md#p5"
  - "branch: main"
  - "head: a37480f"
---


## Context

El run de un ticket lanzaba `pi` pelado dentro del contenedor: sin logos, statusbar, skills ni supi, distinto del pi de casa. El usuario preguntó si podíamos instalar bond en la imagen y ejecutarlo en su TUI.

## Decision

Por defecto, el run de un ticket lanza `bond tui --agent <agente>` dentro del contenedor (modo TUI por defecto). El lanzador pelado actual queda como fallback detrás del ajuste `runner_launcher = "bond" | "pi"` (y fallback automático si la imagen no trae bond).

## Consequences

P4 (spike de bond tui sin interacción + instalación) y P5 (lanzador + e2e) del plan de la imagen; verificar que las señales de estado del board sobreviven a bond en medio.
