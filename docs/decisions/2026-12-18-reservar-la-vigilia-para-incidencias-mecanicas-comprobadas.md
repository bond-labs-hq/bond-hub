---
id: "2026-12-18-reservar-la-vigilia-para-incidencias-mecanicas-comprobadas"
title: "Reservar la vigilia para incidencias mecánicas comprobadas"
status: "accepted"
date: "2026-12-18"
decided_by: "user"
accepted_by: "hagamos lo que dices. ataquemos el plan con la skill de loop. tu quedate orquestando"
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "plan: docs/plans/2026-12-18-supervisor-de-la-factoria.md"
  - "phase: P3"
---


## Context

Un run en waiting puede estar esperando a la persona o tener reanudación prevista. La vigilia lo presenta como parado.

## Decision

El orquestador clasifica la espera y vuelve a comprobar la causa antes de actuar. Una espera humana, programada o incierta se informa sin intervenir. La UI y el agente usan la misma clasificación.

## Rejected alternatives

Decidir solo por el estado waiting o mediante instrucciones al agente permite intervenciones innecesarias.
