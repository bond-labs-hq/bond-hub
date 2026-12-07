---
id: "2026-12-07-el-tema-decide-la-apariencia-oscuro-fuerza-oscuro-claro-fuerza-claro-y-un-par-sigue-al-sistema"
title: "El tema decide la apariencia: oscuro fuerza oscuro, claro fuerza claro y un par sigue al sistema"
status: "accepted"
date: "2026-12-07"
decided_by: "user"
accepted_by: "usuario, 2026-12-07: «si seleccionas un tema oscuro, por defecto sea siempre oscuro, si seleccionas un tema claro por defecto sea siempre claro, y si seleccionas un tema que tiene los 2, pues que se comporte con el modo sistema»"
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "plan: docs/plans/2026-12-07-bond-bienvenida-temas-idioma.md"
  - "branch: main"
---


## Context

El layout bond fija el par bond-light/bond-dark y app.theme solo sustituye la mitad de la claridad del tema elegido. Con la apariencia en «Sistema» y el sistema en claro, elegir un tema oscuro (Dracula) no se ve: sigue mostrándose bond-light.

## Decision

Al elegir un tema, en la bienvenida o en «Tema» de la barra, Bond guarda también la apariencia: un tema solo oscuro pone appearance "dark", uno solo claro appearance "light", y un tema con las dos versiones (el par de Bond) quita appearance para seguir al sistema. La claridad de un tema de un solo color se mide por la luminancia de su fondo (isLightTheme). El «Modo» manual de la barra sigue existiendo para forzarlo después.

## Rejected alternatives

Dejar la apariencia independiente del tema, como ahora (descartado: el tema elegido no se ve con el sistema en el otro modo).

## Consequences

Un tema descargado con un fondo de luminancia intermedia puede caer en el lado equivocado; el umbral es ajustable.
