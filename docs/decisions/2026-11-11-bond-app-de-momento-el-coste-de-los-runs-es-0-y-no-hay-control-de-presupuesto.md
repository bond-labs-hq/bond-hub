---
id: "2026-11-11-bond-app-de-momento-el-coste-de-los-runs-es-0-y-no-hay-control-de-presupuesto"
title: "bond-app: de momento el coste de los runs es 0 y no hay control de presupuesto"
status: "accepted"
date: "2026-11-11"
decided_by: "agent:claude/reviewer-1"
accepted_by: "«8.- De momento 0, sin control de budget» (usuario, 2026-11-11)"
accepted_via: "user"
supersedes: "2026-11-10-bond-app-coste-por-run-desde-bond-budget-propuesta"
superseded_by: ""
links:
  - "docs/plans/2026-11-10-bond-app.md"
  - "branch: main"
  - "head: 8d351c3"
---


## Context

P-D9 proponía sacar el coste por run de bond budget; el criterio 7 de P1 sigue pendiente y nunca se probó un run de pago.

## Decision

Por ahora bond-app no mide el coste de los runs (queda en 0) ni aplica control de presupuesto. Los campos de presupuesto existentes no cuentan como garantía.

## Rejected alternatives

Coste desde bond budget: aplazado. Coste desde el propio agente: aplazado.

## Consequences

El criterio 7 de P1 (coste) y el corte por presupuesto quedan fuera de alcance hasta nueva decisión; la interfaz no debe presentar el presupuesto como un límite real.
