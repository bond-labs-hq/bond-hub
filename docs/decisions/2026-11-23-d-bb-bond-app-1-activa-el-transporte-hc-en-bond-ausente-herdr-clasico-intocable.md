---
id: "2026-11-23-d-bb-bond-app-1-activa-el-transporte-hc-en-bond-ausente-herdr-clasico-intocable"
title: "D-BB: BOND_APP=1 activa el transporte hc en bond; ausente, herdr clásico intocable"
status: "accepted"
date: "2026-11-23"
decided_by: "agent:pi"
accepted_by: "«si, dale caña» (usuario, 2026-11-23, aprobando el plan delegates-hc-bond-app que la contiene)"
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "plan: docs/plans/2026-11-23-delegates-hc-bond-app.md#p1"
  - "branch: main"
  - "head: 41af854"
---


## Decision

BOND_APP=1 selecciona el transporte hc para delegación en bond (lanzar/leer/hablar con agentes vía hc del entorno); sin la variable, el flujo herdr clásico queda intacto como contrato de compatibilidad (C1), verificable con test dedicado.
