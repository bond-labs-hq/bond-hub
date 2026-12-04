---
id: "2026-12-04-bond-arranca-y-vigila-el-orquestador"
title: "Bond arranca y vigila el orquestador"
status: "accepted"
date: "2026-12-04"
decided_by: "user"
accepted_by: "usuario, 2026-12-04: «decisiones: 1 sacamos de la red de forks, 2. SI deberia de arrancar y vigilar el orquestador. No va a haber firmas»"
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "plan: docs/plans/2026-12-04-bond-labs-hq.md"
  - "branch: main"
  - "head: 494eb76"
---


## Context

Hoy el orquestador (bond-orchestrator) se arranca aparte: como servicio de usuario que instala el setup o con bond-orchestrator start; Bond solo enseña «sin conexión» en el tablero si no responde.

## Decision

Bond (la app de escritorio) se encarga de que el orquestador esté en marcha: al abrir lo arranca si no responde y lo vigila mientras está abierta, reiniciándolo si cae, y enseña su estado. El diseño (servicio del sistema frente a proceso hijo, qué pasa al cerrar la ventana, límites de reintento) se concreta en la fase B8.

## Rejected alternatives

Dejarlo solo como servicio aparte (descartado por el usuario).
