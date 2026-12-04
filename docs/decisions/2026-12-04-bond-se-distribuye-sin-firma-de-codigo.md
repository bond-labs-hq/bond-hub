---
id: "2026-12-04-bond-se-distribuye-sin-firma-de-codigo"
title: "Bond se distribuye sin firma de código"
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

Upstream firmaba en macOS (Apple Developer, notarización, DMG) y en Windows (Azure Artifact Signing) con cuentas suyas. En B6 se decidió no firmar de momento.

## Decision

Bond no se firma: macOS con firma ad hoc (los instaladores la preparan y quitan la cuarentena) y Windows sin firmar. No se planifica firma; el código y los scripts de firma heredados (scripts/mac-sign, mac-dmg, mac-notary-test, fixtures de codesign, pasos de firma de scripts/package) se quitan en B5.

## Rejected alternatives

Firmar en macOS con Apple Developer, y en Windows con un servicio de firma (descartado por el usuario).

## Consequences

macOS pide permiso la primera vez que se abre Bond desde Finder y Windows SmartScreen puede avisar; la documentación de instalación lo explica.
