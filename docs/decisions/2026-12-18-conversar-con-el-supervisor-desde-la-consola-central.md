---
id: "2026-12-18-conversar-con-el-supervisor-desde-la-consola-central"
title: "Conversar con el Supervisor desde la consola central"
status: "accepted"
date: "2026-12-18"
decided_by: "user"
accepted_by: "hagamos lo que dices. ataquemos el plan con la skill de loop. tu quedate orquestando"
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "plan: docs/plans/2026-12-18-supervisor-de-la-factoria.md"
  - "phase: P1"
---


## Context

El diálogo modal de Supervisor retiene el foco delante de la sesión. La consola del tablero puede estar oculta.

## Decision

Un clic abre o enfoca la sesión global en la consola central. Agentes y Supervisor alternan en el lateral derecho. Volver restaura el trabajo anterior sin terminar sesiones.

## Rejected alternatives

El diálogo bloquea el teclado. Incrustar la conversación en el lateral comprime el terminal y se aleja del patrón de Agentes.
