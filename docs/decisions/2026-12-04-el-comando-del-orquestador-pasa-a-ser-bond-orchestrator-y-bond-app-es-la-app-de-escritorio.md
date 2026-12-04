---
id: "2026-12-04-el-comando-del-orquestador-pasa-a-ser-bond-orchestrator-y-bond-app-es-la-app-de-escritorio"
title: "El comando del orquestador pasa a ser bond-orchestrator y bond-app es la app de escritorio"
status: "accepted"
date: "2026-12-04"
decided_by: "user"
accepted_by: "usuario, 2026-12-04, en respuesta a la pregunta del choque de nombres: «Orquestador → bond-orchestrator (Recomendado)»"
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "plan: docs/plans/2026-12-04-bond-labs-hq.md"
  - "branch: main"
  - "head: c73872b"
---


## Context

El orquestador instala el comando bond-app (npm @jmanuelcorral/bond-app) y la app de escritorio del fork también se llama bond-app; instalados los dos se tapan en el PATH.

## Decision

La app de escritorio se queda con bond-app. El orquestador (repo bond-orchestrator) pasa a instalar el comando bond-orchestrator; en B7 cambian su bin, su paquete npm, bond y lo que lo llama. Los mods bond-* del fork ya llaman a bond-orchestrator (start, update, diagnose). Hasta el corte, el bond-app del orquestador sigue igual en la cuenta personal.

## Rejected alternatives

Renombrar la app de escritorio (p. ej. bond-desktop): menos cambio en el orquestador pero rehace parte de B2.
