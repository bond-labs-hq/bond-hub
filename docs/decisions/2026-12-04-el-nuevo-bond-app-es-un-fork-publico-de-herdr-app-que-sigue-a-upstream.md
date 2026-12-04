---
id: "2026-12-04-el-nuevo-bond-app-es-un-fork-publico-de-herdr-app-que-sigue-a-upstream"
title: "El nuevo bond-app es un fork público de herdr-app que sigue a upstream"
status: "accepted"
date: "2026-12-04"
decided_by: "user"
accepted_by: "usuario, 2026-12-04: «bond-orchestrator me parece bien. publico. de momento el upstream. el mover es \"copiar\" hasta que todo este montado […] Haria un bond-docs con la web nueva y la documentacion» y «bond-labs-hq creada» (plan docs/plans/2026-12-04-bond-labs-hq.md)"
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "plan: docs/plans/2026-12-04-bond-labs-hq.md"
  - "branch: main"
  - "head: 39cc082"
---


## Context

bond-app usaba herdr-app como interfaz con un layout y mods propios; se quiere una app propia recortada a lo que bond necesita.

## Decision

bond-labs-hq/bond-app es un fork público de herdrdev/herdr-app (Apache-2.0) que sigue a upstream con una rama upstream; rebranding mínimo, sin telemetría ni actualizador de herdr.dev, bond de serie y recorte con lista cerrada. herdr-core se usa el de upstream. El orquestador actual pasa a llamarse bond-orchestrator.

## Rejected alternatives

Repo privado importado con upstream como remoto (descartado: se quiere público). Fork sin seguir upstream (descartado de momento: herdr-app cambia a diario). Meter el orquestador dentro del fork (descartado: se separa como bond-orchestrator).
