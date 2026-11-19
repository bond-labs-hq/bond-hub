---
id: "2026-11-19-costes-desactivados-por-defecto-en-la-ui-flag-config-costs"
title: "Costes desactivados por defecto en la UI (flag CONFIG.costs)"
status: "accepted"
date: "2026-11-19"
decided_by: "agent:pi"
accepted_by: "\"quiero que desactives la parte de costes por defecto. Si se quiere activar ya lo haremos con configuracion\""
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "branch: main"
  - "head: 33831cc"
---


## Context

El usuario pidió desactivar la parte de costes por defecto, con la idea de activarla luego mediante configuración cuando se implemente.

## Decision

La UI de bond-app no muestra costes (Gasto en titlebar, barra Gasto/coste de las tarjetas, campo Tope USD del diálogo Nuevo ticket) por defecto. El orquestador sigue registrando cost_usd/budget_usd; la visibilidad se gatingue con CONFIG.costs=false en config.js de los mods de API (regenerado por app-install) y el flag local COSTS=false en bond-titlebar (que no lleva config.js). Más adelante una configuración en Ajustes podrá activarlo.

## Consequences

app-install.ts escribe costs:false en el config.js generado; los tests de UI asercionan que $ y Tope USD no aparecen con el flag off. Al implementar la config en Ajustes, CONFIG.costs/COSTS pasarán a leerse de ahí.
