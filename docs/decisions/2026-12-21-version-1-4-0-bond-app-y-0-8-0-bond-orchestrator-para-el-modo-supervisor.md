---
id: "2026-12-21-version-1-4-0-bond-app-y-0-8-0-bond-orchestrator-para-el-modo-supervisor"
title: "Versión 1.4.0 (bond-app) y 0.8.0 (bond-orchestrator) para el modo supervisor"
status: "proposed"
date: "2026-12-21"
decided_by: "user"
accepted_by: ""
accepted_via: ""
supersedes: ""
superseded_by: ""
links:
  - "pr: https://github.com/bond-labs-hq/bond-app/pull/30"
  - "pr: https://github.com/bond-labs-hq/bond-orchestrator/pull/28"
  - "plan: docs/plans/2026-12-18-port-supervisor-bond-app-org.md"
  - "branch: main"
  - "head: e768bcd"
---


## Context

Tras mergear los PRs del modo supervisor (#28 orchestrator, #30 bond-app, #13 hub) y aceptar las decisiones y fases, el usuario pidió sacar versión y actualizar la máquina local.

## Decision

Se版本an bond-app a 1.4.0 y bond-orchestrator a 0.8.0 (minor, feature nueva: modo supervisor). bond-app se publica vía tag v1.4.0 (release GitHub + latest.json); bond-orchestrator vía tag v0.8.0 (release GitHub + npm staged publish, que requiere aprobación 2FA de un mantenedor). La máquina local se actualiza desde las releases: orquestador 0.8.0 vía npm i -g del .tgz + servicio systemd, bond-app 1.4.0 vía install.sh oficial, restaurando el backup de mods para usar los mods que trae la app.

## Rejected alternatives

1.3.5/0.7.5 (patch): descartado, es una feature mayor de UI+API, no un fix. Publicar solo en GitHub sin npm staged: descartado, el servicio local y otros equipos instalan por npm.

## Consequences

El npm staged package de @bond-labs-hq/bond-orchestrator 0.8.0 queda pendiente de `npm stage approve` (2FA) para ser público; la instalación local no lo necesita (usa el .tgz de la release).
